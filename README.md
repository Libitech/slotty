<!-- markdownlint-disable MD033 MD045 MD013 -->
<p align="center">
  <img src="assets/back.png" width="100%" alt="Slotty">
</p>

<p align="center">
  <img src="assets/icon.png" width="128" alt="Slotty アプリアイコン">
</p>

<h1 align="center">Slotty</h1>

<p align="center">
  <strong>時間枠（スロット）にタスクをセットして集中する、シンプルなTodo＆タイマーアプリ</strong>
</p>

<p align="center">
  <a href="https://github.com/Libitech/slotty/releases/latest">
    <img src="https://img.shields.io/github/v/release/Libitech/slotty?color=blue&label=release" alt="Release" />
  </a>
  <img src="https://img.shields.io/badge/platform-macOS-lightgrey" alt="Platform" />
  <img src="https://img.shields.io/badge/Apple-Notarized-success" alt="Apple Notarized" />
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=flutter,dart,apple" alt="Skills" />
  </a>
</p>

---

## 概要

**Slotty** は、30分などの時間枠（スロット）単位で断続的に進めるルーティンワーク（同じタスクを時間を空けて何度も繰り返す作業）を管理するためのデスクトップアプリです。

「次」という専用の概念を持たず、常に**「今このスロットでやるタスク」**を明確に見せることをコアバリューとして設計されています。

## 特徴

- **「今」やるタスクに集中**: 事前にセットしたタスク群を対象にセッションを開始。タスク間の複雑な優先度や順序に悩まされることなく集中に入れます。
- **直感的なワンタップ操作**: タスク行をクリックするだけで「セット / アンセット」を切り替え。セットされたタスクは自動的に上部にグルーピング。
- **24色のカラーパレット**: タスク追加時に、Google カレンダーと同じ24色から選択可能。登録済みのタスクも、長押し（マウスは右クリック）でいつでも色を変更できます。
- **ショートカットでタスク追加**: `Cmd + N`（Windows は `Ctrl + N`）でタスク追加ダイアログを開けます。
- **クイック時間調整**: ツールバーの鉛筆アイコンから、作業時間（分・秒）をその場で自由に編集可能。
- **macOS らしいツールバー**: 検索・時間の編集・タスクの追加・削除を、macOS 標準のツールバーから操作できます。
- **タスク検索**: ツールバーの虫眼鏡から検索欄を開き、タスク名で絞り込めます（Esc で閉じる）。
- **ドラッグで並べ替え**: デスクトップ版では、タスクをマウスでドラッグして順番を入れ替えられます。
- **1回で完了するタスク**: 追加時に「1回で完了」にチェックすると、セッションを最後まで終えたときに一覧から自動で消えます。
- **ローカル自動保存**: タスク一覧や変更した時間はローカルストレージへ自動保存され、アプリ再起動後も状態を維持。
- **セッション完了通知**: カウントダウン終了時にアラーム音でお知らせ。完了と同時にアクティブタスクが自動でアンセットされ、次回のスロットへスムーズに移行。
- **デスクトップウィジェット**: デスクトップや通知センターで、セット中のタスクとセッションの状態を確認。クリックするとアプリが開きます。

## インストール（macOS）

1. [最新の Releases ページ](https://github.com/Libitech/slotty/releases/latest) から `slotty-macos.dmg` をダウンロードします。
2. ダウンロードした `.dmg` ファイルをダブルクリックして開きます。
3. `Slotty` アイコンを `Applications`（アプリケーション）フォルダへドラッグ＆ドロップします。
4. 通常通りダブルクリックして起動します。

> **Note**: 本アプリは Apple による公証（Notarization）を受けています。初回起動時に「インターネットからダウンロードされたアプリケーションです」という確認が出た場合は「開く」をクリックしてください。

## ライセンス

Slotty は無料でお使いいただけます。再配布や改変はできません。詳しくは [LICENSE](LICENSE) をご覧ください。
