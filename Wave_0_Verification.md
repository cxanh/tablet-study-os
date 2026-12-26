# StudyOS v2.2 — Wave 0 实机生死验证清单

> **核心铁律**：在正式编写任何 Wave 1 业务代码之前，必须在目标设备 **Lenovo TB-J606F（LineageOS 20 + Magisk 31.1）** 上逐项跑通以下 **6 大生死关卡**。任一关卡不通过，必须当场启用对应 Plan B 调整架构，严禁带着未验证的假设开工。

---

## 关卡 1：手写笔硬件事件与防手掌误触实测

**验证目标**：确认 LineageOS 20 GSI 底层是否真实区分手写笔与手指/手掌，以及 `androidx.ink` 在骁龙 662 上的实际跟手度。

- [ ] **1.1 底层内核输入事件检查**（USB 连接 PC，在 PowerShell 中运行）：
  ```powershell
  adb shell getevent -pl
  ```
  用笔尖悬停并轻触屏幕，同时查看实时事件：
  ```powershell
  adb shell getevent -lt
  ```
  * **关注信号**：是否出现 `BTN_TOOL_PEN`、`ABS_PRESSURE`、`ABS_DISTANCE`（悬停）。
- [ ] **1.2 Android 应用层 `MotionEvent` 与 `androidx.ink` 最小 Demo 实测**：
  * 写一个 100 行以内的极简 Kotlin 测试 Activity（引入 `androidx.ink`），屏幕上实时打印 `event.getToolType(i)` 与 `ACTION_HOVER_MOVE`。
  * 实测：**手掌整片压在屏幕右侧写字 3 分钟**，同时尝试用笔悬停靠近屏幕时手掌压屏。
- [ ] **通过标准**：
  * 笔尖稳定上报 `MotionEvent.TOOL_TYPE_STYLUS`（值为 `2`），手掌/手指上报 `TOOL_TYPE_FINGER`（值为 `1`）；
  * 悬停事件正常触发，或笔落墨期间可完全屏蔽手指缩放/平移，手掌压屏 **0 误触、0 画面乱跳**；
  * `androidx.ink` 写连续汉字与数学公式肉眼无明显拖影卡顿。
- **不通过时的 Plan B**：
  * 若 GSI 驱动未上报 `TOOL_TYPE_STYLUS`（把笔识别成手指）：① 先查 LineageOS/小新 Pad 2020 社区是否有现成 IDC/内核触控笔补丁；② 若仍无解，放弃自动笔手分流，改为画布右上角提供一个大号**「🔒 锁定画面（仅书写，禁缩放翻页）」**开关 + 鼓励长计算**「纸上算、拍照交」**。

---

## 关卡 2：OwnDroid Device Owner 绑定与委托冻结实测

**验证目标**：验证单一控制面（OwnDroid 独占 DO、无次级用户、无 `priv-app`、无 `pm hide`）在当前系统上可干净激活并按需冻结/解冻应用。

- [ ] **2.1 前置清洁检查**（设置 DO 前必须确认无其他用户与系统同步账号）：
  ```powershell
  adb shell pm list users
  adb shell dumpsys account | Select-String "Account {"
  ```
  * 若存在次级用户或残留系统账号，先在系统设置中删除（若仍报 `Not allowed to set the device owner`，做好 v1.0 数据备份后执行一次恢复出厂；LineageOS 与 Magisk 不会因恢复出厂丢失）。
- [ ] **2.2 激活 OwnDroid 为 Device Owner 并锁死版本**：
  ```powershell
  adb shell dpm set-device-owner com.bintianqi.owndroid/.Receiver
  adb shell dpm list-owners
  ```
  * 记录当前 OwnDroid APK 版本号并关闭任何应用商店自动更新，离线备份该版本 APK 至 PC。
