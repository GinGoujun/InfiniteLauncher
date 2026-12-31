<div align="center">

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

<br/>

<img src="assets/app_icon.png" width="112" height="112" alt="無限啟動器 Infinite Launcher 圖示" />

# 無限啟動器 · Infinite Launcher

**無分頁、無限延伸的蜂窩 / 方陣畫布 Android 桌面啟動器**  
*雙指縮放全景星海 · 陀螺儀傾斜盲選 · 清透水晶 Liquid Glass 光學引擎 · Material You 雙主題 · 5 種介面語言*

[![Release](https://img.shields.io/github/v/release/GinGoujun/InfiniteLauncher?label=Latest%20Release&color=0ea5e9&style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B%20(Liquid%20Glass%2013%2B)-22c55e?style=flat-square&logo=android&logoColor=white)](https://github.com/GinGoujun/InfiniteLauncher/releases)
[![Size](https://img.shields.io/badge/APK-~1.65%20MB-6366f1?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-5%20(简%2F繁%2FEN%2F日%2F韓)-f59e0b?style=flat-square)](#多語言支援)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-AGSL%20Shader-38bdf8?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher)

[立即下載 v1.2 正式版](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) · [動態實機演示](#實機動態演示) · [雙主題視覺系統](#雙主題視覺系統liquid-glass--material-you) · [多形態畫布](#百變形態與排布方式) · [雲端硬碟下載](#下載與安裝)

</div>

---

## 為什麼打造無限啟動器？

傳統 Android 桌面始終被侷限於「左右翻頁 + 底部 Dock」的平面格柵之中。**無限啟動器（Infinite Launcher）** 以一整塊 **360° 自由延伸的無限空間畫布** 重新定義手機主畫面：

- **一屏盡覽全部應用程式**：雙擊桌面或雙指捏合，近百枚圖示瞬間收束為璀璨廣角星海；預設焦距亦可於設定中自由調整。
- **單手陀螺儀空間直達**：長按底部液態按鈕進入廣角全景，輕傾手腕即可透過動態選框瞄準任意角落的應用程式或小工具，放手瞬間啟動，上滑俐落取消。
- **清透水晶 Liquid Glass × Material You 雙引擎**：基於 Android 13+ AGSL `RuntimeShader` 物理球冠折射與細膩彩虹色散，融合果凍彈性手感與 **360° 自訂 RGB 圓形色盤**；同時保留零負擔的簡約 Material You 動態取色主題，一鍵即時切換。
- **極致輕量零空載功耗**：安裝包僅 **~1.65 MB**，按需喚醒零空載幀引擎（桌面靜置與背景休眠 0% CPU），無廣告、無背景常駐、無多餘權限要求。

---

## 實機動態演示

> 以下皆由 **v1.0 正式版** 硬體渲染實機環境錄製，真實呈現 75+ 圖示下的流暢表現與光學折射效果：

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demo_wide_zoom.gif" width="240" alt="廣角星海自由縮放演示" />
      <br/>
      <b>廣角縮放 · 自由漫遊</b>
      <br/>
      <sub>雙擊 / 雙指捏合絲滑切換近景與廣角星海，邊緣圖示隨景深自然縮放</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_gyro_select.gif" width="240" alt="陀螺儀傾斜選取演示" />
      <br/>
      <b>陀螺儀傾斜 · 單手盲選</b>
      <br/>
      <sub>長按底部按鈕喚出廣角，微傾手腕瞄準應用或小工具，放手直達、上滑取消</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_liquid_glass.gif" width="240" alt="Liquid Glass 與 RGB 色盤演示" />
      <br/>
      <b>Liquid Glass × 360° RGB 色盤</b>
      <br/>
      <sub>物理球冠折射玻璃 + 360° 圓形色盤即時全介面換色 + 液滴滑桿聯動</sub>
    </td>
  </tr>
</table>
</div>

---

## 雙主題視覺系統（Liquid Glass × Material You）

內建兩套完整獨立的設定面板視覺主題，可隨時於「系統與關於」內即時切換：

- **清透水晶 Liquid Glass（推薦 · Android 13+）**：
  - 物理球冠邊緣折射（中心清透不畸變、邊緣細膩彩虹色散）+ `28 dp` 細膩磨砂模糊 + `24 dp` 弧邊厚度 + `128%` 鮮活通透提亮，三項參數皆可自由微調並支援一鍵還原預設值。
  - **淺色桌布自適應護字引擎**：自動感測系統桌布與相簿桌布明暗度，在淺色桌布上智慧壓暗亮區並疊加柔和文字陰影，兼顧清透玻璃質感與清晰可讀性。
  - **360° 自訂 RGB 圓形色盤**：除了動態取色與 6 款精選 Material Design 主題色外，第 8 格「自訂」提供完整 360° 圓形色盤、亮度（V）滑桿與 `#RRGGBB` 即時色碼，開關與進度條配色完全統一。
- **Material You 簡約卡片（全版本相容）**：
  - 俐落深色磨砂層次、高對比微動效卡片與桌布動態取色，流暢省電、全機型零負擔。

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/shot_liquid_glass_settings.png" width="240" alt="清透水晶 Liquid Glass 設定面板" />
      <br/>
      <b>清透水晶 Liquid Glass</b>
      <br/>
      <sub>28dp 磨砂 · 24dp 弧邊 · 128% 飽和度即時折射</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_rgb_color_wheel.png" width="240" alt="360度自訂RGB圓形色盤" />
      <br/>
      <b>360° 自訂 RGB 色盤</b>
      <br/>
      <sub>全色域自由取色 + 亮度滑桿 + 即時 Hex 色碼</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_material_you.png" width="240" alt="Material You 簡約主題" />
      <br/>
      <b>Material You 簡約卡片</b>
      <br/>
      <sub>高對比深色層次 · 流暢輕量全機型相容</sub>
    </td>
  </tr>
</table>
</div>

---

## 百變形態與排布方式

預設採用視覺張力十足的 **經典圓形 + 蜂窩星海**，可於設定中自由搭配圖示外型、網格排布、大小、間距、描邊與中心放大光影：

- **經典圓形 ↔ 圓角方形**：圖示、資料夾、桌面小工具與底部陀螺儀瞄準選框全面同步切換。
- **蜂窩錯位排布 ↔ 齊整方陣排布**：一鍵切換靈動六邊形蜂窩星海或整齊俐落的經典方陣。
- **一鍵同色花瓣整理**：自動萃取圖示主色調，將同色系應用程式以花瓣方位分區聚攏（已釘選圖示與 `2×2` 大圖示維持原位）。

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/shot_circle_home.png" width="190" alt="經典圓形蜂窩主畫面" />
      <br/>
      <b>經典圓形 · 蜂窩</b>
      <br/>
      <sub>預設高顏值形態</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_wide.png" width="190" alt="廣角全景星海" />
      <br/>
      <b>廣角全景星海</b>
      <br/>
      <sub>百枚應用一屏盡覽</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_squircle_hex.png" width="190" alt="圓角方形蜂窩" />
      <br/>
      <b>圓角方形 · 蜂窩</b>
      <br/>
      <sub>小工具與圖示同步變形</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_square_grid.png" width="190" alt="經典圓形齊整方陣" />
      <br/>
      <b>經典圓形 · 方陣</b>
      <br/>
      <sub>橫平豎直秩序美學</sub>
    </td>
  </tr>
</table>
</div>

---

## 1:1 精密內建組件與系統小工具

長按桌面空白處即可喚出 **Liquid Glass 1:1 真實渲染組件抽屜**——點選 `2×2` / `3×2` / `4×2` 即時預覽真實樣貌，長按預覽卡片直接拖放至畫布任意角落，支援自動吸附選框與近景 / 廣角同步縮放：

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/shot_widgets.png" width="260" alt="Liquid Glass 桌面組件面板" />
      <br/>
      <b>1:1 即時預覽桌面組件抽屜</b>
      <br/>
      <sub>整合內建精密組件與 Android 系統原生小工具</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/shot_gyro_aim.png" width="260" alt="陀螺儀動態選框瞄準" />
      <br/>
      <b>陀螺儀動態選框瞄準</b>
      <br/>
      <sub>選框隨圖示外型同步，精準鎖定圖示與小工具</sub>
    </td>
  </tr>
</table>
</div>

- **數字時鐘 / 錶盤時鐘**：雙風格獨立呈現，提供多種尺寸彈性擺放。
- **黑膠音樂播放器**：連動系統媒體控制（上一首 / 播放暫停 / 下一首），播放時黑膠唱片流暢旋轉；長按左上角可自訂預設音樂播放器。
- **即時天氣組件**：每 10 分鐘背景靜默更新，支援定位與長按左上角手動搜尋指定城市，顯示即時氣溫、體感溫度、濕度與風速。
- **電池儀表板 & 今日速記**：一目瞭然顯示電量、溫度與電壓；輕點即可編輯便籤清單。
- **系統原生小工具**：完整支援各類第三方 Android `AppWidget`。

---

## 核心手勢與操作速查

| 手勢 / 操作 | 觸發效果 |
| :--- | :--- |
| **單指拖曳桌面** | 360° 無限漫遊畫布，支援橡皮筋動態軟邊界回彈 |
| **快速雙擊桌面 / 雙指縮放** | 一鍵切換 **近景特寫 ↔ 廣角全景星海** |
| **點擊底部液態按鈕** | 近景時返回預設中心應用；廣角時切換視角 |
| **長按底部液態按鈕** | 進入廣角 **陀螺儀傾斜瞄準**，放手即開，上滑取消 |
| **長按桌面空白處** | 開啟 **桌面組件抽屜**（右上角可快速進入桌面設定） |
| **長按任意圖示** | 進入編輯模式：拖放排布、重疊建立資料夾、左上角釘選固定、左下角檢視應用資訊、右下角拉大為 `2×2` 大圖示、拖往頂部解除安裝 |
| **拖曳時雙指聯動** | 一指按住移動圖示，另一指可同步滑動無限畫布跨區放置 |
| **頂部半透明搜尋球** | 支援首字母快速篩選、右側 A-Z 索引條高亮定位與顯示策略切換 |

---

## 多語言支援

應用程式內建 **5 種完整介面語言**（預設自動跟隨系統語系，於「桌面設定 → 系統與關於 → 介面語言」切換立即生效，無須重啟）：

- 简体中文 · 繁體中文 · English · 日本語 · 한국어

---

## 下載與安裝

- **正式簽章版本號**：`v1.2`（固定正式金鑰簽章，後續新版本皆可直接覆蓋升級，完整保留桌面配置）
- **最低系統需求**：Android 10（API 29）以上；**Liquid Glass 即時折射效果需 Android 13（API 33）以上**

| 下載管道 | 連結 | 提取碼 / 說明 |
| :--- | :--- | :--- |
| **GitHub Releases（推薦）** | [下載 InfiniteLauncher-v1.2-release.apk](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) | 官方直連，支援應用程式內一鍵檢查更新 |
| **123 雲端硬碟** | [點擊前往下載](https://1814865514.share.123pan.cn/123pan/YYjcVv-vsieH?pwd=ginn#) | 提取碼：`ginn` |
| **百度網盤** | [點擊前往下載](https://pan.baidu.com/s/15fmN1rKDTHNk5OT7xbIvhA?pwd=ginn) | 提取碼：`ginn` |
| **夸克網盤** | [點擊前往下載](https://pan.quark.cn/s/2ae201b7d08f) | 免提取碼，直達下載 |

---

## 作者與回饋

- **作者**：Gin
- **聯絡信箱**：`huang_315039795@qq.com`
- **問題回報 / 功能建議**：歡迎至 [GitHub Issues](https://github.com/GinGoujun/InfiniteLauncher/issues) 提出回饋與想法！

若喜歡 **無限啟動器（Infinite Launcher）**，歡迎點亮右上角一顆 **Star** 支持持續進化！
