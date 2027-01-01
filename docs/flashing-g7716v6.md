# G7716V6 免 TTL 刷 ZWRT 复盘：为什么不行，以及最终怎么修好

> 北京移动 ZXHN G7716V6（ZX279133 / 256 MiB SPI-NAND / 1 GiB DDR4）
>
> 记录时间：2026-12-30 ～ 2027-01-01
> 关联文档：`折腾日记.md`、`README.md`、`分区备份/SHA256SUMS.txt`

---

## 〇、结论速览

| 问题 | 结论 |
|---|---|
| 免 TTL 第一脚（启动 initramfs）成功了吗？ | **成功了**。20.5 MB 精简 `initramfs.itb` 经 TFTP 完整传输并直接启动 ZWRT |
| 那"免 TTL 不行"到底指什么？ | 指 **`sysupgrade -n` 持久化之后的重启**：U-Boot 仍用原厂 `zxboot` + 14 分区 `mtdparts`，找不到 ZTE version header，系统起不来、网络失联 |
| 根因 | **sysupgrade 后未同步 U-Boot 持久化启动参数**（`mtdparts` / `bootcmd` / `initrd_high`） |
| 自恢复 env 为什么没兜住？ | 它只在 U-Boot 阶段先恢复 `bootcmd=zxboot` 再 TFTP/bootm，**保护边界止于 bootm 成功**；进入 ZWRT 后的 sysupgrade 与后续重启不在保护范围内 |
| 校准分区坏了吗？ | **没有**。`parameter tags`（光模块校准）、`wlan`（Wi‑Fi 校准）等保留分区 SHA256 与原厂逐字节一致 |
| 最终怎么修好？ | TTL 进 U-Boot，补写 8 分区 `mtdparts` + `bootcmd` + `initrd_high` 并 `saveenv`，重启即进入正式 ZWRT；随后直接 `sysupgrade -n` 换成完整版 |
| 最终系统 | `ZWRT 25.12-SNAPSHOT-261230-2344`（`r39311-8c7d5d7d8e`），含 `ath12k` Wi‑Fi7 驱动 |

---

## 一、先把"体积限制"这件事说清楚

免 TTL 方案之所以反复纠结固件体积，是因为**原厂 U-Boot 的 TFTP/bootm 第一脚**需要把 `initramfs.itb` 加载到内存 `0x88000000` 再 `bootm 0x88000000#config-1`。上游 G7715V5 文档建议 `< 16 MiB`，原因是对应机型的 `kernel` 分区窗口为 16 MiB，且小镜像在内存布局上更保守；**这不是物理硬限制**。

本机实测结果：

| 固件 | 大小 | 结果 |
|---|---|---|
| 完整版 `zwrt-g7716v6-initramfs.itb` | 25,963,952 B（24.8 MiB） | 未走 TFTP 启动 |
| 精简版（关 `kmod-ath12k`、`ath12k-firmware-qcn9274`、`wpad-openssl`）`zwrt20m.itb` | 21,466,872 B（20.5 MB） | **TFTP 41928 块完整传输，bootm 成功，ZWRT 正常启动** ✅ |

**结论：20.5 MB 可以直接跑，不必强行压到 16 MiB。** 体积不是本次失败的原因。

---

## 二、免 TTL 方案的设计与执行回顾

### 2.1 前提：U-Boot env 读写链路验证（Stage 0 金丝雀）

G7716V6 原厂 U-Boot env 存放在 `u-boot` 分区（原厂 `/dev/mtd1`）偏移 `0x280000`、长度 `0x20000`（128 KiB），格式为**明文 + 4 字节小端 IEEE CRC32**。

- 原厂 env：stored CRC32 = computed CRC32 = `0x0e933c39`，`bootcmd=zxboot`，`versioninfo=U-Boot V3.0.6P1N13 20251001191746`
- 设备端 `/bin/nand kerase/kwrite` 受 `issafemode` 用户态门控（`kerase` 返回 0 但不擦，`kwrite` 返回 255，打印 `issafemode,1259`）
- **可行写入路径**：`/dev/mtdblock1` 整块写第 20 个 128 KiB 块
  ```sh
  dd if=/tmp/env.bin of=/dev/mtdblock1 bs=131072 seek=20 count=1 conv=notrunc
  ```
  `20 * 131072 = 0x280000`

