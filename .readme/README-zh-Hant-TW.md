<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-three-prism-camera-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>透過 CameraX 拍照, 連續擷取影格與取景預覽, 影格可直接交給 OCR, 條碼與 YOLO 等辨識模組</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera?color=534BAE&label=License"/></a>
  </p>
</div>

******

### 語言 (Languages)

******

目前 README.md 支援以下語言:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-zh-Hant-HK.md)
- 繁體中文 (台灣) [zh-Hant-TW] # 目前
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-ru.md)
- [العربية [ar]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/.readme/README-ar.md)

******

### 簡介

******

3-Prism Camera 是 AutoJs6 的相機外掛, 基於 Jetpack CameraX 為指令碼提供拍照, 連續影格分析與取景預覽. 連續影格以 AutoJs6 的 `ImageWrapper` 交給指令碼, 指令碼可以直接把它交給 `ocr`, `barcode` 或 `yolo` 等現有模組, 實現即時掃碼, 文字辨識與物件偵測.

外掛持有相機並透過 Binder 與 AutoJs6 通訊: 連續影格經共用記憶體環狀緩衝傳給 AutoJs6 (Android 7.0 - 8.0 改用暫存檔), 相片以 JPEG 交給 AutoJs6 解碼或原樣儲存, 預覽直接算繪到指令碼介面中的 `SurfaceView`, 像素不經過 Binder. 工作階段開啟期間外掛執行相機前景服務, 指令碼在背景或螢幕關閉時也能繼續擷取影格.

> 1.0.0 是首個正式版本. 指令碼使用的 `camera` 模組需要 AutoJs6 6.8.1 (內部版本號 6641) 或更高版本; 外掛的取景頁與設定頁不依賴 AutoJs6.

******

### 功能亮點

******

- 拍照: 傳回依 EXIF 方向轉正的 `ImageWrapper`, 也可以把原始 JPEG (含 EXIF) 儲存到指定路徑; 可設定閃光模式, 畫質與解析度.
- 連續影格: RGBA 影格預設 640x480 (可在設定頁修改), 最高 1920x1080, 預設依螢幕方向轉正; 處理不及時自動捨棄影格並計數, 不會排隊積壓.
- 預覽: 把 ui 指令碼或懸浮視窗中的 `SurfaceView` 交給工作階段即可顯示取景畫面, 可與連續影格和拍照同時進行.
- 控制: 鏡頭選擇, 解析度, 目標影格率, 手電筒, 閃光模式, 變焦, 曝光補償與輕觸對焦, 並可讀取各項範圍與目前狀態.
- 取景頁: 從啟動器開啟外掛即進入取景頁, 可切換鏡頭, 開關手電筒, 變焦與輕觸對焦, 拍下的相片只顯示不儲存, 右上角進入設定頁; `camera.capture({ ui: true })` 開啟同一個取景頁, 使用者按下快門後指令碼取得相片, 取消時傳回 `null`.
- 背景可用: 工作階段開啟期間執行相機前景服務, 指令碼切到背景或螢幕關閉後仍可擷取影格; 指令碼結束或 AutoJs6 被終止時自動釋放相機.

******

### 使用方法

******

1. 從 [Releases](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/releases) 下載與裝置 ABI 對應的 APK 並安裝: 大多數手機選擇 `arm64-v8a`, 不確定時選擇適用於所有裝置但檔案較大的 `universal`.
2. 開啟外掛, 依提示授予相機權限; 指令碼也可以呼叫 `camera.requestPermission()` 開啟授權頁.
3. 如要在指令碼中使用 `camera` 模組, 請將 AutoJs6 升級到內部版本號 6641 (6.8.1) 或更高版本, 並在外掛中心啟用本外掛.

> 外掛支援 Android 7.0 (API 24) 以上的裝置. 每種 ABI 各有一個安裝檔, 另有適用於所有裝置的 `universal` 安裝檔; CameraX 與 Compose 內建的少量原生程式庫 (每種 ABI 約 50 KB) 已按 16 KB 記憶體分頁對齊, 採用 16 KB 記憶體分頁的新裝置也能正常安裝.

******

### 相容性

******

