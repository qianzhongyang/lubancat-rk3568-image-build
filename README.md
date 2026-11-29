# Ubuntu 26.04 编译鲁班猫2（RK3568）Ubuntu 22.04 镜像完整教程

@[toc](目录)

## 前言

野火（EmbedFire）官方给出的鲁班猫 SDK 编译说明，主要针对 **Ubuntu 20.04 / 22.04** 宿主机。
而较新的 Ubuntu 24.04、26.04 上，由于包重命名、`qemu-user-static` 被移除等原因，**照着官方文档走会在多个环节卡住**。

本文记录在 **Ubuntu 26.04** 上从零编译 **鲁班猫2（RK3568）Ubuntu 22.04 + 6.1 内核** 镜像，
并成功烧录上机的完整过程，包含每一个真实报错的原因与修复方法。

**目标成果**：一个约 4.2 GB 的 `update.img`，烧录后正常进入 XFCE 桌面系统。

### 适用范围

| 项目 | 说明 |
| --- | --- |
| 宿主机 | Ubuntu 22.04 / 24.04 / 26.04（本文以 26.04 为例） |
| 目标板卡 | 鲁班猫2（LubanCat-2，RK3568）；同族 RK3566 板卡亦可参考 |
| 目标系统 | Ubuntu 22.04 LTS (jammy) + XFCE 桌面 |
| 内核 | 6.1.x |
| SDK | 鲁班猫通用 SDK（`lubancat_linux_generic.xml`） |

### 阅读建议

- 首次编译请**按顺序**通读，尤其不要跳过第三章的「系统级配置」；
- 5.5 那个坑（`orphan_file`）**只有真正烧到板子上才会暴露**，编译和烧写全程都不会报错；
- 遇到报错先翻第十章的踩坑汇总表，绝大多数都能对号入座。

---

## 零、一图看懂全流程

> 如果你的编辑器不渲染下面的流程图，可以直接看后面的文字版。

```mermaid
flowchart TD
    A["1. 环境准备<br/>Ubuntu 22.04/24.04/26.04<br/>磁盘 ≥ 60GB + ext4"] --> B["2. 安装依赖<br/>apt install 一大串"]
    B --> C["3. 系统级配置 ⚠️<br/>qemu-aarch64-static 软链<br/>python/python2 处理"]
    C --> D["4. 安装 repo + 拉取 SDK<br/>repo init + repo sync<br/>约 18GB"]
    D --> E["5. 选板卡 + 切 jammy<br/>./build.sh chip:...<br/>改 defconfig"]
    E --> G["7. 清缓存 ⚠️<br/>rm output/.config<br/>否则仍是 20.04"]
    G --> G2["8. 修 mk-image.sh ⚠️<br/>关掉 orphan_file<br/>只做一次"]
    G2 --> H1["9. ./build.sh loader<br/>十几秒"]
    H1 --> H2["10. ./build.sh kernel<br/>10~20 分钟"]
    H2 --> H3["11. ./build.sh ubuntu<br/>60~90 分钟 ⏳"]
    H3 --> I{"12. 复核镜像<br/>含 orphan_file?"}
    I -->|有 ⚠️| J["tune2fs -O ^orphan_file<br/>补救"]
    I -->|没有| K
    J --> K["13. ./build.sh firmware<br/>打包 update.img"]
    K --> L["14. upgrade_tool UF<br/>烧写整包"]
    L --> M["15. 上电启动<br/>cat / temppwd"]

    style C fill:#ffe6cc,stroke:#d79b00
    style G fill:#ffe6cc,stroke:#d79b00
    style G2 fill:#f8cecc,stroke:#b85450
    style I fill:#fff2cc,stroke:#d6b656
    style J fill:#f8cecc,stroke:#b85450
    style H3 fill:#d5e8d4,stroke:#82b366

```

## 一、环境要求

### 1.1 硬件

| 项目 | 要求 |
| --- | --- |
| CPU | x86_64，建议 8 核以上（rootfs 阶段全程 qemu 模拟 arm64，非常吃 CPU） |
| 内存 | 建议 ≥ 16 GB |
| 磁盘 | **建议 ≥ 60 GB 可用空间**（源码约 18 GB，其中 `.repo` 占约 10 GB；编译产物与 rootfs 约 30 GB） |
| 板卡 | 鲁班猫2 + USB 数据线（A 口转 C 口或双 C 口均可） |
| 文件系统 | **必须 ext4**，不能是 NTFS / exFAT / 网络盘 |

### 1.2 系统

```bash
df -h ~                          # 确认可用空间 ≥ 60 GB
findmnt -no FSTYPE,OPTIONS,TARGET -T ~  # 看文件系统类型，必须是 ext4
```

## 二、安装依赖

### 一条命令装齐（26.04 适配版）

```bash
sudo apt update && sudo apt install -y \
  git ssh make gcc g++ libssl-dev \
  device-tree-compiler libfdt1 \
  qemu-user qemu-user-binfmt \
  flex bison bc lz4 m4 expect \
  patchelf chrpath gawk texinfo diffstat \
  live-build fakeroot cmake gcc-multilib g++-multilib \
  unzip libncurses-dev \
  python-is-python3 python3 python3-pip python3-pyelftools dpkg-dev \
  rsync cpio debootstrap u-boot-tools 7zip locales \
  libgmp-dev libmpc-dev libelf-dev uuid-dev \
  less file tree
```

与野火官方文档的差异：

| 官方文档的包                 | 新版 Ubuntu 情况    | 替代方案                                                    |
| ---------------------- | --------------- | ------------------------------------------------------- |
| `qemu-user-static`     | **仓库中已移除**      | `qemu-user` + `qemu-user-binfmt`                        |
| `liblz4-tool`          | 已改名             | `lz4`                                                   |
| `libncurses5-dev`      | 已移除             | `libncurses-dev`                                        |
| `p7zip-full`           | 已改名             | `7zip`                                                  |
| `python2`              | 已彻底移除           | 建 shim 转发到 python3（**实际不需要 Python 2**）            |
| `device-tree-compiler` | 存在，但**运行库需单独装** | 同时装 `libfdt1`                                           |
| `python`               | 不存在             | `python-is-python3`（**只解决** `python`**，不解决** `python2`） |

---

## 三、系统级配置（必做）

官方文档没有提到这两步，但新版 Ubuntu 上**不做就一定失败**。

### 3.1 补 `qemu-aarch64-static` 软链

