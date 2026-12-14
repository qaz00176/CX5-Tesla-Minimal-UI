# CX-5 Drive UI 2.0 — 13.1 吋橫向車機桌面

以原本的 Android 專案為基礎，重新整理成更接近 Tesla 車機的極簡深色介面：深石墨底色、低對比玻璃卡片、藍色狀態強調、減少 Emoji 與裝飾元件。

## 這次調整

- 首頁維持「左側 CX-5 車輛資訊、右側導航入口」的雙區結構；可切換成寬版導航畫面。
- 頂部資訊列改為簡化 HOME / WIDE、GPS 狀態、車型、日期與時間。
- 速度無定位資料時顯示 `--`；取得 GPS 後顯示速度與 STOPPED / MOVING 狀態。此狀態是 GPS 推算，不代表實際排檔位置。
- 車輛圖示保留 CX-5 停車／行駛圖片、門片動畫、尾門、方向燈、雙黃燈、大燈與煞車燈視覺效果。
- CAN bus 更新時同步更新車輛圖、方向燈按鈕、門／燈狀態與空調溫度顯示。
- 門片、大燈與煞車按鈕屬於介面預覽操作，不會對實車下達控制命令；實際車況應由 CAN bus 廣播提供。
- 導航與音樂可點擊啟動；長按各自的標籤可切換 Google 地圖／導航王／高德，以及 YT Music／Spotify／KKBOX。
- App Drawer 新增搜尋欄；底部 6 個自訂捷徑可點擊啟動、長按重新指定。
- 夜間模式與亮度控制分開處理，修正原本亮度調整會把整個 UI 一起淡化的問題。
- GPS 更新依 Activity 前景／背景生命週期註冊與釋放，避免切到其他 App 後仍持續占用定位。

## 車況資料來源說明

- 速度：Android GPS。GPS 未定位前顯示 `--`。
- 門片、大燈、煞車燈、方向燈、雙黃燈、空調：沿用 `CanbusReceiver.kt` 的廣播契約 `com.vsh.canbus.ACTION_VEHICLE_STATUS`。
- 導航背景目前是深色示意圖；點擊導航標籤或底部 N 會開啟選定的導航 App，並非內嵌即時地圖。
- 預覽按鈕僅切換車輛示意畫面，不會控制車門、大燈或煞車硬體。

## 使用 GitHub Actions 建置 APK

本專案已設定 `.github/workflows/build-apk.yml`。將專案推送到 GitHub 的 `main` 或 `master` 分支後，GitHub Actions 會自動使用 JDK 17、Gradle 8.7 與 Android SDK 34 編譯 Debug APK。也可以從 GitHub Repository 的 **Actions → Build CX-5 Android APK → Run workflow** 手動建置。

建置成功後，進入該次 Actions 執行紀錄，在頁面下方 **Artifacts** 下載 `CX5-Tesla-Minimal-UI-v2-debug-apk`，解壓縮即可取得 `CX5-Tesla-Minimal-UI-v2-debug.apk`。

第一次上傳 GitHub、啟動工作流程及下載 APK 的圖文步驟，請參考 `BUILD_APK.md`。

> 本專案提供 Debug APK。若安裝新版時出現簽章不一致，需先解除安裝舊版；解除安裝可能會清除 App 的本機設定。
