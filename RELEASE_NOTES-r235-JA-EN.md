# DLM Desktop 1.3.24 / r235

## 日本語

埋込みブラウザーとWebView2を使うキャッシュ操作の最低許可版を、公式安定版 WebView2 Runtime **158.0.4370.61** に更新しました。DLMと公式Runtimeを更新し、DLMを再起動してください。旧Runtimeでは対象操作を開始する前に更新を案内します。ライブラリ閲覧と手動取り込みは引き続き利用できます。

MicrosoftのWindows x64安定版修正一覧と、同じ版の公式WebView2配布を照合した最小更新です。Webコンテンツの描画・移動に関わるCritical修正（ANGLE、GPU、Navigation、Layout等）を使用するため、旧ランタイムの許可を取り消します。同梱.NET・ネイティブ依存関係と、既存の認証・ダウンロード・ファイル境界は維持します。

DLMを終了し、ZIP全体を新しい空フォルダーへ展開してください。既存の作品やユーザーデータを削除する必要はありません。

## English

Embedded browsing and WebView2-backed cache operations now require official Stable WebView2 Runtime **158.0.4370.61 or later**. Update DLM and the official Runtime, then restart DLM. Older Runtimes are rejected before those operations begin. Library browsing and Manual Intake remain available.

This minimal update requires current Microsoft Windows x64 Stable rendering fixes, including CVE-2026-141885 (ANGLE), CVE-2026-141809 (GPU), CVE-2026-141711 (Navigation), and CVE-2026-141903 (Layout), identified as Critical in the upstream security announcement and mapped to Microsoft's .61 update. The exact WebView2 Runtime is available from Microsoft. Bundled .NET and native dependencies are retained. Other unmapped Chromium candidates and standalone PDFium applicability remain under review; this release does not claim to resolve them.

Close DLM and extract the complete ZIP into a new empty folder. Keep existing works and user data.

- [Official WebView2 Runtime download](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
- [Microsoft security update notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security)
- [Microsoft Windows x64 Stable version and CVE feed](https://edgeupdates.microsoft.com/api/products?view=enterprise)
- [WebView2 Runtime distribution and security updates](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)
- [Upstream security announcement](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html)
