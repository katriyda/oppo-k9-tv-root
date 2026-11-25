# 07. 电视优化计划(settings / 性能 / 体验)

**状态:A 级已执行(2026-10-30 17:25),B 级按你的决定保留、不执行。**

- 已执行项:`A1`(动画三键已于反馈后回滚原厂默认 `1.0`)、`A3`–`A7`(保持为 `0`);
- `A2`(关屏保)因 **Aerial 适配**而变更 —— 屏保组件已换成 Aerial 的航拍屏保,原目标(去画报广告 + 释放 `pictorial:dream` 内存)已达成,故保持 `screensaver_enabled=1`(见 §3 A2);
- 回滚基线快照:`_local/opt-backup/settings-before-{global,secure,system}.txt`(243/60/40 行)。

依据:2026-10-30 本机实测(`_local/evidence/2026-10-30-opt/`,未公开)+ 社区调研
(`_local/research/optimize-system.md` 系统层 · `optimize-experience.md` 画质体验层 · `optimize-tools.md` 工具类)。

设备现状:`com.konka.factory.at` 与 `com.cvte.factory.service` 已禁用(见 `docs/06`);
SELinux Enforcing;无 root 常驻进程、无监听端口、无 adb forward。

与 [`docs/06-tv-debloat.md`](06-tv-debloat.md) 的分工:

| 文档 | 管什么 | 手段 |
|---|---|---|
| `docs/06` | **包级精简**:删/禁应用(广告、遥测、工厂件、低价值件) | `pm disable-user` / `pm uninstall --user 0` |
| `docs/07`(本文) | **设置级与体验优化**:动画、后台、待机、画质/音质、网络、屏保、HDMI/CEC 等 | `settings put`、`cmd appops`、`am`/`wm`、开发者选项、UI 菜单 |

原则:与 `docs/06` 相同——**不写 `/system`、不改分区、不留常驻 root 服务、每条改动可单条回滚**。

---

## 1. 本机可优化面盘点(全部实测)

### 1.1 可写性验证

`settings put global` 在本机可写并即时生效(试点:`window_animation_scale` 1.0 → 0.5 → 还原 1.0,三次读回均正确)。

### 1.2 当前设置快照(2026-10-30)

`settings list global` 243 项、`secure` 58 项、`system` 40 项的完整快照在 `_local/evidence/2026-10-30-debloat/settings_list_*.txt`。
本机为 ColorOS TV(OPPO/康佳-CVTE 代工),除 AOSP 键外还有大量 `key_*`、`tv_*`、`sound_*`、`hdmi_*` 私有键。

### 1.3 资源热点(2026-10-30 实测)

| 目标 | 现状 | 备注 |
|---|---|---|
| `com.cvte.factory.service` | 死循环轮询串口,占满单核(整机 ~24%) | **已禁用**(见 `docs/06` §1.8) |
| `com.heytap.tv.pictorial` + `:dream` | 屏保进程 PSS **62–69 MB** + 本体 21 MB | 屏保(Daydream)正在运行,是当前最大可回收项之一 |
| `svcxfar_x`(`comm=xfar_core`) | PSS 39 MB,CPU 整机 **13%**(5 s 差分 275/2040 ticks) | 由 init 服务 `xiriservice`(`init.svc.xiriservice=running`)fork,属远场语音/IR 引擎;**非 app,`pm` 管不到** |
| CPU 调频 | governor=`interactive`,可用 `interactive performance`;4 核 0-3 | 切 `performance` 会更耗电/发热,不建议 |
| 显示 | 1920x1080@60Hz,density 320,无 HDR 能力上报 | 可改 density/wm size,但会破坏 TV 布局,不建议 |
| 后台常量 | `max_cached_processes=32`、`CUR_MAX_EMPTY_PROCESSES=16`、`CUR_TRIM_CACHED_PROCESSES=5` | `settings get global activity_manager_constants` 当前为 `null`(用默认值) |
| 内存 | 总 1.83 GB,free ~80 MB,swap 已用 ~200 MB | 应用进程 PSS 合计 ~1.5 GB |

### 1.4 与本机相关的设置键(节选,含当前值)

**性能 / 流畅**

| 键(namespace) | 当前值 | 说明 |
|---|---|---|
| `window_animation_scale` / `transition_animation_scale` / `animator_duration_scale` (global) | 1.0 / 1.0 / 1.0 | 三键可写已实测(§1.1) |
| `activity_manager_constants` (global) | `null`(用默认) | 后台进程常量;运行时值 `max_cached_processes=32`、`CUR_MAX_EMPTY_PROCESSES=16`、`CUR_TRIM_CACHED_PROCESSES=5` |
| CPU governor | `interactive`(可选 `performance`) | 4 核 online 0-3 |

**后台 / 唤醒 / 遥测**

