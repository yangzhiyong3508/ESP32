<div align="center">

# 📷 EDOG ESP32-CAM

**轻量图传前端** · OV3660 · MJPEG · WebSocket JPEG

[![ESP32](https://img.shields.io/badge/ESP32-CAM-000000?style=for-the-badge&logo=espressif&logoColor=white)](https://github.com/yangzhiyong3508/ESP32)
[![Sensor](https://img.shields.io/badge/Sensor-OV3660-00C853?style=for-the-badge)](https://github.com/yangzhiyong3508/ESP32)
[![Stream](https://img.shields.io/badge/Stream-WS%20%2B%20MJPEG-0298C3?style=for-the-badge)](https://github.com/yangzhiyong3508/ESP32)

<p><b>板子虽小，负责把世界实时送到视觉大脑。</b></p>

</div>

---

## ✨ 特性

| | 能力 |
|:---:|:---|
| 🌐 | HTTP 控制页 + `:81/stream` **MJPEG** 预览 |
| 🚀 | 后台任务按目标 FPS 推 **WebSocket 二进制 JPEG** → PC:8765 |
| ⏱️ | `CAMERA_GRAB_LATEST`，优先最新帧、降低积压 |

```mermaid
flowchart LR
  SEN[OV3660] --> ESP[ESP32-CAM]
  ESP -->|MJPEG :81| WEB[浏览器调试]
  ESP -->|JPEG WS :8765| PC[DeepLearning]
  PC --> APP[HarmonyOS App]
```

---

## 🧰 硬件

- ESP32-CAM 模组  
- 传感器：**OV3660**  
- 供电建议 **≥ 1A**（Wi‑Fi 峰值电流别省）  

---

## 📁 文件

```text
ESP32/
├── CameraWebServer.ino   # WiFi + WS 上送
├── app_httpd.cpp         # HTTP / MJPEG
├── camera_pins.h
├── board_config.h
└── camera_index.h
```

---

## ⚙️ 烧录前配置

编辑 `CameraWebServer.ino`：

```cpp
const char *ssid = "YOUR_WIFI_SSID";
const char *password = "YOUR_WIFI_PASSWORD";
const char *backendWsHost = "YOUR_PC_LAN_IP";  // 跑视觉的电脑
const uint16_t backendWsPort = 8765;
const uint8_t backendTargetFps = 12;           // 建议 8~15
```

### 推荐画质（稳 > 炫）

| 参数 | 建议 |
|------|------|
| 分辨率 | QVGA / VGA |
| JPEG quality | 16–20 |
| 跟随模式 | 关掉多余浏览器 MJPEG 满速拉流 |

---

## 🔥 编译烧录

1. Arduino IDE / PlatformIO + esp32 板包  
2. 选对 CAM 板型与 COM 口  
3. 上传后串口 **115200** 看 IP 与 `[Backend]` 日志  

- 预览：`http://<cam-ip>/`  
- 推流：`ws://<pc-ip>:8765/`  

PC 侧：

```bash
python detect_from_rk3568.py   # DeepLearning 仓库
```

---

## 🔒 安全

仓库内 WiFi 仅为占位符。真实密码请只放本地，勿 push 到公开仓。

---

## 🔗 相关仓库

| 端 | 链接 |
|----|------|
| 主仓 | [Edog_powered_by_rk2206](https://github.com/yangzhiyong3508/Edog_powered_by_rk2206) |
| 视觉 | [DeepLearning](https://github.com/yangzhiyong3508/DeepLearning) |
| App | [Application](https://github.com/yangzhiyong3508/Application) |
| 固件 | [edog_project_docker](https://github.com/yangzhiyong3508/edog_project_docker) |

<div align="center">

📡 小带宽 · 低延迟 · 帧要新不要堆

</div>