Stage 0 金丝雀 env 仅把 `bootcmd` 改为自恢复命令并重算 CRC32（`0x26de3275`）：

```text
bootcmd=setenv zwrt_test ok; setenv bootcmd zxboot; saveenv; zxboot
```

重启后验证 `zwrt_test=ok`、`bootcmd=zxboot`、金丝雀命令消失 → **STAGE0=PASS**，证明 env 读写链路完全可靠。

### 2.2 自恢复 env（20.5 MB 方案）

```text
bootcmd=setenv bootcmd zxboot; saveenv; tftpboot 0x88000000 zwrt20m.itb; bootm 0x88000000#config-1
ipaddr=192.168.100.2
serverip=192.168.100.169
CRC32=0x9ad5abc7  CRC4=c7 abd5 9a
```

设计意图：U-Boot 一上来先把 `bootcmd` 恢复成 `zxboot` 并 `saveenv`，**即使 TFTP/bootm 失败，重启也能回原厂**；然后再尝试加载 20.5 MB initramfs。

配合 ZTE 定制 TFTP 兼容服务（全程单 socket 绑定 UDP 69，ACK 发往 69，而非 RFC1350 临时端口）后，TFTP 完整传输 41928 块 / 21,466,872 字节，`bootm 0x88000000#config-1` 成功进入 ZWRT initramfs：

```text
DISTRIB_ID='ZWRT'
DISTRIB_RELEASE='25.12-SNAPSHOT-270101-1406'
DISTRIB_TARGET='zte/zx279133'
```

此时 SSH 核验保留分区 SHA256：`u-boot` / `others` / `parameter tags` / `wlan` / `middle` 全部与原厂一致，`usercfg` 正常变化。

### 2.3 断链点：`sysupgrade -n`

SCP 上传正式 `sysupgrade.bin` 并校验后执行：

```sh
sysupgrade -n /tmp/zwrt-sysupgrade.bin
```

日志出现 `save_partitions: 1`，SSH 断开。重启后：
- 无 DHCP、无 SSH、无 telnet、无 ARP
- 用户设 `192.168.1.177/24`、加 `192.168.100.177/24`、改回 DHCP 并断电 30 秒重启，均无效
- 以太网链路 `1 Gbps Up`，物理连接正常，设备系统未服务

---

## 三、根因拆解（三层）

### 3.1 直接原因：U-Boot 仍用原厂启动参数

TTL 接上后，U-Boot 日志直接给出了答案：

```text
Creating 14 MTD partitions on "spi-nand0"
Loading Environment from NAND... OK
zxboot_load_image,3221: i 0,partition kernel1
do_search,3011: offset 1700000, size=3000000
do_search,3079: not found version header!
zxboot_load_image,3221: i 1,partition kernel2
do_search,3011: offset 4700000, size=3000000
do_search,3079: not found version header!
zxboot_load_image,3231: header crc failed
```

`printenv` 显示 `bootcmd=zxboot`、`mtdparts` 仍是原厂 14 分区、`bootargs` 仍是原厂 `root=/dev/mtdblock12`。

而 `sysupgrade` 已经把 ZWRT 裸 FIT 写到了 `0x1700000`（U-Boot 只读校验）：

```text
88000000: edfe0dd0 50fb7300 ...   ← 0xd00dfeed = FIT magic
          "ARM64 OpenWrt FIT (Flattened Image Tree)"
          "ARM64 OpenWrt Linux-7.3.10"
```

原厂 `zxboot` 找的是带 ZTE version header 的分区镜像，找不到裸 FIT → `header crc failed` → 进不了系统。

### 3.2 设计缺陷：自恢复 env 的保护边界

自恢复 env 在 U-Boot 阶段做的第一件事就是 `setenv bootcmd zxboot; saveenv`，于是：

| 阶段 | 是否受自恢复 env 保护 |
|---|---|
| TFTP 下载失败 / `bootm` 失败 | ✅ 重启回原厂 `zxboot` |
| `bootm` 成功进入 ZWRT initramfs | ✅ 已完成使命 |
| `sysupgrade` 写入 kernel + UBI | ❌ 不覆盖 |
| `sysupgrade` 后重启 | ❌ **此时 env 已是 `zxboot` + 原厂 14 分区** |

