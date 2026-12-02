# AI Steward Home Assistant Add-on 发布仓

- 当前发布版本：`Beta 0.15.4`
- 仓库地址：https://github.com/fgwjs00/ai-steward-addons
- 运行架构：`amd64`（x86_64 主机） / `aarch64`（ARM64 轻主机）
- 分发形态：Rust + Python 混合加密预构建镜像（本仓库仅含 Home Assistant 商店元数据，不含业务源码）

## 安装方式

1. 打开 Home Assistant -> **设置** -> **加载项 (Add-ons)** -> **加载项商店**；
2. 右上角菜单选择 **仓库 (Repositories)**，添加 `https://github.com/fgwjs00/ai-steward-addons`；
3. 在列表中找到 **AI Steward**，点击安装并按需配置配对与语音选项。

## 版本说明

修复夜间静音时段（22:00-07:00）静默拦截用户凌晨提醒且不补播的缺陷，新增 reminder_bypass_quiet_hours（HA 插件默认开启）及 SmartAgent 到点主动推送与脱敏调度日志；新增自动自签 TLS 供给使默认模式开箱监听 :8245 微信/终端管理面，修复语音模式清空 SA 模型代理与缺文件崩溃问题；同步完成健康检查、登录异步卸载、代理隔离及审计日志 SQL 聚合下推加固。
