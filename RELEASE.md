# DiskUsageMapR v0.3.13

末尾に全角スペースがあるフォルダーを指定したとき、名前のよく似た別のフォルダーを計測してしまう問題を修正しました。中止とエラーが重なったときや、中止を確認できなかったときは、取得済みの結果を参照専用で表示します。

次に計測する場所を入力したまま、今の結果からファイルを操作できるようになりました。完全削除の完了を確認できない場合は、一覧を残して再スキャンを案内します。容量の基準を切り替えている間に選んだ「小項目」の内訳も修正しました。

[変更内容の一覧](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.13/CHANGELOG.md)

**[本体をダウンロード](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.13/DiskUsageMapR-v0.3.13.zip)**　｜　v0.3.13・Windows 11 x64・ZIP・約788 KB

[照合方法](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.13/DOWNLOAD.md)　｜　[製品紹介](https://github.com/mezon-web/DiskUsageMapR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.13/DiskUsageMapR-v0.3.13.zip.sha256.txt)

## 設定の引き継ぎ

v0.3.10から、表示方式・容量基準・ダブルクリック操作などの設定を起動用EXEの隣の`UserData\DiskUsageMapR.settings.json`に保存します。

- **v0.3.9以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。
- **v0.3.10以降の設定を引き継ぐ場合**　アプリを終了し、`UserData` をフォルダーごと新しいEXEの隣にコピーしてください。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。ランタイムは同梱していません。

`DiskUsageMapR-v0.3.13.zip` を書き込み可能な新しいフォルダーにすべて展開し、`DiskUsageMapR.exe` を起動してください。`使い方.html` はEXEと同じ場所に置いてください。

GitHubが自動生成する「Source code (zip)」「Source code (tar.gz)」は公開資料のアーカイブです。アプリ本体は `DiskUsageMapR-v0.3.13.zip` を選んでください。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
