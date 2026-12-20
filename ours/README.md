# ours/ — 本项目的自用部署模板（yamabiko 客户端）

本目录是配合 tsubasa 服务端优化后的 yamabiko 客户端配置模板，不含任何密码。
部署一台新服务器时，按 tsubasa fork 的 `ours/README.md` 配好服务端，再复制本目录模板：

1. 复制 `yamabiko.toml.example` 为 `yamabiko.toml`，替换 `CHANGE_ME_PASSWORD`、`YOUR_SERVER_IP`、`YOUR_DOMAIN`。
2. 复制 `yamabiko-socks.toml.example` 为 `yamabiko-socks.toml`（免管理员代理模式，可选）。
3. 把 `yamabiko.exe`、`yamabiko_gui.exe`、`wintun.dll`、`yamabiko.toml` 放同一目录，双击 `yamabiko_gui.exe` → 开始运行（UAC 点是）。
4. 面板导入节点：设置 → 服务器 → 粘贴 `node-links.example.txt` 里替换好的链接。

## 配置要点

| 配置 | 值 | 作用 |
|---|---|---|
| `exits` 端口 | `443` | 服务端 UDP 443-450 + TCP 443 同号 |
| `transport` | `auto` | UDP 优先，8 秒不通自动切 TCP/TLS 443 |
| `tcp-sni` | 你的域名 | TCP 回退时校验 Let's Encrypt 证书 |
| `paths` | `4` | 多路径择优（服务端 8 个 UDP 端口） |
| `max-rate` | `"100M"` | 本机宽带上行，上传流控爬升更快 |
| `hop` | `"30m"` | 定期换会话，降低长 UDP 流被 QoS 的概率 |
| `[obfs] prefix` | `"tls"` | 数据报以 TLS 记录头开头 |
| `route.rules` | baidu/ctrip/huawei 直连 | 避免国内域名被探测误判进隧道 |

## 注意事项

- 不要与 v2rayN 的 TUN 模式同时运行；使用前先退出 v2rayN。
- 多台机器**同时在线**时，每台需要不同的 `tun-addr`（10.9.0.2、10.9.0.3……）；服务端建议配置 `peers` 给每台独立密码，避免共享密码互相干扰。
- TCP/TLS 443 回退能通但速度明显低于 UDP（高丢包下可能只有几十 KB/s），属于保命线；日常由 UDP 承载。
- 链接包含密码，不要提交到公开仓库；本目录模板均为占位符，可安全提交。