也就是说，**自恢复 env 只保护"第一脚起不来"，不保护"持久化后重启"**。这是免 TTL 方案真正的漏洞。

### 3.3 认知偏差：`save_partitions: 1`

`sysupgrade` 日志里的 `save_partitions: 1` 只表示保留分区/配置区策略，**不等同于自动修改 U-Boot 的 `mtdparts / bootcmd / bootargs`**。G7615AV5 当时能成功，正是因为 sysupgrade 后额外补写了 `mtdparts / bootcmd`；G7716V6 这次漏掉了这一步。

---

## 四、排除清单（证明不是别的原因）

| 怀疑项 | 实测结论 |
|---|---|
| 20.5 MB 太大，U-Boot 加载不了 | ❌ 排除：TFTP 41928 块完整传输，`bootm` 成功进 ZWRT |
| U-Boot env 写不进去 / CRC 错 | ❌ 排除：Stage 0 金丝雀 PASS，`saveenv` 正常 |
| `sysupgrade` 没写成功 | ❌ 排除：`0x1700000` 处已是完整 ARM64 OpenWrt FIT |
| 光模块 / Wi‑Fi 校准被擦 | ❌ 排除：见第九节 SHA256 全表，逐字节一致 |
| 网线 / 网口 / 电脑 IP 设置问题 | ❌ 排除：链路 1 Gbps Up，TTL 日志证实是 U-Boot 找不到内核头 |

---

## 五、TTL 恢复过程（含两个关键排障）

### 5.1 四连 UART 焊盘定义（纠正此前的 5 连误判）

G7716V6 板子是**四连焊盘**，不是 5 连。同平台 G7615AV5 / G7715V5 / F7615UV3b 社区实测（#193）一致，**最左侧方形焊盘为 1 号 VCC**：

| 焊盘（左→右） | 定义 | 接 USB-TTL |
|---|---|---|
| 1（方形/带环） | `VCC` 3.3V | **留空，严禁接** |
| 2 | `TXD`（板子发） | 接 USB-TTL 的 `RXD` |
| 3 | `RXD`（板子收） | 接 USB-TTL 的 `TXD` |
| 4 | `GND` | 接 USB-TTL 的 `GND` |

串口参数 `115200 8N1`，COM58 为 TTL 口（CH343 双口 USB-TTL，MI_00 = COM58，MI_02 = COM57）。

### 5.2 串口工具 0 字节的根因：DCB 硬件流控设错

`F:\G7615AV5-备份\serialwin.py` 原代码：

```python
dcb.Flags = 0x01 | 0x02 | 0x04 | 0x08 | 0x10  # 注释误当成 DTR/RTS 使能
```

Win32 DCB 实际位定义中，`0x01` = `fOutxCtsFlow`、`0x02` = `fOutxDsrFlow`，也就是**打开了 CTS/DSR 硬件流控**。CH343 双口模块的 CTS/DSR 悬空，Windows 于是直接阻断 TX 输出，导致回环测试和板子探测全部 0 字节。

修正为（DTR/RTS 常开，无硬件/软件流控）：

```python
# fDtrControl=0x10 (ENABLE), fRtsControl=0x1000 (ENABLE)
dcb.Flags = 0x10 | 0x1000
```

修正后 COM58 立刻输出完整 U-Boot 启动日志并停在 `=>`。

### 5.3 补写 ZWRT 持久化参数

按上游 G7715V5 实机验证的参数写入（前 6 个只读分区偏移与大小**完全不变**，仅合并后面的可写区）：

```text
setenv mtdparts 'mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),2m@0x500000(parameter tags),2m@0x700000(wlan),8m@0x900000(usercfg),6m@0x1100000(middle),16m@0x1700000(kernel),217m@0x2700000(ubi)'
setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
setenv initrd_high 0x8f800000
saveenv
```

`fdt_high=84000000` 原厂已正确，无需改。`saveenv` 只擦写 `u-boot` 分区内 `0x280000~0x300000` 的 env 块。

重启后完整启动链验证通过：

```text
Creating 9 MTD partitions on "spi-nand0"
## Loading kernel from FIT Image at 88000000 ... Using 'config-1'
   ARM64 OpenWrt Linux-7.3.10 / zte_g7716v6 device tree blob
   Verifying Hash Integrity ... crc32+ sha1+ OK
VFS: Mounted root (squashfs)
UBIFS (ubi0:2): mounted UBI device 0, volume 2, name "rootfs_data"
mount_root: switching to ubifs overlay
procd: - init -
```

