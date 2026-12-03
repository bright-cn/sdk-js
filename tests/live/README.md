# Bright Search：包含 40 个用例的实时目录

该目录改编自 2026-11-12 检查的 Python 项目 `tests/live/bright_search_cases.json`。其源文件哈希值和改编内容均记录在 JSON 文件中。运行器仅在预检期间使用虚拟传输测试已构建的 JavaScript SDK；显式使用 `--live` 运行时，则使用真实的公共客户端。两条路径均使用 `search.business.companies()`、`search.business.people()` 和 `search.ecommerce.products()`，与 Python 命名空间分组一致。

| 分组 | 用例数 | 一次完整运行中的 HTTP 尝试次数 |
| --- | ---: | ---: |
| 冒烟测试 | 7 | 7 |
| 边界测试 | 5 | 4 |
| 扩展测试 | 28 | 23 |
| 全部 | **40** | **34** |

这 40 个用例包含 30 个预期成功的页面、4 个预期的 HTTP 400 响应，以及 6 个本地验证用例。本地负向用例会阻止 HTTP 分派，因此验证回归会在不发送请求的情况下失败。其他用例会在分派前强制检查预期端点、POST 方法以及 SDK 的单次尝试策略。请求硬上限默认为 40；不存在重试或重复循环。

## 与 Python 的差异

- 三个 Python 同步用例会在 JavaScript 中测试 CommonJS 客户端。其他用例使用 ESM。此 SDK 提供异步 JavaScript 方法。
- 此处 201 个字符的自然语言查询预期会返回远程 HTTP 400。由于指南未定义 Unicode 计数单位，JavaScript SDK 会原样转发字符串。与 Python 的 33 次相比，这会增加一次 HTTP 尝试。
- 目录中的 `ecommerce` 类别会调用 `client.search.ecommerce.products()`，后者以 `/search/ecommerce` 为目标；其默认数据源为 `retail_products_live`。
- HTTP 400 是带有 HTTP 上下文的 SDK `ValidationError`。运行器会将该远程错误与不含响应上下文的本地 `ValidationError` 区分开来。

当前的[分页约定](https://docs.brightdata.com/products/business-search/pagination)要求 Instant 和 Smart 提供 `offset + limit <= 100`。Ludicrous 允许偏移量为 1000、限制数为 100。这些有效边界及其无效组合均包含在目录中。Python 项目 11 月 11 日的报告也提供了数据源/端点变更的证据：较早的电商用例返回 HTTP 400，随后成功的 `/search/ecommerce` 用例返回了 `retail_products_live`。

## 运行

请使用已安装 Undici 支持的 Node 补丁版本（该实现在 Node 22.23.4 上完成验证），并先进行构建：

```sh
npm run build
node tests/live/run-bright-search.mjs
```

第二条命令会验证并预览全部 40 个用例，不会创建经过身份验证的客户端，也不会发起 HTTP 调用。构建冒烟测试仅使用 localhost。

使用 SDK 的常规环境变量/CLI 凭据执行一次完整的实时运行：

```sh
node tests/live/run-bright-search.mjs --live --max-requests 40 --keep-going
```

`--keep-going` 会在发生意外的约定/服务器故障后继续记录后续场景。身份验证失败（401/403）和速率限制（429）始终会终止运行。不会进行重试。如果不使用 `--keep-going`，首次意外失败就会终止运行。上限适用于 HTTP 分派尝试次数，包括网络结果不明确的尝试，而不仅仅是已观察到的响应。调用会按顺序执行，每次间隔 500 毫秒。不包含调试/基准测试控制项和无关的 SDK 服务。

可使用 `--group smoke`、`--group edge`、`--group extended` 或重复的 `--case ID` 参数选择部分用例。`--timeout-ms` 默认为 30000，`--delay-ms` 默认为 500。每次调用都是一次具有新预算的新运行；先运行子集再运行完整目录会产生额外请求。

## 结果

报告会写入 `tests/live/results/` 中带有新时间戳的文件（被 Git 忽略），或新的 `--output PATH`。现有报告绝不会被覆盖。每个用例结束后以及关闭时都会为报告创建检查点，包括失败情况。报告包含请求 ID、状态、延迟、返回的字段名、计数、覆盖率、分页、用例定义、配置哈希值，以及 SDK/Git/运行时元数据。报告不包含实体记录，并会在保存前从字符串中遮盖已配置的 API 令牌。

计数会区分 40 个已选用例、已分派请求、已观察到的 HTTP 响应和本地验证通过次数。空页面和部分覆盖情况仍会显示。缺少预期字段时会产生一条不带限定条件的说明；未达到最低记录数预期则会被视为失败。用例计时包括网络、提供商处理和 SDK 处理耗时；40 个不同用例并不等同于同一延迟指标的 40 个样本。这里不对百分位数、SLA、固定记录或稳定的跨页顺序作出任何声明。

`tests/integration/` 中现有的 12 个可选集成测试涵盖 5 个 SERP 场景、4 个网络解锁器场景和 3 个爬虫场景。它们会保持独立：用 Bright Search 用例替换它们将导致这些其他功能失去测试覆盖。常规的 `npm test` 运行不会执行此实时运行器。
