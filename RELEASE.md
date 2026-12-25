# DiskUsageMapR v0.3.14

計測中に表示方式を続けて切り替えると、最後に選んだ方式を優先して表示します。ファイル数が多いフォルダーでも、サンバーストやアイシクルの初回表示、ヒートマップへの切り替えが速くなりました。

フォルダーの移動中に、移動前の項目を誤って操作できる問題を修正しました。移動先の図と一覧が表示されてから項目を選べます。サイズ基準の切り替えでは、図と一覧、選択した項目の容量がそろって更新されます。

[変更内容の一覧](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.14/CHANGELOG.md)

**[本体をダウンロード](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.14/DiskUsageMapR-v0.3.14.zip)**　｜　v0.3.14・Windows 11 x64・ZIP・約795 KB

[照合方法](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.14/DOWNLOAD.md)　｜　[製品紹介](https://github.com/mezon-web/DiskUsageMapR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.14/DiskUsageMapR-v0.3.14.zip.sha256.txt)

## 設定の引き継ぎ

v0.3.10から、表示方式・容量基準・ダブルクリック操作などの設定を起動用EXEの隣の`UserData\DiskUsageMapR.settings.json`に保存します。

- **v0.3.9以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。
- **v0.3.10以降の設定を引き継ぐ場合**　アプリを終了し、`UserData` をフォルダーごと新しいEXEの隣にコピーしてください。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。ランタイムは同梱していません。

`DiskUsageMapR-v0.3.14.zip` を書き込み可能な新しいフォルダーにすべて展開し、`DiskUsageMapR.exe` を起動してください。`使い方.html` はEXEと同じ場所に置いてください。

GitHubが自動生成する「Source code (zip)」「Source code (tar.gz)」は公開資料のアーカイブです。アプリ本体は `DiskUsageMapR-v0.3.14.zip` を選んでください。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
