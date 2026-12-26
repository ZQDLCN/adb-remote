# 构建说明（维护笔记）

- workflow：`.github/workflows/build.yml`（push 到 main 或手动 workflow_dispatch 触发）。
- 应用源码不在本仓库逐文件存放：workflow 会先从 `SOURCE_URL` 指定的源码快照 tar.gz 解包，再 `flutter create .` 补齐图标 / gradle wrapper，然后 `flutter analyze`、`flutter test`、`flutter build apk` / `flutter build ios --no-codesign`。
- 产物同时上传为 Actions artifact 和 GitHub Release 附件（`v1.0.0`）：
  - `adb-remote-v1.0.0.apk`（Android 直装）
  - `adb-remote-v1.0.0-unsigned.ipa`（iOS 未签名，需自签）
- 若某个 job 因 GitHub 托管 runner 容量不足失败（提示 `The job was not acquired by Runner of type hosted`），在 Actions 页面点 `Re-run failed jobs`，或再推一个 commit 重新触发。
