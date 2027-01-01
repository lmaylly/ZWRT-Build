# G7716V6 免 TTL 一步到位刷 ZWRT 完整步骤

> 适用：原厂系统可 telnet（如 `V3.0.6P2N2`）、已完整备份 6 个保留分区、手上已有 20.5 MB 精简 `initramfs.itb` 与正式 `sysupgrade.bin`
>
> 配套文档：`免TTL刷机复盘与ZWRT刷写指南.md`
>
> **状态说明**：本步骤中的「原厂 env 写入链路」「20.5 MB TFTP 启动」「8 分区 U-Boot 参数」「sysupgrade」均已实机验证；「一次性自固化 env」是把这几块已验证组件组合起来的推导方案，**未经实机跑通**，且**没有原厂回退兜底**。若 TFTP/bootm 失败，重启后需 TTL 救砖。

---

## 〇、为什么必须这么做（关键约束）

1. **ZWRT 下 `u-boot` 分区是 `read-only`**（DTS 中 `partition@0 { label = "u-boot"; read-only; }`）。进入 ZWRT initramfs 后 `/dev/mtd0` 不可写，所以**不能**像之前计划的那样"进 initramfs 再补写永久 env"。
2. **原厂系统下 `u-boot` 是 `/dev/mtd1`，可写**：env 位于该分区偏移 `0x280000`（第 20 个 128 KiB 块），已由 Stage 0 金丝雀与 20.5 MB 自恢复 env 两次实证。
3. 因此免 TTL 的唯一可行顺序是：**在原厂系统里一次性写入"自固化 env"**，让 U-Boot 在启动瞬间先把永久 8 分区 `mtdparts` / `bootcmd` / `initrd_high` 写进 NAND，再 TFTP 启动 20.5 MB initramfs；随后 `sysupgrade` 重启就能直接进正式系统。

与本次失败方案的区别：

| | 本次失败的自恢复 env | 自固化 env |
|---|---|---|
| U-Boot 第一步 | `setenv bootcmd zxboot; saveenv` | `setenv bootcmd 'run zwrt_boot'; saveenv` |
| 保存的 `mtdparts` | 原厂 14 分区 | 8 分区 ZWRT |
| 保存的 `bootcmd` | 原厂 `zxboot` | `mtd read kernel 0x88000000; bootm 0x88000000#config-1` |
| sysupgrade 后重启 | 找 ZTE version header 失败 | 直接 bootm 新 kernel FIT ✅ |
| TFTP 失败兜底 | ✅ 回原厂 | ❌ 需 TTL |

---

## 一、前置准备与校验

### 1.1 本机准备

- 文件就位：
  - `F:\7616v6备份与折腾日记\固件\slim\zwrt20m.itb`（21,466,872 B，SHA256 `4449c6e7...`）
  - `F:\7616v6备份与折腾日记\固件\zwrt-g7716v6-sysupgrade.bin`（29,450,533 B，SHA256 `4e9b0f6f...`）
- 电脑以太网设静态 IP `192.168.100.169/24`，接光猫 LAN 口（不要走 WiFi）
- 启动 TFTP 服务（全程单 socket 绑定 UDP 69，兼容 ZTE 定制 TFTP）：

```bash
python "F:/G7615AV5-备份/tftpd3.py" 69 "F:/7616v6备份与折腾日记/固件/slim"
```

### 1.2 设备端备份与留档（原厂 telnet）

```sh
telnet 192.168.100.1
# root / Zte521
dd if=/dev/mtd1 bs=131072 skip=20 count=1 of=/tmp/env_orig.bin
md5sum /tmp/env_orig.bin
# 应为 9e802fb1... 或与早前原厂 env 备份一致
```

同时确认 `/proc/mtd` 是原厂 14 分区、`parameter tags` 与 `wlan` 备份 SHA256 仍在。

---

## 二、宿主机生成自固化 env 镜像

