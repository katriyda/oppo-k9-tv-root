# 06. 电视精简计划(debloat)

**状态:方案待确认;`com.cvte.factory.service` 因固件缺陷已于 2026-10-30 先行禁用(见 §1.8),A 级其余项未执行。**
**用户决定:B 级全部保留、不执行;A 级待确认后分批执行。**
当前设备生效的包级改动:`com.konka.factory.at`、`com.cvte.factory.service`(均为 `disable-user`)。
依据:2026-10-30 本机实测采集(`_local/evidence/2026-10-30-debloat/`,未公开)+ 社区方案调研(`_local/research/community-debloat.md`)。

标记约定:

| 标记 | 含义 |
|---|---|
| `【实测】` | 本仓库在本机采集/验证过的事实 |
| `【社区】` | 来自社区资料(含针对本型号 `OPPOCNM632` 的清单),**本机未验证** |
| `【判断】` | 本计划作者的取舍建议 |

---

## 0. 目标、边界与原则

目标(按优先级):

1. 去掉广告/推送/遥测类常驻组件,减少后台唤醒;
2. 释放内存(【实测】总内存 1.83 GB,应用进程 RSS 合计 ~1566 MB,free 仅 78 MB,swap 已用 216 MB);
3. 去掉工厂遗留(测试 overlay、工程菜单),减少误触与显示干扰;
4. 遥控器(含语音键/蓝牙)、HDMI 与信号源、蓝牙、网络、投屏、OTA **均保持可用**。

硬边界(不因精简而突破):

| 边界 | 依据 |
|---|---|
| 不写 `/system`、不动 boot/vbmeta/recovery 分区 | 【实测】10-29 替换 `/system/bin/adbd` 破坏 SELinux 标签 → adbd 崩溃循环、设备失联(`docs/04-history.md`) |
| 不卸载、只禁用 | 【社区】`uninstall --user 0` 与恢复出厂/OTA 的交互更复杂;`disable-user` 有单条可逆命令 |
| 不启动任何工厂/工程菜单应用 | 【社区】CVTE/Haier 板子上"打开一次"即翻转工厂标志 → Input 键与 CEC 失效,且下次开机禁用 Play 服务等,shell 无法恢复(`cleanyourtv PROMPT.md`) |
| 不部署常驻 root 服务、不留监听端口 | 【实测】10-29 的 4445 rootserver 已被判定为后门并删除(`docs/04-history.md`) |
| 每批 ≤6 个包 + 冷启动验证 | 【社区】进程/服务重启后才真正消失,冷启动才算验证 |

**量化预期(避免误期)**:【判断】精简的主要收益是**后台常驻内存与唤醒**,不是存储空间——
`pm disable-user` 不改变只读根分区占用(【实测】根分区 2.4 G 已用 98%),能回收的只有 `/data` 里应用数据/缓存与运行内存;
社区其他机型的"省 500 MB+"数字不可外推。

---

## 1. 设备实测现状(2026-10-30)

### 1.1 资源与运行时

| 指标 | 实测值 |
|---|---|
| 内存 | 总 1830096 KB / used 1751740 KB / free **78356 KB** / swap 已用 216640 KB |
| 应用进程 RSS 合计 | ~1566 MB |
| 已安装包 | 109(`pm list packages`);含已卸载共 123(`-u`) |
| 已禁用包 | 1:`com.konka.factory.at` |
| 应用数据分区 | `/data` 8.7 G 用 75% |
| 根分区 | 2.4 G 用 98%(只读,精简不改变) |

### 1.2 当前常驻负担 Top(shell 可见:`ps -A` + `dumpsys activity services`)

