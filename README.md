# Cab Notes · Work Remote

[Download ASJS-WorkRemote-1.62.zip](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62.zip) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512) · [简体中文](#简体中文)

**SCS Volvo FH Classic, FH4, FH5, FH6 and 9700 DD** now show individual axle loads with Cab Notes 1.1.6. You do not need the Sanax truck for any of these vehicles. The same plug-in still supports **Sanax FH2022**.

[Watch the 56-second FH2022 demo](https://youtu.be/xcEj3oNwvkg) · Compare the empty B-double with 24 t of cargo at 0:25. At 0:41, braking shifts load to the front axle.

ETS2 1.62 · Windows x64 · DirectX 11

The axle figures run from front to rear. The plug-in adds those figures to the LCD. Suspension load, voltage, the main dashboard and the centre display work without it.

### Choose a screen in Interior Accessories

- SCS Volvo FH Classic, FH4, FH5, FH6 and 9700 DD. Look for the new Work Remote point on the left side window. If the conventional mirror already has a remote, choose the factory remote load display. Otherwise choose a standard or extended bracket. The remote sits beside the driver's A-pillar. The air vent and windscreen GPS slots remain available. No Sanax truck is needed. At some seat positions the remote may obscure the portable GPS, especially on the FH Classic and FH6 with camera mirrors.
- Sanax FH2022. Fit Volvo Work Remote, then Work Remote | LCD. Keep the SCS FH6 content enabled for this variant.

### Install or update

1. Subscribe to Cab Notes in the ETS2 Workshop. Put it above the truck and other dashboard mods. Close the game before changing plug-in files.
2. In Steam, right-click Euro Truck Simulator 2 → Manage → Browse local files. Open `bin\win_x64\plugins`. Create the plugins folder if needed.
3. Back up any earlier ASJS_WorkRemote.dll outside the game folder. Copy ASJS_WorkRemote.dll and ASJS_WorkRemote.NOTICES.txt from this ZIP's plugins folder into `bin\win_x64\plugins`. Keep only one copy of the DLL there. Steam only updates the Workshop files.
4. Launch in DirectX 11, fit the matching screen and switch on the ignition. Allow a few seconds for the suspension to settle.

The plug-in sums simulated wheel suspension forces for each axle and converts them to metric tonnes. Braking, gradients and lift axles affect readings. Values are rounded separately. The screen supports 2 to 4 axles on the truck, plus up to two connected trailers with up to four axles each. The 9700 DD has a three-axle coach display. The force channel is undocumented and can change after a game update.

It uses the SCS telemetry interface and updates marked LCD textures in Direct3D 11. Use only where third-party plug-ins are permitted. It does not provide a real-world weighing certificate.

If you see dashes, check Documents\Euro Truck Simulator 2\game.log.txt for [WorkRemote] before the next launch. “Identified matching Work Remote LCD” confirms screen detection and “Live suspension forces available” confirms the feed. To remove the plug-in, exit the game and move both files out of plugins. To disable Cab Notes too, first remove the add-on or LCD and refit the original mirrors, then save separately.

## 简体中文

[下载 ASJS-WorkRemote-1.62.zip](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62.zip) · [创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512) · [56 秒 FH2022 实录](https://youtu.be/xcEj3oNwvkg)

原厂沃尔沃 FH Classic、FH4、FH5、FH6 和 9700 DD 都能用 Cab Notes 1.1.6 显示逐轴吨数。开这些车不用另外安装 Sanax FH2022。原有的 Sanax FH2022 遥控器继续支持。视频 0:25 可看空载和装货 24 吨的对比，0:41 可看制动时的载荷转移。

欧卡 2 1.62 · Windows 64 位 · DirectX 11

屏幕底部从左到右对应从前到后的各根车轴。插件补上每根轴的吨数。只看悬架载荷、电压、仪表和中控，无需安装插件。

### 在内饰配件里选屏幕

- 原厂沃尔沃 FH Classic、FH4、FH5、FH6 和 9700 DD 都能单独用，不需要 Sanax 车包。点左侧车窗新增的遥控器载荷屏挂点。普通后视镜已带遥控器时，选“原车遥控器载荷屏”。没有遥控器时选普通或加长支架。遥控器装在驾驶员侧 A 柱，出风口饰品和挡风玻璃导航仍可保留。受座椅视角影响，FH Classic 和摄像头后视镜版 FH6 的遥控器可能挡住便携导航。
- Sanax FH2022 先装 Volvo Work Remote，再选 Work Remote | LCD。此车型需保留原厂 FH6 车辆内容。

### 安装或更新

1. 在欧卡 2 创意工坊订阅 Cab Notes，把它排在车包和其他仪表模组上方。替换插件前退出游戏。
2. Steam 库右键欧卡 2 → 管理 → 浏览本地文件。打开 `bin\win_x64\plugins`，没有 plugins 文件夹就新建一个。
3. 旧版 DLL 请先备份到游戏目录外。把压缩包内 plugins 里的 ASJS_WorkRemote.dll 和 ASJS_WorkRemote.NOTICES.txt 复制到 `bin\win_x64\plugins`。目录内只保留一份 DLL。Steam 不会自动更新插件。
4. 用 DirectX 11 启动游戏，装上对应屏幕，点火后等几秒，让悬架稳定。

读数按游戏内车轮的悬架力逐轴汇总并换算为吨。制动、坡度和提升轴都会影响读数，各项分别取整到 0.1 吨。支持 2 至 4 轴车头与最多两节挂车，每节挂车不超过 4 轴。9700 DD 显示三轴客车图。悬架力通道未列入公开 SDK，游戏升级后可能变化。

插件通过 SCS 遥测接口读取数据，更新 Direct3D 11 中带识别标记的遥控器画面。仅在允许第三方插件的环境使用。

如果始终显示横线，在重新启动游戏前查看 文档\Euro Truck Simulator 2\game.log.txt，搜索 [WorkRemote]。Identified matching Work Remote LCD 表示已找到屏幕，Live suspension forces available 表示已接入数据。卸载插件时，退出游戏后移出两个插件文件即可。如果还想停用 Cab Notes，先拆掉遥控器配件或 LCD，换回原车后视镜并另存进度。

## SHA-256

`ASJS-WorkRemote-1.62.zip`  
`8585e6462826638394173b3c0cbc918cb84cbd2ccce9cc734aadfe0c9fc504d4`

`ASJS_WorkRemote.dll`  
`e2b9ad05044bfba0c202d1fbe329f1bb79f9477bb622f9d3ba17d7fc2ed81b1b`
