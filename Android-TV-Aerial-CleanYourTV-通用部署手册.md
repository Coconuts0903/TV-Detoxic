# Android 电视装 Aerial + CleanYourTV 去广告 · 通用 AI 部署手册

2026-12-27 整理 · 适用于 **Android TV / Google TV** 的电视和盒子（TCL、小米/Redmi、海信/Vidda、创维、索尼、OPPO、海尔等）  
实测样本：TCL t982_ar31a8（Android 11）——它只作为踩坑参考，**不是适用范围**。

> 用法：把整份文件发给一个**能运行电脑命令**的 AI。它需要能执行终端命令并联网。网页版聊天、手机聊天 AI 一般只能“说步骤”，不能真正部署。  
> 如果 AI 读到的是官网最新 `agent.md`，两者冲突时以官网为准：https://aerial-tv.com/agent.md

**直接发给 AI 的开场白：**

~~~
下面是一份 Android TV 的通用部署手册。请读完并按里面的步骤，帮我给电视装 Aerial（按固件选择版本），并按我的选择用 CleanYourTV 去广告。
我的电视：品牌 ___，型号 ___，Android 版本 ___，IP ___。
请先确认电视是否受支持、要保留哪些 App；每一步看真实输出，重启前先问我。做完关掉 ADB，并给我完整验收输出。
~~~

---

## 给 AI 的硬性规则（先读）

1. **你要在用户的电脑上亲自运行命令**，不要只把步骤列出来。没有 shell / 不能联网就告诉用户换「电脑版 Agent」。
2. 先问清楚：电视**品牌、型号、IP 地址**；用户是「只要 Aerial」还是「还要用 CleanYourTV 去广告 / 禁用系统里的东西」；有哪些 App 必须保留。不要替用户猜。
3. 只能从 **aerial-tv.com** 或 https://github.com/pengchujin/aerial-tv 下载 Aerial。不要安装任何其他 App（应用商店、ADB 开启器、清理工具都不行）。极米等品牌如果是让用户自己用手机/U 盘装 ADB 开启器，才按官方品牌步骤由用户操作。
4. **不要禁用/卸载系统应用**，除非用户明确同意做后面的 CleanYourTV 流程；那一步也只能 `pm disable-user`，不 `pm uninstall`。不要停用原厂桌面（Home）、设置、系统输入法等。
5. **重启（`adb reboot`）前必须征得用户同意**；需要用户在电视上按键时，说清楚按遥控器哪个键。
6. **不要假装成功**。必须看每条命令的真实输出，最后必须做「验收」并把原始输出给用户。
7. 装好后**关 ADB**（`settings put global adb_enabled 0`），确认电视的 5555 端口拒绝连接；用户不想关时再保留。
8. 遇到不支持或拒绝：停下，把输出给用户看，不要反复试，也不要换别的偏门安装法。

---

## 1. 兼容性和前提

- 电视必须是 **Android TV / Google TV**（基于 Android）。LG webOS、三星 Tizen、Roku、华为鸿蒙等非 Android 系统不行；海信/Vidda 的 Android 型号按第 2 节表处理。
- **Android 5.0+** 装完整版 Aerial（`app.orchard.tv`）。
- **Android 4.0–4.4** 装 Aerial Lite（`app.orchard.tv.lite`，官方脚本会自动选择）；**Android 3.x 及更老**不支持。
- 电脑和电视在**同一个 Wi‑Fi/局域网**；电脑有终端（macOS/Linux 最省事，Windows 用 PowerShell 逐条做官方说明，或 WSL/Git Bash）。
- 没有 adb：官方 `install.sh` 会自动下载 Google platform-tools；也可以从 https://dl.google.com/android/repository/platform-tools-latest-darwin.zip 下载官方 platform-tools。macOS 上常见路径 `$HOME/Library/Android/sdk/platform-tools/adb`。
- 先了解目标型号在 https://github.com/pengchujin/aerial-tv#支持的机型 里是否支持，并看 README 的「怎么装」和 https://aerial-tv.com/agent.md 。

（下面所有命令里的 `$TV` 是电视 IP，例如 `TV=192.168.1.50`。）

---

## 2. 打开 ADB 并连接

ADB 的打开方式**按品牌不同**。先照官方 `agent.md` 第 1 步的表，不要乱点工厂菜单。常见：

