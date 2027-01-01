# jinsb 中文插件合集目录

共 182 个插件，按分类排列（与 jinsb 里添加源后看到的分类一致）。版本规则：汉化/改过的包为「原版号-zh1」，原样收录的中文原包保持原版本号。⚠️ 为审计风险标记，安装前请看备注。

## 主屏幕（32）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| App Library Frosted Blur 资源库毛玻璃 | App 资源库磨砂效果 | 1.0.5-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Badges Couleur 彩色角标 | 通知角标按 App 品牌色着色 | 1.2-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Bold 图标主题 | 66 个 App 的 Bold 图标主题 | 1.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板访问；脚本中 contacts 为 App 名称匹配，非通讯录访问。图标与商标归各自权利人。 |
| CleanLabels 隐藏图标名称 | 隐藏图标名称标签 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。hook SBIconView _shouldShowLabel 并每 2 秒轮询；与 GhostIcons 隐藏标签功能重叠。 |
| ClearFolders 文件夹透明 | 隐藏文件夹背景并调整大小 | 0.2.1-zh1 | Kobe · 007over汉化 / ClearFolders | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Duo Home 主屏幕 | Duo 风格主屏幕（竖排 Dock+飘雪+大时钟） | 1.1-zh1 | Aoiw · 007over汉化 / Aoiw | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。脚本内大时钟日期已译中文（星期/月份）。 |
| FolderCustomizer 文件夹外观调节 | 调节文件夹透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用；与 FolderFlow 功能重叠，请只启用一个。 |
| Icon Shapes 图标形状 | 把应用图标裁成圆形等九种形状 | 1.0.3-zh1 | Jond_ie · 007over汉化 / jond-ie | 形状选项汉化，脚本 SHAPE_ZH 映射中文值到原形状键，旧英文值仍可识别（双值兼容）。无网络请求。 |
| IconShapes 图标形状 | 切换图标形状（超椭圆/圆/圆角/方） | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用；与 Iconify 同改图标圆角，请只启用一个。 |
| Iconify 图标圆角缩放 | 调节图标圆角与缩放 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 IconShapes 同改图标圆角，请只启用一个。 |
| LabelAlpha 图标标签透明度 | 调节图标标签透明度 | 1.1-zh1 | Aoiw · 007over汉化 / Aoiw | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| No App Library 隐藏资源库 | 隐藏主屏幕末尾的 App 资源库 | 1.0.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |
| NoBadges 隐藏角标 | 隐藏图标通知角标 | 1.0-zh1 | Shef · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询隐藏角标视图。 |
| NoBadges 隐藏角标 | 隐藏图标红色数字角标 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| NoNewAppDots 隐藏新应用蓝点 | 隐藏新应用蓝点标记 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 调用私有 _setNewlyInstalled:/_setRecentlyUpdated: 清除标记并 hook 其 getter 恒为 false。 |
| dotto+ 圆点角标 | 圆点代替角标数字，颜色随图标 | 1.2.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 颜色选项汉化，脚本 COLOURS 增加中文别名键，旧英文值仍可识别（双值兼容）；自适应/Adaptive 均走图标取色。无网络请求。 |
| 隐藏小组件名称（HideWidgetLabels） | 隐藏主屏幕小组件底部的名称。 | 1.0.3-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| 隐藏新应用蓝点（HideNewAppDots） | 隐藏新安装与最近更新应用旁的蓝点。 | 1.0.0-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| AppLibraryPlus App 资源库增强 | 调节 App 资源库背景与搜索框 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用样式。 |
| GhostIcons 图标幽灵化 | 半透明图标并可隐藏标签/阴影 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 CleanLabels 隐藏标签功能重叠。 |
| GridMaster 主屏幕图标缩放 | 缩放主屏幕图标 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。仅缩放，无间距调节。 |
| Badge Hider 隐藏角标 | 隐藏主屏幕图标角标 | 0.2-zh1 | Afnas · 007over汉化 / Afnas Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Bolders Reborn 文件夹网格增强 | 调节文件夹网格与图标大小 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 ClassicFolders 2、FolderFlow 同改文件夹视图，请只启用一个。JS 适配，非原版二进制移植。 |
| ClassicFolders 2 经典文件夹 | 经典风格文件夹外观 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 Bolders Reborn、FolderFlow 同改文件夹视图，请只启用一个。仅样式适配，不替换系统文件夹控制器。 |
| FolderFlow 文件夹样式调节 | 调节文件夹形状与图标缩放 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 Bolders Reborn、ClassicFolders 2 同改文件夹视图，请只启用一个。 |
| 桌面图标圆角 · IconRadius | 自定义桌面图标圆角与描边 | 1.0-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 桌面布局增强精简版 · Atria Lite | 桌面布局自定义与带天气问候语 | 0.4-zh1 | Skylo · 007over汉化 / Tieyingcai1汉化合集/skylo | ⚠️ 网络：天气问候语向 geocoding-api.open-meteo.com 与 api.open-meteo.com 发送用户填写的城市名查询天气；未见剪贴板/通讯录/定位/删文件 |
| 桌面网格大小 · GridSize | 设置桌面图标列数行数与大小 | 0.3-zh1 | Skylo · 007over汉化 / Tieyingcai1汉化合集/skylo | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 正在播放 · Now Playing | 桌面底部正在播放卡片 | 0.3-zh1 | Skylo · 007over汉化 / Tieyingcai1汉化合集/skylo | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 通知角标改色 · Badge Tint | 更改桌面通知角标背景颜色 | 0.2.1-zh1 | xnucade · 007over汉化 / Tieyingcai1汉化合集/accents | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；上游未标注 author |
| FloatingClock 悬浮时钟 | 悬浮显示时钟 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。创建高层级悬浮窗口（不拦截触摸），每 1 秒刷新。 |
| 灵动岛桌面宠物 · IslandPets | 灵动岛桌面宠物动画 | 1.1-zh1 | Alaaaya · 007over汉化 / Tieyingcai1汉化合集/alaa | ⚠️ 网络+文件写入：自定义图片包时按用户填写的 packURL 用 NSData dataWithContentsOfURL 下载 shime*.png/actions.xml，并 writeToFile 写入缓存目录 img/、conf/；未见外传/剪贴板/通讯录/定位/删文件 |

