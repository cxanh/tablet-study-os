# TabletStudyOS

基于 **Lenovo TB-J606F（小新 Pad 2020）** 打造的异地 AI 伴学与个人学情建模系统。通过底层刷机、Root 特权与开源生态拼装，将普通安卓平板改造为防沉迷、可异地陪伴、具备本地 SQLite 个人知识图谱与多模态 AI 导学能力的专属学习终端。

## 核心设计总纲

完整架构、系统级改造方案、开源组件拼装矩阵与 P0 / P1 / P2 施工路线请见：

👉 **[StudyOS v2.0 顶层架构与演进总纲](./StudyOS_v2_Master_Design.md)**

## 硬件与系统基线

* **目标设备**：Lenovo TB-J606F（骁龙 662 / 6GB RAM / 128GB ROM / 2000×1200 IPS）
* **底层系统**：LineageOS 20（Android 13，`arm64-bvN-vndklite`，槽位 `_a`）+ Magisk 31.1 Root（槽位 `_b` 保留完整原厂 ZUI 回滚）
* **运行中枢**：Termux 单端口 FastAPI + 原生 `sqlite3` 本地学情库 + 零框架纯 SVG 横屏前端（PWA）+ `/brother` 异地伴学控制台
* **AI 能力**：GLM 5.3 Flash（含视觉识题），支持外置 `prompts.json` 热重载、场景化模型路由与防套答苏格拉底导学

## 规划仓库结构

```text
tablet-study-os/
├── README.md                        # 项目入口说明
├── StudyOS_v2_Master_Design.md      # v2.0 顶层架构与分期施工总纲
├── backend/                         # FastAPI 本地服务端、SQLite 建模引擎、AI 适配与部署脚本
├── frontend/                        # 平板横屏学习台（PWA）与 /brother 哥哥异地控制台
└── firmware/                        # 脱敏后的刷机方案与核验文档（不含任何镜像与私密日志）
```

## 安全与提交红线

严禁提交以下文件至版本库（本地初始化 Git 时需配置 `.gitignore` 严格排除）：

* `.env`、模型 API Key、真实 `ADMIN_TOKEN`、Tailscale / 局域网真实 IP、远控 ID/密码
* `*.db` 真实学情数据库、本地备份快照（`mirror/`、`backups/`）、实拍取证图与原始日志（`firmware/logs/`）
* 大体积固件二进制文件（`firmware/gsi/`、`firmware/backup/`、`*.img`、`*.apk`、`*.zip`）
