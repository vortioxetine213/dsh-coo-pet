# 开发笔记

这份是给**改代码的人**看的:架构决策、踩过的坑、验证记录、调试脚本。
想知道怎么用的看 [README](../README.md)。

## 架构:入口是薄壳,实现是动态 import

`lib/index.js` 本身不实现任何东西,它是个**薄壳**:

```js
export function apply(ctx, config = {}) {
  const rev = Date.now().toString(36);
  void import(`./impl.js?v=${rev}`).then((mod) => mod.setup(ctx, config));
}
```

**为什么这么绕**:DSH(Cordis)按**入口模块**缓存插件。改 `impl.js` 的内容、
改 `package.json` 的 `main` 去换入口文件、`set_bundle` 关掉再打开 —— **都换不掉
已经加载过的那份代码**,只有重启 DSH 才会重新读。

给动态 import 带上 `?v=<时间戳>` 之后,每次挂载都是一个**新的模块 URL**,
于是「重载插件」就等于「拿到最新代码」。

代价:插件晚一个微任务挂载,所以入口同步返回、`setup` 是异步的。

> 同一个道理也适用于实现内部:`impl.js` 里若用静态的 `import './foo.mjs'`,
> 单独改 `foo.mjs` 同样不生效。所以本插件自己的模块**全部动态加载**
> (见 `impl.js` 里 `setup()` 开头那一段)。

## 踩过的坑

### 1. `ELECTRON_RUN_AS_NODE` 会把 Coopanion.exe 变成 Node

DSH 自己就是 Electron,会给子进程留 `ELECTRON_RUN_AS_NODE=1`。带着它去起
`Coopanion.exe --pet-host`,Electron 会按 Node 模式跑,`--pet-host` 被当成 Node
选项,直接报 `bad option`。`lib/pet-window.mjs` 里必须删掉这个变量。

### 2. Chromium profile 撞车 → 鲸鱼画不出来

Coopanion 把 pet-host 的 Chromium 档案放在 `<安装目录>\data\pet-window`。
用户自己那套 Coopanion 若正跑着,两个进程会抢同一个 GPU 缓存目录,后起的那个
**WebGL 起不来**。而窗口是全屏透明的,所以现象是「桌宠好像根本没出现」——
很难查,因为页面本身是活的、WS 也连上了,只是画不出东西。

解决:用 `CORTICO_COMPANION_DATA` 把窗口档案指到本插件自己的 `dataDir`。

### 3. DSH 会话必须先 `create` 再 `follow`

`brain-session.mjs` 里的顺序必须是 **create → follow → 等接上 → prompt**。
会话还不存在时就去挂流,流会立刻以 `session "…" not found` 断掉,之后 `prompt`
产生的事件一个都收不到,只会等超时。

### 4. `sessionController.prompt` 的 `signal` 不能省

它是 `@Remote` 方法,包装层会直接读 `signal.throwIfAborted`,传 `undefined`
会抛 `TypeError`。(反过来 `follow` 也需要一个真 signal 才能取消。)

### 5. `session` 模式下桌宠手里是有工具的

她那个会话是一个完整的 DSH agent,会拿到本插件的工具、甚至 shell。实测她会自己
调 `pet_talk` 去「问桌宠」—— 而桌宠就是她自己,于是变成自己跟自己说话。

解决:用 `ctx.tools.guard()` 挂一个全局守卫,**调用者是桌宠那个会话时一律拒绝**。
`local` 模式不走会话,不需要这道守卫。

### 6. pnpm 跨盘只能复制

插件装在 D 盘、DSH profile 在 C 盘时,pnpm 无法硬链接,会**整份复制**(约 25 MB),
而且插件在这个复制目录里跑起来后,窗口的 Chromium 缓存也堆在 C 盘。
跑 `dev/relink.ps1` 换成目录软链接即可(它按 `dsh-coo-pet*` 通配处理,可重复运行)。

### 7. 装插件时 pnpm 写 profile 的 `package.json` 可能撞 EPERM

