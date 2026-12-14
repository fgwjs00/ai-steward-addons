# Changelog

## 0.15.6 (2026-12-14)

- 全面兼容 SmartAgent OS 纯 Docker Compose 独立容器部署（无 Supervisor、无公网内网 sa_steward_net）：主机白名单与正则放行 smart_agent_core / smart-agent-core（含下划线）、原生识别并保留 STEWARD_SMARTAGENT_MODEL_URL 与 STEWARD_SMARTAGENT_GATEWAY_URL 环境变量、补齐 status capabilities.proactive_worker 并实现 unbind 递增 pairing_revision 及热停主动通道与设备委派。
