# AGENTS.md — adb-remote

本仓库是「ADB 遥控器」Flutter 应用（Android + iOS，纯 Dart ADB 协议实现）。

## 许可证政策

- 仓库内代码为原创实现（未复制第三方 ADB 实现源码）。
- 仅允许引入 MIT / Apache-2.0 / BSD 类许可证的代码；未知、缺失、GPL / AGPL / LGPL 或专有代码不得复制进本仓库。
- 新增依赖必须是 pub.dev 上可查、许可证为上述兼容类型的包，并在 `pubspec.lock` 中锁定版本。

## Git 与协作规则

- 禁止对 `main` 分支 force-push、`--force-with-lease`、`git reset --hard`、`git clean -fdx`、`--no-verify`，禁止修改 `.git/hooks`。
- 不得把 AI 列为 commit 的 co-author（禁止 `Co-Authored-By: <AI>` 之类 trailer）。
- 不提交任何密钥、token、真实设备地址（IP / 内网域名）或 `.android` 目录内容。
- 敏感路径：`.github/workflows/`、`android/app/build.gradle.kts`、`ios/Runner.xcodeproj/`、`ios/Runner/Info.plist`、`AndroidManifest.xml` —— 修改需单独说明理由。

## Workflow 规则

- 第三方 Action 必须 pin 到完整 commit SHA，并在同一行注释版本号；禁止 `@v3` / `@main` 这类可变引用。
- 禁止 `pull_request_target`；禁止在 `run:` 中内联不可信的用户输入。
- 优先使用 `GITHUB_TOKEN`（由 Actions 注入）与最小 `permissions`；禁止静态 secrets。