断电冷启动同样通过（`uptime=0 min` 重新起，SSH 与 8 分区正常）。

---

## 六、完整版固件与主题路径 bug

U-Boot 参数修好后，直接 SSH 上传完整版 `zwrt-g7716v6-sysupgrade.bin`（29,450,533 B，SHA256 `4e9b0f6f2b614f2feb6da2b8856314372327d5f4f401a977608116d774dab642`）执行 `sysupgrade -n`，**无需 TTL 介入**，自动重启进入 `ZWRT 25.12-SNAPSHOT-261230-2344`，`ath12k.ko` / `mac80211.ko` 到位。

> 注：该次 sysupgrade 重建 UBI 耗时约 3 分钟，等待窗口过短会误判为失联。

**顺带修掉的固件打包 bug**：LuCI 已装 `luci-theme-bootstrap`，但 `/etc/config/luci` 默认 `mediaurlbase='/luci-static/maofan'`，该目录不存在 → CSS 404 → 页面无样式。修法：

```sh
uci set luci.main.mediaurlbase='/luci-static/bootstrap'
uci set luci.main.lang='zh_cn'

> 北京移动 ZXHN G7716V6（ZX279133 / 256 MiB SPI-NAND / 1 GiB DDR4）
>
> 记录时间：2026-12-30 ～ 2027-01-01
> 关联文档：`折腾日记.md`、`README.md`、`分区备份/SHA256SUMS.txt`

---

## 〇、结论速览

| 问题 | 结论 |
|---|---|
| 免 TTL 第一脚（启动 initramfs）成功了吗？ | **成功了**。20.5 MB 精简 `initramfs.itb` 经 TFTP 完整传输并直接启动 ZWRT |
| 那"免 TTL 不行"到底指什么？ | 指 **`sysupgrade -n` 持久化之后的重启**：U-Boot 仍用原厂 `zxboot` + 14 分区 `mtdparts`，找不到 ZTE version header，系统起不来、网络失联 |
| 根因 | **sysupgrade 后未同步 U-Boot 持久化启动参数**（`mtdparts` / `bootcmd` / `initrd_high`） |
| 自恢复 env 为什么没兜住？ | 它只在 U-Boot 阶段先恢复 `bootcmd=zxboot` 再 TFTP/bootm，**保护边界止于 bootm 成功**；进入 ZWRT 后的 sysupgrade 与后续重启不在保护范围内 |
| 校准分区坏了吗？ | **没有**。`parameter tags`（光模块校准）、`wlan`（Wi‑Fi 校准）等保留分区 SHA256 与原厂逐字节一致 |
| 最终怎么修好？ | TTL 进 U-Boot，补写 8 分区 `mtdparts` + `bootcmd` + `initrd_high` 并 `saveenv`，重启即进入正式 ZWRT；随后直接 `sysupgrade -n` 换成完整版 |
| 最终系统 | `ZWRT 25.12-SNAPSHOT-261230-2344`（`r39311-8c7d5d7d8e`），含 `ath12k` Wi‑Fi7 驱动 |

---

## 一、先把"体积限制"这件事说清楚

免 TTL 方案之所以反复纠结固件体积，是因为**原厂 U-Boot 的 TFTP/bootm 第一脚**需要把 `initramfs.itb` 加载到内存 `0x88000000` 再 `bootm 0x88000000#config-1`。上游 G7715V5 文档建议 `< 16 MiB`，原因是对应机型的 `kernel` 分区窗口为 16 MiB，且小镜像在内存布局上更保守；**这不是物理硬限制**。

本机实测结果：

| 固件 | 大小 | 结果 |
|---|---|---|
| 完整版 `zwrt-g7716v6-initramfs.itb` | 25,963,952 B（24.8 MiB） | 未走 TFTP 启动 |
| 精简版（关 `kmod-ath12k`、`ath12k-firmware-qcn9274`、`wpad-openssl`）`zwrt20m.itb` | 21,466,872 B（20.5 MB） | **TFTP 41928 块完整传输，bootm 成功，ZWRT 正常启动** ✅ |

