# dsh-sidebar-expand-all

深色侧栏里会话很多时，DSH 默认每点一次「展开其余 N 个会话」只多展开 5 个，几十个会话要点很多次；点「收起」后也常常回不到 5 个。这个插件把它改成：

- **默认就全部展开**（打开侧栏就是全部会话，重启 DSH 也不会变回 5 个）；
- **点一次「展开其余 N 个会话」展开该工作区的全部剩余会话**；
- **点「收起」严格回到 5 个**。

> English: [README.md](./README.md)

## 两种运行路径的差异

从 DSH **宿主插件**（插件自带的 `/dsh-sidebar-expand-all` 控制页）调用时，代码跑在 Electron 里：Electron 会把 `app.asar` 当成**目录**——`statSync().isFile()` 返回 `false`，`openSync()` 直接抛 `ENOENT`。所以本包一旦检测到 `process.versions.electron`，就改用 Electron 的 `original-fs` 读取（并用 `process.noAsar` 兜底）。在普通终端里跑 CLI 时仍走普通 `node:fs`。两条路径都在真实安装上验证过。

> 插件市场的安装按钮生成的是 `--profile web`。在 DSH 桌面版上请改用 `--profile desktop`——那才是应用真正启动的 profile。

## 它改了什么

DSH 给每个工作区维护一个「水位线」——该组显示多少个会话。上游逻辑每次点击加 `SESSION_WATERMARK_BASE = 5`；折叠基线又会被 `Math.max(...)` 抬高（为了让运行中/未读会话可见），所以收起后往往不止 5 个。

而且这个水位线**只存在 React 组件内存里**（`useState({})`，不持久化、组件重挂载即丢），所以只改点击逻辑的话，重启/切工作区后又会变回 5 个。

插件对 asar 内的

```
app.asar
└─ dsh/node_modules/@deepseek-ai/dsh-client-ui-workspace/lib/client.js
```

做四处**等长**替换：

| 补丁 | 官方原文 | 替换为 | 效果 |
| --- | --- | --- | --- |
| `toggle-all` | 整段 `onClick`（`if (sessionsExpanded) { dropWatermarks(...); return; }` + 三元 `visible.hiddenCount<=SESSION_WATERMARK_BASE?Infinity:watermark+SESSION_WATERMARK_BASE`） | `setStoredWatermarks(marks=>({...marks,[group.key]:sessionsExpanded?SESSION_WATERMARK_BASE:Infinity}))` | 点一次展开全部剩余会话；点「收起」写回 5（不再 drop） |
| `collapse-baseline` | `Math.max(SESSION_WATERMARK_BASE,requiredWatermark(...))` | `SESSION_WATERMARK_BASE` | 收起后严格 5 个 |
| `default-expanded` | `const watermark=sessionWatermarks[group.key]??SESSION_WATERMARK_BASE;` | `... ?? Infinity;` | **默认全展开** |
| `default-expanded-drag` | `sessionWatermarks[group.key]??SESSION_WATERMARK_BASE).rows` | `... ?? Infinity).rows` | 拖拽排序与渲染一致 |

替换用空格填充到原长度（文件大小不变），并原地更新 asar header 里该条目的 `integrity.hash` 与 `blocks[0].hash`。asar 的 header 记录每个条目的 offset/size，任何长度变化都会让后续所有条目错位，所以必须等长替换。

## 安装

**没有发布到 npm**，用裸包名会解析失败。只有下面两种方式可用。

直接从 GitHub 仓库：

```bash
dsh plugin --profile desktop add github:mzjqwq/dsh-sidebar-expand-all
```

从本地目录（用路径形式）：

```bash
dsh plugin --profile desktop add C:\path\to\dsh-sidebar-expand-all
```

### 两个必须避开的坑

**1. `github:` 依赖要求机器上有 `git`。** pnpm 会调用 `git ls-remote` 解析该写法，机器上没有 git 时还没开始安装就直接报 `ERR_PNPM_GIT_RESOLVE_FAILED`。改走 tarball 解压后再装：

```powershell
Invoke-WebRequest "https://codeload.github.com/mzjqwq/dsh-sidebar-expand-all/tar.gz/refs/heads/main" -OutFile plugin.tgz
tar -xzf plugin.tgz
dsh plugin --profile desktop add C:\path\to\extracted\dsh-sidebar-expand-all-main
```

**2. 相对路径按当前工作目录解析，不是 profile 目录。** 要么在 profile 目录下执行，要么给绝对路径；否则 pnpm 会记下一个指向别处的 `file:`、`link:` 条目，插件永远不会被加载。