SDK 的 `mk-base-ubuntu.sh` 和 `mk-ubuntu-rootfs.sh` 里硬编码了 `/usr/bin/qemu-aarch64-static`，而新版 Ubuntu 的 `qemu-user` 只提供 `/usr/bin/qemu-aarch64`（static-pie 格式,不带 `-static` 后缀）。所以必须补一个软链：

```bash
sudo ln -sf /usr/bin/qemu-aarch64 /usr/bin/qemu-aarch64-static
ls -l /usr/bin/qemu-aarch64-static     # 确认软链已建立
```

**验证 qemu 真的能跑 arm64**（这一步能提前排除 rootfs 阶段白跑的风险）：

```bash
# 1) binfmt 是否注册
ls /proc/sys/fs/binfmt_misc/ | grep qemu-aarch64
```

无输出时：`sudo systemctl restart systemd-binfmt`。

### 3.2 处理 `python` 与 `python2`

SDK 在**两个不同阶段**会分别检查 `python` 和 `python2` 这两个命令。它们名字不同、用途不同、解决方法也不同，**必须分开处理**：

| 命令 | 检查位置 | 用途 | 解决方法 |
| --- | --- | --- | --- |
| `python` | `check-kernel.sh`（内核编译） | 内核构建脚本调用 | `apt install python-is-python3` |
| `python2` | `check-loader.sh`（u-boot 编译） | 见下方分析 | **建 shim 转发到 python3** |

#### 第一步：解决 `python`

```bash
sudo apt install -y python-is-python3
python -V      # 应输出 Python 3.x
```

#### 第二步：解决 `python2`：

`check-loader.sh` 全文就这么几行，全文只做一件事——判断 `which python2` 是否成功，**不检查版本**：

```bash
if ! which python2 >/dev/null; then
	echo "Your python2 is missing for U-Boot"
	exit 1
fi
```

而 rk3568 配置下 Python2 的功能实际从未被调用：

- u-boot 里 `PYTHON` 变量只用于构建 `pylibfdt`；
- 而 `pylibfdt` 仅在 `CONFIG_PYLIBFDT=y` 时参与编译，实测 rk3568 的 `.config` 里**该选项连定义都没有**，`SPL_OF_PLATDATA` 也显式关闭；
- 编译完 `_libfdt*.so`、`dtoc` 都不存在。

所以让 `which python2` 能成功即可，背后是 Python 3 完全没问题：

```bash
mkdir -p ~/bin

cat > ~/bin/python2 <<'SHIM'
#!/bin/sh
# python2 兼容 shim：SDK 只检查该命令是否存在，
# rk3568 配置下 Python 2 未被真正调用，转发到 python3 即可。
exec python3 "$@"
SHIM

chmod +x ~/bin/python2
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

python2 -V      # Python 3.x
which python2   # 非空
```

> 这个 shim 要一直保留，删掉后 `./build.sh loader` 会重新报错。

不推荐装真正的 Python 2：要从源码编译几分钟、2020 年已 EOL、装进 `/usr/local/bin` 容易污染环境。

---

## 四、拉取 SDK

### 4.1 先配 git 身份

`repo init` 末尾要通过 `git var GIT_COMMITTER_IDENT` 读身份，没配就直接失败
（报 `GitCommandError: 'var GIT_COMMITTER_IDENT' failed` / `提交者身份未知`）：

```bash
git config --global user.name  "你的名字"
git config --global user.email "you@example.com"
git var GIT_COMMITTER_IDENT      # 能正常输出即通过
```

### 4.2 安装 repo 并初始化

```bash
mkdir -p ~/bin
curl -sSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod a+x ~/bin/repo
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc && source ~/.bashrc

mkdir -p ~/LubanCat_SDK && cd ~/LubanCat_SDK

# repo 本体走清华镜像，如果不行请自行更换其他国内镜像
repo init --depth=1 \
  --repo-url https://mirrors.tuna.tsinghua.edu.cn/git/git-repo --no-repo-verify \
  -u https://github.com/LubanCat/manifests.git \
  -b linux -m lubancat_linux_generic.xml

# 首次运行会问是否启用彩色输出，选 y（只写 ~/.repoconfig）。
```

init 成功的标志：

```
repo has been initialized in /home/<user>/LubanCat_SDK
```

> 如果重跑时看到 `repo: reusing existing repo client checkout in ...`，
> 说明 `.repo` 已存在，`repo` 会复用并继续初始化，**这是正常的，不用删除**。

### 4.3 同步源码

约 18 GB（`.repo` 元数据约 10 GB，检出约 8 GB）。中途失败直接重跑同一条命令即可，会自动续传，不用删目录。

```bash
.repo/repo/repo sync -c -j4
```

> `-j4` 是并发数。网络抖动频繁时，调小到 `-j2` 反而更容易一次拉完；带宽充足可加到 `-j8`。

### 4.4 完整性自检

`repo sync` 跑完不代表没缺仓库（单个项目失败会被跳过）。确认 13 个仓库全部检出：

```bash
cd ~/LubanCat_SDK
for p in device/rockchip kernel-5.10 kernel-6.1 u-boot rkbin tools lubancat-bin \
         ubuntu20.04 ubuntu22.04 debian11 debian12 \
         prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu \
         prebuilts/gcc/linux-x86/arm/gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf; do
  [ -e "$p/.git" ] && printf '  OK  %s\n' "$(basename $p)" || printf '  MISSING  %s\n' "$(basename $p)"
done
```

有 `MISSING` 就单独补拉：

```bash
.repo/repo/repo sync -c -j4 --force-sync <仓库目录名>
```

> 这 13 个仓库是 manifest 全量定义的，`repo sync` 不做子集裁剪——「只编 Ubuntu 22.04
> 却拉了 Debian 仓库」是正常的。其中 `kernel-5.10/` 确定不用可删，省约 1.8 GB。
> 3 个软链（`build.sh` / `Makefile` / `rkflash.sh`）由 manifest 的 `<linkfile>` 自动创建，
> 不是手动建的。

顺手确认工具链不是空目录：

```bash
prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc --version
# 应输出 10.3.1
```

---

## 五、选板卡并切到 Ubuntu 22.04

SDK 自带 `ubuntu22.04/` 目录，要做的只有：选定 defconfig、把 rootfs 版本切到 jammy、清配置缓存。

### 5.1 选定 defconfig

```bash
cd ~/LubanCat_SDK
./build.sh chip:rk3566_rk3568:LubanCat_rk3568_ubuntu_xfce_defconfig
```

执行后可见类似输出：

```
Switching to chip: rk3566_rk3568
Switching to defconfig: .../LubanCat_rk3568_ubuntu_xfce_defconfig
# configuration written to .../output/.config
Using preferred kernel version(6.1)
Switching to kernel-6.1
```

