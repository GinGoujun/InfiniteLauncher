<div align="center">

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

<br/>

<img src="assets/app_icon.png" width="112" height="112" alt="Infinite Launcher 아이콘" />

# 무한 런처 · Infinite Launcher

**페이지 경계 없이 무한히 펼쳐지는 Android 공간 캔버스 런처**  
*광각 갤럭시 줌 · 자이로스코프 한 손 에임 · 크리스탈 Liquid Glass 광학 엔진 · Material You 듀얼 테마 · 5개 언어 지원*

[![Release](https://img.shields.io/github/v/release/GinGoujun/InfiniteLauncher?label=Latest%20Release&color=0ea5e9&style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B%20(Liquid%20Glass%2013%2B)-22c55e?style=flat-square&logo=android&logoColor=white)](https://github.com/GinGoujun/InfiniteLauncher/releases)
[![Size](https://img.shields.io/badge/APK-~1.65%20MB-6366f1?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-5%20(简%2F繁%2FEN%2F日%2F韓)-f59e0b?style=flat-square)](#다국어-지원)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-AGSL%20Shader-38bdf8?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher)

[v1.2 정식 버전 다운로드](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) · [실기 데모](#실기-애니메이션-데모) · [듀얼 테마](#듀얼-비주얼-테마liquid-glass--material-you) · [아이콘 형태 & 배열](#다채로운-아이콘-형태와-공간-배열) · [다운로드 미러](#다운로드-및-설치)

</div>

---

## 왜 Infinite Launcher인가요?

기존 Android 런처는 좌우 페이지 넘김과 고정 독(Dock)이라는 평면 구조에 갇혀 있었습니다. **무한 런처(Infinite Launcher)** 는 페이지를 없애고 **360° 자유롭게 확장되는 하나의 무한 공간 캔버스** 로 홈 화면을 재구성했습니다.

- **한눈에 들어오는 광각 갤럭시 뷰**: 화면을 두 번 탭하거나 핀치 줌하면 75개 이상의 앱 아이콘이 순식간에 광각 은하수처럼 펼쳐집니다. 기본 초점 거리도 설정에서 자유롭게 조절할 수 있습니다.
- **한 손 자이로스코프 에임 실행**: 하단 리퀴드 버튼을 길게 눌러 광각 모드로 전환한 뒤 손목을 살짝 기울이면 조준 링이 원하는 앱이나 위젯을 정확히 겨냥합니다. 손을 떼면 즉시 실행, 위로 밀면 깔끔하게 취소됩니다.
- **크리스탈 Liquid Glass × Material You 듀얼 엔진**: Android 13+ AGSL `RuntimeShader` 기반 구면 렌즈 굴절, 섬세한 무지개 색수차, 젤리 스프링 탄성 애니메이션과 **360° 커스텀 RGB 컬러 휠** 을 제공하며, 가벼운 Material You 카드 테마와 원탭으로 전환할 수 있습니다.
- **초경량 · 대기 전력 제로**: APK 용량 단 **~1.65 MB**. 정지·백그라운드 시 완전 절전되는 온디맨드 렌더링 엔진을 적용했으며 광고·추적·불필요한 상주가 전혀 없습니다.

---

## 실기 애니메이션 데모

> 아래 영상은 모두 **v1.0 정식 버전** 하드웨어 렌더링 환경에서 75+ 아이콘 기준으로 직접 녹화했습니다.

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demo_wide_zoom.gif" width="240" alt="광각 줌 및 자유 이동 데모" />
      <br/>
      <b>광각 줌 · 자유 탐색</b>
      <br/>
      <sub>더블 탭 / 핀치로 근접 뷰와 광각 갤럭시를 부드럽게 전환하며 가장자리 깊이 스케일링 적용</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_gyro_select.gif" width="240" alt="자이로스코프 한 손 에임 데모" />
      <br/>
      <b>자이로스코프 한 손 에임</b>
      <br/>
      <sub>하단 버튼 길게 누른 채 손목을 기울여 앱·위젯 조준, 떼면 실행 / 위로 밀면 취소</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_liquid_glass.gif" width="240" alt="Liquid Glass 및 RGB 컬러 휠 데모" />
      <br/>
      <b>Liquid Glass × 360° RGB 휠</b>
      <br/>
      <sub>물리 렌즈 굴절 유리 + 360° 컬러 휠 실시간 전체 UI 색상 변화 + 젤리 컨트롤</sub>
    </td>
  </tr>
</table>
</div>

---

## 듀얼 비주얼 테마 (Liquid Glass × Material You)

**시스템 및 정보** 메뉴에서 두 가지 완성형 디자인 시스템을 즉시 전환할 수 있습니다.

- **크리스탈 Liquid Glass (추천 · Android 13+)**:
  - 중앙은 왜곡 없이 맑고 가장자리에만 섬세한 색수차와 구면 굴절을 구현했습니다. `28 dp` 프로스트 블러, `24 dp` 테두리 두께, `128%` 채도 부스트를 실시간으로 미세 조정하거나 원탭 초기화할 수 있습니다.
  - **밝은 배경화면 자동 가독성 보호**: 시스템·갤러리 배경화면의 명도를 실시간 감지해 밝은 영역을 자연스럽게 눌러주고 부드러운 텍스트 그림자를 더해, 맑은 유리 질감과 선명한 글자 가독성을 동시에 지킵니다.
  - **360° 커스텀 RGB 컬러 휠**: 다이내믹 컬러와 엄선된 6가지 Material Design 팔레트 외에 8번째 「사용자 지정」 슬롯에서 360° 원형 컬러 휠, 명도(`V`) 슬라이더, 실시간 `#RRGGBB` 헥스 코드를 제공합니다. 스위치·슬라이더·강조 버튼 색상이 완벽히 동기화됩니다.
- **Material You 미니멀 카드 (Android 10+ 전 기종 호환)**:
  - 깔끔한 다크 카드 레이어와 배경화면 다이내믹 컬러로 모든 기기에서 부드럽고 가볍게 동작합니다.

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/shot_liquid_glass_settings.png" width="240" alt="Liquid Glass 설정 패널" />
      <br/>
      <b>크리스탈 Liquid Glass</b>
      <br/>
      <sub>28dp 블러 · 24dp 엣지 두께 · 128% 채도 굴절</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_rgb_color_wheel.png" width="240" alt="360도 커스텀 RGB 컬러 휠" />
      <br/>
      <b>360° 커스텀 RGB 휠</b>
      <br/>
      <sub>전 색상 피커 + 명도 슬라이더 + 실시간 Hex 코드</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_material_you.png" width="240" alt="Material You 테마" />
      <br/>
      <b>Material You 카드</b>
      <br/>
      <sub>높은 대비의 다크 레이어 · 전 기종 경량 호환</sub>
    </td>
  </tr>
</table>
</div>

---

## 다채로운 아이콘 형태와 공간 배열

기본 **클래식 원형 + 허니콤 갤럭시** 조합은 물론, 아이콘 모양·그리드 배열·크기·간격·테두리·중앙 확대 글로우까지 자유롭게 조합할 수 있습니다.

- **클래식 원형 ↔ 둥근 사각형**: 아이콘, 폴더, 내장 위젯, 자이로 조준 프레임까지 일괄 동기화됩니다.
- **허니콤 엇갈림 배열 ↔ 정돈된 사각 그리드**: 육각 벌집 배열과 깔끔한 직교 그리드를 원탭으로 전환합니다.
- **원탭 색상별 꽃잎 정렬**: 앱 아이콘의 대표 색상을 자동 추출해 무지개 꽃잎처럼 색계열별로 정렬합니다(고정 아이콘 및 `2×2` 대형 아이콘 위치 유지).

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/shot_circle_home.png" width="190" alt="원형 허니콤 홈 화면" />
      <br/>
      <b>원형 · 허니콤</b>
      <br/>
      <sub>기본 시그니처 스타일</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_wide.png" width="190" alt="광각 갤럭시 뷰" />
      <br/>
      <b>광각 갤럭시 뷰</b>
      <br/>
      <sub>모든 앱을 한 화면에</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_squircle_hex.png" width="190" alt="둥근 사각형 허니콤" />
      <br/>
      <b>둥근 사각형 · 허니콤</b>
      <br/>
      <sub>위젯과 아이콘 동시 변형</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_square_grid.png" width="190" alt="원형 사각 그리드" />
      <br/>
      <b>원형 · 사각 그리드</b>
      <br/>
      <sub>정돈된 직교 그리드</sub>
    </td>
  </tr>
</table>
</div>

---

## 1:1 실시간 미리보기 내장 위젯 & 시스템 위젯

홈 화면의 빈 공간을 길게 누르면 **Liquid Glass 1:1 실시간 렌더링 위젯 서랍** 이 열립니다. `2×2`, `3×2`, `4×2` 크기를 미리 보고 그대로 캔버스 원하는 위치에 드래그해 배치할 수 있으며, 확대·축소 시에도 자연스럽게 연동됩니다.

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/shot_widgets.png" width="260" alt="Liquid Glass 위젯 서랍" />
      <br/>
      <b>1:1 실시간 미리보기 위젯 서랍</b>
      <br/>
      <sub>정밀 내장 위젯 + Android 기본 AppWidget 지원</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/shot_gyro_aim.png" width="260" alt="자이로 동적 조준 링" />
      <br/>
      <b>맞춤형 자이로 조준 링</b>
      <br/>
      <sub>원형/사각형에 자동 동기화, 위젯 선택까지 지원</sub>
    </td>
  </tr>
</table>
</div>

- **디지털 시계 / 아날로그 시계**: 깔끔하게 분리된 두 가지 시계 스타일과 다양한 크기 옵션.
- **바이닐 음악 플레이어**: 시스템 미디어 재생 제어(이전/재생·일시정지/다음)와 회전하는 바이닐 레코드; 좌측 상단을 길게 눌러 기본 음악 앱을 지정할 수 있습니다.
- **실시간 날씨**: 10분마다 자동 백그라운드 갱신, GPS 및 수동 도시 검색 지원(현재 기온, 체감 온도, 습도, 풍속).
- **배터리 게이지 & 오늘의 메모**: 잔량·온도·전압 실시간 확인 및 원탭 체크리스트 편집.
- **Android 기본 시스템 위젯**: 서드파티 앱의 `AppWidget` 도 자유롭게 배치 가능.

---

## 주요 제스처 가이드

| 제스처 / 조작 | 동작 |
| :--- | :--- |
| **한 손가락 드래그** | 360° 무한 캔버스 자유 탐색 (부드러운 러버밴드 경계 탄성 지원) |
| **화면 더블 탭 / 핀치** | **근접 클로즈업 ↔ 광각 갤럭시** 부드러운 전환 |
| **하단 리퀴드 버튼 탭** | 기본 중심 앱으로 복귀 또는 뷰 전환 |
| **하단 리퀴드 버튼 길게 누르기** | 광각 **자이로스코프 에임** 진입 (손을 떼면 실행, 위로 밀면 취소) |
| **빈 공간 길게 누르기** | **위젯 서랍** 열기 (우측 상단에서 런처 설정 바로 진입) |
| **아이콘 길게 누르기** | 편집 모드: 자유 배치, 겹쳐서 폴더 생성, 핀 고정, 앱 정보, `2×2` 크기 확대, 상단 드래그로 삭제 |
| **두 손가락 연동 드래그** | 한 손가락으로 아이콘을 잡은 채 다른 손가락으로 캔버스를 스크롤해 원거리 배치 |
| **상단 반투명 검색 오브** | 초성/알파벳 빠른 검색, 우측 A-Z 인덱스 바 실시간 하이라이트 및 표시 모드 설정 |

---

## 다국어 지원

앱 내에 **5개 언어 UI** 가 완벽히 내장되어 있습니다(기본적으로 시스템 언어를 자동 따르며, *설정 → 시스템 및 정보 → 언어* 에서 재시작 없이 즉시 전환됩니다).

- 简体中文 · 繁體中文 · English · 日本語 · 한국어

---

## 다운로드 및 설치

- **공식 서명 버전**: `v1.2` (고정 릴리스 서명 적용 — 향후 모든 업데이트를 레이아웃·설정 유지 상태로 덮어쓰기 설치 가능)
- **지원 환경**: Android 10 (API 29) 이상 · **Liquid Glass 실시간 광학 굴절은 Android 13 (API 33) 이상 지원**

| 다운로드 채널 | 링크 | 안내 |
| :--- | :--- | :--- |
| **GitHub Releases (추천)** | [InfiniteLauncher-v1.2-release.apk 다운로드](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) | 공식 직링크 · 앱 내 원탭 업데이트 확인 지원 |
| **123Pan** | [다운로드 바로가기](https://1814865514.share.123pan.cn/123pan/YYjcVv-vsieH?pwd=ginn#) | 비밀번호: `ginn` |
| **Baidu Netdisk** | [다운로드 바로가기](https://pan.baidu.com/s/15fmN1rKDTHNk5OT7xbIvhA?pwd=ginn) | 비밀번호: `ginn` |
| **Quark Drive** | [다운로드 바로가기](https://pan.quark.cn/s/2ae201b7d08f) | 비밀번호 없음 |

---

## 개발자 및 피드백

- **개발자**: Gin
- **이메일**: `huang_315039795@qq.com`
- **버그 제보 / 기능 제안**: [GitHub Issues](https://github.com/GinGoujun/InfiniteLauncher/issues) 에 언제든 남겨주세요!

**Infinite Launcher** 가 마음에 드셨다면 오른쪽 상단의 **Star** 로 응원해 주세요!
