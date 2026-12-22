# 搜索服务 · DeepSeek Harness 插件

**搜索服务 · 在 DSH 原生插件面板的插件页里管理 `web_search` 和 `web_fetch` 背后的服务商。**

这是一个 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 插件，把
[Kelivo](https://github.com/Chevey339/kelivo) 的「搜索服务」面板搬进 DSH：服务卡片、实时状态、
多 Key 池、账户额度、网页抓取路由，全部使用 Harness 自己的主题。默认管理入口是插件自己的页面：
**插件 → 搜索服务 → `dsh-better-search` 模块**；原来的侧边栏页面则作为独立模块存在，可以在同一个
页面里开关。

<p align="center">
  <a href="https://www.npmjs.com/package/@ds-hu/dsh-better-search"><img alt="npm" src="https://img.shields.io/npm/v/@ds-hu/dsh-better-search?color=2E7DD1"></a>
  <a href="https://github.com/ds-hu/dsh-better-search/blob/main/LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-2E7DD1"></a>
  <img alt="node" src="https://img.shields.io/badge/node-%E2%89%A524.22-2E7DD1">
  <a href="https://github.com/ds-hu/dsh-better-search/blob/main/README.md">English</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/hero-light.png" alt="搜索服务面板：内置 DeepSeek 卡片、已连接的 Tavily 卡片、抓取方式行和通用选项">
</p>

## 能做什么

- **26 家搜索服务商** —— Tavily、Brave、Exa、SearXNG、Perplexity、Serper、智谱、秘塔、博查、豆包、
  Kimi、Jina、LinkUp、Metaso、Ollama、DeepSeek、Kagi、Querit、Grok、StepFun、Firecrawl、
  TinyFish、AnySearch、Parallel、You.com，以及免 Key 的 Bing Local、DuckDuckGo。
- **一家服务一张卡片** —— 添加、编辑、排序、删除、用真实查询测试连接；点一下卡片就把它设为当前
  生效的服务。内置的 DeepSeek 服务以只读卡片呈现，列表始终反映实际可用的服务商。
- **状态一眼可见** —— 已连接 / 连接失败 / 未测试，由一次真实查询测试得出，也可以设置启动时自动测试。
- **一个服务多个 Key** —— 池内轮询使用；Key 以掩码列出，可以逐条查看、删除、批量粘贴，第一个
  始终是主 Key。
- **账户额度** —— 一键向 Tavily 或 LinkUp 查询剩余额度，Tavily 带进度条。
- **网页抓取也能选服务商** —— 跟随当前搜索服务、保留 DSH 官方提供方，或指定 13 家支持抓取的
  服务商之一。
- **不和官方设置打架** —— 在官方「网页搜索」页拨开关时，面板会自动跟随并给出提示，同时保留你选择的
  抓取方式；服务被删除后残留的选择会被自动修复。在官方页选「自动选择」时，面板会说明为什么重新
  钉住一个官方服务商：本插件会注册多个 provider，DSH 的自动选择在这种情形下会报
  `WEB_PROVIDER_AMBIGUOUS`。
- **在 DSH 自己的菜单里有名字** —— 官方「网页搜索与获取」页的服务商菜单会以服务名列出本插件的
  服务，不再是 `better-search/svc_…` 这样的内部 id。
- **原生插件页优先，侧边栏可选** —— 管理页面默认在 **插件 → 搜索服务 → 模块行**。侧边栏入口是一个
  独立模块，有自己的「侧边栏入口」开关（默认开启、即时生效）：关掉它可以让侧边栏保持清爽，插件页
  始终可用。
- **浅色 / 深色** —— 跟随 Harness 主题，没有写死的颜色。

<p align="center">
  <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/hero-dark.png" alt="同一页面的深色模式">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/plugin-config-page.png" alt="插件面板里的插件页：默认管理入口，以及「侧边栏入口」模块开关">
</p>

## 截图

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/fetch-menu.png" alt="抓取方式菜单：跟随、仅官方、或指定服务商"> | <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/edit-dialog.png" alt="编辑弹层：账户用量卡片与多 Key 入口"> |
| **抓取方式** —— 跟随当前搜索服务、保留官方提供方，或指定某个服务商。 | **编辑弹层** —— 账户额度、掩码 Key 字段，以及多 Key 入口。 |
| <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/keys-dialog.png" alt="多 Key 弹层：掩码 Key、主 Key 徽标、查看与删除按钮"> | <img src="https://raw.githubusercontent.com/ds-hu/dsh-better-search/main/docs/screenshots/add-dialog.png" alt="添加弹层：服务商类型选择与对应字段"> |
| **多 Key 轮询** —— 掩码列表、查看、删除、批量粘贴。 | **添加服务商** —— 26 种类型任选，字段随服务商变化。 |

## 安装

**要求**：DSH `0.3.0-rc.4+`（`engines.dsh`）、Node `^24.22.3 || >=26.13.1`。版本不满足时会在
安装/启用阶段被 DSH 的插件版本校验拦住，而不是加载后才失效。

```sh
# npm
dsh plugin --profile web add @ds-hu/dsh-better-search

# 或者直接从仓库安装
dsh plugin --profile web add github:ds-hu/dsh-better-search
```

然后把 bundle 加进该 profile 的 `dsh.profile.bundles`（`$DSH_HOME/profiles/web/package.json`），
重启 `dsh web`：

```json
{ "dsh": { "profile": { "bundles": ["…", "@ds-hu/dsh-better-search"] } } }
```

## 使用

1. 打开侧边栏的 **插件** → **搜索服务** → 点模块行 **搜索服务**。插件自己的页面会打开；
   侧边栏页面是可选的，在同一页的「侧边栏入口」里开关。侧边栏模块开启时，也可以直接点侧边栏的
   **搜索服务** 图标进入同一个管理页面。
2. **+** → 选服务商 → 粘贴 Key → **添加**。
3. 点卡片启用它 —— 内置的 `web_search` 立刻改用这家服务，无需重启。
4. ♥ 测试连接、⚙ 编辑、🗑 删除；拖动卡片调整顺序。
5. 再打开 ⚙ 可以看账户额度、管理 Key 池、填自定义 URL；**抓取方式** 决定 `web_fetch` 由谁执行。

已保存的 Key 不会回显：编辑弹层里 Key 输入框是空的，占位提示「已保存，留空则不修改」。

## 服务商

| 分组 | 服务商 |
|---|---|
| 通用 | Tavily、Exa、LinkUp、Perplexity、Brave、Serper、Jina、Firecrawl、TinyFish、AnySearch、Parallel、You.com、Kagi、Querit、Grok |
| 国内 | 智谱、秘塔、博查、豆包、Kimi、StepFun |
| 模型厂商 | DeepSeek、Ollama |
| 自建 | SearXNG |
| 免 Key | Bing Local、DuckDuckGo |

其中 13 家同时支持网页抓取：Tavily、Exa、LinkUp、Metaso、Ollama、DeepSeek、Jina、Querit、
Firecrawl、TinyFish、AnySearch、Parallel、You.com。

## 卸载与清理

在 `dsh web` 运行中卸载：两个管理入口、HTTP 路由、所有动态 provider 都会被移除，profile 里的两个
服务商字段会恢复原值。服务列表、Key 和侧边栏入口偏好仍会留在 `$DSH_HOME/better-search/`
（这是有意的），需要时再清：

```sh
dsh-better-search status      # 查看存了什么（不会打印 Key）
dsh-better-search clean --yes # 删除整个存储目录
```

`clean` 也会一并清掉遗留的 `*.bak` 文件。如果 dsh 停止运行时删掉了 bundle，下次启动会自动修复
残留的 `better-search/*` 选择，不会让搜索一直报错。

## 文档

- [技术说明](https://github.com/ds-hu/dsh-better-search/blob/main/docs/TECHNICAL.md) —— 插件结构、数据模型、失败模式。
- [Host ↔ 面板契约](https://github.com/ds-hu/dsh-better-search/blob/main/docs/CONTRACT.md) —— JSON API 与面板契约。
- [NOTICE](https://github.com/ds-hu/dsh-better-search/blob/main/NOTICE) —— 第三方归属（服务商 Logo、Kelivo 移植说明）。

## 许可

MIT —— 见 [LICENSE](https://github.com/ds-hu/dsh-better-search/blob/main/LICENSE) 与 [NOTICE](https://github.com/ds-hu/dsh-better-search/blob/main/NOTICE)。各家服务商名称与 Logo 是其所有者的商标，
仅用于标识对应服务。
