# Cab Notes · Work Remote

[Download ASJS-WorkRemote-1.62.zip](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62.zip) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512) · [简体中文](#简体中文)

The small screen on the A-pillar of the Sanax Volvo FH2022 can show the load on each axle. This optional plug-in fills in the dashes at the bottom of the screen. You can use the dashboard, maps, camera mirrors and trip pages without it.

[Watch the 56-second demo](https://youtu.be/xcEj3oNwvkg) · At 0:25 you can see the same B-double empty and carrying 24 t. At 0:41 the truck brakes and the load shifts forward.

**Multi-trailer fix** · The first trailer now has a complete outline. The LCD stays on the load page when you couple up and drops both trailers when you unhitch the pair. Already installed? Close ETS2, back up the old DLL outside the game folder and replace it with the new one. Your save and Workshop subscription stay as they are.

**ETS2 1.62 · Windows x64 · DirectX 11**  
Tested on 1.62.4.2s with Sanax FH2022 Premium 1.15.2P. The LCD uses the stock Volvo FH6 vehicle content (`dlc_volvo_fh_2024`). Keep that enabled.

1. Enable [Cab Notes](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512) above the Sanax truck in Mod Manager, then close ETS2.
2. Download **ASJS-WorkRemote-1.62.zip** from [Releases](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/tag/ets2-1.62) and extract it. GitHub's **Source code** archives contain the documentation only.
3. In Steam, right-click Euro Truck Simulator 2 → **Manage → Browse local files**. Open `bin\win_x64\plugins`. Create the `plugins` folder if needed.
4. Copy **ASJS_WorkRemote.dll** and **ASJS_WorkRemote.NOTICES.txt** from the extracted `plugins` folder into that directory. Keep just one copy. The DLL belongs in `bin\win_x64\plugins\ASJS_WorkRemote.dll`.
5. Start the game in DirectX 11. In the FH2022, fit **Volvo Work Remote**, then **Work Remote | LCD** under interior accessories. Switch on the ignition.

Park on level ground and let the suspension settle. The figures run from front to rear in metric tonnes. Lift a tag axle and its reading should fall to zero. The plug-in sums the simulated suspension forces at the wheels, so braking and slopes affect the reading. The data channel is undocumented and may change in future versions of ETS2.

If the numbers stay blank, check `[WorkRemote]` in `Documents\Euro Truck Simulator 2\game.log.txt` before restarting. Look for `Identified matching Work Remote LCD` and `Live suspension forces available`. To remove the plug-in, close the game and move the two files out of `plugins`.

## 简体中文

[下载逐轴载荷插件 ASJS-WorkRemote-1.62.zip](https://github.com/ASJS-CAT/Cab-Notes-Work-Remote/releases/download/ets2-1.62/ASJS-WorkRemote-1.62.zip)

这只插件给 Sanax 沃尔沃 FH2022 的 A 柱遥控器补上逐轴载荷。只用仪表、中控、导航和电子后视镜，可以直接订阅工坊版。

[看 56 秒实录](https://youtu.be/xcEj3oNwvkg) · 第 25 秒对照同一组双挂车空载和装货 24 吨时的读数，第 41 秒开始制动。

**双挂显示修复** · 车头后的第一节车厢已完整封口。挂接时轴荷页不再闪回，整组脱挂后屏幕只留车头。已安装旧版的玩家退出游戏，把原 DLL 备份到游戏目录外，再用新版替换即可。无需改存档或重新订阅。

**欧卡 2 1.62 · Windows 64 位 · DirectX 11**  
实测为 1.62.4.2s 和 Sanax FH2022 Premium 1.15.2P。LCD 配件跟随原厂沃尔沃 FH6 车辆内容（`dlc_volvo_fh_2024`）加载，请保持启用。

1. 订阅 [Cab Notes](https://steamcommunity.com/sharedfiles/filedetails/?id=3865984512)，在模组管理器里把它排在 Sanax 车包上方，退出游戏。
2. 下载并解压 **ASJS-WorkRemote-1.62.zip**。GitHub 自动生成的 **Source code** 压缩包里只有说明。
3. 在 Steam 库里右键欧卡 2 → **管理 → 浏览本地文件**。打开 `bin\win_x64\plugins`，没有 `plugins` 就新建。
4. 把解压后 `plugins` 里的 **ASJS_WorkRemote.dll** 和 **ASJS_WorkRemote.NOTICES.txt** 复制进去。装好后路径应为 `bin\win_x64\plugins\ASJS_WorkRemote.dll`，不要多套一层目录，也不要放进文档里的 mod。
5. 用 DirectX 11 启动游戏。进 FH2022 内饰改装，先装 **Volvo Work Remote**，再选 **Work Remote | LCD**，点火。

在平地等悬架稳定后，从前往后读各轴吨数。抬起可提升轴，读数应回到零。数值由每个车轮的仿真悬架力汇总，坡度和刹车都会影响读数。这个数据通道没有列在公开 SDK 里，升级游戏后需要重新验证。

如果依然是横线，重开游戏前请在 `文档\Euro Truck Simulator 2\game.log.txt` 搜索 `[WorkRemote]`。看到 `Identified matching Work Remote LCD` 表示识别到了屏幕，`Live suspension forces available` 表示收到了数据。卸载时退出游戏，移出这两个文件即可。

## SHA-256

`ASJS-WorkRemote-1.62.zip`  
`059333685fa7f462e5ea6e51bf3806cf8a5f92dba6e7b6e5bc6b254be05324aa`

`ASJS_WorkRemote.dll`  
`25455005e83bf303bcc2ae966e04d36f8e523cbd3981274ded349d2d347b4656`