- Android 7.0 (API 24) 及以上, 不限 ABI: arm64-v8a, armeabi-v7a, x86_64 與 x86 各有安裝包, `universal` 安裝包適用於全部裝置.
- Android 7.0 - 8.0 (API 24 - 26) 沒有共用記憶體, 影格改經暫存檔案傳給 AutoJs6, 連續影格的影格率低於較新的系統.
- 指令碼使用 `camera` 模組需要 AutoJs6 6.8.1 (內部版本號 6641) 或更高版本; 較早的 AutoJs6 沒有該模組, 但仍可以從啟動器開啟外掛的取景頁.
- 部分廠商系統 (例如 ColorOS) 會額外限制背景應用程式使用相機; 各裝置的驗證結果見開發路線圖附錄 F.

******

### 腳本 API

******

指令碼透過全域模組 `camera` (也可寫作 `$camera`) 使用這些功能, 完整說明見 [AutoJs6 文件 > 相機 (Camera)](https://supermonster003.github.io/AutoJs6-Documentation/#/camera):

```javascript
// Take one photo and keep the original JPEG.
let photo = camera.capture({ path: files.join(files.getSdcardPath(), "prism.jpg") });
toastLog(photo.getWidth() + "x" + photo.getHeight());
photo.recycle();

// Scan barcodes from live frames; a frame is valid only inside the callback.
let session = camera.open({ resolution: "1280x720" });
session.analyze((img, meta) => {
    let codes = barcode.detect(img);
    if (codes.length > 0) {
        toastLog(codes[0].rawValue);
        session.close();
    }
});
events.on("exit", () => session.close());

// Let the user take the picture on the plugin's capture screen; cancelling returns null.
let shot = camera.capture({ ui: true });
```

- `camera.capture(options)` 一步完成開啟, 拍照與關閉; `camera.open(options)` 開啟獨占工作階段, 工作階段物件提供 `preview`, `analyze`, `capture`, `torch`, `zoom`, `exposure`, `focusAt`, `state` 與 `close`.
- 影格的生命週期: `analyze` 回呼中的 `img` 只在回呼執行期間有效, 回呼傳回後立即回收; 如要在回呼之外使用, 請呼叫 `img.clone()`, 並在用完後自行 `recycle()`.
- `camera.list()` 列出鏡頭及其解析度, 變焦與曝光範圍; `camera.capabilities()` 傳回契約版本, 功能清單與授權狀態.
- 同一時間只有一個工作階段: 再次 `open` 會報 `CAMERA_BUSY` 並說明占用者; 指令碼結束時工作階段自動關閉.

******

### 常見問題

******

#### 為什麼相機做成外掛, 而不是內建在 AutoJs6 中?

相機依賴 CameraX 與前景服務權限. 做成外掛後, 不需要相機的使用者不必承擔這部分體積與權限, 外掛也可以獨立於 AutoJs6 更新.

#### 指令碼在背景還能擷取影格嗎?

能, 前提是工作階段在 AutoJs6 位於前景時開啟. 工作階段開啟期間外掛執行相機前景服務, 通知欄會顯示相機正在使用. AutoJs6 已在背景執行或手機停在鎖定畫面時 (Android 11 以上), 系統不允許使用相機, 此時開啟相機會回報 CAMERA_DISABLED: 有的系統在開啟時直接回報錯誤, 有的先開啟工作階段再回報並關閉. 回到前景後再開啟即可正常使用, 不需要重新啟動外掛. 部分廠商系統會額外限制背景相機, 相容情況見開發路線圖中的裝置矩陣.

#### 外掛會把相片存進相簿嗎?

不會. 外掛不申請儲存權限, 也不寫入系統相簿; 只有指令碼傳入 `path` 時, AutoJs6 才把相片寫到該路徑.

******

### 權限與安全

******

外掛在設計上盡量縮小權限範圍:

- 受保護的入口: 能力服務與啟動入口受 AutoJs6 外掛權限 (`org.autojs.permission.PLUGIN`) 保護, 其他應用程式無法直接呼叫; 前景服務與透明啟動頁不匯出.
- 相機: 只申請 `CAMERA`, 相機類前景服務權限, 以及 Android 13 以上顯示相機使用通知所需的通知權限; 相機只在工作階段開啟期間使用, 工作階段關閉, 指令碼結束或 AutoJs6 被終止時立即釋放.
- 網路與儲存: 網路權限只用於設定頁的檢查更新 (只讀取 AutoJs6 官方外掛索引, 自動檢查每 12 小時最多一次, 可以關閉), 不申請儲存權限; 影格與相片只在外掛和 AutoJs6 之間傳遞, 不會上傳, 也不寫入系統相簿.
- 獨占: 同一時間只有一個工作階段 (指令碼或外掛取景頁), 占用者會寫在錯誤訊息中.

******

### 外掛介面

******

以下資訊面向 AutoJs6 主程式與外掛開發者, 主程式透過這些識別碼發現外掛並完成能力協商:

```text
application id: io.github.supermonster003.autojs6.plugin.three.prism.camera
plugin id: three-prism-camera
engine: camera
variant: default
info service: org.autojs.plugin.INFO (category three-prism-camera)
capability service: org.autojs.plugin.CAMERA (category camera)
wake action: org.autojs.plugin.action.WAKE
minimum host build: 6641
native libraries: libimage_processing_util_jni.so, libsurface_util_jni.so (CameraX), libandroidx.graphics.path.so (Compose); one APK per ABI plus a universal APK, stored uncompressed and 16 KB page-aligned
```

******

### 開發路線圖

******

功能規劃, 設計決策與完成情況以可勾選清單記錄在 ROADMAP.md 中. 未勾選的項目沒有實作.

- [檢視 ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/ROADMAP.md)

******

### 發行歷史

******

#### v1.0.2

_2026/12/03_

- `修復` 外觀跟隨 AutoJs6, 而系統的語言或夜間模式與 AutoJs6 不同時, 開啟或返回外掛介面, 以及在設定中變更外觀後, 介面偶爾先按系統的語言與夜間模式顯示一下 (例如閃過一次黑色背景) 再變回來; 在設定中確認變更外觀後, 選擇對話方塊現在先關閉再重新整理介面, 不再在重新整理後的介面上停留約兩秒
- `修復` 外掛外觀與系統深淺色不同時 (例如系統是淺色, 外掛跟隨 AutoJs6 使用深色), 冷啟動的啟動畫面會先按系統的深淺色顯示, 開啟後再跳成外掛的外觀. 現在外掛會把外觀告訴系統, 在 Android 12 以上從安裝後的第二次啟動起, 啟動畫面直接使用外掛的外觀 (Android 11 以下的啟動畫面仍按系統深淺色). AutoJs6 的夜間模式設為跟隨系統時, 系統切換深淺色之後, 啟動畫面也會隨之改變, 不會仍按切換前的深淺色顯示
- `優化` 發行歷史頁中的連結顯示為可點按的連結文字, 點按後在瀏覽器中開啟, 不再顯示連結的原始寫法
- `優化` 指向 autojs6.com 的連結改為 GitHub 上的網址 (該網域將於 2027 年 3 月到期)

#### v1.0.1

_2026/11/19_

- `優化` 發行歷史頁改為按版本展開或收起: 收起時顯示日期與各類別的項目數, 展開後每個類別只標示一次, 可一次展開或收起全部, 開啟時展開最新版本; 頁面標題由 "版本記錄" 改為 "發行歷史", 副標題為外掛名稱, 設定頁 "關於" 區段與更新對話方塊中的入口也隨之改名

#### v1.0.0

_2026/11/08_

- `提示` 指令碼 API 見 [AutoJs6 文件 > 相機 (Camera)](https://supermonster003.github.io/AutoJs6-Documentation/#/camera)
- `提示` 指令碼使用 camera 模組需要 AutoJs6 6.8.1 (內部版本號 6641) 或更高版本; 外掛的取景頁與設定頁不依賴 AutoJs6
- `提示` 目前圖示為候選圖案, 之後可能更換
- `新增` 外掛骨架: Wake 啟用協定與外掛中心身分服務
- `新增` 相機能力服務: 同一時間只有一個工作階段能使用相機, 被占用時回報占用者; 使用相機期間顯示前景通知, AutoJs6 結束後相機立即釋放, 通知隨之消失
- `新增` AutoJs6 在背景執行或手機停在鎖定畫面時 (Android 11 以上), 系統不允許使用相機, 此時開啟相機會回報 CAMERA_DISABLED (視系統而定, 開啟時直接回報錯誤, 或工作階段先回報再關閉), 回到前景後再開啟即可正常使用; 在前景開啟的工作階段轉到背景或關閉螢幕後照常擷取影格
- `新增` 連續擷取影格: RGBA 影格經 3 塊共用記憶體 (Android 8.1 以上) 或 3 個暫存檔 (Android 7.0 - 8.0) 輪流交給 AutoJs6, 可設定解析度與影格率; 影格在格式轉換時即依螢幕方向轉正, AutoJs6 只需視需要鏡像, 每個影格耗時更低; 來不及處理的影格會被略過並計數
- `新增` 拍照: JPEG 以唯讀檔案交給 AutoJs6, 並附帶寬高, EXIF 方向, 位元組數與是否鏡像; 可設定畫質, 解析度與閃光模式; 鏡像照片只改寫 EXIF 方向, 不重新編碼; 個別相機 (例如 Android 7.0 模擬器) 不寫入照片方向, 外掛會補寫 90 / 270 度的方向, 使照片依手持方向顯示 (漏寫的 180 度無法辨識)
- `新增` 預覽: 畫面顯示在 AutoJs6 提供的介面上, 旋轉螢幕後方向隨之調整; 前置鏡頭的預覽預設鏡像, 影格與照片預設不鏡像; 顯示預覽的介面關閉後自動停止預覽, 擷取影格與拍照照常進行
- `新增` 控制: 手電筒, 閃光模式, 變焦 (倍率或線性), 曝光補償, 點按對焦與測光; 裝置不支援的項目 (例如前置鏡頭的閃光燈) 回報 UNSUPPORTED
- `新增` 相機權限: 未授權時開啟相機回報 PERMISSION_DENIED, 可以要求授權; Android 13 以上同時要求通知權限, 以顯示相機使用中的通知
- `新增` 取景頁: 從啟動器開啟, 可切換鏡頭, 開關手電筒, 用滑桿或雙指縮放變焦, 輕觸畫面對焦; 拍下的照片只顯示畫面與解析度, 不會儲存; 前置鏡頭的畫面在螢幕上鏡像顯示, 照片不鏡像
- `新增` 指令碼呼叫 camera.capture({ ui: true }) 時開啟同一個取景頁: 照片直接交給指令碼, 取消則傳回 null; AutoJs6 在背景執行導致取景頁無法開啟時, 10 秒後回報 UI_REQUIRES_FOREGROUND, 不會一直等待
- `新增` 相機正被指令碼使用時, 取景頁顯示是哪個指令碼, 並可停止該指令碼後接手相機
- `新增` 設定頁 (取景頁右上角): 外觀 (語言, 夜間模式, 主題色, 啟動器圖示), 相機與通知權限, 預設鏡頭, 預設分析解析度與影格速率, 前景服務通知, 診斷 (CameraX 版本, 各鏡頭的功能, 目前使用相機的一方) 與版本記錄
- `新增` 指令碼沒有指定鏡頭, 解析度或影格速率時, 使用設定頁中的預設值 (初始為後置鏡頭, 640x480 與裝置本身的影格速率); 指令碼指定的值一律優先
- `新增` 檢查更新: 在設定頁查看官方外掛索引中的新版本及其說明, 可以忽略某個版本; 開啟設定頁時自動檢查 (每 12 小時最多一次, 可以關閉); 網路權限只用於檢查更新, 外掛不會上傳相機畫面與相片
- `新增` 依 ABI 分別提供安裝套件 (arm64-v8a, armeabi-v7a, x86_64, x86), 另有適用於所有裝置的 universal 安裝套件; CameraX 與 Compose 內建的原生程式庫已按 16 KB 記憶體分頁對齊
- `新增` 10 種語言的 README, 外掛中心說明與更新日誌, 由 JSON 來源檔案統一產生
- `相依性` 附加 Jetpack CameraX 版本 1.6.2 (開啟相機, 拍照, 擷取影格與取景)
- `相依性` 附加 Jetpack Compose BOM 版本 2026.09.00 (外掛介面)
- `相依性` 附加 AndroidX Activity Compose 版本 1.12.2
- `相依性` 附加 AndroidX Core KTX 版本 1.16.0
- `相依性` 附加 AndroidX ExifInterface 版本 1.4.2 (寫入照片的 EXIF 方向)
- `相依性` 附加 Material Color Utilities (MaterialKolor) 版本 4.1.1 (外掛介面的主題色)

##### 更多發行歷史可參閱

* [CHANGELOG.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/app/src/main/assets/doc/CHANGELOG-zh-Hant-TW.md)

******

### 建置

******

本節面向希望從原始碼建置外掛的開發者.

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
.\gradlew.bat :app:appendDigestToReleasedFiles
py .python\generate_markdown.py --check
py .python\generate_icon_studio.py --check
py .python\check_repository.py
```

******

### 授權

******

專案程式碼使用 [Mozilla Public License 2.0](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/LICENSE). 第三方元件的授權見第三方聲明.

- [第三方聲明 (THIRD_PARTY_NOTICES.md)](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Prism-Camera/blob/master/THIRD_PARTY_NOTICES.md)

******

### 相關連結

******

- AutoJs6 專案: https://github.com/SuperMonster003/AutoJs6
