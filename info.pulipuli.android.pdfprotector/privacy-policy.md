# Privacy Policy — PDF Protector

**Effective date: October 26, 2026**

**App:** PDF Protector  
**Package:** `info.pulipuli.android.pdfprotector`  
**Developer:** 布丁布丁吃布丁 (pulipulichen / Pulipuli Chen)  
**Privacy contact:** pulipuli.chen@gmail.com

## Overview

PDF Protector (Android package `info.pulipuli.android.pdfprotector`) is developed by 布丁布丁吃布丁 (pulipulichen / Pulipuli Chen). It encrypts and decrypts PDF documents on your Android device.

The current app does **not** upload PDF files or passwords to the developer, require an account, display ads, integrate analytics or tracking SDKs, or send app telemetry. Its Android manifest does not request Internet access. It does handle the files you select and retain limited local information described below.

## PDF files and how they are used

When you select a PDF using Android's document picker or open/share one from another app, PDF Protector receives access to that chosen document and reads its contents on your device to inspect, encrypt, or decrypt it.

PDF processing uses an on-device PDF library (PDFBox for Android). The processed PDF is written only to the destination you choose using Android's system save dialog. The original PDF is not intentionally overwritten. Depending on your chosen location, the saved file may be accessible to other apps, cloud-sync providers, or people who can access that location. Those recipients or services are outside the developer's control.

While working, the app temporarily holds file data in device memory. It does not operate a developer-controlled PDF upload or storage service.

## Passwords and the Android clipboard

Passwords you enter or generate are used to protect or unlock the selected PDF. Passwords and in-progress values are kept in app memory for the current session, including rotation, rather than saved to the app's recent-file history or persistent preferences.

If you tap **Copy password**, the password is placed on the Android system clipboard. Clipboard contents may remain available to the system, keyboard, or other permitted apps according to your Android version and device settings. Clear the clipboard when it is no longer needed and store passwords securely. A PDF saved with a password remains accessible to anyone who knows that password.

## Information stored on your device

The app maintains a recent-file history of **up to 10 processed PDFs** in its app-private Android SharedPreferences. Each entry contains the output file name, its document URI (which may identify its storage location), whether encryption or decryption was performed, and a timestamp. Older entries are removed from this list as new entries are added. Passwords and PDF contents are not stored in this history.

The app also stores your **Allow screenshots** preference using Android DataStore and your selected language using Android's per-app language settings or local SharedPreferences, depending on the Android version. These settings and the recent-file history are stored locally and are not sent to the developer.

## Data collection, sharing, and third parties

The current app does **not collect or transmit** your documents, passwords, recent-file records, personal identifiers, or settings to the developer or an external service. It does not sell user data and contains no advertising, analytics, or automatic crash-reporting SDKs.

PDFBox for Android is used locally for document processing; using this library does not mean your PDF is uploaded to its authors. Android, Google Play, the system file provider, or an app you deliberately share a document with may handle information under their own privacy practices. Any device backup, file synchronization, or store-level diagnostics performed outside PDF Protector are governed by the relevant platform or service.

## Permissions and screen protection

PDF Protector uses Android's document-selection, open/share, and save mechanisms to access only documents you select or send to it. The current manifest does not declare Internet, location, contacts, camera, microphone, or broad storage permissions.

By default, the app asks Android to block screenshots and screen recording of its window. You can change **Allow screenshots** in Settings. When you enable screenshots, anything visible on the screen (including an exposed password or document name) may be captured and handled by your device or other apps. Android screen protection cannot prevent every possible method of recording a display.

## Retention, deletion, and your choices

Recent-file history is limited to 10 entries and remains in app-private storage until replaced by newer entries or normally removed when the app is uninstalled. The current version does not provide a separate in-app history-clearing button. Language and screenshot preferences persist until changed or until the app's local data is removed.

PDF files you deliberately save remain in their chosen locations after uninstalling the app. Delete them with your file manager or storage provider if you no longer want them. If you copied a password, manage or clear it through Android's clipboard controls. The developer has no app-uploaded account or server-side PDF/password data to retrieve or delete.

You may stop processing a file or decline to save the output using Android's dialogs. App-private data can generally be removed through Android's app-storage controls or by uninstalling, subject to device behavior.

## Security

Document processing is local; app-private preferences are kept within Android's application storage. The app offers password-protected PDF output and an optional screenshot-protection setting. You are responsible for protecting your device, chosen storage destinations, exported documents, and copied passwords.

No software or device storage is guaranteed to be perfectly secure. The developer cannot control the security of third-party file providers or apps that receive a document at your direction.

## Children's privacy

PDF Protector is a general-purpose document utility and is not specifically directed at children. The app does not intentionally collect personal information from children or other users.

## Changes to this policy

This policy may be updated when app functionality, integrations, or data practices change. The effective date on this page will be revised when material changes are made. Review this page for the current policy.

## Contact

For questions or privacy requests, contact **布丁布丁吃布丁 (pulipulichen / Pulipuli Chen)** at **pulipuli.chen@gmail.com**. Developer website: https://blog.pulipuli.info/ .

This policy describes the Android PDF Protector app identified above, not every application published by the same developer.

---

# 隱私權政策 — PDF Protector

**生效日期：2026 年 10 月 26 日**

**App：** PDF Protector（PDF 保護工具）  
**套件名稱：** `info.pulipuli.android.pdfprotector`  
**開發者：** 布丁布丁吃布丁（pulipulichen／Pulipuli Chen）  
**隱私聯絡信箱：** pulipuli.chen@gmail.com

## 概要

