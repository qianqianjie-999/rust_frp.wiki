# FAQ

**Q: 启动报 `port not allowed`？**
服务端 `allow_ports` 默认拒绝一切端口，必须显式配置放行范围。

**Q: 原版 frp 的配置能直接用吗？**
能。camelCase 字段（`serverAddr`/`localIP`/`bindPort` 等）与原版 `[log]` 段均兼容；未知字段默认 WARN，`--strict_config` 下报错。

**Q: 不配置 TLS 证书安全吗？**
控制/数据连接默认加密；未配置证书时服务端运行时生成自签名证书（内存中，不落盘）。生产环境建议配置正式证书并开启 mTLS。

**Q: 支持哪些传输协议？**
TCP / UDP / KCP / QUIC(基于 quinn) / WebSocket / WSS，另可选 wire protocol v2（帧化 + AEAD 控制通道）。

**Q: 怎么确认下载的二进制没被篡改？**
对照 Release 附件中的 `sha256sum.txt` 校验。

**Q: Windows / macOS 能跑吗？**
纯 Rust + rustls 实现，无 OpenSSL 依赖，理论可交叉编译；当前 Release 先提供 linux-amd64 静态产物。