**结论：20.5 MB 可以直接跑，不必强行压到 16 MiB。** 体积不是本次失败的原因。

---

## 二、免 TTL 方案的设计与执行回顾

### 2.1 前提：U-Boot env 读写链路验证（Stage 0 金丝雀）

G7716V6 原厂 U-Boot env 存放在 `u-boot` 分区（原厂 `/dev/mtd1`）偏移 `0x280000`、长度 `0x20000`（128 KiB），格式为**明文 + 4 字节小端 IEEE CRC32**。

- 原厂 env：stored CRC32 = computed CRC32 = `0x0e933c39`，`bootcmd=zxboot`，`versioninfo=U-Boot V3.0.6P1N13 20251001191746`
- 设备端 `/bin/nand kerase/kwrite` 受 `issafemode` 用户态门控（`kerase` 返回 0 但不擦，`kwrite` 返回 255，打印 `issafemode,1259`）
- **可行写入路径**：`/dev/mtdblock1` 整块写第 20 个 128 KiB 块
  ```sh
  dd if=/tmp/env.bin of=/dev/mtdblock1 bs=131072 seek=20 count=1 conv=notrunc
  ```
  `20 * 131072 = 0x280000`

Stage 0 金丝雀 env 仅把 `bootcmd` 改为自恢复命令并重算 CRC32（`0x26de3275`）：

```text
bootcmd=setenv zwrt_test ok; setenv bootcmd zxboot; saveenv; zxboot
```

重启后验证 `zwrt_test=ok`、`bootcmd=zxboot`、金丝雀命令消失 → **STAGE0=PASS**，证明 env 读写链路完全可靠。

### 2.2 自恢复 env（20.5 MB 方案）

```text
bootcmd=setenv bootcmd zxboot; saveenv; tftpboot 0x88000000 zwrt20m.itb; bootm 0x88000000#config-1
ipaddr=192.168.100.2
serverip=192.168.100.169
CRC32=0x9ad5abc7  CRC4=c7 abd5 9a
```

设计意图：U-Boot 一上来先把 `bootcmd` 恢复成 `zxboot` 并 `saveenv`，**即使 TFTP/bootm 失败，重启也能回原厂**；然后再尝试加载 20.5 MB initramfs。

配合 ZTE 定制 TFTP 兼容服务（全程单 socket 绑定 UDP 69，ACK 发往 69，而非 RFC1350 临时端口）后，TFTP 完整传输 41928 块 / 21,466,872 字节，`bootm 0x88000000#config-1` 成功进入 ZWRT initramfs：

```text
DISTRIB_ID='ZWRT'
DISTRIB_RELEASE='25.12-SNAPSHOT-270101-1406'
DISTRIB_TARGET='zte/zx279133'
```

此时 SSH 核验保留分区 SHA256：`u-boot` / `others` / `parameter tags` / `wlan` / `middle` 全部与原厂一致，`usercfg` 正常变化。

### 2.3 断链点：`sysupgrade -n`

SCP 上传正式 `sysupgrade.bin` 并校验后执行：

```sh
sysupgrade -n /tmp/zwrt-sysupgrade.bin
```

日志出现 `save_partitions: 1`，SSH 断开。重启后：
- 无 DHCP、无 SSH、无 telnet、无 ARP
- 用户设 `192.168.1.177/24`、加 `192.168.100.177/24`、改回 DHCP 并断电 30 秒重启，均无效
- 以太网链路 `1 Gbps Up`，物理连接正常，设备系统未服务

---

## 三、根因拆解（三层）

### 3.1 直接原因：U-Boot 仍用原厂启动参数

TTL 接上后，U-Boot 日志直接给出了答案：

```text
Creating 14 MTD partitions on "spi-nand0"
Loading Environment from NAND... OK
zxboot_load_image,3221: i 0,partition kernel1
do_search,3011: offset 1700000, size=3000000
do_search,3079: not found version header!
zxboot_load_image,3221: i 1,partition kernel2
do_search,3011: offset 4700000, size=3000000
do_search,3079: not found version header!
zxboot_load_image,3231: header crc failed
```

`printenv` 显示 `bootcmd=zxboot`、`mtdparts` 仍是原厂 14 分区、`bootargs` 仍是原厂 `root=/dev/mtdblock12`。

