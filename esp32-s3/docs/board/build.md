# 编译、产物与 OTA 发布

> **本批设备的 USB 口只供电，不能当串口用。**
> 所以本文没有“`idf.py flash` 烧录”这一步。正常升级走后台 OTA；整片烧录只用于售后维修或研发，需要板上的调试串口 / USB-TTL。

使用预编译固件时，从 [ESP32-S3 新思版 v2.0.4 Releases](https://github.com/YuKeeH99/xiaoxin/releases/tag/esp32-s3-v2.0.4) 下载。后台 OTA 使用 `xiaozhi.bin`，板上调试串口整片恢复使用 `meijing-xinsi-2.0.4-merged.bin`。

## 1. 环境准备

- ESP-IDF **5.5.1**
- ESP-IDF Python 环境中的 **ESP-IDF Component Manager 2.5.3**
- Windows / Linux / macOS 均可，Linux 编译更快

安装并激活 IDF：

```bash
# Windows（PowerShell）
C:\Espressif\frameworks\esp-idf-v5.5\export.ps1

# Linux / macOS / WSL
. $HOME/esp/esp-idf/export.sh
```

激活 ESP-IDF 后，用其 Python 环境安装已验证的组件管理器版本：

```bash
python -m pip install "idf-component-manager==2.5.3"
```

旧版组件管理器 2.3.0 在干净构建时可能重新解析依赖，下载与表情组件不兼容的 LVGL 9.6。遇到这个错误时，建议从干净检出开始，并使用上述版本。此工程使用 LVGL 9.2.2。

## 2. 获取源码并选择板型

```bash
git clone https://github.com/YuKeeH99/xiaoxin.git
cd xiaoxin/esp32-s3
idf.py menuconfig
```

需要重新选择板型时，在 `Xiaozhi Assistant` → `Board Type` 中选择：

```text
美好憧憬科技ESP32-S3开发板(新思版)
```

对应配置项为 `CONFIG_BOARD_TYPE_MEIJING_XINSI`。

仓库已经附带验证过的 `sdkconfig`，默认板型就是 `meijing-xinsi`，可以直接按下节配置依赖和构建。新建配置时先执行 `idf.py set-target esp32s3`，再通过 `idf.py menuconfig` 选择新思板和匹配的 16 MB Flash 分区。

## 3. 编译

首次配置会从 ESP-IDF 组件仓库下载依赖（约 470 MB），需要联网。依赖版本记录在 `dependencies.lock`。

从 `esp32-s3/` 运行以下命令。已应用补丁的工作目录可直接运行 `idf.py build`。

```bash
idf.py reconfigure
git apply --check patches/local-component-changes.patch
git apply patches/local-component-changes.patch
idf.py build
```

[组件补丁](../../patches/local-component-changes.patch)保存了原始本地工程的三处修改：

- `78/esp-wifi-connect 2.4.2` 开放声波配网需要调用的方法。缺少此修改时，`afsk_demod.cc` 会因方法是私有成员而编译失败。
- `78/esp-ml307 2.2.0` 增大 WebSocket 接收缓冲。
- `espressif/esp_lvgl_port 2.6.0` 处理 LCD 同步刷屏失败。

重新下载这些组件后需重新应用补丁。

## 4. 编译产物

| 产物 | 路径 | 用途 |
| --- | --- | --- |
| 应用镜像 | `build/xiaozhi.bin` | **OTA 上传用这个** |
| 合并镜像 | `build/merged-binary.bin` | 售后维修 / 研发整片恢复用（需要调试口） |
| 发布包 | `releases/v<版本>_meijing-xinsi.zip` | 内含 `merged-binary.bin`，适合整片恢复 |

> OTA 只能上传 `xiaozhi.bin`（纯应用镜像）。上传 `merged-binary.bin` 会导致升级失败或设备无法启动。

## 5. 一键发布

```bash
python scripts/release.py meijing-xinsi
```

成功后产物位于：

```text
releases/v<版本号>_meijing-xinsi.zip
```

## 6. 修改版本号

当前仓库版本是 `2.0.4`，下面以 `2.0.5` 为例。版本号在根目录 `CMakeLists.txt`：

```cmake
set(PROJECT_VER "2.0.5")
```

**每次发布 OTA 前必须递增**，格式 `x.y.z`，每段都是数字，否则设备比较版本后不会升级。

## 7. 发布 OTA（不用串口）

1. 编译得到 `build/xiaozhi.bin`；
2. 登录小智 AI 后台智控台 `http://<服务器IP>:8002`；
3. 进入 **「OTA 管理」→「固件管理」→「新增」**；
4. 固件类型填 `meijing-xinsi`，版本号填 `2.0.5`，上传 `xiaozhi.bin`；
5. 保存后，设备断电重启，开机请求 OTA 即可升级。

完整字段和版本一致性自查见 [OTA 接口协议](ota.md)；设备端 OTA 地址配置见 [配网与 OTA 地址](provisioning.md)。

## 8. 售后维修：整片恢复（仅调试口）

只有设备无法启动、且板上有调试串口 / USB-TTL 时才需要这一步。普通用户不要操作。

```bash
python -m esptool --chip esp32s3 -p <调试串口> -b 460800 \
  write_flash 0x0 build/merged-binary.bin
```

> 再次强调：本批设备的 USB 口只供电，不能直接用 USB 烧录。上面的 `<调试串口>` 指的是板上引出的调试口，不是 USB 口。

## 9. 调试日志（仅调试口）

如果板子引出了调试串口：

- 波特率：115200 8N1
- 启动日志中可以看到固件版本、板型、网络连接和 OTA 检查过程：

```text
Ota: Current version: 2.0.5
Ota: Current is the latest version
```

没有调试口时，用配网页面、后台日志和设备屏幕状态排查，不要反复尝试 USB 串口。