- [ ] **2.3 实测委托权限与阶段 1 全机桌面隐藏**：
  * 在 OwnDroid 中验证：
    1. 启用禁止安装未知来源、禁止篡改系统时间、禁止恢复出厂；
    2. **确认不启用 `DISALLOW_SAFE_BOOT`**（保留安全模式物理退路）；
    3. 测试 OwnDroid 的委托管理（`DELEGATION_PACKAGE_ACCESS`）授权给测试 App 后，测试 App 能否正常冻结/解冻微信与 Kazumi；
    4. 测试隐藏除学习白名单外的所有非必要 App（保留一个隐藏恢复方式供测试）。
- [ ] **通过标准**：`dpm list-owners` 明确显示 OwnDroid；微信与 Kazumi 可按策略秒级冻结/解冻且数据不丢；重启后策略不失效。
- **不通过时的 Plan B**：
  * 若当前版本的 OwnDroid 委托接口不支持直接调用 `setApplicationHidden` / `setPackagesSuspended`：由 OwnDroid 保持静态底座锁（禁装/禁改时间/禁关 VPN），应用按时段冻结/解冻仍统一经本地 FastAPI（Root 仅这一处单点调度，不分散在多个脚本里）执行，严禁引入多套冲突状态源。

---

## 关卡 3：跨 14 天双周假冷启动 & 远程通道自愈实测

**验证目标**：彻底根除 Android 11+ 默认 **7 天 ADB 授权过期**隐患，并验证冷关机重启后全套远程维护链自动拉起。

- [ ] **3.1 停用 Android ADB 7 天授权超时**：
  ```powershell
  adb shell settings put global adb_allowed_connection_time 0
  adb shell settings get global adb_allowed_connection_time
  ```
  * 确认输出为 `0`（同时在“开发者选项”中核对“停用 adb 授权超时功能”开关已打开）。
- [ ] **3.2 Tailscale Always-On VPN 锁定与 DNS 接管**：
  * 在 OwnDroid 中将 Tailscale 设为 **Always-On VPN + Lockdown（或禁止用户关闭 VPN）**；
  * 确认已卸载/停用 `RethinkDNS`，在 Tailscale 后台配置净网 DNS（如 NextDNS / AdGuard DNS），在平板验证短视频/娱乐域名被拦截且大模型 API、微信、人教版服务正常连通。
- [ ] **3.3 双通道远程维护验证（`sshd` 主通道 + 固定无线 ADB 备通道）**：
  * 验证 Magisk `/data/adb/service.sh` 或 `Termux:Boot` 开机后自动执行：
    1. 固定 TCP ADB 端口（如 `setprop service.adb.tcp.port 5555` + 重启 `adbd`，**仅监听本机或通过 Tailscale 防火墙放行，避免裸露在公共局域网**）；
    2. 拉起 Termux `sshd`（永久公钥登录，永不过期）；
    3. 拉起本地 FastAPI（`uvicorn`）。
  * **实操冷启测试**：彻底关机（Power Off）→ 等 1 分钟开机 → **平板端不点任何按钮、仅解锁进入桌面** → 在 PC 上通过 Tailscale IP 分别执行 `ssh` 登录与 `adb connect <tailscale-ip>:5555` + `scrcpy`。
- [ ] **通过标准**：冷重启 3 次，每次 2 分钟内 PC 均可通过 Tailscale 同时连上 `ssh`、无线 `adb` 与 `scrcpy`，且 `adb_allowed_connection_time` 仍为 `0`。

---

## 关卡 4：断网换 Wi-Fi 密码自救 & 桌面崩溃逃生演练

**验证目标**：验证在“无正常安卓桌面 + 隐藏系统设置 + 专注期冻结微信”状态下，如果家里换了路由器密码或 StudyOS 异常闪退，平板不会在异地变成砖头。

- [ ] **4.1 断网自救演练**：
  * 故意在路由器（或手机热点）修改 Wi-Fi 密码，让平板彻底断网；
  * 在仅开放学习界面的状态下，测试通过 StudyOS 内置的**受限 Wi-Fi 切换入口**（调用 `Settings.Panel.ACTION_INTERNET_CONNECTIVITY` 或 OwnDroid 授权的 Wi-Fi 面板）能否不进入完整系统设置就重新连上新 Wi-Fi。
