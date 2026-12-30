> **⚠️ 遗留方案（已弃用）**：本仓库是早期的「GPU 云主机串流」门户方案。
> 现已改为**纯静态直连方案**：游戏 fork [Jack-hub-zhr/deepspace-pad](https://github.com/Jack-hub-zhr/deepspace-pad)
> 直接部署在 https://deepspace-pad.onrender.com ，在 iPad 浏览器本地以 WebGPU 运行，无需 GPU 云主机。
> 基于 [Eray114514 的 深空 Deep Space](https://github.com/Eray114514/Deep-Space)（MIT + 署名）。

# 深空 · Deep Space 云串流门户

在 iPad Pro M4 上通过浏览器游玩「深空」的云串流方案入口。

> 基于 [Eray114514 的 深空 Deep Space](https://github.com/Eray114514/Deep-Space)（MIT + 署名要求）。
> 本仓库不包含上游游戏代码与素材，仅提供串流门户页与 GPU 主机部署配置。

## 架构

    iPad Safari ──HTTPS/WSS──▶ GPU 云主机
                                ├─ neko（nvidia-google-chrome 镜像，WebRTC 串流）
                                │    └─ Chrome + WebGPU 运行 dp.eray.top 原版
                                └─ Caddy（自动 TLS，sslip.io 域名）
    Render 静态站（本仓库 public/）──门户入口──▶ GPU 主机

- 门户：https://deepspace-pad.onrender.com （Render 免费静态站，不休眠）
- 注：deepspace 子域名已被全平台占用，最终定名 deepspace-pad。
- 游戏本体跑在 GPU 云主机上，Render 不运行游戏、不转发 WebRTC。

## 目录

| 路径 | 说明 |
| --- | --- |
| public/index.html | 门户页（唯一发布目录）。GPU 主机就绪后改其中的 STREAM_URL |
| gpu-host/ | GPU 主机部署件：docker-compose + Caddyfile + 说明 |
| render.yaml | Render Blueprint（可选，仪表盘点选部署即可） |

## 部署

1. Render：New → Static Site → 本仓库，Publish directory 填 public，Build command 留空。
2. GPU 主机：见 gpu-host/README.md（Vast.ai / RunPod 等按小时计费的 NVIDIA 机器）。
3. 主机就绪后把公网 IP 填入 STREAM_URL（https://IP点改横线.sslip.io），推送即自动部署。

## 许可与合规

- 本仓库门户与配置代码：MIT。
- 上游游戏：MIT + 署名（门户页脚已注明并链接原仓库）。
- 上游配乐 assets/audio/ 仅限非商业使用；若本服务涉及商用，需在上游侧替换或移除该目录。
