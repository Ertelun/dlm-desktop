# DLM Desktop 1.3.26 / r237

## 日本語

埋込みブラウザーとWebView2を使うキャッシュ操作には、公式安定版 WebView2 Runtime **159.0.4402.70以降**が必要です。MicrosoftのWindows x64 Stable配布データで対応が確認されたChromium Critical修正を必須にする最小更新です。DLMと公式Runtimeを更新してDLMを再起動してください。旧Runtimeでは対象操作の前に更新を案内します。ライブラリ閲覧と手動取り込みは引き続き利用できます。

DLMを終了し、ZIP全体を新しい空フォルダーへ展開してください。既存の作品やユーザーデータを削除する必要はありません。同梱依存関係と既存の認証・ダウンロード・ファイル境界は維持します。未確定の別のChromium候補を解決済みとは扱いません。

## English

Embedded browsing and WebView2-backed cache operations require official Stable WebView2 Runtime **159.0.4402.70 or later**. This minimal update requires the reviewed Chromium Critical fixes mapped in Microsoft's Windows x64 Stable feed and distributed in the corresponding official WebView2 Runtime. Update DLM and the official Runtime, then restart DLM. Older Runtimes are rejected before these operations begin. Library browsing and Manual Intake remain available.

Close DLM and extract the complete ZIP into a new empty folder. Keep existing works and user data. Bundled dependencies and existing credential, download and file boundaries are retained. Other unmapped Chromium candidates, native-library applicability and .NET advisory candidates remain under review.

- [Official WebView2 Runtime download](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
- [Microsoft security update notes](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security)
- [Microsoft Windows x64 Stable version and CVE feed](https://edgeupdates.microsoft.com/api/products?view=enterprise)
- [WebView2 Runtime distribution and security updates](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)

Reviewed Windows Navigation/Layout Critical fixes: CVE-2026-153119, CVE-2026-153124, CVE-2026-153172, CVE-2026-153281, CVE-2026-153285.
Unmapped CVE-2026-155242 and other unresolved candidates remain under review; this release does not claim their resolution.
