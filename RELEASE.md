# DiskUsageMapR v0.3.12

スキャンに失敗した場合は、前の結果から削除できないようにしました。対象を確認して再スキャンしてください。ファイルのサイズが同じでも、スキャン時から更新日時が変わっていれば削除を中止します。

計測中にサイズ基準を切り替えると、図・一覧・選択中の容量が一緒に更新されます。共有フォルダーのハードリンク集計や、管理者スキャンの起動に失敗したときの再試行も修正しました。

[変更内容の一覧](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.12/CHANGELOG.md)

**[本体をダウンロード](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.12/DiskUsageMapR-v0.3.12.zip)**　｜　v0.3.12・Windows 11 x64・ZIP・約786 KB

[照合方法](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.12/DOWNLOAD.md)　｜　[製品紹介](https://github.com/mezon-web/DiskUsageMapR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.12/DiskUsageMapR-v0.3.12.zip.sha256.txt)

## 設定の引き継ぎ

v0.3.10から、表示方式・容量基準・ダブルクリック操作などの設定を起動用EXEの隣の`UserData\DiskUsageMapR.settings.json`に保存します。

- **v0.3.9以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。
- **v0.3.10以降の設定を引き継ぐ場合**　アプリを終了し、`UserData` をフォルダーごと新しいEXEの隣にコピーしてください。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。ランタイムは同梱していません。

`DiskUsageMapR-v0.3.12.zip` を書き込み可能な新しいフォルダーにすべて展開し、`DiskUsageMapR.exe` を起動してください。`使い方.html` はEXEと同じ場所に置いてください。

GitHubが自動生成する「Source code (zip)」「Source code (tar.gz)」は公開資料のアーカイブです。アプリ本体は `DiskUsageMapR-v0.3.12.zip` を選んでください。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