也可以用交互菜单（`./build.sh chip`），`rk3566_rk3568` 下选 `12. LubanCat_rk3568_ubuntu_xfce_defconfig`（RK3568 + XFCE），效果等价。

### 5.2 把 defconfig 切到 jammy

默认 defconfig 里写的是 `RK_UBUNTU_FOCAL=y`（Ubuntu **20.04**）。`FOCAL / JAMMY / NOBLE` 是 **choice 类型，同一时间只能有一个为** `y`，所以必须先关掉其他选项再开 jammy：

```bash
cd ~/LubanCat_SDK
CFG=device/rockchip/.chips/rk3566_rk3568/LubanCat_rk3568_ubuntu_xfce_defconfig
cp -n $CFG ${CFG}.bak

# 先把三个选项全部关掉，再单独打开 jammy
sed -i -E 's/^RK_UBUNTU_(FOCAL|JAMMY|NOBLE)=y/# RK_UBUNTU_\1 is not set/' $CFG
sed -i '1i RK_UBUNTU_JAMMY=y' $CFG

# 必须只有一行 =y
grep -cE '^RK_UBUNTU_(FOCAL|JAMMY|NOBLE)=y' $CFG     # 期望输出 1
```

### 5.3 清掉 `output/.config` 缓存

**这一步最容易漏，也最致命。** `mk-config.sh` 靠文件时间戳判断是否需要重新生成配置，用 `sed` 改文件后判断不可靠，编译时用的还是旧配置——那么你改的 jammy 根本不生效，编出来仍是 20.04，白等 60~90 分钟。

```bash
cd ~/LubanCat_SDK
rm -f output/.config output/.config.old
./build.sh defconfig:LubanCat_rk3568_ubuntu_xfce_defconfig

grep -E 'RK_UBUNTU_(VERSION|NUMBER|FOCAL|JAMMY)' output/.config
```

期望：

```
RK_UBUNTU_VERSION="jammy"
RK_UBUNTU_NUMBER="ubuntu22.04"
# RK_UBUNTU_FOCAL is not set
RK_UBUNTU_JAMMY=y
```

> 如果这里显示的不是 `jammy`，后面 rootfs 编译出来就是 20.04，等于白等一个多小时。

### 5.4 编译前一键总检查

前面都是分步做的，容易漏。跑这段一次验证「配置 + 脚本」，花 10 秒能省一小时白等：

```bash
cd ~/LubanCat_SDK

VER=$(grep -oP '(?<=RK_UBUNTU_VERSION=")[^"]+' output/.config 2>/dev/null)
NUM=$(grep -oP '(?<=RK_UBUNTU_NUMBER=")[^"]+'  output/.config 2>/dev/null)
CH=$(grep -cE '^RK_UBUNTU_(FOCAL|JAMMY|NOBLE)=y' output/.config 2>/dev/null)
JMY=$(grep -c '^RK_UBUNTU_JAMMY=y' output/.config 2>/dev/null)

rc=0
[ "$VER" = "jammy" ]       || { echo "❌ VERSION 不是 jammy";        rc=1; }
[ "$NUM" = "ubuntu22.04" ] || { echo "❌ NUMBER 不是 ubuntu22.04";   rc=1; }
[ "${CH:-0}" = 1 ]         || { echo "❌ choice 数量异常（$CH）";     rc=1; }
[ "${JMY:-0}" = 1 ]        || { echo "❌ RK_UBUNTU_JAMMY=y 不在或重复"; rc=1; }
[ -d "${NUM:-none}" ]      || { echo "❌ 目录 $NUM 不存在";           rc=1; }
grep -q 'MKFS_OPTS=' ubuntu22.04/mk-image.sh 2>/dev/null \
  || { echo "❌ mk-image.sh 没关 orphan_file（见 5.5）";               rc=1; }
for f in mk-base-ubuntu.sh mk-image.sh mk-ubuntu-rootfs.sh ch-mount.sh; do
  [ -f "ubuntu22.04/$f" ] || continue
  bash -n "ubuntu22.04/$f" 2>/dev/null || { echo "❌ $f 语法有误"; rc=1; }
done

[ $rc = 0 ] && echo "✅ 全部就绪，可以开始编译" || echo "⚠️ 上面有未通过项，先修好"
```

### 5.5 修 `mk-image.sh` 关掉 `orphan_file`

**这是 22.04 特有的必做步骤**（编 24.04 不需要，见 6.4 的说明）。

宿主机 `e2fsprogs ≥ 1.47` 的 `mkfs.ext4` 默认会开启 `orphan_file` 特性，而 **22.04 目标系统自带的** `e2fsck` **只有 1.46.5，不认识这个特性**，烧录后板子必定卡在 `(initramfs)`。它不报错、不警告，编译和烧写全程都显示成功，只有板子启动时才暴露——所以必须在编译前从源头关掉。

`ubuntu22.04/mk-image.sh` 调用 mkfs 的那一行原本没有任何 `-O` 参数：

```bash
# 原始（宿主机 e2fsprogs ≥ 1.47 会自动带上 orphan_file）
sudo mkfs.ext4 -d ${TARGET_ROOTFS_DIR} ${ROOTFSIMAGE} ${IMAGE_SIZE_MB}M
```

一条命令改成显式关闭：

```bash
cd ~/LubanCat_SDK/ubuntu22.04

sed -i 's|^sudo mkfs\.ext4 -d ${TARGET_ROOTFS_DIR}|MKFS_OPTS="-O ^orphan_file"\n\nsudo mkfs.ext4 ${MKFS_OPTS} -d ${TARGET_ROOTFS_DIR}|' mk-image.sh

# 确认改对了 + 语法没问题
grep -A2 "MKFS_OPTS" mk-image.sh
bash -n mk-image.sh

# 改完再跑一次 5.4 编译前一键总检查
```

### 5.6 可选：进 `menuconfig` 交互改配置

**只有想临时改配置又不写回 defconfig 时才用**，直改 `defconfig` 文件（5.2 那种做法）更稳：

```bash
cd ~/LubanCat_SDK
HOST_EXTRACFLAGS="-Wno-implicit-int" ./build.sh menuconfig
# 进入 System configuration -> Rootfs -> Ubuntu -> distro，选 jammy
```

想长期生效就写进 `~/.bashrc`（只影响宿主机侧编译工具，不会进镜像）：

```bash
echo 'export HOST_EXTRACFLAGS="-Wno-implicit-int"' >> ~/.bashrc
```

