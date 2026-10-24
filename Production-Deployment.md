# Production Deployment

## systemd 常驻

```ini
# /etc/systemd/system/rust_frps.service
[Unit]
After=network.target

[Service]
ExecStart=/usr/local/bin/rust_frps -c /etc/rust_frp/frps.toml
Restart=always
RestartSec=3
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

`systemctl enable --now rust_frps`

## TLS 证书

- 服务端 `tls.cert_file` / `tls.key_file` 配置正式证书（Let's Encrypt 等）
- 双向认证：服务端 `tls.trusted_ca_file` + 客户端 `tls.cert_file`，实现 mTLS
- 证书未配置时服务端运行时自签（仅内存），适合测试

## 安全清单

- [ ] `token` 使用强随机值，与原版一致支持 `auth.tokenSource`（file/exec 动态取 token）
- [ ] `allow_ports` 只放行业务需要的端口段
- [ ] 生产开启 mTLS 双向认证
- [ ] 面板/Dashboard 监听 127.0.0.1，经 nginx 反代 + Basic Auth 暴露
- [ ] STCP/XTCP 的 `secret_key` 单独配置，避免直接暴露 TCP 端口

## 带宽与连接

- 全局 `bandwidth_limit` 与代理级带宽限制（令牌桶）
- 连接池空闲超时、优雅关闭（SIGTERM 排空存量连接）
