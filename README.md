<div align="center">

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

<br/>

<img src="assets/app_icon.png" width="112" height="112" alt="无限启动器 Infinite Launcher 图标" />

# 无限启动器 · Infinite Launcher

**无分页、无限延伸的蜂窝 / 方阵画布 Android 桌面启动器**  
*双指缩放全景星海 · 陀螺仪倾斜盲选 · 清透水晶 Liquid Glass 光学引擎 · Material You 双主题 · 5 种界面语言*

[![Release](https://img.shields.io/github/v/release/GinGoujun/InfiniteLauncher?label=Latest%20Release&color=0ea5e9&style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B%20(Liquid%20Glass%2013%2B)-22c55e?style=flat-square&logo=android&logoColor=white)](https://github.com/GinGoujun/InfiniteLauncher/releases)
[![Size](https://img.shields.io/badge/APK-~1.65%20MB-6366f1?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-5%20(简%2F繁%2FEN%2F日%2F韩)-f59e0b?style=flat-square)](#多语言支持)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-AGSL%20Shader-38bdf8?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher)

[立即下载 v1.2 正式版](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) · [动态实机演示](#实机动态演示) · [双主题视觉系统](#双主题视觉系统liquid-glass--material-you) · [多形态画布](#百变形态与排布方式) · [国内高速网盘](#下载与安装)

</div>

---

## 为什么做无限启动器？

传统 Android 桌面被锁死在「左右翻页 + 底部 Dock」的二维抽屉里。**无限启动器（Infinite Launcher）** 用一整块 **360° 自由延伸的无限空间画布** 取代分页概念：

- **一眼尽览全部应用**：双击桌面或双指捏合，近百枚图标瞬间收束为璀璨广角星海；默认焦距支持在设置中自由调节。
- **单手陀螺仪空间直达**：长按底部液态按钮触发广角全景，轻倾手腕即可用动态选框瞄准任意角落的应用或小部件，松手瞬间启动，上滑丝滑取消。
- **清透水晶 Liquid Glass × Material You 双引擎**：基于 Android 13+ AGSL `RuntimeShader` 物理球冠折射与细腻彩虹色散，融合果冻弹性交互与 **360° 自定义 RGB 圆形色盘**；同时保留零延迟的极简 Material You 动态取色主题，一键秒切。
- **极致轻量零空载功耗**：单包仅 **~1.65 MB**，按需唤醒零空载帧引擎（桌面静止与后台休眠 0% CPU），无联网广告、无后台驻留、零多余权限。

---

## 实机动态演示

> 以下全部由 **v1.0 正式版** 真机/硬件渲染环境实录，展示 75+ 应用图标下的丝滑流畅度与真实光学折射：

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demo_wide_zoom.gif" width="240" alt="广角星海自由缩放演示" />
      <br/>
      <b>广角缩放 · 自由漫游</b>
      <br/>
      <sub>双击 / 双指捏合丝滑切换近景与广角星海，边缘图标随景深自然缩放</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_gyro_select.gif" width="240" alt="陀螺仪倾斜选应用演示" />
      <br/>
      <b>陀螺仪倾斜 · 单手盲选</b>
      <br/>
      <sub>长按底部按钮唤出广角，微倾手腕瞄准应用或小部件，松手直达、上滑取消</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_liquid_glass.gif" width="240" alt="Liquid Glass 与 RGB 色盘演示" />
      <br/>
      <b>Liquid Glass × 360° RGB 色盘</b>
      <br/>
      <sub>物理球冠折射玻璃 + 360° 圆形色盘实时全界面换色 + 液滴滑块联动</sub>
    </td>
  </tr>
</table>
</div>

---

## 双主题视觉系统（Liquid Glass × Material You）

无限启动器内置两套完整且独立的桌面设置与面板视觉体系，可在「系统与关于」中实时切换：

- **清透水晶 Liquid Glass（推荐 · Android 13+）**：
  - 物理级球冠边缘折射（中心清透无畸变、四周真实彩虹色散）+ `28 dp` 丝滑背景磨砂 + `24 dp` 玻璃弧边厚度 + `128%` 鲜活通透提亮，三大光学参数均支持实时微调与一键恢复推荐值。
  - **浅色壁纸自适应护字引擎**：实时感知系统壁纸 / 相册壁纸明暗，在浅色背景下自动压暗亮区并叠加柔光阴影，既保持玻璃晶莹通透，又确保白色文字与开关清晰锐利。
  - **360° 自定义 RGB 圆形色盘**：除动态取色与 6 款 Material Design 精选配色外，第 8 格「自定义」内置 360° 圆形色盘 + 亮度（V）滑条 + `#RRGGBB` 实时色码，滑块进度条、开关开启色与焦点按钮主色完全统一。
- **Material You 极简卡片（全版本兼容）**：
  - 经典深色磨砂层次、高对比度微动效卡片与壁纸动态取色，清爽克制、零性能负担。

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/shot_liquid_glass_settings.png" width="240" alt="清透水晶 Liquid Glass 设置面板" />
      <br/>
      <b>清透水晶 Liquid Glass</b>
      <br/>
      <sub>28dp 磨砂 · 24dp 弧边 · 128% 饱和度实时折射</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_rgb_color_wheel.png" width="240" alt="360度自定义RGB圆形色盘" />
      <br/>
      <b>360° 自定义 RGB 色盘</b>
      <br/>
      <sub>全色域自由取色 + 亮度滑条 + 实时 Hex 色码</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_material_you.png" width="240" alt="Material You 极简主题" />
      <br/>
      <b>Material You 极简卡片</b>
      <br/>
      <sub>高对比深色层次 · 流畅轻量全机型兼容</sub>
    </td>
  </tr>
</table>
</div>

---

## 百变形态与排布方式

打破单一桌面形态！默认采用视觉张力极强的 **经典圆形 + 蜂窝星海**，可随时在设置中自由组合图标形状、排列网格、大小、间距、描边与中心放大光影：

- **经典圆形 ↔ 圆角方形**：图标、文件夹、桌面小部件与底部陀螺仪瞄准选框全部同步变形。
- **蜂窝错位排布 ↔ 齐整方阵排布**：自由切换灵动六边形蜂窝星海或秩序感拉满的经典方阵。
- **一键同色花瓣整理**：自动提取应用图标主色调，将同色系图标按「花瓣」方位聚拢成彩虹星盘（已固定图标与 `2×2` 大图标保持原位不动）。

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/shot_circle_home.png" width="190" alt="经典圆形蜂窝主页" />
      <br/>
      <b>经典圆形 · 蜂窝</b>
      <br/>
      <sub>默认高颜值形态</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_wide.png" width="190" alt="广角全景星海" />
      <br/>
      <b>广角全景星海</b>
      <br/>
      <sub>百枚应用一屏尽览</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_squircle_hex.png" width="190" alt="圆角方形蜂窝" />
      <br/>
      <b>圆角方形 · 蜂窝</b>
      <br/>
      <sub>小部件与图标同步变形</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_square_grid.png" width="190" alt="经典圆形齐整方阵" />
      <br/>
      <b>经典圆形 · 方阵</b>
      <br/>
      <sub>横平竖直秩序感</sub>
    </td>
  </tr>
</table>
</div>

---

## 1:1 精密内置组件与系统小部件

长按桌面空白处即可呼出 **Liquid Glass 1:1 真实渲染组件抽屉**——在面板内点选 `2×2` / `3×2` / `4×2` 尺寸即可实时看到真实外观，长按卡片直接拖放到无限画布任意位置，拖动时自动吸附预览选框，并随近景 / 广角丝滑缩放：

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/shot_widgets.png" width="260" alt="Liquid Glass 桌面组件面板" />
      <br/>
      <b>1:1 实时预览桌面组件抽屉</b>
      <br/>
      <sub>支持内置精密组件与 Android 系统原生小部件</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/shot_gyro_aim.png" width="260" alt="陀螺仪动态选框瞄准" />
      <br/>
      <b>陀螺仪动态选框瞄准</b>
      <br/>
      <sub>选框形状同步圆形/方形，精准锁定图标与小部件</sub>
    </td>
  </tr>
</table>
</div>

- **数字时钟 / 表盘时钟**：独立双样式，`2×2` / `3×2` / `4×2` 多尺寸自由摆放。
- **黑胶音乐播放器**：同步系统媒体控制（上一曲 / 播放暂停 / 下一曲），播放时黑胶唱片平滑转动；长按左上角可自定义绑定默认音乐 App。
- **实时天气组件**：每 10 分钟静默刷新，支持定位自动获取与长按左上角手动搜索绑定任意城市，显示当前温度、体感温度、湿度与风力。
- **电池仪表盘 & 今日速记**：实时展示电量、温度与电压；轻点即可随时编辑待办清单。
- **系统原生小部件**：无缝支持第三方 App 提供的 Android 原生 `AppWidget`。

---

## 核心手势与交互速查

| 手势 / 操作 | 触发效果 |
| :--- | :--- |
| **单指拖动桌面** | 360° 无限漫游画布，支持橡皮筋动态软边界回弹 |
| **快速双击桌面 / 双指捏合** | 一键丝滑切换 **近景特写 ↔ 广角全景星海** |
| **点击底部液态按钮** | 近景时回到默认中心应用；广角时切换视角 |
| **长按底部液态按钮** | 进入广角 **陀螺仪倾斜瞄准**，松手直接打开，上滑取消 |
| **长按桌面空白处** | 呼出 **桌面组件抽屉**（右上角一键进入桌面设置） |
| **长按任意图标** | 进入自由编辑：拖放排布、叠放建文件夹、顶角图钉固定、左下角查看应用信息、右下角拉伸为 `2×2` 大图标、拖至顶部卸载 |
| **拖动时双指联动** | 一指按住拖拽图标，另一指可同时滑动无限画布跨区摆放 |
| **顶部半透明搜索球** | 支持中英文首字母检索、右侧 A-Z 字母索引条高亮定位与隐藏策略设置 |

---

## 多语言支持

应用内置 **5 种完整界面语言**（默认自动跟随系统语言，在「桌面设置 → 系统与关于 → 界面语言」中切换即刻生效，无需重启）：

- 简体中文 · 繁體中文 · English · 日本語 · 한국어

---

## 下载与安装

- **正式签名版本号**：`v1.2`（固定正式签名，后续所有更新均可直接覆盖安装，保留桌面布局与全部设置）
- **最低系统要求**：Android 10（API 29）及以上；**Liquid Glass 实时折射效果需 Android 13（API 33）及以上**

| 下载通道 | 链接 | 提取码 / 说明 |
| :--- | :--- | :--- |
| **GitHub Releases（推荐）** | [下载 InfiniteLauncher-v1.2-release.apk](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) | 官方直连，应用内支持一键检查更新 |
| **123 云盘** | [点击前往下载](https://1814865514.share.123pan.cn/123pan/YYjcVv-vsieH?pwd=ginn#) | 提取码：`ginn` |
| **百度网盘** | [点击前往下载](https://pan.baidu.com/s/15fmN1rKDTHNk5OT7xbIvhA?pwd=ginn) | 提取码：`ginn` |
| **夸克网盘** | [点击前往下载](https://pan.quark.cn/s/2ae201b7d08f) | 无需提取码，直达下载 |

> **首次安装建议**：安装后打开应用，可跟随全新的首次引导流程一键选择心仪风格并设为系统默认桌面；若需显示图标未读消息小红点，可在设置中授予通知使用权。

---

## 作者与反馈

- **作者**：Gin
- **反馈邮箱**：`huang_315039795@qq.com`
- **问题反馈 / 建议**：欢迎在 [GitHub Issues](https://github.com/GinGoujun/InfiniteLauncher/issues) 提交 Bug 反馈或新功能建议！

如果喜欢 **无限启动器（Infinite Launcher）**，欢迎点亮右上角一颗 **Star** 支持持续迭代！
