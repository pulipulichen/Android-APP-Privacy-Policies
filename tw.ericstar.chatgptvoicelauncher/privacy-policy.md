# Privacy Policy — ChatGPT Voice Launcher

**Effective date: December 10, 2026**

Developer: Pulipuli Chen (pulipulichen). This policy applies to ChatGPT Voice Launcher, Android application ID `tw.ericstar.chatgptvoicelauncher`.

## Overview

ChatGPT Voice Launcher is a small Android intent bridge. It receives supported Android assistant and voice-command intents, its custom action, or its custom URI, and then asks the separately installed official ChatGPT Android app to open the fixed URL `https://chatgpt.com/voice`. This app does not provide ChatGPT services, speech recognition, or voice conversations.

## Information handled by this app

The app does not collect, store, use, or transmit personal information or other user data to the developer or to third parties. It does not create user accounts and has no developer-operated server, database, analytics, advertising, or crash-reporting service. The reviewed source contains no runtime networking or analytics SDKs.

The app passes only the fixed voice URL to the Android system in an explicit intent addressed to package `com.openai.chatgpt`. It does not attach account credentials, user text, audio, transcripts, contact details, device identifiers, or other user-provided information to that intent.

## Audio, microphone, and conversations

This app does not request the Android microphone permission, record audio, perform speech recognition, store transcripts, or implement always-on listening or hotword detection. Its compatibility recognition-service endpoint does not start recording; it immediately returns an error. The official ChatGPT app is responsible for sign-in, microphone access, audio capture, speech processing, and the voice conversation. OpenAI handles information processed by its app under its own terms and privacy policy. This launcher does not control that separate app's data practices.

## Android permissions and system components

The reviewed app manifest does not declare runtime or network permissions. In particular, it does not request microphone, camera, location, contacts, storage, Bluetooth, notification, or Internet access. Its voice-interaction services are protected by Android's system-level `android.permission.BIND_VOICE_INTERACTION` permission so that the Android system can bind to them as part of the assistant flow.

The app may open Android's default-app settings when you choose to set it as the default digital assistant. Android system settings and the official ChatGPT app operate separately from this launcher.

## Local storage, retention, and deletion

The app does not create user accounts or persist user data in app files, databases, preferences, or logs. Android app backup is disabled, and the app's backup and device-transfer rules exclude app data. Because the app does not store user data, there is no in-app data export or deletion feature to provide. Uninstalling the app removes the app from your device.

Android and Google Play may process installation, update, security, or device information under their own services and policies. Such platform-level processing is not data collection performed by this app's code.

## Third-party services and data sharing

The app contains no advertising, analytics, crash-reporting, or other third-party runtime SDK. It does not share user data with the developer or another third party. When you continue into the separately installed official ChatGPT app, that app and its provider process information according to their own policies and terms.

## Children's privacy

This utility is not designed for or directed at children. Users should follow the age requirements and terms that apply to the official ChatGPT app and the laws in their location.

## Changes to this policy

If the app's data handling changes, this policy will be updated on this page with a revised effective date. The policy describes the reviewed source version and should be rechecked whenever the app adds permissions, SDKs, storage, network requests, or other data-processing behavior.

## Contact

For privacy questions about this app, contact the developer at [pulipuli.chen@gmail.com](mailto:pulipuli.chen@gmail.com).

---

# 隱私權政策｜ChatGPT Voice Launcher

**生效日期：2026 年 12 月 10 日**

開發者：Pulipuli Chen（pulipulichen）。本政策適用於 Android 應用程式 ChatGPT Voice Launcher，套件名稱為 `tw.ericstar.chatgptvoicelauncher`。

## 概要

ChatGPT Voice Launcher 是一個輕量的 Android Intent 轉接工具。它接收 Android 助理、語音指令、自訂 Intent 或自訂 URI，接著要求另外安裝的官方 ChatGPT Android App 開啟固定網址 `https://chatgpt.com/voice`。本 App 不提供 ChatGPT 服務、語音辨識或語音對話功能。

## 本 App 處理的資訊

本 App 不會向開發者或第三方蒐集、儲存、使用或傳送個人資訊及其他使用者資料。本 App 不建立使用者帳號，也沒有由開發者營運的伺服器、資料庫、分析、廣告或當機回報服務。經檢查的原始碼沒有執行階段網路或分析 SDK。

本 App 只會透過明確指定目標套件 `com.openai.chatgpt` 的 Android Intent，傳遞固定的語音模式網址。這個 Intent 不會附加帳號憑證、使用者輸入文字、音訊、逐字稿、聯絡資料、裝置識別碼或其他使用者提供的資訊。

## 音訊、麥克風與對話

本 App 不要求 Android 麥克風權限、不錄音、不執行語音辨識、不儲存逐字稿，也不實作常駐聆聽或喚醒詞偵測。為相容 Android 語音助理設定而宣告的辨識服務不會開始錄音，而是立即回傳錯誤。登入、麥克風存取、音訊擷取、語音處理與語音對話均由官方 ChatGPT App 負責。OpenAI 會依其自身條款及隱私權政策處理該 App 所處理的資訊；本轉接工具無法控制該獨立 App 的資料處理方式。

## Android 權限與系統元件

經檢查的 App Manifest 沒有宣告執行階段或網路權限，尤其不要求麥克風、相機、位置、聯絡人、儲存空間、藍牙、通知或 Internet 權限。語音助理服務受到 Android 系統層級的 `android.permission.BIND_VOICE_INTERACTION` 權限保護，讓 Android 系統能在助理流程中繫結這些服務。

當你選擇將本 App 設為預設數位助理時，本 App 可能開啟 Android 的預設應用程式設定。Android 系統設定及官方 ChatGPT App 均獨立於本轉接工具運作。

## 本機儲存、保存期限與刪除

本 App 不建立使用者帳號，也不會在 App 檔案、資料庫、偏好設定或記錄檔中保存使用者資料。Android App 備份已停用，備份與裝置資料轉移規則也排除 App 資料。由於本 App 不儲存使用者資料，因此沒有需要提供的 App 內資料匯出或刪除功能。解除安裝即可從裝置移除本 App。

Android 與 Google Play 可能依其自身服務及政策處理安裝、更新、安全性或裝置資訊。這類平台層級處理並非本 App 程式碼所執行的資料蒐集。

## 第三方服務與資料分享

本 App 不含廣告、分析、當機回報或其他第三方執行階段 SDK，也不會向開發者或其他第三方分享使用者資料。當你繼續開啟另外安裝的官方 ChatGPT App 時，該 App 及其服務提供者會依各自的政策與條款處理資訊。

## 兒童隱私

本工具並非為兒童設計，也不是以兒童為主要使用對象。使用者應遵守官方 ChatGPT App 適用的年齡要求、服務條款及所在地法律。

## 政策變更

如果 App 的資料處理方式有所變更，本頁將更新政策內容及生效日期。本政策描述經檢查的原始碼版本；每當 App 新增權限、SDK、儲存、網路請求或其他資料處理行為時，都應重新檢查本政策。

## 聯絡方式

如有本 App 的隱私權問題，請透過 [pulipuli.chen@gmail.com](mailto:pulipuli.chen@gmail.com) 聯絡開發者。