| 键 | 当前值 | 说明 |
|---|---|---|
| `wifi_scan_always_enabled` (global) | 1 | 始终允许扫描 |
| `netstats_enabled` (global) | 1 | 网络统计 |
| `location_global_kill_switch` (global) | 0 | 全局定位开关 |
| `heads_up_notifications_enabled` (global) | 1 | 悬浮通知 |
| `user_improvement_plan` (system) | 0 | 用户体验计划(已是关) |
| `key_voice_control_enabled` / `_banned` / `_improvement` (global) | 1 / 1 / 0 | 语音控制;对应 init 服务 `xiriservice`(§1.3) |
| `sound_trigger_detection_service_op_timeout` / `max_..._ops_per_day` (global) | 15000 / 1000 | 声音触发检测 |
| `key_msp_account_login` / `key_xiaowei_account_login` (global) | 1 / 1 | 账号登录开关 |
| `key_daydreams_switch` / `key_daydreams_source` (global) | -1 / `pictorial` | 屏保来源 |
| `wifi_verbose_logging_enabled` (global) / `tv_setting_log_catch_status` (global) / `log_switch_type`·`save_log_switch_key` (system) | 0 / 0 / 0·2 | 日志类开关 |
| `package_verifier_enable` (global) | 1 | 安装校验 |
| `bluetooth_visible` (global) | 1 | 蓝牙可见性 |

**待机 / 屏保 / 电源**

| 键 | 当前值 | 说明 |
|---|---|---|
| `screensaver_enabled` (secure) | 1 | 屏保开启 |
| `screensaver_components` (secure) | `com.heytap.tv.pictorial/…home.HeyTapDreamService` | 画报屏保 |
| `sleep_timeout` (secure) | 3600000 (1 h) | 进入屏保的等待 |
| `screen_off_timeout` (system) | 600000 (10 min) | 关屏等待 |
| `stay_on_while_plugged_in` (global) | 0 | 插电常亮 |
| `tv_power_mode` / `tv_timer_shutdown` / `key_auto_standby_switch` (global) | NORMAL / 0 / -1 | 电源模式与定时关机 |
| `key_silence_reboot` / `key_silence_reboot_time` (global) | 1 / 24 | 静默重启相关 |
| `double_tap_to_wake` / `wake_gesture_enabled` (secure) | 1 / 1 | 唤醒手势 |
| 唤醒锁(实测) | 1 个:`SCREEN_BRIGHT_WAKE_LOCK 'WindowManager'`,持有者 uid 10013 = `com.heytap.tv.pictorial`;`mWakefulness=Dreaming` | 画报屏保正在保持屏幕唤醒 |

**画质(`tv_picture_*`,均为 global)**

| 键 | 当前值 | 键 | 当前值 |
|---|---|---|---|
| `tv_picture_mode` | `AI PQ` | `tv_picture_backlight` | 30 |
| `tv_picture_brightness` / `_contrast` / `_saturation` | 50 / 50 / 50 | `tv_picture_color_temperature` | 2 |
| `tv_picture_video_game_mode` | 0 | `tv_picture_video_allm` | 0 |
| `tv_picture_advance_video_mjc_effect` | 3 (MEMC) | `tv_picture_advance_video_dnr` / `_mpeg_nr` | 4 / 2 |
| `tv_picture_video_local_contrast_control` | 2 | `tv_picture_video_super_resolution` | 1 |
| `tv_picture_video_flesh_tone` | 2 | `tv_picture_video_adaptive_luma_control` | 2 |
| `tv_picture_dovi_notification` | 1 | `tv_color_enhance_mode` | 0 |
| `tv_picture_3d` / `_3d_mode` | 0 / off | `tv_picture_hdr` | 0 |

**音质(`sound_*` / `nrdp_*`,global)**

`sound_mode_on=0`、`sound_equalizer=0`、`sound_drc=0`、`sound_limiter=on`、`sound_advanced_dolby_ap=0`、`sound_advanced_dolbyatmos=0`、
`sound_advanced_surroundvirtualizer=0`、`sound_advanced_volume_leveler=0`、`sound_advanced_dialogue_enhancer=0`、
`encoded_surround_output=0`、`nrdp_external_surround_sound_enabled=1`、
`nrdp_audio_platform_capabilities={"audiocaps":{…,"atmos":{"enabled":false,…}}}`、`sound_spdif_delay=0`、`sound_type=0`、`sound_speaker=1`。

**HDMI / CEC / 信号源(global)**

`hdmi_control_enabled=1`、`hdmi_control_auto_device_off_enabled=1`、`hdmi_control_auto_wakeup_enabled=0`、
`hdmi_arc_control_enabled=1`、`hdmi_signal_format=0`、`inputsource_on_boot=PREVIOUS`、`tv_connected=0`。

**网络(global/secure)**

`wifi_sleep_policy=2`(保持常开)、`wifi_wakeup_enabled=1`、`network_wol=0`、`wifi_networks_available_notification_on=1`、
`wifi_max_dhcp_retry_count=0`、`private_dns_*`(**未设置**)、`install_non_market_apps=1`(secure,装第三方所需)。

**交互 / 提示音(global/system/secure)**

