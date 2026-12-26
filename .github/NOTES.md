# 构建说明（维护笔记）

- workflow：`.github/workflows/build.yml`（push 到 main 或手动 workflow_dispatch 触发）。
- 应用源码不在本仓库逐文件存放：workflow 会先从 `SOURCE_URL` 指定的源码快照 tar.gz 解包（带重试），再 `flutter create .` 补齐图标 / gradle wrapper，然后 `flutter analyze`、`flutter test`、`flutter build apk` / `flutter build ios --no-codesign`。
- 产物同时上传为 Actions artifact 和 GitHub Release 附件（当前 tag `v1.2.0`）：
  - `app-release.apk`（展示名 `adb-remote-v1.2.0.apk`，Android 直装）
  - `adb-remote-unsigned.ipa`（展示名 `adb-remote-v1.2.0-unsigned.ipa`，iOS 未签名，需自签）
- 已知坑（v1.2）：
  - Swift 侧的 Bonjour API 名称是 `NetServiceBrowser` / `NetServiceBrowserDelegate` / `NetServiceDelegate`（不是 NSNetService*）。
  - `flutter create .` 不覆盖已有自定义 `MainActivity.kt` / `AppDelegate.swift` / `Info.plist`。
  - CDN 源码链接刚上传后立即被 GitHub runner 拉取可能瞬时失败，workflow 已加 curl 重试 + 5 次循环。
- 若某个 job 因 GitHub 托管 runner 容量不足失败（提示 `The job was not acquired by Runner of type hosted`），在 Actions 页面点 `Re-run failed jobs`，或再推一个 commit 重新触发（run #8 的 iOS job 即因此失败，Android job 成功）。
