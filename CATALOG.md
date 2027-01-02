# jinsb 中文插件合集目录

> 2027-01-01 展示改造（方案 C）：合集源 section 改为功能分类带数字前缀（01 状态栏与灵动岛 … 11 趣味娱乐，应用增强分 Cask/微信/其他）；名称统一「中文功能名 · 英文原名」；简介加 ★推荐 / ⚠️实验性 / ⚠️注意 标记，同类标注「N 选 1，勿同时启用」，真重复标注「与 X 功能相同，二选一」，重复保留不删。作者子源已于 2027-01-01 移除（合集功能分类+单源足够）。以后同步按此规则生成。

> 2027-01-01 补汉化：50 个插件补齐中文名/简介/设置项（Cyanide 13、jangcuber 9、Jamie 7、John Herry 3、Cask 3 系列 5、ting 3、Aiden 3 等），汉化修订版号递增（-zh1/-zh2）。

共 790 个插件，按分类排列（与 jinsb 里添加源后看到的分类一致）。版本规则：汉化/改过的包为「原版号-zh1」，原样收录的中文原包保持原版本号。⚠️ 为审计风险标记，安装前请看备注。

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
| 隐藏小组件名称（HideWidgetLabels） | 只去掉主屏幕小组件底部的名称，不影响控制中心和 App 图标。无设置，启用就生效，关闭即恢复。 | 1.0.4-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| 隐藏新应用蓝点（HideNewAppDots） | 隐藏新安装与最近更新应用旁的蓝点。 | 1.0.0-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| AppLibraryPlus App 资源库增强 | 调节 App 资源库背景与搜索框 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用样式。 |
| GhostIcons 图标幽灵化 | 半透明图标并可隐藏标签/阴影 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。与 CleanLabels 隐藏标签功能重叠。 |
| GridMaster 主屏幕图标缩放 | 缩放主屏幕图标 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。仅缩放，无间距调节。 |
| Badge Hider 隐藏/玻璃角标 | 隐藏主屏幕图标角标，或改成玻璃/紫色/蓝色/黑色角标样式（默认开玻璃角标；样式全关则隐藏） | 1.2-zh1 | Afnas · 007over汉化 / Afnas Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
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
| LockIcon 锁屏锁图标 | 移动、缩放、变色或隐藏锁屏 Face ID 锁图标，或在灵动岛内换样式，附带 LatchKey 十一种动画设计 | 1.3-zh1 | cla33ic · 007over汉化 / cla33ic | 审计：未发现网络请求/删文件/剪贴板/通讯录访问；脚本中 URL 为注释与 CoreAnimation 命名空间。设计素材源自 LatchKey。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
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
| 2nd Plus 状态栏日期农历 | 状态栏时钟下日期农历、网速（第三行可单选上传/下载）与 GlobalRefresh PiP 标记 | 1.3.0-zh1 | charlesqin7 · 007over汉化 / charlesqin7's jinsb Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| Battery26 iOS 26 电池样式 | 状态栏电池换成 iOS 26 胶囊样式 | 2.1-zh1 | Hann · 007over汉化 / Hann Tweaks | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| BatteryLab 电池百分比开关 | 开关状态栏电池百分比 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。每 1.5 秒轮询应用。 |
| BatteryPill 悬浮电池胶囊 | 悬浮显示电量百分比 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。创建高层级悬浮窗口（不拦截触摸），每 2 秒刷新电量。 |
| BatteryTint 电池染色 | 给状态栏电池染色 | 1.0-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| CarrierText 自定义运营商 | 状态栏运营商改自定义文字 | 1.2-zh1 | Shef · 007over汉化 / Shef Source | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| DuoBar 双卡胶囊（优化版：VPNIndicator 联动变绿） | 状态栏胶囊显示电量、双卡信号与网络类型。 | 1.2.4-zh1 | Lober26 · 007over汉化 / 非官方修改版 / x-dr 合集 | 分类已译中文。读取电量/信号状态显示，未见网络请求或隐私数据读取。 |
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
| iOS 18 控制中心 · iOS 18 Control Center | 关闭液态玻璃后恢复深色半透明控制中心磁贴，可调磁贴圆角，拖动滑杆时圆角保持（原 CC Blur Restore） | 1.6.5-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。注：仓库 LICENSE 为专有，脚本头注释自称 GPL-3.0，两者不一致。 |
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
| Motion 图标律动 | 主屏幕图标持续动画 | 1.0.1-zh1 | Johnny Corbett、Joel Einbinder、Ashwin Narayanan（jinsb 移植）· 007over汉化 / Motion | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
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
| 微信增强 | 微信步数修改、朋友圈转发与语音转发。 | 3.4.31-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 读取并修改微信数据（步数、朋友圈与语音转发）。分类已译中文。 |
| 微信增强 Lite | 微信防撤回、广告净化、头像/全局圆角与发送文字红色。 | 0.3-zh1 | boshao1996 · 007over汉化 / boshao1996 微信增强Lite | 读取微信界面/消息数据实现防撤回与净化（功能预期）；未见网络外传。分类已译中文。作者注明类名多为候选、防撤回待核。 |
| 微信消息防撤回 | 拦截微信撤回，保留对方已撤回的消息。 | 1.0-zh1 | cpdd18 · 007over汉化 / 纯情の助手） / a2058668308-oss alexis 源 | 读取微信消息数据以拦截撤回（防撤回功能预期）；未见网络外传。分类已译中文。 |
| 微信防撤回 | 保留微信被撤回消息并插入灰色系统提示。 | 1.1.0 | Jaxson / JaxsonWang | 读取微信消息数据以保留撤回消息（防撤回功能预期）；未见网络外传。 |

## 净化去广告（5）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| Spotify净化 | 隐藏 Spotify 推广并将广告静音。 | 1.1-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |
| YouTube净化 | 去除 YouTube 广告并净化播放界面。 | 1.8-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |
| 七猫净化 | 去除七猫小说广告并净化阅读界面。 | 1.5.11-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |
| 抖音净化 | 抖音去广告并净化界面，含倍速、后台播放、复制直链与防撤回等开关。 | 3.3-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 含复制直链/评论复制功能（按功能预期写入剪贴板）。分类已译中文。 |
| 番茄净化 | 去除番茄小说开屏、阅读页、弹窗等广告并隐藏赚钱入口。 | 1.6-zh1 | JQ · 007over汉化 / jqjunqi JQ源 | ⚠️ script 为混淆代码，静态扫描未见明文网络 URL、剪贴板读取、通讯录或定位调用，但混淆使实际行为无法完全核实。 分类已译中文。 |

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

## 系统工具（14）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 安静状态栏（QuietStatus） | 关闭状态栏返回胶囊与低电量提醒弹窗。 | 1.0.0-zh1 | Yan · 007over汉化 / 959612 Yan | 名称与分类已译中文。静态扫描未见风险调用。 |
| CameraClick 相机控制按键 | 相机控制按键多击自定义动作 | 1.0-zh1 | elixss · 007over汉化 / elixss | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| AboutCustomizer 关于页面美化 | 美化关于本机页面并可点按隐藏序列号 | 1.2-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。⚠️ 在「设置」App 内 hook UIWindow sendEvent: 监听点按，并每 0.4 秒轮询查找表格；序列号仅视觉隐藏。需在 jinsb 的 Apps 标签注入「设置」。 |
| SettingsPlus 隐藏设置行 | 隐藏指定设置行 | 1.0-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性；iOS 27 私有类名/selector 可能随版本变化，请逐个启用测试，出问题先停用最近启用的。在「设置」内运行，需在 jinsb 的 Apps 标签注入「设置」。汉化版已补中文标题匹配（原版仅匹配英文标题，中文系统不生效）。 |
| App-Infos 应用信息 | 上滑图标查看 App 信息卡片 | 0.2.1-zh1 | mattisklein · 007over汉化 / mattisklein · JinSB | ⚠️ 审计：用户点按复制时写入剪贴板（UIPasteboard，功能本身）；可打开 App Store 链接（openURL）；未发现网络请求/删文件/通讯录访问。 choice 选项已译中文，脚本双值兼容（中文新值与原旧值都认）。 |
| AppData 应用数据 | 长按或上滑图标查看应用信息、清缓存、改角标 | 1.1.1-zh1 | Jond_ie · 007over汉化 / jond-ie | ⚠️ 用户确认后删除目标应用 Library/Caches 与 tmp 下文件（清缓存）；点复制时写入剪贴板。无网络请求。菜单/弹窗已汉化。 |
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
| 微信消息防撤回（带提示） | 微信消息防撤回，保留原文并插入本地提示；2.9 修自己撤回后重新编辑需退聊天问题（基于 2.7）。 | 2.9 | YY | 原作 cpdd18/纯情の助手，基础版 alexis；作者称 2.3 已真机验证提示成功。读取微信消息数据（防撤回功能预期）；未见网络外传。 |
| 灵动岛通知 · Notisland | 通知显示在灵动岛上，展开看标题内容，点按打开。 | 1.0-zh1 | YangJiiii · 007over汉化 | 读取通知内容显示（功能预期），未见网络请求。 |
| 图标名称淡化 · LabelFade | 淡化或隐藏主屏幕图标下方的名称。 | 1.0-zh1 | 34306 · 007over汉化 | jinsb 内置源插件，未见网络请求。 |
| 隐藏页面圆点 · NoPageDots | 隐藏主屏幕底部的页面指示圆点。 | 1.0-zh1 | 34306 · 007over汉化 | jinsb 内置源插件，未见网络请求。 |