`key_tone_level=4`、`power_sounds_enabled=1`、`charging_vibration_enabled=1`、`notification_light_pulse=1`、`dim_screen=1`、
`launcher_enable_immersive=1`、`tv_setting_quick_cast=1`、`tv_floating_window_mode=auto`、`long_press_timeout=400`、
`home_key=0`、`zen_mode=0`、`lockscreen.disabled=1`、`tv_user_setup_complete=1`。

---

## 2. 社区近期优化做法(调研)

### 2.1 工具生态(调研摘要)

完整调研见 `_local/research/optimize-tools.md`(含逐条来源链接)。与"优化"(而非"精简")相关的关键结论:

| 项目/工具 | 干什么 | 需 root | 本机推荐度 |
|---|---|---|---|
| **26zl/tv-tweak** | 唯一把 **settings 调优做成声明式 `settings.conf`** 的开源脚本(另有 `keep.conf` 保护 + `verify`/`restore`) | 否 | ★★★★★ 机制可借鉴 |
| **sanjay-namdeo/android-tv-optimizer** | 除包禁用外**系统性调 settings/画质键**:Wi-Fi 待机/Doze、Private DNS、动画 0.5x、后台进程上限、HDMI-ARC 未压缩音频、**关 MEMC/MPEG-NR/DNR(`tv_picture_*`)** | 否 | ★★★★ 画质/音频键参考 |
| **bryanroscoe/shield_optimizer(ATV Optimizer)** | Health(温度/CPU/RAM)/Playback(实际分辨率/刷新率/HDR/音频直通)/**Tweaks(HDMI-CEC、帧率匹配、长按超时、动画、显示缩放、音频直通、Private DNS)**/Snapshot 回滚 | 否 | ★★★★ 观测+调优思路 |
| cleanyourtv / tv-detox / TVSlim / tv-debloater | **只做包级禁用**(部分带换桌面/广告拦截),不含 settings 调优 | 否 | 见 `docs/06` |
| Android TV Tools v4 | Windows "一键优化" = 动画加速 + 清缓存 + 关后台 + 清应用数据(闭源 exe,有 AV 误报) | 否 | ★★★ 仅取思路 |
| 当贝助手 / 沙发管家 / Play 清理类 / 甲壳虫 ADB 助手 | 清理、自启动管理、装卸应用;**引流与权限风险**,收益存疑 | 否 | ★★ 不建议依赖 |
| 电视家系 | 已 2023-11 停服(广电整治) | — | ✗ |
| Projectivy / FLauncher / LtvLauncher | 第三方桌面(去广告);**与本机"桌面白名单"机制冲突,见 `docs/06` §1.3** | 否 | 不建议更换 |

社区"收益数字"整体**不可外推**:多为单机单次、混入重启效应(如 TCL 案例作者注明"部分只是重启带来的"),且无第三方统一 benchmark。
Android 官方立场亦指出:**频繁杀后台会触发重新初始化,反而增加开销**。

### 2.2 系统层(settings / 后台抑制 / 内存 / 网络)

完整调研见 `_local/research/optimize-system.md`(488 行;**逐键按 AOSP `android-9.0.0_r34` 源码核验**,非经验猜测)。要点:

**Android 9 适用**

| 类别 | 项 |
|---|---|
| 键 | 动画三键、`private_dns_mode`/`private_dns_specifier`、`wifi_scan_always_enabled`、`wifi_verbose_logging_enabled`、`netstats_enabled`、`wifi_sleep_policy`、`activity_manager_constants`(默认 `max_cached_processes=32`)、`activity_starts_logging_enabled`、`device_idle_constants`、`ble_scan_always_enabled`、`long_press_timeout`/`multi_press_timeout` |
| 命令 | `am set-standby-bucket <pkg> active\|working_set\|frequent\|rare`、`am set-inactive <pkg> true`(Android 9 无 `restricted` 桶)、`cmd package suspend/unsuspend`、`cmd package trim-caches <N>`、`dumpsys deviceidle whitelist +/-`、`cmd package compile -m speed -a` |

【实测】上表的 shell 命令在本机**均已确认存在**:`pm help` 列出 `suspend/unsuspend/trim-caches/compile -a`,
`am help` 列出 `set-inactive/get-inactive/set-standby-bucket/get-standby-bucket`;
`am get-standby-bucket com.heytap.tv.weather` 返回 `10`(=ACTIVE 桶,即该包当前受后台限制最少)。

**Android 9 不适用(不要写)**

`max_phantom_processes`(12+)、`device_config put …`(11+)、`cached_apps_freezer`(11+)、`disable_window_blurs`/`accessibility_reduce_transparency`(12+)、
`cmd power set-fixed-performance-mode-enabled`(9 只有 `set-mode`)、`zram_enabled`/`ram_expand_size`/`sem_*`/`game_*`/`k2hd_effect`(厂商私有键)、
`dalvik.vm.*`(build.prop,运行时 `setprop` 不持久)、`ro.config.low_ram`/`ro.lmk.*`(构建期只读,PSI 是 Android 10+)、
`/sys/module/lowmemorykiller/parameters/minfree`(Android 9 默认用户态 `lmkd`)、`peak_refresh_rate`(固定 60 Hz 面板无意义)、
"关 IPv6"与"静态 IP/手动 DNS"的 settings 键(**本机不存在**,走路由器或 TvSettings UI)。