Windows 上那个文件被 DSH 自己占着,pnpm 的 `rename` 偶尔失败,后果是
**依赖写进去了、`dsh.profile.bundles` 没写** —— 插件根本不会加载。
更麻烦的是这次失败会被 Cordis 记住,之后怎么重装都报 `failed to import`。
遇到就手动把 `bundles` 补齐;实在不行换个包名重装(新名字没有那份缓存)。

### 8. `sessionController` 要「等一等再拿」

本插件的 `inject` 里**故意没有**声明 `sessionController` —— 声明了的话,某个没有这个服务的
profile 会让整个插件起不来。代价是它可能在插件 `apply` **之后**才注册好:那一刻
`ctx.get('sessionController')` 拿到的是 `undefined`,代码就静默退回 `local`。

桌面上的表现是「她照常说话,但 DSH 会话里什么都看不到、`pet-whale` 从某个时间点起再没被
写过、记忆也不沿用」—— 很容易被当成"会话功能坏了",其实只是取服务取早了。

现在 `impl.js` 会等最多 10 秒(每 250ms 问一次),并且 `pet_status` 会明确报出降级原因:
「没拿到 sessionController」和「会话后端出错降级」是两种不同情况,别混。

### 9. Coopanion 升级会打断三件事

页面素材是**运行时要来的**,所以它每次升级都会动到我们几个地方。0.1.16 → 0.1.21
实测三处全中:

**① 副本会变旧。** `ensureAssets` 原来只在副本不存在时才拷,升级之后就一直是**旧页面配
新宿主**(页面照样能开,自己看不出来)。现在按源目录 `pet-app.js` 的「字节数:修改时间」
记指纹,存在副本目录的 `.source-stamp` 里;对不上就**清空重拷**。

顺带修了个小问题:`cpSync` 只覆盖、不删除,升级时被删的文件会留在副本里(实测多出 4 个)。
现在重拷前先 `rmSync(dest)`。

**② 补丁锚点会失效。** 0.1.21 里 `ctl.setThinking` 那行整个没了,`typeof p.thinking`
这个锚点直接失守。所以 `insert` 现在收**一组**锚点、依次试第一个命中的:

```js
"  if (typeof p.doubleClickChat === 'boolean') prefs.doubleClickChat = p.doubleClickChat;\n",  // 0.1.19+
"  if (typeof p.thinking === 'boolean') ctl.setThinking(p.thinking);\n",                       // 更早
"  if (typeof p.lockFrameRate === 'boolean') prefs.lockFrameRate = p.lockFrameRate;\n",        // 兜底
```

**③ `/api/figures` 缺字段会让页面整个崩掉。** 这条最难查,单独说:

新版页面的 `body-host.js` 会读形象包清单里的 **`vocab`**(形象「会说的词」):

```js
if (Array.isArray(m.words)) words = pack.vocab.map((w) => w.id).filter(...)   // 没有防御
```

我们的 `pet-server.figures()` 只透传了 `id/base/name/thumb/entry/export/model/axes/presets`,
没有 `vocab` → `pack.vocab` 是 `undefined` → **未捕获的 promise 异常** → **页面完全画不出
东西**。而窗口本身还在跑、WebSocket 也连着,`pet_status` 一切正常 —— 桌面上就是
「桌宠没出现」,和当年那个 Chromium 抢 GPU 缓存的症状一模一样,**极易误判**。

现在 `figures()` 会透传 `vocab`(保证是数组)、`version`、`about`。

> 查这类"窗口在、气泡通、就是没画面"的问题,用 `dev/page-errors.mjs`:
> 它通过 CDP 重载页面并订阅 `Runtime.exceptionThrown`,能把堆栈打出来。
> `dev/serve.mjs --debug-port=9333` + 这个脚本,几分钟就能定位。

**每次 Coopanion 升级后要做的事**:

1. `node dev/patch-test.mjs` —— 三个补丁还打得上吗(有 ⚠️ 就是锚点断了);
2. 重启插件,`pet_status` 看窗口和气泡;
3. 万一桌面上没有她,`dev/serve.mjs --debug-port=9333` + `dev/page-errors.mjs` 看页面报什么。

### 10. 音效被自己静音了(一条挺阴的事故链)

