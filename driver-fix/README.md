# 驱动层修复工具（主方案）

> 适用环境：飞牛OS（FNOS）及同类 Debian 系系统、**SDIO 接口**、使用 `brcmfmac` 驱动的博通无线网卡。已在 ARM（如 RK3566）+ BCM4339 上验证；芯片型号与板级 NVRAM 文件名由脚本自动探测。
>
> ⚠️ **不是所有博通网卡都适用**：本脚本按 `<芯片>-sdio.*` 拼装固件文件名，因此仅适配 **SDIO 接口**。x86 平台常见的 PCIe / USB 博通网卡（文件名为 `-pcie` / `-usb`）**不适用**；非博通驱动（`iwlwifi` / `mt76` 等）也不适用。这两类请看 [网络自愈守护](../watchdog/README.md)。

---

## 一、这个脚本解决什么

SDIO 接口的博通 WiFi 网卡在飞牛OS 上常出现「连上又掉、反复报密码错误」的问题。日志分析表明，这往往不是密码输错，而是以下几个**驱动 / 固件层配置**问题叠加：

| 典型日志证据 | 含义 |
| --- | --- |
| `brcmfmac ... using brcm/brcmfmac<芯片>-sdio` | 自动识别到的无线芯片型号（脚本据此拼装文件名） |
| `Direct firmware load for brcm/brcmfmac<芯片>-sdio.<板型>.bin failed (-2)` | 板级 NVRAM（硬件参数文件）缺失 |
| `brcmf_c_process_clm_blob: no clm_blob available ... limited channels available` | 国家信道表 CLM blob 缺失，5GHz 信道受限 |
| `cfg80211: loaded regulatory.db is malformed or signature is missing/invalid` | 监管数据库签名验证失败，回退 WORLD 域 |
| `CTRL-EVENT-REGDOM-CHANGE init=CORE type=WORLD` | 每次断线都回到 WORLD 域 |

前三项叠加，会让驱动在路由器的 5GHz 信道上无法正常关联 / 握手，`wpa_supplicant` 于是报 `4-Way Handshake failed / WRONG_KEY`——那是**表象**，不一定是密码真的错了。

**能力边界（请注意）：**

