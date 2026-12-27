# こだま板（仮）2.0.1

## 変更点

- CloudflareとRailwayの両方から、署名付きのノード名簿を独立に取得・統合します。どちらかの親に接続できない場合も、もう一方や既知のノードから接続先を探せます。
- 親サーバーの役割をノード名簿の提供・公開ノードの登録と撤回に絞りました。既存の署名付きプロフィールと投稿は引き続き読み取れます。
- 保管ノードからも、署名付きのノード紹介情報を取得できます。

## 更新・起動

すでに使っている場合は、設定・投稿・署名鍵を含むデータフォルダーを残したまま更新してください。Androidは既存アプリを削除せず上書きしてください。

| OS | 配布ファイル | 起動 |
|---|---|---|
| Windows 10/11 x64 | `Kodamaita-2.0.1-win-x64.zip` | .NET 10.0.15以降のWindows x64 Runtimeを入れ、展開して `Kodamaita.exe` を開く。 |
| Android 6以降 ARM64 | `Kodamaita-2.0.1-android-arm64.apk` | APKを開いてインストール・更新。必要に応じて、この提供元からのインストールを許可する。 |
| macOS Appleシリコン | `Kodamaita-2.0.1-osx-arm64.zip` | 対応する.NET 10.0.15以降のRuntimeを入れ、展開先で `dotnet Kodamaita.Desktop.dll`。 |
| macOS Intel | `Kodamaita-2.0.1-osx-x64.zip` | 同上。 |
| Linux x64 | `Kodamaita-2.0.1-linux-x64.zip` | .NET 10.0.15以降のRuntime、X11（WaylandではXWayland）、Fontconfig、デスクトップ用フォントを入れ、展開先で `sh start-kodamaita.sh`。 |
| Linux ARM64 | `Kodamaita-2.0.1-linux-arm64.zip` | 同上。 |

デスクトップ版はアプリの隣の `kodamaita-data` に設定と投稿を保存します。このフォルダーを移動・削除しないでください。

配布物のSHA-256は `SHA256SUMS.txt` で確認できます。