| 电视 | 打开 ADB |
|---|---|
| 小米 / Redmi | 设置 → 关于 → **产品型号**，连续按确认 → 开发者模式；再到 设置 → 账号与安全 → 打开 **ADB 调试**、**安装未知来源的应用** |
| TCL / 雷鸟 | 设置 → 关于 → **本机信息**，1 秒内按遥控器 **上、下、左、右** 2～3 轮 → 底部「更多」→ **ADB** 开关 |
| OPPO 电视（含 S1） | 设置 → 系统 → 关于本机 → **设备型号** → 上、上、右、右、确认 → 设置 → 系统 → 开发者选项 → **USB 调试** |
| 海尔 / 模卡（MOOKA） | 按**机身**信号源键 → 遥控器 左、左、上、右 → 海尔工厂菜单 → **ADB 调试开关**（不要碰其它项，尤其工厂复位） |
| 海信 / Vidda（VIDAA） | 要进工厂菜单：官方 `agent.md` 的「海信 / Vidda」一节有一步不差的操作。**有风险，动手前告诉用户；不要改别的项** |
| 原生 Android TV / Google TV、索尼等 | 设置 → 设备偏好设置 → 关于 → 连按 **内部版本号**（Build，不是 Android 版本）7 次 → 开发者选项 → **USB 调试**（也可能叫网络调试） |
| 极米 H3 / Z7X | 设置里没有开发者选项；官方让**用户自己**用手机/ U 盘安装第三方 ADB 开启器，成功后 5555 显示 device 再继续 |

**只有「无线调试」时**（部分 Android 11+ / 索尼 Android 14 等）：开发者选项 → 无线调试 → 使用配对码配对设备，得到配对屏 IP:端口 + 6 位码，用 `adb pair IP:端口 码`，再 `adb connect IP:pair-之后的端口`，成功后 `adb tcpip 5555`。细节见官方 `agent.md` 第 1 步；TCL Q9M/Q10L 等可能只有一个需要 USB-A 对 A 线的入口，照官方说明。

**老乐视、荣耀智慧屏、老康佳等打不开 ADB 的机型：直接说暂不支持。** 不要在设里乱翻工厂菜单。

打开后：

~~~bash
TV=192.168.1.50
adb connect $TV:5555
adb devices -l
~~~

- 必须显示 `device`；`unauthorized` → 电视上「允许 USB 调试吗？」勾「始终允许」。
- `Connection refused` → ADB 没开 / IP 不对。TCL 用 `settings put global adb_enabled 0` 关掉后可能开关还显示开，**要先关一次再开**。
- 多台设备时所有 adb 命令用 `adb -s $TV:5555 ...`。

看系统版本（**必须**）：

~~~bash
adb -s $TV:5555 shell getprop ro.build.version.sdk
adb -s $TV:5555 shell getprop ro.build.version.release
adb -s $TV:5555 shell getprop ro.product.model
~~~

SDK ≥ 21 → 完整版；14–20 → 官方装 Aerial Lite；<14 → 直接停止。

---

## 3. 安装 Aerial

### 3.1 最短路径：官方安装脚本（macOS / Linux）

~~~bash
curl -fsSL https://aerial-tv.com/install.sh | TV=$TV bash
~~~

它会自动下载最新版、安装、授予权限、设桌面、设屏保，并打印结果。
如果输出提示固件不允许装桌面类 App，就重跑并指定 guard 版：

~~~bash
curl -fsSL https://aerial-tv.com/install.sh | TV=$TV bash -s guard
~~~

- **默认不要加 `KEEP_ADB=1`**（那是让 Aerial 在 ADB 被关掉后自己再开；除非用户明确要 ADB 常开）。
- **TCL**：`adb install` 会被 TCL 拒（`INSTALL_FAILED_VERIFICATION_FAILURE`），脚本会自动走 `多屏互动 / T-Cast`。电视右上角会弹「多屏互动：正在发起应用推送」，让用户用遥控器**按右 → 选中「同意」→ 确定**。电视要先停在桌面，不要停在直播/HDMI 画面。
- **小米**：默认桌面解析仍是 PatchWall 是正常的，由 Home Guard 接管；不要停用原厂桌面。
- **其他固件拒绝桌面 App** 的报错（`INSTALL_FAILED_USER_RESTRICTED`、`INSTALL_FAILED_DUPLICATE_PERMISSION: ... launcher categories`）：官方说明让改 `aerial-guard.apk` 或先按「常见情况」处理；跑脚本的话加 `-s guard`。
- 安装前用 https://aerial-tv.com/agent.md 核对最新的品牌例外 / 机型限制。**官方 `agent.md` 是权威，本手册是缩写。**