而 `sysupgrade` 已经把 ZWRT 裸 FIT 写到了 `0x1700000`（U-Boot 只读校验）：

```text
88000000: edfe0dd0 50fb7300 ...   ← 0xd00dfeed = FIT magic
          "ARM64 OpenWrt FIT (Flattened Image Tree)"
          "ARM64 OpenWrt Linux-7.3.10"
```

原厂 `zxboot` 找的是带 ZTE version header 的分区镜像，找不到裸 FIT → `header crc failed` → 进不了系统。

### 3.2 设计缺陷：自恢复 env 的保护边界

自恢复 env 在 U-Boot 阶段做的第一件事就是 `setenv bootcmd zxboot; saveenv`，于是：

| 阶段 | 是否受自恢复 env 保护 |
|---|---|
| TFTP 下载失败 / `bootm` 失败 | ✅ 重启回原厂 `zxboot` |
| `bootm` 成功进入 ZWRT initramfs | ✅ 已完成使命 |
| `sysupgrade` 写入 kernel + UBI | ❌ 不覆盖 |
| `sysupgrade` 后重启 | ❌ **此时 env 已是 `zxboot` + 原厂 14 分区** |

也就是说，**自恢复 env 只保护"第一脚起不来"，不保护"持久化后重启"**。这是免 TTL 方案真正的漏洞。

### 3.3 认知偏差：`save_partitions: 1`

`sysupgrade` 日志里的 `save_partitions: 1` 只表示保留分区/配置区策略，**不等同于自动修改 U-Boot 的 `mtdparts / bootcmd / bootargs`**。G7615AV5 当时能成功，正是因为 sysupgrade 后额外补写了 `mtdparts / bootcmd`；G7716V6 这次漏掉了这一步。

---

## 四、排除清单（证明不是别的原因）

| 怀疑项 | 实测结论 |
|---|---|
| 20.5 MB 太大，U-Boot 加载不了 | ❌ 排除：TFTP 41928 块完整传输，`bootm` 成功进 ZWRT |
| U-Boot env 写不进去 / CRC 错 | ❌ 排除：Stage 0 金丝雀 PASS，`saveenv` 正常 |
| `sysupgrade` 没写成功 | ❌ 排除：`0x1700000` 处已是完整 ARM64 OpenWrt FIT |
| 光模块 / Wi‑Fi 校准被擦 | ❌ 排除：见第九节 SHA256 全表，逐字节一致 |
| 网线 / 网口 / 电脑 IP 设置问题 | ❌ 排除：链路 1 Gbps Up，TTL 日志证实是 U-Boot 找不到内核头 |

---

## 五、TTL 恢复过程（含两个关键排障）

### 5.1 四连 UART 焊盘定义（纠正此前的 5 连误判）

G7716V6 板子是**四连焊盘**，不是 5 连。同平台 G7615AV5 / G7715V5 / F7615UV3b 社区实测（#193）一致，**最左侧方形焊盘为 1 号 VCC**：

| 焊盘（左→右） | 定义 | 接 USB-TTL |
|---|---|---|
| 1（方形/带环） | `VCC` 3.3V | **留空，严禁接** |
| 2 | `TXD`（板子发） | 接 USB-TTL 的 `RXD` |
| 3 | `RXD`（板子收） | 接 USB-TTL 的 `TXD` |
| 4 | `GND` | 接 USB-TTL 的 `GND` |

串口参数 `115200 8N1`，COM58 为 TTL 口（CH343 双口 USB-TTL，MI_00 = COM58，MI_02 = COM57）。

### 5.2 串口工具 0 字节的根因：DCB 硬件流控设错

`F:\G7615AV5-备份\serialwin.py` 原代码：

```python
dcb.Flags = 0x01 | 0x02 | 0x04 | 0x08 | 0x10  # 注释误当成 DTR/RTS 使能
```

Win32 DCB 实际位定义中，`0x01` = `fOutxCtsFlow`、`0x02` = `fOutxDsrFlow`，也就是**打开了 CTS/DSR 硬件流控**。CH343 双口模块的 CTS/DSR 悬空，Windows 于是直接阻断 TX 输出，导致回环测试和板子探测全部 0 字节。

修正为（DTR/RTS 常开，无硬件/软件流控）：

