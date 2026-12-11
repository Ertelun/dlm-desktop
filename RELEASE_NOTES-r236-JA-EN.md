# DLM Desktop 1.3.25 / r236

## 日本語

埋込みブラウザーとWebView2を使うキャッシュ操作の最低許可版を、公式安定版 WebView2 Runtime **159.0.4402.55** に更新しました。WebAudioのCritical修正（CVE-2026-147937）のWindows版への収録と、同じ版の公式WebView2配布を確認した最小更新です。DLMと公式Runtimeを更新してDLMを再起動してください。旧Runtimeでは対象操作の前に更新を案内します。ライブラリ閲覧と手動取り込みは引き続き利用できます。

DLMを終了し、ZIP全体を新しい空フォルダーへ展開してください。既存の作品やユーザーデータを削除する必要はありません。同梱.NET・ネイティブ依存関係と、既存の認証・ダウンロード・ファイル境界は維持します。

## English

Embedded browsing and WebView2-backed cache operations now require official Stable WebView2 Runtime **159.0.4402.55 or later**. This minimal update requires the Windows WebAudio Critical fix, CVE-2026-147937, mapped in Microsoft's Windows x64 Stable feed and available in the same official WebView2 Runtime. Update DLM and the official Runtime, then restart DLM. Older Runtimes are rejected before these operations begin. Library browsing and Manual Intake remain available.

Close DLM and extract the complete ZIP into a new empty folder. Keep existing works and user data. Bundled dependencies are retained. Other Chromium candidates, native-library applicability and .NET advisory candidates remain under review; this release does not claim to resolve them.

- [Official WebView2 Runtime download](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
- [Microsoft security update notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security)
- [Microsoft Windows x64 Stable version and CVE feed](https://edgeupdates.microsoft.com/api/products?view=enterprise)
- [WebView2 Runtime distribution and security updates](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)