脚本：`F:\ai\2026-12-27-09-31-56\make_selffix_env.py`（基于 `分区备份/u-boot.bin` 的原厂 env，只改 6 个变量、新增 2 个变量，重算小端 IEEE CRC32）。

```bash
python "F:/ai/2026-12-27-09-31-56/make_selffix_env.py"
```

实际输出（已计算）：

```text
CRC32=0x989b7f95
CRC4= 957f9b98
BODY_LEN= 886
MD5= cfd3aa90d6e09ae58e42058b36f25d4a
SHA256= 2de2ad4e976d1bf613d2cb5b18807462bc73bd2a7b96a4b4f075b8cdd53493e5
CMDS= 24
```

关键变量内容：

```text
mtdparts=mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),2m@0x500000(parameter tags),2m@0x700000(wlan),8m@0x900000(usercfg),6m@0x1100000(middle),16m@0x1700000(kernel),217m@0x2700000(ubi)
initrd_high=0x8f800000
zwrt_boot=mtd read kernel 0x88000000; bootm 0x88000000#config-1
bootcmd=setenv bootcmd 'run zwrt_boot'; saveenv; tftpboot 0x88000000 zwrt20m.itb; bootm 0x88000000#config-1
ipaddr=192.168.100.2
serverip=192.168.100.169
```

`fdt_high=84000000`、`bootdelay=0`、`ethact=eth0` 沿用原厂值。注意 `bootcmd` 用 `run zwrt_boot` 避免两层单引号嵌套，U-Boot 解析最稳。

---

## 三、原厂系统里重建并写入 env（不重启）

设备端 BusyBox 没有 `base64` / `od`，用 `printf '%b'` 十六进制重建。完整 24 条命令已生成在：

`F:\ai\2026-12-27-09-31-56\selffix_cmds.txt`

核心格式（每批 64 字节，共 16 批，尾部补 127 KiB 零）：

```sh
: > /tmp/env_selffix.bin
printf '%b' '\xNN\xNN...' >> /tmp/env_selffix.bin
...
dd if=/dev/zero bs=1024 count=127 >> /tmp/env_selffix.bin
md5sum /tmp/env_selffix.bin
sha256sum /tmp/env_selffix.bin
```

**写入前必须核对**：

- `MD5 = cfd3aa90d6e09ae58e42058b36f25d4a`
- `SHA256 = 2de2ad4e976d1bf613d2cb5b18807462bc73bd2a7b96a4b4f075b8cdd53493e5`
- 首 4 字节 `95 7f 9b 98`（小端 CRC32 `0x989b7f95`）

核对无误后写入 `/dev/mtdblock1` 第 20 块并三重校验：

```sh
dd if=/tmp/env_selffix.bin bs=131072 seek=20 count=1 conv=notrunc of=/dev/mtdblock1
sync
nand kread /dev/mtd1 0x280000 0x20000 /tmp/env_selffix_check.bin
md5sum /tmp/env_selffix_check.bin
# 必须仍为 cfd3aa90d6e09ae58e42058b36f25d4a

# 邻接块校验（确认没越界写到 0x300000 之后）
dd if=/dev/mtdblock1 bs=131072 skip=21 count=1 2>/dev/null | md5sum
```

> ⚠️ **此时不要重启**。先确认 TFTP 服务已在跑、网线已接 LAN 口、本机 IP `192.168.100.169`、目录里有 `zwrt20m.itb`。

---

## 四、断电重启，U-Boot 一次性完成固化 + 启动

给 G7716V6 断电 5 秒再上电（`bootdelay=0`，不需要按键）。U-Boot 会自动执行：

```text
1. setenv bootcmd 'run zwrt_boot'   ← 永久 bootcmd 进入内存 env
2. saveenv                          ← 连同 8 分区 mtdparts、initrd_high、zwrt_boot 一起写入 NAND
3. tftpboot 0x88000000 zwrt20m.itb  ← 41928 块 / 21466872 字节
4. bootm 0x88000000#config-1        ← 启动 ZWRT initramfs
```

