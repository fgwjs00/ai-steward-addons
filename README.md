# AI Steward Home Assistant Add-on 发布仓

- 当前发布版本：`Beta 0.15.6`
- 仓库地址：https://github.com/fgwjs00/ai-steward-addons
- 运行架构：`amd64`（x86_64 主机） / `aarch64`（ARM64 轻主机）
- 分发形态：Rust + Python 混合加密预构建镜像（本仓库仅含 Home Assistant 商店元数据，不含业务源码）

## 安装方式

1. 打开 Home Assistant -> **设置** -> **加载项 (Add-ons)** -> **加载项商店**；
2. 右上角菜单选择 **仓库 (Repositories)**，添加 `https://github.com/fgwjs00/ai-steward-addons`；
3. 在列表中找到 **AI Steward**，点击安装并按需配置配对与语音选项。

## 版本说明

全面兼容 SmartAgent OS 纯 Docker Compose 独立容器部署（无 Supervisor、无公网内网 sa_steward_net）：主机白名单与正则放行 smart_agent_core / smart-agent-core（含下划线）、原生识别并保留 STEWARD_SMARTAGENT_MODEL_URL 与 STEWARD_SMARTAGENT_GATEWAY_URL 环境变量、补齐 status capabilities.proactive_worker 并实现 unbind 递增 pairing_revision 及热停主动通道与设备委派。
