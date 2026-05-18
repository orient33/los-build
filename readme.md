# LineageOS 编译指南 (marble / TUNA 镜像)

设备: **Xiaomi Redmi Note 12 Turbo / POCO F5 (marble)**
分支: **lineage-21.0** (Android 14)
镜像源: **清华大学 TUNA**
工作目录: `los-tuna/`

---

## 1. 环境准备

### 硬件要求

| 项目 | 最低 | 推荐 |
|------|------|------|
| RAM | 16GB | 32GB+ |
| 磁盘 | 300GB (SSD) | 500GB+ (SSD) |
| CPU | 4 核 | 8 核+ |

### 安装依赖包 (Ubuntu 20.04/22.04)

```bash
sudo apt update
sudo apt install -y bc bison build-essential ccache curl flex g++-multilib \
  gcc-multilib git git-lfs gnupg gperf imagemagick lib32readline-dev \
  lib32z1-dev libelf-dev liblz4-tool libsdl1.2-dev libssl-dev \
  libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools \
  xsltproc zip zlib1g-dev python3 python-is-python3
```

### 安装 Repo 工具

```bash
mkdir -p ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

---

## 2. 初始化源码仓库 (TUNA 镜像)

```bash
mkdir -p los-tuna && cd los-tuna

repo init -u https://mirrors.tuna.tsinghua.edu.cn/git/lineageOS/LineageOS/android.git \
  -b lineage-23.2 --git-lfs
```

替换默认 AOSP 源为 TUNA 镜像，编辑 `.repo/manifests/default.xml`，将：
```
https://android.googlesource.com
```
替换为：
```
https://mirrors.tuna.tsinghua.edu.cn/git/AOSP
```

或者在 `.repo/local_manifests/` 中通过 `repo init --repo-url` 指定。

---

## 3. 同步源码

```bash
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags
```

> 首次同步约 100GB+，TUNA 镜像国内速度通常可达 10-50MB/s。
> 如果中断，重新执行同一命令即可断点续传。

---

## 4. 获取 marble 设备代码

### 方式 A: 官方支持 (LineageOS 已适配 marble)

同步完成后直接执行：

```bash
source build/envsetup.sh
breakfast marble
```

`breakfast` 会自动拉取 device/kernel/vendor 三件套。

### 方式 B: 非官方 / 手动配置

创建 `.repo/local_manifests/marble.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- device tree -->
  <project name="LineageOS/android_device_xiaomi_marble"
           path="device/xiaomi/marble"
           remote="github"
           revision="lineage-21" />

  <!-- kernel -->
  <project name="LineageOS/android_kernel_xiaomi_sm8450"
           path="kernel/xiaomi/sm8450"
           remote="github"
           revision="lineage-21" />

  <!-- vendor blobs -->
  <project name="TheMuppets/proprietary_vendor_xiaomi_marble"
           path="vendor/xiaomi/marble"
           remote="github"
           revision="lineage-21" />
</manifest>
```

然后重新同步：

```bash
repo sync -c -j$(nproc) --force-sync
```

> 注意：上述仓库名和 revision 需根据实际社区适配情况调整，请在 GitHub 搜索确认。

---

## 5. 配置 ccache (加速二次编译)

```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
ccache -M 50G
```

建议写入 `~/.bashrc` 持久化：

```bash
echo 'export USE_CCACHE=1' >> ~/.bashrc
echo 'export CCACHE_EXEC=/usr/bin/ccache' >> ~/.bashrc
```

---

## 6. 开始编译

```bash
cd los-tuna