- 芯片型号不局限于示例中的 BCM4339，脚本从 dmesg 自动探测（如 `brcmfmac4339`）。**独立 `<芯片>-sdio.clm_blob` 是可选文件**：BCM4339 在官方 `linux-firmware` 中没有单独的 CLM blob（CLM 信息已内嵌在 `.bin` 固件中），脚本会把缺失按可选信息处理，不再报 FAIL；如确实需要，可通过 [本地更新/离线修复](#五本地更新与离线修复) 提供。板级 NVRAM 同理，找不到时脚本会把通用 `.txt` 的 `country` 改为 `CN` 作为折中。
- 上表第 4 项「固件版本过旧」：本脚本只做**诊断提示**，**不会升级固件**。若确认是固件问题，需另行更换固件文件。
- 架构方面脚本本身无架构判断，但**仅在 ARM 设备上实测**；x86 上的 PCIe / USB 网卡因文件名规则不同，本方案不适用。

本脚本负责修复上述可修复的驱动 / 固件层配置，并把它持久化。网络自愈守护（`wifi-watchdog`）已改为**可选项**，仅作兜底，不默认启用。

---

## 二、OTA 更新后是否需要重新修复？

**很可能需要，但脚本已经替你自动处理了。**

- `/lib/firmware/regulatory.db` 与 `.p7s` 在根文件系统里，OTA 替换系统时可能被覆盖或恢复成有问题的版本；独立 `brcm/brcmfmac<芯片>-sdio.clm_blob`（若芯片需要）同理。
- `/etc` 下的配置（udev 规则、crda、NetworkManager 配置）一般保留，但不能完全依赖。

因此脚本采用双层设计：

1. 修复时把官方文件**额外缓存到 `/etc/fnnas-brcmfmac-sdio-fix/cache/`**（`/etc` 通常在 OTA 中保留）。
2. 安装一个开机 oneshot 服务 `fnnas-brcmfmac-sdio-fix.service`，在 NetworkManager 启动前校验这些文件；一旦发现丢失或被改动，就**从缓存自动恢复**。

所以正常流程是：装一次 → OTA 后开机自动恢复 → 不需要人工重做。若某次 OTA 连 `/etc` 也重置了，缓存会一起丢失，此时重新执行一次 `--fix` 即可（脚本会检测缓存不完整）。

---

## 三、文件清单

| 文件 | 说明 |
| --- | --- |
| `fnnas-brcmfmac-sdio-fix.sh` | 诊断与修复主脚本 |
| `fnnas-brcmfmac-sdio-fix.service` | OTA 后自动恢复的开机服务（可关闭） |
| `install.sh` | 安装器 |
| `README.md` | 本文档 |

---

## 四、快速安装

把整个目录上传到设备，SSH 登录后执行：

```bash
cd /path/to/driver-fix
sudo bash install.sh
```

默认行为：**安装脚本 + 执行诊断 + 尝试修复 + 启用 OTA 开机恢复**，**不安装网络自愈守护**。

可选参数：

```bash
sudo bash install.sh --no-fix          # 只安装，不执行修复
sudo bash install.sh --no-autorestore  # 不启用 OTA 开机恢复
sudo bash install.sh --with-watchdog   # 同时启用网络自愈守护（可选兜底）
sudo bash install.sh --uninstall       # 卸载
```

> 修复过程需要联网下载 kernel.org 的官方文件；若设备此时已经连不上网，用下面的离线方式。

---

## 五、本地更新与离线修复

适用于两种场景：

- 在线下载官方文件失败（例如 `brcmfmac4339-sdio.clm_blob` 返回 404）；
- 设备已经断网，需要在联网电脑上备好文件后拷贝到设备。

### 1. 最简做法：放到 `driver-fix/local-files/` 后重跑安装器

在 `driver-fix/` 下新建 `local-files/`，放入以下文件（`<芯片>` 由脚本从 dmesg 自动探测，常见为 `brcmfmac4339`）：

```
regulatory.db                       # 必需，wireless-regdb 官方数据库
regulatory.db.p7s                   # 必需，对应签名
<芯片>-sdio.clm_blob                # 可选；BCM4339 官方源无此文件，通常不需要
<芯片>-sdio.<板型>.bin              # 可选，板级 NVRAM
```

然后在设备上：

```bash
cd /path/to/driver-fix
mkdir -p local-files
# 把上面准备好的文件拷入 local-files/
sudo bash install.sh
sudo reboot
```

`install.sh` 会把 `local-files/` 复制到 `/etc/fnnas-brcmfmac-sdio-fix/local-files/`。此后 `--fix` 的读取优先级为：**本地目录 > OTA 缓存 > 在线下载**，因此文件下载失败时也能完成修复。

### 2. 直接指定任意本地目录

```bash
sudo /usr/local/sbin/fnnas-brcmfmac-sdio-fix --fix-local /path/to/files
sudo reboot
```

`--fix-offline DIR` 仍然可用，与 `--fix-local DIR` 等价。也可以只设置默认本地目录：

```bash
sudo /usr/local/sbin/fnnas-brcmfmac-sdio-fix --local-dir /path/to/files --fix
```

### 3. 文件从哪里来

- `regulatory.db` / `regulatory.db.p7s`：
  - `https://git.kernel.org/pub/scm/linux/kernel/git/sforshee/wireless-regdb.git/plain/regulatory.db`
  - `https://git.kernel.org/pub/scm/linux/kernel/git/sforshee/wireless-regdb.git/plain/regulatory.db.p7s`
- `<芯片>-sdio.clm_blob`：
  - **BCM4339：官方 `linux-firmware` 没有独立文件**（404 属正常，CLM 信息已内嵌在 `brcmfmac4339-sdio.bin` 中），可直接跳过。
  - 其他芯片可先尝试 `https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/brcm/<芯片>-sdio.clm_blob`；若同样 404，说明该芯片也没有独立 CLM blob。
  - 只有确认设备确实需要独立 CLM 时，才从设备原厂固件或社区资源提取后放入本地目录。
- 板级 NVRAM 文件名形如 `brcmfmac4339-sdio.<板型>.bin`，需要从该机型的原厂固件或社区资源提取；找不到也没关系，脚本会把通用 `<芯片>-sdio.txt` 的 `country` 改成 `CN` 作为折中。设备 dmesg 里若出现 `Direct firmware load for brcm/xxx failed`，那个 `xxx` 就是需要的文件名。

---

## 六、常用命令

```bash
# 全面诊断（只读，最常用）
sudo /usr/local/sbin/fnnas-brcmfmac-sdio-fix --check

# 修复（优先级：本地目录 > 缓存 > 在线下载）
sudo /usr/local/sbin/fnnas-brcmfmac-sdio-fix --fix

# 本地更新 / 离线修复
sudo /usr/local/sbin/fnnas-brcmfmac-sdio-fix --fix-local /path/to/files
# --fix-offline /path/to/files 与上面的命令等价

# 查看 OTA 恢复服务状态
sudo systemctl status fnnas-brcmfmac-sdio-fix.service

# 日志
sudo tail -f /var/log/fnnas-brcmfmac-sdio-fix.log
```

`--check` 会逐项输出 `[OK] / [WARN] / [FAIL]`，包括固件版本、regdb 签名、当前监管域、CLM blob、NVRAM、省电状态和 OTA 缓存完整性。

---

## 七、脚本具体做了什么

1. **regulatory.db**：备份原文件，删除可能存在的 Debian alternatives 符号链接，安装官方签名的 `regulatory.db` + `.p7s`。
2. **监管域持久化**：写 `/etc/default/crda` 的 `REGDOMAIN=CN`，并添加 udev 规则，在无线设备加入时执行 `iw reg set CN`。
3. **CLM blob（可选）**：若本地目录或官方源提供 `<芯片>-sdio.clm_blob`，安装到 `/lib/firmware/brcm/`；BCM4339 官方源没有该文件时自动跳过，不影响整体修复。
4. **NVRAM**：自动探测板级文件名；优先安装本地目录/缓存中的板级 NVRAM，否则把通用 `.txt` 的 `country` 改为 `CN`。
5. **省电与 P2P**：写 NetworkManager 配置 `wifi.powersave=2` 关闭省电（博通网卡在省电模式下更容易掉线）。
6. **缓存与自恢复**：本地目录/下载得到的文件同时存入 `/etc/fnnas-brcmfmac-sdio-fix/cache/`；开机服务校验并在必要时恢复（按内容校验，不污染备份目录）。
7. 重载无线驱动与 NetworkManager；**regulatory.db 需要重启内核才会重新校验**，且 `modprobe -r brcmfmac` 常因驱动正在使用而失败，所以替换过文件后**必须通过重启才会生效**，重启后再跑 `--check` 确认。
8. **不替换无线固件 `.bin`**：实测 Android `bcmdhd` 固件与本机型 FNOS 的 brcmfmac 不兼容（见下方实测警告）；`--check` 会核对 `dmesg` 中已加载的固件版本并与文件比对，驱动未完成初始化时直接报 `[FAIL]`。

原文件备份在 `/var/backups/fnnas-brcmfmac-sdio-fix/`，需要回退时可从中取回。

---

## 八、验证是否真的治好了

重启后执行：

```bash
sudo dmesg | grep -E 'regulatory|clm_blob|brcmfmac|Firmware: BCM'
# 期望：没有 "malformed or signature is missing/invalid"，且打印 "Firmware: BCM4339/2 ... version ..."
# 若缺失 Firmware 行 / wlan0 未创建，多因替换了不兼容固件，请还原原厂 /lib/firmware/brcm/brcmfmac4339-sdio.bin
# "no clm_blob available" 在 BCM4339 上是可选提示；若 5GHz 信道明显受限，再从本地目录提供独立 CLM blob

iw reg get | head -3
# 期望：country CN（普通用户 PATH 可能不含 /usr/sbin，请用 sudo iw reg get）

iw dev wlan0 link
# 观察数小时：不再出现周期性 ASSOC-REJECT / 4-Way Handshake failed

sudo /usr/local/sbin/fnnas-brcmfmac-sdio-fix --check
# 期望：无 [FAIL]；板级 NVRAM 缺失而使用通用 .txt(country=CN) 在本机型属正常
```

若仍出现 `ASSOC-REJECT status_code=16`，先确认 watchdog 已启用（见下一节）；驱动层的 `regulatory.db` / 监管域 / 省电已正确时，周期性失联多来自随机 MAC 与 `no-secrets` 状态机，需由方案 B 兜底。

### 实测警告：不要替换 BCM4339 固件 `.bin`

2027-01-01 在同型号设备上的受控实验（两组均通过网线兜底并完整还原）：仅替换 `/lib/firmware/brcm/brcmfmac4339-sdio.bin` 为 Android EMMC 备份提取的 `fw_bcm4339a0_ag.bin`（`Version: 6.37.45.15`，`bcmdhd` 固件），以及同时配套替换板级 NVRAM `brcmfmac4339-sdio.JP-TVbox,rk3566.bin`，**重启后均无法创建 `wlan0`**，`dmesg` 中不再出现 `brcmf_c_preinit_dcmds: Firmware:` 行。还原 FNOS 原厂固件（`6.37.32.RC23.34.42`）后立刻恢复。

结论：Android `bcmdhd` 固件不适用于 FNOS 的 `brcmfmac`；本机使用原厂固件 + 通用 `brcmfmac4339-sdio.txt`（`country=CN`）即可稳定，板级 NVRAM 非必需。

---

## 九、与网络自愈脚本的关系

- 本目录的方案是**治本**，解决驱动 / 固件配置。
- `../watchdog/` 负责连接层面的自动重连，**代码默认不启用，但实测强烈建议启用**：2026-12-22 的故障中方案 A 已全部生效、系统全程存活，却因 watchdog 未启用，在 `no-secrets` + 随机 MAC 状态下连续失联约 3 天，最终只能断电恢复。驱动层治本防不住运行期凭据状态机死循环。

因此装完本脚本后建议一并启用：

```bash
sudo bash ../watchdog/install.sh --enable-watchdog
```

---

## 十、卸载

```bash
sudo bash install.sh --uninstall
```

卸载会删除脚本和开机服务，但**保留** `/etc/fnnas-brcmfmac-sdio-fix/cache` 缓存和 `/var/backups/fnnas-brcmfmac-sdio-fix` 备份；已安装的固件文件不会自动还原。
