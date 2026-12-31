<div align="center">

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

<br/>

<img src="assets/app_icon.png" width="112" height="112" alt="Infinite Launcher アイコン" />

# 無限ランチャー · Infinite Launcher

**ページ制限のない無限空間キャンバス型 Android ホームランチャー**  
*広角ギャラクシーズーム · ジャイロ傾斜エイム · クリスタル Liquid Glass 光学エンジン · Material You デュアルテーマ · 5言語対応*

[![Release](https://img.shields.io/github/v/release/GinGoujun/InfiniteLauncher?label=Latest%20Release&color=0ea5e9&style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B%20(Liquid%20Glass%2013%2B)-22c55e?style=flat-square&logo=android&logoColor=white)](https://github.com/GinGoujun/InfiniteLauncher/releases)
[![Size](https://img.shields.io/badge/APK-~1.65%20MB-6366f1?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-5%20(簡%2F繁%2FEN%2F日%2F韓)-f59e0b?style=flat-square)](#多言語対応)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-AGSL%20Shader-38bdf8?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher)

[v1.2 正式版をダウンロード](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) · [実機デモ動画](#実機アニメーションデモ) · [デュアルテーマ](#デュアルビジュアルテーマliquid-glass--material-you) · [多彩なレイアウト](#自在なアイコン形状と空間レイアウト) · [ダウンロード先](#ダウンロードとインストール)

</div>

---

## Infinite Launcher のコンセプト

従来の Android ランチャーは「左右のページ送り＋固定ドック」という枠に縛られていました。**無限ランチャー（Infinite Launcher）** は、ページ概念を取り払い、**360° どこまでも広がる 1 枚の無限キャンバス** へとホーム画面を進化させます。

- **全アプリを一望する広角ビュー**：画面をダブルタップまたはピンチ操作するだけで、75 個以上のアイコンが一瞬で広角ギャラクシー表示に収束。デフォルトの焦点距離も設定から自由に調整できます。
- **片手ジャイロ傾斜エイム**：下部リキッドボタンを長押しして広角ビューを開き、手首を軽く傾けるだけで狙ったアプリやウィジェットに照準をロック。指を離せば即起動、上スワイプでスムーズにキャンセルできます。
- **クリスタル Liquid Glass × Material You デュアルエンジン**：Android 13+ の AGSL `RuntimeShader` による球冠レンズ屈折・繊細な色収差・ジェリー弾性挙動に加え、**360° カスタム RGB カラーホイール** を搭載。軽快な Material You カードテーマともワンタップで切り替え可能です。
- **超軽量・アイドル時ゼロ負荷**：APK サイズはわずか **約 1.65 MB**。静止・バックグラウンド時に完全休止するオンデマンド描画エンジンを搭載し、広告や不要な常駐は一切ありません。

---

## 実機アニメーションデモ

> すべて **v1.0 正式版** のハードウェア描画環境にて収録（75+ アイコン配置時）：

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demo_wide_zoom.gif" width="240" alt="広角ズーム・空間パンデモ" />
      <br/>
      <b>広角ズーム · 自由移動</b>
      <br/>
      <sub>ダブルタップ／ピンチで近景と広角星海を滑らかに切替。外周アイコンも自然に縮小</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_gyro_select.gif" width="240" alt="ジャイロ傾斜エイムデモ" />
      <br/>
      <b>ジャイロ傾斜 · 片手エイム</b>
      <br/>
      <sub>下部ボタン長押し＋手首の微傾で瞬時にロックオン。離して起動、上スワイプで取消</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_liquid_glass.gif" width="240" alt="Liquid Glass と RGB カラーホイールデモ" />
      <br/>
      <b>Liquid Glass × 360° RGB ホイール</b>
      <br/>
      <sub>物理レンズ屈折ガラス＋360° カラーホイールによるリアルタイム全画面配色変更</sub>
    </td>
  </tr>
</table>
</div>

---

## デュアルビジュアルテーマ（Liquid Glass × Material You）

「システムと概要」画面から、2 種類の洗練された UI テーマをリアルタイムに切り替えられます：

- **クリスタル Liquid Glass（推奨 · Android 13+）**：
  - 中央は歪みなくクリア、外縁に繊細な虹色色収差を生む球冠レンズ屈折を採用。`28 dp` ぼかし・`24 dp` エッジ厚・`128%` 鮮やかさの 3 パラメータをリアルタイム調整＆ワンタップ初期化可能。
  - **明るい壁紙向け自動視認性保護**：システム壁紙・ギャラリー壁紙の輝度を自動検出し、高輝度領域を自然に抑えつつ柔らかな文字シャドウを付加。ガラスの透明感と文字の読みやすさを両立します。
  - **360° カスタム RGB カラーホイール**：ダイナミックカラーと厳選 6 色に加え、8 番目の「カスタム」から 360° RGB ホイール・明度（V）スライダー・`#RRGGBB` リアルタイムコードを利用可能。トグルスイッチとスライダーの配色も完全同期します。
- **Material You ミニマルカード（Android 10+ 全機種対応）**：
  - 高コントラストなダークカードとダイナミックカラーで、軽快かつバッテリーに優しい操作感を実現。

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/shot_liquid_glass_settings.png" width="240" alt="Liquid Glass 設定画面" />
      <br/>
      <b>クリスタル Liquid Glass</b>
      <br/>
      <sub>28dp ぼかし · 24dp 縁厚 · 128% 彩度屈折</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_rgb_color_wheel.png" width="240" alt="360度カスタムRGBカラーホイール" />
      <br/>
      <b>360° カスタム RGB ホイール</b>
      <br/>
      <sub>全色域ピッカー＋明度バー＋Hex コード表示</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_material_you.png" width="240" alt="Material You テーマ" />
      <br/>
      <b>Material You カード</b>
      <br/>
      <sub>明快なダーク階層 · 全機種で軽快動作</sub>
    </td>
  </tr>
</table>
</div>

---

## 自在なアイコン形状と空間レイアウト

デフォルトの **クラシック円形 × ハニカム配置** に加え、形状・配列・サイズ・間隔・枠線・中央グローを自由にカスタマイズできます：

- **クラシック円形 ↔ 角丸スクエア**：アイコン、フォルダ、内蔵ウィジェット、ジャイロ照準フレームまで一括同期。
- **ハニカム千鳥配置 ↔ 整列スクエアグリッド**：有機的な六角蜂の巣配置と整然としたグリッドを自在に切替。
- **ワンタップ同系色ペタル整理**：アイコンの代表色を抽出し、花びらのように同系色エリアへ自動整列（ピン留め済み・`2×2` 大アイコンは位置保持）。

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/shot_circle_home.png" width="190" alt="円形ハニカムホーム" />
      <br/>
      <b>円形 · ハニカム</b>
      <br/>
      <sub>標準スタイル</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_wide.png" width="190" alt="広角ギャラクシー" />
      <br/>
      <b>広角ギャラクシー</b>
      <br/>
      <sub>全アプリを一画面に</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_squircle_hex.png" width="190" alt="角丸スクエアハニカム" />
      <br/>
      <b>角丸スクエア · ハニカム</b>
      <br/>
      <sub>ウィジェットも連動変形</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_square_grid.png" width="190" alt="円形スクエアグリッド" />
      <br/>
      <b>円形 · 整列グリッド</b>
      <br/>
      <sub>整然としたグリッド</sub>
    </td>
  </tr>
</table>
</div>

---

## 1:1 ライブプレビュー内蔵ウィジェット＆システムウィジェット

ホーム画面の余白を長押しすると、**Liquid Glass 1:1 リアルタイム描画ウィジェットドロワー** が開きます。`2×2` / `3×2` / `4×2` サイズを切り替えて実寸プレビューしたまま、キャンバス上の好きな位置へドラッグ＆ドロップ可能です。

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/shot_widgets.png" width="260" alt="Liquid Glass ウィジェットパネル" />
      <br/>
      <b>1:1 ライブプレビュー・ウィジェットドロワー</b>
      <br/>
      <sub>精密内蔵ウィジェット＋Android 標準ウィジェット対応</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/shot_gyro_aim.png" width="260" alt="ジャイロ照準フレーム" />
      <br/>
      <b>ダイナミック・ジャイロ照準</b>
      <br/>
      <sub>円形／角丸に同期し、ウィジェット選択にも対応</sub>
    </td>
  </tr>
</table>
</div>

- **デジタル時計 / アナログ時計**：独立した 2 スタイル・複数サイズ対応。
- **レコード音楽プレイヤー**：再生・一時停止・曲送りを操作でき、再生中はレコード盤が滑らかに回転。左上を長押しして既定の音楽アプリを自由に指定可能。
- **リアルタイム天気**：10 分ごとのサイレント更新に加え、GPS または手動都市検索に対応（気温・体感温度・湿度・風速）。
- **バッテリー計＆クイックメモ**：残量・温度・電圧のリアルタイム監視とワンタップメモ編集。
- **Android 標準 AppWidget**：サードパーティ製ウィジェットもそのまま配置可能。

---

## 基本ジェスチャー一覧

| 操作 / ジェスチャー | 動作 |
| :--- | :--- |
| **1 本指ドラッグ** | 360° 無限キャンバスを自由にパン（ラバーバンド境界対応） |
| **画面ダブルタップ / ピンチ** | **近景ビュー ↔ 広角ギャラクシー** を滑らかに切替 |
| **下部ボタンをタップ** | 中央の基準アプリへ復帰／ビュー切替 |
| **下部ボタンを長押し** | 広角 **ジャイロ傾斜エイム** を起動（離して起動、上スワイプで取消） |
| **余白を長押し** | **ウィジェットドロワー** を表示（右上から設定へ直行） |
| **アイコンを長押し** | 編集モード：移動・フォルダ作成・ピン固定・アプリ情報・`2×2` 拡大・上部ドラッグでアンインストール |
| **2 本指アシストドラッグ** | 片方の指でアイコンを掴んだまま、もう一方の指でキャンバスを移動 |
| **上部半透明サーチオーブ** | 頭文字検索・右端 A-Z インデックスバーのリアルタイム強調・表示切替 |

---

## 多言語対応

アプリ内に **5 種類の完全な UI 言語** を内蔵（デフォルトは端末言語に自動追従。「設定 → システムと概要 → 言語」から再起動なしで即切替）：

- 简体中文 · 繁體中文 · English · 日本語 · 한국어

---

## ダウンロードとインストール

- **公式署名バージョン**：`v1.2`（固定リリース署名のため、今後のアップデートもレイアウトを保持したまま上書き更新可能）
- **対応 OS**：Android 10（API 29）以上（**Liquid Glass リアルタイム光学屈折は Android 13 / API 33 以上**）

| ダウンロード先 | リンク | 備考 |
| :--- | :--- | :--- |
| **GitHub Releases（推奨）** | [InfiniteLauncher-v1.2-release.apk をダウンロード](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) | 公式直リンク・アプリ内更新チェック対応 |
| **123Pan** | [ダウンロードページへ](https://1814865514.share.123pan.cn/123pan/YYjcVv-vsieH?pwd=ginn#) | パスコード：`ginn` |
| **Baidu Netdisk** | [ダウンロードページへ](https://pan.baidu.com/s/15fmN1rKDTHNk5OT7xbIvhA?pwd=ginn) | パスコード：`ginn` |
| **Quark Drive** | [ダウンロードページへ](https://pan.quark.cn/s/2ae201b7d08f) | パスコード不要 |

---

## 作者・フィードバック

- **作者**：Gin
- **メール**：`huang_315039795@qq.com`
- **不具合報告・要望**：[GitHub Issues](https://github.com/GinGoujun/InfiniteLauncher/issues) までお気軽にどうぞ！

**Infinite Launcher** を気に入っていただけたら、ぜひ右上の **Star** で応援してください！
