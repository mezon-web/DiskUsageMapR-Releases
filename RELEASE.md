# DiskUsageMapR v0.3.10

ディスクの空き領域の表示やダブルクリック時の動作など、容量マップの設定の保存先を変更しました。

**[本体をダウンロード](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.10/DiskUsageMapR-v0.3.10.zip)**　｜　v0.3.10・Windows 11 x64・ZIP・約782 KB

[照合方法](https://github.com/mezon-web/DiskUsageMapR-Releases/blob/v0.3.10/DOWNLOAD.md)　｜　[製品紹介](https://github.com/mezon-web/DiskUsageMapR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/download/v0.3.10/DiskUsageMapR-v0.3.10.zip.sha256.txt)

## 保存先の変更と引き継ぎ

v0.3.10から、表示方式・容量基準・ダブルクリック操作などの設定を起動用EXEの隣の`UserData\DiskUsageMapR.settings.json`に保存します。

- **v0.3.9以前からの更新**　旧保存先のデータはそのまま残ります。自動移行は行わず、初期状態で起動します。
- **v0.3.10から次の版への更新**　アプリを終了し、`UserData` をフォルダーごと新しいEXEの隣にコピーしてください。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。ランタイムは同梱していません。

`DiskUsageMapR-v0.3.10.zip` を書き込み可能な新しいフォルダーにすべて展開し、`DiskUsageMapR.exe` を起動してください。`使い方.html` はEXEと同じ場所に置いてください。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
