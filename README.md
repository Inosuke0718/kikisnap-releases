<p align="center">
  <img src="title.png" width="500" alt="KikiSnap Logo">
</p>

# Kiki Snap (リリース配布用 / Release Distribution)

**PDF化/画像化でつまずいた人の最終到達点。**

**The ultimate solution for those struggling with PDF/image conversion.**

画面を自動的にスクリーンショットし、ページをめくりながら連続でキャプチャ、最終的にPDF化までをサポートする汎用的なツールです。各種ビューアーアプリケーションでの資料記録を目的としています。

This is a versatile tool that automatically takes screenshots of your screen, captures pages continuously while turning them, and supports PDF conversion. It is designed for recording materials in various viewer applications.

---

## ダウンロード / Download

- **macOS 版**: 本リポジトリの [Releases](https://github.com/Inosuke0718/kikisnap-releases/releases) から最新の `.dmg` ファイルをダウンロードしてください。（Apple Silicon 搭載 Mac M1 以降 / macOS 13 以降対応）
  - **macOS**: Download the latest `.dmg` file from [Releases](https://github.com/Inosuke0718/kikisnap-releases/releases). (Requires Apple Silicon Mac M1 or later / macOS 13 or later)
- **Windows 版**: [Microsoft Store (Kiki Snap)](https://apps.microsoft.com/detail/9MVL87BDGF7G) からインストールしてください。（GitHub での `.exe` 配布は終了しています）
  - **Windows**: Please install from the [Microsoft Store (Kiki Snap)](https://apps.microsoft.com/detail/9MVL87BDGF7G). (Standalone `.exe` distribution on GitHub has been discontinued.)

---

## ⚠️ 【重要】macOS 版アプリ更新時の注意点（権限の再設定）

macOS 版 KikiSnap を新しいバージョンにアップデートした際、**システム設定上で権限のスイッチが「ON」のままに見えていても、実際には古いバージョンに紐づいた権限のまま残ってしまい、画面収録やページ送りが正常に動作しなくなることがあります。**

> [!IMPORTANT]
> **アプリを更新した後は、スイッチの ON/OFF を切り替えるだけではなく、必ず一度「旧バージョンの KikiSnap」の権限を削除（`−`）してから、「`＋`」ボタンで新しくインストールした KikiSnap を追加し直してください。**

### 手順

1. **アプリを置き換えて更新する**
   - 起動中の KikiSnap を終了し、新しくダウンロードした `.dmg` 内の `KikiSnap.app` を **「Applications（アプリケーション）」** フォルダへドラッグして **「置き換え」** ます。
   - ※DMG 内から直接起動せず、必ず **Applications** フォルダから起動してください。

2. **権限設定画面を開く**
   - macOS の **システム設定（System Settings）** > **プライバシーとセキュリティ（Privacy & Security）** を開き、以下の **2か所それぞれ** で再設定を行います。
     - **画面収録とシステムオーディオ録音（Screen & System Audio Recording）**
     - **アクセシビリティ（Accessibility）**

3. **旧バージョンの権限を削除して、新しい KikiSnap を追加し直す**

<p align="center">
  <img src="images/macos_permission_readd_step1.png" width="520" alt="macOS 権限設定画面で旧 KikiSnap を選択し、マイナスボタンで削除してからプラスボタンを押す手順">
</p>

   - **① 既存の KikiSnap を選択**: 一覧から **KikiSnap** をクリックして選択します（※スイッチが ON のままでも削除が必要です）。
   - **② `−` ボタンで一旦削除**: 下部の **`−`（マイナス）ボタン** をクリックし、旧バージョンの権限をリストから削除します。
   - **③ `＋` ボタンで追加開始**: 続けて **`＋`（プラス）ボタン** をクリックします。

<p align="center">
  <img src="images/macos_permission_readd_step2.png" width="680" alt="Applications フォルダ内の新しい KikiSnap を選択して Open をクリックする手順">
</p>

   - **④ 新しい KikiSnap を選択**: ファイル選択画面で **Applications（アプリケーション）** フォルダを開き、新しく置き換えた **KikiSnap** を選択します（※マウント中の DMG 側ではなく、必ず **Applications** フォルダ内のアプリを選択してください）。
   - **⑤ 「Open（開く）」をクリック**: 右下の **「Open（開く）」** をクリックして追加し、スイッチが **ON** になっていることを確認します。

4. **もう一方の権限も同様に設定し、アプリを再起動する**
   - **画面収録** と **アクセシビリティ** の両方で上記 **①〜⑤** を行ったあと、KikiSnap を一度完全に終了して再度起動してください。

<details>
<summary>初回起動時やアップデート後に「開発元を検証できない」「壊れているため開けません」と表示された場合</summary>

macOS 版 KikiSnap は現在 Apple 公証を受けていない配布版です。起動時に警告が表示された場合は、以下の手順をお試しください。

1. 警告ダイアログを一度閉じます。
2. **システム設定** > **プライバシーとセキュリティ** を開き、画面下部に表示される **「このまま開く」** をクリックします。
3. それでも「壊れているため開けません」と表示されて開けない場合は、ターミナルで以下を実行して隔離属性を解除してください。
   ```bash
   xattr -cr /Applications/KikiSnap.app
   ```

</details>

---

## ⚠️ [Important] macOS Update Notes (Re-adding Permissions)

When updating KikiSnap for macOS to a newer version, **macOS may continue to show the permission toggle as "ON" while keeping it bound to the previous version. As a result, screen capture or automatic page turning may stop working properly.**

> [!IMPORTANT]
> **After updating KikiSnap, simply toggling the switch OFF and ON is not enough. You must remove (`−`) the old KikiSnap entry from the permission list first, and then click the (`＋`) button to add the newly installed KikiSnap.**

### Steps

1. **Replace the existing app with the new version**
   - Quit KikiSnap if it is running, open the newly downloaded `.dmg`, and drag `KikiSnap.app` into your **Applications** folder, choosing **Replace**.
   - *Do not run KikiSnap directly from inside the DMG.*

2. **Open macOS Permission Settings**
   - Go to **System Settings** > **Privacy & Security** and perform the steps below for **both** of the following categories:
     - **Screen & System Audio Recording**
     - **Accessibility**

3. **Remove the old KikiSnap entry and add the new one**

<p align="center">
  <img src="images/macos_permission_readd_step1.png" width="520" alt="Select existing KikiSnap, click minus to remove, then click plus to re-add">
</p>

   - **① Select KikiSnap**: Click the existing **KikiSnap** entry in the list (even if the toggle already appears ON).
   - **② Click `−` to remove**: Click the **`−` (minus) button** below the list to delete the old version's permission.
   - **③ Click `＋` to add**: Click the **`＋` (plus) button** to open the file picker.

<p align="center">
  <img src="images/macos_permission_readd_step2.png" width="680" alt="Select the new KikiSnap inside the Applications folder and click Open">
</p>

   - **④ Select the new KikiSnap**: Navigate to the **Applications** folder and select the newly replaced **KikiSnap** app (*make sure to pick the one inside Applications, not inside the mounted DMG*).
   - **⑤ Click Open**: Click **Open** at the bottom right and verify that the toggle is enabled (**ON**).

4. **Repeat for the other permission and restart KikiSnap**
   - Complete steps **①–⑤** for both **Screen & System Audio Recording** and **Accessibility**, then completely quit and relaunch KikiSnap.

<details>
<summary>If macOS shows a security warning or says “KikiSnap is damaged and can’t be opened”</summary>

The macOS version of KikiSnap is currently distributed without Apple notarization. If macOS blocks the app on launch:

1. Close the warning dialog.
2. Open **System Settings** > **Privacy & Security**, scroll down, and click **Open Anyway**.
3. If macOS still reports that the app is damaged and cannot be opened, run the following command in Terminal to clear the quarantine attribute:
   ```bash
   xattr -cr /Applications/KikiSnap.app
   ```

</details>

---

## アプリの主な特長 / Key Features

- **マウスで簡単範囲指定**: 実行時にマウスドラッグでキャプチャしたい範囲を視覚的に選択できます。
  - **Easy Mouse Selection**: Visually select the capture area by dragging with your mouse at runtime.

- **高画質・Retina対応**: ディスプレイ解像度を活かした鮮明なキャプチャとPDF化に対応しています。
  - **High-DPI / Retina Support**: Captures crisp screenshots and preserves native quality when exporting to PDF.

- **賢い制御機能**: 対象が最前面にない場合の警告・一時停止機能や、末尾到達時の自動終了機能を搭載しています。
  - **Smart Control Features**: Includes warning/pause functionality when the target is not in the foreground, and automatic termination when reaching the end.

- **カンタンPDF変換・結合・圧縮**: 取得したスクリーンショット群のPDF化に加え、PDFの結合や圧縮にも対応しています。
  - **Easy PDF Conversion, Merge & Compression**: Convert captured screenshots into a single PDF, merge multiple PDFs, and compress PDF file sizes.

---

## ⚠️ 免責事項（重要） / Disclaimer (Important)

**本ツールは私的利用の範囲内で、かつ対象アプリケーションやサービスの利用規約に違反しない用途でのみ使用してください。**

**This tool should only be used within the scope of private use and in a manner that does not violate the terms of service of the target application or service.**

- 本ソフトウェアの利用により生じた、いかなる直接的・間接的な損害（アカウント停止・凍結、法的措置、データ損失、金銭的損害、信用毀損等を含むがこれに限らない）について、開発者は一切の責任を負いません。
- 各プラットフォームの利用規約や関連法令（著作権法等）を遵守する義務があり、本ソフトウェアを利用する上での全ての法的責任はユーザー自身に帰属します。
- 本ツールの使用により、利用しているサービスからアカウント停止や法的措置を受けた場合でも、開発者は一切関与せず、責任を負いません。
- 自動化ツールの使用を明示的に禁止しているサービスでの利用は、規約違反となる可能性が高いため、必ず事前に各サービスの利用規約を確認してください。
- 本ツールを使用した時点で、上記の免責事項に同意したものとみなします。

---

- The developer assumes no responsibility whatsoever for any direct or indirect damages (including but not limited to account suspension/termination, legal action, data loss, financial damages, reputational harm, etc.) arising from the use of this software.
- You have an obligation to comply with the terms of use of each platform and related laws (Copyright Act, etc.), and all legal responsibility for using this software belongs to the user.
- Even if you receive account suspension or legal action from the service you are using as a result of using this tool, the developer will not be involved in any way and assumes no responsibility.
- Use in services that explicitly prohibit the use of automation tools is highly likely to violate the terms of service, so be sure to check the terms of service of each service in advance.
- By using this software, you are deemed to have agreed to all of the above terms of use and disclaimers.
