# ESP32-CAM 网页遥控（画面 + 方向键）

一个纯静态网页：用浏览器直接订阅 MQTT 画面，并可以**用方向键远程开小车**；**不用装 App、不用电脑做中继**，手机 4G / 电脑都能用。
配合 ESP32-CAM 固件（`esp32cam-wifi-provisioning` 项目，topic 如 `esp32cam/fd35c4/frame`）。

## 用法（分享给家人）

打开（`#` 后面的内容不会发到服务器）：

```
https://quanxianbanguanitouchedui.github.io/esp32cam-viewer/#topic=esp32cam/fd35c4/frame
```

- 画面：订阅 `topic`（默认 `esp32cam/fd35c4/frame`）。
- 控制：按 **▲前进 / ▼后退 / ◀原地左转 / ▶原地右转 / ■停车**，另有 20~100 rpm 速度滑块（默认 60）。
  - **按住**方向键移动：每 300ms 重发 `car F 60` 等指令；**松手/滑出/切后台/关页面**立即发 `car S`；
  - 指令发到 `cmd` 主题（默认由 `topic` 把 `/frame` 换成 `/cmd`，即 `esp32cam/fd35c4/cmd`）；
  - 板子/固件另有 **1.5 秒无指令自动停车**（网络断了也会停）。
- 可选参数：

| 参数 | 说明 | 默认 |
|------|------|------|
| `topic` | 画面 topic（**必填**） | — |
| `cmd` | 控制 topic | `topic` 的 `/frame` → `/cmd` |
| `broker` | MQTT WebSocket 地址 | `wss://broker.emqx.io:8084/mqtt` |

## 说明

- 页面用 [mqtt.js](https://github.com/mqttjs/MQTT.js)（浏览器版，已打包在本仓库 `mqtt.min.js`）通过 WSS 连公共 broker
  `broker.emqx.io:8084`（路径 `/mqtt`），订阅画面 topic + 向命令 topic 发布 `car ...`。
- ⚠️ **公开链接 + 公共 broker + 固定 topic**：知道链接的人都能看画面、也能开小车。**只分享给信任的人**；
  要更私密可换自建 broker 或给 topic 加随机 token（同时改固件与网页的 topic）。
- 安全：按住才走、松手停、1.5s 超时自动停；页面切后台/关闭也会发停车。首次给家人用建议先低速（20~40 rpm）。
- 画面清晰度/帧率由 ESP32-CAM 固件与网络决定（当前 QVGA 320×240，直连约 0.4~1fps，网络好时 ~1fps）。
- 本地打开：下载本目录，直接双击 `index.html`（在地址后加 `#topic=...`）也可以（调试用）。
- 调试：控制台可用 `window.__cam`（`connected / frames / lastCmd / publish / start / stop`）。

## 部署

仓库已开启 GitHub Pages（`main` 分支根目录），推送即自动更新（约 30~90 秒生效）。