| 包 | RSS | 常驻服务 | 处置级别(见 §3) |
|---|---|---|---|
| `com.heytap.tv.launcher` | 150.4 MB | 1 | C(桌面) |
| `com.android.systemui` | 103.7 MB | 2 | C |
| `com.heytap.tv.livetv` | 92.6 MB | 1 | 保留 |
| `com.heytap.mcs` | **58.0 MB** | 1 | A1(PERSISTENT,需实测) |
| `com.optv.aiengine` | 55.4 MB | 1 | B |
| `com.heytap.tv.weather` | 53.3 MB | 2 | B(含地震预警) |
| `com.heytap.tv.heythings`(+`:server`) | 52.6 MB | 2 | B |
| `com.cvte.factory.service` | 48.6 MB | 2 | 单独评估(§4.6) |
| `com.mediatek.tvinput` | 45.1 MB | 6 | C |
| `com.heytap.tv.remote` | 43.8 MB | 3 | C(PERSISTENT) |
| `com.opos.ott` | **43.6 MB** | 1 | A1 |
| `com.heytap.tvapiservice` | 39.0 MB | 0 | C(root 链路入口) |
| `com.heytap.rom.service` | 38.0 MB | 3 | B-(PERSISTENT,职责不明) |
| `com.heytap.iot.castservice` | 37.8 MB | 3 | B(投屏) |
| `com.oplus.crashbox` | **33.9 MB** | 2 | A2 |
| `com.heytap.accessory` | 32.7 MB | 4 | B |
| `com.heytap.msp.tv` | 32.1 MB | 1 | B |
| `com.oplus.onet` | 31.1 MB | 2 | B |
| `com.mediatek.tv.agent` | 30.7 MB | 8 | C |
| `com.android.tv.settings` | 30.3 MB | 1 | C |
| `com.sohu.inputmethod.sogou.tv` | 23.5 MB | 1 | C(唯一输入法) |
| `com.mediatek.network` | 21.7 MB | 1 | A2 |
| `tv.newtv.loginservice` | 20.5 MB | 1 | B(PERSISTENT) |
| `com.heytap.tv.systemupgrade` | 17.7 MB | 1 | B(OTA,PERSISTENT) |
| `com.mediatek.loadingequalizer` | 17.7 MB | 1 | C(PERSISTENT) |
| `com.heytap.tv.assistant.oppo` | 17.0 MB | 1 | B(语音) |
| `com.loostone.tuning` | 16.9 MB | 1 | C(PERSISTENT) |

### 1.3 关键角色绑定(禁用即破坏功能)

| 角色 | 承担者 | 证据 |
|---|---|---|
| HOME/桌面 | `com.heytap.tv.launcher`(`…launcher2.HomeLauncher`) | 【实测】`cmd package resolve-activity -c android.intent.category.HOME` |
| 默认输入法 | `com.sohu.inputmethod.sogou.tv/.SogouIME` | 【实测】`settings get secure default_input_method` |
| 屏保(Daydream) | `com.heytap.tv.pictorial/…HeyTapDreamService` | 【实测】`settings get secure screensaver_components` |
| Wi-Fi 凭据持有者 | `android.uid.system`(系统框架,非应用) | 【实测】`dumpsys wifi \| grep cname=` |
| 取 root 入口 | `com.heytap.tvapiservice`(PERSISTENT) | 【实测】`docs/03` |
| 载体 APK | `com.zz.libhost` | 【实测】`docs/03` |

两条**本机特有的硬约束**:

1. 【实测】`settings` 里 `enabled_input_methods` 还列了 `com.android.inputmethod.latin` / `…pinyin`,但**这两个包在本机不存在**。
   搜狗输入法是唯一可用的软键盘,禁用后 Wi-Fi 密码、搜索框都无法输入。
2. 【社区】ColorOS TV 只允许三个包名声明 HOME(`com.heytap.tv.launcher` / `com.oneplus.tv.launcher2` / `com.oppo.tv.launcher2`);
   一旦第三方桌面未被系统接受,AMS 落到 `FallbackHome`,会**一直停在开机动画**(系统其实已启动、adb 仍可连)。
   → 本计划**不替换桌面、不禁用桌面**。

### 1.4 开机自启声明(声明了 `RECEIVE_BOOT_COMPLETED` 的包)

预装侧(已安装):`com.opos.ott`、`com.heytap.tv.pictorial`、`com.heytap.tv.market`、`com.heytap.tv.assistant.oppo`、
`com.heytap.tv.remote`、`com.hpplay.happyplay.aw`、`com.sohu.inputmethod.sogou.tv`、`com.android.providers.tv`、`com.android.packageinstaller`。
预装侧(已卸载、该项声明当前无效):`com.nearme.instant.platform.tv`、`com.okii.watch.tv`、`com.mgtv.tv`。
用户侧:fongmi、spotify、teamsmart、vlc、kodi。
(【实测】`dumpsys package` 扫描;声明权限 ≠ 一定自启,仅作高概率唤醒源的第一层筛选。)