**三个最容易踩的坑**

1. `cmd appops set <pkg> RUN_IN_BACKGROUND ignore`(op 63)在 Android 9 只是登记项,**真正参与判定的是 `RUN_ANY_IN_BACKGROUND`(op 70)**;
   且生效与否取决于厂商二次实现 → 先 `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND` 验证再批量;
2. `activity_manager_constants` 是**整串覆盖**:只写一个键会把其余键重置 → 改前必须先 `settings get` 备份整串;
3. **`pm clear`(清数据,会登出账号)≠ `pm trim-caches`(只清缓存)**;批量"清缓存"脚本用前者会清掉每个应用的账号与设置。

**收益口径(与 `docs/06` 一致)**

`appops`/`standby-bucket`/`suspend` 的收益是**减少唤醒**,不是"释放内存";内存是否回收取决于应用是否还持有前台服务。
本机 free 仅 ~80 MB 的问题,主体要靠包级禁用(`docs/06`),设置层只能减少**新增**常驻。

**网络侧反例(据此把 Private DNS 降为 B 级)**

- Private DNS 走 DoT,**只改解析路径**;视频前贴片/中插广告与内容同域 → **拦不到**(连 AdGuard 官方也这么说);
- 已知"打破 App"的实例:AdGuard DNS 曾使 Roku/Apple TV 的 YouTube 搜索与历史失效;hagezi 名单拦 `dai.google.com` 导致
  MLB.TV 与 Paramount+ 直播无法播放(后移出名单);
- **Netflix 不遵守系统 Private DNS**(仍用路由器下发的 DNS);严格 Private DNS 还会打断公共 Wi-Fi 的门户认证;
- `netstats_enabled=0` 只关流量采样,**不提速**;
- 静态 IP/手动 DNS 只能在 `TvSettings` UI 里改,没有 settings 键。

### 2.3 体验层(画质 / 音质 / 接口 / 使用习惯)

完整调研见 `_local/research/optimize-experience.md`(449 行,含厂商差异表与逐条来源)。与本机相关的结论:

**硬件事实(先看这个再决定要不要动画质/音质)**

- 【实测】本机 `tv_picture_hdr=0`、`dumpsys display` **不上报 HDR 能力**;社区资料亦指出该机无分区背光 →
  `tv_picture_mode=AI PQ` 与 `local_contrast_control`、`super_resolution` 都属**软件增强**,不是硬件能力。
- 【实测】`nrdp_audio_platform_capabilities` 里 `"atmos":{"enabled":false}`,即**平台层没开 Atmos**;
  另据 OPPO 官网参数,55/43 吋(K9,MT9632)**只有同轴数字音频输出,没有 eARC** →
  【判断】**音质项一律不动**(改 `sound_advanced_*` 只会引入主观漂移)。
- 画质/音质/HDMI 键**全部在 `settings global` 里、ADB 可读可写**(本机已确认键名与当前值,见 §1.4)。

**档位语义未验证(改动前必须"改一档 → 观察 → 再改")**

`tv_picture_advance_video_mjc_effect`(当前 3,**0 是否=关未验证**)、`tv_picture_color_temperature`(冷/暖方向)、
`hdmi_signal_format`(0/1 含义)、`inputsource_on_boot`(除 `PREVIOUS` 外的可选值)、`key_daydreams_switch`(取值含义)。
本机没有任何官方文档说明这些键,只能靠对比观察定性。

**CEC 是两项独立取舍(不是开关)**

`hdmi_control_auto_device_off_enabled=1`(关电视联动关外设)与 `hdmi_control_auto_wakeup_enabled=0`(外设唤醒电视)互不相关;
而 `hdmi_control_enabled=0`(总开关)会**连带失去"用电视遥控控外设音量"**。改动后要切一次信号源/开关一次外设才看得到效果。

**只能手动在 UI 里改(本机无对应 settings 键)**

"快速开机/开机模式(真关机 vs 待机)"、OTA 升级、蓝牙遥控配对与遥控器固件升级、语音助手启停(`xiriservice` 由 init 托管,`pm` 管不到)、
"数字音频输出模式/电视扬声器与外接同时出声"(厂商私有音频 UI,且本机无 eARC)、标准 Google TV 的"开机行为"页(本机无 GMS,不存在该页)。

**关开机广告的官方路径(2026-01 起)**

据广电总局《公共场所电视服务提升实施指南》相关报道,该路径是**联系厂商客服、登记设备标识**(MAC/序列号),设置里没有一键开关;
本机走 OPPO 客服。另据同型号社区清单,`com.konka.factory.at` 一类工厂 overlay 与本机的画报屏保都与"视觉噪音"相关,已分别见 `docs/06` 与本文 A2。