> 前缀 `HOST_EXTRACFLAGS` 是为了绕开 GCC 15 的一个报错：`check-lxdialog.sh` 用
> `main() {}`（无返回类型的 K&R 写法）测试 ncurses 能否链接，GCC 15 默认 C23 后
> 升级成错误，脚本把任何编译失败都误报成「找不到 ncurses」。GCC 14 及以前不用加。
>
> 改完记得回 5.3 清缓存重新生成 `output/.config`，否则改动不生效。

---

## 六、把中文编译进镜像（可选）

> **本章是可选的。** 只想要英文界面就整章跳过，直接从第七章开始编译——不影响其他任何步骤。
>
> 但**位置是固定的**：本章改的是 `ubuntu22.04/mk-base-ubuntu.sh`，而它是 `./build.sh ubuntu` 的输入。
> 想用中文界面就必须在编译前改完；编完再改，只能删产物重编，白等 60~90 分钟。

### 6.1 为什么默认是英文

SDK 里的中文化代码存在，但**被锁在** `xfce-full` **条件里**，而默认用的是 `xfce`。更隐蔽的是第二层：官方 `ubuntu-base` 镜像自带一个 dpkg 配置，把所有翻译在安装时直接丢弃（22.04 的 base 包实测同样存在）：

```bash
# binary/etc/dpkg/dpkg.cfg.d/excludes（来自 ubuntu-base 官方包）
# Drop all translations
path-exclude=/usr/share/locale/*/LC_MESSAGES/*.mo
```

而 Xfce 的翻译恰好就在被排除的路径下。所以只把条件放开还不够，还必须**解除 dpkg 对翻译文件的排除**，否则装出来的 rootfs 依然没有 `.mo` 翻译文件。

### 6.2 改脚本

> **下面 5 处改动都是我们加的，SDK 原版没有。** 原版把整套中文化关在 `xfce-full` 条件里，
> 而 Kconfig 只暴露 `xfce`，所以**原版用** `xfce` **编出来必然全英文**。

改 `ubuntu22.04/mk-base-ubuntu.sh`，先备份：

```bash
cd ~/LubanCat_SDK/ubuntu22.04
cp mk-base-ubuntu.sh /tmp/mk-base-ubuntu.sh.bak
```

三个会让构建失败或静默失效的写法：

| 问题 | 后果 |
| --- | --- |
| `apt purge ibus firefox` 无容错 | `xfce` 下 firefox 本就没装，`bash -e` 返回 100，**构建立刻终止** |
| `$(check-language-support)` 在宿主机展开 | chroot 外层执行，宿主机无此工具 → 展开为空，**等于没装语言包** |
| `/etc/environment` 写 `LC_ALL` | 被所有进程继承，未适配程序会 fallback 成乱码 |

相对上游 `HEAD`，与中文化相关的改动共 5 处，下面脚本把上表 5 处一次改完：

```bash
cd ~/LubanCat_SDK/ubuntu22.04
python3 - <<'EOF'
p = "mk-base-ubuntu.sh"
s = open(p, encoding="utf-8").read()

# 1) 解除 dpkg 对翻译的排除（必须在 apt-get update 之前）
#    注意：这条 sed 由脚本在 chroot 内执行，不要直接在宿主机终端跑
#    （宿主机 /etc/dpkg/dpkg.cfg.d/excludes 不存在，会报「没有那个文件或目录」）
anchor = "apt-get -y update\n"
inject = ("# 解除 dpkg 对翻译文件的排除（必须早于下面所有 apt 安装）\n"
          "sed -i 's|^path-exclude=/usr/share/locale/\\*/LC_MESSAGES/\\*.mo|# &|' "
          "/etc/dpkg/dpkg.cfg.d/excludes\n\n")
assert s.count(anchor) == 1
s = s.replace(anchor, inject + anchor)

# 2) 两处中文化条件都加上 xfce
#    原版这几步本来就在脚本里，只是被 xfce-full 条件挡住，放开后自动生效：
#      sed -i 's/^# *\(zh_CN.UTF-8\)/\1/' /etc/locale.gen   # 启用 locale 模板
#      echo "LANG=zh_CN.UTF-8" >> /etc/default/locale
#      locale-gen zh_CN.UTF-8                                # 真正生成 locale
#      echo "LANG=zh_CN.UTF-8" >> /etc/environment
#      echo "export LANG/LANGUAGE=..." >> /etc/profile.d/zh_CN.sh
#    locale-gen 是必须的：没有它 /usr/lib/locale/zh_CN.utf8 不存在，
#    翻译文件再全程序也会 fallback 回英文。
#    （以上均在 chroot 内执行，不要在宿主机终端直接跑）
old_cond = 'if [[ "$TARGET" == "gnome-full" ||  "$TARGET" == "xfce-full" ]]; then'
new_cond = 'if [[ "$TARGET" == "xfce" || "$TARGET" == "gnome-full" || "$TARGET" == "xfce-full" ]]; then'
assert s.count(old_cond) == 2
s = s.replace(old_cond, new_cond)

# 3) purge 容错（bash -e 下 purge 不存在的包会终止构建）
old_purge = "    apt purge ibus firefox -y\n"
assert s.count(old_purge) == 1
s = s.replace(old_purge,
    "    # xubuntu 默认不装 firefox，purge 不存在的包会返回 100，必须容错\n"
    "    apt purge -y ibus firefox || true\n")

# 4) fcitx4 → fcitx5（可选优化，不是必须）
#    jammy 仓库里 fcitx5 5.0.5 及其 chinese-addons 都存在；
#    换 fcitx5 的理由：上游主推、X11/Wayland 双支持更好。想省事可以整段跳过。
old_fcitx = r"\${APT_INSTALL} fcitx fcitx-table fcitx-googlepinyin fcitx-pinyin fcitx-config-gtk"
if old_fcitx in s:
    s = s.replace(old_fcitx,
        r"\${APT_INSTALL} fcitx5 fcitx5-chinese-addons fcitx5-frontend-gtk3 "
        r"fcitx5-frontend-qt5 fcitx5-config-qt im-config")
    # 原写法直接改 xinputrc，改由 im-config 接管
    s = s.replace("sed -i 's/default/fcitx/g' /etc/X11/xinit/xinputrc",
                  "im-config -n fcitx5")

# 5) $(check-language-support) 在宿主机展开恒为空，改显式包名
old_cls = r"\${APT_INSTALL} $(check-language-support)"
assert s.count(old_cls) == 1
s = s.replace(old_cls, r"\${APT_INSTALL} fonts-wqy-microhei fonts-wqy-zenhei" + "\n"
                      r"    \${APT_INSTALL} language-pack-zh-hans-base")

# 6) 去掉 /etc/environment 里的 LC_ALL（反模式）
#    注意：只删 /etc/environment 这一处，/etc/profile.d/zh_CN.sh 里的保留
s = s.replace('    echo "LC_ALL=zh_CN.UTF-8" >> /etc/environment    \n', "")

open(p, "w", encoding="utf-8").write(s)
print("✅ 已改造中文化块")
EOF

bash -n mk-base-ubuntu.sh && echo "✅ 语法通过"
```