### 1.5 本机"多厂商工厂件叠加"事实

【实测】同一镜像里同时存在 `konka-fac-v7-at-m632`、`cvte-fac-v7-service-m632` / `cvte-fac-v7-at` /
`cvte-ui-factorymenu-m632` / `cvte-license-info-menu-m632`、`cus-fac-v7-at-m632`、`TPVFactoryMenu`、`Factory`(mediatek)。
→ 包名前缀不代表厂商归属;**康佳民用机型(`com.konka.adverttool`/`systemadvert` 等)的包名在本机完全不存在**,不可照抄。

### 1.6 遗留状态(与精简无关,建议顺手清理)

- 【实测】主机容器内的两条残留 adb 端口转发 `tcp:14445`、`tcp:4445`(10-29 方案残留,设备侧服务已删除)
  **已于 2026-10-30 清理**(`adb forward --remove-all`,复查为空)。
- 【实测】`settings secure autofill_service` 指向 `com.google.android.gms`(本机无 GMS,该值无效)。

### 1.7 已实测的回滚闭环

以已处于"已卸载"状态的 `com.heytap.tv.userguide` 做过完整验证(验证后已还原):

```bash
adb shell cmd package install-existing --user 0 com.heytap.tv.userguide   # → Package ... installed for user: 0
adb shell pm uninstall --user 0 com.heytap.tv.userguide                   # → Success
```

结论:`install-existing` 在本机可用,禁用/卸载两条路径都能回滚。

### 1.8 已定位的固件缺陷:`com.cvte.factory.service` 忙轮询串口(2026-10-30 闭环)

证据链(全部本机实测):

| 步骤 | 证据 |
|---|---|
| 现象 | `dumpsys cpuinfo` 报该进程 98% CPU;`/proc/3721/stat` 5 s 差分 499 ticks ≈ 占满一个核(整机 24.4%) |
| 定位到线程 | `/proc/3721/task/*/stat` 差分:仅 `Thread-2`(tid 4425)3 s 内消耗 408 ticks,其余 30 个线程全为 0 |
| Java 栈 | `kill -3 3721` → `/data/anr/trace_03`:`com.cvte.at.platform.SerialManager$1.run(SerialManager.java:146)` → `FileInputStream.available(FileInputStream.java:383)`;线程 `state=R`,`utm=1530093` ticks(≈4.2 h,与开机时长一致) |
| 伴生日志 | `vendor.mediatek.tv.mtktvfactory@1.0-service`(PID 2591)每 ~2 s 打印 `Refuse to access FAPI, current not in factory mode` |
| 处置 | `pm disable-user --user 0 com.cvte.factory.service`(2026-10-30) |
| 结果 | 进程即刻消失;**30 s 内 FAPI 日志 0 条**(禁用前约每 2 s 一条);20 s `/proc/stat` 采样 busy 44.9% → 23.8%;systemui / tvinput / tvinput 仲裁服务 / launcher 均在,无异常日志;SELinux 已恢复 Enforcing |

【判断】根因:该进程在**非工厂模式**下仍以无 sleep 的死循环轮询串口(`available()` 立即返回 0 → 忙等),
而它由系统开机自启(采购件遗留工厂服务),属固件缺陷。
与研究操作无关:spin 线程在开机后约 25 s 即创建,进程 `TracerPid=0`、无调试器附加。
功能代价:`tools/activate.sh` 依赖的 JDWP 工厂通道失效(该通道在 `docs/03` §6 已列为弃用)。

遗留观察:`dumpsys cpuinfo` 的统计窗口不推进(两次调用返回同一时间段),`Load 58.85` 与 `top` 的 idle 亦不自洽
→ 该 dump 不能作为负载依据;本节量化结论来自 `/proc/stat` 与 `/proc/<tid>/stat` 的独立采样。

---

## 2. 社区方案对照(摘要)

完整调研(含链接与可信度分级)见 `_local/research/community-debloat.md`。以下只保留对本计划有决策价值的部分。

### 2.1 工具与方法项目(电视向)

