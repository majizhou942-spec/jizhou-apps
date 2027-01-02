# 吉宙视频解析（videoparse）

抖音 / X / Instagram 单作品解析下载，下载到相册 `Pictures/JizhouParse`。
纯原生 Activity、界面全部代码构建，无 androidx / 第三方依赖。

- 包名：`com.jizhou.videoparse`
- 当前源码版本：**v1.9（versionCode 10）**
- minSdk 26 / targetSdk 34，权限：`INTERNET`、`REQUEST_INSTALL_PACKAGES`
- 入口：`MainActivity`（含分享 `ACTION_SEND text/plain`）、`UpdateFileProvider`（更新 APK 只读分发）

## 构建

工具链在 `../../toolchain/`（Temurin JDK 17、build-tools 34.0.0、android-34 平台），
手动流水线，不用 Gradle、不联网拉依赖：

```bash
cd ~/workspace/jizhou-apps/src/videoparse
./build.sh
# 输出：~/workspace/jizhou-apps/dist/videoparse.apk（已 zipalign + 签名）
```

流水线：`aapt2 compile` → `aapt2 link`（生成 R.java）→ `javac -cp android.jar` → `d8` → 塞入 `classes.dex` → `zipalign` → `apksigner`。
签名密钥在 `../../keystore/`，`build.sh` 从同目录 `keystore.properties` 读密码，密码不进源码。

## 功能清单（v1.8：去掉主页批量，只留单个作品）

- 粘贴分享文字/链接自动提取 URL；启动时自动读剪贴板（有可识别链接才填入）；分享到本 App 直接解析。
- 抖音单作品：`v.douyin.com` 短链跟随跳转；`iesdouyin.com/share/{video,note}/{id}/` 分享页解析 `window._ROUTER_DATA`；图集取原图；视频去水印（`playwm`→`play`），逐档探测 `ratio=default/2160p/1440p/1080p`，用 Range 请求 + MP4 `tkhd` 读文件实际分辨率/大小，取最高一档并如实标注，次优档作备用下载地址。
- X 单帖：`api.fxtwitter.com` 主接口（图片 `name=orig` 原图、视频按码率取最高 variant 并探测实际分辨率）；失败依次备用 `api.vxtwitter.com`、`cdn.syndication.twimg.com/tweet-result`。X 主页链接提示只解析单个帖子。
- Instagram 单帖：`instagram.com/{p,reel}/…/embed/captioned/` 等 embed 页解析 `contextJSON`（图集轮播、视频最高版本、图片最大尺寸）；失败备用 `ddinstagram.com` / `vxinstagram.com` 的 og 标签。IG 主页链接提示只解析单个帖子；私密帖有明确提示。
- 下载：MediaStore 写入相册 `Pictures/JizhouParse`（文件名 `jizhou_{平台}_{id}_{序号}.{ext}`），多备用地址逐个重试、5xx/超时自动重试，校验返回不是网页、文件不小于 1KB，失败给出原因。
- 历史记录：最近 20 条存 SharedPreferences，可点选回填、可清除（有确认框）。
- 检查更新：读 `https://raw.githubusercontent.com/majizhou942-spec/jizhou-apps/main/videoparse/version.json`（启动时每天最多自动查一次，也可手动查），有新版弹窗说明，下载 APK 到 `cache/updates/`（带进度、可取消、校验 ZIP 头），经 `UpdateFileProvider` 调起安装；无「安装未知应用」权限时弹窗引导去设置，回来自动续装。失败文案含 GitHub 需 VPN 的提示。

## 与原版 v1.6 的差异

1. **版本号**：1.6 / versionCode 7 → **1.7 / versionCode 8**。包名、权限、min/target SDK、图标、主题、Activity/Provider 与原版完全一致（`aapt2 dump badging` 对比仅版本号一行不同；Manifest 结构对比仅版本号与源码行号不同）。
2. **签名不同（重要）**：原版旧密钥已丢失，本版用新密钥签名（证书 CN 不同）。**不能覆盖安装旧版**，用户需先卸载 v1.6 再装 v1.7 一次（历史记录会随卸载清掉）；之后版本用同一新密钥即可正常覆盖/应用内更新。注意 v1.6 内的「检查更新」下载到 v1.7 也会因签名不一致装不上，必须手动卸载重装这一次。
3. **源码为反编译重建**：由 v1.6 APK 经 jadx 反编译后人工整理成可维护源码（变量命名、lambda、注释），界面文案与逻辑逐字/逐条还原；dex 中全部中文文案与 URL 字符串集合与原版完全一致。图标 PNG 与自适应图标 XML 直接复用原版资源。
4. 反编译失败的两个方法（`douyinItemResult`、`parseXFallback`）用 jadx `--show-bad-code` 输出人工还原；其中几处明显是反编译错位（如备用封面赋值条件、空判断方向）按原意修正，行为与原版意图一致。
5. 极少数无行为影响的写法差异：更新下载进度百分比格式化固定 `Locale.US`（原版用系统默认区域）；`currentVersionCode/Name` 取不到包信息时的兜底值仍保留原版的 6 / "1.5"（正常情况下取不到的概率为零，未改）。
6. 未做任何功能增删，未改解析入口。

## 解析入口连通性自测（2026-12-30，本机网络，单次请求）

| 入口 | 结果 |
|---|---|
| `api.fxtwitter.com/{user}/status/{id}` | ✅ 200，返回正常 JSON |
| `api.vxtwitter.com/{user}/status/{id}` | ⚠️ 403 Cloudflare「Just a moment」挑战页（本机出口 IP 被拦，手机网络未必；属限流/拦截而非域名失效） |
| `cdn.syndication.twimg.com/tweet-result` | ⚠️ 403（可达但拒绝，疑似现需额外参数） |
| `www.iesdouyin.com` / `www.douyin.com` | ✅ 200 |
| `www.instagram.com` | ✅ 200 |
| `www.ddinstagram.com` | ❌ 空响应（curl 52，根路径与帖子路径均如此，疑似服务已停/被墙；代码里失败会自动切到 vxinstagram） |
| `www.vxinstagram.com` | ✅ 200 |
| 更新 `version.json`（raw.githubusercontent.com） | ✅ 200 |

即：X 主入口、抖音、Instagram embed、vxinstagram 均可用；X 两个备用入口和 ddinstagram 目前降级，但都有下一级兜底或主入口可用，未擅自更换入口，后续如需可再评估替换。

## v1.8 变更（2027-01-01）

- 去掉抖音主页批量整个功能：界面上「登录抖音」入口、WebView 网页登录、主页作品收集/勾选批量列表全部删除（网页登录登不上，用户确认去掉）。
- 只留单个作品解析：抖音/X/Instagram 单视频、图集、帖子；粘贴主页链接会提示改粘具体作品链接。
- 历史记录、下载、检查更新等其他功能全部保留。

## v1.9 变更（2027-01-02）

- 界面优化：按钮按下变深+水波纹、禁用变灰，输入框/媒体行加边框卡片，封面圆角。
- 下载反馈：点下载全部/勾选/单个立刻有提示，下载中按钮禁用变「下载中…」，每项显示下载中/已下载/重试，进度和完成提示写清新下/跳过/失败数。
- 防重复：正在下载时重复点击只提示不开第二轮；同一批同一文件只下一次；下载前查相册 Pictures/JizhouParse 已有同名文件就跳过并提示已经下载过了，在相册删了则可重新下载。文件名序号按作品内固定序号（不再按勾选顺序），保证同文件同名可判重。解析完自动把相册已有的标「已下载」。
- 解析入口和其他功能未动。