> `im-config -n fcitx5` 以 root 运行，写的是系统级 `/etc/X11/xinit/xinputrc`，所有用户生效。
>
> **第 4 步（fcitx4 → fcitx5）是可选优化，不是修复。** jammy 仓库里 fcitx4 全家桶都能装，
> SDK 原来的写法在 22.04 上**能正常构建**。想省事就把第 4 步整段删掉，其余五步照做即可。

### 6.3 删产物重新编译(首次编译可跳过)

脚本靠文件是否存在决定是否跳过。改过 `mk-base-ubuntu.sh` 时**两个都要删**：

```bash
cd ~/LubanCat_SDK
rm -f ubuntu22.04/ubuntu-rk356x-xfce-rootfs.img
rm -f ubuntu22.04/ubuntu-base-xfce-arm64-*.tar.gz   # 必须删，中文化改动在这里面

sudo -v
./build.sh ubuntu        # 60~90 分钟
./build.sh firmware
```

### 6.4 编完先验证再烧录(首次编译可跳过)

```bash
cd ~/LubanCat_SDK/ubuntu22.04
mkdir -p /tmp/chk && sudo mount -o loop,ro ubuntu-rk356x-xfce-rootfs.img /tmp/chk
ls /tmp/chk/usr/lib/locale | grep zh_CN            # locale 已生成
ls /tmp/chk/usr/share/locale-langpack/zh_CN/LC_MESSAGES | head    # 翻译文件
sudo umount /tmp/chk
```

---

## 七、编译

### 7.1 分步编译

分步的好处是哪一步失败只看那一步的日志，不用重来。

```bash
cd ~/LubanCat_SDK
export PATH=$HOME/bin:$PATH      # 让 python2 shim 生效

./build.sh loader                # u-boot + trust + MiniLoaderAll.bin
./build.sh kernel                # 6.1 内核 + dtb + extboot.img

# 关键：提前认证，见 7.3
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/99-build >/dev/null
sudo chmod 0440 /etc/sudoers.d/99-build
sudo visudo -c
# 编译 rootfs
./build.sh ubuntu
# 编译完撤销权限
sudo rm -f /etc/sudoers.d/99-build

# 打包 update.img
./build.sh firmware
```

### 7.2 耗时参考

8 核以上 x86_64 + SSD：

| 命令 | 产物 | 耗时 |
| --- | --- | --- |
| `./build.sh loader` | `rk356x_spl_loader_*.bin`、`uboot.img` | 十几秒 |
| `./build.sh kernel` | `Image`、`dtb`、`extboot.img` | 10~20 分钟 |
| `./build.sh ubuntu` | `ubuntu-rk356x-xfce-rootfs.img` | **60~90 分钟** |
| `./build.sh firmware` | `update.img`（约 4.2 GB） | 半分钟 |

rootfs 慢的原因是：要在 chroot 里通过 apt 装上千个 deb（XFCE 桌面全套），且全程用 qemu 模拟 arm64，CPU 开销极大。

### 7.3 关于 sudo

`sudo -v` **不是可选项。** `./build.sh ubuntu` 内部要执行 `sudo mount`、`sudo chroot`、`sudo mkfs.ext4`，而 `mk-base-ubuntu.sh` 结尾打包前会 `sudo umount`。如果那时密码提示超时，**卸载会静默失败**，接着 `tar` 就把宿主机的 `/proc` 打进包里，生成一个**看起来成功但完全不能用**的废包（详见 10.3）。

```bash
cd ~/LubanCat_SDK
sudo -v              # 提前认证，凭证缓存约 15 分钟
sudo ./build.sh ubuntu
```

编译在 60~90 分钟，可能超过缓存时长。可以在另一个终端定时续期，或临时开免密（用完必须删）：

```bash
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/99-build >/dev/null
sudo chmod 0440 /etc/sudoers.d/99-build
sudo visudo -c       # 必须校验语法，否则可能把 sudo 锁死
# ... 编译 ...
sudo rm -f /etc/sudoers.d/99-build # 编译完撤销权限
```

### 7.4 编完立刻校验 ext4 特性

5.5 已经从源头关掉了 `orphan_file`，这里编完后复核一次（成本极低，能防止补丁没生效）：输出里**不应该出现** `orphan_file`。

```bash
cd ~/LubanCat_SDK
IMG=ubuntu22.04/ubuntu-rk356x-xfce-rootfs.img

dumpe2fs -h $IMG 2>/dev/null | grep "Filesystem features"

if dumpe2fs -h $IMG 2>/dev/null | grep -q orphan_file; then
  echo "❌ 补丁没生效，移除后重打固件"
  sudo tune2fs -O ^orphan_file $IMG
  ./build.sh firmware
else
  echo "✅ 无 orphan_file"
fi
```

> 万一漏了 5.5 直接编了：不需要重编 rootfs，`tune2fs -O ^orphan_file` 修好镜像后 `./build.sh firmware` 重打包即可，一两分钟搞定。
> 已烧进板子、卡在 `(initramfs)` 的没法救——在 initramfs 里执行 `fsck.ext4 -y` 救不了（旧版 fsck 不认识该特性，会直接拒绝），只能修好镜像重新烧。

### 7.5 只想重做 rootfs(首次编译可跳过)

脚本靠文件是否存在决定是否跳过。改过 `mk-base-ubuntu.sh` 时**两个都要删**：

```bash
rm -f ubuntu22.04/ubuntu-rk356x-xfce-rootfs.img
rm -f ubuntu22.04/ubuntu-base-xfce-arm64-*.tar.gz   # 改过 mk-base-ubuntu.sh 才需要删
./build.sh ubuntu && ./build.sh firmware
```

> 只删 `rootfs.img` 不够：`mk-rootfs.sh` 里是
> `if [ ! -f ubuntu-base-*.tar.gz ]; then ./mk-base-ubuntu.sh; fi`，
> tar 包在就永远不会重跑这个脚本。

### 7.6 rootfs 阶段下载慢

