## English

KIKI SNAP v2.1.4 is a stability and quality release focused on macOS screen capture reliability, Retina image quality, and DMG usability.

### Platform availability

- **Windows version**: Distributed via Microsoft Store.
  If you are using an older `.exe` version, please install the latest version from the Microsoft Store:
  [Microsoft Store (Kiki Snap)](https://apps.microsoft.com/detail/9MVL87BDGF7G)
- **macOS version**: Distributed via GitHub Releases
  - For Apple Silicon Macs (M1 or later), macOS 13 or later

### What's new in v2.1.4

- **More reliable automatic capture**
  - Fixed an issue where moving the mouse cursor to a screen corner triggered PyAutoGUI's failsafe and abruptly stopped capture
  - Improved page-change detection so small changes (such as a single line, chapter title pages, or page numbers near the edge) are captured without skipping, while ignoring blinking cursors, scrollbar fade-outs, and system clock ticks
  - Added automatic retry if a page-turn key press is dropped, and re-turns the page when choosing to continue from the stop confirmation dialog
  - Added safe fallback storage locations if the Documents folder is inaccessible, and stops safely after repeated save failures
- **macOS improvements**
  - Preserved native Retina resolution during screen capture and maintained logical page dimensions when exporting to PDF
  - Switched foreground app detection to a faster method (`lsappinfo`) that avoids unnecessary macOS Automation permission prompts and prevents capture lockups on first run
  - Improved Screen Recording permission detection using macOS's official preflight API
  - Updated the macOS updater to select the DMG matching your Mac's architecture
  - Included an `Applications` shortcut and `READ_ME_FIRST.txt` inside the DMG with first-launch instructions

---

## 日本語

KIKI SNAP v2.1.4 では、macOS 版を中心とした自動キャプチャの安定性・精度向上、Retina 高画質対応、および DMG 配布パッケージの使い勝手を改善しました。

### 対応プラットフォーム

- **Windows版**: Microsoft Store からダウンロードしてください（GitHub での `.exe` 配布は終了しています）。
  旧 `.exe` 版をご利用の方は、以下の Microsoft Store ページから最新版をインストールしてください。
  [Microsoft Store (Kiki Snap)](https://apps.microsoft.com/detail/9MVL87BDGF7G)
- **macOS版**: GitHub Releases で配布しています
  - Apple Silicon 搭載 Mac（M1 以降）／ macOS 13 以降対応

### 更新内容

- **自動キャプチャの安定性と精度を改善**
  - マウスカーソルを画面の四隅に避けた状態でキャプチャすると強制終了してしまう不具合を修正
  - 同一ページの判定ロジックを見直し、本文1行だけの変化・章扉・画面端に近いページ番号の変化を確実に捉えつつ、スクロールバーの消滅や時計の切り替わりでは誤動作しないよう改善
  - ページ送りキーの取りこぼし時に自動でキーを再送し、「終了前に確認」で続行を選んだ際も確実にページを送るように改善
  - 書類フォルダへの書き込みが許可されていない場合の保存先フォールバックと、連続エラー時の安全停止を追加
- **macOS 版の改善**
  - Retina ディスプレイの解像度を落とさず高精細なままキャプチャ・PDF 化できるように改善（PDF のページ寸法も実寸を維持）
  - 前面アプリの判定方式を見直し、初回自動キャプチャ時に不要な「オートメーション」権限ダイアログが出ないよう改善
  - 画面収録権限のチェックを macOS 公式 API ベースに改善
  - 自動アップデーターが Mac の CPU アーキテクチャ（Apple Silicon / Intel）に合う DMG を正しく選ぶよう修正
  - 配布用 DMG 内に `Applications` フォルダへのショートカットと初回起動ガイド（`READ_ME_FIRST.txt`）を同梱
