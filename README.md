# jinsb 中文插件合集

把各开源 jinsb 插件源里能用的插件汇集、去重、汉化成一个合集源，共 414 个插件。每个插件的功能说明见 [CATALOG.md](CATALOG.md)，上游源与许可证见 [SOURCES.md](SOURCES.md)，机器可读同步清单见 sources.json。

## 添加源

在 jinsb 的 Sources（插件源）页添加：

```
https://raw.githubusercontent.com/007over/jinsb-zh/main/repo.json
```

## Duo 专属合集

iPhone Duo 专属插件（普通 iPhone 无法使用）单独成源：

```
https://raw.githubusercontent.com/007over/jinsb-zh/main/duo.json
```

## 版本规则

- 我们汉化/改过的包：版本号为「原版号-zh1」（如原版 1.0.5 → 1.0.5-zh1）。在 jinsb 的版本比较下，汉化版高于同版原版（可作为更新推送），原作者的下一个版本又高于汉化版（不会挡住上游更新）。
- 原样收录的中文原包：保持原作者版本号不变。
- 已有现成汉化合集（Tieyingcai1）自带的 .1 修订号已归一化为 -zh1。

## 署名与免责

- 全部插件版权归原作者，汉化与合集整理保留原署名；各上游源、仓库与许可证见 SOURCES.md，无许可证的上游已注明。
- 本合集只翻译显示文字与做必要的选项值兼容，不改变插件功能逻辑（个别为中文系统做的匹配补丁已在 CATALOG 备注）。
- 插件未经逐个真机测试；Houdini27 一批为作者自述的实验性插件。安装前请看 CATALOG 里的 ⚠️ 风险与冲突备注，自行判断。插件注入需要 jinsb 保持后台，注销主屏幕（Respring）后需重新注入。
- 无图标插件的图标由合集补制：深空发光风格，图形取自开源图标库 Lucide（ISC 许可），按插件功能与分类配色。

## 问题反馈

插件装不上、汉化错误、功能异常，或想收录新的插件源，请到 [Issues](https://github.com/007over/jinsb-zh/issues) 提交。反馈时请写清：插件名称和版本、你的设备型号与 iOS 版本、具体现象（有截图更好）。维护者会定期查看并处理。