换清华源：

```bash
sed -i 's#mirrors.aliyun.com#mirrors.tuna.tsinghua.edu.cn#g' ubuntu22.04/sources.list
```

基础包可手动下载后放进目录（脚本会复用已存在的文件）：

```bash
cd ~/LubanCat_SDK/ubuntu22.04
wget -c https://mirrors.tuna.tsinghua.edu.cn/ubuntu-cdimage/ubuntu-base/releases/22.04/release/ubuntu-base-22.04.5-base-arm64.tar.gz
```

---

## 八、烧录

### 8.1 产物位置

`output/firmware/` 下**全是软链**，真实文件在各自仓库目录：

```
output/firmware/update.img        -> output/update/Image/update.img
output/firmware/MiniLoaderAll.bin -> u-boot/rk356x_spl_loader_v*.bin
output/firmware/uboot.img         -> u-boot/uboot.img
output/firmware/boot.img          -> kernel-6.1/extboot.img
output/firmware/rootfs.img        -> ubuntu22.04/ubuntu-rk356x-xfce-rootfs.img
output/log/latest/                <- 最近一次构建日志
```

因为都是软链，看大小要加 `-L`：

```bash
ls -lh  output/firmware/update.img     # 几十字节（软链自身）
ls -lhL output/firmware/update.img     # 真实大小
du -shL output/firmware/*              # 真实占用
```

> `du -sh` 显示 `0` 是正常的，不是文件坏了——ext4 会把 60 字节以内的软链目标直接内联进 inode，不占数据块。

### 8.2 烧录前验证镜像

不烧录也能确认内容对不对：

```bash
cd ~/LubanCat_SDK
mkdir -p /tmp/chk
sudo mount -o loop,ro ubuntu22.04/ubuntu-rk356x-xfce-rootfs.img /tmp/chk

cat /tmp/chk/etc/os-release                 # 应为 Ubuntu 22.04.x LTS
grep -E "^(cat|root):" /tmp/chk/etc/passwd  # 确认用户存在
ls /tmp/chk/lib/modules/                    # 应为 6.1.x-rk356x

sudo umount /tmp/chk
```

**内核版本和模块目录版本必须一致**，不一致会缺驱动。

### 8.3 用 `upgrade_tool` 烧录

网上很多教程写 `rkdeveloptool ul update.img`，**这是错的**：

- `rkdeveloptool` 的 `ul` 是 **UpgradeLoader**，只把 loader 写进设备（几百 KB），**不解析** `update.img` 里的内核和 rootfs；
- `db` 是 DownloadBoot，只是把 bootloader 下载到内存；
- apt 源里那个是 pine64 分支，根本没有烧整包的命令，`uf` 会报 `command is invalid!`。

`update.img` 的文件头是 `RKFW` 魔数，是瑞芯微私有固件格式，只有瑞芯微官方 `upgrade_tool`（或 Windows 的 RKDevTool）能解析。烧录使用 SDK 自带工具，无需安装：

```bash
TOOL=~/LubanCat_SDK/tools/linux/Linux_Upgrade_Tool/Linux_Upgrade_Tool/upgrade_tool
FW=~/LubanCat_SDK/output/firmware

# 1) 板子按住 MASKROM 键上电，确认识别
sudo $TOOL LD
#   DevNo=1 Vid=0x2207,Pid=0x350a ... Mode=Maskrom

# 2) 可选：只读解析固件，确认芯片型号和包完整性
sudo $TOOL SFI $FW/update.img
# SFI 输出里 Chip Tag 必须是 3568：
# Type:Update Firmware
# Chip Tag:3568   Version:1.0.00   Sign:false
# Entry Count:6
#     EntryNo=3 ; file=uboot.img;  partition=uboot;  size=0x800000
#     EntryNo=4 ; file=boot.img;   partition=boot;   size=0x8000000
#     EntryNo=5 ; file=rootfs.img; partition=rootfs

# 3) 烧写整包（依次写入 loader、uboot、boot、rootfs，耗时数分钟）
sudo $TOOL UF $FW/update.img
# 不想烧完自动重启
sudo $TOOL UF $FW/update.img -noreset
```

> 判断是否真正在烧写：**正常烧写会打印各分区名称和进度百分比，耗时数分钟。**
> 如果一秒就结束且没有任何分区写入输出，那就是没烧进去。

常用命令：

| 命令 | 作用 |
| --- | --- |
| `LD` | 列出已连接设备 |
| `UF <firmware> [-noreset]` | **烧写整包固件**（最常用） |
| `UL <loader>` | 只更新 loader |
| `DB <loader>` | 下载 bootloader |
| `PL` | 列出分区表 |
| `SFI <firmware>` | 只读解析固件信息 |
| `EXF <firmware> <dir>` | 解包固件到指定目录 |
| `RD` | 重启设备 |

SD 卡启动（先 `lsblk` 确认卡设备名，千万别写错盘）：

```bash
sudo dd if=$FW/update.img of=/dev/sdX bs=4M conv=fsync status=progress
```

---

## 九、首次登录

| 用户 | 密码 | 说明 |
| --- | --- | --- |
| `cat` | `temppwd` | 普通用户，在 sudo 组 |
| `root` | `root` | 已配置为串口可登录 |

调试串口参数：**波特率 1500000，8N1**。

首次启动时系统会自动把 rootfs 扩展到整块存储的剩余空间，稍等片刻即可。

---

## 十、踩坑汇总

按执行顺序排列，对照报错直接查。

### 10.1 拉取 SDK 阶段

| 报错                                                                   | 原因                                                                                  | 解法                                                                         |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `GitCommandError: 'var GIT_COMMITTER_IDENT' failed`                  | git 全局身份未配置                                                                         | 见 4.1                                                                      |
| `GnuTLS recv error (-110)`                                           | GitHub 的 git 通道被 RST                                                                | 见下方调优                                                                      |
| `Cannot get .../git-repo/clone.bundle`                               | 缺 `--repo-url`                                                                      | 加上镜像地址（见 4.2）                                                              |
| `-u` 指向 github 时卡住                                                   | `github.com` 直连抖动（实测偶发 20 s 无响应）                                                    | 换网络/代理后重试                                                                  |
| `repo sync` 拉子仓库极慢或中断                                                | 13 个子仓库直连 `github.com`，链路抖动                                                         | 直接重跑（断点续传）；调小 `-j` 减少并发                            |
| `Cannot initialize work tree` / `不是 Git 仓库：'.repo/projects/xxx.git'` | `.repo/project-objects/` 里留了空壳目录（只有 `objects/`，没有 `config`/`HEAD`），git 不认、repo 又不重建 | 两处目录一起删再 sync                                                              |
| `Repo command failed: UpdateManifestError`                           | 清单半成品损坏                                                                             | `rm -rf ~/LubanCat_SDK/.repo/manifests*` 后重跑 init                          |
| `Current user is not the owner of SDK source`                        | 之前用 root 跑过                                                                         | `sudo chown -h -R $USER:$USER ~/LubanCat_SDK`                              |