### 2.4 与本机适配的判断

- 本机**无 GMS**,PC 工具里"广告拦截/SmartTube/Play Protect"类项目不适用;真正可用的是 **Tweaks 类(动画、Private DNS、帧率匹配)+ Health 只读观测**。
- 本机**没有**"MT9632 + ColorOS TV + 无 GMS"的一体化现成脚本;最接近的是 `aerial-tv` 的 OPPO K9 专页(该机实测)与 `tv-tweak` 的 profile 机制。
- 高风险红线(社区案例):`com.oplus.*`/`com.heytap.*` 厂商服务(UAD-NG #1104 有 bootloop 案例)、MTK 输入/电视中心(`com.mediatek.*tvcenter`)、OTA、DRM;以及**通用清单直接套用**(tv-tweak 明确"通用清单会破 Widevine")。

---

## 3. 分级优化清单

命令模板(全部可在 shell 域 uid 2000 执行,无需 root):

```bash
D=<TV_IP>:5555
adb -s $D shell settings put global <key> <value>     # 写入
adb -s $D shell settings get  global <key>            # 读回
adb -s $D shell settings delete global <key>          # 删除(回默认)
```

### A 级 — 建议执行(低风险、可逆、收益确定)

| # | 项 | 命令 | 当前值 → 建议 | 依据 / 收益 |
|---|---|---|---|---|
| A1 | 关闭窗口/过渡/动画时长 | `settings put global window_animation_scale 0` + `transition_animation_scale 0` + `animator_duration_scale 0` | 1.0 → 0 | 【实测】三键可写并即时生效(§1.1);界面切换更干脆 |
| A2 | ~~关闭屏保(画报)~~ → **已由 Aerial 适配达成** | ~~`settings put secure screensaver_enabled 0`~~ | 保持 1 | 【实测】屏保组件已由 `com.heytap.tv.pictorial/…HeyTapDreamService` 换成 `com.oneplus.tv.launcher2/app.orchard.tv.dream.AerialDream`(2026-10-30 Aerial 适配时);画报进程不再作为屏保被拉起。**保持 `screensaver_enabled=1`** 才有 Aerial 的航拍屏保;若只求省内存可再关 |
| A3 | 关闭悬浮通知 | `settings put global heads_up_notifications_enabled 0` | 1 → 0 | 电视无触摸交互,悬浮通知是干扰 |
| A4 | 关闭 Wi-Fi 常扫 | `settings put global wifi_scan_always_enabled 0` | 1 → 0 | 减少后台扫描唤醒 |
| A5 | 关闭"可用网络"提示 | `settings put global wifi_networks_available_notification_on 0` | 1 → 0 | 电视场景无意义 |
| A6 | 隐藏蓝牙可见性 | `settings put global bluetooth_visible 0` | 1 → 0 | 仅配对时需要;回滚 1 |
| A7 | 关闭杜比视界提示弹窗 | `settings put global tv_picture_dovi_notification 0` | 1 → 0 | 播放杜比内容时的遮罩提示 |

> A2 的原目标(去掉画报广告位 + 释放 `pictorial:dream` 的 62–69 MB)已随 Aerial 接管屏保而达成;
> 与 `docs/06` A1(`com.heytap.tv.pictorial`)仍是同一收益来源,做其一即可。

### A 级执行记录(2026-10-30 17:25)

| 项 | 写入值 | 读回 |
|---|---|---|
| A1 三个动画缩放 | 回滚原厂 `1.0` / `1.0` / `1.0` (原设 0 导致无视觉缓冲、焦点硬闪与掉帧感) | ✅ `1.0` / `1.0` / `1.0` |
| A3 悬浮通知 | `0` | ✅ `0` |
| A4 Wi-Fi 常扫 | `0` | ✅ `0` |
| A5 可用网络提示 | `0` | ✅ `0` |
| A6 蓝牙可见性 | `0` | ✅ `0` |
| A7 杜比视界提示 | `0` | ✅ `0` |
| A2 屏保 | 未改(保持 `screensaver_enabled=1`,组件 = AerialDream) | ✅ 组件正确 |

执行后设备状态:桌面与前台均为 Aerial、桌面守护正常、`SELinux=Enforcing`、被禁用的包仍只有更早「精简计划」留下的那 2 个(`com.cvte.factory.service`、`com.konka.factory.at`)。
回滚:单条写回快照原值即可(`_local/opt-backup/settings-before-global.txt` 等三份),原本不存在的键用 `settings delete`。

### B 级 — 按需(体验/偏好取舍)

B 级分两类:**系统/后台类**(下表)与**画质/音质/接口类**(§3.B2)。

#### B1 系统与后台类

| # | 项 | 命令 | 收益 | 风险/回滚 |
|---|---|---|---|---|
| B1 | Private DNS 域名拦截 | `settings put global private_dns_mode hostname` + `settings put global private_dns_specifier dns.adguard-dns.com` | 拦**独立域名**广告/追踪(§2.2) | 【社区反例】拦不到视频贴片广告;曾打破 YouTube 搜索/MLB.TV/Paramount+;Netflix 不遵守;公共 Wi-Fi 门户认证会失败。回滚:`private_dns_mode opportunistic` |
| B2 | 收紧缓存进程上限 | 先 `settings get global activity_manager_constants` 备份,再 `settings put global activity_manager_constants max_cached_processes=16` | 更快回收缓存进程 | **整串覆盖**,写错会重置其它键;冷启动变慢。回滚:写回备份串或 `settings delete` |
| B3 | 把特定包丢进最冷 Standby 桶 | `am set-standby-bucket <pkg> rare` | 压低 job/alarm/网络唤醒频率 | 推送/消息延迟、冷启动变慢;对桌面/遥控/投屏**不要做**。回滚:`am set-standby-bucket <pkg> active` |
| B4 | 强制 idle | `am set-inactive <pkg> true` | 同上(更强) | 同上。回滚:`am set-inactive <pkg> false` |
| B5 | appops 抑制后台 | 先 `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND`,再 `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore` | 减少后台运行 | 【社区】Android 9 上 op 63(`RUN_IN_BACKGROUND`)多为登记项,真正参与判定的通常是 op 70;厂商实现差异大,**必须单包验证**。回滚:`… default` |
| B6 | 软挂起单个包 | `cmd package suspend --user 0 <pkg>` | 类似禁用但更软,可 `unsuspend` | **被 suspend 的包不出现在 `pm list packages` 里**,易误判"包没了"。回滚:`cmd package unsuspend --user 0 <pkg>` |
| B7 | 只清缓存(不登出) | `cmd package trim-caches 500M` | 释放 `/data` 缓存 | 无账号影响;不要用 `pm clear`(会清数据+登出) |
| B8 | AOT 预编译常用应用 | `cmd package compile -m speed -a` | 启动更快、卡顿减少 | 编译期 CPU 满载、耗时(社区提示约 30 分钟)、产物落 `/data`(本机已用 75%) |
| B9 | 给必须常驻的服务加 Doze 白名单 | `dumpsys deviceidle whitelist +com.heytap.tv.launcher`(按需加遥控/投屏) | 防止被 Doze 压制导致"回桌面重载" | 属"保活"方向,**只对确实需要常驻的包用**;回滚 `-<pkg>` |
| B10 | 关闭定位开关 | `settings put global location_global_kill_switch 1` | 减少定位相关唤醒 | 可能影响天气"本地天气"等;回滚 0 |
| B11 | 关闭安装校验 | `settings put global package_verifier_enable 0` | 侧载更快 | 失去安装前校验;回滚 1 |
| B12 | 屏保/息屏时间 | `settings put secure sleep_timeout <ms>`、`settings put system screen_off_timeout <ms>` | 按习惯调整 | 与 A2 联动;回滚写回快照值 |
| B13 | 关闭按键/开机提示音 | `settings put global key_tone_level 0`、`power_sounds_enabled 0` | 减少提示音 | 纯偏好;回滚原值 4 / 1 |

#### B2 画质 / 音质 / 接口类

> 前提(§2.3):本机面板不上报 HDR、无分区背光,**音质项不建议动**;
> 下表所有**档位语义未验证**的项,必须"改一档 → 用同一段视频/同一 HDMI 源对比 → 再决定"。

| # | 项 | 命令 | 当前值 → 可选 | 备注 |
|---|---|---|---|---|
| B14 | 关闭局域对比度增强 | `settings put global tv_picture_video_local_contrast_control 0` | 2 → 0 | 软件增强,关掉可减少暗部压暗/亮部过曝 |
| B15 | 关闭超分辨率 | `settings put global tv_picture_video_super_resolution 0` | 1 → 0 | 可能产生锐化伪影 |
| B16 | 关闭/降低降噪 | `settings put global tv_picture_advance_video_dnr 0` + `tv_picture_advance_video_mpeg_nr 0` | 4 / 2 → 0 | 降噪会涂抹细节 |
| B17 | 运动补偿(MEMC) | `settings put global tv_picture_advance_video_mjc_effect 0` | 3 → ? | **0 是否=关未验证**;电影内容建议关(避免"肥皂剧效应") |
| B18 | 图像模式 | `settings put global tv_picture_mode <标准/电影/游戏…>` | `AI PQ` → ? | 可选值未验证;AI PQ 属软件增强 |
| B19 | 游戏模式 / ALLM | `settings put global tv_picture_video_game_mode 1` + `tv_picture_video_allm 1` | 0 / 0 → 1 | 接 PC/主机时降低延迟;本机 60 Hz 无 VRR |
| B20 | HDMI 信号格式 | `settings put global hdmi_signal_format <0\|1>` | 0 → ? | **语义未验证**;改前记录基线,接同一源对比 |
| B21 | CEC 自动关外设 / 自动唤醒 | `settings put global hdmi_control_auto_device_off_enabled 0` / `hdmi_control_auto_wakeup_enabled 1` | 1 / 0 | 两项独立;`hdmi_control_enabled=0` 会失去 ARC 控音量 |
| B22 | 开机信号源 | `settings put global inputsource_on_boot <值>` | `PREVIOUS` | 可选值未验证;想"开机直进 HDMI"需先试出值 |
| B23 | 定时关机 / 自动待机 | `settings put global tv_timer_shutdown <n>` / `key_auto_standby_switch <值>` | 0 / -1 | 语义未验证(-1 疑为"未设置") |
| B24 | 屏保来源开关 | `settings put global key_daydreams_switch <值>` / `key_daydreams_source <值>` | -1 / `pictorial` | 与 A2 联动;**取值含义未验证** |
| B25 | 音量/杜比音效(建议保持) | `sound_advanced_dolbyatmos`、`sound_advanced_surroundvirtualizer`、`sound_auto_volume_control` 等 | 均 0 | 【判断】平台未开 Atmos,保持 0 |

### C 级 — 不做(见 §6)

| 项 | 原因 |
|---|---|
| CPU governor → `performance` | 四核常满频,发热/功耗上升 |
| `wm size` / `wm density` | 破坏 TV 布局与遥控焦点导航 |
| `dalvik.vm.*` | `ro.` 属性,需改 `/system` |
| `stop xiriservice`(远场语音引擎,`svcxfar_x` 占 13% CPU) | init 托管服务,需 root 改 rc;与语音/输入链路相关 |
| 卸载/清理类 App(当贝助手等) | 引流与权限风险,收益存疑 |
| 通用 debloat 清单直接套用 | 社区明确警告(可破 Widevine;厂商服务曾致 bootloop) |

---

## 4. 执行顺序与验证

### 4.1 前置(必做)

```bash
D=<TV_IP>:5555
adb -s $D shell settings list global > settings-before-global.txt   # 回滚基线
adb -s $D shell settings list secure > settings-before-secure.txt
adb -s $D shell settings list system > settings-before-system.txt
adb -s $D shell dumpsys meminfo | head -25 > meminfo-before.txt
```

### 4.2 分批原则

- 每批 **≤5 项**,按"影响面"从小到大推进:流畅 → 后台/遥测 → 屏保/待机 → 画质/音质 → HDMI/CEC;
- `settings put` 大多**立即生效**,但屏保/待机/电源类要**熄屏后唤醒**、HDMI 类要**切换信号源**才能看到效果;
- 每批后:①`settings get` 读回确认;②观察 10 分钟(桌面导航、遥控、投屏、声音、网络);③记录内存/CPU 快照;
- 出问题的第一选择是**写回原值**,不是重启;写回后无需重启。

### 4.3 验证方法(每类各一条)

| 类别 | 验证 |
|---|---|
| 动画 | 切换菜单/打开应用,观察过渡是否消失;`settings get global window_animation_scale` 应回读 0 |
| 后台/遥测 | `dumpsys meminfo` 前后对比;`settings get global wifi_scan_always_enabled` 应回读 0 |
| 屏保/待机 | 让它空闲到 `sleep_timeout`,确认不再进入画报屏保;`dumpsys power \| grep mWakefulness` 应不再是 `Dreaming` |
| 画质 | 用同一段视频/同一 HDMI 源逐项对比(建议固定 `tv_picture_mode` 再逐项改) |
| 音质 | 播放已知内容,对比直通/解码差异;外接音响时重点验证 SPDIF/ARC |
| HDMI/CEC | 切换信号源、开关外接设备,确认 CEC 联动与 ARC 取声仍符合预期 |

### 4.4 记录模板

```text
批 N(<主题>):改动项 = ... ;  read-back = ... ;  内存 free = ... ; 异常 = ...
```

### 4.5 建议批次(与 §3 对应)

| 批 | 内容 | 项数 | 观察重点 |
|---|---|---|---|
| 1 | A 级"流畅":动画三键 | 1(A1) | 桌面/应用切换是否更干脆,有无动画缺失引起的观感突兀 |
| 2 | A 级"后台/遥测":A3–A6 | 4 | 蓝牙遥控配对仍可用(A6 后重新配对时把 `bluetooth_visible` 置回 1) |
| 3 | A 级"屏保":A2(必要时配合 B12/B24) | 1–3 | 空闲后不再进画报;`dumpsys power \| grep mWakefulness` 不再是 `Dreaming`;`dumpsys meminfo` 中 `:dream` 消失 |
| 4 | A 级"提示类":A7 + B13 | 3 | 播放杜比内容不再弹提示;按键无提示音 |
| 5+ | B1 系统/后台类(逐项) | 按需 | 每项单独上,尤其 B2/B3/B5 这类会影响后台的项 |
| 6+ | B2 画质/接口类(逐项) | 按需 | 固定同一视频/同一 HDMI 源对比;一次只改一个键 |
| 单独 | B7 `trim-caches`、B8 AOT 编译 | 2 | B8 会满载 CPU 且耗时(社区提示约 30 分钟),放最后做,做完再测启动速度 |

> 与 `docs/06` 的联动:若执行 `docs/06` 的 A1(`com.heytap.tv.pictorial`),批 3 的屏保项应一起做(先关屏保,再禁包)。

---

## 5. 回滚

设置类改动与包级改动不同:**没有统一的"撤销"命令**,回滚 = 把键写回原值。因此执行前必须先快照:

```bash
# 快照(执行任何改动之前)
adb shell settings list global  > settings-before-global.txt
adb shell settings list secure  > settings-before-secure.txt
adb shell settings list system  > settings-before-system.txt
# 或机器可读的"键=值"形式
adb shell settings list global | sort > before.txt
```

单条回滚 = `adb shell settings put <namespace> <key> <原值>`;若某键原本**不存在**(例如 `activity_manager_constants=null`),
回滚用 `adb shell settings delete <namespace> <key>`。

辅助命令:

```bash
adb shell settings get <ns> <key>          # 读回确认
adb shell settings delete <ns> <key>       # 删除该键(恢复默认)
adb shell am force-stop <pkg>              # 让已缓存设置的应用重读(可选)
```

| 情形 | 处置 |
|---|---|
| 某项设置导致界面异常/卡顿 | 用快照里的原值 `settings put` 回去;找不到原值时 `settings delete` |
| 屏保/桌面异常 | `settings put secure screensaver_enabled 1` + 恢复 `screensaver_components` 原值;桌面相关见 `docs/06` §5 |
| 不记得改过什么 | 与快照文件逐键 diff(`grep -Ff`),或整段恢复 |
| 想全部还原到 2026-10-30 状态 | 用 §7.1 的完整快照逐键写回(快照文件:`settings_list_{global,secure,system}.txt`) |

---

## 6. 明确不做的事

1. **不改 `/system`、不 remount rw、不动 boot/vbmeta**(`docs/06` 同一红线;10-29 的 adbd 事故根因);
2. 不把 CPU governor 切成 `performance`(四核常满频 → 发热与功耗上升,收益不确定);
3. 不改 `wm size` / `wm density`(1920x1080 / 320 dpi 是 TV 布局基线,改动会破坏桌面与焦点导航);
4. 不动 init 托管服务(`xiriservice` → `svcxfar_x`):它由 `/system/bin/xiriservice` 与 rc 文件定义,只能靠 root 停止,且与语音/输入法链路相关;
5. 不改 `dalvik.vm.*`(`heapsize` 等是 `ro.` 属性,需改 build.prop → 触碰 `/system`);
6. 不装"一键优化/电视管家"类应用(见 §2 工具调研);
7. 不做 root 持久化、不留监听端口(仓库红线);
8. 不追求"省存储":只读根分区 98% 满与 `settings` 无关,应用数据清理请用各 App 内的清理入口。

---

## 7. 附录

### 7.1 采集命令(复现本机快照)

```bash
D=<TV_IP>:5555
adb -s $D shell settings list global            # 243 项
adb -s $D shell settings list secure            # 58 项
adb -s $D shell settings list system            # 40 项
adb -s $D shell dumpsys activity settings       # 运行时后台常量(CUR_MAX_CACHED_PROCESSES 等)
adb -s $D shell dumpsys power                   # 唤醒状态/唤醒锁/超时
adb -s $D shell dumpsys deviceidle whitelist    # 待机白名单
adb -s $D shell dumpsys meminfo                 # PSS Top
adb -s $D shell dumpsys display | head -20      # 分辨率/刷新率/HDR 能力
adb -s $D shell cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
adb -s $D shell cmd appops get <pkg> RUN_ANY_IN_BACKGROUND   # 后台抑制前的只读探测
adb -s $D shell am get-standby-bucket <pkg>                  # App Standby 桶现状
adb -s $D shell dumpsys power | grep mWakefulness            # Dreaming = 屏保激活
```

### 7.2 证据文件(`_local/evidence/2026-10-30-opt/`,未公开)

`baseline.txt`(属性/governor/display/后台常量)、`baseline2.txt`(activity_manager_constants/wm/deviceidle/内存)、
`power.txt`(唤醒状态与唤醒锁、屏保/电源键值)、`voice-and-settings-probe.txt`(settings 可写性试点 + 语音服务线索)、
`svcxfar.txt`(该进程身份与 CPU 占用)、`appops-dream.txt`(appops 只读探测 + 屏保/屏幕状态)、
`key-support.txt`(目标优化键存在性与当前值)、`cmd-support.txt`(`pm`/`am` 子命令存在性 + Standby 桶读回)。

### 7.3 与 `docs/06` 的交叉项

`docs/06` A1 的 `com.heytap.tv.pictorial`(画报/屏保)与本文 §1.3 的 `:dream` 进程是同一收益来源:
屏保进程 PSS 62–69 MB + 画报本体 21 MB + 一个屏幕唤醒锁。若执行 `docs/06` 的 A1,本文的屏保相关项应同步改动(关屏保/换屏保)。

---
