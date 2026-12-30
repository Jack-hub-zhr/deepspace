# GPU 主机部署（neko + Caddy）

在带 NVIDIA GPU 的云主机上运行 dp.eray.top 原版，通过 WebRTC 串流到 iPad。
neko 的 nvidia-google-chrome 镜像已内置 WebGPU 所需启动参数
（--enable-unsafe-webgpu --use-angle=vulkan --enable-features=Vulkan 等），无需额外配置。

## 要求

- NVIDIA GPU，建议 ≥16GB 显存（RTX 3090/4090、A4000 等）；Vast.ai / RunPod 按小时计费
- NVIDIA 驱动 + nvidia-container-toolkit（平台镜像一般已预装），Docker Compose v2
- 公网 IP；放行 80/tcp、443/tcp、52100/udp、52100/tcp

## 步骤

1. 编辑 docker-compose.yml：两个密码、NEKO_WEBRTC_NAT1TO1 填公网 IP
2. 编辑 Caddyfile：REPLACE-PUBLIC-IP 换成 IP（点改横线，如 203-0-113-7.sslip.io）
3. 启动：docker compose up -d
4. iPad Safari 打开 https://<IP点改横线>.sslip.io，用玩家密码登录
5. 在串流里的 Chrome 打开 chrome://gpu，确认 WebGPU: Hardware accelerated
6. 打开 https://dp.eray.top，游戏内画质设为「性能」
7. 回本仓库把 public/index.html 的 STREAM_URL 改成第 4 步的 https 地址，推送即部署门户

## 进阶 / 排障

- Chrome 启动配置在容器内 /etc/neko/supervisord/google-chrome.conf，可挂载覆盖以追加参数
- WebGPU 不可用时：确认宿主机 nvidia-smi 正常、驱动与容器内 Vulkan ICD 匹配，再查 chrome://gpu
- 网络拦 UDP：已开 52100/tcp（TCPMUX）兜底；仍不行可加 TURN over 443
- 长时间游玩注意 GPU 温度降频；串流已锁 1600x1000@30，游戏内勿开高画质

## 成本

玩完即停实例（按小时计费）；门户与仓库在 Render/GitHub 免费长期保留。
