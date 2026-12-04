# Waydroid LineageOS 20 + Mesa 26.3.1 构建配置

在 LineageOS 20 (`lineage-20.0`) 上编译 Waydroid 的 `system.img` / `vendor.img`，
并将 Mesa 升级到 **26.3.1**，目标 `arm64 with gapps`（MindTheGapps tau 分支）。

本仓库保存了完整可复现的构建配方：local_manifests + 全部源码补丁 + 说明。

目标设备/GPU：OrangePi 5 Ultra（RK3588，Mali-G610，Panthor/Panfrost 驱动）。

---

## 一、前置条件

- 编译机：Ubuntu 20.04+（实测 26.04 可），需安装 AOSP/LineageOS 编译依赖
- `repo` 工具
- 至少 200GB 磁盘 + 32GB 内存（Mesa 用 meson 交叉编译，内存需求高）

## 二、初始化源码

```bash
mkdir -p ~/android && cd ~/android
repo init -u https://github.com/WayDroid/android.git -b lineage-20.0
```

把本仓库的 `local_manifests/` 三个 XML 复制到 `.repo/local_manifests/`：

```bash
mkdir -p .repo/local_manifests
cp /path/to/waydroid-lineage20-mesa26/local_manifests/*.xml .repo/local_manifests/
```

同步（首次全量同步较大）：

```bash
repo sync -c -j$(nproc)
```

> local_manifests 里已包含的关键替换：
> - `external/mesa` → `upstream-mesa-26.3.1`（Mesa 升级）
> - `external/libdrm` → `libdrm-2.4.133`（Mesa 26.3.1 要求 >= 2.4.133）
> - `vendor/gapps` → MindTheGapps `tau` 分支（Android 13）

## 三、应用补丁

`patches/` 下按子仓库分目录，每个 patch 用 `git apply` 打到对应仓库根目录：

```bash
cd ~/android

# 1. Mesa（Mesa 26.3.1 之上的必要补丁）
cd external/mesa
git apply /path/to/waydroid-lineage20-mesa26/patches/external_mesa/0001-panfrost-astc-ldr-narrow-decode.patch
git apply /path/to/waydroid-lineage20-mesa26/patches/external_mesa/0002-radeonsi-arm64-gtt-domains.patch
git apply /path/to/waydroid-lineage20-mesa26/patches/external_mesa/0003-u_gralloc-nv12-p010-format-map.patch
cd ../..

# 2. device/waydroid（指纹/tags + Vulkan + GApps 引入）
cd device/waydroid/waydroid
git apply /path/to/waydroid-lineage20-mesa26/patches/device_waydroid/0001-fingerprint-vulkan-gapps.patch
cd ../../..

# 3. build/make（tags 去 test-keys + ro.debuggable=0）
cd build/make
git apply /path/to/waydroid-lineage20-mesa26/patches/build_make/0001-sysprop-release-keys.patch
git apply /path/to/waydroid-lineage20-mesa26/patches/build_make/0002-main-debuggable-0.patch
cd ../..
```

## 四、更新 mesa-tools 到 LLVM 21

Mesa 26.3.1 的 meson 交叉编译需要 LLVM 21 工具链，而 WayDroid 的
`prebuilts/mesa-tools` 默认还是 LLVM 20。**必须手动升级**，详见
[notes/mesa-tools-llvm21.md](notes/mesa-tools-llvm21.md)。

## 五、编译

```bash
source build/envsetup.sh
lunch lineage_waydroid_arm64-userdebug
m -j$(nproc) systemimage vendorimage
```

产物：

- `out/target/product/waydroid_arm64/system.img`
- `out/target/product/waydroid_arm64/vendor.img`

## 六、部署

```bash
sudo waydroid session stop
sudo cp out/target/product/waydroid_arm64/system.img /var/lib/waydroid/images/system.img
sudo cp out/target/product/waydroid_arm64/vendor.img /var/lib/waydroid/images/vendor.img
sudo waydroid upgrade --offline
sudo waydroid session start
```

> 镜像目录按实际 `images_path` 为准（`/var/lib/waydroid/images/` 或
> `~/.local/share/waydroid/data/images/`）。

---

## 改动清单与作用

### 1. Mesa 26.3.1 升级（manifest）

- `external/mesa` → `upstream-mesa-26.3.1`（原 WayDroid 为 26.0.8）
- `external/libdrm` → `libdrm-2.4.133`（26.3.1 要求 >= 2.4.133）

### 2. Mesa 补丁（patches/external_mesa/）

| 补丁 | 作用 |
|---|---|
| `0001-panfrost-astc-ldr-narrow-decode.patch` | **核心修复**：强制 LDR ASTC 走 narrow（RGBA8）解码，修复 Mali-G610 上 wide（RGBA16F）解码产生的彩虹色带花屏 |
| `0002-radeonsi-arm64-gtt-domains.patch` | ARM64 上 radeonsi 强制 GTT domain（交叉编译必要） |
| `0003-u_gralloc-nv12-p010-format-map.patch` | gralloc NV12/P010 视频格式映射（Android 侧缺少枚举） |

### 3. device/waydroid（patches/device_waydroid/）

- `device.mk`：
  - `BUILD_FINGERPRINT`（variant 写成 `user`）+ `BUILD_VERSION_TAGS=release-keys` → 指纹去掉 `userdebug` 字样 + 去 test-keys（规避反作弊壳检测）
  - `ro.hardware.vulkan=panfrost` → Vulkan 加载器正确加载 `vulkan.panfrost.so`
  - `$(call inherit-product, vendor/gapps/arm64/arm64-vendor.mk)` → 引入 MindTheGapps
- `BoardConfig.mk`：`BUILD_BROKEN_ELF_PREBUILT_PRODUCT_COPY_FILES := true`（GApps prebuilt ELF）

### 4. build/make（patches/build_make/）

- `core/sysprop.mk`：vendor/product 分区 `ro.*.build.tags=release-keys`（与 system 分区对齐，全分区去 test-keys）
- `core/main.mk`：userdebug 变体也清空 `enable_target_debugging` → `ro.debuggable=0`（LIAPP "Rooting" 检测的核心信号）

## 说明

- `ro.build.type` 保持 `userdebug` 是**有意为之**：改 `user` 会触发
  `Build.isBuildConsistent()` 校验，在 Waydroid 非标准环境下必然弹"系统文件错误"。
- 反作弊（如 LIAPP）的 "Rooting" 检测核心信号是 `ro.debuggable=1`（userdebug 变体硬编码）
  和指纹里的 `userdebug`/`test-keys` 字样。本配置通过 main.mk 让 `ro.debuggable=0`、
  指纹 variant 写成 `user`、tags 写成 `release-keys` 来规避。
- `ro.debuggable=0` 会使 adb root 失效（`waydroid shell` 走 LXC 不受影响）。
- `user` 变体编译不过：`SELINUX_IGNORE_NEVERALLOWS := true` 在 user 构建里硬性报错。
