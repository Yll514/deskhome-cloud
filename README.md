# DeskHome AI · 智能家居云控制台

**公网地址：<https://yll514.github.io/deskhome-cloud/>**

课程项目「DeskHome AI 桌面智能家居中控」的公网控制页面。浏览器打开上面的地址，经 **WiFi → MQTT 公网 Broker → ESP32-S3 → UART → STM32F103C8**，就能直接控制实物用电器：客厅灯（PB10）、卧室灯（PB1）、夜灯（PB0）、风扇（PA0）。页面本身是纯静态单文件，不需要任何后端服务器、不需要电脑常开。

## 控制链路

```
浏览器（本页，GitHub Pages 托管）
   │  WebSocket + MQTT 3.1.1（WSS，wss://broker.emqx.io:8084/mqtt）
   ▼
公共 MQTT Broker（broker.emqx.io）
   │  MQTT over TCP 1883（ESP32 通过 WiFi 自己连出去）
   ▼
ESP32-S3（无屏固件，内嵌 cloud_link 云桥）
   │  UART1：PA9/PA10，DHPC1 行协议
   ▼
STM32F103C8 固件 → 三路 10kHz PWM 实灯 + 风扇 5 档（TB6612）
```

- 设备固定标识（MAC）：`f0:9e:9e:21:58:d0`
- 主题前缀：`deskhome/f09e9e2158d0/v1/`
  - `state`：ESP32 每 2 秒发布一次（retain），内容为 `DHPC1 <seq> OK <72位hex快照>`，含三路灯状态、亮度、风扇档位、温湿度、光照、运行时长
  - `cmd`：页面下发 `DHPC1 <seq> CALL <cmd> <a> <b> <c> <d>`
  - `ack`：STM32 执行后的回执 `DHPC1 <seq> OK|ERR ...`
  - 离线用 LWT：设备掉线时 `state` 自动变为 `DHPC1 0 ERR device_offline`

## 页面能做什么

- 实时卡片：温度、湿度、环境光照、设备运行时长（来自 STM32 真实上报）
- 灯光控制：客厅灯 / 卧室灯 / 夜灯 各自开关 + 1–100 亮度；夜灯支持「手动 / 光敏自动」；上电默认关灯
- 风扇：电源开关、5 档（25% / 40% / 55% / 75% / 100%）、高温自动（室温 ≥ 30.5℃ 开 2 档 40%，≤ 29.5℃ 自动关）
- 一键场景：回家 / 观影 / 睡眠 / 全关
- 操作记录：每条指令都带 STM32 回执确认与耗时（ms），无回执 6 秒超时并报错
- 连接详情：Broker、主题前缀、最后上报时间、指令耗时
- 「高级：自定义 MQTT Broker 地址」：如换用私有 Broker，可在页面里填 `wss://你的broker:端口/mqtt`，保存在浏览器本地（键名 `deskhome_cloud_cfg_v1`）；同时 ESP32 固件里的 Broker 地址也要改成同一个

## 使用与排障

1. **ESP32 必须和手机/路由器在同一 WiFi 且能上外网**（当前联的是手机热点）。ESP32 掉电重启后几秒内会重新连上并刷出状态。
2. 页面顶栏两枚药丸：「云端已连接」= 页面到 Broker 的 WSS 通了；「设备在线」= 最近 7 秒内收到过 ESP32 上报。
3. **设备离线**（页面出现离线横幅）：确认 ESP32 供电与热点开着；ESP32 无屏，可看热点里是否连入了设备。
4. **云端已连接一直灰色 / 重连中**：本机开代理（Clash 等）时，代理常常拦掉 MQTT 的 8084 端口。处理办法任选其一：把 `broker.emqx.io` 设为 DIRECT / 关闭系统代理 / 用手机流量打开页面。
5. 手机端已适配（390×844 无横向溢出）。

## 安全说明（重要）

- 公共 Broker（broker.emqx.io）**没有账号鉴权**，主题按 ESP32 的 MAC 命名，知道地址的人都能读写。这适合课程演示与自家设备，**不要**用来控制门锁、燃气等安全相关设备。
- 页面不含任何密钥、令牌，全部指令只走 MQTT 主题。
- 想更私密：在「高级」里换成带账号密码的私有 Broker（EMQX Cloud / 自建 Mosquitto + TLS），并同步改 ESP32 固件 `cloud_link.cc` 的连接参数。

## 仓库结构

- `index.html`：云控制台全部内容（单文件自包含，内联 CSS/JS/SVG，无 CDN、无外链资源，蓝白科技风）
- `.github/workflows/pages.yml`：推送到 `main` 后自动发布到 GitHub Pages
- `.nojekyll`：关闭 Jekyll 处理，按原样托管静态文件

## 本地文件

本仓库的 `index.html` 与工程里的 `cloud_site/cloud_page/index.html` 保持完全一致；改页面时改工程里那份，再同步到本仓库推送即可。