## 程序坞（17）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| Dock 动画 · DockMotion | Dock 浮动缩放摆动动画 | 1.0-zh1 | Alaaaya · 007over汉化 / Tieyingcai1汉化合集/alaa | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 弧形 Dock · ArcDock | 多形状多图标 Dock 与动态效果 | 1.15-zh1 | Alaaaya · 007over汉化 / Tieyingcai1汉化合集/alaa | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；lhhlzz JinSource 亦有中文版（1.15），已去重 |
| 透明 Dock · ClearDock | 移除 Dock 玻璃背景 | 1.2-zh1 | 34306 · 007over汉化 / Tieyingcai1汉化合集/skylo | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| Dock5 Dock 图标缩放 | 缩放 Dock 图标 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 与 Solo 同改 Dock 呈现，请只启用一个；与 iOS 6 Dock、DockGlass 同开可能冲突。 |
| DockAlpha Dock 透明度 | 调节 Dock 透明度 | 1.1-zh1 | Aoiw · 007over汉化 / Aoiw | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| DockCustomizer Dock 背景调节 | 调节 Dock 背景透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用；与 DockGlass、Solo、iOS 6 Dock 同改 Dock 背景，请只启用一个。 |
| Floating Dock 悬浮程序坞 | iPad 式悬浮程序坞带最近使用与资源库 | 1.1.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |
| No Dock Background 程序坞去底 | 去掉程序坞玻璃背景 | 1.0.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |
| OrbitDock 轮盘程序坞 | 可滑动旋转的多图标程序坞 | 0.1.1-zh1 | mattisklein · 007over汉化 / mattisklein · JinSB | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| Solo 风格 Dock | Solo 风格 Dock 样式 | 0.1-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 仅 Dock 样式移植，非完整 Solo（无竖排 Dock/轮播/小组件）。不要与 iOS 6 Dock、DockGlass、Dock5 同时启用。 |
| iOS 6 Dock 经典玻璃 Dock | iOS 6 风格 Dock 外观 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 不要与 Solo 或 DockGlass 同时启用（作者明确提示冲突）。JS 外观适配，非原版反光素材。 |
| DockGlass Dock 玻璃效果 | Dock 玻璃透明效果 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 不要与 Solo 或 iOS 6 Dock 同时启用（作者明确提示冲突）。 |
| Dock 扩容 · DockPlus | Dock 图标位扩容至 4–8 个 | 0.1.1-zh1 | Lober26 · 007over汉化 / Tieyingcai1汉化合集/lober | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；lhhlzz JinSource 亦有中文版（0.1.1.1），已去重 |
| Dock Frosted Blur 程序坞毛玻璃 | 程序坞与搜索胶囊磨砂效果 | 1.0.8-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| DockPlus 程序坞增强 | 隐藏程序坞背景并容纳八个图标 | 1.0.1-zh1 | cla33ic · 007over汉化 / cla33ic | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| SideDock 侧边程序坞 | 程序坞移到屏幕侧边 | 1.0-zh1 | H250604 · 007over汉化 / My jinsb Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| 隐藏程序坞底板（HideDock） | 隐藏程序坞图标后方的底板。 | 1.0.9-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |

## 锁屏（20）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 动漫锁屏时钟 · Anime Clock | 动漫锁屏动画时钟 | 4.3.0-zh1 | rAze-ux · 007over汉化 / Tieyingcai1汉化合集/hvrizxn | ⚠️ 网络：从 cdn.jsdelivr.net / raw.githubusercontent.com（tr3tol/FlexClock）下载 Anime 时钟素材图片；未见外传/剪贴板/通讯录/定位/删文件 |
| 取消锁屏压暗 | 取消或调弱锁屏通知出现时壁纸自动压暗。 | 1.4 | alexis / a2058668308-oss alexis 源 | 静态扫描未见网络请求、删文件、剪贴板/通讯录/定位读取。 |
| Clockline 锁屏时钟字体 | 锁屏时钟液态玻璃字体 | 0.3.1-zh1 | skoobertsigma · 007over汉化 / Clockline | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。原包无 author 字段，按源作者补为 skoobertsigma。字体选项保留原名。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| Dawn 锁屏时钟 | 高度可定制的锁屏时钟 | 0.2.3-zh1 | mattisklein · 007over汉化 / mattisklein · JinSB | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| DepthX 锁屏壁纸景深 | 调节锁屏壁纸前景不透明度 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️「调暗壁纸」滑杆脚本未读取、无实际效果；仅前景不透明度生效。 |
| FaceSkip 面容直达 | Face ID 解锁免上滑直达主屏幕 | 1.0.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。；lhhlzz JinSource 亦有中文版（1.0.0），已去重 |
| HideBar 隐藏横条 | 隐藏底部 Home 横条 | 1.0-zh1 | Alaaaya · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Horloge 锁屏时钟 | 锁屏中文日期时间与电量 | 1.1.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| LockHTML Reborn 锁屏网页 | 锁屏背后显示网页/动画 | 1.3-zh1 | jxyytf · 007over汉化 / jxyytf's Repo | ⚠️ 审计：使用 WKWebView 加载用户在设置中填写的 URL（功能本身，默认内置动画不联网）；未发现删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| LockIcon 锁屏锁图标 | 定制锁屏 Face ID 锁图标 | 1.2.1-zh1 | cla33ic · 007over汉化 / cla33ic | 审计：未发现网络请求/删文件/剪贴板/通讯录访问；脚本中 URL 为注释与 CoreAnimation 命名空间。设计素材源自 LatchKey。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| LatchKey 锁屏锁图标调节 | 自定义锁屏 Face ID 锁图标位置、缩放与颜色，可隐藏锁图标或运营商文字 | 1.0-zh1 | Mr-P0tat00 · 007over汉化 / Mr-P0tat00 duobar 原源（Tieyingcai1 汉化版未收录，补录） | 静态扫描未发现网络请求/删文件/剪贴板/通讯录访问。 |
| LockScreenX 锁屏时钟调节 | 调节锁屏时钟与日期 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。依赖锁屏私有视图类，版本间可能失效。 |
| No Camera Swipe 禁锁屏左滑相机 | 禁止锁屏左滑打开相机 | 1.0.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |
| SquareLock 锁屏方角 | 锁屏面板去圆角 | 0.2-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 作者称未真机验证；目标类 CSCoverSheetView/SBLockScreenView 随版本而异。「圆角半径」滑杆在 0.2 脚本中未被读取、无实际效果（固定方角）。 |
| VideoLockscreen 锁屏视频 | 锁屏背后循环播放本地视频 | 1.8-zh1 | jxyytf · 007over汉化 / jxyytf's Repo | 审计：会把「文件」中的视频复制到 SpringBoard 目录播放（功能本身）；未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| 三行锁屏时钟 · Lunajin | 三行锁屏时钟（日期/时间/电量） | 0.2-zh1 | Skylo · 007over汉化 / Tieyingcai1汉化合集/skylo | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 动画锁屏时钟 · AniTime | 动画字符锁屏时钟 | 0.1.3-zh1 | Lober26 · 007over汉化 / Tieyingcai1汉化合集/lober | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 锁屏时钟位置 · TimeMover | 移动缩放锁屏时钟位置 | 1.0-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 隐藏底部横条 · HideBar | 隐藏锁屏/桌面/应用底部手势横条 | 1.0-zh1 | Alaaaya · 007over汉化 / Tieyingcai1汉化合集/alaa | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位（eval 命中为注释 re-evaluate 误报） |
| CleanLock 净化锁屏 | 隐藏锁屏按钮/时间/日期/状态栏 | 1.1.1-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |

## 状态栏（30）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 2nd Plus 状态栏日期农历 | 状态栏时钟下日期农历与网速 | 1.1.0-zh1 | charlesqin7 · 007over汉化 / charlesqin7's jinsb Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| Battery26 iOS 26 电池样式 | 状态栏电池换成 iOS 26 胶囊样式 | 2.1-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| BatteryLab 电池百分比开关 | 开关状态栏电池百分比 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用。 |
| BatteryPill 悬浮电池胶囊 | 悬浮显示电量百分比 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。创建高层级悬浮窗口（不拦截触摸），每 2 秒刷新电量。 |
| BatteryTint 电池染色 | 给状态栏电池染色 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| CarrierText 自定义运营商 | 状态栏运营商改自定义文字 | 1.2-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| DuoBar 双卡胶囊 | 状态栏胶囊显示电量、双卡信号与网络类型。 | 1.2.4-zh1 | Lober26 · 007over汉化 / 非官方修改版 / x-dr 合集 | 分类已译中文。读取电量/信号状态显示，未见网络请求或隐私数据读取。 |
| Heure et Date 状态栏日期 | 状态栏时钟下显示中文日期 | 1.0.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| NetHUD Adaptive 网速颜色自适应 | NetHUD 网速文字颜色自适应 | 1.0.3-zh1 | charlesqin7 · 007over汉化 / charlesqin7's jinsb Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| NetHUD 网速对比度 | 为状态栏网速文字搭配半透明底色以提高对比度。 | 1.3.2-zh1 | x-dr · 007over汉化 / x-dr 合集 | 分类已译中文。读取网速显示，未见网络请求或隐私数据读取。 |
| NoBattery 隐藏电池图标 | 隐藏状态栏电池图标 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| NoBolt 隐藏充电闪电 | 隐藏电池内充电闪电 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| NoClock 隐藏状态栏时间 | 隐藏状态栏时间 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| NoStatusBar 隐藏状态栏 | 完全隐藏状态栏 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| SBSize 状态栏尺寸 | 调整状态栏字号图标与偏移 | 2.2-zh1 | H250604 · 007over汉化 / My jinsb Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| Seconds 状态栏秒数 | 点按状态栏时钟显示秒数 | 0.2.2-zh1 | mattisklein · 007over汉化 / mattisklein · JinSB | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| StatusBarCustomizer 状态栏项目隐藏 | 隐藏指定状态栏项目 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用；与 StatusKit、StatusPlus 功能重叠，请只启用一个。 |
| StatusKit 状态栏隐藏工具 | 隐藏状态栏项目组 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 StatusBarCustomizer、StatusPlus 功能重叠，请只启用一个。 |
| StatusPlus 状态栏元素控制 | 控制状态栏元素显隐 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️「自定义运营商文本」设置脚本未读取、无实际效果。与 StatusBarCustomizer、StatusKit 功能重叠，请只启用一个。 |
| VPNIndicator VPN 绿色指示 | VPN 连接时网络图标变绿 | 1.1.1-zh1 | charlesqin7 · 007over汉化 / charlesqin7's jinsb Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 三合一状态栏 · DuoBar | 状态栏三合一圆形电量/Wi-Fi/蜂窝指示器 | 2.0-beta.1-zh1 | 34306 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 低电量时钟 · Low Battery Clock | 低电量时状态栏时钟变琥珀色 | 0.1.1-zh1 | xnucade · 007over汉化 / Tieyingcai1汉化合集/accents | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；上游未标注 author |
| 双行时钟修复 · 2nd Clock Fix | 双行时钟切换应用时大小一致修复 | 1.0.0-zh1 | Lober26 · 007over汉化 / Tieyingcai1汉化合集/lober | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 可爱电池表情 · BatteryBuddy | 电池图标内可爱表情 | 0.2-zh1 | Alexandra、Neil Sardesai · 007over汉化 / Tieyingcai1汉化合集/skylo | script 中 github.com 链接仅为注释署名；静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 状态栏信号淡化 · Quiet Bar | 降低状态栏信号指示器不透明度 | 0.1.1-zh1 | xnucade · 007over汉化 / Tieyingcai1汉化合集/accents | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；上游未标注 author |
| 环形状态栏 · DuoBar Ring | 环形状态栏电量与信号整合 | 1.1.0-zh1 | Lober26 · 007over汉化 / Tieyingcai1汉化合集/lober | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；lhhlzz JinSource 亦有中文版（1.1.0.1），已去重 |
| 电池 GIF 动画 · BatteryGIF | 电池图标 GIF 动画 | 1.0.0-zh1 | SimplyRin · 007over汉化 / Tieyingcai1汉化合集/rin | ⚠️ 网络：内置 GIF 从 repo.rin.pink 下载，也可按用户填写网址/自选文件加载 GIF（dataWithContentsOfURL）；描述标注 AGPL-3.0/Terminus GPL-3.0；未见外传/剪贴板/通讯录/定位/删文件 |
| 胶囊状态栏 · DuoBar Capsule | 胶囊状态栏电量与信号整合 | 1.1.0-zh1 | Lober26 · 007over汉化 / Tieyingcai1汉化合集/lober | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位；lhhlzz JinSource 亦有中文版（1.1.0.1），已去重 |
| DuoBar Ring 双卡版 | 状态栏圆环显示电量与双卡信号（双卡版）。 | 1.1.2 | lhhlzz / lhhlzz JinSource | 作者注明尚未真机验证、旧双卡版曾有注入后重启反馈；script 内 URL 仅为上游仓库注释。读取电量/信号状态，未见网络请求。 |
| 自定义时钟格式 | 自定义状态栏单行时钟格式，可含日期与星期。 | 1.0.1 | lhhlzz / lhhlzz JinSource | 作者注明尚未真机验证。静态扫描未见风险调用。 |