TFTP 服务应看到完整传输 `41928 blocks`，无超时。

---

## 五、进入 ZWRT initramfs 后核验

SSH `root@192.168.1.1`（空密码）：

```sh
cat /etc/openwrt_release
cat /proc/mtd
# 应为 8 分区：mtd0 u-boot / mtd1 others / mtd2 parameter tags / mtd3 wlan
#             mtd4 usercfg / mtd5 middle / mtd6 kernel / mtd7 ubi
```

**确认永久 env 已真正固化到 NAND**（此时 `u-boot` 是 `mtd0`）：

```sh
nand kread /dev/mtd0 0x280000 0x20000 /tmp/env_after.bin 2>/dev/null \
  || dd if=/dev/mtdblock0 bs=131072 skip=20 count=1 of=/tmp/env_after.bin
grep -a -o 'bootcmd=run zwrt_boot' /tmp/env_after.bin
grep -a -o '16m@0x1700000(kernel)' /tmp/env_after.bin
grep -a -o 'initrd_high=0x8f800000' /tmp/env_after.bin
```

三条都应命中；否则**停止**，不要执行 sysupgrade（说明 U-Boot 的 `saveenv` 没按预期固化，重启会变砖）。

校准分区核验：

```sh
for i in 1 2 3 5; do echo -n "mtd$i: "; sha256sum /dev/mtdblock$i; done
```

应为 `others=e4022821`、`parameter tags=5a6d271d`、`wlan=872e0e56`、`middle=7d333ab0`。

---

## 六、刷入正式系统并收尾

```bash
scp "F:/7616v6备份与折腾日记/固件/zwrt-g7716v6-sysupgrade.bin" \
    root@192.168.1.1:/tmp/zwrt-sysupgrade.bin
ssh root@192.168.1.1 "sha256sum /tmp/zwrt-sysupgrade.bin"
# 4e9b0f6f2b614f2feb6da2b8856314372327d5f4f401a977608116d774dab642
```

确认一致后：

```sh
sysupgrade -n /tmp/zwrt-sysupgrade.bin
```

等待约 3 分钟（UBI 重建），设备自动重启。U-Boot 按已固化的 `bootcmd=run zwrt_boot` 从 `kernel` 分区加载正式 FIT，进入 ZWRT 完整版。

最终验证：

```sh
cat /etc/openwrt_release
cat /proc/mtd
for i in 1 2 3 5; do echo -n "mtd$i: "; sha256sum /dev/mtdblock$i; done
dd if=/dev/mtdblock0 bs=131072 count=20 2>/dev/null | sha256sum
# u-boot 代码区应为 22062f142e0803767ca076618e9958b15a7e9fe4076ef40478815cb140d4ca17
```

若 LuCI 无样式，执行：

```sh
uci set luci.main.mediaurlbase='/luci-static/bootstrap'
uci set luci.main.lang='zh_cn'
uci commit luci
/etc/init.d/uhttpd restart
```

---

## 七、风险与兜底

| 失败点 | 后果 | 处置 |
|---|---|---|
| env 写入校验不一致 | 不会重启，无风险 | 重做第三节 |
| U-Boot `setenv bootcmd 'run zwrt_boot'` 语法不支持 | 固化后无法启动 | TTL 进 U-Boot 按复盘文档补写 |
| TFTP 中途超时 | 永久 bootcmd 已固化，kernel 分区仍是原厂数据，无法启动 | **TTL 救砖**（四连焊盘 2=TXD/3=RXD/4=GND，1=VCC 禁接） |
| `sysupgrade` 中断 | UBI 损坏 | TTL + TFTP 重刷 initramfs 与 sysupgrade |

**结论**：免 TTL 全程可行，且最关键的"第一脚"与"参数固化"两条链路都已分别实证；但自固化 env 把回退能力换掉了，所以实操上 TTL 仍是最稳路线。