`snapshot` 里原来写的是 `sound: false`(本意"别吵到主人"),后果却是**永久静音**:

1. 页面拿到 `false` → `sfx.set(false)`;
2. 而 `data/web/sound.js` 的 `set()` 会把 `'off'` **写进 localStorage**;
3. 从此每次开窗口都从静音起步 —— **换窗口、重装插件都没用**,因为存在 Chromium profile 里;
4. 更要命的是**那个音效按钮是单向的**:页面只发 `{t:'prefs',sound}` 给宿主、等宿主推回来才改本地,
   而宿主从来**不回推** → 一旦哑了就再也开不回来。

现在:snapshot 推 `sound: soundOn`(默认 true),而且**每次页面连上都会推一遍**,所以她自己能从
历史遗留的 `'off'` 里恢复;`onMessage` 也收下页面的 `{t:'prefs',sound}` 并广播回去,那个按钮
才算真的能用。

> 教训:`snapshot` 里给的每个字段都是一次**写入**。给 `false` 不叫"默认关",叫"关掉并存档"。
> 相关代码:`lib/impl.js` 的 `soundOn` / `snapshot` / `onMessage`,`data/web/sound.js` 的 `set`。

**同一天还踩了同一类问题的另一半**:

- `frameRate` **没给** → 吃页面默认的 `60`,于是最高只能 60 帧(而 Coopanion 自己那只满刷新率跑);
- `lockFrameRate` 给了 `true` → **静止**时也按满帧率重画整个形象,白烧 GPU。

现在 `frameRate: 0`(不限帧,跟着显示器刷新率走,144Hz 屏就是 144)+ `lockFrameRate: false`
(静止时降到 `RESTING_FPS = 30`,和 Coopanion 的默认一致)。

一句话总结:**`snapshot` 里的每个字段都要当成"我要写下去这个值"来对待** —— 没给不等于默认,
而是"让页面自己决定";给了就得想清楚这个值写下去意味着什么。

### 11. 「服装」按钮没实装 / 换装页里没有服装选项

Coopanion 0.1.24 给形象包加了 `outfit` 轴(女仆装 / 冬装),要让它能用得接三处,缺一处都不行:

**① 换装页的入口。** 页面里的 `dress` 动作有三个分支:

```js
if (prefs.bot?.buttons?.dress) send({ t: 'control', action: 'dress' });   // 交给宿主
else if (host?.openDress) host.openDress();
else window.open('/dress', '_blank');                                     // 兜底
```

`bot.buttons.dress` 原来是 `false`,于是走了兜底那条 —— 在**全屏透明的桌宠窗口**里开新标签,
人眼什么都看不到,**看起来按钮就是坏的**。现在设成 `true`,由插件用系统浏览器打开
(`openInBrowser`,Windows 上就是 `cmd /c start "" <url>`)。

**② 服务器上得真有那个页面。** `PAGES` 里要加 `/dress` → `dress.html`,
还要有 `POST /api/skin`(保存外观)。

**③ `/api/figures/status` 的字段名要和页面对齐。** 这条最坑:

```js
// 页面读的是这几个
if (packStatus.problems.length) { ... }      // dress.js:212
if (packStatus.importable) { ... }           // dress.js:204
// 我们一开始回的是 canImport / canImportDirs —— 名字全对不上
```

`packStatus.problems` 是 `undefined`,**`.length` 当场抛 TypeError**,于是
`renderFigure` 在渲染完形象列表之后就中断了 —— **服装那一行一行都没出来**。
表现是"换装页里只有形象选择、没有服装",但页面**不报白屏**、控制台也只有一行不起眼的
TypeError,很容易以为是"轴没传过去"。

> 排查用 `dev/page-errors.mjs --url=/dress`(它通过 CDP 重载页面并打印异常堆栈),
> 配合 `dev/inspect.mjs "<表达式>" --url=/dress` 看 `document.querySelectorAll('.pack-axis').length`。
> 这两个脚本都支持 `--url=` 选页面了。