## 灵动岛（6）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| GlassIsland 灵动岛液态玻璃 | 灵动岛变半透明液态玻璃 | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容（Clear/Regular 与清透/常规都认）。 |
| 灵动岛地形纹理 · Island Topo | 灵动岛地形线条/玻璃/流光主题 | 4.3-zh1 | 佚名 · 007over汉化 / Tieyingcai1汉化合集/dynamic | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| Dynamic Island 灵动岛 | 刘海处灵动岛风格状态胶囊 | 1.0-zh1 | Aoiw · 007over汉化 / Aoiw | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 灵动岛偏移 | 调节灵动岛的偏移位置与大小。 | 1.2 | 来了老弟 / a2058668308-oss alexis 源 | 静态扫描未见网络请求、删文件、剪贴板/通讯录/定位读取。 |
| IslandOffset 灵动岛偏移 | 下移/横移灵动岛 | 1.0-zh1 | amania · 007over汉化 / amania's tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 禁用灵动岛活动 🏝️ | 禁用灵动岛实时活动和展开弹窗，直到下次 Respring | 1.0.5-zh1 | ZYN · 007over汉化 / ZYN（NightVibes33）汉化 |  |

## 控制中心（4）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| CC Blur Restore 控制中心模糊恢复 | 关闭液态玻璃后恢复控制中心毛玻璃 | 1.3.2-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。注：仓库 LICENSE 为专有，脚本头注释自称 GPL-3.0，两者不一致。 |
| CCEnhancer 控制中心模块美化 | 调节控制中心模块透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 ControlX 功能基本相同，请只启用一个。 |
| CCSquircle 控制中心方圆角 | 减小控制中心模块圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.2 秒轮询应用。 |
| ControlX 控制中心模块调节 | 调节控制中心模块透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 CCEnhancer 功能基本相同，请只启用一个。 |

## 通知（3）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| NotiCenter 通知卡片美化 | 调节通知卡片透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 NotifyX、Velvet 同改通知外观，请只启用一个。 |
| NotifyX 通知横幅美化 | 调节通知横幅圆角与透明度 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 Velvet、NotiCenter 同改通知外观，请只启用一个（作者明确提示勿与 Velvet 同开）。 |
| Velvet 液态玻璃通知 | Velvet 风格通知美化 | 0.1-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 作者称未在 iOS 27 真机验证；非完整 Velvet 移植（无图标取色采样/分应用配置等）。勿与 NotifyX 同时启用。 |

## 多任务（4）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| MultiTaskX 多任务卡片美化 | 调节多任务卡片透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用；与 SwitcherPlus 功能基本相同，请只启用一个。 |
| SwitcherPlus 多任务切换器美化 | 调节多任务卡片圆角与透明度 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 MultiTaskX 功能基本相同，请只启用一个。 |
| 多任务卡片风格 · SwitcherStyle | 多任务切换器卡片样式与布局 | 1.3-zh1 | Alaaaya · 007over汉化 / Tieyingcai1汉化合集/alaa | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 悬浮窗口美化专业版 · MilkyWay Pro | MilkyWay 悬浮窗口多主题美化 | 1.2-zh1 | Alaaaya · 007over汉化 / Tieyingcai1汉化合集/alaa | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |

## 动画与手势（31）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| Bounce It! 图标弹跳 | 打开/关闭应用时图标弹跳 | 1.0.1-zh1 | Jake James · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。；lhhlzz JinSource 亦有中文版（1.0.1），已去重 |
| Motion 图标律动 | 主屏幕图标持续动画 | 1.0.0-zh1 | Johnny Corbett、Joel Einbinder · 007over汉化 / Motion | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 禁用今日视图 📅 | 阻止主屏幕第一页左滑进入今日视图 | 1.0.5-zh1 | ZYN · 007over汉化 / ZYN（NightVibes33）汉化 |  |
| 重力图标精简版 · Gravity Lite | 倾斜手机时桌面图标下落弹跳的重力效果 | 1.1-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (Discord) | Discord 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (Facebook) | Facebook 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (Instagram) | Instagram 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (Reddit) | Reddit 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (Spotify) | Spotify 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (Telegram) | Telegram 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (TikTok) | TikTok 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (WhatsApp) | WhatsApp 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (X) | X 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| 滚动动画 · Cask 3 (YouTube) | YouTube 120Hz 滚动过渡动画 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / Tieyingcai1汉化合集/duobar | 静态扫描未发现网络请求/删文件/剪贴板/通讯录/定位 |
| Tap to Lock 双击锁屏 | 双击主屏幕空白处锁屏 | 1.0.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |
| Cask 列表动画（App Store） | App Store 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Files 文件） | Files 文件 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Mail 邮件） | Mail 邮件 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Messages 信息） | Messages 信息 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Music 音乐） | Music 音乐 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Notes 备忘录） | Notes 备忘录 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Photos 照片） | Photos 照片 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（QQ） | QQ 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Safari） | Safari 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（Settings 设置） | Settings 设置 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Cask 列表动画（SpringBoard 主屏幕） | SpringBoard 主屏幕 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。原包说明仍写「注入该应用」，SpringBoard 版无 app 字段，照原文翻译。 |
| Cask 列表动画（WeChat 微信） | WeChat 微信 列表滚动动画（14 种样式） | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 动画样式已译中文，脚本双值兼容（英文旧值与中文新值都认）。 |
| Fluidity 动画调节 | 独立调整应用开关、回弹、文件夹、锁屏与多任务动画。 | 1.3-zh1 | RomashkaTea · 007over汉化 / langshiyunyi 大飞 | 名称与分类已译中文。script 内 URL 仅为上游署名注释，未见网络请求。GPL-3.0。 |
| SpringMotion 主屏幕动画速度 | 调节主屏幕动画速度 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 2 秒轮询应用。 |
| 双击锁屏（DoubleTapLock） | 主屏幕或锁屏空白处双击锁屏/息屏。 | 1.0.0-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| 动画速率调整 | 调整 SpringBoard 界面动画播放速度（50%–300%）。 | 1.1 | alexis / a2058668308-oss alexis 源 | 静态扫描未见网络请求、删文件、剪贴板/通讯录/定位读取。 |

## 应用增强（5）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| SafariPlus Safari 工具栏 | 隐藏/紧凑 Safari 工具栏 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。在 Safari 内运行，需在 jinsb 的 Apps 标签注入 Safari。 |
| 微信增强 | 微信步数修改、朋友圈转发与语音转发。 | 3.4.26-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 读取并修改微信数据（步数、朋友圈与语音转发）。分类已译中文。 |
| 微信增强 Lite | 微信防撤回、广告净化、头像/全局圆角与发送文字红色。 | 0.3-zh1 | boshao1996 · 007over汉化 / boshao1996 微信增强Lite | 读取微信界面/消息数据实现防撤回与净化（功能预期）；未见网络外传。分类已译中文。作者注明类名多为候选、防撤回待核。 |
| 微信消息防撤回 | 拦截微信撤回，保留对方已撤回的消息。 | 1.0-zh1 | cpdd18 · 007over汉化 / 纯情の助手） / a2058668308-oss alexis 源 | 读取微信消息数据以拦截撤回（防撤回功能预期）；未见网络外传。分类已译中文。 |
| 微信防撤回 | 保留微信被撤回消息并插入灰色系统提示。 | 1.1.0 | Jaxson / JaxsonWang | 读取微信消息数据以保留撤回消息（防撤回功能预期）；未见网络外传。 |

## 净化去广告（5）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| Spotify净化 | 隐藏 Spotify 推广并将广告静音。 | 1.1-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |
| YouTube净化 | 去除 YouTube 广告并净化播放界面。 | 1.8-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |
| 七猫净化 | 去除七猫小说广告并净化阅读界面。 | 1.2-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |
| 抖音净化 | 抖音去广告并净化界面，含倍速、后台播放、复制直链与防撤回等开关。 | 3.3-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 含复制直链/评论复制功能（按功能预期写入剪贴板）。分类已译中文。 |
| 番茄净化 | 去除番茄小说开屏、阅读页、弹窗等广告并隐藏赚钱入口。 | 1.5-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |

## 外观与界面（10）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| No Home Bar 隐藏小白条 | 隐藏底部小白条（含锁屏） | 1.1.0-zh1 | Jond_ie · 007over汉化 / jond-ie | 无网络请求/删文件/剪贴板/通讯录访问。 |
| Snowfall 主屏幕飘雪 | 主屏幕飘雪效果 | 1.1-zh1 | Aoiw · 007over汉化 / Aoiw | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| VideoWallpaper 视频壁纸 | 锁屏与主屏幕视频壁纸 | 1.0-zh1 | amania · 007over汉化 / amania's tweaks | ⚠️ 审计：默认从 GitHub raw 地址加载远程视频（可在设置中改地址）；未发现删文件/剪贴板/通讯录访问。 |
| RetroOS 复古系统风格 | 复古风格圆角与图标阴影 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 2 秒轮询应用；「图标光泽」设置脚本可能未完全实现，以真机为准。 |
| NoGlassBorder 去液态玻璃黑边 | 去除液态玻璃控件黑边 | 1.0-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Liquid Glass 调节（Glasser） | 调节 Liquid Glass 材质的模糊、透明度与调暗，并可隐藏程序坞背景。 | 1.0 | Mr-P0tat00 / Glasser） / a2058668308-oss alexis 源 | ⚠️ script 会写入材质覆盖文件并删除其自有覆盖目录（removeItemAtPath/writeToFile），属功能预期；未见网络请求或隐私数据读取。 |
| SettingsX 设置列表美化 | 调节设置列表圆角与分隔线 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。在「设置」内运行，需在 jinsb 的 Apps 标签注入「设置」。 |
| KeyFlow 键盘外观 | 调节键盘按键透明度与圆角 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 键盘视图在 SpringBoard 注入下可能不可见，未验证前请勿依赖。 |
| VolumeX 音量 HUD 美化 | 调节音量 HUD 大小与透明度 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。依赖系统音量 HUD 私有视图类。 |
| Ersatz 全局文本替换 | 按规则全局替换界面文本 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 全局 hook UILabel/UITextField/UITextView 的 setText:/setPlaceholder:，规则过宽会误替换并影响性能，请写具体规则。默认规则 Apple => Pear 为示例，可自行修改。 |