source build/envsetup.sh
breakfast marble
croot
brunch marble
```

> 首次编译耗时约 2-6 小时（视 CPU/RAM 而定），二次编译借助 ccache 可缩短至 30-60 分钟。

---

## 7. 编译产物

编译成功后，ROM 包位于：

```
out/target/product/marble/lineage-21.0-*-UNOFFICIAL-marble.zip
```

---

## 8. 刷入设备

### 前置条件

- [x] Bootloader 已解锁
- [ ] 已刷入兼容 Recovery (LineageOS Recovery 或 TWRP)

### 刷机步骤

1. 重启至 Fastboot 模式：
   ```bash
   adb reboot bootloader
   ```

2. 刷入 Recovery：
   ```bash
   fastboot flash recovery out/target/product/marble/recovery.img
   ```

3. 进入 Recovery 模式 → **Factory Reset** → **Format data/factory reset**

4. 选择 **Apply update** → **Apply from ADB**：
   ```bash
   adb sideload out/target/product/marble/lineage-21.0-*-UNOFFICIAL-marble.zip
   ```

5. (可选) 刷入 GApps：
   ```bash
   adb sideload MindTheGapps-14.0.0-arm64-*.zip
   ```

6. 重启系统

---

## 常见问题排查

### 同步失败 / 网络超时

```bash
# 强制重新同步
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags

# 如果某个仓库始终失败，单独同步
repo sync <project-path> --force-sync
```

### 编译报错: Jack server out of memory

```bash
export JACK_SERVER_VM_ARGUMENTS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx8g"
```

### 编译报错: ninja failed

```bash
# 清理编译缓存后重试
make clean
brunch marble
```

### 磁盘空间不足

```bash
# 查看占用
du -sh out/
# 仅清理编译产物，保留缓存
make installclean
```

---

## 附录: 适配官方不支持的设备 (以 Pixel 2 / walleye 为例)

当设备已从 LineageOS 官方支持列表中移除（或从未被支持），`breakfast <codename>` 无法自动拉取代码，
需要手动收集 **device tree / kernel / vendor blobs** 三件套并自行维护。

### A1. 理解"三件套"

| 组件 | 路径 | 作用 |
|------|------|------|
| Device tree | `device/google/walleye/` | 设备配置：分区表、HAL 声明、BoardConfig、overlay 等 |
| Kernel source | `kernel/google/wahoo/` | 内核源码 (Pixel 2/2XL 共用 wahoo 内核) |
| Vendor blobs | `vendor/google/walleye/` | 从原厂固件中提取的闭源二进制 (GPU 驱动、基带、传感器等) |

> Pixel 2 (walleye) 和 Pixel 2 XL (taimen) 共享大量代码，通常还需要一个
> **通用 device tree**: `device/google/wahoo/`

### A2. 寻找社区适配源

优先在 GitHub 上搜索已有的非官方适配：

```
GitHub 搜索关键词:
  android_device_google_walleye lineage-21
  android_kernel_google_wahoo lineage-21
  proprietary_vendor_google_walleye lineage-21
```

常见来源：
- **LineageOS 历史分支**：设备可能在旧版本 (lineage-18.1/19.1/20.0) 有官方支持，
  可以 fork 这些仓库并向新版本 forward-port
- **个人维护者**：搜索 `XDA Developers` 论坛对应设备板块
- **TheMuppets**：`github.com/TheMuppets` 维护了大量设备的 vendor blobs

### A3. 配置 local_manifests

创建 `.repo/local_manifests/walleye.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- 添加 GitHub remote (如果 default.xml 中没有) -->
  <remote name="github"
          fetch="https://github.com/" />

  <!-- device tree: 设备专属 -->
  <project name="poko-maintainer/android_device_google_walleye"
           path="device/google/walleye"
           remote="github"
           revision="lineage-21" />

  <!-- device tree: wahoo 通用 (Pixel 2 系列共享) -->
  <project name="poko-maintainer/android_device_google_wahoo"
           path="device/google/wahoo"
           remote="github"
           revision="lineage-21" />

  <!-- kernel -->
  <project name="poko-maintainer/android_kernel_google_wahoo"
           path="kernel/google/wahoo"
           remote="github"
           revision="lineage-21" />

  <!-- vendor blobs -->
  <project name="TheMuppets/proprietary_vendor_google_walleye"
           path="vendor/google/walleye"
           remote="github"
           revision="lineage-21" />

  <!-- vendor: wahoo 通用 blobs -->
  <project name="TheMuppets/proprietary_vendor_google_wahoo"
           path="vendor/google/wahoo"
           remote="github"
           revision="lineage-21" />