**④ 另外记住:`outfit` 不是独立字段,它拼在 `scheme` 里。** 各轴的 option 用 `-` 连接,
顺序按形象包 `axes` 的顺序 —— 所以「灰黑配色 + 冬装」是 `scheme: "harness-cape"`。
`normalizeSkin` 只认 `figure/scheme/palette` + `coo` 那四个配件槽,别的字段一律丢掉。

### 12. 她的脚被任务栏挡住 / 改了补丁却不生效

**症状**:桌宠贴在屏幕最底部,脚有一截被任务栏盖住(评论区反馈"跑到底下去了")。

**原因**:页面用 `host.onFloor(cb)` 拿"地面下面还有多少像素(任务栏高)":

```js
let below = 0;
const floorGap = () => (host ? 2 + below : 48);
host?.onFloor?.((px) => { below = px; body?.set({ bounds: bounds() }); });
```

pet-host 报的是 **0**(它没算任务栏),于是地面线贴着窗口底边。**第四处补丁**改成自己量:

```js
{ // 不判断 host 有没有 onFloor —— 实测 pet-host 报的是 0
  const measureFloor = () => {
    const scale = innerHeight / (screen.height || innerHeight);
    below = Math.max(0, Math.round((screen.height - (screen.availHeight || screen.height)) * scale));
    body?.set({ bounds: bounds() });
  };
  measureFloor();
  addEventListener('resize', measureFloor);
}
```

**还有一个必须记住的坑**:`insert` 靠**标记字符串**判断"这处补丁有没有打过"
(`if (out.includes(marker)) return '已有'`)。所以**改了补丁正文之后,旧副本里的旧代码
不会被换掉**(标记命中就跳过)。表现是"代码明明改了,跑起来还是旧的"。
**改补丁正文之后必须删掉 `data/web` 让它重取**,或者手动清掉那段旧代码。

### 13. 说话用的通道被 Coopanion 改名了(而且用户改不动)

**症状**:跟 Coo 说话的开关打开后一句都收不到,评论区反馈"DSH 能自言自语,但两只鲸鱼聊不起来"。

**原因**:`lib/coo.mjs` 里写死了 Coopanion 控制台的聊天 World 通道名:

```
ws://127.0.0.1:17788/ws/providers/world%3Aterminal/panels/chat
```

Coopanion 0.2.x 把它改成了 **`world:console`**。拿旧名字去连,握手**照样成功**
(`ConnectAsync` 返回 Open),然后服务端回一帧 `sys` 并把连接关掉 —— 所以光看"连上了"会被骗:

| 通道名 | 服务端第一帧 |
|---|---|
| `world:console` | `{"type":"sys","text":"已连接。请发送 {type:\"hello\"...} 报上名字。"}` |
| `world:terminal` | `{"t":"sys","text":"没有这个 provider: world:terminal"}` |

三个坑一起踩中才暴露成现在这样:

1. **名字**写死,Coopanion 一改名就废;
2. **协议字段**从 `t` 变成了 `type`,旧代码只认 `type`,错误帧(`t`)会被静默丢掉;
3. 发话的触发词原本是 `/你好|Hello/`,而新文案里是小写的 `hello` —— 大写 `Hello`
   匹配不上,于是**永远不发言**,表现成"等 Coo 回话超时"。

**修法**(现在的实现):`PROVIDER_IDS = ['world:console', 'world:terminal']` 按顺序试,
收到「没有这个 provider」或 1008/1003 关闭就换下一条;`frame.type ?? frame.t` 两个字段都认;
`open` 之后发 `hello`,再挂一个 900 ms 的兜底定时器直接发正文,**不依赖服务端提示文案**
(文案以后还会变)。环境变量 `DSH_COO_PET_PROVIDER` 可以强制指定。

**为什么用户自己修不好**:他确实改对过那一行,但改的是解压出来的包副本,
下次升级新包一铺上去就覆盖回去了。**写死的常量只能由发布方维护**,
所以这类"会随外部程序变化的东西"要么自动探测,要么做成配置,不能指望用户改源码。

### 14. 她的数据放在插件包里面,升级一次就失忆一次

**症状**:更新插件之后,她的记忆清空、换好的衣服回到默认灰鲸。

