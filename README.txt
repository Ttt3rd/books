Bookmark Atlas v2 セットアップ

GitHub Pages:
- この index.html を https://ttt3rd.github.io/books/ のリポジトリ直下に配置してください。
- メインHTMLのファイル名は必ず index.html です。

Chrome拡張機能:
1. ZIPを展開します。
2. Chromeで chrome://extensions/ を開きます。
3. デベロッパーモードをONにします。
4. 「パッケージ化されていない拡張機能を読み込む」を選び、chrome-extension フォルダーを指定します。
5. 以前のBookmark Atlas Connectorを読み込んでいる場合は、このフォルダーを再読み込みするか、古い拡張機能を削除して新しいものを読み込んでください。
6. https://ttt3rd.github.io/books/ を再読み込みします。

v2の変更:
- 選択中フォルダー内だけを検索します（配下のサブフォルダーも含みます）。
- 検索結果に保存先フォルダー階層を表示します。
- ブックマークバー内の項目は保存先を表示しません。
- ブックマーク右端の三点メニューから削除できます。
- 削除時は確認画面を表示し、確認後にChrome本体から削除します。
- URLブックマークのみ削除可能。フォルダー自体は削除しません。
- HTMLファイルから読み込んだ項目はChrome IDを持たないため削除できません。

安全・プライバシー:
- 拡張機能は https://ttt3rd.github.io/books/ 配下でのみ動作します。
- Chromeの bookmarks 権限を使用します。
- ブックマークの取得・削除はChromeと拡張機能内で処理し、外部サーバーへ送信しません。
- 削除はChrome側にも反映されます。実行前に確認画面が表示されます。
