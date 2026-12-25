# ADB 遥控器（adb-remote）

一款用 ADB 协议遥控 Android 电视 / 手机的 Flutter 应用：一套 Dart 代码同时构建 Android 与 iOS。
不依赖 `adb` 可执行文件 —— ADB 协议（CNXN / AUTH RSA / OPEN / WRTE / sync v1 / shell v2）全部用纯 Dart 实现。

## 功能

- 设备：手动添加 `IP:端口`、mDNS 自动发现（`_adb._tcp`）、局域网 5555 端口扫描、多设备保存与切换
- 遥控：方向 / 确定 / 返回 / 主页 / 菜单 / 音量 / 静音 / 频道 / 电源 / 媒体键 / 数字键、文字输入（ASCII 走 `input text`，中文走 ADBKeyboard 广播）、自定义 keycode
- 应用：列表（第三方 / 全部）、启动、强停、卸载、停用 / 启用、清除数据、应用详情（版本 / SDK / 权限）、提取 APK、安装本地 APK
- 文件：浏览、上传、下载、新建文件夹、删除（sync v1）
- 屏幕：截图、实时画面（循环截图刷新，点按画面映射成 `input tap`）、录屏（最长 180 秒）
- 系统工具：设备信息、分辨率 / DPI 调整、动画缩放、重启 / Recovery / Bootloader / 关机、logcat、进程列表、存储与内存、自定义 shell 命令、自定义键码
- 设置：10 个功能开关、ADB 密钥指纹与重新生成（RSA-2048，首次启动在本地生成）

## 构建

```bash
flutter pub get
flutter analyze lib test tool
flutter test
flutter build apk --release        # Android：build/app/outputs/flutter-apk/app-release.apk
flutter build ios --release --no-codesign   # iOS（需 macOS）：未签名 Runner.app
```

GitHub Actions（`.github/workflows/build.yml`）会自动构建并上传：

- `adb-remote-android-apk`：可直接安装的 release APK
- `adb-remote-ios-unsigned-ipa`：未签名 IPA（用自签工具签名后安装）

## 测试

`flutter test` 覆盖：ADB 帧编解码 / shell v2 解析、RSA 密钥（PEM 导入、签名校验、公钥 blob）、sync 协议（真机 LIST 字节样本）、命令构造与输出解析（getprop / dumpsys / battery / df / meminfo / ps）、mDNS 发现、功能开关、设置存储与主要界面流程。

`dart run tool/adb_probe.dart <host[:port]>` 是可对真实设备执行的 19 项冒烟脚本（使用 `~/.android/adbkey`）。