网络被 RST 时先做调优再重试：

```bash
git config --global http.postBuffer 524288000
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999
git config --global http.version HTTP/1.1
```

调完**直接重跑** `repo sync` 就行，已下载的对象会续传。

> ⚠️ 不要随手 `rm -rf .repo`：那会丢掉已下好的十几 GB，并把问题变成「从零再拉一遍」。
> 只有报 `UpdateManifestError`（清单确实坏了）时才删 `.repo/manifests*`，其余情况一律续传。

### 10.2 编译阶段

| 报错 | 原因 | 解法 |
| --- | --- | --- |
| `Please move SDK source code into an ext4 partition` | SDK 在 NTFS/exFAT/网络盘 | 挪到 ext4（见 1.1） |
| `Your python2 is missing for U-Boot` | 只检查命令存在 | 建 shim（见 3.2） |
| `Unable to find the ncurses libraries` | GCC 15 的 C23 默认 | `HOST_EXTRACFLAGS="-Wno-implicit-int"`（见 5.6） |
| `Your display is too small to run Menuconfig!` | 终端不足 19 行 × 80 列 | 拉高终端，或跳过 menuconfig 直接改文件 |
| `ERROR: No 'dtc'` | 缺 device-tree-compiler | `apt install device-tree-compiler` |
| `fdtget: libfdt.so.1: cannot open` | 运行库是独立包 | `apt install libfdt1` |
| `flex: not found` / `bison: not found` | Kconfig 解析需要 | `apt install flex bison` |
| `lz4: command not found` | 内核压缩需要 | `apt install lz4` |
| `mkfs.ext4: invalid option -- 'd'` | e2fsprogs 太老（< 1.43） | `apt install --only-upgrade e2fsprogs` |
| `chroot: ... Exec format error` | binfmt 未注册 | `sudo systemctl restart systemd-binfmt` |
| `error: rootfs.img's size exceed ... size limit!` | rootfs 超分区限制 | `./build.sh mod-parts` 调大，或改 lite 版 |
| `sudo: A terminal is required to authenticate` | 无 TTY | 在真实终端跑，或临时开免密（见 7.3） |

`Unable to find the ncurses libraries` **展开说明（GCC 15 专属）**

这条报错是**误导性的**，`libncurses-dev` 其实装着。真正原因是 `kconfig/lxdialog/check-lxdialog.sh` 用这段代码测试 ncurses 能否链接：

```c
#include CURSES_LOC
main() {}
```

`main()` 没有返回类型，是 K&R 写法。GCC 14 及以前只是 `-Wimplicit-int` 警告，**GCC 15 把默认方言切到 C23 后升级成错误**。脚本只要发现编译失败，就一律报「找不到 ncurses」，所以报错内容和根因完全对不上。

先确认自己的 GCC 版本：

```bash
gcc --version | head -1     # 15.x 会踩，13.x/14.x 不踩
```

修法见 **5.6**：`HOST_EXTRACFLAGS="-Wno-implicit-int"` 覆盖编译参数，不改 SDK 源码。

### 10.3 两个同根因的致命问题：残留挂载

两者根因相同（`umount` 没成功），只是暴露时机不同：

| | 开头就失败 | 结尾静默失败 |
| --- | --- | --- |
| 残留挂载来自 | 上一轮失败留下的 | 本轮 `sudo umount` 因密码超时失败 |
| 报错位置 | 开头 `rm -rf binary` | 结尾 `tar` 打包 |
| 报错特征 | 上千行 `Operation not permitted` | **仅 4 行** `Cannot open: Permission denied` |
| 危害 | 编译直接失败 | **静默生成废包，白等几十分钟** |

**开头就失败的现象：**

```
rm: cannot remove 'binary/sys/module/cfg80211/...': Operation not permitted
ERROR: exit code 1 from line 259
```

**结尾静默失败的现象：**

```
[sudo: authenticate] Password:
sudo: timed out                      ← 关键：卸载失败了
Run tar pack ubuntu-base-xfce-arm64-*.tar.gz
tar: binary/proc/sys/vm/drop_caches: Cannot open: Permission denied
```

只有 4 行，看起来像无关紧要的小问题，**实际上整台宿主机的** `/proc` **正在被打进包里**。

**为什么会产生残留**：`ch-mount.sh` 挂的是三个内核虚拟文件系统（`proc`/`sys`/`dev`），卸载只挂在 `trap finish ERR` 上。只要中途失败、Ctrl-C、或终端断开，卸载就来不及执行。下次 `rm -rf binary` 就删不掉这些挂载点——它们是宿主机内核的映射，不是普通文件。

**确认：**

```bash
grep LubanCat_SDK /proc/mounts        # 有输出就是残留
pgrep -af "tar zcf ubuntu-base"       # 中招时能看到 tar 还在跑（正常打包 1~2 分钟结束）
```

还可以查包里有没有 `proc/`（正常应为 0，实测中招时是 2346）：

```bash
cd ~/LubanCat_SDK/ubuntu22.04
tar -tzf ubuntu-base-*-*.tar.gz | grep -c "^binary/proc/"
```

**修复：**

```bash
# 先杀掉 tar（root 进程，必须 sudo）
sudo pkill -9 -f "tar zcf ubuntu-base-xfce"

# 三个都要卸，只卸 proc 不够
sudo umount -l ~/LubanCat_SDK/ubuntu22.04/binary/proc
sudo umount -l ~/LubanCat_SDK/ubuntu22.04/binary/sys
sudo umount -l ~/LubanCat_SDK/ubuntu22.04/binary/dev
grep ubuntu22.04/binary /proc/mounts        # 应为空

# 还要删废包
rm -f ~/LubanCat_SDK/ubuntu22.04/ubuntu-base-xfce-arm64-*.tar.gz
```

清理后直接重跑，**不需要删除整个** `binary/` **目录**（误删了也不要紧，脚本会重新解压 base 包重建，只是多花几分钟）。

`umount` 报 `target is busy` 时先 `-l`（懒卸载），还不行加 `-f`，仍残留用 `-l -R` 递归。

