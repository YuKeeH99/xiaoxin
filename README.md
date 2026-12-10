# 小新 · AI 桌面客服搭子

这个仓库收录小新的 ESP32-S3 和移远 EC800M 两套固件工程。请先确认手上的硬件版本，再选择对应目录和升级方式。

| 硬件 | 源码 | 开发指南 |
| --- | --- | --- |
| ESP32-S3 新思版 | [esp32-s3/](esp32-s3/) 中的完整 ESP-IDF 工程、板级驱动、资源与配网工具 | [编译与 OTA](esp32-s3/docs/board/build.md) · [设备配网](esp32-s3/docs/board/provisioning.md) |
| EC800MCN_LE Cat.1 | [ec800m/](ec800m/) 中的 `venus` 产品层、板级驱动、协议、资源与 SDK 集成脚本 | [编译](ec800m/docs/build.md) · [SDK 集成](ec800m/integration/README.md) · [QFlash 烧录](ec800m/docs/flashing.md) |

## ESP32-S3 开发环境

1. 按[乐鑫 ESP-IDF v5.5.1 安装指南](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/get-started/index.html)安装构建工具和 ESP32-S3 工具链，再在终端激活 ESP-IDF 环境。
2. 获取源码并编译。已随源码提供新思板的示例 `sdkconfig`，使用 ESP32-S3、`CONFIG_BOARD_TYPE_MEIJING_XINSI` 和 16 MB 分区表。

   ```bash
   git clone https://github.com/YuKeeH99/xiaoxin.git
   cd xiaoxin/esp32-s3
   idf.py build
   ```

3. 首次构建从乐鑫组件仓库下载依赖，版本见 `dependencies.lock`。OTA 使用 `build/xiaozhi.bin`。整片恢复需要板上调试串口，详见编译与 OTA 指南。

## EC800M 开发环境

克隆仓库后，可以查看和修改 EC800M 的产品层源码。**编译应用需要另备匹配的 QuecOpen SDK。制作可供 QFlash 使用的整机包，还需要产品对应的原版底包。** 两项材料分别用于构建应用和保留设备原有的分区及底层镜像。

| 材料 | 原始项目资料中的相对路径 | 用途 |
| --- | --- | --- |
| EC800M SDK 与 Windows 工具链 | `yiyuan-code/ql-sdk/` | 编译产品层，生成应用镜像 |
| A01SV08 原版烧录底包 | `yiyuan-code/firmware/ec800m-a01sv08/EC800MCNNR01A01SV08_DTN.zip` | 原版回滚及制作同版本 QFlash 烧录包 |
| QFlash 7.9 | `QFlash_V7.9_CN/` | 在 Windows 上向匹配的设备写入整机包 |

手上只有 GitHub 源码时，SDK 可从移远资源中心或方案商获取。原版底包请向设备方案商索取完整文件名对应的版本，并按[烧录说明](ec800m/docs/flashing.md)核对校验值。

1. 从[移远资源中心](https://developer.quectel.com/resource-download?pid=147&cid=16)或设备方案商获取适用于 `EC800MCN_LE` 的 QuecOpen C SDK。此工程对应固件基线 `EC800MCNNR01A01SV08_DTN` 和 SDK `LTE01R06A17_C_SDK_A`。
2. 在 Windows 上准备 SDK 自带的 ARM GCC 9.2.1 / Gnumake。编译内核需要 ARM Compiler 5 和从 Arm 或单位许可证管理员取得的有效授权。QFlash 和 USB 驱动从移远或方案商获取。
3. 按 SDK 集成指南把 `ec800m/venus/` 放到 SDK 的 `ql-application/threadx/venus/`，配置父级 Makefile 与链接脚本，然后在 SDK 根目录运行：

   ```bat
   build.bat app clean
   build.bat app
   ```

4. 烧录前确认板型、固件尾缀和 Wi-Fi 模组版本。通过设备方案商获取匹配的完整烧录包，按 QFlash 指南操作。

## 后台、密钥和设备配置

- **后台地址**由小智后台服务提供方给出。自建后台时按[后台部署与配置](esp32-s3/docs/board/backend.md)获取自己的 OTA 地址。ESP32-S3 在设备配网的「高级选项」填写。EC800M 按[协议说明](ec800m/docs/protocol.md)配置。
- **Wi-Fi 密码**在设备配网页面或 EC800M 的配网流程中输入。设备绑定码由设备和后台生成。
- **模型 API Key 和访问令牌**从自选模型服务商的控制台生成，填入自己部署的后台配置。后台服务密钥由部署方生成，按后台教程在相关服务间配置。示例里的 `<ARK_API_KEY>`、`<MINIMAX_API_KEY>`、`<TOKEN>` 都需要按实际服务替换。保存实际值的配置文件请放在本地或部署环境中。

## 文件来源和许可

GitHub 提供两套工程的源码和开发说明。本仓库未发布预编译的 ESP32-S3 OTA 镜像、EC800M 整机镜像或原版底包。

两套工程分别沿用 [leyy-xxesp](https://github.com/YuKeeH99/leyy-xxesp) 和 [leyy-xxyy](https://github.com/YuKeeH99/leyy-xxyy) 的公开基线，快照分别为 `dbd673f` 和 `0e8af26`。工作目录中的编译缓存、SDK、工具链、QFlash、固件镜像、设备存储转储、构建日志和反编译资料留在本地。

许可与第三方声明分别见 [ESP32-S3 许可](esp32-s3/LICENSE)、[ESP32-S3 第三方声明](esp32-s3/THIRD_PARTY_LICENSES.md)、[EC800M 许可](ec800m/LICENSE) 和 [EC800M 第三方声明](ec800m/THIRD_PARTY_LICENSES.md)。EC800M 产品层源码适用原仓库的个人非商业使用许可。
