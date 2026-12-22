# MobiPromo CM520-79F ImmortalWrt 25.12.2 云编译固件

基于上游 [immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt)（`v25.12.2` 标签），专为 **MobiPromo CM520-79F**（高通 IPQ4019，512MB RAM，128MB NAND）定制的 **上海电信 IPTV 网关 + 远程连回家** 固件。

> **ROM 零磨损设计**：`sh-tel-iptv-spider` 的状态缓存（`/tmp/sh-tel-iptv-spider/`）、日志以及约 3.5 万条节目单生成的 `epg.xml` / `iptv.m3u` 全部写入 `/tmp/iptv`（512MB 内存 tmpfs），并通过 `/www/iptv -> /tmp/iptv` 软链接提供 `uhttpd` 局域网订阅，**对 128MB NAND Flash 零写入磨损**。

## 预装软件
- **IPTV 满血套件**：
  - `rtp2httpd` + `luci-app-rtp2httpd`（支持 RTP 组播转单播、FCC 快速换台、RTSP 回放转 HTTP）
  - 预置免 MySQL 静态版 [`sh-tel-iptv-spider`](https://github.com/metathrone/sh-tel-iptv-spider)（`/usr/bin/sh-tel-iptv-spider` + 配置模板 `/etc/sh-tel-iptv-spider/config.example.yaml` + `procd` 服务脚本）
  - `udpxy` + `luci-app-udpxy`、`igmpproxy`（备用）
- **远程组网与连回家套件**：
  - `Tailscale`（`tailscale` + `luci-app-tailscale-community` + `kmod-tun`，默认 `fw_mode=nftables`，支持通过 LuCI 界面或命令行接入自建 Headscale 实现异地组网、自动 NAT 打洞与跨网访问 IPTV）
  - `WireGuard`（`kmod-wireguard` + `wireguard-tools` + `luci-proto-wireguard`，带外应急备用）
  - `ddns-go` + `luci-app-ddns-go` 及原生 `luci-app-ddns` + `ddns-scripts-cloudflare`
  - `luci-app-wol`（远程唤醒）、`luci-app-upnp`
- **界面与工具**：`luci-theme-argon` + `luci-app-argon-config`、中文语言包、`curl`、`htop`、`nano`、`tcpdump-mini`

## 刷机方式（兼容 OpBoot）
- **首次通过 OpBoot（`192.168.1.1`）刷入**：下载 Release 中的 `*-mobipromo_cm520-79f-squashfs-nand-factory.ubi` 上传刷写。
- **ImmortalWrt 后台在线升级**：下载 `*-mobipromo_cm520-79f-squashfs-nand-sysupgrade.bin` 在 LuCI `系统 -> 备份与升级` 中刷入。

## 刷机后启用 `sh-tel-iptv-spider`（免 MySQL 静态文件版）
1. 在 LuCI 中配置光猫 IPTV 口对应的 `VLAN 85` 接口与 `rtp2httpd`（监听如 `:5140`）。
2. 复制配置模板并填入上海电信 IPTV 机顶盒账号/MAC/SN/专网 IP：
   ```sh
   cp /etc/sh-tel-iptv-spider/config.example.yaml /etc/sh-tel-iptv-spider/config.yaml
   nano /etc/sh-tel-iptv-spider/config.yaml
   ```
3. 两种运行方式任选其一：
   - **一次性模式（推荐，平时 0 内存占用）**：在 LuCI `系统 -> 计划任务` 中添加：
     ```cron
     15 8,16,23 * * * /usr/bin/sh-tel-iptv-spider -c /etc/sh-tel-iptv-spider/config.yaml -once >/tmp/iptv-spider.log 2>&1
     ```
   - **常驻守护模式**：
     ```sh
     /etc/init.d/sh-tel-iptv-spider enable
     /etc/init.d/sh-tel-iptv-spider start
     ```
4. 局域网播放器（Kodi / APTV / TiviMate / TVBox）直接订阅：
   - M3U：`http://<CM520_IP>/iptv/iptv.m3u`
   - TXT：`http://<CM520_IP>/iptv/iptv.txt`
   - EPG：`http://<CM520_IP>/iptv/epg.xml.gz`（压缩版，另有明文 `epg.xml` 与单日版 `epg-1d.xml.gz`）

## 接入自建 Headscale 异地组网（示例）
```sh
/etc/init.d/tailscale enable
/etc/init.d/tailscale start
# 接入 Headscale（按需通告本机局域网网段，如 192.168.1.0/24；仅作单节点互访可去掉 --advertise-routes）
tailscale up --login-server=https://headscale.rushia.eu.org --accept-routes=false
```

## 云编译策略
- **仅手动触发**（`workflow_dispatch`，无定时编译），支持 `config-check`（快速依赖校验）和 `build`（完整固件编译）。
- **GitHub Releases 仅保留最新制品**，每次发布自动清理旧 Release 与对应 Tag。