**避免**：跑 rootfs 前先 `sudo -v`；不要用 Ctrl-C 中断 rootfs；建议 `tmux` 或 `nohup` 防断线。

`scripts/03-build-ubuntu22.sh` 已内置自动清理（`cleanup_stale_mounts`），每轮 rootfs 编译前会先卸载 `binary/` 的 proc/sys/dev 残留，并检查 `output/update/Image/mount-tmp`——后者是 `mk-updateimg.sh` 写构建信息用的 rootfs 挂载点，上一轮 firmware 失败或中断后会残留，导致下轮打包必报 `umount: target is busy` 且不出 `update.img`。

### 10.4 烧录与启动阶段

| 现象                                                         | 原因                                     | 解法                                                                          |
| ---------------------------------------------------------- | -------------------------------------- | --------------------------------------------------------------------------- |
| `rkdeveloptool` 报 `command is invalid!`                    | 该分支没有烧整包命令                             | 改用 `upgrade_tool UF`（见 8.3）                                                 |
| 烧写「1 秒就成功」                                                 | `ul` 只是写 loader                        | 同上                                                                          |
| 上电卡在 `(initramfs)`，报 `unsupported feature(s): FEATURE_C12` | 目标系统 `e2fsck` 1.46.5 不认识 `orphan_file` | 见 5.5 / 7.4。**已进 initramfs 后** `fsck.ext4 -y` **救不了**，只能修镜像重烧               |
| 桌面黑屏只有鼠标指针                                                 | 多为 Mali 库与内核版本不匹配                      | ① 先用 lite 版验证基础显示；② 确认 `/lib/modules/` 目录名与内核版本一致；③ 检查 GPU 驱动与 `libmali` 版本 |

### 10.5 常见操作问答

**想改内核配置或设备树**

```bash
./build.sh kconfig      # 等价于 make menuconfig
./build.sh kernel
./build.sh firmware
```

**想节省磁盘**

`./build.sh cleanall` 清理 `output/`。`kernel-5.10/` 确定不用可直接删，省约 1.8 GB。

**编译完想确认内核与 rootfs 版本匹配**

```bash
cd ~/LubanCat_SDK
sudo mount -o loop,ro ubuntu22.04/ubuntu-rk356x-xfce-rootfs.img /tmp/chk
ls /tmp/chk/lib/modules/          # 应与内核版本一致
sudo umount /tmp/chk
```

---

## 十一、参考资料

- 鲁班猫通用 SDK manifests：<https://github.com/LubanCat/manifests>
- 野火在线文档《嵌入式 Linux 镜像构建与部署——基于 LubanCat-RK 系列板卡》：<https://doc.embedfire.com/linux/rk356x/build_and_deploy/zh/latest/index.html>
- repo 工具清华镜像（实测可用，脚本默认）：<https://mirrors.tuna.tsinghua.edu.cn/git/git-repo>
- repo 工具中科大镜像：<https://mirrors.ustc.edu.cn/aosp/git-repo>
- repo 工具官方源（仅作说明，国内直连 443 不通）：<https://gerrit.googlesource.com/git-repo>
- ext4 `orphan_file` 特性说明（e2fsprogs 1.47.0 引入）：<https://ext4.wiki.kernel.org/index.php/Ext4_Disk_Layout>
- 瑞芯微烧写工具 `upgrade_tool`：SDK 内 `tools/linux/Linux_Upgrade_Tool/`

---

## 附：配套自动化脚本和镜像

仓库在[qianzhongyang/lubancat-rk3568-image-build](https://github.com/qianzhongyang/lubancat-rk3568-image-build/tree/ubuntu/jammy)。

镜像发布页：[LubanCat-2 Ubuntu 22.04 XFCE 中文版 20261129](https://github.com/qianzhongyang/lubancat-rk3568-image-build/releases/tag/ubuntu22.04-xfce-cn-20261129)

国内下载镜像：[lubancat2-ubuntu22.04-xfce-cn-20261129-update.img.zst](https://gh-proxy.com/https://github.com/qianzhongyang/lubancat-rk3568-image-build/releases/download/ubuntu22.04-xfce-cn-20261129/lubancat2-ubuntu22.04-xfce-cn-20261129-update.img.zst)

本仓库 `scripts/` 目录下的三个脚本是本文命令的自动化封装，**与章节严格对应**：

| 脚本 | 对应章节 | 做什么 |
| --- | --- | --- |
| `01-install-deps.sh` | 第二章 + 第三章 | 装依赖、建 qemu 软链、建 python2 shim、检查 binfmt |
| `02-fetch-sdk.sh` | 第四章 | 装 repo、git 调优、校验文件系统、`repo init` + `sync` |
| `03-build-ubuntu22.sh` | 第五 + 七章 | 选 defconfig、切 jammy、清缓存、修 mk-image.sh、分步编译 |

> 第六章（中文化）是可选步骤，脚本不做改动，需要时按 6.2 手工执行。

```bash
cd ~/rk3568
./scripts/01-install-deps.sh
./scripts/02-fetch-sdk.sh
./scripts/03-build-ubuntu22.sh        # rootfs 阶段需 sudo，建议按 7.3 手工配置免密
```

第三个脚本的开关：

```bash
DESKTOP=lite ./scripts/03-build-ubuntu22.sh   # 无桌面版
DO_BUILD=0   ./scripts/03-build-ubuntu22.sh   # 只改配置不编译，用于复核
```

脚本内置了本文所有坑的规避：qemu 软链、python2 shim、强制清 `.config` 缓存、`orphan_file` 关闭与兜底检测、残留挂载清理、sudo 预认证。

**脚本只做到生成** `update.img` **为止**，烧录、首次登录验证仍需手动（需要硬件交互）。

> 脚本是可选工具，**本文始终是唯一权威依据**。手动执行反而更容易排查问题，因为能看到每一步的完整输出。

---

## 写在最后

本文每个坑都是实际踩过并解决后才写下来的。新版 Ubuntu 编译老版 SDK 的问题，本质上都是**版本漂移**：

- 宿主机工具比目标系统新 → 引入目标系统不认识的东西（`orphan_file`）
- 宿主机包名比官方文档新 → 照着装会失败（`qemu-user-static`、`pkg-config`）
- 脚本硬编码路径比发行版新 → 找不到文件（`qemu-aarch64-static`）

遇到报错时一个很有用的思路是：**先怀疑版本差异，而不是怀疑操作错了**。

官方的编译脚本写于几年前，能跑通说明大方向没问题，出问题的地方往往就在这些细节上。祝你编译顺利 🎉
