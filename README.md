# EDOG ESP32-CAM 图传

ESP32-CAM（**OV3660**）固件：本地 MJPEG 预览 + WebSocket 二进制 JPEG 推送到视觉 PC（供 EDOG / 软通动力通晓 RK2206 整机跟随使用）。

主仓库：[Edog_powered_by_rk2206](https://github.com/yangzhiyong3508/Edog_powered_by_rk2206)

## 功能

- HTTP 摄像头服务（控制页 + `:81/stream` MJPEG）
- 后台任务：按目标 FPS 采集 JPEG，经 WebSocket 推到 `backendWsHost:8765`
- `CAMERA_GRAB_LATEST`，减轻积压延迟

## 硬件

- 板卡：ESP32-CAM 系列  
- 传感器：OV3660（代码中有 PID 特殊处理）  
- 供电建议 ≥ 1A，保证 Wi‑Fi 稳定  

## 工程文件

```
ESP32/
├── CameraWebServer.ino    # 主程序：WiFi + WS 上送
├── app_httpd.cpp          # HTTP/MJPEG 服务
├── camera_pins.h
├── board_config.h
└── camera_index.h
```

## 配置（烧录前必改）

在 `CameraWebServer.ino` 中填写：

```cpp
const char *ssid = "YOUR_WIFI_SSID";
const char *password = "YOUR_WIFI_PASSWORD";
const char *backendWsHost = "YOUR_PC_LAN_IP";  // 跑 detect_from_rk3568.py 的电脑
const uint16_t backendWsPort = 8765;
const uint8_t backendTargetFps = 12;           // 建议 8~15，勿盲目 30
```

建议画质（稳优先）：

- `FRAMESIZE_QVGA` 或 `FRAMESIZE_VGA`
- `jpeg_quality` 约 16–20  
- 正式跟随时 **不要** 同时开浏览器 MJPEG 满速拉流  

## 编译与烧录

1. 安装 Arduino IDE 或 PlatformIO  
2. 安装 `esp32` 板支持包  
3. 选择对应 CAM 板型与端口  
4. 编译上传，串口 115200 查看 IP 与 `[Backend]` 日志  

浏览器访问：`http://<cam-ip>/`  
推流目标：`ws://<pc-ip>:8765/`

## 与视觉端对接

PC 运行 [DeepLearning](https://github.com/yangzhiyong3508/DeepLearning) 的：

```bash
python detect_from_rk3568.py
```

- 收流：`8765`  
- 转发给 App：`8766`  

## 安全

- 仓库内 WiFi 密码仅为占位符，请本地修改，勿把真实 SSID/密码 push 回公开仓  
- 可用 `wifi_secrets.h`（已在 `.gitignore` 思路中预留）做本地覆盖  

## 相关仓库

- 视觉：[DeepLearning](https://github.com/yangzhiyong3508/DeepLearning)  
- App：[Application](https://github.com/yangzhiyong3508/Application)  
- 固件：[edog_project_docker](https://github.com/yangzhiyong3508/edog_project_docker)  
