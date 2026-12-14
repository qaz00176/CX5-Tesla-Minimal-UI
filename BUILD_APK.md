# 使用 GitHub Actions 自動建置 APK

這個專案已設定 GitHub Actions。將原始碼上傳到 GitHub 後，GitHub 雲端會自動安裝 JDK 17、Android SDK 34 與 Gradle 8.7，並編譯 Debug APK；不需要在自己的電腦安裝 Android Studio 或 Android SDK。

## 第一次設定

1. 登入 GitHub，建立一個新的空白 Repository（例如 `cx5-tesla-minimal-ui`）。不要勾選自動建立 README、License 或 `.gitignore`，避免第一次推送時發生分支衝突。
2. 將本 ZIP 解壓縮，進入 `CX5_Tesla_Minimal_UI_v2` 專案資料夾。
3. 在該資料夾空白處按住 Shift 並按滑鼠右鍵，選擇「在這裡開啟 PowerShell 視窗」或「在終端機中開啟」。
4. 依序執行以下命令（把網址換成你自己的 GitHub Repository 網址）：

```powershell
git init -b main
git add .
git commit -m "Initial CX-5 Tesla Minimal UI"
git remote add origin https://github.com/你的GitHub帳號/cx5-tesla-minimal-ui.git
git push -u origin main
```

若 Windows 尚未安裝 Git，請先安裝 Git for Windows，並重新開啟 PowerShell。

## 自動建置 APK

- 每次推送到 `main` 或 `master` 分支，GitHub Actions 都會自動建置。
- 也可以在 Repository 頁面選擇 **Actions → Build CX-5 Android APK → Run workflow**，手動啟動建置。
- 第一次使用時，若 GitHub 顯示工作流程尚未啟用，請進入 Actions 頁面並啟用工作流程。

## 下載 APK

1. 開啟 GitHub Repository 的 **Actions** 頁面。
2. 點選最新一次 **Build CX-5 Android APK** 執行紀錄。
3. 確認工作流程顯示綠色勾勾，並在頁面下方 **Artifacts** 區塊下載 `CX5-Tesla-Minimal-UI-v2-debug-apk`。
4. 解壓縮下載的 Artifact ZIP，即可取得 `CX5-Tesla-Minimal-UI-v2-debug.apk`。
5. 將 APK 傳到車機安裝即可。若 Android 提示簽章不一致，先解除安裝舊版再安裝新版；解除安裝可能會清除舊 App 的本機設定。

## 建置規格

- JDK：17
- Gradle：8.7
- Android Gradle Plugin：8.5.2
- Android SDK Platform：34
- Build variant：`debug`
- Application ID：`com.carui.tesla13`

> APK 由 GitHub Actions 的雲端工作流程實際編譯產生。本工作環境沒有 Android SDK／Build Tools，無法在此代替 GitHub 執行建置；第一次推送後請以 Actions 執行結果的綠色勾勾及 Artifact 是否出現，確認編譯成功。