**原因**:`dataDir` 默认是 `join(ROOT, 'data')`,也就是**插件包目录里面**,
而 pnpm 升级是「删掉整个包目录再铺新的」:

```
data/brain.jsonl    她的记忆
data/skin.json      她的外观
data/web/           从 Coopanion 取来的页面与素材(11 MB)
data/pet-window/    Chromium 窗口档案(144 MB!)
```

一并删掉。所以"更新 = 失忆 + 变回灰鲸",用户根本不敢升级。

**修法**:默认改成 `$DSH_HOME/dsh-coo-pet`(包外面),并且 0.1.x 升上来时
第一次启动自动搬过去(`renameSync`,跨盘失败退 `cpSync`)。三条保守规则:
显式配了 `dataDir` 就完全听配置;新家已经有东西就不动;**搬失败就退回继续用旧位置** ——
宁可位置不理想,也不能带着一个空目录往前走。

顺带记一笔:`pet-window`(Chromium profile)有 144 MB。所以本机用 profile 层的
`cordis.patch.yml` 把 `dataDir` 钉在 D 盘,别让它默认落到 `C:\Users\<user>\.dsh` ——
那既占 C 盘,又每次启动都在写。

### 15. 气泡里冒出「(还在跟邻居 Coo 聊:…)」+ Coo 上一句的原话

**症状**:双鲸聊天时,灰鲸的气泡里显示一整个 user 消息 —— 先是一段括号旁注,然后紧跟
Coo 上一轮说的原话。主人截图来问"这两句怎么对不上"。

**原因**:`session` 模式下**没有地方挂 system 提示**(那条来自 DSH 的 preset),所以每轮的
"当场说明"只能拼进 user 消息正文:

```js
content: [{ type: 'text', text: note ? `${note}\n\n${text}` : text }]
```

而 `text` 正好就是上一轮 Coo 的话。大脑偶尔会**把整条 user 消息原样复述**当成自己的回答,
于是旁注和对方的话一起进了气泡。这也解释了为什么看起来"两边对不上":
气泡里那半句其实是 Coo 说的,只是被复述了一遍。

**修法**:`scrubEcho(raw, note, prev)` —— 剥掉开头的旁注;剥完如果剩下就是上一轮 Coo 的话
(归一化后相等/包含,判为回声)返回空串,交给上层**重试一次**(换一句"别复述"的强化旁注),
还是空就**跳过这一轮不发言**,绝不把旁注说到气泡上。另外 `SPAR_NOTE_SHORT` 改成
「（旁注,别念出来:…）」,第一轮的 `SPAR_NOTE` 末尾也补了"这些只是旁注,别念出来"。

**教训**:凡是"拼进消息里当指令"的东西,模型都有可能当成内容复述出来。
所以旁注要么天然不像对话,要么输出侧必须能剥掉。

### 16. hosts 改好了 GitHub 还是打不开(TCP 通 ≠ HTTPS 通)

**症状**:GitHub 上不去。脚本 `fix-github-hosts.ps1` 跑完说"reachable: 140.82.113.3"、hosts 也写了,
浏览器照样打不开。

**原因**:探测方法不对。`Test-NetConnection 140.82.113.3 -Port 443` 返回 **True**,
但那条连接**只完成了 TCP 三次握手,ClientHello 发出去之后就被下游丢弃** —— TCP 层的"通"
是假阳性。脚本据此把死 IP 写进了 hosts,越修越坏。

实测 13 个候选地址(SNI 都是 github.com),只有 **`20.205.243.166`** 和 **`4.237.22.38`**
真正返回 HTTP 200,其余全是 TIMEOUT / ECONNRESET。所以这不是"GitHub 被完全封死",
而是**大部分地址死了、个别还活着**,而且选哪个得看当下。

**修法**:`Test-Https()` —— 连上 TCP 之后**继续把用户那一路走完**:
TLS 握手(`AcceptAll` 证书回调)→ 发 `GET / HTTP/1.1` → 读响应首行,匹配
`^HTTP/1\.[01] [23]\d\d` 才算可用。顺手把 `api.github.com` 也写进 hosts。

