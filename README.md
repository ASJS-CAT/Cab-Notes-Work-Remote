# Cab Notes · Work Remote

[Download ASJS-WorkRemote-1.62.zip](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62.zip) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512) · [简体中文](#简体中文)

**Work Remote 1.2.0** adds interactive Volvo centre displays, axle loads for up to 12 axles and live service data on the 9700 DD. The Workshop mod alone still gives you navigation, the dash and Trip Meter 1. SCS trucks do not require the Sanax truck.

[Watch the 56-second FH2022 demo](https://youtu.be/xcEj3oNwvkg) · Compare the empty B-double with 24 t of cargo at 0:25. At 0:41, braking shifts load to the front axle.

ETS2 1.62 · Windows x64 · DirectX 11

### Try the centre display

Park, turn the ignition on and leave the game unpaused. Use the **infotainment display** key. On the FH6, aim at the Home button below the screen to open it directly. The buttons are Back, Home and Apps, left to right.

| Vehicle | Entry point |
|---|---|
| FH6 / Aero | Page 6, card home |
| FH5 | After the map |
| FH4 | Split display with audio on the left |
| FH Classic | Short menu on the upper display |
| Sanax FH2022 / MY23 | Page 8. Select Trip 1 for the original trip meter |
| 9700 DD | Page 8. Select the next stop for service or total weight for axle loads |

Aim with the **centre of the game view**. When the small ring appears, left-click. Scroll over a card or list to switch cards or pages, then click the option you want. Return to the map with the infotainment key. The centre display works without a remote accessory.

**Media sources** — Use ETS2 audio or start a track in a compatible Windows player and select Radio settings → Media sources → Computer media. The optional `FH6WinMedia.exe` controls the current Windows media session. Available inputs depend on the player. Muting ETS2 may leave that player audible.

### Which version loaded?

Switch on the ignition and check the remote or 9700 DD service page. **DLL** shows the loaded version. The 1.2.0 plug-in checks display requirements locally. A newer compatible mod stays quiet. If a display needs a newer plug-in, follow the update hint and install it manually. Other supported screens keep working.

[1.1.9](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62-v1.1.9.zip) supports axle loads and coach service. Update to 1.2.0 for centre-aim controls. The [previous 1.1.7 plug-in](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62-v1.1.7.zip) still shows axle weights, timetables and passenger data. It cannot show its version on the LCD.

### Volvo 9700 DD · Coaches DLC

Switch on the ignition and use the infotainment display key. After the map and Trip Meter 1, you’ll find **Coach service**, **Engine**, **Fuel and range**, and **Brakes and air**. The screen-off page and coach home follow. The centre display works with or without a remote on the A-pillar.

- On a coach job, the first row is your next stop and the second is the terminus. Each time is the scheduled arrival on that stop’s local clock. **+1** means the following day at the stop. **Due in** counts down to the next scheduled arrival on the game clock. A minus sign shows how far you are past that time.
- The passenger figures are the planned number on board and the number due to get off at the next stop. Satisfaction comes from the game. On the last leg, the two stops are the same.
- Without the plug-in you can still check engine readings, fuel level, consumption, air pressure and the brake pedal bar. The plug-in adds the timetable, estimated range, brake temperature and pedal percentage. Missing readings appear as dashes.

### Live axle loads

Read the axles from front to rear. The remote still shows suspension load and voltage without the plug-in.

### Choose a screen in Interior Accessories

- SCS Volvo FH Classic, FH4, FH5, FH6 and 9700 DD. Look for the new Work Remote point on the left side window. If the conventional mirror already has a remote, choose the factory remote load display. Otherwise choose a standard or extended bracket. On left-hand-drive FH6 and Aero, look near the A-pillar. The remote sits beside the driver's A-pillar. The air vent and windscreen GPS slots remain available. No Sanax truck is needed. At some seat positions the remote may obscure the portable GPS, especially on the FH Classic and FH6 with camera mirrors.
- Sanax FH2022. Fit Volvo Work Remote, then Work Remote LCD. Keep the SCS FH6 content enabled for this variant.

### Install or update

1. Subscribe to Cab Notes in the ETS2 Workshop. Put it above the truck and other dashboard mods. Close the game before changing plug-in files.
2. In Steam, right-click Euro Truck Simulator 2 → Manage → Browse local files. Open `bin\win_x64\plugins`. Create the plugins folder if needed.
3. Back up any earlier ASJS_WorkRemote.dll outside the game folder. Copy ASJS_WorkRemote.dll and ASJS_WorkRemote.NOTICES.txt from this ZIP's plugins folder into `bin\win_x64\plugins`. Keep only one copy of the DLL there. Steam only updates the Workshop files. For Computer media, copy `FH6WinMedia.exe` from the same ZIP beside the DLL. You can leave it out for ETS2 audio.
4. Launch in DirectX 11 and switch on the ignition. The 9700 DD centre display is ready. For axle readings, fit the matching remote and allow a few seconds for the suspension to settle.

The plug-in sums simulated wheel suspension forces for each axle and converts them to metric tonnes. Braking, gradients and lift axles affect readings. Values are rounded separately. The screen supports 2 to 4 axles on the truck, plus up to two connected trailers with up to four axles each. The 9700 DD has a three-axle coach display. The force channel is undocumented and can change after a game update.

It uses the SCS telemetry interface and updates marked Cab Notes display textures in Direct3D 11. Use only where third-party plug-ins are permitted. It does not provide a real-world weighing certificate.

On a coach trip, “Received coach timetable” confirms the job data. If you see dashes, check Documents\Euro Truck Simulator 2\game.log.txt for [WorkRemote] before the next launch. “Identified matching Work Remote LCD” confirms screen detection and “Live suspension forces available” confirms the feed. To remove the plug-in, exit the game and move the DLL, notices and optional helper out of plugins. To disable Cab Notes too, first remove the add-on or LCD and refit the original mirrors, then save separately.

## 简体中文

[下载 ASJS-WorkRemote-1.62.zip](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62.zip) · [创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512) · [56 秒 FH2022 实录](https://youtu.be/xcEj3oNwvkg)

**Work Remote 1.2.0** 增加沃尔沃交互中控，支持最多 12 轴实时载荷和 9700 DD 客运班次。只看导航、仪表和行程表 1，订阅工坊模组就够了。原厂沃尔沃可以单独使用。

欧卡 2 1.62 · Windows 64 位 · DirectX 11

### 第一次用中控

停车通电，保持游戏运行，按**信息娱乐屏切换键**。FH6 也可以直接瞄准屏幕下方的主页键打开。下方三键从左到右为返回、主页、应用。

| 车型 | 入口 |
|---|---|
| FH6 / Aero | 第 6 页卡片主页 |
| FH5 | 地图后的卡片主页 |
| FH4 | 双区屏左边的音响区 |
| FH Classic | 上置屏幕的短菜单 |
| Sanax FH2022 / MY23 | 第 8 页，点行程 1 可以看原车行程表 |
| 9700 DD | 第 8 页，点下一站看班次，点总重看轴荷 |

把**整个游戏画面的中心**对准按钮，等小圈出现后点一次左键。对准卡片或列表时，滚动滚轮换卡或翻页，再瞄准想选的项目点左键。按信息娱乐屏切换键可回到导航。使用中控无需加装遥控器。

**媒体来源**　可以使用游戏媒体。要控制电脑上的播放器，请先播放一首歌，再选广播设置 → 媒体来源 → 电脑媒体。可选组件 `FH6WinMedia.exe` 控制 Windows 当前媒体会话，可用按键取决于播放器。游戏静音后，电脑播放器仍可能发声。

### 沃尔沃 9700 DD · 需要客车 DLC

点火后按信息娱乐屏切换键。导航和行程表 1 后面依次是**客运班次、发动机、燃油与续航、制动与气压**，之后是息屏和客车主页。看中控不用买 A 柱遥控器。

- 接客运任务后，第一行看下一站，第二行看终点。两行都是按各站当地时间显示的计划到站时间。**+1** 表示当地的次日。**距计划到站**按游戏时钟倒计时，负数表示已超过下一站的计划到站时间。
- 人数是计划在车人数和下一站计划下车人数。满意度来自游戏。进入最后一段后，下一站和终点会相同。
- 不装插件也能看发动机、油量、油耗、制动气压和踏板进度条。装上后补充班次、预计续航、制动器温度和踏板百分比。缺少数据的地方显示横线。

### 实时逐轴吨数

遥控器从左到右对应前轴到后轴。不装插件时保留悬架载荷和电压。

### 在内饰配件里选屏幕

- 原厂沃尔沃 FH Classic、FH4、FH5、FH6 和 9700 DD 都能单独用，不需要 Sanax 车包。点左侧车窗新增的遥控器载荷屏挂点。左舵 FH6 和 Aero 的挂点在 A 柱附近。普通后视镜已带遥控器时，选“原车遥控器载荷屏”。没有遥控器时选普通或加长支架。遥控器装在驾驶员侧 A 柱，出风口饰品和挡风玻璃导航仍可保留。受座椅视角影响，FH Classic 和摄像头后视镜版 FH6 的遥控器可能挡住便携导航。
- Sanax FH2022 先装 Volvo Work Remote，再选 Work Remote LCD。此车型需保留原厂 FH6 车辆内容。

### 怎么确认装的是哪一版？

点火后，查看遥控器或 9700 DD 班次页。**DLL** 后的数字是实际加载的版本。1.2.0 在本机检查中控所需的功能，兼容就不催更。看到升级提示时，请从下载页手动更新。其他兼容屏幕继续工作。

[历史版本 1.1.9](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62-v1.1.9.zip) 支持轴荷和客运班次。要使用画面中心点按功能，请更新至 1.2.0。[历史版本 1.1.7](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62-v1.1.7.zip) 仍能显示逐轴载荷、班次和乘客数据，但不会显示已加载的版本号。

### 安装或更新

1. 在欧卡 2 创意工坊订阅 Cab Notes，把它排在车包和其他仪表模组上方。替换插件前退出游戏。
2. Steam 库右键欧卡 2 → 管理 → 浏览本地文件。打开 `bin\win_x64\plugins`，没有 plugins 文件夹就新建一个。
3. 旧版 DLL 请先备份到游戏目录外。把压缩包内 plugins 里的 ASJS_WorkRemote.dll 和 ASJS_WorkRemote.NOTICES.txt 复制到 `bin\win_x64\plugins`。目录内只保留一份 DLL。Steam 不会自动更新插件。 要控制电脑媒体，请将同一压缩包的 `FH6WinMedia.exe` 放在 DLL 旁边。只用游戏媒体可省略。
4. 用 DirectX 11 启动游戏，点火即可查看 9700 DD 中控。要看逐轴读数再装对应遥控器，等几秒让悬架稳定。

读数按游戏内车轮的悬架力逐轴汇总并换算为吨。制动、坡度和提升轴都会影响读数，各项分别取整到 0.1 吨。支持 2 至 4 轴车头与最多两节挂车，每节挂车不超过 4 轴。9700 DD 显示三轴客车图。悬架力通道未列入公开 SDK，游戏升级后可能变化。

插件通过 SCS 遥测接口读取数据，更新 Direct3D 11 中带识别标记的 Cab Notes 屏幕。仅在允许第三方插件的环境使用。

客运任务中，Received coach timetable 表示已收到时刻表。如果始终显示横线，在重新启动游戏前查看 文档\Euro Truck Simulator 2\game.log.txt，搜索 [WorkRemote]。Identified matching Work Remote LCD 表示已找到屏幕，Live suspension forces available 表示已接入数据。卸载插件时，退出游戏后将 DLL、声明文件及选装的 EXE 移出游戏目录即可。如果还想停用 Cab Notes，先拆掉遥控器配件或 LCD，换回原车后视镜并另存进度。

## SHA-256

`ASJS-WorkRemote-1.62.zip`  
`b7bd24751b3bce4ec6c0905834b2c83586f71c1c500eb1c80ab807d40dc7f2cb`

`ASJS_WorkRemote.dll`  
`2af6e4e97f64210ac1ffebf5ed0d6f489a592623e7f2a4d4f7742723b1c0b19a`

`FH6WinMedia.exe`  
`eff73c7eb275c928882980f50ee01619b69ec48128e4790c55165848f04fbdd5`