```python
# fDtrControl=0x10 (ENABLE), fRtsControl=0x1000 (ENABLE)
dcb.Flags = 0x10 | 0x1000
```

修正后 COM58 立刻输出完整 U-Boot 启动日志并停在 `=>`。

### 5.3 补写 ZWRT 持久化参数

按上游 G7715V5 实机验证的参数写入（前 6 个只读分区偏移与大小**完全不变**，仅合并后面的可写区）：

```text
setenv mtdparts 'mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),2m@0x500000(parameter tags),2m@0x700000(wlan),8m@0x900000(usercfg),6m@0x1100000(middle),16m@0x1700000(kernel),217m@0x2700000(ubi)'
setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
setenv initrd_high 0x8f800000
saveenv
```

`fdt_high=84000000` 原厂已正确，无需改。`saveenv` 只擦写 `u-boot` 分区内 `0x280000~0x300000` 的 env 块。

重启后完整启动链验证通过：

```text
Creating 9 MTD partitions on "spi-nand0"
## Loading kernel from FIT Image at 88000000 ... Using 'config-1'
   ARM64 OpenWrt Linux-7.3.10 / zte_g7716v6 device tree blob
   Verifying Hash Integrity ... crc32+ sha1+ OK
VFS: Mounted root (squashfs)
UBIFS (ubi0:2): mounted UBI device 0, volume 2, name "rootfs_data"
mount_root: switching to ubifs overlay
procd: - init -
```

断电冷启动同样通过（`uptime=0 min` 重新起，SSH 与 8 分区正常）。

---

## 六、完整版固件与主题路径 bug

U-Boot 参数修好后，直接 SSH 上传完整版 `zwrt-g7716v6-sysupgrade.bin`（29,450,533 B，SHA256 `4e9b0f6f2b614f2feb6da2b8856314372327d5f4f401a977608116d774dab642`）执行 `sysupgrade -n`，**无需 TTL 介入**，自动重启进入 `ZWRT 25.12-SNAPSHOT-261230-2344`，`ath12k.ko` / `mac80211.ko` 到位。

> 注：该次 sysupgrade 重建 UBI 耗时约 3 分钟，等待窗口过短会误判为失联。

**顺带修掉的固件打包 bug**：LuCI 已装 `luci-theme-bootstrap`，但 `/etc/config/luci` 默认 `mediaurlbase='/luci-static/maofan'`，该目录不存在 → CSS 404 → 页面无样式。修法：

```sh
uci set luci.main.mediaurlbase='/luci-static/bootstrap'
uci set luci.main.lang='zh_cn'
uci commit luci
/etc/init.d/uhttpd restart
```

重新 `sysupgrade` 刷同包后此 bug 会复现，需要再执行一次。

---

## 七、改进后的正确流程

### 路线 A：TTL 首次刷入（推荐，可随时救砖）

1. 完整备份 `u-boot` / `others` / `parameter tags` / `wlan` / `usercfg` / `middle`，保存 `printenv` 与 `mtd list` 留档
2. TTL `115200 8N1`，四连焊盘只接 2/3/4，上电连按回车停在 `=>`
3. `tftpboot 0x88000000 <initramfs.itb>; bootm 0x88000000#config-1`
4. 确认 `/proc/mtd` 已是 8 分区、校准分区 SHA256 未变
5. `sysupgrade -n <sysupgrade.bin>`
6. **重启打断进 U-Boot，补写 `mtdparts / bootcmd / initrd_high` 并 `saveenv`**（关键步骤，不可省）
7. 断电冷启动验证 + 再次核对校准分区 SHA256

### 路线 B：免 TTL 首次刷入（可行但必须补上缺口）

本次实测证明：**免 TTL 启动 initramfs 完全可行**，缺口只在持久化。若坚持全程免 TTL，必须在 **initramfs 里、执行 `sysupgrade` 之前**，把上述永久 8 分区 `mtdparts` 与 `bootcmd` 构造好（明文 + 小端 CRC32）写入 `/dev/mtdblock1` 第 20 块并校验，然后再 `sysupgrade`；这样重启后 U-Boot 会直接按 `mtd read kernel ...; bootm ...#config-1` 引导新系统。