### 3.2 手动兜底：TCL 走 T-Cast

只有官方脚本没走完、或需要手动时做：

~~~bash
curl -fL -o /tmp/aerial-guard.apk https://aerial-tv.com/download/aerial-guard.apk
curl -fsSL -o /tmp/tcast-push.py https://aerial-tv.com/tools/tcast-push.py
AAPT=$(ls $HOME/Library/Android/sdk/build-tools/*/aapt2 2>/dev/null | sort -V | tail -1)
$AAPT dump badging /tmp/aerial-guard.apk | head -1      # 取 versionCode，例如 195
nc -z -G 3 $TV 6553                                     # 6553 必须开
MAC_IP=$(ipconfig getifaddr en0)                        # 电脑的局域网 IP
mkdir -p /tmp/aerial-tcast && cp /tmp/aerial-guard.apk /tmp/aerial-tcast/aerial-guard.apk
python3 -m http.server 8765 --bind 0.0.0.0 --directory /tmp/aerial-tcast &
python3 /tmp/tcast-push.py $TV http://$MAC_IP:8765/aerial-guard.apk app.orchard.tv Aerial 195 300
~~~

最后一个数字 `195` 改成 aapt2 打印的 **versionCode**，`300` 是超时秒数。
电视弹「多屏互动：正在发起应用推送」时按 **右 → 同意 → 确定**；脚本看到 `Installed.` 才是成功。
没弹提示：确认电视在桌面；再跑一次；`nc -z` 不通说明多屏互动没开/被停用。
完事关掉 HTTP 服务：`lsof -ti tcp:8765 | xargs -r kill`。

**不要**在 TCL 上 `adb install` 重试；也不要用 standard 版（TCL 拒绝声明 HOME 的 app）。
**不要**在 TCL 安装完、debloat 之前停用 `com.tcl.MultiScreenInteraction_TV`（T-Cast 就靠它）。

### 3.3 手动补权限 / 启动（脚本没做时）

`app.orchard.tv` 是完整版包名（Lite 是 `app.orchard.tv.lite`）。这些是官方 agent.md 的清单；报 Unknown operation 的忽略，继续下一条：

~~~bash
S="adb -s $TV:5555 shell"
$S pm grant app.orchard.tv android.permission.ACCESS_FINE_LOCATION
$S pm grant app.orchard.tv android.permission.WRITE_SECURE_SETTINGS
$S appops set app.orchard.tv SYSTEM_ALERT_WINDOW allow
$S appops set app.orchard.tv WRITE_SETTINGS allow
$S appops set app.orchard.tv REQUEST_INSTALL_PACKAGES allow
$S appops set app.orchard.tv GET_USAGE_STATS allow
$S appops set app.orchard.tv android:get_usage_stats allow
$S appops set app.orchard.tv ACCESS_RESTRICTED_SETTINGS allow
$S cmd notification allow_listener app.orchard.tv/app.orchard.tv.guard.RevivalListener
$S appops set app.orchard.tv APP_AUTO_START allow
$S appops set app.orchard.tv APP_ASSOC_START allow
$S appops set app.orchard.tv AUTO_START allow
$S appops set app.orchard.tv ASSOC_START allow

$S am start -W -n app.orchard.tv/.MainActivity
sleep 5
$S cmd package compile -m speed -f app.orchard.tv
~~~

后者输出 `Success` 才算编译成功；`am start` 要 `Status: ok`。
屏幕保护：`settings get secure screensaver_enabled` 为 1 时，官方脚本会设
`screensaver_components=app.orchard.tv/app.orchard.tv.dream.AerialDream`，并
`am broadcast -a app.orchard.tv.CONFIG -n app.orchard.tv/.guard.ConfigReceiver --ez own_screensaver true`。
不要自己动这个除非缺了。

无障碍守护：`settings get secure enabled_accessibility_services` 里要有
`app.orchard.tv/app.orchard.tv.guard.HomeGuardService`；缺了就在**保留原内容**的前提下用冒号追加，再
`settings put secure accessibility_enabled 1`。Aerial 自己启动时通常就会加。

**guard 版没有声明 HOME**，所以不要执行 `cmd role add-role-holder ... app.orchard.tv` / `set-home-activity`；
它是靠无障碍 Home Guard 把 Home 键拉回 Aerial。standard 版才可能设为默认。

---

## 4. 验收（必须做，原样贴输出）

~~~bash
adb -s $TV:5555 shell "dumpsys package app.orchard.tv | grep versionName"
adb -s $TV:5555 shell "cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME -c android.intent.category.DEFAULT"
adb -s $TV:5555 shell settings get secure enabled_accessibility_services
adb -s $TV:5555 shell "dumpsys accessibility | grep -c -E 'label=(Aerial|app.orchard.tv)'"
adb -s $TV:5555 shell input keyevent KEYCODE_HOME
adb -s $TV:5555 shell "sleep 8; dumpsys window | grep mCurrentFocus"
~~~

判断：
- 第 1 条有 `versionName`（例如 `2.34-guard`）→ 已安装。
- 第 2 条仍显示原厂桌面（TCL 是 `com.tcl.cyberui/.MainActivity`）是 guard 版的正常情况。
- 第 3 条含 `app.orchard.tv/app.orchard.tv.guard.HomeGuardService`；第 4 条 > 0 → 守护在跑。
- **第 6 条必须包含 `app.orchard.tv`**，否则不是装好了：等 5 秒再按一次 HOME 重查。
- 模拟 HOME（`input keyevent`）与实体遥控器可能不同，失败时可让用户用实体遥控器按一次 HOME 再查第 6 条。
- 都通过后：**征得用户同意** → `adb reboot` → 等开完机重新 `adb connect` → 再跑第 6 条确认开机也到 Aerial。
- 最后要 `adb disconnect $TV:5555`，并关 ADB（见第 7 节）。

Lite（Android 4.x）不用做这套验收：官方让你按 HOME 选 Aerial Lite → 始终；验收用
`dumpsys package app.orchard.tv.lite | grep versionName` 与按 HOME 后的窗口名是否含 `app.orchard.tv.lite`。

---

## 5. TCL 专属：开机直接进 Aerial（`boot_app_*`）

> 非 TCL 跳过这一节，按官方 README/agent.md 的品牌特殊设置。**不保证每台 TCL 都能直接开机进 Aerial。**

TCL 除了 Home Guard 延迟接管之外，还可以设系统级「开机组件」：

~~~bash
adb -s $TV:5555 shell settings get system boot_app_mode
adb -s $TV:5555 shell settings get system boot_app_componentname
~~~

先把原值记到全局备份（官方 restore 会读这些；空值用 `none`）：

~~~bash
adb -s $TV:5555 shell settings put global aerial_boot_app_mode none
adb -s $TV:5555 shell settings put global aerial_boot_app_componentname com.tcl.cyberui/.MainActivity
~~~

然后：

~~~bash
adb -s $TV:5555 shell settings put system boot_app_mode boot_launcher
adb -s $TV:5555 shell settings put system boot_app_componentname app.orchard.tv/.MainActivity
~~~

官方 `install.sh` 遇到 `com.tcl.ttvs` 存在或已有这些值时通常会自动设置。
**已知坑**：有一台 TCL 在 debloat + 重启后，这两项被 `com.tcl.settings` 写成空值：
读出来是空，logcat 有 `TclBootAppController: mBootMode = -1`，表现是「先 TCL 桌面 → 过一会儿才被 Home Guard 拉进 Aerial」。
修复就是**把上面两条 settings put system 再写一遍**，然后重启验证。正常的 logcat：

~~~
TclBootAppController: mBootMode = 4
TclBootAppPolicy: cmpName = app.orchard.tv/.MainActivity
TclBootAppManager: startBootApp cmpIntent:Intent { flg=0x10000000 cmp=app.orchard.tv/.MainActivity }
~~~

（`getBootAppMode` 里偶尔有 `emcu_get_wakeup_source: ENOENT` 的 stack，那是这块板子的噪音，不是失败原因。）
验证时 `sys.boot_completed=1` 时 `mCurrentFocus` 已经是 app.orchard.tv 才算直接开机。
若没有这个机制/写回又被清空，就只能接受“TCL 桌面几秒 → Home Guard 拉回 Aerial”，并如实告诉用户。

---

## 6. 可选：用 CleanYourTV 禁用原厂不需要的东西

**只在用户明确同意时做。先装完 Aerial 再做。** 仓库：https://github.com/Gathin23/cleanyourtv  
先读它的 `PROMPT.md` 和 `AGENTS.md`（安全规则）；按它推荐的流程做。**永远不要拿别台电视的 debloat 清单硬套。**

~~~bash
git clone https://github.com/Gathin23/cleanyourtv.git
cd cleanyourtv
python3 -m venv tools/venv
tools/venv/bin/pip install -r tools/requirements.txt

TV_HOST=$TV tools/venv/bin/python -I tools/tv.py --probe
ls examples | grep -i <品牌或型号>
# 看 examples/<目录>/tv.json、debloat.txt、README.md，确认是不是同型号同系统
~~~

- 有**完全匹配的型号**：读它的 `debloat.txt`，和用户逐项确认要保留哪些 App（流媒体、语音助手、投屏、商店、电视输入等）。
- 没有匹配的型号：按 `PROMPT.md` 从这台电视的 `pm list packages`、dumpsys 和用户选择来建清单；**不得直接复制其它型号的清单**。
- 动手前留快照（getprop、packages、settings 等）；用：

~~~bash
TV_HOST=$TV tools/disable.sh examples/<匹配目录>/debloat.txt
~~~

- 它只会 `pm disable-user --user 0`，**不卸载**；清单路径别改（恢复记录按路径哈希记在 `~/.cleanyourtv/`）。
- 验证：`adb shell 'pm list packages -d --user 0 | wc -l'` 应等于清单数量；
  `TV_HOST=$TV tools/venv/bin/python -I tools/check.py <清单>` 应说 nothing drifted。
- 绝对别停用：系统核心（permissioncontroller、packageinstaller、systemui、settings、providers 等）、原厂桌面（唯一 HOME 时）、
  设置、输入法、遥控/蓝牙配对、TV 输入/HDMI 服务、`com.tcl.ttvs`、`com.tcl.systemserver` 等。
- **TCL** 的清单通常包含 `com.tcl.MultiScreenInteraction_TV`（T-Cast）：等 Aerial 装完才能停；以后升 Aerial 先用
  `adb shell pm enable --user 0 com.tcl.MultiScreenInteraction_TV` 临时启用。
- 有的固件会报 `Could not check which listed packages open the TV's inputs and Settings`：表示
  `cmd package query-activities` 没输出。要按警告**手动检查**设置和 HDMI 输入还能用。
- 如果 `pm disable-user` 全部被拒：停手报告用户，不要换 root、删系统文件或别的办法。
- 重启之后再验 `pm list packages -d` 仍是清单数量，HOME 键仍回 Aerial。

撤销：`TV_HOST=$TV tools/restore.sh <清单> <原厂桌面组件>`（完整用法看 `README.md`），或对 Aerial 用官方
`curl -fsSL https://aerial-tv.com/install.sh | TV=$TV bash -s restore`（加 `--uninstall` 连 Aerial 一起卸）。
这两件事都需要先开 ADB。

---

## 7. 收尾：关 ADB，确认端口已关

~~~bash
adb -s $TV:5555 shell settings put global adb_enabled 0
sleep 2
adb disconnect $TV:5555
python3 - <<'EOF'
import socket
s = socket.socket(); s.settimeout(2)
try: s.connect(('$TV', 5555)); print('still open')
except OSError: print('closed')
EOF
~~~

应看到 `closed`。在 macOS 上也可 `nc -z -G 2 $TV 5555`（返回非 0 = 拒绝连接）。
关掉 ADB 的同一个命令可能让 `adb shell` 立刻断开、没输出——正常。
下次再开 TCL：还是「设置 → 本机信息 → 上下左右 → ADB 开关」；如果菜单显示开着但连不上，先关一次再开。
**最后给用户一份简短报告**：电视型号、Android 版本、Aerial 的 versionName、第 4 节 6 条验收原始输出、
是否重启过、debloat 数量（如有）、ADB 是否已关。不能把没看到的输出说成成功。

---

## 8. 常见故障

| 现象 | 处理 |
|---|---|
| `adb connect` refused / 超时 | ADB 没开或 IP 错。按第 2 节品牌表开；TCL 开关先关再开；看电脑与电视是否同一 Wi‑Fi。 |
| `unauthorized` | 电视上点允许并勾「始终允许」。 |
| `INSTALL_FAILED_VERIFICATION_FAILURE` / `install apk has be disabled from pm` | TCL 拒绝 ADB 安装；按第 3.2 节走 T-Cast，用 guard。不要重试循环。 |
| `INSTALL_FAILED_USER_RESTRICTED` / `...launcher categories` | 固件拒桌面 App：改用 `aerial-guard.apk`；创维等按官方 `agent.md`「常见情况」的 verifier 步骤（需记下原值再改）。 |
| `INSTALL_PARSE_FAILED_INCONSISTENT_CERTIFICATES` | 电视上已有另一签名的 Aerial；先问用户才能 `adb uninstall app.orchard.tv`（会丢设置）。 |
| 提示「不允许安装桌面类 App」 | 装 standard 了，换 guard。 |
| 按 HOME 回原厂桌面 | 查 `enabled_accessibility_services` 有无 HomeGuardService；`accessibility_enabled=1`；`dumpsys accessibility | grep -c ...` > 0。缺就补；启动 Aerial 一次会自动加。 |
| 验收第 4 条（guard count）是 0，但第 3 条有 Aerial | `am force-stop app.orchard.tv`，等 3 秒，`am start -n app.orchard.tv/.MainActivity`，再验。 |
| 重启先原桌面，过一会才进 Aerial | 多半 #5 的 TCL `boot_app_*` 被清空；读 `boot_app_*`、看 `mBootMode=-1`，写回再重启。别的品牌按官方常见情况。 |
| 设置打不开；`android.settings.SETTINGS` un-resolvable | 部分 TCL 没有该 handler。用 `am start -n com.tcl.settings/.ui.MainActivity`（TCL）验证；别的品牌打开自己的设置组件。 |
| 只有「无线调试」、5555 连不上 | 先 `adb pair`（配对码+端口），再连主界面端口，成功后 `adb tcpip 5555`。官方 `agent.md` 第1步。 |
| `appops ... Unknown operation` | 老/不同 Android 正常，继续下一条；没生效的权限不用死磕。 |

更多：https://aerial-tv.com/agent.md 的「常见情况」、https://github.com/Gathin23/cleanyourtv 的 `docs/TROUBLESHOOTING.md`。

---

## 9. 还原 / 回滚

先开 ADB。

- **Aerial**：`curl -fsSL https://aerial-tv.com/install.sh | TV=$TV bash -s restore`；要卸载加 `--uninstall`。
  它会把 Aerial 的权限、无障碍、屏保、Home 设置改回去（TCL 的 `aerial_boot_app_*` 备份也会被用）。
- **CleanYourTV**：`TV_HOST=$TV tools/restore.sh <清单> <原厂桌面组件>`，按它的恢复记录把包 enable 回来。
- 最后再关 ADB 并确认 5555 closed；最好重启确认回到原来的桌面。
- 特别说明：`~/.cleanyourtv/` 下的恢复记录、清单文件路径都别删、别改名（记录按路径的哈希来）。

---

## 10. 小抄：给 AI 的最终汇报应包含

~~~
电视：<品牌/型号>  Android <版本>  SDK <n>
Aerial：versionName = ...
验收原始输出：<6 条命令原样输出>
重启后：当前窗口 = ...
debloat：<无 / N 个包，check.py 输出>
ADB：已关，5555 closed
没做/没成功的地方：...
~~~

---

## 附：参考链接

- Aerial 官网：https://aerial-tv.com
- Aerial 给 AI 的完整安装说明（最权威）：https://aerial-tv.com/agent.md
- Aerial 源码：https://github.com/pengchujin/aerial-tv
- 支持的机型：https://github.com/pengchujin/aerial-tv#支持的机型
- CleanYourTV：https://github.com/Gathin23/cleanyourtv
- CleanYourTV 的 Agent 说明：https://github.com/Gathin23/cleanyourtv/blob/main/PROMPT.md

（如果官网脚本/文档更新，以官网当时的内容为准；本手册的 TCL 踩坑来自 2026-12-22 的实机测试。）
