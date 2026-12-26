# TabletStudyOS（StudyOS v2.2）

基于 **Lenovo TB-J606F（小新 Pad 2020，配手写笔）** 打造的**高一未分科（`3+1+2`）住校生弹性假期 AI 伴学工作站与解题思维训练终端**。通过底层刷机、OwnDroid 单一企业级控制面与统一原生手写架构，将一台普通安卓平板改造为集 **人教版全科数字教材馆、原图直裁单题原生手写闯关台、四轨知识诊断与 L2 破题技巧引擎、刚性透明假期契约看板、返校手抄随身卡与纯净软件生态** 于一体的专属学习设备。

> **核心使命**：不引入任何被动视频网课，聚焦 **「摸清知识情况（诊断）→ 传授解题技巧（题眼/动作/陷阱）→ 辅助形成思维（单步引导 + 独立复验 + 返校手抄卡内化）」**，帮学生跨过校内课堂听懂阈值。

## 核心文档导航

* 👉 **[StudyOS v2.2 顶层产品规划、知识建模与系统架构总纲](./StudyOS_v2_Master_Design.md)**（产品定位、v2.2 架构裁决、三档预期与 Wave 0–4 路线图）
* 👉 **[Wave 0 实机生死验证清单](./Wave_0_Verification.md)**（写业务代码前必过的 6 大硬件/管控/防失联/内存/作业闭环核验项）

## 核心特性概览（v2.2）

* **统一原生画布 + 纸算兼容与作业导出**：基于 **Kotlin 统一原生画布组件（`androidx.ink` + `TOOL_TYPE_STYLUS` 悬停防手掌误触）+ WebView 外围 UI**，一套原生组件同时承载“一屏一题 · 左题干原图右草稿”与人教版教材阅读；允许长计算**纸上算、拍照交**，内置 **A4 题干+笔迹合并导出** 适配学校真实交作业。
* **平板离线自给 + Windows PC 增量生产分离**：平板预装 2 个假期数学基础包与初中前置包，**图片卷/PDF 卷本机直接原图裁剪**、实时流式 AI 不经 PC（PC 关机不影响学习）；仅 `.docx` 渲染后裁图、按周 JIT 教材切片与英文词框 JSON、强推理模型批量预解标准答案由 Windows PC 经 Syncthing（UUID + `manifest.json` 哈希校验）异步完成，彻底保证**理科 0 讲错 + TTFT < 2.5s**。
* **四轨知识诊断、M4 三层口诀卡与 L2 破题引擎**：保留开机 5–10 分钟**拍入现成期中旧卷**快速定大方向；Wave 1 首发 **M4「分科口诀 × 原理 × 参数化轻量交互三层卡」**（20h 封顶先做 ~12 张高频卡，勾口诀必圈材料证据，内嵌 6–8 个离线 PhET 仿真，口诀→空位→闭卷三步渐隐）；Wave 2 试点 **「点拨两周前的自己」**（先独立做新题防剧透，再红笔圈旧稿留短评）；围绕 **五态证据链（`⚪/🔴/🟠/🟢/🌟`）** 与 **「返校 5 分钟手抄随身纸卡」** 打通住校 12 天断层。
* **刚性透明契约与定型纯净软件生态**：保留自主排期、强制 Deadline 与改期原因实时同步 `/brother`（妹妹端完全镜像透明，允许诚实改期不追责）；采用 **OwnDroid（锁版本）独占 Device Owner 单一控制面** + 两步走全机管控 + 停用 ADB 7 天超时 / `sshd` / 离线救援码防变砖；软件池按议会终裁定型（常驻含 `Fossify Paint` 自定义欢迎图与私密 `Fossify Voice Recorder`；休假含微信青少年模式、`Kazumi`、`Voice` 离线音频、`phyphox`、`Organic Maps`、`Simon Tatham's Puzzles`），实行**白名单增一删一冻结纪律**。

## 硬件与系统基线

* **目标设备**：Lenovo TB-J606F（骁龙 662 / 6GB RAM / 128GB ROM / 2000×1200 IPS / 手写笔）
* **底层系统**：LineageOS 20（Android 13，`arm64-bvN-vndklite`，槽位 `_a`）+ Magisk 31.1 Root（槽位 `_b` 保留完整原厂 ZUI 14.0.147 回滚）
* **单一管控与防失联**：OwnDroid（Device Owner，委托权限授权 StudyOS 冻结/解冻微信青少年模式与 Kazumi）+ Tailscale Always-On VPN 接管 DNS + `sshd` 永久密钥 + `adb_allowed_connection_time = 0`
* **本地运行中枢**：Termux 单端口 FastAPI + 原生 `sqlite3`（Wave 1 核心 6+2 表 → 全量 11 域 17 表）+ Syncthing 事务化同步 + `ntfy`

## 规划仓库结构

```text
tablet-study-os/
├── .gitignore                       # 隐私、学情库、教材原件与固件二进制排除规则
├── README.md                        # 项目入口说明
├── StudyOS_v2_Master_Design.md      # v2.2 顶层产品规划、知识建模与架构总纲
├── Wave_0_Verification.md           # Wave 0 实机生死验证清单（6 大关卡）
├── android-shell/                   # Kotlin 统一原生画布（androidx.ink）与 WebView 外壳
├── backend/                         # FastAPI 本地服务端、SQLite 迁移、双轨收卷与流式导学
├── pc-worker/                       # Windows PC 异步生产脚本（.docx 渲染、JIT 教材切片、强推理预解）
├── frontend/                        # 动态假期看板、五态知识图谱、AI 抽屉与 /brother 哥哥端
├── textbooks/                       # 人教版教材元数据与切片脚本（pdfs/ 原件由 .gitignore 排除）
└── firmware/                        # 脱敏后的刷机方案与核验文档（不含任何镜像与私密日志）
```

## 安全与提交红线

严禁提交以下文件或信息至版本库（已通过根目录 [`.gitignore`](./.gitignore) 配置排除）：

* `.env`、模型 API Key、真实 `ADMIN_TOKEN`、Tailscale / 局域网真实 IP、远控 ID/密码
* `*.db` 真实学情数据库、期中成绩原图与个人精确排名、本地备份快照（`mirror/`、`backups/`、`data/user/`）
* 人教版电子教材 PDF 原件（`textbooks/pdfs/`）、试卷与手写笔迹大文件（`papers/`、`uploads/`、`ink_strokes/`）
* 大体积固件二进制文件与日志（`firmware/gsi/`、`firmware/backup/`、`firmware/logs/`、`*.img`、`*.apk`、`*.zip`）
