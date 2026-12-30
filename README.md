# ESP32-CAM 网页查看器（MQTT 远程画面）

一个纯静态网页：用浏览器直接订阅 MQTT 画面，**不用装 App**，手机 4G / 电脑都能看。
配合 ESP32-CAM 固件（`esp32cam-wifi-provisioning` 项目，topic 如 `esp32cam/fd35c4/frame`）。

## 用法

打开（把 `#topic=` 换成你的画面 topic；`#` 后面的内容不会发到服务器）：

```
https://quanxianbanguanitouchedui.github.io/esp32cam-viewer/#topic=esp32cam/fd35c4/frame
```

可选参数：

| 参数 | 说明 | 默认 |
|------|------|------|
| `topic` | 要订阅的 MQTT 画面 topic（**必填**） | — |
| `broker` | MQTT WebSocket 地址 | `wss://broker.emqx.io:8084/mqtt` |

## 说明

- 页面用 [mqtt.js](https://github.com/mqttjs/MQTT.js)（浏览器版，已打包在本仓库 `mqtt.min.js`）通过 WSS 连公共 broker
  `broker.emqx.io:8084`（路径 `/mqtt`），订阅 `topic` 后把收到的 JPEG 帧显示出来。
- **只读**：页面只能看画面，不会向设备发送任何命令。
- ⚠️ 公共 MQTT broker + 固定 topic：知道链接/topic 的人都能看到画面。**只分享给信任的人**，不要公开发布；
  要更私密可换自建 broker 或给 topic 加随机 token。
- 画面清晰度/帧率由 ESP32-CAM 固件决定（当前 QQVGA 160×120、约 3 帧/秒，受上行带宽限制）。
- 本地打开：下载本目录，直接双击 `index.html`（在地址后加 `#topic=...`）也可以。

## 部署

仓库已开启 GitHub Pages（`main` 分支根目录），推送即自动更新。