**教训**:验证"能不能用"必须**走到用户真正经过的那一层**。TCP 连上只是中间状态,
和"网页能打开"之间还隔着 TLS 和应用层;用中间状态去判断结果,只会得到假阳性。

另外两个坑:沙箱里 `Invoke-WebRequest` 和 `curl`(schannel) 会因为**拿不到证书凭据**
报 `SEC_E_NO_CREDENTIALS`,看起来像网络挂了 —— 其实用 Node 的 `https.get` 一测就是 200。
所以在这个环境里判断网络,**用 Node 测**,别信 pwsh 自带的 HTTP 客户端。

### 17. 上游只加了一套衣服,插件却没跟上

**症状**:Coopanion 0.2.8 新增了一套店员装(快餐店工作装),升级完换装页里却没有。

**原因**:素材指纹只看 `pet-app.js` 一个文件:

```js
const s = statSync(join(src, 'pet-app.js'));
return `${s.size}:${Math.round(s.mtimeMs)}`;
```

以前够用,因为 Coopanion 几乎每次升级都会动页面代码。但「只加一套衣服」完全可以只改
`figure.json`、往 `outfits/` 和 `thumbs/` 里放贴图,**`pet-app.js` 一个字节都不变** ——
指纹相同 → 不重取 → 新衣服永远出不来。0.2.8 这次是运气好:它同时修了走路的顺拐,
`pet-app.js` 从 89058 变成 87508,顺带把衣服也带过来了。

**修法**:`sourceStamp` 改成递归扫整个 `web/`,指纹 = `文件数:总字节:最新 mtime`。
519 个文件、16.8 MB,实测扫描 **83 ms**,启动时跑一次可以接受;符号链接不跟进去
(`readdirSync` 的 `withFileTypes` 里 `isDirectory()` 对软链接返回 false,正好)。

顺带的好处:旧版指纹是两段(`size:mtime`),新版三段,升级后必然不相等 → 强制重取一次,
把历史遗留的陈旧副本一次性清掉。

**教训**:判断「上游变了没有」,指纹的覆盖面要和**可能变化的东西**对齐。挑一个
「通常都会变」的文件当代理,只在通常情况成立 —— 一旦有次更新绕开它,就静默漏掉。

### 18. 上游加了新形象包,插件只列得出 whale

**症状**:Coopanion 0.2.28 内置了第二个形象包 `kitten`(哈基米 / Gemini Chan),
换装页里却看不到它。

**原因**:素材指纹("文件数:总字节:最新 mtime")把整个 `web/` 抓进来了,`data/web/kitten/`
23 MB 都在、指纹也对上了 —— 但 `pet-server.mjs` 的 `figures()` **写死了只读
`web/whale/figure.json`**,`/api/figures` 只回一个包。换装页那行「形象」本来就从这里
拿列表(`packs.find(p => p.id === s.figure)`),所以它看不到。

**修法**:`figures()` 改成扫描 `web/` 下每个带 `figure.json` 的目录,`base` 用 `/web/<目录>/`;
排除 `coo`(Coo 是另一套 `palette/head/...` 轴,不是这个桌宠的形象)。`whale` 排最前。
坏包单独 catch,不拖垮整张清单。

**教训**:素材"抓到了" ≠ 插件"认得出"。指纹只负责把文件搬过来,清单/路由里写死的
那些 ID 得跟着上游的眼界走。

### 19. 更新后右键菜单没了「换装」/ 找不到按钮

**症状**:Coopanion 0.2.28 更新后,右键桌宠调不出换装(页面那套菜单里没有「服装」按钮了)。

**原因**:新版 `pet-app.js` 的右键菜单和悬停按钮都只显示 `prefs.hoverButtons` 里列的动作
(`menuActions() { return prefs.hoverButtons.filter(available).slice(0, MAX_HOVER); }`)。
我们 snapshot 里写死的 `hoverButtons: ['chat', 'cooChat']` 不含 `dress` 和 `hide`,
所以按钮消失了;原版 Coopanion 是在客户端设置里给 `worlds.desktop-pet.hoverButtons` 选按钮,
我们这边没有那个设置页,只能在 snapshot 里固定写。

