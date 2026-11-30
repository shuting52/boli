# 懒得找了 · 液态玻璃 (LandezhaoleGlass)

免费资源导航：网站 + Android App，全套液态玻璃 UI。

- 网站：https://landezhaole.pages.dev/ —— 打开就用，不用安装
- App：最新版 v1.3.17（versionCode 122），安装方法见下面

## 预览

![网站首页](docs/preview/website-home.jpg)

*网站首页：搜索 + 21 类 2618 个站点*

![网站提示词库](docs/preview/website-prompts.jpg)

*网站提示词库：642 条 AI 生图 / AI 视频提示词，点卡片复制即用*

<img src="docs/preview/app-cf-nav.jpg" width="300" alt="App：CF 导航">

*App：CF 导航页，103 个客户端 App*

## 网站：打开就用

https://landezhaole.pages.dev/

- 导航：21 类、2618 个站点，站内搜 / 必应 / 百度 / B 站 / 网盘 / 谷歌多引擎
- 提示词库：642 条（AI 生图 577、AI 视频 49、其他 16），点卡片展开全文、复制即用
- 图库 4719 件、姿势 1439 条、试穿、魔法网络大全 260 款、CF 导航 103 个客户端 App、Muse 视频提示词 254 条、白膜视频 7 条
- 工具箱：37 个小工具（本站功能 10 个 + 文案娱乐 / 文本工具 / 生活计算……）

## 安装 App

最新版：**v1.3.17**（versionCode 122，约 23.8 MB）

1. 下载 APK（二选一）：
   - 网站顶栏「下载 Android App」：https://landezhaole.pages.dev/app.apk（永远是最新版）
   - GitHub Releases：https://github.com/shuting52/landezhaolexiangmu/releases/latest（boli-1.3.17.apk）
2. 手机上点开 APK 安装，首次安装允许「安装未知应用」一次
3. 直接覆盖安装，装好打开就用；以后点 App 里「检查更新」自更新

要求：Android 6.0+（minSdk 23）

App 里有：导航、图库、姿势、试穿、提示词库、Muse 视频提示词、魔法网络大全、CF 导航、白膜视频、视频下载（B 站 / 快手 / 抖音 / 小红书）、应用下载、自定义背景（每小时换一张）、文字颜色、液态玻璃。

## 从源码构建

App（Android，JetBrains Compose Multiplatform + Backdrop 液态玻璃 2.0.1）：

```bash
./gradlew assembleDebug   # JDK 17+/21，Android SDK platform 37 + build-tools 37.0.0
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

- applicationId / namespace：`com.landezhaole.liquidglass`；入口 `MainActivity` → `LandezhaoleApp()`
- `reference/` = 从技能文档原样提取的全部源码（库 + 演示 + 壳），未参与构建，供对照
- `app/src/main/java/com/kyant/backdrop/catalog/` = 演示原样拷贝的 LiquidButton / Slider / Toggle / BottomTabs 组件
- `app/src/main/assets/data.json` = 网站 data.json 快照（21 个分类、2618 个站点）

网站（React 19 + Vite + Tailwind v4，部署在 Cloudflare Pages；网站工程另见 `landezhaole-web-react`）：

```bash
npm install
npm run build   # 产物在 dist/，部署到 Cloudflare Pages
```

## 版本

当前版本 v1.3.17（2026-11-30）：下载页解析 90 秒封顶，要登录的小红书笔记直接报原因、不再空等；默认背景换成 9 张照片、每整点换一张；CF 导航 103 条里 71 条换上真实 App 图标。
