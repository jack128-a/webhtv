# T-001-port — 扫码功能移植到 jack128-a/webhtv main

## Recovery anchor

- 目标：把 T-001 扫码功能（配置弹窗扫码填入地址）从本地快照移植到 jack128-a/webhtv 的 main 分支。双 flavor（mobile + leanback）配置弹窗加扫码按钮，复用已有 ScanActivity；种子地址、播放、推送、同步、投屏等现有行为一律不动。
- 验收标准：双 flavor 都有扫码按钮；无权限时点扫码会申请权限，拒绝后弹提示不崩；无摄像头设备弹“不支持扫码”不崩；扫到合法 http/https 地址填入输入框并提示；取消/空结果什么都不做；点“完成”仍走原有 saveConfig 路径；Config.java 第 25 行种子地址不动。
- 计划状态：移植说明已读 → 前提逐项核实通过 → 实施中 → 待 guard finish 提交 + 打恢复标签 → 待验收。构建验证走 GitHub Actions（workflow_dispatch 手动触发）。
- 当前文件/符号：见下方“改动清单”。关键复用点与本地 T-001 相同：`ScanActivity`（双 flavor 已有，QR-only，返回 Intent extra `"address"`）、`zxing-android-embedded:4.3.0`（已接入）、`remote_trust_scan_server` / `remote_trust_scan_unavailable` / `remote_trust_scan_filled`（三语已有）。
- 基线：jack main `6a9db640f593ba7cf6474b0a1f35bd24d57a1d56`（seed config URL: switch to jsDelivr mirror）。
- 未验证的改动：本机无 Java、无 Android SDK，无法本地编译；构建验证走 GitHub Actions（由验收方安排打 APK 时验证）。
- 未决风险：
  1. 扫到非 http(s) 二维码时，ScanActivity 自身的 http-only 过滤会直接忽略、不返回，ConfigDialog 收不到结果、弹不出报错（与同步/投屏扫码行为一致）。ConfigDialog 内的非 http 校验只是安全网。见原文档“已知偏差”。
  2. 回调用原始类型 `ActivityResultCallback`（无泛型）以避免 javac 生成桥接方法；能否编译通过需 Actions 构建验证。
  3. 本次克隆是 `--filter=blob:none` 的稀疏检出（只取了目标文件），工作区其余文件均未检出；提交只含 8 个清单文件，其余树内容与 HEAD 一致（index 已与 HEAD 同步后只 add 清单文件）。
- 下一步唯一动作：guard finish 提交 + 打恢复标签，然后向验收方回报；APK 构建由验收方安排。

## 移植来源

- 原实现：本地快照（silent1566/webhtv `3f469e2`）上的 T-001，提交 `7a8941cb8b28cfe510d02c5a9b6f5a20ebeebb90`，任务文档 `~/workspace/tvbox-build/extract-opencode/webhtv-src/docs/T-001-qr-scan-config.md`（设计评审、基线偏差、移植说明、已知偏差、回调与桥接方法说明均在该文档）。
- 本移植照搬原实现的 Java 逻辑与文案，只按 jack main 的简化版 ConfigDialog / 布局做了锚点与样式适配（见“与本地版不同的地方”）。

## 移植前提核对（jack main，2026-12-06 22:4x CST 逐项核实）

- `Config.java:25`：`DEFAULT_URL = "https://cdn.jsdelivr.net/gh/jack128-a/tvbox-config@main/box.json"`，不碰。
- `ScanActivity`：双 flavor 完全相同，`setResult(RESULT_OK, Intent extra "address")`。
- zxing：`gradle/libs.versions.toml:58-59,140-141`（4.3.0 + core 3.5.4），`app/build.gradle:194,197,199` 已接入。
- 双 flavor manifest 均有 CAMERA 权限、`android.hardware.camera` uses-feature、`ScanActivity` 注册。
- 三条复用文案（`remote_trust_scan_server` / `remote_trust_scan_unavailable` / `remote_trust_scan_filled`）三语齐全。
- `ic_remote_scan` 存在（`app/src/main/res/drawable/ic_remote_scan.xml`）。
- `dialog_config_hint` 行号：values:1136、zh-rCN:1133、zh-rTW:1117。
- 工作流：`.github/workflows/android-release.yml` 只有 `workflow_dispatch` 触发（无 push 触发），手动选分支跑；构建 4 个 release APK（mobile/leanback × arm64_v8a/armeabi_v7a），先跑 danmaku 单测，成功后建 GitHub Release（tag `v<versionName>-yyyyMMddHHmm`，须未存在）并上传 artifacts（保留 30 天）。

## 与本地版不同的地方

1. leanback 布局无焦点链：jack main 的 leanback `dialog_config.xml` 没有任何 `nextFocus*` 属性，扫码按钮不补焦点链（本地版补的那 4 条 nextFocus 不适用）。
2. 按钮描边颜色：本地版用 `?attr/colorOutline`；jack main 的相邻按钮用 `@color/dialog_outlined_button_stroke`，移植改用后者，与相邻按钮一致。
3. 接线锚点：mobile 为 `binding.choose.setEndIconOnClickListener(this::onChoose);` 之后；leanback 为 `binding.choose.setOnClickListener(this::onChoose);` 之后。jack main 无 `chooseDir`，无 `addresses`。
4. jack main 上没有 `testMobile` 源码断言测试，无钉住字符串要守；但仍核对 `binding.scan` 与布局 id 一致。