| 项目 | 价值 |
|---|---|
| [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) | **含本型号现成清单**:`examples/oppo-k9-55-oppocnm632/{debloat.txt,debloat-extra.txt}` 与设备笔记;自述"未经数日长测" |
| [Ansub/tv-detox](https://github.com/Ansub/tv-detox) | `never/keep/safe/review` 四级裁定 + 分批/冷启动规则 |
| [tvslim.app](https://tvslim.app/packages/) / [tvdebloat.com](https://tvdebloat.com/packages) | 包目录与风险等级(社区项目,结论互相冲突处需本机裁决) |
| [sanshengai/sansheng-tv-adb](https://github.com/sanshengai/sansheng-tv-adb) | "十二道安全闸":禁停硬名单(桌面/信号源/输入法/安装器/设置/遥控/**工厂/恢复出厂/OTA**/HDMI-CEC/DRM)、每批 ≤10、逐条还原命令 |
| UAD / UAD-ng | **手机向**,电视包覆盖少,仅作交叉参考 |

### 2.2 同型号/同厂商来源

- 【社区】同型号实测博客(2022-07-16,blog.kuretru.com):给出 8 个 `pm uninstall --user 0` 清单
  (`com.heytap.tv.videocall`、`com.tencent.wxservice`、`com.heytap.tv.camera`、`com.heytap.tv.cloudgallery`、
  `com.heytap.tv.pictorial`、`com.heytap.tv.msgboard`、`com.heytap.speechassist.tv`、`com.heytap.smarthome.tv`)。
  【实测】其中 `com.heytap.tv.videocall`、`com.tencent.wxservice` 在本机**已经处于已卸载状态**(§1.7 的回滚闭环也是用同类状态验证的),
  说明该路线在本机可用且曾被执行过;`com.heytap.tv.camera` 仍在。
- 【社区】aerial-tv issue #862(2026-10-29,另一台 `OPPOCNM632` 实测):**不要禁用原桌面**;`ModernLauncher` 不能当 home。
- 【社区】`pm disable-user` 在某些固件上返回 `SecurityException`、`--user` 参数不被老固件识别;
  判定要看 `pm list packages -d`(【实测】本机标准 Android 9,`--user 0` 已实测可用)。

### 2.3 社区灾难案例(本计划据此设"不动名单")

| 案例 | 后果 |
|---|---|
| MTK TV 中间件(`com.cltv.mal`、tuner 输入等)被禁 | 无限重启,只能恢复出厂([#1578](https://github.com/Gathin23/cleanyourtv/issues/1578)) |
| 核心件(permissioncontroller / packageinstaller / ext.services / systemui 等)被禁 | 卡开机画面,遥控与恢复菜单均无响应([#884](https://github.com/Gathin23/cleanyourtv/issues/884)) |
| 唯一桌面被禁 | 停在 `FallbackHome` 开机动画([#862](https://github.com/pengchujin/aerial-tv/issues/862)) |
| 小米 `mitv.service` 被禁 | 设置界面无响应,**连恢复出厂都点不了**,只能 `adb reboot recovery` 双清 |
| **启动**工厂/工程菜单应用 | Input 键与 CEC 失效;下次开机禁用 Play 服务等,shell 无法恢复 |
| 未先还原就装 OTA | OTA 升级失败;社区通行做法是升级前 `pm enable` 还原全部 |

### 2.4 社区共识(与本计划一致)

1. 先存档包清单与 `settings`,再动手;
2. **只 `disable-user`、不 `uninstall`、不碰 `/system`**;
3. 一批 ≤10(本计划收紧到 ≤6) + 冷启动 + `pm list packages -d` 核对;
4. 桌面、设置、输入法、安装器、蓝牙/遥控、信号源、工厂(不启动)、HDMI-CEC、DRM 一律不动;
5. 出问题顺序:`pm enable` → 冷启动 → recovery 双清(丢数据) → 刷机;
6. 恢复出厂会把 `--user 0` 的删除"吐回来"(删除状态记在 userdata)。

### 2.5 只属社区经验、本机未验证的部分

除 `com.konka.factory.at`(【实测】禁用后左上角 "K" overlay 消失、无其它异常)外,
**本机没有任何一个包被禁用后的后果被验证过**;§3 中所有风险描述若无 `【实测】` 标记,均来自他人设备。

---

## 3. 分级清单

命令模板:

```bash
# 禁用(逐条发,不要链式;改包状态约 10 秒后落盘,重启前先 sync)
adb shell pm disable-user --user 0 <包名>
adb shell pm list packages -d          # 核对:唯一可信的生效依据
# 回滚
adb shell pm enable <包名>
```

### A 级 — 建议执行(广告/遥测/工厂/低价值件)

**A1 广告与推送**

| 包 | 目录名/证据 | 处置 | 风险注记 |
|---|---|---|---|
| `com.opos.ott` | `priv-app/OTT`,RSS 43.6 MB,声明 BOOT | `disable-user` | 【社区】在 cleanyourtv 本型号清单的"广告与推送"组 |
| `com.heytap.tv.pictorial` | `priv-app/TvPictorial`,屏保组件 | `disable-user`(**先关屏保**) | 【实测】它是 `screensaver_components` 的值:先 `settings put secure screensaver_enabled 0`,再禁用它,否则屏保会指向已禁用的组件 |
| `com.heytap.tv.imagewall` | `app/OptvImageWall` | `disable-user` | 【社区】同组;图片墙素材 |
| `com.heytap.tv.msgboard` | `app/OptvMsgBoard` | `disable-user` | 【社区】同型号博客清单已包含 |
| `com.heytap.mcs` | `app/MCS`,RSS 58.0 MB,`PERSISTENT` | `disable-user`(**需实测**) | 【社区】PERSISTENT 包可能出现"禁用后重启自动回来";若如此则本项作废,改从 appops 限制后台 |

**A2 遥测与上报**

| 包 | 证据 | 处置 | 风险注记 |
|---|---|---|---|
| `com.heytap.feedback` | `app/OptvFeedBack` | `disable-user` | 【社区】本型号清单"遥测与上报"组 |
| `com.heytap.tv.remotediagnosing` | `app/RemoteDiagnosing` | `disable-user` | 同上 |
| `com.oplus.crashbox` | `priv-app/CrashBox`,RSS 33.9 MB | `disable-user` | 同上;崩溃日志收集 |
| `com.mediatek.network` | `app/MtkNetworkMonitorService`,RSS 21.7 MB | `disable-user` | 【判断】MTK 网络监控上报;若禁用后网络检测出现异常,回滚(本项是 A 级中最"接近平台"的一个) |

**A3 工厂与工程菜单(禁用,且**绝不启动**)**

| 包 | 目录名 | 处置 | 风险注记 |
|---|---|---|---|
| `com.cvte.factory.at` | `app/cvte-fac-v7-at` | `disable-user` | 【社区】本型号清单同组;**不要启动**(下同) |
| `com.cvte.fac.menu` | `app/cvte-ui-factorymenu-m632` | `disable-user` | 同上 |
| `com.cvte.license.at` | `app/cvte-license-info-menu-m632` | `disable-user` | 同上 |
| `com.gaochuang.factory.at` | `app/cus-fac-v7-at-m632` | `disable-user` | 同上 |
| `tpv.factorymenu.ui` | `app/TPVFactoryMenu` | `disable-user` | 同上 |
| `mediatek.factorymenu.ui` | `product/app/Factory` | `disable-user` | 同上;【社区】这是"绝不启动"名单里的常客 |
| ~~`com.konka.factory.at`~~ | 已禁用(2026-10-30) | 无需操作 | 【实测】回滚 `pm enable com.konka.factory.at` |

> 【判断】禁用工厂包不改任何硬件参数;它只是让"误触工程菜单"不再可能。工厂菜单的**进入方式**(遥控组合键)不受影响。

**A4 已执行(固件缺陷,先行处置)**

| 包 | 证据 | 处置 | 回滚 |
|---|---|---|---|
| `com.cvte.factory.service` | §1.8:非工厂模式下死循环轮询串口,占满单核(整机 ~24%) | 已于 2026-10-30 `disable-user` | `pm enable com.cvte.factory.service`(CPU 会回到满载) |

**A5 低价值系统件**

| 包 | 处置 | 风险注记 |
|---|---|---|
| `com.heytap.tv.oobe`(`priv-app/OOBE`,首启向导) | `disable-user` | 【判断】**建议等全部设置完成、确认不再需要重新初始化后再禁** |
| `com.heytap.tv.userguide` | 本机已处于卸载态 | 无需操作;回滚 `cmd package install-existing --user 0 com.heytap.tv.userguide` |

### B 级 — 可选(功能取舍)**【用户决定(2026-10-30):全部保留,不执行】**

| 组 | 包 | 禁用后失去 | 备注 |
|---|---|---|---|
| 投屏/镜像 | `com.heytap.tv.heycast`、`com.hpplay.happyplay.aw`(乐播)、`com.heytap.iot.castservice`、`com.heytap.optvmiracastservice` | 手机投屏、镜像 | 【社区】本型号清单把它们列在"投屏与付费镜像";禁后**必须用手机实投一次**验证 |
| 互融/互联 | `com.heytap.iot.synergy`(PERSISTENT)、`com.oplus.onet`、`com.heytap.iot.relayplayer` | 与 OPPO 手机/耳机等设备互联 | 【判断】不用 OPPO 生态设备可禁 |
| 智能家居 | `com.heytap.smarthome.tv`、`com.heytap.tv.heythings`、`com.heytap.accessory` | 电视作为智能家居面板/网关、配件发现 | 【社区】同上 |
| 语音 | `com.heytap.speechassist.tv`、`com.heytap.tv.assistant.oppo`、`com.heytap.tv.aicaption`、`com.optv.aiengine` | 遥控语音键、AI 字幕、部分推荐 | 【判断】仍需要语音键就整组保留;`aiengine`(55 MB)是底盘,单禁它可能让语音"半可用" |
| 本地媒体 | `com.heytap.tv.gallery3d`、`com.heytap.tv.videoplayer`、`com.heytap.tv.musicplayer`、`com.heytap.tv.calendar`、`com.heytap.tv.camera`、`com.heytap.tv.cloudgallery`、`com.heytap.tv.filebrowser` | 对应本地应用 | 【判断】自有 Kodi/VLC/文件管理器即可替代;`filebrowser` 是"U 盘装应用"的入口,建议保留 |
| 天气 | `com.heytap.tv.weather` | 天气 + **地震预警**(`EarthMqttService`) | 【判断】地震预警是安全功能,建议保留 |
| 搜索/账号 | `com.heytap.tv.search`、`com.oneplus.tv.android.account`、`com.heytap.msp.tv` | 全局搜索、OPPO 账号与联运 | 【判断】不用账号体系可禁 |
| 检测/上报 | `com.heytap.tv.deviceinspect`、`com.heytap.rom.service`(PERSISTENT,含 LogService)、`tv.newtv.loginservice`(PERSISTENT) | 设备自检、日志服务、内容登录 | 【判断】后两者 PERSISTENT 且职责不明,放最后一批单独试 |
| OTA | `com.heytap.tv.systemupgrade`(PERSISTENT) | 系统升级(含安全补丁) | 【判断】禁用可阻止自动升级;想保留 OTA 能力就别动 |
| 遥控升级 | `com.heytap.oprcupgradeservice` | 遥控器固件 OTA | 【判断】建议保留(影响硬件侧) |
| 应用市场 | `com.heytap.tv.market` | 应用安装渠道(本机无 GMS,这是唯一官方渠道) | 【判断】建议保留 |

### C 级 — 不动名单

| 包 | 原因 |
|---|---|
| `com.heytap.tv.launcher` | 唯一可用桌面;禁/换桌面会停在开机动画【社区同型号】 |
| `com.android.systemui`、`com.android.tv.settings`、`com.android.providers.*`、`com.android.packageinstaller`、`com.android.defcontainer`、`com.android.externalstorage`、`com.android.keychain`、`com.android.se`、`com.android.webview`、`com.android.inputdevices` | 系统骨架;禁用后果见 §2.3 灾难案例 |
| `com.android.bluetooth` | 蓝牙遥控/配对 |
| `com.sohu.inputmethod.sogou.tv` | 唯一输入法(§1.3) |
| `com.mediatek.tvinput`、`com.mediatek.tvinputservice.arbitratorservice`、`com.mediatek.tv.agent` | 信号源/HDMI/调谐器 |
| `com.mediatek.loadingequalizer`(PERSISTENT)、`com.loostone.tuning`(PERSISTENT) | 开机链路/调音,职责不明,PERSISTENT |
| `com.heytap.tv.remote`(PERSISTENT) | 遥控服务(3 个常驻服务) |
| `com.heytap.tvapiservice`(PERSISTENT) | 本仓库现行取 root 链路入口(与日常使用无关,但会切断研究能力) |
| `com.zz.libhost` | 取 root 载体 APK |
| `com.android.location.fused` | 【社区冲突】tvslim 判"禁用会 boot loop",小米/恩山帖却删除它 → **不动** |

---

## 4. 执行计划

前置(每条都做):

```bash
# 0.1 存档(精简前后对比用)
adb shell pm list packages -f -U > pkgs-before.txt
adb shell pm list packages -d    > disabled-before.txt
adb shell dumpsys meminfo        > meminfo-before.txt
# 0.2 清理遗留转发
adb forward --remove-all
# 0.3 试一条命令,确认本机支持 --user 0(应打印 Success 且出现在 -d 列表里)
adb shell pm disable-user --user 0 com.heytap.tv.imagewall   # 取 A1 中风险最低的一个包试水;下一步即批次 1
adb shell pm list packages -d
```

每批流程:禁用 → `sync`/等 10 s → `pm list packages -d` 核对 → **重启电视** → 观察 10 分钟(桌面、遥控、HDMI、Wi-Fi) → 记录内存。

| 批次 | 内容 | 数量 | 重点验证 |
|---|---|---|---|
| 1 | A1 广告与推送(先把屏保从 `com.heytap.tv.pictorial` 改掉再禁它) | 5 | 桌面无异常、屏保正常、遥控正常 |
| 2 | A2 遥测与上报 | 4 | Wi-Fi/网络正常、无异常弹窗 |
| 3 | A3 工厂与工程菜单 | 6 | 遥控 Input/信号源键、HDMI 正常 |
| 4 | A5 低价值件(`com.heytap.tv.oobe`) | 1 | 首启向导消失,系统正常 |
| 5+ | B 级按勾选分组,每批 ≤6 | — | 禁用投屏组后**手机实投一次**;禁用语音组后按遥控语音键试 |
| 单独 | `com.cvte.factory.service` | 1 | **已执行(2026-10-30)**:固件忙轮询缺陷,见 §1.8、§4.1 |

### 4.1 `com.cvte.factory.service`(已执行)

- 事实:`DEBUGGABLE`(uid 1000)、常驻 48.6 MB、两个服务(`MainService`/`KeyService`);根因与实测数据见 §1.8(非工厂模式下死循环轮询串口,占满单核)。
- 处置:2026-10-30 `pm disable-user --user 0 com.cvte.factory.service`。
- 回滚:`pm enable com.cvte.factory.service`(CPU 会立刻回到满载)。
- 已复测的连带影响(2026-10-30,禁用之后):
  - 现行取 root 链路**不受影响**:按 `docs/03` §1 跑 Step 1 + Step 2 仍拿到 `uid=0`,随后已把 SELinux 恢复为 Enforcing;
  - `tools/activate.sh`(10-28 的 JDWP 工厂通道)依赖该 app,**自此不可用**(该通道在 `docs/03` §6 已列为弃用);
  - systemui / tvinput / tvinput 仲裁服务 / launcher 进程正常;禁用后 30 s 内 `cvte`、`FAPI`、`KeyService` 相关日志为 0 条。

### 4.2 非包级优化(低风险,可单独执行)

| 项 | 命令 | 备注 |
|---|---|---|
| 关闭动画 | `settings put global window_animation_scale 0`、`transition_animation_scale 0`、`animator_duration_scale 0` | 【实测】三个键本机存在,当前均为 1.0;回滚 = 改回 1.0 |
| Private DNS 广告拦截 | `settings put global private_dns_mode hostname` + `settings put global private_dns_specifier dns.adguard-dns.com` | 【判断】不拦视频广告;会让路由器 DNS 规则失效;回滚 `private_dns_mode opportunistic` |
| 限制特定应用后台 | `cmd appops set <pkg> RUN_IN_BACKGROUND ignore` | 用于 A1 中"禁不掉"的 PERSISTENT 包;回滚 `… allow` |

---

## 5. 回滚与应急

| 情形 | 处置 |
|---|---|
| 某个包出问题 | `adb shell pm enable <pkg>` → 冷启动 |
| 整批出问题 | 见下方"全量回滚";再冷启动 |
| 桌面/开机异常(卡开机动画) | 保持电视通电,**adb 通常仍可连**(系统已启动、只是没进桌面):`pm enable com.heytap.tv.launcher` + `cmd package set-home-activity com.heytap.tv.launcher/com.oneplus.tv.launcher2.HomeLauncher`,然后冷启动 |
| 恢复被禁的 `com.cvte.factory.service` | `adb shell pm enable com.cvte.factory.service`(注意:CPU 会立刻回到 100% 单核) |
| 完全失联 | recovery 双清(丢用户数据;`--user 0` 的改动也会一并复原);本仓库另有整盘 dd 备份 `_local/backup-20261030-full/mmcblk0-full.img` 作最后手段,但该备份**未经恢复演练** |
| 想彻底回到出厂态 | 设置内"恢复出厂设置",或 recovery 双清 |

全量回滚(把 §3 A 级全部还原):

```bash
for p in com.opos.ott com.heytap.tv.pictorial com.heytap.tv.imagewall com.heytap.tv.msgboard \
         com.heytap.mcs com.heytap.feedback com.heytap.tv.remotediagnosing com.oplus.crashbox \
         com.mediatek.network com.cvte.factory.at com.cvte.fac.menu com.cvte.license.at \
         com.gaochuang.factory.at tpv.factorymenu.ui mediatek.factorymenu.ui com.heytap.tv.oobe; do
  adb shell pm enable "$p"
done
adb shell pm list packages -d        # 期望:仅剩 com.konka.factory.at(或为空)
adb shell sync
```

---

## 6. 明确不做的事

1. 不写 `/system`、不冻结/删除 `/system` 下的 APK,不 remount rw(10-29 事故的根因);
2. 不用 root 删包、不刷 boot/vbmeta/recovery;
3. 不替换/禁用桌面,不使用第三方桌面;
4. 不启动任何工厂/工程菜单应用(包括"只看一眼");
5. 不部署常驻 root 服务、不留监听端口;
6. 不动 `com.heytap.tvapiservice`(取 root 链路)与 `com.zz.libhost`(载体)。

---

## 7. 附录

### 7.1 本次采集命令(复现现状)

```bash
D=<TV_IP>:5555
adb -s $D shell pm list packages -f -U     # 包+路径+uid
adb -s $D shell pm list packages -d        # 已禁用
adb -s $D shell pm list packages -u        # 含已卸载
adb -s $D shell ps -A -o USER,PID,PPID,RSS,NAME   # 进程与内存
adb -s $D shell dumpsys activity services  # 常驻服务
adb -s $D shell dumpsys cpuinfo            # CPU
adb -s $D shell dumpsys package            # 包属性/权限/platform 清单(用于统计 BOOT_COMPLETED 与 PERSISTENT)
adb -s $D shell settings list global|secure|system
adb -s $D shell dumpsys wifi | grep -o 'cname=[^ ]*' | sort -u   # Wi-Fi 凭据持有者
```

### 7.2 证据文件(`_local/evidence/2026-10-30-debloat/`,未公开)

`packages-f-U.txt`、`packages-disabled.txt`、`packages-thirdparty.txt`、`pkgs-all-incl-uninstalled.txt`、
`uninstalled.txt`、`ps_-A.txt`、`ps_rss.txt`、`dumpsys_services.txt`、`dumpsys_cpuinfo.txt`、`dumpsys_alarm.txt`、
`dumpsys_package_full.txt`、`settings_list_{global,secure,system}.txt`、`df_-h.txt`、`getprop.txt`。

### 7.3 逐包判定依据一览

本文件中每条处置的依据都能回溯到:§1 的实测证据(包路径、RSS、常驻服务、角色绑定)或社区同型号清单
(`cleanyourtv examples/oppo-k9-55-oppocnm632/`)、同型号实测博客(2022-07-16)、aerial-tv #862,
以及 §2.3 的灾难案例(用于生成 C 级不动名单)。