最好把要安装的目录放在 profile 之内（`<profile>\local-plugins\<name>`）。放在 `%TEMP%` 或 `.tmp\` 里可以拿来构建，但不要拿它当插件实体的链接目标。

### 怎么确认真的装上了

打开 `C:\Users\<你>\.dsh\profiles\desktop\package.json` 核对两处：

- `dependencies["dsh-sidebar-expand-all"]` 存在
- `dsh.profile.bundles` 里包含 `"dsh-sidebar-expand-all"`

只满足第一条 = 装上了但没挂载；两条都不满足 = 什么也没发生。

## 使用

### 本机页面

DSH 启动后打开：

```
http://127.0.0.1:<当前 DSH 端口>/dsh-sidebar-expand-all
```

页面上能看到当前状态，并点「应用补丁」/「还原官方文件」/「刷新」。

> 安装插件本身**不会**改动任何东西——它只是提供这个页面和这套 CLI。在你点「应用补丁」（或直接跑不带参数的 CLI）之前，`app.asar` 不会被写入。建议先看清楚它要改什么，再应用并重启 DSH。

### 命令行

```bash
node scripts/patch-workspace-expand-all.mjs --check    # 只检查
node scripts/patch-workspace-expand-all.mjs            # 打补丁（幂等）
node scripts/patch-workspace-expand-all.mjs --list     # 列出内置补丁
node scripts/patch-workspace-expand-all.mjs --restore  # 还原官方文件
```

退出码：`0` 正常 · `2` 找不到 asar 或备份 · `3` 内容与 header integrity 不一致（拒绝写入）· `4` 检查发现 header 与实际内容不一致。

### 必须重启

DSH 宿主启动时把每个 client bundle 缓存在内存，`dsh-client-hmr` 对 asar 内文件做 `stat` 得到的还是启动时的值，所以**改 asar 无法热更**。请完全退出 DSH 再重新打开（刷新页面无效）。

## 安全

- 不改文件大小：四处替换全部等长，写完后回读条目内容与 header hash 双重校验。
- 首次写入前把原 `client.js` 与原 asar header 备份到 `~/.dsh/dsh-sidebar-expand-all/.asar-bak/`（可用 `DSH_BAK` 覆盖）。
- 还原时校验备份 header 与备份内容一致后再写回。
- 当前内容与 header integrity 不一致（比如被别的工具改过）时直接中止，不猜。
- 找不到官方片段时报 `unsupported` 并放弃写入，绝不乱替换。

## DSH 升级之后

升级会整体替换 `app.asar`，补丁随之消失，升级后重新点一次「应用补丁」即可。如果新版本源码结构变了、四处原文找不到，状态会变成 `unsupported`，需要按新版 `client.js` 重新定位这四处表达式。

## 随包 SKILL

插件启用时会把同名 skill 安装到 `~/.dsh/skills/dsh-sidebar-expand-all/`，会话里的 agent 可以直接按 SKILL 执行检查 / 应用 / 还原，不必依赖网页。

## 开发

```bash
node --check lib/asar-patch.js
node --check lib/index.js
node scripts/patch-workspace-expand-all.mjs --check   # 只读：补丁是否已应用
node scripts/smoke-plugin.mjs                         # 冒烟：加载两半代码并断言补丁长度可容纳
```

`lib/asar-patch.js` 无依赖，可以脱离插件单独使用。

## 已实测的版本

| DSH 运行时 | 官方 client.js 的 sha256 | 结果 |
| --- | --- | --- |
| `0.2.2-rc.3` | `9695de66…cf9c7` | 四处全部应用，20051 条目 `bad=0` |
| `0.2.2-rc.5` | `9695de66…cf9c7`（完全相同） | 四处全部应用，20056 条目 `bad=0` |
| `0.3.0-rc.1` | `b8a77e44…66227`（269615 B） | 四处全部应用，21414 条目 `bad=0`；锚点按新版重切（`onClick` 块尾变为 `},children:`） |
| `0.4.0-rc.1` | `c249ec61…ccbc9`（302007 B） | 四处全部应用，21821 条目 `bad=0`；水印逻辑区段与 0.3.0 逐字符相同，无需重新推导 |

`client.js` 这个条目在 `0.2.2-rc.3` 与 `0.2.2-rc.5` 之间**逐字节相同**，所以锚点无需重新推导，变的只是 asar 的外围结构。打完补丁后，两版的条目 hash 都是 `dd7909aa…fcfb78`。

`0.3.0-rc.1` 把条目扩大到 269615 B、并把代码重新压成更少的行，所以四处锚点重新定位了一次（表达式相同，块的边界变了）。该版打完补丁的条目 hash 是 `d4578735…facf9`。

`0.4.0-rc.1` 把条目扩大到 302007 B，但四处水印逻辑区段与 `0.3.0-rc.1` **逐字符相同**（水位线常量块、baselines、renderGroup、溢出按钮），所以 0.3.0 的锚点原样可用。该版打完补丁的条目 hash 是 `3db0c250…88c09`。

> **大版本升级要多做一步。** 从 0.3.0 起宿主会校验 `engines.dsh`，不满足就**根本不加载**该插件（`is incompatible with dsh …`、profile startup denies it）。只重切补丁不够——还要把上界放开（本仓库现声明 `>=0.2.1-rc.2 <0.5.0-0`）并升版本号，否则 archive 虽然打了补丁，插件依旧被挡在外面。用 `dsh plugin --profile desktop list` 里 grep `incompatible` 即可确认。

每次的验证项：

- `--check` 四处均报 `patched`
- 条目 `integrity.hash` 与实际内容一致（从未出现 `inconsistent`）
- 打补丁不改条目大小（0.2.2 为 205018 B，0.3.0 为 269615 B，0.4.0 为 302007 B），等长约束成立
- 其余全部条目重新校验干净（`bad=0`）

## 许可

MIT