# Quick Start

## 1. 下载

从 [Releases](https://github.com/qianqianjie-999/rust_frp/releases) 下载 `rust_frp-v0.1.0-linux-amd64.tar.gz`（musl 静态链接，无 GLIBC 依赖，解压即跑）：

```bash
tar xzf rust_frp-v0.1.0-linux-amd64.tar.gz
cd rust_frp-v0.1.0-linux-amd64
```

## 2. 服务端（公网机器）

```bash
./rust_frps -c frps.example.toml
```

最小配置（frps.toml）：

```toml
bind_addr = "0.0.0.0"
bind_port = 7000
allow_ports = ["6000-6100"]   # 必须显式放行代理端口
token = "改成你的强随机token"
```

## 3. 客户端（内网机器）

```bash
./rust_frpc -c frpc.example.toml
```

最小配置（frpc.toml）：

```toml
[server]
addr = "你的公网IP"
port = 7000
token = "与服务端一致"

[[proxies]]
name = "ssh"
type = "tcp"
local_port = 22
remote_port = 6022
```

## 4. 验证

内网 SSH 现在可从公网访问：`ssh user@公网IP -p 6022`

更多代理类型（HTTP/HTTPS/QUIC/WebSocket/STCP/XTCP…）见 [README 的代理类型章节](https://github.com/qianqianjie-999/rust_frp#代理类型)。
