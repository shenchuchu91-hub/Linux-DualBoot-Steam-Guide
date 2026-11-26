<img alt="Linux-DualBoot-Steam-Guide · 雨还在下" src="./assets/header.svg" width="100%" />

# Win + Arch 双系统

时间差 8 小时、Windows 盘在 Linux 里只读、GRUB 看不到 Windows、Steam 跨盘闪退。改注册表、关休眠、改 `fstab` 之前先看对应那一节。

## 目录

1. [Antigravity 改成中文](#1-antigravity-改成中文)
2. [时间和 NTFS、GRUB、EFI](#2-时间和-ntfsgrubefi)
3. [Steam](#3-steam)
4. [输入法、独显、grub-mkconfig](#4-输入法独显grub-mkconfig)

## 1. Antigravity 改成中文

1. 打开软件。
2. `Ctrl` + `Shift` + `P`。
3. 选 `Configure Display Language`。
4. 选 `zh-cn`。列表里没有就先 `Install Additional Languages...`，装 Chinese (Simplified) Language Pack。
5. 重启。

或者启动时加参数：

```bash
antigravity --lang=zh-CN
```

桌面文件 `/usr/share/applications/antigravity.desktop` 的 `Exec` 可以写成：

```ini
Exec=env LANG=zh_CN.UTF-8 antigravity --lang=zh-CN %U
```

## 2. 时间和 NTFS、GRUB、EFI

### 差 8 小时

Windows 把主板上的钟当成当地时间，Linux 把它当成 UTC。在 Linux 里改成跟 Windows 一样用当地时间：

```bash
timedatectl set-local-rtc 1 --adjust-system-clock
```

### NTFS 只读

Windows 的「快速启动」关机时没真正卸掉磁盘。Linux 里就会 `Read-only file system`。

1. Windows：控制面板 → 硬件和声音 → 电源选项。
2. 「选择电源按钮的功能」→「更改当前不可用的设置」。
3. 去掉「启用快速启动」。
4. 管理员终端：`powercfg -h off`。

### GRUB 里没有 Windows

```bash
sudo pacman -S os-prober ntfs-3g
sudo nano /etc/default/grub
```

确认有这一行，没有 `#`：

```text
GRUB_DISABLE_OS_PROBER=false
```

```bash
LANGUAGE=en_US.UTF-8 LANG=en_US.UTF-8 sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### EFI 分区太小

有的机器出厂 EFI 只有 100MB，内核镜像放不下。给 Linux 单独划 512MB 到 1GB 的 FAT32，挂到 `/boot`。已经装好的系统上扩这个分区要先备份，不要在这篇里随手改。

## 3. Steam

### Windows 盘上的游戏库一开就闪退

Proton 要在 `compatdata` 里建符号链接。NTFS 按普通方式挂上来时做不到。

把盘挂上，权限交给自己的用户。`uid` / `gid` 用 `id` 看，不一定是 1000：

```fstab
UUID=你的NTFS分区UUID /mnt/Games ntfs-3g uid=1000,gid=1000,fmask=0022,dmask=0022,windows_names,nofail 0 0
```

游戏可以留在 NTFS 上。兼容层目录放在 Linux 自己的分区：

```bash
mkdir -p ~/.local/share/Steam/steamapps/compatdata
```

### 中文是方块

```bash
sudo pacman -S noto-fonts-cjk ttf-liberation wqy-microhei
```

### 手柄没反应

```bash
sudo pacman -S steam-devices
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### 着色器占磁盘

Steam → 设置 → 着色器预缓存。卸掉的游戏，缓存不会总是跟着走，在这里清。

## 4. 输入法、独显、grub-mkconfig

Steam、Electron、Antigravity 里打不出中文时，把这些写进 `~/.config/environment.d/im.conf` 或 `/etc/environment`：

```ini
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
SDL_IM_MODULE=fcitx
```

Electron 再加启动参数 `--enable-wayland-ime`。

独显没有被用到时，看 [moe-game-launcher](https://github.com/shenchuchu91-hub/moe-game-launcher)，或者自己加上 Prime 的环境变量。

`grub-mkconfig` 在中文终端里报字符集错误：

```bash
LANGUAGE=en_US.UTF-8 LANG=en_US.UTF-8 sudo grub-mkconfig -o /boot/grub/grub.cfg
```

<p align="center"><sub>雨还在下</sub></p>

<img alt="雨还在下 · 屏幕常亮" src="./assets/footer.svg" width="100%" />
