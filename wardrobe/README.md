# 衣橱

手机本地AI换装：选照片 → 手指涂抹要换的衣服 → 点预设女装 → 换装。
基于开源 Local Dream（作者 xororz，https://github.com/xororz/local-dream），CC BY-NC 4.0，个人自用。
第一次用在软件里下载模型：推荐 CyberRealistic v10 DMD2（约3.75GB，骁龙8 Gen3），备选 Absolute Reality（约1.1GB）。下载后断网可用。

v1.1（versionCode 2）：修复 v1.0 点开闪退（手动打包漏了协程 Main 调度器服务文件和 DataStore proto 等运行时包），并瘦身到约 49MB——只保留骁龙 8 Gen3（Hexagon V75）的 QNN 库，去掉 DiT 引擎（FLUX/Z-Image 等 DiT 模型在本版不可用，衣橱的 SDXL/SD1.5 换装不受影响）。

v1.2（versionCode 3）：修复系统大字体下界面挤爆——应用内封顶字体缩放，顶部一行、模型下载压成横幅、照片区占最大、涂抹工具一行装下、两排预设衣服名可见、换装按钮固定底部，一屏装下。

## v1.3

- 「自动选」一键检测并选好衣服（SegFormer 分割，本地运行，自动避开脸/手臂/腿），手动涂抹保留作修正。
- 预设衣服卡片改真实衣服照片图（Pexels 免费图库）。
- 照片区「换照片」「去掉」双按钮；修底部黑色空区；模型下载到100%后显示解压安装进度。
