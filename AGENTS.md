# AGENTS.md（qBittorrentX）

跨仓库契约以 `Felix2yu/.github` 为准，尤其是 `docs/code-style.md`、`docs/makefile.md`、
`docs/repo-baseline.md`、`docs/dependabot.md`。本仓是自研 Swift 客户端，登记名 `qBittorrentX`，
`lang=swift`。

## 项目概览

原生 macOS qBittorrent WebAPI 客户端（macOS 27+ / Swift 6.4 + SwiftUI，qBittorrent 5.2+）：
任务列表、筛选/排序、任务操作、菜单栏速度与只读的 qbhive「退休账本」检索。工程拆成两个包：
根包 `QBKit` + `qbx` CLI（纯 Foundation，可在只有 CommandLineTools 的机器上编译测试），
以及 `App/` 子包（SwiftUI 壳，需要完整 Xcode）。无 Docker 镜像：`docker` 目标按 `NO_DOCKER` 豁免；
CI 走 `xcode-27` runner（自建 `.github/workflows/ci.yml`），`ci_exempt` 已登记。

## 目录

- `Package.swift`：核心包 `QBKit` + CLI `qbx` + `QBKitTests`
- `Sources/QBKit/`：网络、模型、查询/筛选、同步、存储、归档与支持代码
- `Sources/qbx/`：CLI 子命令（`probe` / `sync` / `list` / `history` 等）
- `Tests/QBKitTests/`：swift-testing 测试（不是 XCTest——CLT 没有 XCTest.framework）
- `App/`：独立 SwiftPM 包（`App/Package.swift`，依赖根包 `path: ".."`）：SwiftUI 界面与 `QBittorrentXUITests`
- `App/build-app.sh`：组装 `.app`
- `.swift-format` / `.editorconfig` / `.gitattributes`：格式基线，由 `Felix2yu/.github` 分发，**禁止手改**
- `Makefile`：统一命令入口

## 命令

```bash
make build        # swift build -Xswiftc -disable-sandbox
make dev          # 运行 qbx CLI（swift run qbx）
make test         # swift test（附 SANDBOX 与 TESTPLUGIN 参数）
make perf         # release 性能测量（--filter 性能测量）
make check-model  # 单独 typecheck AppModel（不 import SwiftUI，可脱离 Xcode 验证并发边界）
make lint         # 编译期类型检查（swift build）
make lint-strict  # 追加 xcrun swift-format lint -r --strict Sources Tests App/Sources App/Tests
make fmt          # xcrun swift-format format -i -r Sources Tests App/Sources App/Tests
make clean        # swift package clean
```

- 不要手敲裸 `swift test`：本机只有 CommandLineTools 时 `libTestingMacros.dylib` 在
  `plugins/testing/` 子目录，Makefile 已固化 `-load-plugin-library`；`SANDBOX` 也必需。
- `App/` 子包只在有完整 Xcode 的机器上编译；本机验证用 `make build/test/check-model`。
- 统一用 `xcrun swift-format`，不要用 `command -v swift-format` 判空。

## Swift 代码约定

- **核心边界**：`QBKit` 内不出现 `import SwiftUI`、`@Observable`、`@MainActor`（`CoreBoundaryTests` 强制）；
  状态经 `actor` + `Sendable` struct + `AsyncStream<Snapshot>` 传给 UI 层。
- 根包对 `QBKit` 开了 `.treatAllWarnings(as: .error)`，警告即失败，不要留下未用变量等告警。
- 密码与 API key 只进 Keychain（account 形如 `"\(url)#password"`），**绝不进 UserDefaults / 日志 / 测试夹具**。
- 完整档首次全量必须显式批准（CLI `--yes`，UI 确认框）；不要去掉这道闸门或让省流量档自动升级。
- 服务端返回 `full_update` 但带着非 0 rid 时必须暂停轮询并说明原因，不要静默重下全量。
- 缩进 4 空格、行宽 120；不要引入强制解包与 `try!`（测试里的 `XCTUnwrap` 不算）。

## 改动后自查

1. `make build`
2. `make test`
3. 改到 AppModel 并发边界时加跑 `make check-model`；改到 `App/` 时在有 Xcode 的机器上编译
4. 新增/修改的 Swift 文件：`xcrun swift-format lint -r --strict Sources Tests App/Sources App/Tests` 不应新增告警
5. 在 `~/Git/.github` 下跑 `python3 scripts/check-repo-hygiene.py qBittorrentX` 与
   `python3 scripts/check-repo-baseline.py qBittorrentX` 保持全绿

## 不要做

- 不要手改 `.swift-format` / `.editorconfig` / `.gitattributes`。
- 不要把 `QBKit` 的纯 Foundation 边界打破；不要把 SwiftUI / 宏依赖塞进根包。
- 不要提交 `.build/`、`*.app` 与派生数据；不要把真实服务器地址、账号、密码或 `qbhive` 令牌写进仓库。
- 不要为了让测试好写而放宽「完整档首次全量需确认」或「仅有 API key 时强制省流量」两条硬约束。