PDF Protector（Android 套件名稱：`info.pulipuli.android.pdfprotector`）由「布丁布丁吃布丁」（pulipulichen／Pulipuli Chen）開發，用於在 Android 裝置上加密與解密 PDF。

目前版本**不會**將 PDF 或密碼上傳給開發者、不要求註冊帳號、不顯示廣告，也沒有整合分析、追蹤或自動遙測 SDK。Android Manifest 未要求網路權限。不過，App 仍會在裝置本機處理使用者選擇的檔案，並保存下列有限的本機資訊。

## PDF 檔案的存取與處理

當你透過 Android 文件選擇器選取 PDF，或從其他 App 開啟、分享 PDF 時，本 App 只會取得該指定文件的存取權，在裝置本機讀取內容以檢查、加密或解密。

PDF 處理由裝置上的 PDFBox for Android 函式庫完成。處理後的 PDF 透過 Android 系統儲存對話框，寫入你選擇的位置，並不會主動覆寫原始檔案。依儲存位置而定，其他 App、雲端同步服務或能存取該位置的人可能取得輸出檔案；其資料處理不受本開發者控制。

處理期間，App 會暫時將檔案資料保留在裝置記憶體中；開發者並沒有用來接收或儲存 PDF 的雲端服務。

## 密碼與 Android 剪貼簿

你輸入或產生的密碼只用於加密或解密選定 PDF。密碼與作業中的資料暫存在本次使用期間的 App 記憶體中（包含畫面旋轉時），不會寫入最近檔案紀錄或永久偏好設定。

若你按下「**複製密碼**」，密碼會交給 Android 系統剪貼簿。依 Android 版本與裝置設定，系統、鍵盤或其他獲准存取的 App 可能讀取剪貼簿內容。使用後請清除剪貼簿，並妥善保存密碼。知道密碼的人可能開啟受該密碼保護的 PDF。

## 儲存在裝置上的資訊

App 會在 Android App 私有的 SharedPreferences 中記錄**最多 10 筆最近處理的 PDF**，每筆包含輸出檔名、文件 URI（可能反映儲存位置）、執行的是加密或解密，以及操作時間。新紀錄加入時會淘汰舊紀錄；不會在歷史紀錄保存密碼或 PDF 內容。

「**允許螢幕截圖**」設定透過 Android DataStore 儲存；選擇的介面語言則依 Android 版本，儲存在系統的各 App 語言設定或本機 SharedPreferences。這些資料只保存在本機，不會傳給開發者。

## 資料蒐集、分享及第三方

目前的 App **不會蒐集或傳送** PDF、密碼、最近檔案紀錄、個人識別資訊及設定到開發者或外部服務；不販售使用者資料，也沒有廣告、分析或自動崩潰回報 SDK。

PDFBox for Android 僅供本機處理 PDF，不代表文件會上傳給該函式庫作者。Android、Google Play、系統文件供應者，以及你主動分享文件的其他 App，可能依各自的隱私權政策處理相關資訊。由裝置備份、檔案同步或商店平台在本 App 之外執行的作業，適用各服務本身的規範。

## 權限與螢幕保護

App 透過 Android 文件選擇、開啟／分享及儲存機制，僅存取你指定或傳入的文件。目前 Manifest 未宣告網路、定位、聯絡人、相機、麥克風或廣泛儲存空間權限。

App 預設要求 Android 阻擋 App 畫面的截圖與螢幕錄影；你可以在設定中變更「**允許螢幕截圖**」。開啟後，畫面上的資訊（例如顯示中的密碼或檔名）可能被裝置或其他 App 擷取。Android 的畫面保護功能無法阻止所有形式的外部拍攝。

## 保存期限、刪除與使用者選擇

最近檔案紀錄上限為 10 筆，會在新紀錄加入時被取代；原則上也會在解除安裝 App 時隨 App 私有資料一同刪除。目前版本沒有獨立的清除歷史紀錄按鈕。語言及截圖設定會保留到你自行變更或清除 App 資料為止。

你主動儲存的 PDF 不會因解除安裝 App 而自動刪除；若不再需要，請在檔案管理器或儲存服務中自行刪除。已複製的密碼可透過 Android 剪貼簿功能管理或清除。開發者沒有使用者上傳的帳號、PDF 或密碼資料可供遠端查閱或刪除。

你可以透過 Android 對話框取消檔案處理或不儲存輸出。通常可透過 Android 的應用程式儲存空間管理或解除安裝來移除 App 私有資料；實際結果視裝置行為而定。

## 安全措施

檔案於本機處理，App 的私有設定保存在 Android 應用程式儲存空間。本 App 提供 PDF 密碼保護及可調整的防截圖設定。請自行保護裝置、儲存位置、輸出檔案與剪貼簿中的密碼。

任何軟體或裝置儲存方式都無法保證絕對安全。你主動選用的第三方文件供應者或接收 App，其安全措施不受本開發者控制。

## 兒童隱私

PDF Protector 是一般用途的文件工具，並非專為兒童設計，也不會刻意蒐集兒童或其他使用者的個人資料。

## 隱私權政策變更

若功能、整合服務或資料處理方式有所變更，本政策可能更新，並於重大變更時修改本頁的生效日期。建議定期查看最新內容。

## 聯絡方式

隱私相關問題或要求，請聯絡開發者 **布丁布丁吃布丁（pulipulichen／Pulipuli Chen）**：**pulipuli.chen@gmail.com**。開發者網站：https://blog.pulipuli.info/ 。

本政策僅適用於上述 Android PDF Protector App，不代表同一開發者發行的其他應用程式。