代价与风险：
- 永久 `bootcmd` 写入后，一旦 `sysupgrade` 失败，重启不再自动回原厂 `zxboot`（kernel 分区为空会失败），只能靠 TTL 兜底
- 没有原厂系统回退槽（8 分区 UBI 布局合并了 kernel1/kernel2/osgi/plugin/rootfs）
- 因此**免 TTL 的可靠性低于路线 A**，仅适合已完整备份、且接受 TTL 兜底的场景

### 给上游 ZWRT 文档的修订建议

`docs/flashing/ttl-flash-g7715v5.md` 的 2.2 免拆流程把"永久 bootcmd 写入"放在 Stage 2、`sysupgrade` 之前，这个顺序是对的；建议补充三条实测经验：

1. 明确警示：**若采用"自恢复 env（先恢复 `zxboot` 再 TFTP/bootm）"的变体，绝不能让 `bootcmd` 恢复成 `zxboot` 后直接 sysupgrade**，必须在 sysupgrade 前固化 8 分区 `mtdparts / bootcmd`
2. 记录 `save_partitions: 1` 不等于自动同步 U-Boot 启动参数，避免误判
3. G7716V6 实测补充：20.5 MB initramfs 可直接 TFTP 启动；四连 UART 焊盘 1=VCC/2=TXD/3=RXD/4=GND；`luci.main.mediaurlbase` 默认指向缺失的 `maofan` 目录需改 `bootstrap`

---

## 八、最终校准分区核验表（完整版运行后）

| 分区 | 设备节点 | 当前 SHA256 | 原厂备份 SHA256 | 结论 |
|---|---|---|---|---|
| `u-boot` 代码区 `0~0x280000` | `mtdblock0` | `22062f142e0803767ca076618e9958b15a7e9fe4076ef40478815cb140d4ca17` | 同 | ✅ 一致（仅 env 块按预期改写） |
| `others` | `mtdblock1` | `e40228219d3ee109a86f13950cbb0435e4e97552eb1f8a7c332f28ba130f8ef6` | 同 | ✅ 一致 |
| `parameter tags`（光模块校准） | `mtdblock2` | `5a6d271dab31bfd083e2f5374c71b044128c667f2660fb794e8d530f7d43367a` | 同 | ✅ 一致 |
| `wlan`（Wi‑Fi 校准） | `mtdblock3` | `872e0e563e0bf03149336dc2a39888962114cbcdd9c7177126da6d592ac27780` | 同 | ✅ 一致 |
| `middle` | `mtdblock5` | `7d333ab0fce26d8901ab4b7d1922f3d989d194833e3f00e7f318950604ceeb09` | 同 | ✅ 一致 |
| `usercfg` | `mtdblock4` | `b69458094aaca2afa09b9ca71b06ce245bd2091b2cd55aa39ef02f79d60dc926` | `790f2c5c...` | 正常变化（`sysupgrade -n` 重建账户/配置） |

---

## 九、关键文件索引

| 文件 | 说明 |
|---|---|
| `分区备份/SHA256SUMS.txt` | 原厂保留分区备份校验值 |
| `固件/zwrt-g7716v6-initramfs.itb` | 完整版 initramfs（25,963,952 B） |
| `固件/zwrt-g7716v6-sysupgrade.bin` | 完整版持久化包（29,450,533 B，`261230-2344`） |
| `固件/slim/` | 精简版 `270101-1406` 的 initramfs（20.5 MB）与 sysupgrade |
| `工具脚本/telnet_cli.py` | 原厂 telnet 客户端（支持 `--src` 绑定源 IP） |
| `工具脚本/stage0_mtdblock.py` | Stage 0 金丝雀 env 写入脚本 |
| `工具脚本/stage20m_write.py` | 20.5 MB 自恢复 env 写入脚本 |
| `F:\G7615AV5-备份\serialwin.py` | Win32 串口工具（已修复 DCB 流控 bug） |
| `F:\G7615AV5-备份\tftpd3.py` | ZTE 定制 TFTP 服务（单 socket 绑定 UDP 69） |
| `F:\ai\2026-12-27-09-31-56\ttl_fix_env.py` | U-Boot 8 分区参数补写脚本 |
| `F:\ai\2026-12-27-09-31-56\ttl_boot_verify.log` | 补写后完整启动日志 |
| `F:\ai\2026-12-27-09-31-56\ttl_printenv.log` | 修复前原厂 `printenv` 留档 |