## 2027-01-01 扩源新增（212）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 屏蔽测试版更新弹窗 · NoBetaBanner | 屏蔽 iOS 测试版弹出的“有新 iOS 更新可用”提示。 | 1.4-zh1 | gohu · 007over汉化 / slashgohu/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| DYYY Lite 精简版 | 抖音增强精简版（jinsb JS 版）：只保留去水印、最高画质、去广告三个最轻的功能。2.6 修双击：2.5 的双击钩子被方法存在性检查误判跳过了（方法名、类名没错，继承来的方法查不到），2.6 改成直接注册；想下载哪条就双击那条，无水印原始地址复制到剪贴板，画面上还会弹一行“无水印地址已复制”提示，2 秒消失，打开浏览器粘贴地址就能下载没水印的原片。注意：按钮在 jinsb JS 里接不上点按回调，所以用双击代替；双击完照常点赞，想下… | 2.6 | DYYY Lite 精简版（移植自 huami1314/DYYY 3.0.0） / dijia-ios/jinsb-source | 涉及剪贴板。 |
| Facebook 增强精简版 · Facebook Plus Lite | 匿名看快拍且不自动跳下一条，去除动态、Reels、快拍与视频广告，隐藏商店、Messenger 卡片和不用标签页。 | 1.1-zh1 | 34306、Facebook Plus by S. SHAJON · 007over汉化 / jayed5/jinsb-tweaks-repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 飘雪壁纸 · Snow | 在主屏幕图标后方的壁纸上飘落雪花。 | 1.0-zh1 | 34306 · 007over汉化 / m3trika/tweaks-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 推荐页去广告 · TikTok Lite | 去除 TikTok 推荐信息流中的广告。 | 1.0-zh1 | 34306 · 007over汉化 / jayed5/jinsb-tweaks-repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| WeChat Lite | 微信增强精简版（jinsb JS 版）：液态玻璃 Duo 样式、大标题导航栏、Duo 样式搜索；消息防撤回是实验功能，默认关，8.0.81 里有没有这个方法还没确认。未在真机验证。 | 1.0 | WeChat Lite（钩点来自开源 WCDuoStyle / DKWechatHelper） / dijia-ios/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| X 去广告 · X Lite | 移除 X 时间线、搜索和回复中的推广帖子。 | 1.0-zh1 | 34306、NeoFreeBird · 007over汉化 / jayed5/jinsb-tweaks-repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| YouTube 精简版 · YouTube Lite | 去除视频前与视频内、动态流和搜索中的广告，并支持后台播放。 | 1.0-zh1 | 34306、YouTube-X by PoomSmart and YouMod by Tonwalter888 · 007over汉化 / jayed5/jinsb-tweaks-repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（支付宝） | 支付宝列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（高德地图） | 高德地图列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（App Store） | App Store列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（百度） | 百度列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（哔哩哔哩） | 哔哩哔哩列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（抖音） | 抖音列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（京东） | 京东列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（邮件） | 邮件列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（美团） | 美团列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（信息） | 信息列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（音乐） | 音乐列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（网易云音乐） | 网易云音乐列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（备忘录） | 备忘录列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（拼多多） | 拼多多列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（QQ） | QQ列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（QQ音乐） | QQ音乐列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（Safari） | Safari列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（快捷指令） | 快捷指令列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（淘宝） | 淘宝列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（Telegram） | Telegram列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（微信） | 微信列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（微博） | 微博列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（闲鱼） | 闲鱼列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（小红书） | 小红书列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（YouTube） | YouTube列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Cask 3（知乎） | 知乎列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。 | 1.0.6 | Ryan Nair、kyuuriq197 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Global120Hz | 把 SpringBoard 的帧率请求钉到 120Hz（桌面/锁屏/控制中心等系统界面）。改不了其他 App 内部的帧率上限。 | 1.0 | Muse / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 去粘贴弹窗 NoPaste | 去掉 App 粘贴时弹的「允许粘贴」提示，自动允许。跑在 SpringBoard，一份管全部 App，不用逐个注入。测试版，未真机验证；jinsb 须保持后台，划掉失效。 | 1.0.0 | 0xkuj（原版 NoPasteAlerts16）/ jinsb 移植 / linfu7427-hue/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 动漫时钟锁屏 · AniTime | 在 iOS 27.0–27.2.x 锁屏上用 AniTime 动漫少女数字精灵覆盖原系统时间，保留日期。 | 1.0.10-zh1 | AniTime 1.0.3 (Havoc) · port for jinsb、urzex-cool · 007over汉化 / urzex-cool/AniTime-Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 图标主题 · NeonBoard for jinsb | 选择主屏幕图标主题、导入自定义 IconBundles PNG 并调节 Dock 色调，为适配 iOS 27.0.1 的实验性移植。 | 0.1.1-zh1 | ArtikusHG、Nnnnnnn274 · 007over汉化 / Nnnnnnn274/velvet3-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 后台电量显示 · Vaon for jinsb | 在 App 切换器中显示 iPhone 和配件电量，带充电环和上次电量记录，实验性移植，面向 iOS 27.0.1。 | 0.1.1-zh1 | atar13, SingleKeycap、Nnnnnnn274 · 007over汉化 / Nnnnnnn274/velvet3-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 通知美化 · Velvet 3 for jinsb | 自定义通知的颜色、圆角、边框、发光与强调条纹，是适配 iOS 27.0.1 的实验性移植。 | 0.1.1-zh1 | NoisyFlake, belubruh123、Nnnnnnn274 · 007over汉化 / Nnnnnnn274/velvet3-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 应用数据查看 · AppData | 长按主屏幕图标选择 AppData，即可查看应用的 Bundle ID、版本、角标及容器路径，并可复制 ID 或清理缓存与临时文件。 | 1.1-zh2 | blueskycrb (port of Fouad Raheb's AppData) · 007over汉化 / blueskycrb/jinsb-source-appdata | ⚠️ 含删文件/清缓存功能；涉及剪贴板。 |
| 应用数据查看（应用内） · AppData (in-app) | 在目标应用右侧边缘添加 AD 按钮，点击查看 Bundle ID、版本及容器路径，并可复制 ID 或清理缓存与临时文件夹。 | 1.1-zh2 | blueskycrb (AppData by Fouad Raheb) · 007over汉化 / blueskycrb/jinsb-source-appdata | ⚠️ 含删文件/清缓存功能；涉及剪贴板。 |
| 手势动作绑定 · BS Activador | 类似经典 Activator，为按键、主屏幕手势、状态栏和事件分配动作，基于 Jond_ie 的 Triggr Lite，GPL-3.0。 | 1.4.3-zh1 | BS, Jond_ie · 007over汉化 / bernardojsm89/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 应用数据面板 · AppData Panel | 在图标上上滑打开面板，可查看版本与大小、清缓存和数据、关闭应用，并打开设置与文件夹。 | 1.0.0-zh1 | BS, Jond_ie · 007over汉化 / bernardojsm89/jinsb-tweaks | ⚠️ 含删文件/清缓存功能；涉及剪贴板。 |
| 快捷指令静默 · Atajos en silencio | 快捷指令自动化触发时隐藏「正在运行…」提示，自动化照常执行。 | 1.0.0-zh1 | BS · 007over汉化 / bernardojsm89/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 一键关闭全部应用 · Cerrar todo | 在多任务界面向下拖动任意卡片即可关闭全部应用。 | 1.0.1-zh1 | BS · 007over汉化 / bernardojsm89/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 自动滚动 · Scroll automático | 全系统悬浮小按钮，点一下页面自动向下滚动，再点停止，设置里也能用，实验性，GPL-3.0。 | 2.3.0-zh1 | BS · 007over汉化 / bernardojsm89/jinsb-tweaks | 涉及剪贴板。 |
| 视频壁纸 · Video Wallpaper | 将视频设为壁纸，可显示在主屏幕图标后、锁屏上，或两者同时。 | 1.4-zh1 | butterflycrusader · 007over汉化 / butterflycrusader/jinsb-video-wallpaper | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 电池详情 · BVN • Chi tiết pin | 三击状态栏右上角查看电池信息，高级参数取决于 iOS 提供的数据。 | 1.0.1-zh1 | BVN · 007over汉化 / BVN | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Spotify 歌词增强 | 从 QQ 音乐、网易云、酷狗、LRCLIB 匹配同步歌词，显示在锁屏、控制中心的播放信息或通知里。支持多语言翻译、简繁转换，以及粤语（粤拼）、闽南语（台罗）发音。 | 0.0.5 | ByteValley / ByteValley/jinsb-repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| iOS 18 风格控制中心 · CC18 — iOS 18 Control Center (Glassmorphic) | 将 iOS 26/27 控制中心还原为 iOS 18 的磨砂模块、圆形开关与胶囊滑块外观。 | 2.0.0-zh1 | Crux · 007over汉化 / rAze-ux/jinsb-cc18 | 审计：未发现网络请求/删文件/剪贴板外传。 |
| App Switcher Grid | Tác giả: Cyanide (ported to jinsb) — Chuyển App Switcher sang bố cục dạng lưới kiểu iPad. Có hiệu lực lần sau khi mở App Switcher. 🇬🇧 EN: Switches the App Switcher to the iPad-style grid layout. Takes effect the next tim… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Carrier Alias | Tác giả: Cyanide (ported to jinsb) — Đổi tên nhà mạng trên thanh trạng thái bằng bảng StatusBarImages của chính SpringBoard. Hỗ trợ 2 SIM / eSIM. 🇬🇧 EN: Renames your carrier text in the status bar using SpringBoard's own… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Disable App Library | Tác giả: Cyanide (ported to jinsb) — Xoá trang App Library ở cuối và chấm chỉ trang của nó khỏi màn hình chính. 🇬🇧 EN: Removes the trailing App Library page and its dot from the Home Screen. 🇨🇳 ZH: 从主屏幕移除末尾的 App Library … | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Disable Icon Fly-In | Tác giả: Cyanide (ported to jinsb) — Bỏ hiệu ứng nảy của icon màn hình chính sau khi mở khoá từ màn hình khoá. 🇬🇧 EN: Skips the Home Screen icon fly-in spring animation after unlocking from the Lock Screen. 🇨🇳 ZH: 从锁定屏幕解… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Dock Icon Count | Tác giả: Cyanide (ported to jinsb) — Đặt số icon tối đa trong Dock (dọc và ngang). 🇬🇧 EN: Sets the maximum number of icons allowed in the Dock (portrait and landscape). 🇨🇳 ZH: 设置 Dock 中的最大图标数（竖屏和横屏）。 | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Zero Wake & Backlight Fade | Tác giả: Cyanide (ported to jinsb) — Bỏ hiệu ứng mờ dần của đèn nền và tăng tốc animation đánh thức khi bật/tắt màn hình. 🇬🇧 EN: Removes the backlight fade and speeds up the wake animation when turning the screen on or o… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Hide Dock Background | Tác giả: Cyanide (ported to jinsb) — Xoá nền blur/kính sau Dock mà không ẩn icon. Hoạt động cho dock thường và dock nổi. 🇬🇧 EN: Removes the background blur/glass behind the Dock without hiding your Dock icons. Works on s… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Hide Home Bar | Tác giả: Cyanide (ported to jinsb) — Ẩn thanh home bar (thanh vuốt) trên màn hình khoá và trong app. 🇬🇧 EN: Ẩn thanh home bar (thanh vuốt) trên màn hình khoá và trong app. 🇨🇳 ZH: 隐藏锁定屏幕和应用内的 home bar。 | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Hide New App Dots | Tác giả: Cyanide (ported to jinsb) — Ẩn chấm xanh bên cạnh app mới cài hoặc vừa cập nhật. 🇬🇧 EN: Hides the blue dots next to newly installed or recently updated apps. 🇨🇳 ZH: 隐藏新安装或最近更新应用旁的蓝点。 | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Hide Page Dots | Tác giả: Cyanide (ported to jinsb) — Che các chấm chỉ trang màn hình chính nhưng vẫn giữ nút Tìm kiếm và vuốt nhanh trên thanh trang hoạt động. 🇬🇧 EN: Masks the Home Screen page dots while keeping the Search button and f… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Home Labels | Tác giả: Cyanide (ported to jinsb) — Bật/tắt nhãn app riêng biệt trên màn hình chính, trong Thư mục và trên Dock. 🇬🇧 EN: Show or hide app labels independently on the Home Screen, inside Folders, and on the Dock. 🇨🇳 ZH: 在… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Home Layout Extras | Tác giả: Cyanide (ported to jinsb) — Co giãn icon màn hình chính và Dock, thêm khoảng đệm dọc dùng cấu hình bố cục của SpringBoard. 🇬🇧 EN: Scales Home Screen and Dock icons and adds extra vertical padding using SpringBoa… | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Lock Screen Timeout | Tác giả: Cyanide (ported to jinsb) — Kéo dài thời gian chờ tối thiểu của màn hình khoá trước khi màn hình mờ đi hoặc tắt. Cần respring để áp dụng. 🇬🇧 EN: Extends the minimum Lock Screen idle time before the display dims … | 1.0.0 | Cyanide / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 微博去广告增强 | 微博框架层去广告净化（v2.0.0）：UINavigationItem 原生零闪现去超话与右上角红包、开屏窗口 0ms 秒隐、WBS3 全线程信息流去广告、无损视频贴片拦截、去除视频 Tab、默认最新微博。 | 2.0.6 | EPHS / JourneyZzzzzz/jinsb-xhs-noads | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 小红书去广告 | 屏蔽小红书开屏广告、首页/发现信息流广告、视频流与中插广告、搜索结果广告及评论区广告，各项支持独立开关。 | 1.0.2 | EPHS / JourneyZzzzzz/jinsb-xhs-noads | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 圆形图标 · RoundIcons | 把主屏幕上的 App 图标变成圆形。 | 1.1-zh1 | Tirzuu · 007over汉化 / Tirzuu/Roundlcons_Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 锁屏音乐卡片 · Acies | 全新锁屏媒体播放器，在独立卡片上显示封面、标题、艺人、进度与播放控制。 | 1.0-zh1 | Ginsu、jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 模拟时钟锁屏 · Analog | 在锁屏上用模拟表盘时钟替代数字时钟。 | 1.0-zh1 | Ginsu、jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 安卓导航栏 · AndroBar | 添加安卓风格悬浮导航栏，提供返回、主页和最近应用按钮并隐藏系统小白条。 | 1.0-zh1 | Ginsu、jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Dock 搜索栏 · DockSearch | 在 Dock 加入搜索栏，点按输入关键词或网址后回车即可搜索或打开，移植自 Ginsu 的 DockSearch。 | 1.0-zh1 | Ginsu、jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 锁屏时钟下移 · Dodo | 将锁屏时钟与日期移至左下角并自定义格式，隐藏原生锁屏元素，通知上移至时钟上方。 | 1.0-zh1 | Ginsu、jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 一键杀后台 · KillControl | 在应用切换器中下滑卡片一键杀掉全部应用（可选先确认），也可在锁屏时自动清理应用。 | 1.0-zh1 | Ginsu、jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 运营商文字 | 把状态栏运营商文字换成你自己写的字，设置里随时改。 | 1.2 | iosjs / iosjs520/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Wi-Fi 名字 | 把状态栏 Wi-Fi 图标换成你自己写的文字或符号，支持纯文字、emoji+文字、纯符号、带括号等格式。 | 3.1 | iosjs / iosjs520/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 多任务网格布局 · AppSwitcherGrid (script port) | 让多任务切换器使用 SpringBoard 的网格/卡组样式。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 弹窗自动关闭 · AutoAlerts (script port) | 在可调延时后自动关闭 SpringBoard 弹窗。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 面容自动解锁 · AutoUnlockX (script port) | 锁屏时 Face ID 识别成功后自动解锁进入主屏幕。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 电池变色 · BatteryBuddy (script port) | 让状态栏电池变色：充电时绿色、低电量时红色、其余白色。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 隐藏图标占位 · BlankIcons (script port) | 隐藏指定 Bundle ID 的应用图标，但保留其桌面网格位置。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 大文件夹重生 · BoldersReborn (script port) | 更大无边框文件夹：隐藏背景、零圆角、更宽展开视图、可调行列槽位和大标题。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 经典文件夹 · ClassicFolders 3 (script port) | 在文件夹图标后显示浅色圆角面板，并隐藏原生文件夹背景。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 双时区时钟 · DualClock (script port) | 在锁屏时钟下方显示一个小巧的第二时区胶囊。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 文字替换 · Ersatz (script port) | 按“旧文字=>新文字”规则替换 SpringBoard 标签和按钮标题中的文字。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 锁屏今日胶囊 · Events (script port) | 在锁屏日期下方显示今日信息胶囊。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 通知精确时间 · ExactTime (script port) | 通知标题显示精确到达时间，而非相对时间。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 大文件夹 · Exsto15 (script port) | 更宽敞的圆角文件夹，容纳 5×4 个应用图标。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 文件夹外观定制 · FolderController14 (script port) | 自定义文件夹圆角半径并可设置透明文件夹背景。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 文件夹增强 · FolderPlus (script port) | 文件夹图标多行显示（4 列），可选择隐藏文件夹标题。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 时钟光晕 · Glow (script port) | 为锁屏时钟添加柔和的彩色光晕。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 弹窗震动提醒 · HapticAlert (script port) | SpringBoard 弹出系统警告框时触发一次触感震动。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 清空后台 · KillBackground13 (script port) | 多任务切换器出现时自动移除全部应用卡片。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 锁屏日期变色 · LegiBilly14 (script port) | 自定义锁屏日期标签的颜色。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 小写标签 · Lower (script port) | 将主屏幕标签与按钮标题的文字显示为小写。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 动画加速 · Speedster (script port) | 缩放 SpringBoard 窗口的 Core Animation 时间倍率，1.0 为原速、2.0 为两倍速。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 多任务卡片染色 · SwitchShades (script port) | 为多任务切换器卡片添加半透明彩色覆层，色调由卡片哈希决定。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 角标变色 · TingeLite (script port) | 为主屏幕通知角标上色。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 后台电量胶囊 · Vaon (script port) | 在 App 切换器卡片上显示电池百分比胶囊。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 通知美化 · Velvet 2 (script port) | 美化通知横幅与通知中心样式，支持圆角背景、边框、外发光和文字颜色自定义。 | 1.0-zh1 | jbjfnb666 (script port of the Velvet 2 lite native tweak) · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 电池染色 · Vivy 2 (script port) | 将状态栏电池图标染成自选颜色。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 弹窗补取消键 · YourDismissedTY (script port) | 给没有取消按钮的弹窗（可选包括操作表）补上取消操作。 | 1.0-zh1 | jbjfnb666 · 007over汉化 / jbjfnb666/jinsb-ports | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 应用120帧 · JinsbPerf 120 | 在应用内锁定 120 fps、开启 ProMotion 并将温度状态报告为正常，关闭应用后失效。 | 1.0-zh1 | jinsb、ZDJDZDA · 007over汉化 / ZDJDZDA/ZDJDZDA.github.io | 审计：未发现网络请求/删文件/剪贴板外传。 |
| CameraClick | Tác giả: John Herry — Một, hai, ba lần bấm nút Camera Control mỗi lần chạy một hành động: Action Button, Đèn pin, Chế độ im lặng, Camera Control hoặc mở app theo bundle. 🇬🇧 EN: One, two or three presses of the Camera Con… | 1.3 | John Herry / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Dynamic Island Liquid Glass | Tác giả: John Herry — Xóa sạch nền đen, lớp kính, bóng đổ và mọi lớp phủ của Dynamic Island (kể cả khi quay màn hình); có tùy chọn ẩn hẳn Dynamic Island/viên thuốc. 🇬🇧 EN: Removes all black backgrounds, glass, shadows an… | 1.4 | John Herry / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| VivoStyle | Tác giả: John Herry — Nền màn hình khóa kiểu vivo OriginOS: nghiêng máy để chuyển ảnh (Flip Card) với hiệu ứng chuyển cảnh, hoặc video nền lặp. 🇬🇧 EN: vivo OriginOS-style Lock Screen wallpaper: tilt the phone to flip thr… | 1.2 | John Herry / minhdepzai11200-hash/John-Herry-Repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 无限 Dock · EndlessDock | Dock 可放入任意多应用，左右滑动切换（上游同版号内容更新）。 | 1.0-zh2 | jzmxl · 007over汉化 / jzmxl/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 抖音界面净化 | 按 DYYY 的类名复刻的界面净化 + 底部液态玻璃胶囊底栏。 | 2.3.2 | 聪明的乐邦 / evelynnsb/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| NetHUD+ 样式 | 给内置 NetHUD 网速加上下行单独颜色、左右/上下位置、字号、粗细、透明度和背景。需先开启内置 NetHUD。 | 1.1 | Leslie & Muse / Lesliecheung1144/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| iOS 15 风格控制中心 · ControlCenter27 | 在 iOS 27 上呈现 iOS 15 圆形瓷砖样式的控制中心，可去除模块标签并选择玻璃或无背景。 | 1.0.0-zh1 | Lober26 · port of ControlCenter27 (Ning) for jinsb · 007over汉化 / urzex-cool/Lober26-Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 细状态栏图标 · ThinBar | 让信号和 Wi-Fi 图标更细（0.2.0 改为粗细调节，移除电池项）。 | 0.2.0-zh1 | Vastrilliant · 007over汉化 / Vastrilliant/Thinbar | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 电量变色 · Battery Mood | 电池图标颜色随电量从绿色渐变为红色。 | 1.0-zh1 | lxreeeeeeeeenz · 007over汉化 / lxreeeeeeeeenz/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 时钟翻转 · Flip Time | 将时钟文字旋转 180 度倒着显示。 | 1.0-zh1 | lxreeeeeeeeenz · 007over汉化 / lxreeeeeeeeenz/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 状态栏元素隐藏 · Ghost Bar | 选择性隐藏状态栏中的单个元素。 | 1.0-zh1 | lxreeeeeeeeenz · 007over汉化 / lxreeeeeeeeenz/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 呼吸状态栏 · Pulse Clock | 让状态栏文字透明度呼吸脉动。 | 1.0-zh1 | lxreeeeeeeeenz · 007over汉化 / lxreeeeeeeeenz/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 彩虹状态栏 · Rainbow Bar | 状态栏所有元素以平滑的 HSB 色相循环变色。 | 1.0-zh1 | lxreeeeeeeeenz · 007over汉化 / lxreeeeeeeeenz/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 旧版控制中心 · LegacyCC | 关闭 Solarium 时呈现 iOS 18 风格的深色半透明控制中心。 | 1.7-zh1 | lxrenz、lxreeeeeeeeenz · 007over汉化 / lxreeeeeeeeenz/LegacyCC | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 灵动岛下移 · Island Offset | 竖屏时将已有的灵动岛移到刘海下方（实验性，需灵动岛处于活动状态）。 | 0.5.2-zh1 | m3trika · 007over汉化 / m3trika/tweaks-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 全圆形图标 · Round Icons | 让主屏幕、文件夹内和 Dock 中的 App 图标与文件夹变圆。 | 1.7.0-zh1 | m3trika · 007over汉化 / m3trika/tweaks-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 相机按键三击 · CameraClick | 为相机控制键设置单击、双击、三击三种动作，可选操作按钮、手电筒、静音或相机控制，锁屏与息屏均可用。 | 1.0.0-zh1 | elixss、martinn000 · 007over汉化 / martinn000/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 相机键手电筒 · CameraTorch | 按相机控制键立即开关原生手电筒，锁屏或解锁均可，无延迟无需先激活。 | 1.1.0-zh1 | elixss、martinn000 · 007over汉化 / martinn000/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 自由画中画 · FreePIP | 解除画中画窗口吸附限制，可任意拖动、双指缩放并长按锁定或解锁。 | 1.1.0-zh1 | Soh Satoh、martinn000 · 007over汉化 / martinn000/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 隐藏小白条 · NoHomeBar | 隐藏主屏幕、锁屏、App 内和后台切换器的小白条，同时保留上滑手势和原生安全区。 | 1.1.0-zh1 | martinn000 · 007over汉化 / martinn000/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 旋转锁定修复 · RotationLockFix | 修复 iOS 27.1 部分应用竖屏锁定失效，强制应用与主屏幕保持锁定方向。 | 1.0.0-zh1 | martinn000 · 007over汉化 / martinn000/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 隐藏小白条 · Hide Home Bar | 隐藏底部的 Home 指示条。 | 1.0.0-zh1 | MinePlayer16 (ported) · 007over汉化 / DjiN18/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Dock 背景淡化 · DockFade | 调节 Dock 背景强度，0 为完全透明、100 为保持原样。 | 1.0-zh1 | mingzi、mingzi88066 · 007over汉化 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 京东秒送骑士去广告 | 去除京东秒送骑士的开屏广告与 iMax 推送弹窗广告。移植自 roothide 版 com.apelin.dadastaffnoads。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 钉钉助手（去开屏 + 平板伪装） | 合并 NoSplashAd 的钉钉开屏拦截与 DingTalkPadSpoof 的 iPad 识别伪装。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 驾校一点通去广告 | 去除驾校一点通的开屏广告（含启动期、热启动与回前台）。合并了 DriveADBlock 与 NoSplashAd 中针对该 App 的规则。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 飞猪旅游去广告 | 拦截飞猪旅游的启动开屏广告、启动弹窗和首页广告弹层，不影响正常预订功能。移植自 com.apelin.fliggynostartupads。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 开屏去广告 · 携程旅行 | 携程旅行开屏广告拦截（NoSplashAd 拆分）。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 开屏去广告 · 中国移动广东 | 中国移动广东 App 开屏广告拦截（NoSplashAd 拆分）。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 开屏去广告 · Xlife | Xlife 开屏广告页出现后自动点“跳过”（NoSplashAd 拆分）。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 一起作业去广告 | 去除一起作业的开屏与首页广告。合并了 yiqizuoye-noads 与 NoSplashAd 中针对该 App 的规则。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 有道翻译官去广告 | 去除有道翻译官开屏广告（启动期与首屏广告判断）。移植自 com.mingzi88066.youdaonoads。 | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 隐藏角标 · NoBadges | 隐藏 App 图标、文件夹和 Dock 的角标，通知本身不受影响。 | 1.0-zh1 | mingzi、mingzi88066 · 007over汉化 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 微信滚动动画 · Cask 3 (WeChat) | 为微信添加 120Hz Core Animation 滚动过渡动画，共 9 种样式。 | 1.3-zh1 | Mr-P0tat00 · 007over汉化 / abs571/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Duo 展开动画 · Duo Unfold | 解锁时播放类似 iPhone Duo 的展开动画。 | 1.0.0-zh1 | baban-bomzh · 007over汉化 / baban-bomzh/my-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 一键关闭全部 · CloseAll | 在多任务切换器右上角添加关闭按钮一键关闭全部应用，下滑卡片锁定可保留不关。 | 1.1.6-zh1 | ETHN (nahtedetihw) · port for jinsb、urzex-cool · 007over汉化 / urzex-cool/AniTime-Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 控制中心主题 · Magma Evo for jinsb | 为控制中心模块、控件、连接开关和滑杆换主题色，实验性移植，面向 iOS 27.0.1。 | 0.1.0-zh1 | NoisyFlake、Nnnnnnn274 · 007over汉化 / Nnnnnnn274/velvet3-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Atria 程序坞设置 · Atria Dock (no editor) | 在此设置 Atria 程序坞的列数、图标大小、间距与边距，替代其易崩溃的编辑器。 | 1.2-zh1 | port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 电池变色反色版 · BatteryBuddy (inverted) | BatteryBuddy 反色版：电池明亮、表情灰色，可实时调节灰度与背景亮度，使用时请关闭原版。 | 0.3-zh1 | skylo、port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Dock 定制 · Dock | 全面定制 Dock 图标数量、列数、间距、位置与背景，替代多个 Dock 插件。 | 1.2-zh1 | port, glass part based on ClearDock by 34306 · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 动画速度调节 · Fluidity | 实时调节 SpringBoard 打开/关闭 App 的动画速度，1.00 为原版。 | 1.4-zh1 | ported from RomashkaTea · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 强制120Hz · Force120 | 将被限制的动画帧率请求提升至 ProMotion 120Hz。 | 1.0-zh1 | port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 图标圆角自定义 · IconRound | 自定义主屏幕图标圆角半径，0 为直角方形。 | 1.2-zh1 | port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Safari 120Hz 高刷 · Safari 120Hz | 在 Safari 内强制启用 ProMotion 120Hz 刷新率。 | 1.3-zh1 | port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| X 强制 120Hz · X 120Hz | 在 X（Twitter）内强制 ProMotion 120Hz，运行于 App 内而非 SpringBoard。 | 1.3-zh1 | port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| YouTube 强制120Hz · YouTube 120Hz | 在 YouTube 应用内强制开启 ProMotion 120Hz。 | 1.0-zh1 | port · 007over汉化 / stephendaddario/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| LeyTV 无限试看 · LeyTV Infinite Playback | 保持 LeyTV 播放试用状态常新，播放永不超时。 | 1.0-zh1 | smashz · 007over汉化 / smashz | ⚠️ 含删文件/清缓存功能。 |
| 桌面飘雪 · SnowTweak | 实验性 SpringBoard 飘雪效果，仅主屏幕，Alpha.11 修正了向右漂移的发射角度。 | 0.1.0-alpha.11-zh1 | SnowTweak Reborn · 007over汉化 / asuka1-1/snowtweak-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 主题引擎 · SnowBoard | SnowBoard 2.0.6 主题引擎移植版，从网页地址或主题 deb 读取图标、遮罩、程序坞等素材并应用到主屏幕。 | 2.0.6-zh1 | SparkDev · port for jinsb、urzex-cool · 007over汉化 / urzex-cool/AniTime-Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| DoubleTapLock 双击锁屏 | 双击主屏幕空白处或通知中心空白处锁屏；点图标、小组件、Dock、通知或编辑模式下不会触发。 | 1.0.3 | 田 / GZTY959/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| NetFont 网速字体 | 给内置 NetHUD 网速换字体：大小、粗细可调。需先打开内置 NetHUD。 | 1.1.1 | 田 / GZTY959/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Live2D 透明桌宠 | 将 anon.zip、soyo.zip 放在 jinsb/live2d。常驻模式请点主屏幕的选档按钮。预载另一位后，可选官方剧本或 41 篇自订 AI 语音短剧。 | 0.4.2-zh1 | ting · 007over汉化 / siesta9650/jinsb-source | ⚠️ 有网络请求（见简介功能）。 |
| MyGO!!!!! 充電動畫 | 接上電源時播放一次透明的 MyGO!!!!! 手寫標誌，拔掉電源即停止。原速 2.8 秒，可獨立啟用。讓 jinsb 留在背景，熄屏時可能延至亮屏才顯示。 | 1.0 | ting / siesta9650/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| MyGO!!!!! × Ave Mujica 像素時鐘 | 十位成員舉起像素數字牌。MyGO!!!!! 藍牌，Ave Mujica 紅牌。1 燈、2 愛音、3 樂奈、4 爽世、5 祥子、6 立希、7 睦、8 初華、9 海鈴、0 若麥。jinsb 需留在背景，時間才會更新。 | 1.1 | ting / siesta9650/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Snapchat 悬浮菜单 · Snap Menu | Snapchat 悬浮菜单，可阻止截屏与录屏通知。 | 1.0-zh1 | Toopa · 007over汉化 / AGENT-02/jinsb-toopa-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| YouTube 悬浮菜单 · YouTube Menu | 为 YouTube 添加应用内悬浮菜单，含去广告开关和 Telegram 链接。 | 1.0-zh1 | Toopa · 007over汉化 / AGENT-02/jinsb-toopa-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 图片数字时钟 · FlexClock for jinsb | 用动态图片数字替换锁屏时钟，支持自定义 PNG 素材包，实验性移植，面向 iOS 27.0.1。 | 0.1.0-zh1 | tr3tol、Nnnnnnn274 · 007over汉化 / Nnnnnnn274/velvet3-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| UG 漂浮标志 · UG Float | 真实 UG 标志在屏幕上左右漂浮移动。 | 0.5.0-zh1 | UG 404 · 007over汉化 / UG404x/ug-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| iOS 18 风格控制中心 · ControlCenter18 | 在 iOS 27.0–27.2.x 上呈现 iOS 18 风格控制中心，带毛玻璃模糊、扁平磁贴、圆形按钮及亮度音量胶囊，两页可翻页。 | 2.0.0-zh1 | urzex-cool · iOS 18 Control Center for jinsb · 007over汉化 / urzex-cool/AniTime-Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 上下分屏 · SplitScreen Duo | 按 bundle id 承载两个 App 上下分屏（不依赖 MilkyWay），拖动分隔条调大小、双击 50/50、长按菜单交换/替换/收起窗口。 | 2.0.0-zh1 | JinsbSplitScreen · port for jinsb、urzex-cool · 007over汉化 / urzex-cool/AniTime-Source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 按键边框动画 · Bezel Pop-Out Animation | 为实体按键添加 iOS 18 风格的边框弹出动画。 | 2.4.0-zh1 | vex · 007over汉化 / jayed5/jinsb-tweaks-repo | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 相机键重映射 · Camera Remap | 重映射 iPhone 16/17 的相机控制键，按下执行自选动作而非打开相机。 | 1.1-zh1 | xandergreer · 007over汉化 / xandergreer/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| DoubleTapLock 双击锁屏 | 双击主屏幕空白处锁屏，不用按侧边键。 | 1.0.3 | 小豆包 / q4583136-source/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 百度网盘去广告+虚拟定位 | 百度网盘去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 1.13 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Blued X 去广告+虚拟定位 | Blued X 去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 3.10 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 中国电信去广告+虚拟定位 | 中国电信去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 1.13 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 翻咔去广告+虚拟定位 | 翻咔去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 2.13 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 翻咔（新版）去广告+虚拟定位 | 翻咔（新版）去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 1.13 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 美图秀秀去广告+虚拟定位 | 美图秀秀去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 1.13 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 夸克网盘去广告+虚拟定位 | 夸克网盘去广告+虚拟定位最终版：开屏/信息流/插屏分开开关，停广告SDK并按类名隐藏自家广告，定位默认石家庄。 | 1.13 | 小m / wang-guang42/jinsb-adloc-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| DuoBar | 在状态栏中用圆弧显示电量，中央显示 Wi-Fi 信号或蜂窝网络类型。单卡显示一排信号点，双卡显示两排。请一次只启用一种样式。设计灵感来自 34306 的 DuoBar。 | 1.1.20 | F1Z / Xiemu129/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| HomeBar 手势条 | 仅在 App 内常驻显示底部手势条，尺寸和位置跟随系统。支持自动切换黑白、自定义颜色、渐变、流光和不透明度。 | 1.1.5 | F1Z / Xiemu129/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。作者已回退到 1.1.5（撤回 1.1.6/1.1.7）；已装 1.1.7 的不会自动降级，需手动重装。 |
| iPad 程序坞 | 在 iPhone 上开启 iPad 风格悬浮程序坞（含资源库、位置和左右图标数量控制） | 3.1 | F1Z / Xiemu129/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| iPhone 分屏 · Dynamic Stage | 为 iPhone 带来 iPad 台前调度式分屏，拖动底部手柄将当前应用缩至上半屏，下方选择另一应用并排运行。 | 1.0-zh1 | Yaryk007 · 007over汉化 / Yaryk007/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 插件管理面板 · Tweak Installer | 三击状态栏打开越狱风格插件设置面板，在主屏幕直接查看和管理已装插件开关。 | 1.1-zh1 | Yaryk007 · 007over汉化 / Yaryk007/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 状态栏染色 · StatusTint | 把 SpringBoard 状态栏染成你选的颜色。 | 1.0-zh1 | R71il · 007over汉化 / R71il/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 桌面小宠物 | 奶龙在主屏幕散步：会走、坐、跳、睡觉，只在主屏幕显示，切换 App 淡入淡出。 | 1.2 | 常熟阿诺 / liu1694959932/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Instagram Lite | 擋掉 Instagram 動態、Reels、限動與探索頁的廣告。 | 0.1.0 | Jamie / jamie950315/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Pad Dock | 在 iPhone 上使用 iPad 的浮動 Dock，主畫面和 App 內都能用。提早放手也會留住 Dock。 | 0.1.6 | Jamie / jamie950315/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 上滑启动第二应用 · SwipeLaunch | 在主屏幕图标上上滑打开第二个应用，编辑模式下点按图标进行选择。 | 0.8.2-zh1 | HLVM · 007over汉化 / HLVM04/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 音量 HUD 自定义 · SmartVolumeControl3 for jinsb | 自定义硬件音量 HUD，提供胶囊、仪表、轨道三种样式，可调玻璃效果、不透明度和消失时间。 | 0.1.0-zh1 | midkin、Nnnnnnn274 · 007over汉化 / Nnnnnnn274/velvet3-jinsb | 审计：未发现网络请求/删文件/剪贴板外传。 |
| WhatsApp 隐身在线 · Freeze Last Seen for WhatsApp | 阻止 WhatsApp 上报在线状态（早期测试版、非官方，使用有账号受限风险）。 | 0.1-zh1 | jinsbTweaks、yedhu-afk · 007over汉化 / yedhu-afk/noads-for-reddit | 审计：未发现网络请求/删文件/剪贴板外传。 |
| GlassSnap | MilkyWay 窗口吸附与 Liquid Glass 标题栏；等待类加载并验证方法后安装 hooks。 | 0.1.1 | Cue / wujiyan09/GlassSnap-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| iPad 风格 Dock · PadDock | 实验性：在 iPhone 上使用 iPad 风格的 Dock。 | 0.1-zh1 | gohu · 007over汉化 / slashgohu/jinsb-tweaks | 审计：未发现网络请求/删文件/剪贴板外传。 |
| SF符号动画 · AnimatedSFSymbol | 为主屏幕 SF Symbols 添加弹跳效果，未经真机验证。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 双击锁屏 · DoubleTapToLock | 双击屏幕锁定设备（未经真机验证）。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| KakaoTalk 隐藏设置精简版 · HideTalk Lite | 专用于 KakaoTalk 26.11.2，基于 HideTalk v2 提供 17 项界面与链接设置（未经真机验证）。 | 0.2.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 敲击锁屏 · KnockControl | 双击或三击锁定屏幕（不含点亮/解锁），未经真机验证。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 单手手势 · OneHandiOS | 从主屏幕右边缘向左滑动触发震动反馈，未经真机验证。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 全景壁纸翻页 · PanoramaPages | 主屏幕背景随页面切换移动，形成全景效果（未经真机验证）。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 密码点动画 · PinAnim | 为密码输入圆点添加动画效果（未经真机验证）。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| T9 拨号搜索 · T9Dialer | 电话键盘显示韩文首音并可搜索手动登记的收藏联系人，未经真机验证。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 通知光晕花开 · Bloom | 每条通知到达时，摄像头周围出现半透明气泡、展开花瓣或光晕。 | 2.1.1-zh1 | Aiden · 007over汉化 / Aiden | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 动态壁纸 · Drift | 为锁屏与主屏幕提供动态壁纸，包括循环视频、交互式 HTML 页面和带陀螺仪倾斜的视差场景；1.0.8 视频与其他音频混音。 | 1.0.8-zh1 | Aiden · 007over汉化 / Aiden | ⚠️ 含删文件/清缓存功能。 |
| Drift 锁屏过渡视频 · Drift Clips | 为 Drift 壁纸添加可选的一次性唤醒与锁屏过渡视频，叠加在实时循环之上播放；1.0.1 片段静音混音。 | 1.0.1-zh1 | Aiden · 007over汉化 / Aiden | ⚠️ 含删文件/清缓存功能。 |
| Discord 精简增强 · Sunbird Lite | 集成 Sunbird 的链接清理、嵌入修复和去触觉反馈，关闭原生客户端遥测，并带实验性静默输入。 | 1.2-zh1 | Unofficial、Sunbird (EUPL-1.2)、stackrainbow · 007over汉化 / stackrainbow/sunbird-lite | ⚠️ 有网络请求（见简介功能）；涉及剪贴板。 |
| 后台卡片圆角 · Aion (SpringBoard) | 调整 App 切换器卡片圆角的实验性视觉适配。 | 1.1-zh2 | rmorozovs15 · 007over汉化 / rmorozovs15/alpine-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Alpine 风格 · Alpine style (SpringBoard) | 在 SpringBoard 中请求 Apple TV 的操作样式（非原版 Alpine 插件）。 | 0.2.0-zh1 | rmorozovs15 · 007over汉化 / rmorozovs15/alpine-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 应用数据路径复制 · AppData (SpringBoard) | 在主屏幕添加快捷方式，用于复制应用数据容器路径（实验性）。 | 1.1-zh2 | rmorozovs15 · 007over汉化 / rmorozovs15/alpine-jinsb-source | 涉及剪贴板。 |
| FLEX 调试启动器 · FLEX Launcher and Explorer | 在 SpringBoard 中调用已加载的原生 FLEX，含只读视图检查，不加载 dylib 也不安装手势。 | 2.1.0-zh1 | rmorozovs15 · 007over汉化 / rmorozovs15/alpine-jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 锁屏秒数 · LSSeconds | 在锁屏与状态栏显示秒数，未经真机验证。 | 0.1.0-zh1 | jangcuber · 007over汉化 / jangcuber | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 微信防撤回（核心版） | 对方撤回后原消息保留。v1.1 排查版：默认只挂主入口 MessageRevokeMgr，备用入口 CMessageMgr 默认关且不安装，主入口无效再开。自己撤回在本地也会被拦，没有自制提示和高亮。微信关闭后需重新 Inject。 | 1.1 | after chunqing-ios anti-revoke hooks (MIT) / yvettekitchin6-afk/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 朋友圈原图 | 独立插件：朋友圈发图菜单“从相册选择（原图）”、相册“原图”勾选框；图片跳过客户端压缩。视频由微信服务器压缩，不支持。 | 2.2 | QQ127 / QQ127/jinsb-my-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 微信助手 | 微信（com.tencent.xin）的 jinsb 注入插件：液态玻璃、语音自动转文字、快速搜索网络表情、快捷发送图片/表情。滑动返回已拆为独立插件「左滑返回」。 | 3.0 | QQ127 / QQ127/jinsb-my-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 左滑返回 | 独立插件：从屏幕右边缘向左滑、左边缘向右滑都能返回上一页（直接 pop）。朋友圈右边缘带透明窄条，避免被微信自己的手势抢走。 | 1.3 | QQ127 / QQ127/jinsb-my-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Instagram 去广告 · NoAds for Instagram | 从 Instagram 信息流中移除赞助帖子，保留推荐帖子（测试版、非官方）。 | 0.1-zh1 | NoAds、yedhu-afk · 007over汉化 / yedhu-afk/noads-for-reddit | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Reddit 去广告 · NoAds for Reddit | 折叠 Reddit 信息流中的广告（实验性、非官方）。 | 0.3-zh1 | NoAds for Reddit、yedhu-afk · 007over汉化 / yedhu-afk/noads-for-reddit | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Spotify 去广告 · NoAds for Spotify | 实验性：过滤 Spotify 部分广告域名，可选前台静音已识别广告，部分广告仍会播放。 | 0.1-zh1 | jinsbTweaks、yedhu-afk · 007over汉化 / yedhu-afk/noads-for-reddit | ⚠️ 有网络请求（见简介功能）。 |
| 屏幕像素猫 · ScreenCat | 在主屏幕显示五只像素猫，需手动启用其中一只；支持预设、玩耍模式与恶作剧模式。 | 1.5.0-zh1 | ScreenCat · 007over汉化 / hmoodqisii/ScreenCat | 审计：未发现网络请求/删文件/剪贴板外传。 |
| 全系统文字替换 · Ersatz | 全系统替换任意文字，标签、文本以及应用和文件夹名称都会显示为替换后的内容。 | 1.0-zh1 | Skitty, ported for jinsb、ezvxxx · 007over汉化 / ezvxxx/jinsb_source | 审计：未发现网络请求/删文件/剪贴板外传。 |

## 2027-01-01 同步新增（7）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 真灵动岛 · 禁止事件 | 隐藏灵动岛系统状态胶囊（录屏/定位/热点/蓝牙/面容/麦克风/充电/AirPods） | 1.0 | mingzi88066 / mingzi88066/jinsb-source | 审计：未发现网络请求/删文件/剪贴板外传。 |
| Charge 充电动画 | 插充电器时全屏电量动画（Liquid/Ring/Pulse），自动淡出 | 0.1.0 | Jamie / jamie950315/jinsb-tweaks | 繁体中文原包。审计：未发现网络请求/删文件/剪贴板外传。 |
| Chroma 彩色边缘 | 屏幕边缘与底部指示条流彩色渐层，可自订配色/宽度/柔光 | 0.1.0 | Jamie / jamie950315/jinsb-tweaks | 繁体中文原包。审计：未发现网络请求/删文件/剪贴板外传。 |
| Edgy 通知流光 | 通知时沿屏幕圆角跑出 App 主题色流光 | 0.1.0 | Jamie / jamie950315/jinsb-tweaks | 繁体中文原包。审计：未发现网络请求/删文件/剪贴板外传。 |
| Goose 大鹅 | 几只大鹅在主屏幕与 App 上闲晃、叫 HONK、留泥脚印，不挡触控 | 0.1.0 | Jamie / jamie950315/jinsb-tweaks | 繁体中文原包。审计：未发现网络请求/删文件/剪贴板外传。 |
| Gravity 图标重力 | 主屏幕两指双击图标掉落堆叠、随倾斜滚动，再双击飞回 | 0.1.0 | Jamie / jamie950315/jinsb-tweaks | 繁体中文原包。审计：未发现网络请求/删文件/剪贴板外传。 |
| 微信语音转发 | 微信长按语音消息转发给好友/群，对方收到可播放语音；2.0 起 jinsb 2.4 驻留模式下自动退回旧引擎，需 jinsb 保持打开 | 2.0 | QQ127 / QQ127/jinsb-my-source | 读取微信语音消息数据（转发功能预期）；未见网络外传。 |
| 嫩芽小石头 · Sproutling | 主屏幕上长着嫩芽的小石头宠物：会走、会爬、会小睡，可抓起扔出；可加载自己的 Shimeji 包 | 0.2-zh1 | Skylo · 007over汉化 / minhdepzai11200-hash/John-Herry-Repo | ⚠️ 自定义宠物地址填了才会向该 https 地址请求文件；未见剪贴板/通讯录/定位/删文件。灵感来自 pixelomer 的 Shijima，未使用其代码与角色。 |

## 2027-01-01 同步新增

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 应用多开容器 · CraneLite | 每应用多个本地数据容器，长按图标新建/切换/重置/删除（多开多账号） | 1.0.13-zh1 | ZYN · 007over汉化 / NightVibes33 | ⚠️ 会移动/删除应用数据容器与 App 群组，切换前请备份；钥匙串不随容器隔离。面板已汉化。 |
| 图标主题引擎 · SnowBoard | 读取 SnowBoard/Anemone/WinterBoard 主题覆盖主屏幕图标 | 1.0-zh1 | Spark、Dennis D. Bednarz、John Herry · 007over汉化 / John-Herry-Repo | 审计：只读主题文件，无网络请求。需自备主题。 |
| 应用数据管理（中文版） · AppData | 长按图标管理面板：角标/清数据/重置权限/卸载/容器信息 | 1.2.7-zh1 | ZYN、ting · 007over汉化 / siesta9650 | ⚠️ 可清除应用数据与卸载应用，操作前确认。繁体转简体。 |
| 灵动岛通知（F1Z 版） · Notisland | 通知显示在灵动岛，展开看标题内容，点按打开 | 1.0.3-zh1 | F1Z · 007over汉化 / Xiemu129 | 与 YangJiiii 版同功能，请只启用一个。无网络请求。 |
| Badge Hider 隐藏/玻璃角标 | 更新至 1.1：隐藏或玻璃/紫/蓝/黑角标 | 1.1-zh1 | Afnas · 007over汉化 | 无网络请求。 |
| Spotify 歌词增强 | 更新至 0.0.6：多源同步歌词/翻译/发音 | 0.0.6 | ByteValley | ⚠️ 联网查歌词 API（QQ/网易云/酷狗/LRCLIB）与 Google 翻译。 |
| Badge Hider 隐藏/玻璃角标 | 更新至 1.2（上游改名 GlassBadge）：带数字玻璃角标或隐藏角标 | 1.2-zh1 | Afnas · 007over汉化 | 无网络请求。 |
| 微信增强 | 更新至 3.4.31，新增设置页入口开关 | 3.4.31-zh1 | JQ · 007over汉化 | ⚠️ 混淆代码，静态扫描未见明文网络 URL/剪贴板/通讯录/定位。 |
| 上下分屏 · SplitScreen Duo | 更新至 2.0.0：不再依赖 MilkyWay，按 bundle id 直接承载双 App，含 App 选择器与收起恢复 | 2.0.0-zh1 | JinsbSplitScreen、urzex-cool · 007over汉化 | 无网络请求。 |
| 微信语音转发 | 更新至 2.0（中文原包） | 2.0 | QQ127 | 读取微信语音数据（功能预期）；未见网络外传。 |

## 2027-01-01 巡查同步（新增 16、更新 7）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 灵动岛常显（纯黑）· Always Show Dynamic Island | 灵动岛位置常显纯黑色岛体 | 1.0.0-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。注入前先注销。 |
| 灵动岛自定义图片 · Dynamic Island Custom Photo | 灵动岛内常显自定义图片（URL 或路径） | 1.1.1-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | ⚠️ 填图片 URL 时用 dataWithContentsOfURL 联网下载该图片；未见外传/剪贴板/通讯录/定位/删文件。 |
| 灵动岛哆啦A梦图片 · Dynamic Island Doraemon | 灵动岛内常显哆啦A梦等角色图片 | 1.0.0-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。图片版权归各自权利人。 |
| 灵动岛火影忍者图片 · Dynamic Island Naruto | 灵动岛内常显火影忍者图片 | 1.0.1-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。图片版权归各自权利人，出处见插件说明。 |
| 灵动岛海贼王图片 · Dynamic Island One Piece | 灵动岛内常显海贼王图片 | 1.0.0-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。图片版权归各自权利人。 |
| 静音截屏 · Captura silenciosa | 截屏不发出快门声 | 1.0.0-zh1 | BS · 007over汉化 / bernardojsm89 | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。GPL-3.0。 |
| 控制中心快速关闭 · BSQuickCC | 选完 Wi-Fi/蓝牙或长按自动关闭控制中心 | 1.0.0-zh1 | BS · 007over汉化 / bernardojsm89 | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。GPL-3.0。 |
| Dock 漂移动效 · Drift | Dock 运动与边缘淡出/缩小效果 | 0.1-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性。审计：未发现网络请求/删文件/剪贴板/通讯录访问。边缘效果选项已汉化（双值兼容）。 |
| Jade 风格控制中心 · Jade Control Center | Jade 风格控制中心界面 | 0.2-zh1 | Houdini27 · 007over汉化 / Houdini27 | 实验性。审计：未发现网络请求/删文件/剪贴板/通讯录访问。已修复上游脚本字面 \n 导致的语法错误并汉化界面文字。 |
| 角标文字化 · BadgeWords | 红色数字角标换成「3 封邮件」式文字 | 1.0-zh1 | jzmxl · 007over汉化 / jzmxl | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。内置量词已汉化，选项双值兼容。 |
| iOS 26 电池图标 · iOS 26 Battery | iOS 26 样式状态栏电池图标 | 1.0.1-zh1 | LSNguyen · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。经作者许可移植。 |
| iOS 16 风格控制中心 · ClassicCC16 | iOS 16 风格控制中心磁贴与深色模糊 | 1.0.2-zh1 | urzex-cool · 007over汉化 / urzex-cool | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 防拉群 | 被拉进微信群后自动退群 | 1.0.2 | QQ127 / QQ127 | ⚠️ 可选「清空该群聊天记录」默认关，开启会删该群记录；未见网络外传。中文原包。 |
| 防撤回提示 | 微信防撤回并插入居中提示 | 1.1.1 | QQ127 / QQ127 | 审计：未发现网络请求/剪贴板/通讯录访问。中文原包。同类防撤回共 5 个勿同时启用。 |
| 消息时间 | 微信每条消息头像旁显示发送时间 | 1.2.2 | QQ127 / QQ127 | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。中文原包。 |
| 设置 App 文字替换 · Ersatz (Settings) | 替换「设置」App 内任意文字 | 1.0-zh1 | Skitty、ezvxxx · 007over汉化 / ezvxxx | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。注入设置 App，关闭后失效。 |
| 微信消息防撤回（带提示） | 更新至 3.1 驻留版：关掉 jinsb 后仍防撤回 | 3.1 | YY | 中文原包。审计：未发现网络请求/剪贴板/通讯录访问。 |
| 手势动作绑定 · BS Activador | 更新至 1.5.3：新增摇一摇触发 | 1.5.3-zh1 | BS, Jond_ie · 007over汉化 | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。摇一摇分配动作时亮屏保持运动传感器，略费电。 |
| 歌词增强 · Spotify | 更新至 0.0.7-js.3：原歌词页显示增强歌词 | 0.0.7-js.3 | ByteValley | ⚠️ 联网查歌词 API 与翻译（功能预期）。中文原包。 |
| 微信增强 | 更新至 3.4.36 | 3.4.36-zh1 | JQ · 007over汉化 | ⚠️ 混淆代码，静态扫描未见明文网络 URL/剪贴板/通讯录/定位。 |
| 上下分屏 · SplitScreen Duo | 更新至 2.0.3：Duo 悬浮开关与快速选 App | 2.0.3-zh1 | JinsbSplitScreen、urzex-cool · 007over汉化 | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。界面文字已汉化。 |
| 手势条 · HomeBar | 更新至 1.1.8 | 1.1.8 | F1Z | 中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 灵动岛通知（F1Z 版） · Notisland | 更新至 1.0.6 | 1.0.6-zh1 | F1Z · 007over汉化 | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |

## 2027-01-01 巡查同步（新增 1、更新 10）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 通知毛玻璃 · Notification Frosted Blur | 关闭 Solarium 后锁屏通知恢复毛玻璃模糊 | 1.0.2-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。启用前先注销主屏幕再注入。Beta 测试 xFestival。 |
| 微信消息防撤回（带提示） | 更新至 3.3：自己撤回开 15 秒放行窗口、重新编辑可用 | 3.3 | YY | 中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 灵动岛图片出处 · Dynamic Island Credits | 更新至 1.0.2：新增测试人员与 LSNguyen 出处说明 | 1.0.2-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Duo 状态栏 | 更新至 1.1：模板图片引擎 | 1.1 | Leslie & Muse, after 34306/DuoBar | 中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Heure et Date 状态栏日期 | 更新至 1.1.2：上游新增 17 语言含简体中文，默认简体中文 | 1.1.2-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| Horloge 锁屏时钟 | 更新至 1.2.2：上游新增 17 语言含简体中文，默认简体中文 | 1.2.2-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| ColorBadge 彩色角标 | 更新至 1.3：可全角标统一一种颜色 | 1.3-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| BatteryBar 电池条 | 更新至 1.1.4 | 1.1.4-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| HideBar 隐藏横条 | 更新至 1.0.3 | 1.0.3-zh1 | Alaaaya · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Bold 图标主题 | 更新至 1.1.1：66 个 App 的 Bold 图标主题 | 1.1.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板访问。图标与商标归各自权利人。 |
| Tout Fermer 一键关闭全部应用 | 更新至 1.1.1：上游新增 17 语言含简体中文，默认简体中文 | 1.1.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | ⚠️ 一键关闭全部应用。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |

## 2027-01-01 19:28 巡查同步（新增 11、更新 9）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 灵动岛液态玻璃 · Dynamic Liquid Glass | 灵动岛独立玻璃层完全透明，可保留摄像头胶囊 | 1.2-zh1 | John Herry · 007over汉化 / John Herry | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。启用前先注销主屏幕；与同类灵动岛透明插件勿同时启用。 |
| 相机键菜单 · Camera Control | 轻触相机键开菜单、滑动选择、轻触两次运行 | 1.2-zh1 | John Herry · 007over汉化 / John Herry | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问；「记录详细日志」默认开，仅写本地日志。choice 选项已译中文，脚本双值兼容。同类相机键动作勿同时启用。 |
| Dock 图标跳动 · DockBounce | 程序坞 App 收到通知时图标跳动至打开为止 | 1.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 迷你横条 · MiniBar | 缩小底部 iOS 横条的长度与粗细 | 1.0.2-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。与 BatteryBar 同开看不到效果。 |
| 解锁转场特效 · CRT | 解锁时老电视/虹膜/布幕/百叶窗/噪声转场 | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 粒子飘落 · Flurry | 雪花/细雨/樱花/萤火虫/烟火粒子飘落 | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 动态壁纸 · Livewall | 主屏幕图标后方动态壁纸（极光/星空/黑客帝国/熔岩灯） | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容；与同类动态壁纸勿同时启用。 |
| 按 App 规则 · PerApp | 按 App 自动不锁定/锁竖屏/旋转/音量 | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 音量键切歌 · SkipButtons | 长按音量键切上/下一首 | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 点按锁屏 · TapLock | 主屏幕/锁屏空白处点两下或三下锁屏 | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 锁屏音乐波浪 · Waves | 锁屏底部按专辑封面配色的音乐波浪 | 0.1.0-zh1 | Jamie · 007over汉化 / jamie950315 | 新增（上游繁体中文，已转简体）。审计：未发现网络请求/删文件/剪贴板/通讯录访问；不分析音频。choice 选项已译中文，脚本双值兼容。 |
| Duo 状态栏 | 更新至 1.4 | 1.4 | Leslie & Muse, after 34306/DuoBar | 中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 嫩芽小石头 · Sproutling | 更新至 0.12：新增内置宠物（秘密特工/Rem/Cyn 等） | 0.12-zh1 | Skylo · 007over汉化 / John Herry | ⚠️ 自定义宠物地址填了才会向该 https 地址请求文件；未见剪贴板/通讯录/定位/删文件。choice 选项已译中文，脚本双值兼容。 |
| Heure et Date 状态栏日期 | 更新至 1.1.4 | 1.1.4-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| Horloge 锁屏时钟 | 更新至 1.2.4 | 1.2.4-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| ColorBadge 彩色角标 | 更新至 1.3.2 | 1.3.2-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| BatteryBar 电池条 | 更新至 1.1.6 | 1.1.6-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| HideBar 隐藏横条 | 更新至 1.0.5 | 1.0.5-zh1 | Alaaaya · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Bold 图标主题 | 更新至 1.1.3 | 1.1.3-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 审计：未发现网络请求/删文件/剪贴板访问。图标与商标归各自权利人。 |
| Tout Fermer 一键关闭全部应用 | 更新至 1.2.2：新增圆形垃圾桶按钮形状、左下/右下位置 | 1.2.2-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | ⚠️ 一键关闭全部应用。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |

## 2027-01-01 22:21 巡查同步（新增 3、更新 11；含此前本地已备未推送的新增 21、更新 12）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 退出收进灵动岛 · IslandExit | ⚠️实验性 · 未真机验证：App 退出回桌面时播放全屏框向灵动岛收缩消失的覆盖层动画，像收进灵动岛。改不了系统转场落点，这是覆盖层假动画；触发靠轮询前台 App，可能延迟或漏触发。注入 SpringBoard，设置里拨测试预览先看效果。日志搜 IslandExit。 | 1.0.0 | Muse 为阿杰制作 | 新增。⚠️实验性、作者自述未真机验证，覆盖层假动画。审计：未发现网络请求/删文件/剪贴板/通讯录访问。中文原包。 |
| 标签角标 · LabelBadge | 把图标角标换成图标下方一枚彩色标签，如「3 条消息」「1 通来电」。灵感来自 CozyBadges（NoisyFlake）。与隐藏/玻璃角标类插件勿同时启用。 | 1.0-zh1 | YV5B0 · 007over汉化 | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。与隐藏/玻璃角标类勿同时启用。 |
| 锁屏飘雪 · Snowfall | 锁屏与主屏幕飘雪，可调雪花形状、颜色、密度、速度、风向与大小。与桌面飘雪类插件勿同时启用。 | 1.0.0-zh1 | Aiden · 007over汉化 | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。与桌面飘雪类勿同时启用。 |
| 隐藏角标 · ★最优 隐藏/玻璃角标 · GlassBadge | ★最优推荐 · 隐藏主屏幕图标角标，或改成带数字的玻璃/紫色/蓝色/黑色角标样式。（同类「隐藏角标」4 选 1，勿同时启用） | 1.8-zh1 | Afnas · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 微信增强 Lite | 防撤回（聊天内红字时间提示，点击跳转）+全局头像圆角+去广告（朋友圈/小程序/视频号）默认开；头像下方时间默认关。 | 1.0 | boshao1996 | 更新（同版号 1.0 内容精简：移除拍一拍/通话确认、自动语音转文字、语音进度）。中文原包；读取微信界面/消息实现防撤回，未见网络外传。 |
| 控制中心快速关闭 · BSQuickCC | 在控制中心内长按即可关闭控制中心，带轻微振动。灵感来自 ichitaso 的 QuickCC，代码为新写。iOS 27 上「选完 Wi-Fi/蓝牙自动关闭」因 Apple 改名相关类已移除。GPL-3.0。 | 1.1.0-zh1 | BS · 007over汉化 | 更新：iOS 27 移除选完 Wi-Fi/蓝牙自动关闭，只保留长按关闭。GPL-3.0。 |
| 锁屏歌词 · LockLyrics | ⚠️实验性 · Beta：在锁屏上逐行同步显示当前歌曲歌词；作者称尚未在真机或真实音乐 App 上测试。可选从 lrclib.net 联网获取歌词（默认关）。 | 0.9.1-zh1 | cla33ic · 007over汉化 | 更新。⚠️实验性；可选联网 lrclib.net 获取歌词（默认关，打开后发送歌名/歌手/专辑/时长）。 |
| 透明桌宠 · Live2D | ⚠️注意 · 主屏幕 Live2D 桌宠（千早爱音/长崎爽世），模型从 GitHub 自动下载加载（联网），字幕可切换繁体中文/英文。可选官方剧本或自订剧本双人对话。 | 0.5.0-zh1 | ting · 007over汉化 | 更新。⚠️ 模型从 GitHub 自动下载（联网）；字幕繁体中文/英文。choice 选项已译中文，脚本双值兼容。 |
| 玻璃灵动岛 · GlassIsland | iOS 27.0–27.2.x 磨砂玻璃风格灵动岛：展开的岛带半透明模糊与细描边，通知横幅变成岛内顶部紧凑胶囊，岛与通知轮廓按 App 颜色发光约 3.5 秒。不建自己的窗口，只改现有岛与横幅视图，原生点按、滑动关闭、展开快速回复照常。 | 1.2.3-zh1 | urzex-cool · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 彩色边缘流光 · Chroma | 让屏幕边缘与底部小白条流动彩色渐变，支持自定义配色、宽度、内缩、柔光与独立速度，可设置锁屏是否显示、App 内/低电量模式停止流动。 | 0.1.3-zh1 | Jamie · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 桌面大鹅 · Goose | 让几只爱闹事的大鹅在主屏幕与 App 上闲逛，会歪头张望、偶尔暴冲、大叫 HONK、留下泥巴脚印，还会叼小纸条出来。完全不挡触控。可设置活动/休息节奏与进 App 后消失。 | 0.1.2-zh1 | Jamie · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 一键关闭全部应用 · CloseMultitâche | ⚠️注意 · 在应用切换器里放一个圆形玻璃垃圾桶按钮，一键关闭全部应用；正在播放音乐的应用、jinsb 与 Cyanide 始终保留。可填写不关闭的应用名单，按钮样式与位置可选。 | 1.7-zh1 | YV5B0 · 007over汉化 | 更新：新增不关闭应用名单。⚠️ 一键关闭全部应用。choice 选项已译中文，脚本双值兼容。 |
| 通知光晕花开 · Bloom | 每条通知到达时，摄像头周围出现半透明气泡、展开花瓣或光晕。 | 2.1.2-zh1 | Aiden · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词 0.22.0：液态玻璃保留原黑色灵动岛，隐藏系统黑色外框/阴影，让玻璃自身边框显示；透明度越大越透明。 | 0.22.0 | QQ127 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 免粘贴确认 · Sin Aviso de Pegar | ⚠️注意 · 主屏幕读取剪贴板时 iOS 会弹「允许粘贴」，本插件在弹窗出现前自动点「允许」，不再打断你；可配合任意剪贴板插件。自动放行粘贴确认，请知悉隐私影响。 | 1.0.0-zh1 | BS · 007over汉化 | 此前本地已备、本次一并推送。 |
| 锁屏歌词 · LockLyrics | ⚠️实验性 · Beta：在锁屏上逐行同步显示当前歌曲歌词；作者称尚未在真机或真实音乐 App 上测试。可选从 lrclib.net 联网获取歌词（默认关）。 | 0.9.1-zh1 | cla33ic · 007over汉化 | 此前本地已备、本次一并推送。 |
| 边缘流光 · Edge Glow | 通知、充电、低电量与切歌时，屏幕边缘流过一道光效。 | 1.0-zh1 | jxyytf · 007over汉化 | 此前本地已备、本次一并推送。 |
| 音量条美化 · Volume Bar | 自定义 iOS 音量条的颜色、形状与左右位置，仍可拖动调节。 | 1.0-zh1 | jxyytf · 007over汉化 | 此前本地已备、本次一并推送。 |
| Atria 主屏幕精简 | Atria 主屏幕定制的 jinsb 精简版：隐藏页点、隐藏图标标签、隐藏文件夹图标背景、图标缩放。移植自 Atria-iOS17-CN 的核心视图 hook。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 易视看去广告 | 拦截易视看（ESCanu）的开屏广告、弹窗广告与第三方广告 SDK 展示入口。移植自 escanu-noad。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 悬浮 iPad Dock | 在 iPhone 上启用 SpringBoard 自带的 iPad 式悬浮 Dock（含 App Library 按钮）。打开开关即启用，关闭开关还原原生 Dock；若有异常，注销（respring）必定恢复。移植自 Cyanide 的 floatingdock。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 文件夹图标网格 | 把主屏幕文件夹图标里的小图标网格改为 N×N，并可调节小图标尺寸、间距与展开文件夹大小。移植自 FolderGrid。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 通知自动允许 | 让 SpringBoard 把未决定/被拒绝的通知授权状态视为已允许，避免首次请求时的授权弹窗并正常显示横幅。移植自 NotificationAutoAllow-roothide 与 AllowNotification 的状态拦截部分。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 创维智慧云去广告 | 去除创维智慧云的开屏、Banner、插屏广告及广告落地页/电商跳转。移植自 Pear。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| PowerApp 简体中文化 | PowerApp 界面简体中文化并抑制首次启动欢迎弹窗。移植自 PowerAppZh。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 文本菜单精简 | 精简文本长按编辑菜单，只保留复制/粘贴/全选/翻译，去掉自动填充、格式、添加链接、共享、搜索网页等项。移植自 wb。需要安装 mingzi88066/jinsb 改造版 IPA（含 local() API）。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 网络请求日志 | ⚠️注意 · 记录目标 App 的 NSURLSession / NSURLConnection 请求 URL、方法、请求头与请求体到本地日志文件。移植自 WBNetLog。需要安装 mingzi88066/jinsb 改造版 IPA（含 appendFile 与 app 通配支持）。日志含敏感请求信息，请自行保管。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 威锋去广告 | 拦截威锋论坛客户端的开屏、插屏广告与广告代理页弹出。移植自 weifeng-noad。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| XXTouch 长按触发 | 长按电源键/操作按钮时通过 XXTouch 本地接口停止并启动指定 Lua 脚本，无需弹选择菜单。移植自 XXTouchLongPressTrigger。需要安装 mingzi88066/jinsb 改造版 IPA（含 httpPost / fileList / readFile）。 | 1.0 | mingzi88066 | 此前本地已备、本次一并推送。 |
| 玻璃灵动岛 · GlassIsland | iOS 27.0–27.2.x 磨砂玻璃风格灵动岛：展开的岛带半透明模糊与细描边，通知横幅变成岛内顶部紧凑胶囊，岛与通知轮廓按 App 颜色发光约 3.5 秒。不建自己的窗口，只改现有岛与横幅视图，原生点按、滑动关闭、展开快速回复照常。 | 1.2.3-zh1 | urzex-cool · 007over汉化 | 此前本地已备、本次一并推送。 |
| 隐藏底部横条 · 小豆包 | 隐藏底部横条（Home指示条），重启/注销后恢复。 | 1.0.0 | 小豆包 | 此前本地已备、本次一并推送。 |
| iPad 程序坞 · 小豆包 | iPad 浮动程序坞，开启后注销再注入生效。 | 1.0.1 | 小豆包 | 此前本地已备、本次一并推送。 |
| 2027 新年快乐 · Bonne année 2027 | 感谢使用我的插件！安装即享纸屑彩带雨，2027 新年快乐！ | 1.0-zh1 | YV5B0 · 007over汉化 | 此前本地已备、本次一并推送。 |
| iPad 程序坞 · iPad Dock | 在 iPhone 上用 iPad 的 Dock，带最近应用。Dock 里的 App 资源库已禁用（无法使用）。移植自 Cyanide-terminus。 | 1.8-zh1 | kolbicz、Banana；jinsb 移植 YV5B0 · 007over汉化 | 此前本地已备、本次一并推送。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词 0.22.0：液态玻璃保留原黑色灵动岛，隐藏系统黑色外框/阴影，让玻璃自身边框显示；透明度越大越透明。 | 0.22.0 | QQ127 | 此前本地已备、本次一并推送。 |
| 控制中心样式 · iOS 18 控制中心 · iOS 18 Control Center | 关闭 Solarium（液态玻璃）后恢复磨砂玻璃控制中心磁贴：深色奶白材质、仅亮度/音量滑杆周围发光、无边框，图标不变；可调磁贴圆角。（同类「控制中心样式」11 选 1，勿同时启用） | 1.7.11-zh1 | Adnan · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.6.5-zh1）。 |
| 歌词增强 · Spotify | 从 QQ 音乐、网易云、酷狗、LRCLIB 匹配同步歌词，显示在锁屏、控制中心的播放信息或通知里。支持多语言翻译、简繁转换，以及粤语（粤拼）、闽南语（台罗）发音。 | 0.0.7-js.9 | ByteValley | 此前本地已备、本次一并推送（远程原 0.0.7-js.3）。 |
| 相机键菜单 · Camera Control | 轻触相机控制键打开菜单，滑动浏览，轻触两次打开所选应用；可为轻触 1/2/3 次分别指定动作：打开菜单、手电筒、静音模式、打开相机、截屏、锁定设备或打开所选应用。（同类「相机键动作」勿同时启用） | 1.5-zh1 | John Herry · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.2-zh1）。 |
| Duo 状态栏 | DuoBar Ring 原版（Lober26）+ 原图标闪现修复版：iPhone Duo 同款状态栏圆环，可跟随灵动岛、锁定位置、显示电量百分比。（与 DuoBar 同类，勿同时启用） | 2.7 | Lober26 Community / Muse 修复 | 此前本地已备、本次一并推送（远程原 1.4）。 |
| 网速显示 · 样式 · NetHUD+ | 给内置 NetHUD 网速加上下行单独颜色、左右/上下位置、字号、粗细、透明度和背景。需先开启内置 NetHUD。（同类「网速 NetHUD」4 选 1，勿同时启用） | 1.2 | Leslie & Muse | 此前本地已备、本次一并推送（远程原 1.1）。 |
| 真灵动岛 · 禁止事件 | 把系统状态胶囊从灵动岛上隐藏：录屏、定位、热点、蓝牙、面容、麦克风、充电、AirPods。移植自 ZhenLingDongDao 的 LimeDisableEvents（通知上岛部分需要运行时新建类与手势回调，超出 jinsb 能力，未包含）。 | 1.0-zh1 | mingzi88066 · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.0）。 |
| 控制中心样式 · iOS 16 风格控制中心 · ClassicCC16 | iOS 16 风格控制中心（iOS 27.0–27.2.x）：模块磁贴与按钮变回圆角方形，去掉液态玻璃边框与高光，模块下加深色磨砂模糊。只改现有控制中心视图、不加覆盖窗口，不挡屏幕。（同类「控制中心样式」11 选 1，勿同时启用） | 1.0.4-zh1 | urzex-cool · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.0.2-zh1）。 |
| 双击锁屏 · DoubleTapLock | 双击主屏幕空白处锁屏，不用按侧边键。（同类「双击/敲击锁屏」6 选 1，勿同时启用） | 2.0.0 | 小豆包 | 此前本地已备、本次一并推送（远程原 1.0.3）。 |
| Dock 图标跳动 · DockBounce | 程序坞里的 App 收到通知时图标会跳动，直到你打开它（也可设定跳 5 次/10 次后停）；支持 iPad Dock（含最近应用）。 | 1.3-zh1 | YV5B0 · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.1-zh1）。 |
| 状态栏时钟 · 状态栏日期 · Heure et Date | 在状态栏时间下方显示中文日期，各 App 中大小保持一致，可替代 2nd 与 2nd Clock Fix。（同类「状态栏时钟日期」7 选 1，勿同时启用） | 1.1.5-zh1 | YV5B0 · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.1.4-zh1）。 |
| 锁屏时钟 · Horloge | 锁屏显示中文日期、时间和电量，灵感来自 Lunajin（Skylo）。（同类「锁屏时钟」16 选 1，勿同时启用） | 1.2.5-zh1 | YV5B0 · 007over汉化 | 此前本地已备、本次一并推送（远程原 1.2.4-zh1）。 |
| 程序坞布局 · iPad 风格 Dock · PadDock | ⚠️实验性 · 实验性：在 iPhone 上使用 iPad 风格的 Dock。（同类「Dock 布局扩容」14 选 1，勿同时启用） | 0.3-zh1 | gohu · 007over汉化 | 此前本地已备、本次一并推送（远程原 0.1-zh1）。 |

## 2027-01-01 22:51 巡查同步（新增 3、更新 8）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 状态栏自定义文字 · Zeppelin Reborn | 在时钟旁显示自定义文字或 emoji，状态栏渐变配色，信号格可换成爱心、星星或圆点；也可与时钟轮换显示日期/歌曲。 | 1.0-zh1 | jxyytf · 007over汉化 / jxyytf's Repo | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 悬浮聊天窗 · ChatHeads | 一个悬浮在所有 App 之上的应用气泡：点气泡打开悬浮窗列出全部 App，选中后以聊天头像式悬浮窗打开（四角圆角、拖角改大小、可横屏、可用键盘输入并自动避开键盘）。 | 1.8.7-zh1 | Trần Hữu Long · 007over汉化 / John Herry Repo | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问；悬浮窗托管目标 App 界面（功能本身）。设置项与悬浮窗内可见文字已译中文。 |
| 灵动岛歌词 · IslandLyrics（F1Z版） | 在灵动岛显示当前播放歌曲的专辑封面、当前歌词和波形图标。（与 QQ127 的「灵动岛歌词」同类，二选一，勿同时启用） | 0.2.0 | F1Z / Xiemu129 | 新增。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 退出收进灵动岛 · IslandExit | ⚠️实验性 · 实验版 1.0.7：退出 App 时全屏框等比收缩收进灵动岛（修拉成长条）。未真机验证，覆盖层假动画。 | 1.0.7 | Muse 为阿杰制作 | 更新。⚠️实验性、作者自述未真机验证。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 微信增强 Lite | 防撤回（聊天内红字时间提示，点击跳转）+全局头像圆角+去广告（朋友圈/小程序/视频号）默认开。 | 1.0 | boshao1996 | 更新（同版号 1.0 内容变化：移除头像下方时间选项）。中文原包；读取微信界面/消息实现防撤回，未见网络外传。 |
| 控制中心快速关闭 · BSQuickCC | 在控制中心展开的 Wi-Fi 列表里点选一个网络后，自动关闭控制中心，不用手动关（iOS 26/27）。GPL-3.0。 | 1.3.0-zh1 | BS · 007over汉化 | 更新：功能改为选完 Wi-Fi 自动关闭（原长按关闭已移除）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 锁屏歌词 · LockLyrics | ⚠️实验性 · Beta：在锁屏上逐行同步显示当前歌曲歌词；作者称尚未在真机或真实音乐 App 上测试。可选从 lrclib.net 联网获取歌词（默认关）。 | 0.9.2-zh1 | cla33ic · 007over汉化 | 更新。⚠️实验性；可选联网 lrclib.net 获取歌词（默认关，打开后发送歌名/歌手/专辑/时长）。 |
| 程序坞布局 · 侧边程序坞 · SideDock | 两种样式可选：(1) iPad 式悬浮任务栏（主屏幕与 App 内都能用，带最近应用与 App 资源库，可自动隐藏）；(2) iPhone Duo 式竖向侧边程序坞。位置左/右/底部可切换，竖向模式自动推移 App 网格。 | 2.1-zh1 | H250604 · 007over汉化 | 更新：新增 iPad 悬浮任务栏样式。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 玻璃灵动岛 · GlassIsland | iOS 27.0–27.2.x 磨砂玻璃风格灵动岛：展开的岛带半透明模糊与细描边，通知横幅变成岛内顶部紧凑胶囊，岛与通知轮廓按 App 颜色发光约 3.5 秒。 | 2.0.0-zh1 | urzex-cool · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 锁屏飘雪 · Snowfall | 锁屏与主屏幕分层飘雪，可调雪花形状、颜色、密度、速度、风向与大小。与桌面飘雪类插件勿同时启用。 | 1.1.0-zh1 | Aiden · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词 0.28.0：去掉高频 MediaRemote/歌曲/取色/外圈状态等调试日志，只保留启动、玻璃开关和异常。 | 0.28.0 | QQ127 | 更新。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |

## 2027-01-01 23:27 巡查同步（新增 3、更新 9）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 框选贴图 · Clippa | 框选一块屏幕区域，松手钉在屏幕上：拖动移动、双指捏合缩放、双击或点 × 关掉。点悬浮按钮开始框选。 | 1.0.0 | Muse / abs571/jinsb-source | 新增。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问；截屏只在内存中裁剪贴图，不保存相册不写文件。无 OCR/翻译/截屏历史。 |
| 滑动解锁 · Slide to Unlock | 经典滑动解锁：玻璃、原版外观或仅文字，文字与颜色可自定义。Face ID 与密码照常，上滑解锁照常。 | 1.0-zh1 | jxyytf · 007over汉化 / jxyytf's Repo | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 刘海灵动岛 · Cove | 为刘海屏 iPhone（X 至 14 标准版）打造的 OLED 灵动刘海：正在播放、实时计时、亮度与快捷控制、音量/系统提示、通知与刘海内自定义。 | 2.0.0-zh1 | Aiden · 007over汉化 / Aiden | 新增。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。仅刘海屏机型。 |
| 图标岛 · IconIsland | 合并版三模式：图标+文字（默认）、仅图标、仅文字；左图头像、右图消息图片/表情，点一下打开通知。 | 2.0.0 | Muse / abs571/jinsb-source | 更新：合并 Notisland 1.0.5 通知代码。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 退出收进灵动岛 · IslandExit | ⚠️实验性 · 系统原生版：退出/打开走系统自带灵动岛转场收进岛。 | 1.0.8 | Muse 为阿杰制作 | 更新。⚠️实验性、作者自述未真机验证。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 微信增强 Lite | 防撤回（聊天内红字时间提示，点击跳转）+全局头像圆角+去广告默认开；头像下方时间默认关。 | 1.0 | boshao1996 | 更新（同版号 1.0 内容变化）。中文原包；读取微信界面/消息实现防撤回，未见网络外传。 |
| 程序坞布局 · 侧边程序坞 · SideDock | iPad 悬浮任务栏 / iPhone Duo 竖向程序坞两种样式，位置左/右/底部可切换。 | 2.2-zh1 | H250604 · 007over汉化 | 更新：选 Duo 样式自动隐藏 iPad 选项、自动恢复 FloatingDock；更新后需注销主屏幕一次。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 玻璃灵动岛 · GlassIsland | 磨砂玻璃风格灵动岛，通知变岛内紧凑胶囊，轮廓按 App 颜色发光。 | 2.0.2-zh1 | urzex-cool · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 灵动岛歌词 · IslandLyrics（F1Z版） | 系统灵动岛显示实时歌词，优先系统上报、没有时联网查询网易云歌词。 | 0.4.3 | F1Z / Xiemu129 | 更新。中文原包。⚠️ 在线查询默认开，会向 music.163.com 发送歌名/歌手；可在设置关闭。未见删文件/剪贴板/通讯录访问。 |
| 锁屏飘雪 · Snowfall | 锁屏与主屏幕分层飘雪，程序坞与图标积雪，陀螺仪重力、摇一摇旋雪。 | 1.2.0-zh1 | Aiden · 007over汉化 | 更新：新增积雪与陀螺仪。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 锁屏时钟 · 字体 · Clockline | 八种原创液态玻璃表盘与十种 iPhone 字体，可调高度。 | 0.3.2-zh1 | skoobertsigma · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词 0.33.0：隐藏岛窗口后层全屏背景，尝试让液态玻璃采样外层壁纸/应用。 | 0.33.0 | QQ127 | 更新。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |

本轮上游新增但未收录 17 个（已记入 sources.json 的 excluded 标记及原因）：内购解锁 2 个（Armor/Matter Sandbox）、诊断/探针 8 个（lxr Diagnostic、LegacyCC Diagnostic、GlassSnap Stage Manager Probe、Soft Edge Probe ×3、网易云/QQ音乐歌词源探测版）、测试/示例 3 个（UG Test、我的第一个插件、我的测试插件）、Cask 3（设置）（作者自述 jinsb 暂无法注入设置 App、装了无效果）、Bezel Pop-Out 旧版备份（与已收录 2.4.0 重复）、SH-Reversed（二进制 .deb apptweak）、会员查询自动回复（特定门店业务、需令牌并向外部服务器发送手机号）。

## 2027-01-01 23:51 巡查同步（新增 1、更新 8）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 锁屏时钟 · 繁华日期 | 锁屏三行日期：大时钟（小时红色、带秒）、月/日 星期 农历 距离春节天数、城市 天气 气温 电池。 | 1.0.0-zh1 | Muse · 007over汉化 / abs571/jinsb-source | 新增。⚠️ 天气走 open-meteo：向 geocoding-api.open-meteo.com 发送填写的城市名（拼音/英文）查经纬度，再向 api.open-meteo.com 查天气；未见删文件/剪贴板/通讯录访问。对齐选项已译中文，脚本双值兼容。图标为合集补制 B 深空发光。同类「锁屏时钟」改为 17 选 1。 |
| 图标岛 · IconIsland | 合并版三模式：图标+文字（默认）、仅图标、仅文字；紧凑左图消息图片/表情、右图头像。新增背景风格：磨砂玻璃/纯色/渐变/自定义图片。 | 2.0.2 | Muse / abs571/jinsb-source | 更新。中文原包。⚠️ 自定义图片填 http(s) 链接时会联网加载该图片（本地路径不联网）；未见删文件/剪贴板/通讯录访问。 |
| 资源库毛玻璃 · App Library Frosted Blur | 关闭 Solarium 后 App 资源库搜索栏和分类卡片恢复深色磨砂半透明。 | 1.0.7-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 更新（上游改名 App Library iOS 18 UI）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 程序坞毛玻璃 · Dock Frosted Blur | 关闭 Solarium 后程序坞和主屏幕搜索胶囊恢复深色磨砂半透明；磨砂强度默认改为 15。 | 1.0.16-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 更新（上游改名 Dockbar iOS 18 UI）。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 程序坞布局 · 侧边程序坞 · SideDock | iPad 悬浮任务栏 / iPhone Duo 竖向程序坞两种样式，位置左/右/底部（原样）可切换，保留 iOS 27 液态玻璃、图标清晰。 | 2.3-zh1 | H250604 · 007over汉化 | 更新：设置项分组（iPad 专属/竖向通用）、多项默认值调整。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。更新后需注销主屏幕一次。 |
| 滑动解锁 · Slide to Unlock | 经典滑动解锁：玻璃、原版外观或仅文字，文字与颜色可自定义。Face ID 与密码照常，上滑解锁照常。 | 1.1-zh1 | jxyytf · 007over汉化 / jxyytf's Repo | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 状态栏自定义文字 · Zeppelin Reborn | 时钟旁自定义文字或 emoji，新增「不要文字、只上色」；状态栏渐变配色，信号格可换爱心/星星/圆点。 | 1.1-zh1 | jxyytf · 007over汉化 / jxyytf's Repo | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 灵动岛歌词 · IslandLyrics（F1Z版） | 系统灵动岛显示实时歌词，优先系统上报、没有时联网查询网易云歌词。 | 0.6.2 | F1Z / Xiemu129 | 更新。中文原包。⚠️ 在线查询默认开，会向 music.163.com 发送歌名/歌手；可在设置关闭。未见删文件/剪贴板/通讯录访问。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词 0.38.0：布局钩子内立即扫描系统歌词标签，透明度滑块说明改为 0=最不透明、100=完全透明，增加歌词抓取诊断。 | 0.38.0 | QQ127 | 更新。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |

## 2027-01-02 00:21 巡查同步（新增 3、更新 6）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 桌面书签零跳转 · NoJump | ⚠️实验性：拦截桌面书签（WebClip）点击，直接打开容器启动链接，跳过中转页；容器本身仍须启动。 | 1.0.1 | Muse 为阿杰制作 / linfu7427-hue/jinsb-source | 新增。中文原包。审计：仅按书签链接 openURL，未发现网络请求/删文件/剪贴板/通讯录访问。图标为合集补制 B 深空发光。 |
| 锁屏天气时钟 · WeatherLock | 锁屏上天气、时间、日期与电池并排显示，设置里实时预览，17 种语言（含简体中文）。 | 1.0-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 新增。⚠️ 天气走 open-meteo：向 geocoding-api.open-meteo.com 发送填写的城市名查经纬度，再向 api.open-meteo.com 查天气，每 30 分钟更新；不使用定位，未见删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。不要与 Lunajin 同时启用。图标为合集补制 B 深空发光。 |
| QQ音乐歌词源 · QQ Music Lyrics | 配合「灵动岛歌词」：注入 QQ 音乐，主动轮询当前歌曲、进度与歌词并发布给灵动岛歌词显示。 | 0.5.0 | QQ127 / QQ127/jinsb-my-source | 新增收录（此前 0.2 探测版只写日志未收录；0.5 已改为实际发布歌词）。中文原包，app=com.tencent.QQMusic，须同时使用灵动岛歌词 0.40+，单独启用无显示效果。审计：未发现网络请求/删文件/剪贴板/通讯录访问。图标为合集补制 B 深空发光。 |
| 锁屏时钟 · 繁华日期 | 锁屏三行日期（大时钟/农历春节倒计时/天气电池），2.0 新增状态栏两行时钟。 | 2.0.0-zh1 | Muse · 007over汉化 / abs571/jinsb-source | 更新：状态栏时钟格式/字号/字重可调，开启时须关掉内置 2nd。⚠️ 天气走 open-meteo 发送填写的城市名；未见删文件/剪贴板/通讯录访问。对齐选项已译中文，脚本双值兼容。 |
| 程序坞毛玻璃 · Dock Frosted Blur | 关闭 Solarium 后程序坞和主屏幕搜索胶囊恢复深色磨砂半透明，磨砂强度可调。 | 1.0.17-zh1 | Adnan · 007over汉化 / Adnan.120hz CC Fix | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 程序坞布局 · 侧边程序坞 · SideDock | iPad 悬浮任务栏 / iPhone Duo 竖向程序坞两种样式，位置左/右/底部（原样）可切换。 | 2.4-zh1 | H250604 · 007over汉化 / My jinsb Tweaks | 更新：新增竖向程序坞玻璃材质（标准/Duo 亮玻璃/透明）、App 资源库与多任务自动隐藏、圆角与图标间距调节。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。更新后需注销主屏幕一次。 |
| 标签角标 · LabelBadge | 图标角标换成下方彩色标签，或不带名称的彩色小横条。 | 1.1-zh1 | YV5B0 · 007over汉化 / YV5B0 Repo | 更新：新增彩条样式、隐藏所有名称、彩条大小与程序坞显示。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。与隐藏/玻璃角标类勿同时启用。 |
| 灵动岛歌词 · IslandLyrics（F1Z版） | 系统灵动岛显示实时歌词，优先系统上报、没有时联网查询网易云歌词。 | 0.6.7 | F1Z / Xiemu129 | 更新。中文原包。⚠️ 在线查询默认开，会向 music.163.com 发送歌名/歌手；可在设置关闭。未见删文件/剪贴板/通讯录访问。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词 0.42.0：歌曲开始先显示歌名，歌词行到来后替换为歌词。 | 0.42.0 | QQ127 / QQ127/jinsb-my-source | 更新。中文原包。QQ 音乐歌词需配合「QQ音乐歌词源」注入 QQ 音乐。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |

## 2027-01-02 00:51 巡查同步（更新 17）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 锁屏歌词 · LockLyrics | 锁屏逐行同步显示歌词 | 0.9.3-zh1 | cla33ic · 007over汉化 | 更新：0.9.2 已在 iPhone 16 / iOS 27.2.1 + Spotify 验证，0.9.3 发布前未经真机测试。⚠️实验性；可选联网 lrclib.net 获取歌词（默认关，打开后发送歌名/歌手/专辑/时长）。 |
| 透明桌宠 · Live2D | 主屏幕 Live2D 桌宠（千早爱音/长崎爽世） | 0.5.2-zh1 | ting · 007over汉化 | 更新：字幕新增日语。⚠️ 模型从 GitHub 自动下载（联网）；设置标题已译简体，选项值保留上游三语以免脚本判定失效。 |
| 充电动画 · MyGO!!!!! | 接上电源播放手写标志动画 | 1.1-zh1 | ting · 007over汉化 | 更新：改用系统电源事件，不再定时读取电池状态。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 灵动岛歌词 · IslandLyrics（F1Z版） | 系统灵动岛显示实时歌词 | 0.8.0 | F1Z / Xiemu129 | 更新。中文原包。⚠️ 在线查询默认开，会向 music.163.com 发送歌名/歌手；可在设置关闭。 |
| 2027 新年快乐 · Bonne année 2027 | 横幅与纸屑彩带雨 | 1.1-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| Dock 图标跳动 · DockBounce | 程序坞 App 收到通知时图标跳动 | 1.4-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| iPad 程序坞 · iPad Dock | iPhone 上用 iPad 的 Dock | 1.9-zh1 | kolbicz、Banana；jinsb 移植 YV5B0 · 007over汉化 | 更新：开启时资源库分组可能打不开，勿与 ArcDock、ClearDock 同开。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 标签角标 · LabelBadge | 角标换成图标下方彩色标签或彩条 | 1.2-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 迷你横条 · MiniBar | 缩小底部 iOS 横条 | 1.1-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 锁屏天气时钟 · WeatherLock | 锁屏天气、时间、日期与电池并排 | 1.1-zh1 | YV5B0 · 007over汉化 | 更新。⚠️ 天气走 open-meteo 发送填写的城市名；choice 选项已译中文，脚本双值兼容。勿与 Lunajin 同开。 |
| 状态栏时钟 · 状态栏日期 · Heure et Date | 状态栏时间下方显示日期（17 语言） | 1.2-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 锁屏时钟 · Horloge | 锁屏日期、时间与电量（17 语言） | 1.3-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 彩色角标 · ColorBadge | 角标按 App 颜色显示 | 1.4-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 电池条 · BatteryBar | 底部横条按电量填充 | 1.2-zh1 | YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。choice 选项已译中文，脚本双值兼容。 |
| 隐藏横条 · HideBar | 隐藏锁屏/主屏幕/App 内横条 | 1.1-zh1 | Alaaaya、YV5B0 · 007over汉化 | 更新。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |
| 一键关闭全部应用 · CloseMultitâche | 应用切换器一键关闭全部应用 | 1.8-zh1 | YV5B0 · 007over汉化 | 更新。⚠️ 一键关闭全部应用。choice 选项已译中文，脚本双值兼容。 |
| 灵动岛歌词 · Island Lyrics | 系统级灵动岛歌词，液态玻璃磨砂背板 | 0.46.0 | QQ127 / QQ127/jinsb-my-source | 更新：低透明度改用系统标准磨砂玻璃。中文原包。审计：未发现网络请求/删文件/剪贴板/通讯录访问。 |


## 2027-01-02 收录樂樂觀实用源（新增 3）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 侧边栏音乐播放器 · EdgeMusic | 侧边把手拉出音乐播放器，当前歌曲/封面/同步歌词 | 1.4.0 | 樂樂觀 / 樂樂觀 实用源 | 新增。中文原包。⚠️ 在线歌词与封面兜底默认开：向 QQ 音乐（c.y.qq.com/y.gtimg.cn）、网易云（music.163.com）、酷狗（lyrics.kugou.com）、lrclib 发送歌名/歌手查询，可在设置关闭；未见删文件/剪贴板/通讯录访问。图标为合集补制 B 深空发光。 |
| 侧边全能效率面板 · EdgeQuickPanel | 侧边把手快捷面板：滑块/开关/清后台/自定义入口，中英双语 | 1.5.0 | 樂樂觀 / 樂樂觀 实用源 | 新增。中文原包（设置中英双语）。审计：未发现网络请求/删文件/剪贴板/通讯录访问；清后台为面板动作。图标为合集补制 B 深空发光。 |
| 通知降噪与锁屏隐私盾 · NotifShield | 按关键词/App 静音营销通知，锁屏隐藏敏感通知预览 | 1.0.0 | 樂樂觀 / 樂樂觀 实用源 | 新增。中文原包。审计：纯本地，未发现网络请求/删文件/剪贴板/通讯录访问。图标为合集补制 B 深空发光。 |

## 2027-01-02 源大全核对（新增 27、更新 9）

| 插件 | 功能 | 版本 | 原作者/来源 | 备注 |
|---|---|---|---|---|
| 电池变色 · ColorBattery | 状态栏电池按电量变绿/橙/红 | 1.0-zh1 | YV5B0 · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位，仅 hook 电池视图改填充色 |
| 隐藏 Widgy 小组件名 · HideWidgy | 只隐藏 Widgy 小组件下方名称 | 1.0-zh1 | YV5B0 · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位，仅隐藏 Widgy 小组件标签 |
| 应用多开容器加强版 · CraneLite+ | 应用多开容器：PIN 锁、改名、默认容器、快速切换与备份恢复 | 1.1.2-zh1 | Alaaaya · 007over汉化 | 新增。无联网/剪贴板/通讯录/定位；功能本身会移动/删除应用容器数据与备份（删容器、重置、恢复覆盖），PIN 以加盐哈希存本地 pins.json，切换时终止目标应用进程 |
| 锁屏网页触摸 · LockHTML Touch | 把锁屏触摸转发给 LockHTML Reborn 网页（依赖该插件） | 1.0-zh1 | xandergreer · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位，仅把锁屏触摸转发给 LockHTML 网页，密码/通知/按钮不转发 |
| 背景模糊调节 · BlurTune | 调节多任务与控制中心背景模糊，可保持前台应用活跃 | 0.1.29-zh1 | 8DCool · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位，仅调切换器与控制中心背景遮罩；保持活跃会增加耗电 |
| 横幅掉落动画 · BannerDrop | 通知横幅掉落弹跳入场动画 | 1.0.0-zh1 | nexium · 007over汉化 | 新增。纯动画 hook，无联网/删文件/剪贴板/通讯录/定位 |
| 控制中心 HUD · ControlCenterHUD | 控制中心可拖动 HUD 按钮加注销按钮，声音图片可自选 | 1.3.0-zh1 | nexium · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；只读扫描 DCIM/Downloads/iCloud Drive 媒体文件供自选声音图片，含立即注销按钮（exitAndRelaunch） |
| 彩色小白条 · HomeBar | 常驻彩色小白条，颜色渐变流光可调 | 1.1.1-zh1 | nexium · 007over汉化 | 新增。纯悬浮窗口绘制，无联网/删文件/剪贴板/通讯录/定位 |
| 通知弹出动画 · NotifyPop | 通知卡片缩放旋转弹入动画 | 1.0.0-zh1 | nexium · 007over汉化 | 新增。纯动画 hook，无联网/删文件/剪贴板/通讯录/定位 |
| 多任务吸入关闭动画 · SuckClose | 多任务卡片旋转吸入式关闭动画 | 1.0.3-zh1 | nexium · 007over汉化 | 新增。纯关闭动画 hook，无联网/删文件/剪贴板/通讯录/定位 |
| 多任务卡片弹出动画 · SwitcherPop | 多任务卡片弹性弹出动画 | 1.0.2-zh1 | nexium · 007over汉化 | 新增。纯动画 hook，无联网/删文件/剪贴板/通讯录/定位 |
| 主屏幕季节粒子 · Drift | 主屏幕季节粒子飘落，可在图标上堆积 | 0.1.11-zh1 | Strezzy · 007over汉化 | 新增。无联网（网址仅 GPL 许可证文本）/删文件/剪贴板/通讯录/定位，仅主屏幕粒子绘制 |
| 角标脉冲 · Pulse | 通知角标应用色光晕加弹跳动画 | 0.1.23-zh1 | Strezzy · 007over汉化 | 新增。无联网（网址仅 GPL 许可证文本）/删文件/剪贴板/通讯录/定位，仅角标光晕弹跳绘制 |
| 锁屏通知大图标 · ShortLook Reborn | 锁屏通知以大图标/头像+光晕呈现，可设时长、颜色、背景与跳过应用 | 1.2-zh1 | jxyytf · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；仅读取通知内容在锁屏展示（遵循 iOS 预览设置） |
| 状态栏网速 · TrollSpeed | 状态栏悬浮窗显示实时上传/下载网速 | 1.0.1-zh1 | TrollSpeed Jinsb port（汉化：TrollStoreX，007over补译） | 新增。无联网请求（仅 traffic() 读本机流量计数）；无删文件/剪贴板/通讯录/定位 |
| 彩色角标 · 0xBadge | 应用角标按应用主题色着色，支持自填颜色与图标取色 | 1.1.1-zh1 | Thinh Dao, YV5B0, Jond_ie · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；仅改角标颜色 |
| 剪贴板历史 · 0xClip | 剪贴板历史面板：保存/筛选/置顶/收藏/画中画，键盘上滑打开 | 1.2-zh1 | Thinh Dao · 007over汉化 | 新增。读/写剪贴板（核心功能，含自动应答「允许粘贴」）；内容未加密存于 /var/mobile/Library/0xClip 等本机目录，删条目时删对应图片文件；无联网（NSURL 仅 fileURL）、无通讯录/定位。语言表已加简体中文并设默认，跟随系统时识别 zh；面板字符串全中文 |
| 状态栏农历 · 0xLunar | 状态栏时钟下显示公历+农历与中文星期 | 1.2.3-zh1 | Thinh Dao, YV5B0 · 007over汉化 | 新增。无联网（离线农历计算）/删文件/剪贴板/通讯录/定位 |
| 运营商文字 · Carrier Name | 自定义/隐藏锁屏与控制中心的运营商名称文字 | 1.0-zh1 | jxyytf · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；仅改状态栏绘制文字，不动 SIM 与连接 |
| 换图标 · Icon Changer | 长按应用菜单更换/恢复图标照片 | 1.0-zh1 | jxyytf · 007over汉化 | 新增。写/删文件：图标照片存 /var/mobile/Media/jinsb/icons/，恢复原图标时删对应文件；无联网/剪贴板/通讯录/定位 |
| 灵动岛通知 · Lagoon | 通知以灵动岛液态玻璃形态展开，带应用色 | 1.1-zh1 | jxyytf · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；示例模式仅本地生成假通知 |
| 锁屏息屏时钟 · LastLook Reborn | 锁屏黑屏只显示时钟/日期/电量/歌曲与未读提示 | 1.0-zh1 | jxyytf · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；一直显示模式持续亮屏耗电（有分钟数/低电量自动熄屏） |
| 控制中心定位开关 · Location Toggle | 控制中心按钮一键开关系统定位服务 | 1.0-zh1 | jxyytf · 007over汉化 | 新增。写定位开关：CLLocationManager setLocationServicesEnabled，与设置里同一开关，关闭影响全部应用与「查找」；无联网/删文件/剪贴板/通讯录 |
| 玻璃灵动岛 · GlassIsland | 展开灵动岛背景玻璃化（实验性） | 0.1.1-zh1 | Licht · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；实验性插件 |
| 手表解锁防误开 · NoFace | Apple Watch 解锁确认期间暂缓上滑解锁（仅 bar） | 0.1.0-zh1 | Licht · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；涉及解锁流程，only=bar 保留 |
| 动画时长调节 · Drag Coefficient | 滑杆调节应用转场动画时长百分比（实验性） | 0.1.0-zh1 | Strezzy · 007over汉化 | 新增。无联网（仅 GPL 许可证链接文本）/删文件/剪贴板/通讯录/定位；实验性，勿与其他动画时长插件同开 |
| 动画速度 · Fluidity | 实时调节应用打开/关闭动画速度 | 1.0-zh1 | Romashka · 007over汉化 | 新增。无联网/删文件/剪贴板/通讯录/定位；用 NSUserDefaults 存自身状态 |
| 锁屏时钟 · Horloge | 锁屏日期、时间与电量显示（17 语言） | 1.3.1-zh1 | YV5B0 · 007over汉化 | 更新：1.3.1 小更新：脚本与 1.3 基本一致，设置说明中 WeatherLock 更名为 WeatherTime。 无网络、无文件操作；仅在锁屏日期视图上叠加自绘日期/时间/电量并隐藏原时钟小组件，5 秒定时刷新。语言默认简体中文，17 种语言名保留原文。 |
| 标签角标 · LabelBadge | 角标换成彩色标签、彩条或圆点 | 1.4-zh1 | YV5B0 · 007over汉化 | 更新：新增「圆点」样式（保留名称、名称旁加彩色圆点），大小滑杆同时控制彩条与圆点；程序坞显示仍仅对彩条生效。 无网络、无文件操作；仅改主屏幕图标角标/名称的显示（隐藏原角标、自绘标签/彩条/圆点），内置常用 App 品牌色表。标签文字按系统语言本地化（中文为「条消息/封邮件/个来电」）。 |
| 锁屏天气时钟 · WeatherTime | 锁屏/主屏幕自由布局的时间、天气、电量与月相 | 2.0-zh1 | YV5B0 · 007over汉化 | 更新：改名 WeatherTime 并大改：在线布局编辑器生成布局代码粘贴使用，元素可自由摆放于锁屏与主屏幕，新增月相、自定义文字等。 ⚠️联网：城市名发送至 geocoding-api.open-meteo.com 查经纬度，再向 api.open-meteo.com 查天气（不使用定位）；点编辑器开关会用 Safari 打开 damiienl.github.io/YV5B0Repo/weathertime/ 在线布局编辑器。无文件操作。旧版字号/边距/颜色等设置已被布局代码取代、存量值不再生效。语言默认简体中文。 |
| 禁用灵动岛活动 🏝️ | 禁用灵动岛实时活动与展开弹窗 | 1.0.6-zh1 | ZYN · 007over汉化 | 更新：移除全部 setHidden:/setAlpha: hook 与 2 秒后台轮询，修复 jinsb 2.6 常驻下锁屏/解锁崩溃，改为唤醒/锁定稳定后重新应用。 无网络、无文件操作、无 hook、无后台轮询；仅隐藏灵动岛窗口/胶囊/传感器遮罩，锁屏状态变化后延迟重新应用，注销主屏幕恢复。 |
| 应用数据 · AppData | 长按图标查看/管理应用数据、权限与容器 | 1.2.8-zh1 | ZYN · 007over汉化 | 更新：适配 jinsb 2.6.0 常驻引擎：全局 UIControl/UIScrollView hook 改为专用 newClass 目标/代理，不再 hook SpringBoard 控件与滚动视图。 ⚠️高权限操作：可清除应用数据（删文件）、重置权限、卸载应用（保留数据）、清角标，均在面板内二次点按确认；可复制名称/Bundle ID/路径到剪贴板，可打开 App Store/Filza 等链接。无网络请求。本版改用专用 newClass 目标/代理替代全局 UIControl/UIScrollView hook。 |
| 应用多开容器 · CraneLite | 每应用多套本地数据容器（多开/多账号） | 1.0.14-zh1 | ZYN · 007over汉化 | 更新：适配 jinsb 2.6.0 常驻引擎：全局 UIControl/UIScrollView hook 改为专用 newClass 目标/代理，不再 hook SpringBoard 控件与滚动视图。 ⚠️高权限操作：在磁盘上移动/交换应用数据与 App 群组容器、重置（清空）与删除容器、切换时终止目标应用；钥匙串/iCloud 不隔离。无网络请求。本版改用专用 newClass 目标/代理替代全局 UIControl/UIScrollView hook。 |
| 一键关闭后台 · KillControl | 下滑一键关闭全部后台、白名单与锁屏清理 | 2.1.0-zh1 | Ginsu · 007over汉化 | 更新：上游原版全功能 2.1.0 取代旧精简移植版 1.0：新增长按白名单、先询问确认、锁屏清理宽限期与启动规则，作者改为 Ginsu。 ⚠️会批量终止后台应用：下滑一键杀后台、锁屏后自动清理（所选应用无视白名单）、启动规则关闭/后台打开应用；白名单存入 NSUserDefaults。无网络、无文件删除。jinsb 本身与正在播放的应用受保护。「先询问」与长按白名单需开启 Stay without jinsb。旧精简版设置键（ask/nowPlaying/killOnLock 等）已失效，需按新设置重配；whitelist 键保留。 |
| 边缘流光 · Edge Glow | 通知、充电、低电量与切歌时边缘流光 | 1.1-zh1 | jxyytf · 007over汉化 | 更新：切歌检测改走 MediaRemote，修复 iOS 27 上 SpringBoard 拿不到歌名导致切歌不发光。 无网络、无文件操作；屏幕边缘光效窗口（不拦截触摸），监听通知/充电/低电量/切歌。切歌改走 MediaRemote 读取歌名（本地）。 |
| 状态栏自定义文字 · Zeppelin Reborn | 状态栏自定义文字、渐变配色与信号格样式 | 1.2-zh1 | jxyytf · 007over汉化 | 更新：轮换显示歌曲改走 MediaRemote，修复 iOS 27 上 SpringBoard 拿不到歌名。 无网络、无文件操作；状态栏自绘文字/渐变/信号格。轮换显示歌曲改走 MediaRemote 读取歌名（本地）。 |
| 悬浮聊天窗 · ChatHeads | 应用气泡悬浮窗，应用列表可搜索/收藏/最近 | 1.8.19-zh1 | Trần Hữu Long · 007over汉化 / John Herry Repo | 更新：1.8.7→1.8.19（经 John Herry 中文源核对发现，原源 main 已更新）。应用选择器新增搜索、收藏、最近使用分组；界面文字已译中文。审计：无网络请求/删文件/剪贴板/通讯录访问；悬浮窗托管目标 App 界面（功能本身）。 |

## 2027-01-02 上游盯梢同步（新增 37 · 更新 16）

合集共 555 个插件。本节为本次同步的新增与更新清单；审计要点：BSKeyBoard 翻译会把选中文字发到 translate.googleapis.com；LockLyrics 联网歌词把歌曲信息发到 lrclib.net；WeatherTime 城市名发到 Open-Meteo；其余新增包静态扫描未见外传/删文件/通讯录/定位（Sunbird 两包为 Discord 客户端内改标志，风险见简介）。

### 新增

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 滚动动画 · Cask 3（百度地图） | ⚠️实验性 · 百度地图列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（菜鸟） | ⚠️实验性 · 菜鸟列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（携程） | ⚠️实验性 · 携程列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（得物） | ⚠️实验性 · 得物列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（大众点评） | ⚠️实验性 · 大众点评列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（滴滴） | ⚠️实验性 · 滴滴列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（钉钉） | ⚠️实验性 · 钉钉列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（豆瓣） | ⚠️实验性 · 豆瓣列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（饿了么） | ⚠️实验性 · 饿了么列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（番茄小说） | ⚠️实验性 · 番茄小说列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（飞书） | ⚠️实验性 · 飞书列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（红果短剧） | ⚠️实验性 · 红果短剧列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（爱奇艺） | ⚠️实验性 · 爱奇艺列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（快手） | ⚠️实验性 · 快手列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（芒果TV） | ⚠️实验性 · 芒果TV列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（米家） | ⚠️实验性 · 米家列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（汽水音乐） | ⚠️实验性 · 汽水音乐列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（夸克） | ⚠️实验性 · 夸克列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（铁路12306） | ⚠️实验性 · 铁路12306列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（腾讯视频） | ⚠️实验性 · 腾讯视频列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（今日头条） | ⚠️实验性 · 今日头条列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（微信读书） | ⚠️实验性 · 微信读书列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（企业微信） | ⚠️实验性 · 企业微信列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（WPS） | ⚠️实验性 · WPS列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（喜马拉雅） | ⚠️实验性 · 喜马拉雅列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 滚动动画 · Cask 3（优酷） | ⚠️实验性 · 优酷列表上下滑动时选项跳动动画，16 种样式。jinsb 一次最多注入 3 个 App，App 关掉失效。测试版，未真机验证；不用 UITableView 的页面可能没效果。（与同 App 的其他 Cask 滚动动画功能相同，二选一） | 1.0.6-zh1 | Ryan Nair、kyuuriq197 · 007over汉化 | 分类：06 应用增强 · Cask 滚动动画 |
| 键盘工具栏 · BSKeyBoard | 在所有 App 的键盘上方加一条操作栏：复制、剪切、粘贴、全选、撤销、重做、移动光标和删除；还带后台翻译（西班牙语与英语自动互译并原地替换）。⚠️注意：使用翻译时，选中文字会发送到 translate.googleapis.com。需要开启「Stay without jinsb」，且需 jinsb 2.4.0 或更高版本。 | 2.1.0-zh1 | BS · 007over汉化 | 分类：08 效率与手势 |
| 相机键动作 · 相机控制按键 · CameraButton | 自定义相机控制键单击、双击的动作：手电筒、静音模式、截屏、锁定、播放/暂停、打开 App 或运行快捷指令。仅适用于带相机控制键的 iPhone。（同类「相机键动作」6 选 1，勿同时启用） | 1.1-zh1 | cla33ic · 007over汉化 | 分类：08 效率与手势 |
| 毛玻璃恢复 · BlurMaster | ⚠️实验性 · 用 hook 为控制中心、程序坞、App 资源库、通知和文件夹恢复模糊背景，可调控制中心圆角与深/浅色遮罩，无重复定时器。作者注明程序坞/搜索相关类名未经真机验证。 | 1.10.0-zh1 | Greg · 007over汉化 | 分类：05 控制中心 |
| 小窗圆角 · RoundWindow | 给悬浮小窗（PullOver/2nd 风格）加大四角圆角，半径可调，改完立即生效。需配合悬浮小窗类插件使用。 | 1.2.1 | 田 | 分类：04 程序坞与多任务 |
| 控制中心样式 · iOS 15 风格控制中心 · ControlCenter27（urzex版） | ⚠️实验性 · 用 iOS 15 风格控制中心替代系统原版（iOS 27.0–27.2.x），作者自述未经真机验证；请关闭其他控制中心插件。（同类「控制中心样式」12 选 1，勿同时启用） | 1.2.0-zh1 | Pups · 007over汉化 | 分类：05 控制中心 |
| 状态栏胶囊 · 竖向状态胶囊 · StatusPill | 紧凑的状态栏小组件（iOS 27.0–27.2.x）：在右上角系统状态栏之上显示深色竖向胶囊，带开放式 U 形电量弧（30% 以下变黄、15% 以下变红）、Wi-Fi 图标、五点蜂窝信号和电量百分比；VPN 激活时另有 VPN 标志。 | 1.1.1-zh1 | urzex-cool · 007over汉化 | 分类：01 状态栏与灵动岛 |
| 音量滑杆 · 灵动岛音量 · islandVolume | 从灵动岛展开媒体与铃声两条音量滑杆，可隐藏系统音量 HUD。 | 0.3-zh1 | gohu · 007over汉化 | 分类：01 状态栏与灵动岛 |
| 全屏横屏 · CineShift（Quiche） | Quiche 浏览器里原生全屏视频直接横屏播放，方向锁定开启时也一样；关闭全屏后回到竖屏，控制中心的方向锁定状态不变。 | 0.3.0-zh1 | mattisklein · 007over汉化 | 分类：06 应用增强 · 其他应用 |
| 状态栏胶囊 · 电量信号胶囊 · Volt Capsule | 把电量、Wi-Fi 和蜂窝信号合进一个状态栏胶囊：6 种主题（含 Weeb 三个动画角色）、8 种配色，可调大小、位置与电量数字显示。 | 0.1.9-zh1 | Strezzy · 007over汉化 | 分类：01 状态栏与灵动岛 |
| Discord 成员设备标识 · Sunbird Indicators | ⚠️实验性 · 在 Discord 原生客户端成员列表里给每位成员名字旁加设备平台标识：[d] 电脑、[m] 手机、[w] 网页。读取客户端已有的在线状态数据，所有已登录账号都可用。 | 0.5-zh1 | Unofficial, after Sunbird (EUPL-1.2) · 007over汉化 | 分类：06 应用增强 · 其他应用 |
| Discord 员工设置 · Sunbird Staff | ⚠️实验性 · ⚠️注意：在本机为 Discord 原生客户端设置员工（staff）标志，显示员工设置与开发者工具页；服务器仍决定你实际能做什么，关闭 Discord 后失效。改动客户端标志有封号风险，风险自担。 | 1.2-zh1 | Unofficial, after Sunbird (EUPL-1.2) · 007over汉化 | 分类：06 应用增强 · 其他应用 |

### 更新

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 屏蔽测试版更新弹窗 · NoBetaBanner | ⚠️实验性 · 屏蔽 iOS 测试版弹出的“有新 iOS 更新可用”提示。 | 1.5-zh1 | gohu · 007over汉化 | 分类：09 系统工具 |
| 隐藏角标 · ★最优 隐藏/玻璃角标 · GlassBadge | ★最优推荐 · 隐藏主屏幕图标角标，或改成带数字的玻璃/紫色/蓝色/黑色角标；新增弹出摇晃、下滑消失、关闭角标振动和玻璃透明度调节。（同类「隐藏角标」4 选 1，勿同时启用） | 2.0-zh1 | Afnas · 007over汉化 | 分类：03 主屏幕 |
| 去粘贴横幅 NoPaste | ⚠️实验性 · 去掉「粘贴自」横幅（如 suggestd - 粘贴自 LiveContainer）和允许粘贴弹窗。横幅由 druid 发出，jinsb 在 SpringBoard 显示端拦截隐藏。测试版未真机验证；没效果请发日志里 NoPaste 那几行。 | 1.1.0 | Muse 为阿杰制作 | 分类：07 隐私与隐藏 |
| 手势动作绑定 · BS Activador | 类似经典 Activator，为按键、主屏幕手势、状态栏和事件分配动作，基于 Jond_ie 的 Triggr Lite，GPL-3.0。 | 1.6.2-zh1 | BS, Jond_ie · 007over汉化 | 分类：08 效率与手势 |
| 动态壁纸 · 视频壁纸 · Video Wallpaper | 将视频设为壁纸，可显示在主屏幕图标后、锁屏上，或两者同时。（同类「动态/视频壁纸」10 选 1，勿同时启用） | 1.12-zh1 | butterflycrusader · 007over汉化 | 分类：02 锁屏与通知 |
| 程序坞布局 · 程序坞增强 · DockPlus | 隐藏程序坞背景，最多容纳八个图标并自动缩小让位；还可隐藏主屏幕上 App、文件夹和小组件的名称。不适用于 iPad 或 iPhone Duo。（同类「Dock 布局扩容」14 选 1，勿同时启用） | 1.1-zh1 | cla33ic · 007over汉化 | 分类：04 程序坞与多任务 |
| 锁屏歌词 · LockLyrics | 在锁屏上逐行同步显示当前歌曲歌词。⚠️注意：开启联网获取后，每首新歌/播客/视频的标题、歌手、专辑和时长会发送到 lrclib.net 查询同步歌词。 | 1.0.1-zh1 | cla33ic · 007over汉化 | 分类：02 锁屏与通知 |
| 程序坞布局 · 侧边程序坞 · SideDock | 两种样式可选：(1) iPad 式悬浮任务栏（主屏幕与 App 内都能用，带最近应用与 App 资源库，可自动隐藏）；(2) iPhone Duo 式竖向侧边程序坞（同心圆角，在 App 资源库与多任务自动隐藏，保持主屏幕布局）。位置左/右/底部（原样）可切换，竖向模式自动推移 App 网格。（同类「Dock 布局扩容」14 选 1，勿同时启用） | 2.5-zh1 | H250604 · 007over汉化 | 分类：04 程序坞与多任务 |
| 控制中心样式 · 旧版控制中心 · LegacyCC | 用 hook 实现 iOS 18 风格控制中心模糊（原生材质配方，技巧改自 meowfox/noglass），无定时器。（同类「控制中心样式」12 选 1，勿同时启用） | 3.0-zh1 | lxrenz · 007over汉化 | 分类：05 控制中心 |
| 状态栏胶囊 · 圆弧电量状态栏 · DuoBar | 电量环中央显示 Wi-Fi 图标或蜂窝信号柱。使用蜂窝数据时，环下方跟随系统显示网络制式，单卡和双卡均只显示一排信号柱；Wi-Fi 模式保留原有单双卡信号点。设计灵感来自 34306 的 DuoBar。（同类「DuoBar 状态栏」6 选 1，勿同时启用） | 1.1.22 | F1Z | 分类：01 状态栏与灵动岛 |
| 灵动岛歌词 · IslandLyrics（F1Z版） | 在系统灵动岛里显示当前播放歌曲的实时歌词；优先系统上报歌词，没有时按歌名和歌手联网查询网易云歌词。⚠️注意：在线查询会向 music.163.com 发送歌名/歌手。（与 QQ127 的「灵动岛歌词」同类，二选一，勿同时启用） | 0.10.1 | F1Z | 分类：01 状态栏与灵动岛 |
| 锁屏天气时钟 · WeatherTime | 时间、日期、天气、电量、月相和自定义文字可自由摆放在锁屏与主屏幕上，用在线布局编辑器设计后粘贴布局代码即可；支持 17 种语言（含简体中文）。⚠️注意：天气走 open-meteo，向 geocoding-api.open-meteo.com 发送填写的城市名查经纬度、再向 api.open-meteo.com 查天气；点「打开布局编辑器」会打开 damiienl.github.io 的在线编辑器网页。不使用定位。不要与 Lunajin 及同类锁屏时钟同时启用。 | 2.0.2-zh1 | YV5B0 · 007over汉化 | 分类：02 锁屏与通知 |
| 通知光晕花开 · Bloom | 每条通知到达时，摄像头周围出现半透明气泡、展开花瓣或光晕，光色可匹配发通知 App 的图标颜色，并可让锁屏保持纯黑。 | 2.2.0-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 动态壁纸 · ★最优 Drift | ★最优推荐 · ⚠️注意 · 为锁屏与主屏幕分别提供动态壁纸：循环视频、交互式 HTML 页面和陀螺仪视差场景，带主屏幕磨砂模糊、播放列表、昼夜自动轮换，以及智能暂停（息屏/低电量模式/过热/低电量时自动暂停）。（同类「动态/视频壁纸」10 选 1，勿同时启用） | 1.2.0-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 动态壁纸 · Drift 锁屏过渡视频 · Drift Clips | ⚠️注意 · 为 Drift 壁纸添加可选的一次性唤醒与锁屏过渡视频，叠加在实时循环之上播放。（同类「动态/视频壁纸」10 选 1，勿同时启用） | 1.1.0-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 状态栏时钟 · ★最优 状态栏秒数 · Seconds | ★最优推荐 · 点按左上角时钟，秒数以原字体滑入旁边，相邻图标按需让位；再点一次恢复。锁屏大时钟下方也可显示秒数，可调对齐、字号和玻璃背景。（同类「状态栏时钟日期」7 选 1，勿同时启用） | 0.4.0-zh1 | mattisklein · 007over汉化 | 分类：01 状态栏与灵动岛 |

### 本次未收录（5）

- `com.alaaya.arabize.instagram` Arabize - Instagram 1.0.1：阿拉伯语界面插件，默认每分钟把记录的 Instagram 界面字符串 POST 到作者服务器，未收录。
- `io.github.strezzy.bannerflux` Banner Flux (Alpha) 0.1.6：作者源中标注「Work in Progress, Don’t Download」，未收录。
- `com.lxrenz.legacycc.diag` LegacyCC Diagnostic 1.1：诊断转储工具，非日常插件，未收录。
- `lite.sunbird.probe` Sunbird Probe 2.0、`lite.sunbird.privacyprobe` Sunbird Privacy Probe 1.4：只读诊断探针，未收录。
- `com.tweakhay.chatheads` ChatHeads 已是 1.8.19-zh1 在库，本次仅修正 sources.json 上游记录，无包变化。

## 2027-01-02 08:44 上游盯梢同步（新增 2 · 更新 3）

合集共 557 个插件。审计：新增 2 包静态扫描未见网络请求/删文件/剪贴板/通讯录/定位（Control Center V2.0 为 hook-only、无定时器；iPad Dock 会创建悬浮程序坞控制器，作者注明实验性、可能注销）。同类「控制中心样式」计数由 12 更新为 13。

### 新增

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 控制中心样式 · iOS 18 圆角控制中心 V2 · Control Center V2.0 | 关闭 Solarium 后用真实材质面板磁贴呈现 iOS 18 圆角控制中心，磁贴圆角可调；与 Adnan 的「iOS 18 控制中心」勿同时启用。（同类「控制中心样式」13 选 1，勿同时启用） | 2.0.0-zh1 | Adnan (adnan120hz) · 007over汉化 | 分类：05 控制中心 |
| iPad 程序坞 · iPad Dock（port版） | ⚠️实验性 · 在 iPhone 上使用 iPad 悬浮程序坞，可隐藏玻璃背景；暂无 App 资源库按钮，恢复原程序坞需关闭后注销。 | 0.2-zh1 | port（移植自 Cyanide 的 iPad Dock，Banana / hxhlb，AGPL-3.0）· 007over汉化 | 分类：04 程序坞与多任务 |

### 更新

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 动态壁纸 · ★最优 Drift | 更新 1.2.0→1.2.1：壁纸覆盖层改为全幅方角并铺满宿主范围，修复四角露出系统壁纸（截图同样）。 | 1.2.1-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 动态壁纸 · Drift 锁屏过渡视频 · Drift Clips | 更新 1.1.0→1.1.1：过渡视频覆盖层同样改为全幅方角，修复锁屏/解锁过渡与截图时四角露出。 | 1.1.1-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 状态栏胶囊 · 电量信号胶囊 · Volt Capsule | 更新 0.1.9→0.1.11：新增「水族箱」主题（三款动画鱼缸、水位随电量、游速与水体透明度可调），Weeb 角色由 3 个增至 6 个；共 7 种主题、8 种配色。设置选项已汉化并双值兼容。 | 0.1.11-zh1 | Strezzy · 007over汉化 | 分类：01 状态栏与灵动岛 |

### 本次未收录（5）

- `com.alaaya.instaauto` InstaAuto 1.0.0：阿拉伯语 Instagram 界面插件，与已排除的 arabize.instagram 同类，未收录（已登记 sources.json 排除）。
- `io.github.strezzy.bannerflux` Banner Flux (Alpha) 0.1.6：作者标注「Work in Progress, Don’t Download」，未收录（已登记排除）。
- `com.lxrenz.legacycc.diag` LegacyCC Diagnostic 1.1：诊断转储工具，未收录（已登记排除）。
- `lite.sunbird.probe` Sunbird Probe 2.0、`lite.sunbird.privacyprobe` Sunbird Privacy Probe 1.4：只读诊断探针，未收录（已登记排除）。

## 2027-01-02 09:44 上游盯梢同步（新增 9 · 更新 6，含 09:24 未推送批）

合集共 566 个插件（557 → 566）。09:24 一批（新增 8、更新 6）此前只建好本地包、未推送也未记目录，本次一并推送并补记；其中 BlurTune、Control Center V2.0 在 09:44 又有新版，直接以最新版为准。审计：新增包静态扫描未见网络请求/删文件/剪贴板/通讯录/定位（Backdrop 会向 jinsb 已安装目录写入子插件包、Barmoji 复制粘贴模式会替换剪贴板，已在简介标注；SmoothEnabler 仅给新启动 App 注入 CA_FORCE_120HZ 环境变量）。同类计数更新：「控制中心样式」13 → 14、「120Hz 高刷」7 → 8、「Dock 布局扩容」→ 15、「锁屏时钟」→ 18、「通知样式」→ 6。

### 新增

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 120Hz高刷 · 应用强制120Hz · SmoothEnabler | ⚠️实验性 · App 有动画时直接请求 120Hz，静止仍可降至 10Hz 以下；只对注入后新打开的 App 生效，可填 Bundle ID 排除。作者注明未真机以 jinsb 插件形式测试，面向 ProMotion 机型与 iOS 27.2.1，勿与 SmoothEnabler App / Samae 120Hz 同用。（同类「120Hz 高刷」8 选 1） | 1.0-zh1 | elixss · 007over汉化 | 分类：09 系统工具；保留原图标 |
| 通知样式 · 锁屏通知分组 · Axon27 | 时钟下方一排通知 App 图标，点选只看该 App 通知。（同类「通知样式」6 选 1） | 1.0-zh1 | jxyytf · 007over汉化 | 分类：02 锁屏与通知 |
| 键盘表情行 · Barmoji Reborn | 键盘下方加一排表情点选输入；复制粘贴模式会替换剪贴板。 | 1.0-zh1 | jxyytf · 007over汉化 | 分类：08 效率与手势 |
| 返回手势 · Backdrop | 安卓式边缘返回手势；为 App 添加时向 jinsb 已安装目录写入子插件包。 | 1.0-zh1 | VityaIG1 · 007over汉化 | 分类：08 效率与手势 |
| 灵动岛光晕 · Island Glow | 灵动岛显示时周围彩色光晕，颜色/大小/强度可调。 | 0.2-zh1 | Lumid · 007over汉化 | 分类：01 状态栏与灵动岛 |
| 控制中心样式 · 安卓快捷设置 · LineageQS | LineageOS 风格快捷设置面板替代控制中心。（同类「控制中心样式」14 选 1） | 0.4-zh1 | Lumid, after makr · 007over汉化 | 分类：05 控制中心 |
| 锁屏时钟 · iOS 15 锁屏 · Lock Screen 15 | iOS 15 风格锁屏时钟与挂锁。（同类「锁屏时钟」18 选 1） | 0.1-zh1 | Lumid, after aronsz26 · 007over汉化 | 分类：02 锁屏与通知 |
| 浏览器重定向 · BrowserRedirect | HTTP(S) 链接转发到目标 App 打开，默认 Reynard 浏览器。 | 1.1.4-zh1 | local · 007over汉化 | 分类：09 系统工具 |
| 程序坞布局 · 越南 Solo 卡片 · Solo Việt Cards | 竖向程序坞 + DuoBar 电量环。（同类「Dock 布局扩容」15 选 1） | 0.3.10-zh1 | Solo Việt · 007over汉化 | 分类：04 程序坞与多任务 |

### 更新

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 背景模糊调节 · BlurTune | 更新 0.1.29 → 0.1.31：「保持应用活跃」上游改为默认开启（原汉化版默认关），打开控制中心/多任务时不打断 App；⚠️对所有 App 生效，异常时关闭并重启。 | 0.1.31-zh1 | 8DCool · 007over汉化 | 分类：04 程序坞与多任务 |
| 控制中心样式 · iOS 18 圆角控制中心 V2 · Control Center V2.0 | 更新 2.0.0 → 2.0.12：修复亮度/音量滑杆拖动时圆角变药丸形、媒体面板灰底等问题。 | 2.0.12-zh1 | Adnan (adnan120hz) · 007over汉化 | 分类：05 控制中心 |
| 动态壁纸 · ★最优 Drift | 更新 1.2.1 → 1.2.2 | 1.2.2-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 动态壁纸 · Drift 锁屏过渡视频 · Drift Clips | 更新 1.1.1 → 1.1.2 | 1.1.2-zh1 | Aiden · 007over汉化 | 分类：02 锁屏与通知 |
| 状态栏胶囊 · 电量信号胶囊 · Volt Capsule | 更新 0.1.11 → 0.1.13：8 种主题（含玻璃水族箱），水面可随倾斜。 | 0.1.13-zh1 | Strezzy · 007over汉化 | 分类：01 状态栏与灵动岛 |
| Duo 状态栏 | 更新 2.7 → 2.8 | 2.8 | Lober26 Community / Muse 修复 | 分类：01 状态栏与灵动岛 |

## 2027-01-02 10:14 上游盯梢同步（新增 2 · 更新 3）

合集共 568 个插件（566 → 568）。审计：新增包静态扫描未见网络请求/删文件/剪贴板/通讯录/定位（AppDrawer 读取已安装应用列表在本机显示并可点开应用；LockStyle 纯本机运行）。同类计数更新：「锁屏时钟」18 → 19。图标为合集补制 B 深空发光（LockStyle、AppDrawer）。

### 新增

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 锁屏时钟 · 锁屏美化 · LockStyle | 超大半透明时间 + 日期 + 春节倒计时/自定义行，颜色/字号/字重/对齐/位置可调。（同类「锁屏时钟」19 选 1） | 1.0.0 | abs571 | 分类：02 锁屏与通知；中文原包原样收录（仅规范名称/分类并补图标），与 Lunajin、繁华日期锁屏部分二选一 |
| 应用抽屉 · AppDrawer | 主屏幕上滑打开全屏应用列表（安卓抽屉式），点图标打开，下滑或点背景关闭，列数 3–6 可调。 | 0.3-zh1 | Shef · 007over汉化 | 分类：03 主屏幕；only: bar；面板标题/空列表提示/设置项已汉化 |

### 更新

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 控制中心样式 · iOS 18 圆角控制中心 V2 · Control Center V2.0 | 更新 2.0.12 → 2.0.17：上游撤下滑杆拖动缩放补偿/固定遮罩一版做法，回到直接圆角裁切。 | 2.0.17-zh1 | Adnan (adnan120hz) · 007over汉化 | 分类：05 控制中心 |
| 程序坞毛玻璃 · Dock Frosted Blur | 更新 1.0.17 → 1.0.18：程序坞玻璃源头拦截换磨砂材质（灵感来自 meowfox 的 noglass），插入面板作兜底，搜索胶囊/滑杆不变。 | 1.0.18-zh1 | Adnan · 007over汉化 | 分类：04 程序坞与多任务 |
| 程序坞布局 · 越南 Solo 卡片 · Solo Việt Cards | 上游同版号 0.3.10 换包：新增英文选项值（Right/Left）兼容映射；汉化版合并中文映射并递增修订号。 | 0.3.10-zh2 | Solo Việt • Bản cộng đồng · 007over汉化 | 分类：04 程序坞与多任务 |
| 窗口旋转 · Milky Rotate | YouTube 全屏跟随播放器方向；标题栏按钮加宽窗口不旋转竖屏页，配合 MilkyWay 悬浮窗口 | 0.3.0-zh1 | munteanumadalin193-alt · 007over汉化（脚本署名 ChatGPT） | 审计：无网络/删文件/剪贴板/通讯录/定位 |

## 2027-01-02 10:44 上游盯梢同步（新增 3 · 更新 4）

合集共 790 个插件（736 → 572）。审计：新增包静态扫描，Duo27、BSTouch 未见网络请求/删文件/剪贴板/通讯录/定位；KomiTranslate 会把英文文本发到 Google 翻译接口（已在简介标注 ⚠️注意），作者注明测试版未真机验证（⚠️实验性）。同类计数更新：「DuoBar 状态栏」6 → 7。图标为合集补制 B 深空发光（3 个新增）。

### 新增

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 状态栏胶囊 · 彩虹环状态栏 · Duo27 | 圆形电量环 + Wi-Fi/蜂窝/飞行模式三合一，26 种预设颜色与 HSB 滑杆，7 种动画循环样式 × 10 种渐变配色，大小/位置可调。（同类「DuoBar 状态栏」7 选 1，勿同时启用） | 1.0.0-zh1 | ZYN · 007over汉化 | 分类：01 状态栏与灵动岛；only: bar；设置项与颜色/样式选项全汉化，脚本内选项值同步中文 |
| 录屏触摸指示 · BSTouch | 录屏时每个触摸点下方显示液态玻璃圆圈，多指支持、松手淡出；平时不显示。 | 1.2.0-zh1 | BS · 007over汉化 | 分类：09 系统工具 |
| Komi Store 英文帖子翻译 · KomiTranslate | 注入 LiveContainer 后把 Komi Store 英文帖子/简介自动翻成中文，同段只翻一次。⚠️实验性未真机验证；⚠️联网发文本到 Google 翻译。 | 1.0.0 | Muse 为阿杰制作 | 分类：06 应用增强 · 其他应用；目标应用 com.kdt.livecontainer；中文原包原样收录（仅规范分类/简介并补图标） |

### 更新

| 插件 | 功能 | 版本 | 原作者 | 备注 |
|---|---|---|---|---|
| 背景模糊调节 · BlurTune | 更新 0.1.31 → 0.1.32：脚本仅版本号变更，功能与设置不变。 | 0.1.32-zh1 | 8DCool · 007over汉化 | 分类：04 程序坞与多任务 |
| 侧边全能效率面板 · EdgeQuickPanel | 更新 1.5.0 → 1.5.1：修复锁屏后重新亮屏/解锁把手消失（实时同步锁屏状态 + 亮屏/解锁恢复回调）。 | 1.5.1 | 樂樂觀 | 分类：08 效率与手势；中文原包 |
| 应用抽屉 · AppDrawer | 更新 0.3 → 0.6：液态玻璃面板、顶部拖拽把手下拉关闭、安全区偏移、独立窗口，打开时禁用上下滑手势防冲突。 | 0.6-zh1 | Shef · 007over汉化 | 分类：03 主屏幕；only: bar；面板标题/空列表提示/设置项已汉化 |
| 窗口旋转 · Milky Rotate | 更新 0.3.0 → 0.3.1：YouTube 横屏改用原始场景尺寸，缩放/播放器层替换后仍保持；全屏请用「自动」。 | 0.3.1-zh1 | munteanumadalin193-alt · 007over汉化（脚本署名 ChatGPT） | 分类：04 程序坞与多任务 |

## 2027-01-02 扩大搜索面收录（164 个，合集 736）
- 状态栏信号图标 · SignalImages 2.2-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）把状态栏 5G 图标换成 5G UC 或 5G+，间距与左右偏移可调。
- iOS 18 磨砂外观 · iOS18Look 1.1-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）把程序坞、搜索、文件夹、通知等玻璃面换成 iOS 18 式磨砂底衬；深度模式覆盖更广但风险更高。
- 桌面飘雪 · SnowHome 1.2-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）主屏幕下雪，雪在程序坞上积起，可用手指扫雪；雪花数量、速度、形状与积雪厚度可调。
- 主屏幕星空夜景 · NightSky 2.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）图标后方的星空：按当日真实月相的月亮、应季星座、流星与流星雨之夜；可仅夜间显示。
- 一键关闭后台 · CloseAll 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）在应用切换器加一个按钮，一键关闭全部应用；可保留正在播放的音乐，按钮位置上下可选。
- 双击锁屏 · DoubleTapLock 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）在主屏幕空白处双击（或三击）锁屏。
- 彩色角标 · RainbowBadges 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）把红色通知角标染成彩色：每个应用不同色，或统一蓝/绿/紫/粉/橙/灰，鲜艳度可调。
- 主屏幕极简清理 · HomeClean 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）极简化主屏幕：隐藏图标名称、搜索胶囊、底部小白条，各有独立开关。
- 双指画形开应用 · DoodleOpen 1.1-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）在主屏幕双指画形状打开应用：圆、V、倒 V、Z、L、S 各绑定一个应用（填包名）；不碰密码界面。
- 程序坞呼吸光晕 · DockGlow 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）程序坞四周一圈呼吸般的彩色光晕，颜色、周期与粗细可调。
- 主屏幕问候语 · HomeGreeting 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）第一页主屏幕顶部按时段显示问候语，可加你的名字与电量百分比。
- 图标漂浮 · FloatIcons 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）图标像浮在水面上一样缓缓漂动，幅度与周期可调，程序坞图标可选。
- 屏幕边缘电量线 · BatteryLine 2.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）用屏幕边缘一条细彩线显示电量：直线、贴合圆角或环绕屏幕，应用内也可见，充电时有流动光。
- 程序坞小宠物 · DockPet 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）程序坞上散步的小动物：猫、企鹅、乌龟、兔子或刺猬，点按会跳。
- 灵动岛钩索小人 · HookMan 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）围围巾的火柴人向灵动岛抛钩索吊在下方荡，偶尔松手翻跟头再抓住；不阻挡触摸。
- 屏幕边缘充电光效 · EdgeGlow 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）类似 iOS 18 Siri 光效的边缘环绕彩光：接通充电、充满、低电量时亮起数秒；锁屏不显示。
- 主屏幕电量水位 · AquaHome 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）主屏幕按电量百分比蓄水：图标后方水波荡漾，电量越低水位越低，充电冒泡，鱼在水中游；点空白处落水滴。
- 全天变色壁纸层 · DayWall 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）仿 iOS 18 全天动态壁纸：主屏幕后方黎明粉、正午蓝、日落橙、夜晚深蓝的柔和底色，深色模式自动压暗；不改真实壁纸、不使用定位。
- 程序坞放大镜 · DockLens 1.0-zh1（Custom (emiralpturkyilmaz-dot) · 007over汉化）手指在程序坞上横滑，下方图标如放大镜般放大、邻居让开并显示应用名；可选抬指打开。
- 方向锁定 · Safari · OrientLock Safari 1.1-zh1（Akuu · 007over汉化）把 Safari 的方向锁定为竖屏，或横屏顶部在左/在右，不再随设备转动。
- 方向锁定 · Google · OrientLock Google 1.1-zh1（Akuu · 007over汉化）把 Google 的方向锁定为竖屏，或横屏顶部在左/在右，不再随设备转动。
- 方向锁定 · Nuvio · OrientLock Nuvio 1.1-zh1（Akuu · 007over汉化）把 Nuvio 的方向锁定为竖屏，或横屏顶部在左/在右，不再随设备转动。
- 方向锁定 · Nuvio（变体 2） · OrientLock Nuvio (variante 2) 1.1-zh1（Akuu · 007over汉化）把 Nuvio（变体 2） 的方向锁定为竖屏，或横屏顶部在左/在右，不再随设备转动。
- 屏幕常亮 · Safari · Écran allumé Safari 1.1-zh1（Akuu · 007over汉化）在 Safari 内保持屏幕常亮，不自动熄屏。
- 屏幕常亮 · Google · Écran allumé Google 1.1-zh1（Akuu · 007over汉化）在 Google 内保持屏幕常亮，不自动熄屏。
- 屏幕常亮 · Nuvio · Écran allumé Nuvio 1.1-zh1（Akuu · 007over汉化）在 Nuvio 内保持屏幕常亮，不自动熄屏。
- 屏幕常亮 · Nuvio（变体 2） · Écran allumé Nuvio (variante 2) 1.1-zh1（Akuu · 007over汉化）在 Nuvio（变体 2） 内保持屏幕常亮，不自动熄屏。
- 夜间滤镜 · Safari · Filtre nuit Safari 1.1-zh1（Akuu · 007over汉化）给 Safari 盖一层夜间滤镜，强度可调，夜里看更柔和。
- 夜间滤镜 · Google · Filtre nuit Google 1.1-zh1（Akuu · 007over汉化）给 Google 盖一层夜间滤镜，强度可调，夜里看更柔和。
- 夜间滤镜 · Nuvio · Filtre nuit Nuvio 1.1-zh1（Akuu · 007over汉化）给 Nuvio 盖一层夜间滤镜，强度可调，夜里看更柔和。
- 夜间滤镜 · Nuvio（变体 2） · Filtre nuit Nuvio (variante 2) 1.1-zh1（Akuu · 007over汉化）给 Nuvio（变体 2） 盖一层夜间滤镜，强度可调，夜里看更柔和。
- 动画加速 · Safari · Animations rapides Safari 1.1-zh1（Akuu · 007over汉化）加快 Safari 内的动画速度，倍速可调。
- 动画加速 · Google · Animations rapides Google 1.1-zh1（Akuu · 007over汉化）加快 Google 内的动画速度，倍速可调。
- 动画加速 · Nuvio · Animations rapides Nuvio 1.1-zh1（Akuu · 007over汉化）加快 Nuvio 内的动画速度，倍速可调。
- 动画加速 · Nuvio（变体 2） · Animations rapides Nuvio (variante 2) 1.1-zh1（Akuu · 007over汉化）加快 Nuvio（变体 2） 内的动画速度，倍速可调。
- 相机控制滚动 · TikTok · SideScroll for TikTok 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 TikTok 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · TikTok（亚洲版） · SideScroll for TikTok (Asia) 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 TikTok（亚洲版） 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · Instagram · SideScroll for Instagram 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 Instagram 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · Threads · SideScroll for Threads 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 Threads 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · YouTube · SideScroll for YouTube 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 YouTube 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · X · SideScroll for X 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 X 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · Reddit · SideScroll for Reddit 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 Reddit 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · Facebook · SideScroll for Facebook 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 Facebook 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · Discord · SideScroll for Discord 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 Discord 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 相机控制滚动 · Chrome · SideScroll for Chrome 1.4.1-zh1（magnickolas (MIT), ported to jinsb · 007over汉化）用相机控制按键在 Chrome 里滚动与翻页：滑动滚动、按压暂停、双击点赞、长按反转方向。需相机控制按键与该应用的相机权限。
- 图标重力 · Gravity 0.5.0-zh1（Jamie (GPL-3.0), shake trigger added · 007over汉化）摇一摇（或双指双击）让主屏幕图标掉落、碰撞、随倾斜滚动；可按住手指吸引图标，小组件可一起掉。
- 锁屏时钟 · 数字动画时钟 · AniClock 0.2.0-zh1（original (sosiska-killer-of) · 007over汉化）动画锁屏时钟：系统时间变成逐位动画数字（彩虹/弹跳/脉冲）；不内置角色素材，可自备帧图。
- 框选贴图 · 截图钉住 · PinShot 0.1.0-zh1（original (sosiska-killer-of) · 007over汉化）截图时框选裁剪、涂鸦、打码，再把图钉在所有应用上方；可复制、保存或分享，也可由快捷指令触发。
- 主屏幕应用地图 · Atlas 0.2.0-zh1（Pomona · 007over汉化）在主屏幕双指捏合升到全景：所有应用按类别分区排在一张地图上，放大看实时卡片，再放大直接打开应用；长按可移动位置，真实布局不改动。
- 自动化连线面板 · Circuit 0.2.0-zh1（Pomona · 007over汉化）双指按住主屏幕打开连线板：把触发、条件、动作像电路一样用手指连线，看信号跑过整条线路；可测试、删除与改值。
- 情景自动化规则 · Context 0.2.0-zh1（Pomona · 007over汉化）手机自己改设置：六条「当……就……」规则，如耳机连接调音量 40、电量降到 30 开低电量；可设安静时段与执行提示。
- 锁屏微缩世界 · Diorama 0.2.0-zh1（Pomona · 007over汉化）锁屏壁纸上的一座小世界：电量点亮窗户，通知化作船或火车到达，音乐开起演唱会，世界逐日长大；港湾/太空/霓虹三种世界。
- 图标动画工作室 · Director 0.2.0-zh1（Pomona · 007over汉化）手机上的动画工作室：亲手画解锁、回主屏幕、充电、通知等时刻图标怎么动，实时预览，场景可复制成短代码分享或粘贴导入。
- 双面主屏幕 · Flipside 0.2.0-zh1（Pomona · 007over汉化）主屏幕背面的第二块主屏幕：拖动折角整机翻面，另一套应用、程序坞与壁纸；可按时间自动翻面，如上班自动切到工作面。
- 滑动光标 · 备忘录 · GlideCursor (Notes) 0.2.0-zh1（Pomona · 007over汉化）在备忘录文字上横滑移动光标，双指滑动选文字；注入备忘录使用。
- 滑动光标 · 信息 · GlideCursor (Messages) 0.2.0-zh1（Pomona · 007over汉化）在信息文字上横滑移动光标，双指滑动选文字；注入信息应用使用。
- 滑动光标 · 邮件 · GlideCursor (Mail) 0.2.0-zh1（Pomona · 007over汉化）在邮件文字上横滑移动光标，双指滑动选文字；注入邮件应用使用。
- 双指画字手势 · Glyph 0.2.0-zh1（Pomona · 007over汉化）双指画一个字母执行动作：C 开相机、M 播音乐、Z 开低电量等；主屏幕与锁屏均可，十个形状各自绑定动作或应用。
- 锁屏下个闹钟 · NextAlarm 0.2.0-zh1（Pomona · 007over汉化）锁屏显示距下个闹钟还有多久，晚上没设闹钟时提醒；读不到时钟应用时可手填闹钟。
- 主屏幕翻页特效 · PageFX 0.2.0-zh1（Pomona · 007over汉化）十一种主屏幕翻页特效：立方体、旋转木马、黑洞、雨落、多米诺等，也可随机惊喜。
- 图标岁月痕迹 · Patina 0.2.0-zh1（Pomona · 007over汉化）久不打开的图标会积灰、结霜、爬藤或生锈，三个月后开裂；双指双击拿抹布擦干净，常用应用保持光亮。
- 图标滑动预览卡 · Peek 0.2.0-zh1（Pomona · 007over汉化）在应用图标上滑动弹出实时卡片：角标、最新通知、音乐控制与快捷操作；可隐藏消息文字。
- 便捷访问面板 · ReachDeck 0.2.0-zh1（Pomona · 007over汉化）填满便捷访问上方的空位：音乐控制、六个开关按钮与常用应用，下拉即达。
- 通知时光回溯 · Rewind 0.2.0-zh1（Pomona · 007over汉化）手机的时光机：下拉边缘标签看之前屏幕上的通知、应用、歌曲与电量；历史只存本机，可设遗忘天数与永不记录的应用。
- 锁屏通知图标栏 · StackBar 0.2.0-zh1（Pomona · 007over汉化）把锁屏通知收成一排带数量的应用图标：点按只看该应用，长按清除。
- 日光图标阴影 · Sundial 0.2.0-zh1（Pomona · 007over汉化）真实太阳照亮主屏幕：图标影子随时间移动，壁纸在日落时变暖，带角标的应用向邻居发光；地点只存本机、不联网。
- 拨号前确认 · SureCall 0.2.0-zh1（Pomona · 007over汉化）电话拨出前先问一句「拨打此人？」；三位及以下号码如 911 永不拦截。注入电话应用使用。
- 插件冲突医生 · Tweak Doctor 0.2.0-zh1（Pomona · 007over汉化）三指双击主屏幕：看哪些插件在改同一处、实时关掉任意插件、保存三套预设；崩溃后会询问新插件，再犯则保持关闭。
- 通知样式 · 锁屏通知分组轻量版 · Axon Reborn Lite 1.3.3-zh1（eskaseptian · 007over汉化）锁屏通知按 App 分组：通知上方一排 App 图标，点哪个只看哪个的通知，再点一次收起；可显示通知数角标、调节图标大小。灵感来自 Nepeta 的 Axon。
- Instagram 下载 · IG-Downloader 1.1-zh1（eskaseptian · 007over汉化）在 Instagram 帖子下方、Reels 与快拍中加下载按钮，照片与视频以 Instagram 提供的最高分辨率保存到「照片」；需 jinsb 2.6.0。
- 灵动岛通知发光 · SKyislandGlow 1.2-zh1（eskaseptian · 007over汉化）息屏时收到通知，灵动岛边缘按该 App 图标颜色亮起并显示图标，七种效果可选（发光/流水灯/涟漪/屏幕边缘/彩虹/闪烁/常亮）。需带灵动岛的 iPhone。
- 图标主题 · JosJis Theme 1.2.2-zh1（eskaseptian · 007over汉化）亮色渐变加白色符号的图标主题，覆盖 Apple 应用、常见应用与印尼常用应用；主屏幕、Dock、文件夹、App 资源库与通知均生效，图标内置不下载。
- 通知染色 · NotifTint 1.2.1-zh1（eskaseptian · 007over汉化）锁屏、通知中心与横幅通知按所属 App 图标主色染色，强度可调，白色与灰色图标也可轻染。
- 控制中心真关闭 Wi-Fi/蓝牙 · RealCeCe Lite 1.0-zh1（eskaseptian · 007over汉化）控制中心 Wi-Fi 与蓝牙按钮真正关闭无线，而非仅断开到次日；再点一次重新打开。
- 文件夹样式 · 大文件夹增强 · SKFolderPlus 1.0-zh1（eskaseptian · 007over汉化）文件夹可放大到全屏、每页图标更多（3×3 至 5×5），并按文件夹内图标取色给文件夹染色。
- Spotify 增强 · Spotipi 1.8-zh1（eskaseptian · 007over汉化）跳过播客赞助等片段（SponsorBlock，类别可勾选）、拦截遥测追踪（Google Analytics、Firebase 等）与评分弹窗。基于 EeveeSpotifyReincarnated（GPL-3.0）。
- WhatsApp 增强 · WeA Lite 1.11-zh1（eskaseptian · 007over汉化）WhatsApp 隐私与小功能：隐藏在线/输入中/已读/已播放回执、静默看状态并保存、保留被删消息、聊天列表末条消息模糊、去 Meta AI 按钮、消息秒数、键盘与声音等。
- 锁屏时钟 · 位置天气日历 · TimeMover Plus 2.7-zh1（liquid-me（原作 Mr-P0tat00）· 007over汉化）移动缩放锁屏时钟，可隐藏日期、日期单独偏移并与时钟左对齐，时钟下方可加天气（图标+温度）与日历日程行。
- 程序坞背景 · 隐藏 Dock 背景 · Hide Dock 1.3-zh1（liquid-me · 007over汉化）隐藏主屏幕 Dock 背景，图标保留。
- 隐藏锁屏控制中心横条 · NoCCBar 1.0-zh1（liquid-me · 007over汉化）隐藏锁屏状态图标下方的小控制中心横条，从右上角下滑仍可打开控制中心。
- 彩色角标 · 边框版（德版）· ColorBadge DE 1.4-de3-zh1（liquid-me（原作 YV5B0）· 007over汉化）每个通知角标按所属 App 颜色显示或全角标统一颜色，新增角标边框与角标大小调节。源自 YV5B0 的 ColorBadge 1.4（GPLv3）。
- 彩色角标 · 边框版（英版）· ColorBadge EN 1.4-en3-zh1（liquid-me（原作 YV5B0）· 007over汉化）每个通知角标按所属 App 颜色显示或全角标统一颜色，新增角标边框与角标大小调节。源自 YV5B0 的 ColorBadge 1.4（GPLv3）。
- 程序坞布局 · Dock 五图标 · FiveIconDock 1.1-zh1（liquid-me · 007over汉化）Dock 放五个图标，图标大小可调；把第五个直接拖进去即可。
- 主屏幕布局 · 五列图标 · FiveColumns 1.1-zh1（liquid-me · 007over汉化）主屏幕每页五列图标，行数（4–8）、图标大小、名称隐藏与间距可调，小组件可适配网格。
- 锁屏时钟 · 图片数字时钟 · FlexClock 0.8-zh1（Lumid（原作 tr3tol）· 007over汉化）用图片数字拼成的锁屏时钟：基础/少女/Pixel/CRT/樱花五套数字，动画或静态，大小、间距、染色可调。移植自 FlexClock（GPL-3.0），适用于 iOS 27。
- Telegram 隐藏顶栏 · Hide Telegram Plaque 1.0-zh1（Fluxxis · 007over汉化）隐藏 Telegram 屏幕顶部的标牌。在 jinsb 里打开「应用」、选 Telegram 点「注入」。
- 控制中心样式 · 安卓快捷设置 · LineageQS 1.5-zh1（Fluxxis（源自 Lumid / makr）· 007over汉化）用安卓快捷设置面板替代控制中心，强调色可在 jinsb 设置里选；磁贴原地开关，移动数据、个人热点、夜览、定位等不再关闭面板。源自 Lumid / makr。
- 外观 · 去液态玻璃 · NoLiquidGlass 1.1-zh1（Fluxxis · 007over汉化）把液态玻璃换回 iOS 18 磨砂外观：Dock、文件夹、小组件等表面改模糊玻璃，图标去掉玻璃光泽。
- 主屏幕 · Linux 桌面 · PhoshHome 1.0-zh1（Fluxxis · 007over汉化）手机 Linux 风格主屏幕：细顶栏、大时钟、收藏胶囊，上滑打开应用抽屉；隐藏 iOS 图标网格与玻璃 Dock。
- 像素宠物 · PixelPet 1.3-zh1（Fluxxis · 007over汉化）可拖动的悬浮像素小伙伴（24 个角色：男生、动物、女生），会对点按、拖动、充电、低电量、音乐、夜间、通知与静音模式作出反应。
- 多任务小窗 · Qennnt Windows 1.11-zh1（qennnt · 007over汉化）打开应用切换器，长按应用卡片，该应用以小悬浮窗打开；窗口可拖动，红关、黄最小化、绿全屏。
- 动画速度 · 应用开关速度 · App Animation Speed 1.0.0-zh1（Myofa · 007over汉化）调节 SpringBoard 应用打开与关闭动画速度（1.0x 为原厂），可连带主屏幕与壁纸过渡。
- 动画 · 并行动画 · Parallel Animations 1.0.0-zh1（Myofa · 007over汉化）让符合条件的 SpringBoard UIKit 过渡从当前视觉状态直接开始，不必等上一个动画结束。
- 角标透明度 · Badge Opacity 2.0.0-zh1（Myofa · 007over汉化）调节通知角标不透明度，关闭时恢复原始透明度。
- 程序坞背景 · Dock 透明度 · Dock Opacity 2.0.0-zh1（Myofa · 007over汉化）调节标准 Dock 不透明度，不轮询视图树。
- 图标圆角 · Icon Radius 2.0.0-zh1（Myofa · 007over汉化）改变主屏幕图标图片裁切圆角，关闭时恢复每层原始值。
- 程序坞布局 · 侧边 Dock · Dock Edge 1.0-zh1（ApexT · 007over汉化）用 SpringBoard 自带 dockEdge 把 Dock 移到右边缘或左边缘，可隐藏 Dock 玻璃；关闭恢复底部。
- 主屏幕横屏 · Home Rotate 0.7（ApexT）整页横屏实验版。翻页时预留图标位置，调整文件夹标题空间，从 App 返回桌面时保留最近的有效方向。共享状态栏使用系统方向。
- 程序坞布局 · iPad Dock 增强 · iPad Dock Plus 0.6.1-zh1（ApexT（原作 Lumid）· 007over汉化）SpringBoard 自带悬浮 iPad Dock，带最近使用应用与 App 资源库按钮，可移除 App 资源库页面。源自 Lumid 的 iPad Dock 0.3（AGPL-3.0），适用于 iOS 27。
- 多任务窗口 · 台前调度外观 · Stage 0.7-zh1（ApexT · 007over汉化）Stage Manager 风格应用窗口：iPadOS 26 窗口控制（小圆点点开变玻璃卡）、大圆角加阴影、系统缩放把手，绿点全屏，带可拖到任意边缘的应用 Dock。
- 状态栏 VPN 名称 · VPN Display 0.4.2-zh1（ApexT · 007over汉化）VPN 开启时，其名称以小字显示在状态栏左侧时间下方。适用于 iOS 27。
- 动画 · 经典优雅动画 · Velvet 1.2.2（xiaochen）丝滑打断精调版：修复部分居中缩放小组件打开异常，优雅轻快打开与舒缓关闭（独立双滑块），App 与小组件连续打断不吞点击，经典壁纸缩放（零后台耗电，实时生效）。
- 返回手势 · 右边缘返回 · EdgeBack 1.0.0（xiaochen）全局右边缘左滑返回：单手从屏幕右侧边缘往左轻划松手即可返回上一页，无视觉弹窗与震动打扰；自动避开桌面、锁屏、键盘与右下角 ArcWin 小窗，横屏默认自动暂停防打游戏误触，零后台轮询省电。
- 多任务小窗 · 扇形小窗 · ArcWin 1.4.4（xiaochen）关闭静音省电与横屏全适配版：修复关闭抖音/视频小窗后后台继续发声耗电，横屏游戏小窗与气泡自动跟转正屏，魅族 4+1 扇形菜单，全边框 120Hz 自由缩放拉大全屏。
- 系统工具 · jinsb 保活 · StayCore 1.1.1（xiaochen）锁屏自动休眠省电版：防多任务划掉误杀，亮屏防冻结保活，锁屏自动释放锁让手机深度休眠，解锁自动恢复。
- 系统工具 · 智能省电 · EcoSleep 1.0.1（xiaochen）锁屏自动开启系统低电量模式降频省电、解锁恢复流畅；支持低电量自动开与插电自动关。
- 控制中心按钮样式 · CCButtonStyle 0.1.1-zh1（nezumi0627 · 007over汉化）控制中心按钮：改模块、圆形按钮与滑杆的背景颜色与圆角程度，染色保留玻璃或纯色替换。
- 控制中心整图背景 · ControlCanvas 0.1.4-zh1（nezumi0627 · 007over汉化）一张图片铺满所有控制中心模块，每个模块显示其下方那部分图片，像拼图拼成一幅设计；可自填图片 URL 或文件路径，空则用内置星系图。
- 状态栏音乐 · MusicHUD 0.1.17-zh1（nezumi0627 · 007over汉化）状态栏时钟下方两行显示正在播放的歌曲：标题与艺人（字号可调），长行横向滚动。点按播放/暂停，双击下一首；停止播放时隐藏。
- 状态栏 AirPods 电量 · PodsHUD 0.1.21-zh1（nezumi0627 · 007over汉化）状态栏电池下方显示 AirPods 电量，点按看左/右/充电盒；AirPods 未连接时隐藏。
- 图标形状 · 圆形图标 · RoundIcons 0.1.2-zh1（nezumi0627 · 007over汉化）主屏幕应用图标变圆形而非圆角方形，覆盖主屏幕、Dock、文件夹、App 资源库与聚焦搜索，关闭恢复原样。
- DSH 后台保活 · DSHGuard 1.0（Fengpooiiiu）给 DshIOS（Fish Pocket）用的后台保活：注入后用静音音频保持后台运行，避免被 iOS 挂起。
- 应用数据查看 · AppData 1.1.0-zh1（Fouad Raheb · mlgm · ChiinL · 007over汉化）上滑或长按应用图标查看占用大小、快速清缓存、打开数据文件夹，还能复制标识、强行停止、清角标、在 App Store 查看或用悬浮窗打开。
- 图标缩小与灵动岛玻璃 · LiquidFlow 1.0.0-zh1（ChiinL · 007over汉化）缩小主屏幕与程序坞图标让布局更紧凑，优化应用开合动画，并把灵动岛变成透明液态玻璃。
- 悬浮窗多开 · PullOverX 2.4.1-zh1（c1d3rDev · mlgm · akusio · ChiinL · 007over汉化）多个应用以悬浮窗打开，自由拖到任意位置，双指捏合任意角缩放，还有边缘把手快速切换最近/收藏/全部应用。
- 相机键双击动作 · DoubleCam 1.3.0-zh1（Made with Claude · 007over汉化）相机控制键单击、双击分别执行不同动作：打开相机、打开应用、运行快捷指令、手电筒、截图、锁屏、静音或无动作。
- 灵动岛小猫 · IslandPal 1.1.1-zh1（Made with Claude · 007over汉化）一只像素小猫住在灵动岛上或 Home 条上：在所有应用里走来走去、坐下、眨眼、蹦跳、打盹，点它可以摸摸。
- 分屏窗口 · SplitStack 0.4.6-zh1（Made with Claude · 007over汉化）iPad 式应用窗口：把应用边缘的小横条向内拖，应用变窗口；拖顶部移动，拖角缩放，甩到顶部或底部占半屏。
- 图标呼吸 · IconBreath 1.0（Eilan / miyou）主屏幕图标像波浪一样轻轻呼吸缩放，关掉开关恢复原样。
- 边角弧形菜单 · CornerMenu 0.11（Evan）液态玻璃边角弧形菜单：从边角滑出弧形按钮（主页、锁屏、控制中心、通知、截图、手电、播放、上个应用、Siri、静音），可动态添加应用、浮窗拖动排序。
- 充电功率 · ChargeWatt 1.0（jinsb）显示真实充电功率、电压电流和电池温度；插电时弹出功率胶囊，之后在灵动岛下方常驻一行小字。
- 锁屏同步歌词 · LockLyrics 1.0.0-zh1（katuneko0 · 007over汉化）在锁屏显示正在播放歌曲的同步歌词（滚动或双行），可调行数、位置、字号与时序。
- iPad 悬浮拉出 · PullOver Pad 0.2.6-zh1（c1d3r, Jond_ie · 007over汉化）PullOver Pro 的 iPad 适配版：从屏幕边缘把手把一个应用拉到当前应用之上，快速切换最近/收藏应用。
- 灵动岛点按长按互换 · Reverse Island 1.0.3-zh1（FreZZyBuilds · 007over汉化）互换灵动岛的点按与长按：点按展开，长按打开应用。
- Duo 状态栏 · 双卡版 DuoBar 2.8.1（Lober26 Community / Muse 修复 · 双卡适配）DuoBar Ring 双卡版：圆环底部两排信号点，上排主卡、下排副卡（单卡自动一排），可跟随灵动岛、锁定位置、显示电量百分比。
- 状态栏秒钟 · ClockSeconds 1.0.0（Luna）开启即生效：状态栏时间变成时:分:秒，每秒跳动，关掉自动恢复系统时间。无设置项。
- 抖音液态玻璃 · Luna版 0.2.0（Luna）抖音底部标签栏毛玻璃 + 大圆角，掀掉抖音自己的底栏背景层。目标适配抖音 iOS 41.7.0。
- 微信小助手 · Luna版 0.1.0（Luna）微信消息防撤回（第一版）：注入微信后在应用页开启，日志会写明挂上了哪个入口。
- 专辑封面流 · CoverFlow 1.0.1-zh1（nmt3325 · 007over汉化）Apple Music 里的经典 3D Cover Flow：横屏自动进入，真 3D 透视、地板倒影、惯性滚动，点封面翻到曲目列表，播放控制与快速定位专辑一应俱全。
- iOS 6 锁屏 · Six (LS) 1.0.6-zh1（nmt3325 (inspired by Skittyblock/SixLS) · 007over汉化）经典 iOS 6 锁屏：亮面时间日期条、可滑动解锁条与金属箭头、原汁原味 iOS 6 锁定/解锁音、相机抓手、壁纸暗角和绿色充电电池界面。
- 蜂窝主屏幕 · WatchHome 1.1.0-zh1（nmt3325 · 007over汉化）Apple Watch 风格蜂窝主屏幕：圆形图标六边形螺旋排列，双向拖动带惯性回弹，捏合缩放，watchOS 鱼眼边缘缩放，原生长按菜单，双击回正。
- 边控 · EdgeControl 1.5.0（TongCore）边缘效率面板：DIY 布局、双击/长按手势、指定 App 自动隐藏、多主题。
- 边播 · EdgePlay 1.4.0（TongCore）屏幕边缘唤出迷你播放器，支持 QQ 音乐 / 网易云 / 酷狗歌词与封面，可切换偏好并记住手选。
- 静盾 · QuietShield 1.0.0（TongCore）按关键词/App 静音营销通知，锁屏自动遮罩验证码与资金类敏感预览，支持试运行。
- 相机键连按动作 · CameraClick 修复版 1.3.6（基于 elixss 版机制重写）相机控制键按 1/2/3 次或长按分别执行不同动作：操作按钮、手电筒、静音模式、打开相机或按包名打开应用，各档可填不同包名。
- 抖音双击存相册 · DYYY 1.0.0（基于 DYYY Lite 精简版 2.6（huami1314/DYYY）改）抖音增强：去广告、最高画质、去水印；双击视频直接下载无水印原片存相册。
- MilkyWay 优化 · MilkyWay Plus 1.0.3（小凡修复源）配合 MilkyWay：游戏横屏悬浮窗方向自动跟随；拖到屏幕左右边缘外松手收纳，点箭头拉回；左上角三按钮扩大点击区域；同一应用只保留一个悬浮窗。四功能可分别开关。
- 锁屏音乐波浪 · Musik Sperrbildschirm 0.6-zh1（Flori201 · 007over汉化）音乐播放时，锁屏底部泛起平静的彩色波浪；暂停时柔和落下。只做视觉效果，不控制音乐。
- 隐藏 AI 按钮 · WhatsApp ohne Agenten 0.1-zh1（Flori201, Methodennamen aus WeA Lite von eskaseptian · 007over汉化）隐藏 WhatsApp 聊天列表右下角的圆形 AI 按钮，只改显示，不动消息。
- YouTube 增强 · YouTube Lite Plus 0.1-zh1（Flori201, nach YouTube Lite von 34306, YouTube-X von PoomSmart und YouMod von Tonwalter888 · 007over汉化）YouTube Lite 加强版：去广告、后台播放，并按 YouTube 内部广告标记额外过滤首页。
- 灵动岛玻璃渐变 · Island Fade 0.3-zh1（rodrialo1302 · 007over汉化）展开的灵动岛从黑色渐变为液态玻璃，黑色仍遮住物理岛。
- 灵动岛通知 · 小胶囊版 1.0（YangJiiii、F1Z · cy 定制）通知只占灵动岛一个小胶囊：左侧图标，右侧先显示名字，再分段滚动显示内容，点按打开通知；也可自动展开大通知。
- WhatsApp 玻璃气泡 · WhatsGlass 0.2.3-zh1（rodrialo1302 · 007over汉化）WhatsApp 聊天气泡变液态玻璃：收到的透明，发出的带色彩。
- 右边缘返回 · 文件 EdgeBack 0.1.0-zh1（Ramix · 007over汉化）给「文件」加上原生右边缘滑动返回手势（UIKit 导航）。
- 右边缘返回 · 设置 EdgeBack 0.1.0-zh1（Ramix · 007over汉化）给「设置」加上原生右边缘滑动返回手势（UIKit 导航）。
- 右边缘返回 · SideCut EdgeBack 0.1.0-zh1（Ramix · 007over汉化）给 SideCut 加上原生右边缘滑动返回手势（UIKit 导航）。
- 主屏幕小猫 · SpringPet 0.1.0-zh1（Ramix · 007over汉化）一只小虎斑猫在主屏幕上散步动画，不拦截触摸。
- 角标修复 · BadgeFix 0.1-zh1（King Tuất · 007over汉化）修复开关勿扰模式后红色角标在图标上放大铺满屏幕的问题；正常角标不受影响。
- 悬浮窗与聊天泡泡 · MilkyWay Fix 0.10-zh1（King Tuất · 007over汉化）iPadOS 风格的 MilkyWay 应用窗口，加上安卓式聊天泡泡：新消息时图标浮在屏幕边缘，内容直接显示在红色角标上代替横幅，点按看最近 3 段聊天并全屏打开。
- 刘海来电与图片暂存 · NotchCall 0.4-zh1（King Tuất · 007over汉化）刘海展开提示来电、插电、静音和音量；把图片拖到刘海上暂存，点左侧复制、点右侧展开并拖动调大小；验证码显示在刘海上点按复制，充到设定电量提醒拔线。为 iPhone 13（刘海机型）制作。
- 钢琴解锁 · PianoPad 0.2-zh1（King Tuất · 007over汉化）用钢琴弹奏解锁 iPhone：可设专属钢琴密码（最多 30 个音，不必与数字密码相同），或让每个琴键对应一位数字密码；有按钮与数字键盘互换。
- 玻璃灵动岛 · Glass Island（Lumid版） 0.8-zh1（Lumid · 007over汉化）灵动岛变成清透的液态玻璃，紧凑与展开状态都生效；玻璃压暗、挖孔融合、只剩双挖孔等可调。源自 khanhduytran0 的 LiquidGlassDynamicIsland（MIT），适用于 iOS 27。
- 图标形状 · 异形图标 · Icon Shapes 0.3-zh1（Lumid · 007over汉化）应用图标变成圆形、心形、圆角方形、六边形、花形、星形、水滴形、方形等，主屏幕、Dock、App 资源库及开关应用动画都生效，文件夹可选。适用于 iOS 27。
- 桌面飘雪 · 雪与雨 · Snow & Rain 0.2-zh1（Lumid · 007over汉化）锁屏和主屏幕飘雪、下雨或雪雨同下，可在时钟和图标后方或前方；数量、速度、大小、风力、不透明度可调，低电量模式可停止。适用于 iOS 27。
- 状态栏配色 · Status Colors 0.1-zh1（Lumid · 007over汉化）状态栏的时钟、信号、移动网络、Wi-Fi、电池、专注模式和静音图标各自独立配色，可填自定义颜色（#RRGGBB）；低电量仍为红色、低电量模式仍为黄色。适用于 iOS 27。
- 去液态玻璃 · noglass 0.1-zh1（meowfox · 007over汉化）把液态玻璃换回经典磨砂：Dock、文件夹与 App 资源库、搜索、通知、经典键盘、控制中心、经典 Wi-Fi 菜单等逐项开关。
- 图标重力 · Gravity（killed.wtf版） 1.0.46-zh1（killed.wtf · 007over汉化）主屏图标原地受 UIKit 重力影响：摇一摇在掉落与平滑还原间切换，倾斜改变落向，含页面与旋转恢复；重力、弹跳、摩擦、阻力可调，可包含 Dock。
- 运营商文字 · 运营商名称覆盖 · Carrier Override 1.0.2-zh1（jinsb · 007over汉化）实时改主/副 SIM 的运营商名称，或写入 StatusBarOverrides.archive 持久保存（注销后生效，可回滚恢复原名）；字段留空保留原名。
- 泰米尔数字 · 主屏全局 · Tamil Numerals 1.2-zh1（Santhosh · 007over汉化）整个 SpringBoard 使用传统泰米尔数字：时间、日期、电量百分比、通知、控制中心；小组件和第三方 App 在独立进程运行，不受影响。
- 锁屏时钟 · 泰米尔数字 · Tamil Lock Clock 1.2-zh1（Santhosh · 007over汉化）锁屏时间使用传统泰米尔数字，可调大小和位置。
- 微信净化 · 微信助手测试版 · WeChat Lite 0.9（MilkyWay Plus）微信广告过滤与界面精简：朋友圈、视频号硬广告、小程序、公众号、搜索推荐及发现页入口逐项开关，所有开关默认关闭。
- 图标重力 · Gravity（Lumid版） 0.2-zh1（Lumid · 007over汉化）在主屏幕摇一摇手机，图标掉落、弹跳并跟随倾斜，再摇一次飞回原位；也可自动启动，可包含 Dock 图标。适用于 iOS 27。
- iPad 程序坞 · iPad Dock（Lumid版） 0.3-zh1（Lumid · 007over汉化）SpringBoard 自带的悬浮 iPad Dock，带最近应用和 App 资源库（可分别开关）。需要 jinsb 2.0 或更新，适用于 iOS 27。
- 锁屏时钟 · 令和纪年 · Lunajin Reiwa 0.2.1-zh1（Skylo（sho 修改） · 007over汉化）Lunajin 三行锁屏时钟，日期显示为日本令和纪年格式 Rww MM/dd（曜日），例如 R09 01/01（金）；对齐、日期/电量显示、字号、间距、不透明度和颜色可调。

## 2027-01-02 每日兜底同步（新增 54、更新 12，合集 790 + Duo 5）

上游 132 源全量比对、同类汉化库 9 家无独有项、GitHub 仓库搜索前 100 探源、Issues 为 0。Adnan 两包上游回退（ControlCenterV2 2.0.17→2.0.11、DockFrosted 1.0.18→1.0.16），保留合集现有更高版本不降级。探针/测试/占位/混淆/作弊/超 192KB 脚本 17 个已记入排除清单。

| 插件 | 版本 | 分类 |
|---|---|---|
| 🔄 锁屏时钟 · 繁华日期 | 2.0.1 | 02 锁屏与通知 |
| 🔄 侧边栏音乐播放器 · EdgeMusic | 1.4.1 | 08 效率与手势 |
| 🔄 侧边全能效率面板 · EdgeQuickPanel | 1.7.3 | 08 效率与手势 |
| 🔄 灵动岛歌词 · Island Lyrics | 0.52.0 | 01 状态栏与灵动岛 |
| 🔄 录屏触摸指示 · BSTouch | 1.6.0-zh1 | 09 系统工具 |
| 🔄 应用抽屉 · AppDrawer | 0.9-zh1 | 03 主屏幕 |
| 🔄 桌面飘雪 · SnowTweak | 2.0.0-zh1 | 03 主屏幕 |
| 🔄 窗口旋转 · Milky Rotate | 0.3.2-zh1 | 04 程序坞与多任务 |
| 🔄 控制中心整图背景 · ControlCanvas | 0.1.6-zh1 | 05 控制中心 |
| 🔄 状态栏音乐 · MusicHUD | 0.1.18-zh1 | 01 状态栏与灵动岛 |
| 🔄 状态栏 AirPods 电量 · PodsHUD | 0.1.23-zh1 | 01 状态栏与灵动岛 |
| 🔄 状态栏胶囊 · 彩虹环状态栏 · Duo27 | 1.0.5-zh1 | 01 状态栏与灵动岛 |
| 🆕 微信文字转语音 · WeChat TTS | 0.36 | 06 应用增强 · 微信 |
| 🆕 微信语音助手 · WeChat Voice Host | 0.24 | 06 应用增强 · 微信 |
| 🆕 状态栏胶囊 · DuoCluster | 1.7.3-zh1 | 01 状态栏与灵动岛 |
| 🆕 悬浮程序坞 · iPad Dock（BARABA 版） | 1.0.3-zh1 | 04 程序坞与多任务 |
| 🆕 抖音双击评论 · Douyin Double-Tap Comment | 1.0 | 06 应用增强 · 其他应用 |
| 🆕 区域截图 · HBShot | 1.0.22 | 08 效率与手势 |
| 🆕 主屏幕下拉手势 · EZSwipe 27 | 1.0.5-zh1 | 08 效率与手势 |
| 🆕 文件夹透明 · Baobei Collection | 1.0.4 | 03 主屏幕 |
| 🆕 图标透明度 · IconAlpha | 1.0.1 | 03 主屏幕 |
| 🆕 桌面功能合集 · Desktop（冷冷版） | 1.0.11 | 03 主屏幕 |
| 🆕 双击锁屏 · Double Tap Lock（冷冷版） | 1.0.4 | 08 效率与手势 |
| 🆕 分屏小窗 · Floating Window（冷冷版） | 1.0.29 | 04 程序坞与多任务 |
| 🆕 底部横条变色隐藏 · HomeBar（冷冷版） | 1.0.3 | 03 主屏幕 |
| 🆕 灵动岛通知 · Island Notify（冷冷版） | 1.0.2 | 02 锁屏与通知 |
| 🆕 状态栏双行时间 · Status Clock（冷冷版） | 1.0.3 | 01 状态栏与灵动岛 |
| 🆕 精确位置控制中心开关 · PreciseCC | 2.0 | 05 控制中心 |
| 🆕 精确位置开关 · PreciseToggle | 1.0 | 09 系统工具 |
| 🆕 自动拒绝粘贴 · NoPaste Deny | 1.0.0-deny | 07 隐私与隐藏 |
| 🆕 状态栏时间加秒 · Clock Seconds | 1.1 | 01 状态栏与灵动岛 |
| 🆕 微信防撤回 · WeChat Anti-Revoke（雪糯版） | 2.0 | 06 应用增强 · 微信 |
| 🆕 灵动岛通知增强 · Lagoon Plus | 1.2.1 | 02 锁屏与通知 |
| 🆕 悬浮窗口增强 · MilkyWay Plus | 1.8 | 04 程序坞与多任务 |
| 🆕 控制中心网络详情 · CCNet | 0.2.0-zh1 | 05 控制中心 |
| 🆕 状态栏胶囊 · 三合一状态环 · DuoBar Ring（34306 移植版） | 1.0 | 01 状态栏与灵动岛 |
| 🆕 微信防撤回 · 带提醒版 | 2.4 | 06 应用增强 · 微信 |
| 🆕 微信 iPad 登录 · WeChat Pad Login | 0.3 | 06 应用增强 · 微信 |
| 🆕 液态玻璃角标 · GlassBadge 2.4 | 2.4-zh1 | 03 主屏幕 |
| 🆕 图标动态动画 · LiveIcons | 0.4-zh1 | 03 主屏幕 |
| 🆕 框选截图 · Snapper | 1.2.6-zh1 | 08 效率与手势 |
| 🆕 小组件色调渲染 · WidgetTintLock | 0.6.0-zh1 | 02 锁屏与通知 |
| 🆕 应用分身代理 · CraneLite Proxy | 1.0.0-zh1 | 09 系统工具 |
| 🆕 应用分身窗口 · CraneWay | 1.4.1-zh1 | 04 程序坞与多任务 |
| 🆕 图标单色染色 · Tint18 | 1.0-zh1 | 03 主屏幕 |
| 🆕 彩虹主页条 · RGB Home Bar | 1.1.0-zh1 | 03 主屏幕 |
| 🆕 截屏通知倍增 · Screenshot Multiplier | 1.1.0-zh1 | 11 趣味娱乐 |
| 🆕 侧边快捷打开 · PullOver X | 0.3-zh1 | 08 效率与手势 |
| 🆕 上下分屏 · SplitView | 1.0.0-zh1 | 04 程序坞与多任务 |
| 🆕 悬浮窗专业版 · Floating Window Pro | 2.9.5-zh1 | 04 程序坞与多任务 |
| 🆕 左侧竖排程序坞 · VerticalDock | 0.3-zh1 | 04 程序坞与多任务 |
| 🆕 锁屏充电提示 · ChargeHUD (Preview) | 0.1.1-zh1 | 02 锁屏与通知 |
| 🆕 圆形图标 · CircleIcons | 1.1-zh1 | 03 主屏幕 |
| 🆕 全面屏手势 · XGestures (Mr Mohsen) | 0.2.7-zh1 | 08 效率与手势 |
| 🆕 去除图标玻璃 · NoIconGlass | 1.2.0-zh1 | 03 主屏幕 |
| 🆕 透明 Dock · TransparentDock | 1.0.0-zh1 | 04 程序坞与多任务 |
| 🆕 虚拟定位 · FakeLocation | 1.0.0-zh1 | 07 隐私与隐藏 |
| 🆕 完整日期 · IOS 18 Date | 1.1.9-zh1 | 02 锁屏与通知 |
| 🆕 主屏幕天气 · Skyground | 1.0.1-zh1 | 03 主屏幕 |
| 🆕 锁屏歌词 · Conure LockLyrics | 2.8-zh1 | 02 锁屏与通知 |
| 🆕 合盖锁屏 · CloseLock | 1.5-zh1 | 09 系统工具 |
| 🆕 主屏幕小猫 · Tilcayo | 2.2-zh1 | 11 趣味娱乐 |
| 🆕 窗口多任务 · Milky Glass | 0.5.5-zh1 | 04 程序坞与多任务 |
| 🆕 动画速度 · Animation Speed | 0.1-zh1 | 10 外观动画 |
| 🆕 经典小白条 · Classic Home Bar | 0.1-zh1 | 03 主屏幕 |
| 🆕 Instagram 增强 · Instagram++ Lite | 1.1.0-zh1 | 06 应用增强 · 其他应用 |
| 🆕 WhatsApp 增强 · WhatsApp++ Lite | 0.4.0-zh1 | 06 应用增强 · 其他应用 |

## 2027-01-02 特殊栏位与精简优化收录
- 通知横幅动画 · Banner Flux (Alpha) 0.1.10-zh1（99 特殊 · 实验/损坏/慎用）通知横幅改成经典横幅或灵动岛样式，三种入场动画（柔和回弹/玻璃药丸/果冻），圆角玻璃、按 App 取色，长文点按展开。
- 应用数据文件管理 · DataLite BROKEN 3.0-zh1（99 特殊 · 实验/损坏/慎用）长按 App 图标进入「应用数据」文件管理：浏览应用容器/App Group，预览图片、编辑文本/plist（保存留 .bak）、复制/移动/重命名/删除、ZIP 解压压缩、从 iCloud 等导入。
- 图标重力（已禁用） · Gravity 1.1-zh1（99 特殊 · 实验/损坏/慎用）原意摇一摇让主屏幕图标掉落；当前包脚本已被作者禁用，只打日志，无任何功能，设置项无效。
- 一键关闭应用（已禁用） · AppKiller 1.0-zh1（99 特殊 · 实验/损坏/慎用）原意一键关闭全部应用；当前为作者禁用占位包，只打日志，不关闭任何应用。
- 充电特效（已禁用） · ChargeFX 1.0-zh1（99 特殊 · 实验/损坏/慎用）原意充电覆盖层特效；当前为作者禁用占位包，只打日志，不改充电界面。
- 启动动画（已停用） · LaunchFX 1.0-zh1（99 特殊 · 实验/损坏/慎用）原意调整 App 启动动画时长；当前脚本已停用，只打日志，设置项无效。
- 桌面鹅（已停用） · MobileGoose 1.1-zh1（99 特殊 · 实验/损坏/慎用）原意一只鹅在主屏幕走动、冒 HONK 气泡、可拖动；当前脚本已停用，只打日志，设置项无效。
- 动画实验室（已停用） · MotionLab 1.0-zh1（99 特殊 · 实验/损坏/慎用）原意全局缩放 UIView 动画时长；当前脚本已停用，只打日志，设置项无效。
- 列表动画（设置版） · Cask 3（设置） 1.0.6-zh1（99 特殊 · 实验/损坏/慎用）Cask 3 列表入场动画的设置 App 版，16 种效果样式可调时长。
- 内购解锁 Armor · Armor Sandbox 内购解锁 1.0-zh1（99 特殊 · 实验/损坏/慎用）Armor Sandbox 本地 StoreKit 内购解锁：拦截 SKPaymentQueue，伪造已购交易回传应用并记住商品 id，运行至应用关闭。
- 内购解锁 Matter · Matter Sandbox 内购解锁 1.0-zh1（99 特殊 · 实验/损坏/慎用）Matter Sandbox 本地 StoreKit 内购解锁：拦截 SKPaymentQueue，伪造已购交易回传应用并记住商品 id，运行至应用关闭。
- 会员查询自动回复 · 会员查询自动回复 0.1.2-zh1（99 特殊 · 实验/损坏/慎用）微信指定聊天发手机号，自动回复黑金/会籍卡/私教卡/签到/合同并同步人脸，移植自 ReproPerf。
- Instagram 阿拉伯语界面（记录上传版） · Arabize - Instagram 1.0.0-zh1（99 特殊 · 实验/损坏/慎用）把 Instagram 界面文字换成阿拉伯语：阶段1记录界面字符串，阶段2按服务器词典替换。注入 Instagram。
- Instagram 阿拉伯语界面（自动版） · InstaAuto 1.0.0-zh1（99 特殊 · 实验/损坏/慎用）全自动把 Instagram 界面换成阿拉伯语：内置英阿词典替换，新界面文字在线翻译后缓存。注入 Instagram。
- 鲸鱼娘桌宠 · Whale Pet 1.20-zh1（99 特殊 · 实验/损坏/慎用）悬浮所有界面的鲸鱼娘桌宠：平滑浮动、点按/拖动、自动换表情和气泡。
- 微信增强（骨架版） · WeChatPlus 0.1.0-zh1（99 特殊 · 实验/损坏/慎用）微信增强骨架验证版：仅启动日志与开关回显，无 hook、无实际功能。注入微信。
- 截屏检测绕过 · Capture Spoof 1.5-zh1（99 特殊 · 实验/损坏/慎用）让 SpringBoard 报告未在截屏/录屏：hook UIScreen.isCaptured 恒返回 false、UITraitCollection.sceneCaptureState 恒返回未截屏。
- 游戏透视覆盖层 · ESPOverlay 2.8-zh1（99 特殊 · 实验/损坏/慎用）在 SpringBoard 绘制 ESP 透视框：从本地 ESPHost HTTP 服务（默认 http://127.0.0.1:8710/esp）轮询坐标，画方框/连线/骨骼/背敌标记，需另有数据源。
- 通知音效 · NotiSound 2.1.2-zh1（99 特殊 · 实验/损坏/慎用）按 App 分别设置通知音效，并可按发信人/关键词换声音；含预设音、音量、静音开关尊重、VIP 穿透静音、免打扰时段、从 URL 导入声音等（PRO 功能 Open Beta 暂免费试用）。
- TikTok 自定义界面（演示） · TikTok Custom View 1.0.5-zh1（99 特殊 · 实验/损坏/慎用）注入 TikTok 后隐藏其全部界面，换成一张自定义卡片（标题/副标题可改，带一个弹窗按钮）。
- 全透立体遮罩增强 · 全透立体遮罩增强 1.0.3-zh1（03 主屏幕）【优化版·精简】为图标叠加“全透立体遮罩”的玻璃特效层，并在图标下方加透明贴边阴影（默认 35% / 2pt）。叠加图与 10 档阴影已内嵌，无需把主题文件夹放入 jinsb/Themes；可在设置中开关玻璃叠层/图标阴影，并调节阴影不透明度与模糊。 本版将内嵌图片重编码精简（原尺寸不变，叠加图无损、阴影 alpha 近无损），脚本体积降至驻留上限内，功能与原版一致。
- Duo 状态栏 · Duo状态栏 1.0.4-zh1（01 状态栏与灵动岛）【优化版·精简】调整双卡信号、紧凑布局、灵动岛跟随与网络制式识别。请勿同时开启其他 DuoBar。 本版将内嵌状态栏素材降至 102px（34pt 显示的 @3x 分辨率）并量化精简，脚本体积降至驻留上限内，功能与原版一致。
- 桌面宠物 · Shimeji 1.2-zh1（11 趣味娱乐）【优化版·精简】小家伙们住在你的主屏幕上：走来走去、爬屏幕边缘、绕着灵动岛爬并吊在下面、站在程序坞上（iPad 程序坞也可以）、打盹，还能被抓起来扔出去。也可以加载你自己的 Shimeji 宠物包。本版将内置帧图降尺寸、量化并去除重复帧，脚本体积降至驻留上限内，功能与原版一致（画面略柔和）。原作：Skylo 的 Sproutling 分支，TomerGamerTV 制作，受 pixelomer 的 Shijima 启发。

## 2027-01-02 15:34 盯梢同步
更新40、真新增15（含PEER2）、atlas收196（Didi105/m1omoe27/其余64），合集1025。atlas pending剩197（Didi147+skip50已登记），NetSpeed上游403待补抓。明细见 goals/jinsb/hidden_files/sync-20270102-1534/ stageB/stageC manifest。

## 2027-01-02 16:13 盯梢同步
更新12（真更新11+小修1，冷冷分屏包内号1.0.37）、防二改2只更新指纹、NEW14（Duo三件进duo）、新仓库独有19（99特殊2），合集1055+duo8。二货网速403挂账。明细见 goals/jinsb/hidden_files/sync-20270102-1613/ out-*/报告.md。

## 2027-01-02 16:43 盯梢同步
更新24（tiendz2k 锁屏粒子特效/桌面粒子特效超192KB拆原版+精简版并列，净+2）、指纹更新2只更新指纹、新增14（合集13+Duo源1：CamControl-Duo）、更新替换2（WeA Lite 1.11.15、BatteryGIF 1.0.3），合集1070+duo9。brputk 源7件收录并登记盯梢；keyboard18.probe 为 test 探针记 excluded 不收。二货网速403挂账。明细见 goals/jinsb/hidden_files/sync-20270102-1643/ stageA/stageB notes。
新增：相机键动作 · Duo 相机控制键 · CamControl-Duo 0.5-zh1；动画加速 · 主屏幕动画加速 · iOS FPS Booster 1.0.0-zh1；动态壁纸 · 视频动态壁纸 · Live Wallpaper 1.1-zh1；悬浮手势按钮 · GestureHUD 0.1.2-zh1；相机键动作 · 相机键双击弹出应用 · Camera Pop 0.6.5-zh1；底部横条状态 · Home Bar 状态色条 · Home Bar Status 0.5.0-zh1；输错密码警报 · Intruder Alert 1.3.1-zh1；图标主题 · SnowBoard Lite（轻量版） 0.2-zh1；时钟位置 · AIM 时钟移位 0.1-zh1；关于页面美化 · About 18 1.0.1-zh1；开关应用动画 · iOS 18 风格缩放 · Anim 18 1.1.6-zh1；图标外观 · iOS 18 扁平图标 · Icon 18 1.0.0-zh1；图标单色染色 · Solstice 1.0.1-zh1；屏幕分辨率 · Upscale 1.0.1-zh1。
更新：屏幕边缘光效 · Siri 彩色光晕 · SiriGlow 2.1-zh1；快捷托盘 · App Holders 1.2.0-zh1；悬浮程序坞 · Flow Dock 1.1.0-zh1；图标自由摆放 · Free Place 1.1.0-zh1；安卓导航栏 · Nav Buttons 1.1.0-zh1；美团众包风控对抗 · 美团盾 1.6.0；资源库主屏幕 · Library Home 1.13-zh1；程序坞背景 · 隐藏 Dock 背景 · Ẩn nền Dock 1.2-zh1；程序坞布局 · iPad 式 Dock · Dock như iPad 1.1-zh1；字体更换 · Font chữ 1.1-zh1；图标圆角 · Bo góc biểu tượng 1.1-zh1；图标主题 · Theme biểu tượng 1.2-zh1；密码键盘主题 · Theme phím passcode 1.2-zh1；锁屏粒子特效 · 精简版 · Hiệu ứng màn hình khoá 3.6-zh1；锁屏粒子特效 · 原版 · Hiệu ứng màn hình khoá 3.6-zh1；桌面粒子特效 · 精简版 · Hiệu ứng màn hình chính 2.6-zh1；桌面粒子特效 · 原版 · Hiệu ứng màn hình chính 2.6-zh1；电池变色 · ColorBattery 1.1-zh1；控制中心按钮样式 · CCButtonStyle 0.1.4-zh1；控制中心整图背景 · ControlCanvas 0.1.18-zh1；状态栏音乐 · MusicHUD 0.1.21-zh1；状态栏 AirPods 电量 · PodsHUD 0.1.28-zh1；图标形状 · 圆形图标 · RoundIcons 0.1.4-zh1；应用卡片吸入灵动岛 · Slipstream 1.0.1-zh1；微信防撤回 · 带提醒版 2.9；灵动岛歌词 · Island Lyrics 0.113.0；WeA Lite 1.11.15-zh1；BatteryGIF 1.0.3-zh1。

## 2027-01-02 17:13 盯梢批次
更新12：CamControl-Duo 0.6-zh1(duo)、Siri光晕2.4-zh1、FlowDock1.2.0-zh1、FPSBooster1.1.0-zh1、HBAppData1.1、冷冷分屏1.0.38、LibraryHome1.16-zh1(99)、MusicHUD0.1.22-zh1、Slipstream1.0.3-zh1(99)、悬浮窗扇形1.1.0、灵动岛歌词0.115.0、桌面正在播放1.1.1-zh1。同版无实质变化不重发2：CameraControl1.5-zh1、Sproutling0.12-zh1（只对齐指纹）。指纹不降级对齐5：CameraClick、冷冷HomeBar、ControlCenterV2、WeaLite、BatteryGIF。
新增32：exlon360十八件、iOS19控制中心、SunShadow、冷冷分屏定制版、胶囊Siri(99)、ScreenSnip、DynamicPeninsula、MilkySidebar、TouchDot、n-gd六件（Boutons/DittoLink(99剪贴板外传)/NoFavorite/PCBattery/PatternLock/VibrationTile，组包验证通过）。合集1102+duo9。DuoBar去线版同id变体未收待jing决定；二货网速仍403挂账。

## 2027-01-02 17:43 盯梢批次（新增5+转载指纹3）
新增5：侧边功能按钮 1.0（常熟阿诺中文原包，08 效率与手势，单击/双击静默运行快捷指令，与 PullOver Pro 同侧重叠已标注）；程序坞布局 · 侧边程序坞 · DockDuo 0.3-zh1（YV5B0 汉化，04，Beta，勿与 iPad Dock/Dock5/ArcDock/Atria/DuoBar 同开，choice 右侧/左侧双值兼容 Right/Left）；动态壁纸 · 视频壁纸 · Video Hintergrund 0.3.1-zh1（Flori201 汉化，02，照片/文件/Mixkit/Apple/自填链接选源，联网下载已标注，choice 两者/主屏幕/锁屏与填充/适应双值兼容德语原值，面板全中文）；状态栏时钟 · 左上角时钟网速 1.0.0（manboy 中文原包，01，only:bar，关内置 2nd/NetHUD 防重复）；桌面美化 · 大口桌面美化 1.0（大口吃饭中文原包，03，已删简介夸克推广链接保留署名）。合集1107+duo9。sidebutton/clocknethud 无图标补 B 深空发光图标；videohintergrund/desktopbeauty 上游图标文件不在下载包内，亦补 B 图标（dockduo 用原 iconData），5 图标在 icons.zip。
转载指纹3（不替换包）：com.skylo.keyboard18、local.classichomebar、com.vityaig1.tilcayo 为 rAze-ux 源机翻转载我们汉化包，sources.json 已对齐 upstream_version/sha256 止唤醒；该源后续「更新」先比对脚本防误收。

## 2027-01-02 17:43 盯梢批次（更新17）
真更新15：CamControl-Duo 0.7-zh1(duo，新增微信扫一扫)、HBAppData 1.3、Siri光晕 2.5-zh1、美团盾 1.8.0(99，功能记忆/防止派单/解除截图限制/去水印)、桌面正在播放 1.1.4-zh1、冷冷分屏定制版 1.0.37.4、LibraryHome 1.19-zh1(99，灵动岛移出刘海)、Mitsuha 0.1.1-zh1、框选截图 0.6.5-zh1（截图外框效果）、动态半岛 2.4.0-zh1（应用实时活动，脚本贴192KB上限已标注）、玻璃灵动岛 0.1.2-zh1、锁屏音乐波浪 0.6.2-zh1（上游仅升版本号）、Slipstream 1.1.0-zh1(99，上游改名Chomp+饥饿小怪，脚本贴192KB上限已标注)、悬浮窗扇形 1.2.1（红黄绿点）、灵动岛歌词 0.116.0（紧急回滚0.113）。纯版本号2：WhatsApp隐藏AI按钮 0.1.2-zh1、YouTube增强 0.1.2-zh1（脚本逐字相同）。合集1107+duo9不变。
