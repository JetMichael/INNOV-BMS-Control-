## INNOV BMS / INNOV BMS 电池管理

### App Description / 应用描述
INNOV BMS is the companion app for INNOV lithium battery packs. It connects over Bluetooth Low Energy to the pack's Bluetooth bridge module and shows what the battery management system is actually reporting — pack voltage, current, state of charge, cell voltages, temperatures and protection events — refreshed every second, with no estimates and no placeholder numbers. Authorised service personnel can also update the firmware of the connected pack from the same connection.
INNOV BMS 是 INNOV 锂电池组的配套应用。通过低功耗蓝牙连接电池包的蓝牙桥接模块，显示电池管理系统真实上报的数据——电池组总电压、电流、SOC、单体电压、温度与保护事件——每秒刷新，没有估算，也没有示例数字。授权的维护人员还可以在同一个连接上为所连电池包升级固件。

### Main Features / 主要功能
- Live dashboard: pack voltage, current and SOC, refreshed every second / 实时仪表盘：电池组电压、电流与 SOC，每秒刷新
- Cell detail: individual cell voltages and balancing status / 电芯详情：单体电压与均衡状态
- Thermal view: cell and pack temperatures, delta and average / 温度视图：电芯与电池组温度、温差与平均值
- Protection events: over-voltage, under-voltage, over-current, over-temperature, MOS state / 保护事件：过压、欠压、过流、过温与 MOS 状态
- Device list: scans nearby INNOV packs (broadcast name "INV-") with signal strength / 设备列表：扫描附近的 INNOV 电池包（广播名 "INV-"），显示信号强度
- Firmware update: on-site upgrade of the connected pack over the same Bluetooth link, with per-packet progress and verification / 固件升级：在同一条蓝牙链路上现场升级所连电池包，逐包进度与校验
- Resumable selection: the last firmware file is remembered, so upgrading a second pack does not require picking it again / 选包记忆：记住上次选择的固件，给第二个电池包升级时无需重新选择
- Bilingual interface with a one-tap switch / 中英文双语界面，一键切换
- Temperature unit switch: °C / °F / 温度单位切换：°C / °F
- No account, no cloud, no network traffic / 无账号、无云端、无任何网络通信

### Administrator Access / 管理员访问
The firmware update page is hidden by default and is reserved for authorised service personnel; it is unlocked with a local passcode (it is not an online account). The unlocked state is kept in memory only and is discarded when the app is closed.
固件升级页面默认隐藏，仅面向授权的维护人员，通过本机口令解锁（它不是在线账号）。解锁状态只保存在内存中，关闭应用即失效。

### Technical Info / 技术信息
- Version: 3.51 (build 51) / 版本：3.51（build 51）
- Framework: native — Android: Kotlin + WebView; iOS: Swift + WKWebView / 开发框架：原生 —— Android 用 Kotlin + WebView，iOS 用 Swift + WKWebView
- Third-party dependencies: none / 第三方依赖：无
- Networking: none — no HTTP, no WebSocket, no analytics / 网络通信：无 —— 不发 HTTP、不发 WebSocket、无统计
- Bluetooth: BLE GATT, service 0xFFE0 (write 0xFFE1, notify 0xFFE4); firmware update service 0xFEE0/0xFEE1 / 蓝牙：BLE GATT，服务 0xFFE0（写 0xFFE1，通知 0xFFE4）；固件升级服务 0xFEE0/0xFEE1
- Local storage: app sandbox only — language/unit preferences and the last selected firmware file / 本地存储：仅应用沙盒 —— 语言/单位偏好与上次选择的固件文件
- Notifications: none / 通知：无
- Supported OS: iOS 16.0+ / Android 8.0+ (API 26) / 支持系统：iOS 16.0+ / Android 8.0+（API 26）

### Requirements / 使用前提
An INNOV battery pack carrying the Bluetooth bridge module (broadcast name starting with "INV-") is required. Without a pack, the app only shows an empty "NO DATA" state, and Bluetooth does not function in the simulator — the app must be used on a physical device.
需要带蓝牙桥接模块的 INNOV 电池包（广播名以 "INV-" 开头）。没有电池包时，应用只显示 "NO DATA" 空态；模拟器不支持蓝牙，必须在真机上使用。

### Contact Support / 联系支持
Email: microidea@163.com / 邮箱：microidea@163.com

### Copyright / 版权
© 2026 INNOV Technologies Company Ltd / © 2026 天津英诺微科技有限公司
