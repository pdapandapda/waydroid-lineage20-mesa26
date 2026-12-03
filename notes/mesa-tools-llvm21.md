# mesa-tools：LLVM 20.1 → 21.1 升级说明

Mesa 26.3.1 的 meson 交叉编译（`mesa3d_cross.mk` 里的 `mesa_clc` / `panfrost_compile`
等工具）依赖 LLVM 21，而 WayDroid 的 `prebuilts/mesa-tools` 上游默认是 LLVM 20。
因此编译前**必须**把 `prebuilts/mesa-tools/root/` 下的工具链从 LLVM 20.1 替换为 21.1。

> 这些是二进制大文件（合计约 200MB），未放入本补丁仓库（避免仓库臃肿），
> 下面给出完整文件清单与重建方式。

## 一、变更总览

`prebuilts/mesa-tools/root/` 下，LLVM 20.1 → 21.1：

### 删除的旧文件（LLVM 20.1）

```
root/lib64/libLLVM.so.20.1.part.aa / .ab / .ac / .ad
root/lib64/libLLVM.so.20.1.sha256
root/lib64/libLLVMSPIRVLib.so.20.1
root/lib64/libclang-cpp.so.20.1.part.aa / .ab
root/lib64/libclang-cpp.so.20.1.sha256
root/lib64/libedit.so.0
```

### 新增的新文件（LLVM 21.1）

```
root/lib64/libLLVM.so.21.1.part.aa / .ab / .ac
root/lib64/libLLVM.so.21.1.sha256
root/lib64/libLLVMSPIRVLib.so.21.1
root/lib64/libclang-cpp.so.21.1.part.aa / .ab
root/lib64/libclang-cpp.so.21.1.sha256
root/lib64/libedit.so.2
root/lib64/libbsd.so.0
root/lib64/libmd.so.0
root/lib64/libxml2.so.16
```

### 更新的文件（工具 + 运行时库）

```
root/bin/asahi_clc
root/bin/mesa_clc
root/bin/panfrost_compile
root/bin/vtn_bindgen2
root/lib64/ld-linux-x86-64.so.2
root/lib64/libc.so.6
root/lib64/libffi.so.8
root/lib64/libgcc_s.so.1
root/lib64/libm.so.6
root/lib64/libstdc++.so.6
root/lib64/libtinfo.so.6
root/lib64/libz.so.1
root/lib64/libzstd.so.1
```

### 其他

```
.gitignore  # 排除列表从 *.so.20.1 改为 *.so.21.1
```

## 二、重建方式

两种方式任选：

### 方式 A：从编译机系统 LLVM 21 提取（推荐）

在已装 LLVM 21 的编译机（实测 Ubuntu 26.04，系统自带 LLVM 21）上：

```bash
# 1. 备份旧目录
cd ~/android/prebuilts/mesa-tools
cp -a root root.bak.llvm20

# 2. 用系统 LLVM 21 库替换 libLLVM/libclang-cpp（注意按上游分片规则拆分大库）
#    系统库位置示例：
#    /usr/lib/llvm-21/lib/libLLVM.so.21.1
#    /usr/lib/llvm-21/lib/libclang-cpp.so.21.1
#    /usr/lib/llvm-21/lib/libLLVMSPIRVLib.so.21.1

# 3. 其余依赖库（libc/libstdc++/libz/... ）从系统 /lib/x86_64-linux-gnu/ 提取对应版本

# 4. 工具（mesa_clc 等）用 Mesa 26.3.1 源码重新编译，或从对应 mesa-tools 版本获取
```

> 分片规则：上游把大库按固定大小切成 `.part.aa/.ab/...` + 一个 `.sha256` 校验文件，
> 由 `.gitignore` 排除。切分脚本见 WayDroid `android_prebuilts_mesa-tools` 仓库的
> commit `b5de4e0 "Break big libs into parts"`。

### 方式 B：直接复用已升级的目录

如果你手上有一份已升级好的 `prebuilts/mesa-tools/root/`（例如本次编译机的
`/media/pda/F/android/prebuilts/mesa-tools/root/`），直接整体复制覆盖即可：

```bash
cp -a /path/to/upgraded/root/* ~/android/prebuilts/mesa-tools/root/
```

## 三、验证

升级后确认文件存在：

```bash
ls ~/android/prebuilts/mesa-tools/root/lib64/libLLVM.so.21.1.part.aa
ls ~/android/prebuilts/mesa-tools/root/bin/mesa_clc
```

编译时若报 `mesa_clc` 或 LLVM 相关错误，优先检查这里是否升级到位。