</manifest>
```

> 上述仓库名为示例，需替换为实际找到的维护者仓库。

然后同步：

```bash
repo sync -c -j$(nproc) --force-sync
```

### A4. 如果找不到现成的 device tree —— 自行提取 vendor blobs

当完全没有社区适配时，需要从原厂固件或已 root 的设备中提取 vendor blobs：

```bash
# 方式一: 从运行中的设备提取
cd device/google/walleye
./extract-files.sh       # 需要 adb 连接已 root 的设备

# 方式二: 从 factory image 提取
# 1. 下载 Google 原厂镜像: https://developers.google.com/android/images
# 2. 解压 system.img / vendor.img
simg2img vendor.img vendor_raw.img
mkdir vendor_mount && sudo mount vendor_raw.img vendor_mount
# 3. 运行提取脚本指向挂载目录
./extract-files.sh vendor_mount/
```

### A5. 适配过程中的关键文件

需要重点检查和可能修改的文件：

```
device/google/walleye/
├── AndroidProducts.mk         # 声明产品 makefile
├── lineage_walleye.mk         # LineageOS 产品定义 (继承 lineage 通用配置)
├── BoardConfig.mk             # 分区大小、内核配置、SELinux 策略
├── device.mk                  # HAL 模块、权限、属性
├── proprietary-files.txt      # vendor blobs 清单
├── overlay/                   # 框架资源覆盖
├── sepolicy/                  # SELinux 策略补丁
└── extract-files.sh           # blobs 提取脚本
```

`lineage_walleye.mk` 示例结构：

```makefile
# 继承设备配置
$(call inherit-product, device/google/walleye/device.mk)

# 继承 LineageOS 通用配置
$(call inherit-product, vendor/lineage/config/common_full_phone.mk)

PRODUCT_NAME := lineage_walleye
PRODUCT_DEVICE := walleye
PRODUCT_BRAND := google
PRODUCT_MODEL := Pixel 2
PRODUCT_MANUFACTURER := Google
```

### A6. 编译与调试

```bash
source build/envsetup.sh
lunch lineage_walleye-userdebug
# 或者
breakfast walleye

mka bacon
# 等同于 brunch walleye
```

常见适配问题及排查方向：

| 问题 | 排查方向 |
|------|----------|
| `breakfast` 找不到设备 | 检查 `AndroidProducts.mk` 和 `lineage_walleye.mk` 命名是否正确 |
| HAL 服务启动失败 | 检查 `proprietary-files.txt` 是否遗漏 .so 库，对比原厂 `vendor/` 目录 |
| SELinux 拒绝 (avc denied) | 查看 `adb logcat \| grep avc`，补充 `sepolicy/` 规则 |
| 内核 panic / 无法开机 | 确认 defconfig 和内核版本与设备匹配，检查 DTB/DTBO |
| WiFi/蓝牙/相机不工作 | 通常是缺少 firmware 文件或 HAL 库，对比 `proprietary-files.txt` |

### A7. 版本迁移 (Forward-Port)

如果 walleye 在 lineage-20.0 有适配但 lineage-21.0 没有：

1. Fork lineage-20.0 的 device tree
2. 对比 LineageOS 21 和 20 之间的 **通用框架变更** (查看 `vendor/lineage/` 的 diff)
3. 逐步更新：
   - `BoardConfig.mk` 中的 API level、分区方案变更
   - `device.mk` 中新增/移除的 HAL 接口
   - SELinux 策略更新 (Android 版本升级通常有策略变更)
   - Kernel 可能需要 backport 新的 binder/驱动接口

---

## 参考链接

- LineageOS Wiki: https://wiki.lineageos.org/devices/marble/
- TUNA 镜像帮助: https://mirrors.tuna.tsinghua.edu.cn/help/lineageOS/
- LineageOS Gerrit: https://review.lineageos.org/
- MindTheGapps: https://github.com/nicholaschum/MindTheGapps
- Google Factory Images: https://developers.google.com/android/images
- XDA Developers (Pixel 2): https://xdaforums.com/c/google-pixel-2.7067/
- TheMuppets Vendor Blobs: https://github.com/TheMuppets