- [ ] **4.2 异常崩溃与物理逃生演练**：
  * 故意让测试 Launcher 崩溃，验证能否通过预置恢复机制或物理按键进入安全模式/备用桌面；
  * 核对 **槽位 `_b`** 的原厂 ZUI 状态完好未触碰；
  * 记下离线动态救援码方案（例如 TOTP 或按周预置口令）的接入位置，确保二期升级 Lock Task 前已实测过“断网输入救援码解锁”。
- [ ] **通过标准**：断网改密码后，妹妹（不靠哥哥远控）可在 1 分钟内独立连回新 Wi-Fi；测试外壳异常时有确定的本地恢复路径。

---

## 关卡 5：6GB 内存并发保活压力测试

**验证目标**：摸清骁龙 662（6GB RAM）在真实满载使用场景下的内存水位，确保后台 FastAPI 与 Syncthing 不会被 Android `lmkd` 静默杀掉。

- [ ] **5.1 模拟真实重度并发（持续 2 小时）**：
  * 同时开启：**微信**（聊天+看图） + **原生画布/WebView 测试页** + **Termux FastAPI** + **Tailscale** + **Syncthing**；
  * 在屏幕间频繁切来切去、写笔迹、刷网页、传几张 10MB 照片。
- [ ] **5.2 采集内存与杀进程日志**：
  ```powershell
  adb shell dumpsys meminfo
  adb shell logcat -d | Select-String -Pattern "lowmemorykiller|lmkd|Killing"
  ```
- [ ] **通过标准**：2 小时内 Termux FastAPI、Tailscale、Syncthing 均未被 `lmkd` 杀掉；前台手写无明显卡顿掉帧；可用内存（Free + Cached）留有安全余量（建议 > 800MB）。
- **不通过时的 Plan B**：
  * 将 Syncthing 改为**按需触发同步**（仅开机/联网/导入试卷后唤起同步 2 分钟后休眠），不再 24 小时常驻吃内存；
  * 关闭 WebView 多余缓存，限制单页位图分辨率上限（2000×1200 屏无需常驻超过 2× 屏宽的未释放大 Bitmap）。

---

## 关卡 6：学校交作业真实流程核实 & v1.0 资产归位

**验证目标**：在写第一行 Wave 1 代码前，消除最大的产品落地外部变量，并理清工程仓库起点。

- [ ] **6.1 核实学校真实收作业方式**：
  * 直接向妹妹确认：**各科假期纸质/电子卷最终怎么交？**
    * A. 返校必须交纸质手写原卷（需评估是否部分卷子直接在纸上写、只用平板拍错题与 AI 导学）；
    * B. 微信群 / 钉钉 / 小程序拍照上传（需确保 Wave 1 的 **A4 题干+笔迹合并导出 PNG/PDF** 直接满足上传格式）；
    * C. 仅自做自查不收纸质卷（平板原生手写体验收益最大）。
- [ ] **6.2 整理 v1.0 已有代码与脱敏资产**：
  * 将目前散落在平板或本机其他目录的 v1.0 FastAPI 代码、`prompts.json` 与单测脚本脱敏后合入本仓库的 `backend/` 与 `frontend/`；
  * 确认 Windows PC 端的 `.docx` 渲染环境（Microsoft Word 或 LibreOffice + 完整中文字体/公式字体）与 Syncthing 共享目录（`inbox/`、`outbox/`）已就绪；
  * 准备妹妹高一上学期**现成的数学与英语期中旧卷**电子版/照片，作为 Wave 1 冷启动与 50 题离线评测的真实样本。
- [ ] **通过标准**：交作业形式已明确并写入 Wave 1 导出需求；本仓库已接管 v1.0 脱敏代码并可一键跑通原有 73 条单测。

---

## Wave 0 签收结论（全部打勾后填写）

- **测试日期**：`YYYY-MM-DD`
- **通过情况**：`[ ] 6/6 全通，启动 Wave 1` / `[ ] 启用 Plan B（注明条目：______）`
- **备注与实测数据**（手写笔 ToolType、内存峰值、重启自愈耗时）：
  - `...`