**修法**:`hoverButtons: ['chat', 'cooChat', 'dress', 'hide']`。
- `dress` 动作在 `bot.buttons.dress: true` 时发 `{t:'control',action:'dress'}` → 我们打开 `/dress`
- `hide` 动作调用 `host.hide()`(pet-host 有);但 pet-host 用 `tray:false` 启动,没有托盘可救 → 
  impl 里监听页面发的 `{t:'visibility', hidden}` 记 `windowHidden`,再 `pet_window open` 时
  `window.stop()` 后重开一次(见 impl.js)。

### 20. 悬停按钮跑到屏幕最左边

**症状**:四个悬停按钮(chat/cooChat/dress/hide)全挤在屏幕最左边、贴着 0 的位置,不在桌宠旁边。

**原因**:0.2.28 的 `pet-app.js` 用 `pack.intrinsicScale` 算布局:

```js
const side = 256 * S * BOX_MAX * scale;       // scale = pack.intrinsicScale
```

我们 `pet-server.mjs` 的 `/api/figures` 只透传了旧字段,没有 `intrinsicScale` → `scale` 是
`undefined` → `side = NaN` → `sideOf` 里 `reachLeft = NaN` → `holdControls` 算出的 `left = NaN`
→ `el.style.left = "NaNpx"` 被浏览器忽略 → 按钮停在默认的 left:0。

**修法**:`figures()` 照 Coopanion 的 `src/server.ts` 把 manifest 的其余字段也带上
(`sounds / can / needs / voice / effects / intrinsicScale / bubble`),`intrinsicScale`
缺省按 1(它自己的 normalize 也这么给)。实测 `#tools` 的 left 恢复成 `1293px`,贴在桌宠边上。

**教训**:上游把"清单字段"扩了一串之后,只透传你自己当年用过的那几个就会出这种
"没有报错、但某个坐标变成 NaN"的怪现象; `/api/figures` 这种透传型接口最好直接按它的
`server.ts` 字段表抄全。

## 验证记录

| 验证项 | 怎么验的 | 结果 |
|---|---|---|
| 透明窗口 + whale 形象渲染 | CDP `Page.captureScreenshot` 抓页面 | 鲸鱼画出来了,气泡逐字打字 |
| 打字 → 大脑 → 气泡 | 看 `data/brain.jsonl` 的落盘内容 | 逐句都有对应回复 |
| 两只桌宠各用自己的气泡 | 聊天期间连拍桌面 + 查 Coopanion 的工具调用记录 | 同一句话既走 `pet_say`(她的气泡)又走 `terminal_send`(回传) |
| 跨程序跟 Coo 对话 | 直连 Coopanion 控制台终端通道 | 拿到原话,能接梗 |
| DSH 会话后端 | 一次性探针(换新包名重新加载) | `create`/`follow`/`prompt` 全通;两轮记忆正确;首轮约 4s、续轮 0.85s |
| 皮肤 / 启动键 / 气泡 | 真实桌面截图 | 正常 |

> 探针在验证途中抓到过两个致命 bug(就是上面第 3、4 条),都已修。

## 调试脚本

```powershell
# 不起 DSH,单跑服务器 + 窗口(改代码时最快)
node dev\serve.mjs --debug-port=9333

# 模拟人在桌宠上打字
node dev\poke.mjs "你好呀" --port=<服务器端口>

# 通过 CDP 问页面内部状态 / 截图(需要先带 --debug-port 起服务)
node dev\inspect.mjs "innerWidth"
node dev\inspect.mjs --screenshot=dev\page.png

# 读 DSH 的会话记录(它是 zstd 压缩的 jsonl)
node dev\read-session.mjs <session.v4.jsonl.zstd 路径>

# 只读地翻 Electron 的 asar(用来查 DSH 自己的实现)
node dev\asar.mjs find D:\dsh\resources\app.asar subagent
```

另外两个:

- `dev/oneliner-test.mjs` —— 「把回复压成一句」那条正则的测试样本;
- `dev/registry-probe.mjs` —— 单独验一遍注册表探测 Coopanion 的逻辑。