## 系统工具（15）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 安静状态栏（QuietStatus） | 关闭状态栏返回胶囊与低电量提醒弹窗。 | 1.0.0-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| CameraClick 相机控制按键 | 相机控制按键多击自定义动作 | 1.0-zh1 | elixss · 007over汉化 / elixss | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| AboutCustomizer 关于页面美化 | 美化关于本机页面并可点按隐藏序列号 | 1.2-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 在「设置」App 内 hook UIWindow sendEvent: 监听点按，并每 0.4 秒轮询查找表格；序列号仅视觉隐藏。需在 jinsb 的 Apps 标签注入「设置」。 |
| SettingsPlus 隐藏设置行 | 隐藏指定设置行 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。在「设置」内运行，需在 jinsb 的 Apps 标签注入「设置」。汉化版已补中文标题匹配（原版仅匹配英文标题，中文系统不生效）。 |
| App-Infos 应用信息 | 上滑图标查看 App 信息卡片 | 0.2.1-zh1 | mattisklein · 007over汉化 / mattisklein · JinSB | ⚠️ 审计：用户点按复制时写入剪贴板（UIPasteboard，功能本身）；可打开 App Store 链接（openURL）；未发现网络请求/删文件/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| AppData 应用数据 | 长按或上滑图标查看应用信息、清缓存、改角标 | 1.1.1-zh1 | Jond_ie · 007over汉化 / jond-ie | ⚠️ 用户确认后删除目标应用 Library/Caches 与 tmp 下文件（清缓存）；点复制时写入剪贴板。无网络请求。菜单/弹窗已汉化。 |
| Edge Launcher 边缘启动器 | 边缘快捷启动器 | 2.0-zh1 | Echtar · 007over汉化 / EdgeLauncher Source | ⚠️ 审计：可打开其他 App 与快捷指令 URL（shortcuts://，功能本身）；边缘滑动模式需全屏监听触摸，作者提示更耗电；未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| AppData 应用数据 | 长按应用图标弹出面板，管理角标/数据/权限/卸载与容器 | 1.2.7-zh1 | ZYN · 007over汉化 / ZYN（NightVibes33）汉化 | AppData 可清除应用数据，属其正常功能 |
| Edge Launcher 边缘启动器 | 屏幕边缘把手快速启动应用 | 1.1.1-zh1 | Jond_ie · 007over汉化 / jond-ie | side 选项汉化为左侧/右侧，脚本 right() 双值兼容旧 Right。分组标题程序坞/最近使用已汉化。无网络请求。 |
| 隐藏序列号（关于本机） | 在关于本机中隐藏序列号及 Wi-Fi、蓝牙、IMEI 等标识。 | 1.0-zh1 | ichitaso · 007over汉化 / HideSerialNumber） / a2058668308-oss alexis 源 | 读取并隐藏设备标识显示（序列号、IMEI 等），未见网络外传。分类已译中文。 |
| Metal HUD 显示 | 为 Metal 渲染的应用自动开启系统性能 HUD。 | 1.0 | alexis / a2058668308-oss alexis 源 | 静态扫描未见网络请求、删文件、剪贴板/通讯录/定位读取。 |
| ExtDisplay 外接显示 | 外接屏幕显示自定义窗口 | 0.7-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。外接窗口大字标签已译为「ExtDisplay 外接显示」；开启后会锁定横屏方向（原功能）。 |
| 示例插件（Hello） | 示例插件，加载时在日志中记录一行。 | 1.0.1-zh1 | Yan · 007over汉化 / 959612 Yan | 名称、分类与设置项已译中文。示例插件，仅写日志。 |
| PullOver Pro 侧拉悬浮 | 侧拉第二个应用悬浮在当前应用上方 | 1.1.2-zh1 | c1d3r · 007over汉化 / jond-ie | only:"bar" 已保留（非 Duo 专用）。style 选项汉化为最近应用/收藏应用，脚本双值兼容旧 Favorites；收藏默认值 Messages, Safari 为应用名匹配，未改。悬浮提示已汉化。无网络请求。；x-dr 合集 亦有中文版（1.0.8.1），已去重 |
| Triggr Lite 按键动作 | 自定义实体按键单击/双击/长按动作 | 1.0.6-zh1 | Jond_ie · 007over汉化 / jond-ie | ⚠️ 动作含退出当前应用、关闭后台应用、接听/挂断电话、打开用户填写的链接，均由用户按键触发；无网络请求、无通讯录访问。42 个动作选项已汉化，脚本 ACTION_ZH 映射新中文值且旧英文值仍可识别（双值兼容）；「无」与旧 None 均表示不设置。；lhhlzz JinSource 亦有中文版（1.0.6），已去重 || 微信常用功能 | 微信密友隐藏、消息防撤回与发现页净化。 | 1.3 | 神话 | 试验版，作者注明需真机验证；读取微信消息数据，未见网络请求。 |
| WCRefine Lite | WCRefine 轻量版：微信防撤回、朋友圈/小程序/视频号去广告、头像圆角。 | 0.2.3 | 君临 | 读取微信消息数据，未见网络请求。 |
| DYYY Lite (抖音) | 抖音去广告、屏蔽更新与青少年模式弹窗、自动播放等。 | 3.0.2-lite.1 | huami1314 | DYYY 精简移植（MIT）；未见网络请求。 |
| 微信去广告 (WeChat Ad Blocker) | 微信公众号、朋友圈、视频号与开屏广告拦截。 | 1.1.8 | abox.plus | FuckWeChatAdBlocker 移植；含绕过越狱/Hook 检测选项，未见数据外传。 |
| 微信 iPad 登录+Duo120帧 | 微信 iPad 模式扫码登录伪装。 | 3.1 | YY | ⚠️ 设备伪装有封号风险，作者已注明；需未登录状态注入。 |
| 微信消息防撤回（带提示） | 微信消息防撤回，保留原文并插入本地提示。 | 2.4 | YY | 原作 cpdd18/纯情の助手；作者称 2.3 已真机验证提示成功。 |
| 灵动岛通知 · Notisland | 通知显示在灵动岛上，展开看标题内容，点按打开。 | 1.0-zh1 | YangJiiii · 007over汉化 | 读取通知内容显示（功能预期），未见网络请求。 |
| 图标名称淡化 · LabelFade | 淡化或隐藏主屏幕图标下方的名称。 | 1.0-zh1 | 34306 · 007over汉化 | jinsb 内置源插件，未见网络请求。 |
| 隐藏页面圆点 · NoPageDots | 隐藏主屏幕底部的页面指示圆点。 | 1.0-zh1 | 34306 · 007over汉化 | jinsb 内置源插件，未见网络请求。 |