## 改动清单

1. `docs/T-001-qr-scan-config-port.md`：本文件。
2. `app/src/mobile/java/com/fongmi/android/tv/ui/dialog/ConfigDialog.java`：加 6 个 import；`initEvent` 接 `binding.scan.setOnClickListener(this::onScan);`；加 `onScan` / `onScanAddress`（填 `binding.url`）；文末加 `scanLauncher` / `cameraPermissionLauncher` 与具名回调类 `ScanResultCallback` / `CameraPermissionCallback`（原始类型 `ActivityResultCallback`）。
3. `app/src/leanback/java/com/fongmi/android/tv/ui/dialog/ConfigDialog.java`：同上（填 `binding.text`）。
4. `app/src/mobile/res/layout/dialog_config.xml`：URL 输入框（`@+id/choose`）闭合后、底部按钮行之前插入扫码按钮 `@+id/scan`（OutlinedButton，图标 `@drawable/ic_remote_scan`，文案 `@string/remote_trust_scan_server`）。
5. `app/src/leanback/res/layout/dialog_config.xml`：底部按钮行 choose 与 positive 之间插入扫码按钮 `@+id/scan`（同款式、同 weight=1）。
6. `app/src/main/res/values/strings.xml`、`values-zh-rCN/strings.xml`、`values-zh-rTW/strings.xml`：各加两条（放 `dialog_config_hint` 之后）：
   - `dialog_config_scan_camera_required`：EN "Scanning needs camera permission" / zh-CN "扫码需要相机权限" / zh-TW "掃碼需要相機權限"
   - `dialog_config_scan_invalid_url`：EN "Scanned content is not a valid http/https URL" / zh-CN "扫到的不是有效的 http/https 地址" / zh-TW "掃到的不是有效的 http/https 網址"
7. 不改：`gradle/libs.versions.toml`、`app/build.gradle`（依赖已在位）、`AndroidManifest.xml`（权限/uses-feature/Activity 注册已在位）、`Config.java`（种子地址不动）、`ScanActivity.java`（共享行为不动）、播放/推送/同步/投屏相关代码。

## 验证

- 本机无 Java、无 Android SDK，无法本地编译；构建验证走 GitHub Actions（验收方安排打 APK 时验证）。
- 本地复核（实施后逐项跑）：
  - 5 个 XML 全部解析通过；
  - 双 ConfigDialog 大括号/圆括号/方括号差值均为 0；
  - 无新增匿名内部类；无泛型回调（`implements ActivityResultCallback<` 为零）；
  - 布局 id 核对：双 flavor 布局含 `@+id/scan`，Java 引用的 `binding.scan`、`binding.url`/`binding.text` 与布局一致；
  - 文案核对：新增两条 string 在 values/values-zh-rCN/values-zh-rTW 三处齐全，复用的三条旧 string 未动；
  - `git status` / `git diff --stat` 确认只改 8 个清单文件，无无关文件（稀疏检出下其余文件显示为未检出删除，不计入提交）。

## 验证结果（实施后填写）

- `git status --porcelain`（限 8 个清单文件）：恰好 7 改 + 1 新文档，无无关文件；`git diff --stat`：7 文件、153 行新增、0 删除（mobile ConfigDialog +53、leanback ConfigDialog +53、mobile 布局 +14、leanback 布局 +27、三语 strings 各 +2）。
- 5 个 XML 全部解析通过（ElementTree）；双 ConfigDialog 大括号/圆括号/方括号差值均为 0（先去字符串再去注释的计数）。
- 无新增匿名内部类（新增行中 `new Xxx() {` 为零）；无泛型回调（`implements ActivityResultCallback<` 为零）。
- 布局 id 核对：双 flavor 布局含 `@+id/scan`，Java 引用的 `binding.scan` 与布局一致；mobile 填 `binding.url`、leanback 填 `binding.text`；`binding.url/text.setText` 触发的 `detect()` 对整串 `https://…` 不误触发补全（仅全文恰为 `h`/`f`/`a` 时才补全）。
- 文案核对：新增两条 string 在 values/values-zh-rCN/values-zh-rTW 三处齐全，复用的三条旧 string 未动。
- 完整 diff 已通读：双 ConfigDialog、双布局、三语 strings 的改动与清单一致；Config.java 未动（`git diff --quiet` 通过）。
- 未编译：本机无 Java、无 Android SDK；构建验证走 GitHub Actions。
- 与本地版不同的地方已落实：leanback 布局无焦点链（未补 nextFocus）；按钮描边用 `@color/dialog_outlined_button_stroke`（与相邻按钮一致，本地版用 `?attr/colorOutline`）。
