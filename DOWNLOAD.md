# ダウンロードと照合

[GitHub Releases](https://github.com/mezon-web/DiskUsageMapR-Releases/releases/latest) から、同じ版の以下2ファイルをダウンロードしてください。

- `DiskUsageMapR-v0.3.14.zip`
- `DiskUsageMapR-v0.3.14.zip.sha256.txt`

PowerShellでZIPのSHA-256を計算します。

```powershell
Get-FileHash -LiteralPath .\DiskUsageMapR-v0.3.14.zip -Algorithm SHA256
Get-Content -LiteralPath .\DiskUsageMapR-v0.3.14.zip.sha256.txt
```

両方の64桁の値が一致することを確認してください。大文字・小文字の違いは問題ありません。ZIPを展開し、`DiskUsageMapR-v0.3.14` フォルダ内の `DiskUsageMapR.exe` を起動します。同梱する使い方は `使い方.html` の1つです。[使い方HTMLを単体で保存](https://github.com/mezon-web/DiskUsageMapR-Releases/raw/refs/heads/main/manual.html)することもできます。

必要環境はWindows 11 x64と.NET 10 **Desktop** Runtime x64です。ランタイムは同梱していません。Microsoftの [公式ページ](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) から入手できます。

空き領域の表示・容量基準・表示方式・ダブルクリック操作などの設定を、`DiskUsageMapR.exe` と同じフォルダーの `UserData\DiskUsageMapR.settings.json` に保存します。

v0.3.10以降の設定を引き継ぐには、アプリを終了し、`UserData` フォルダーごと新しいEXEの隣へコピーしてください。v0.3.9以前の設定は旧保存先に残り、自動移行されません。

GitHubの「Source code」リンクは公開資料のアーカイブです。アプリのダウンロードには上記の `DiskUsageMapR-v0.3.14.zip` を選んでください。
