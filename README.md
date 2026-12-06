# 口袋吉他 Android App

把 `app/src/main/assets/index.html` 包成 Android App 的專案。

## 方法一：GitHub 自動打包（不用電腦軟體）
1. 把整個資料夾上傳到一個 GitHub 儲存庫的 `main` 分支。
2. GitHub Actions 會自動執行「Build APK」，約 3–5 分鐘。
3. 到儲存庫的 Releases 頁面，用手機點 `PocketGuitar.apk` 下載安裝。

## 方法二：Android Studio
1. 用 Android Studio 開啟這個資料夾，等 Gradle 同步完成。
2. 手機開啟「開發人員選項 → USB 偵錯」，接上電腦，按 Run ▶ 直接裝到手機；
   或選 Build → Build App Bundle(s) / APK(s) → Build APK(s)，APK 在 `app/build/outputs/apk/`。

## 更新 App 內容
替換 `app/src/main/assets/index.html`，並把 `app/build.gradle` 的 versionCode 加 1，重新打包即可覆蓋安裝。
