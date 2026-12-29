> [!IMPORTANT]
> このリポジトリは [samples-dotnet](https://github.com/kiyo7447/samples-dotnet/tree/main/core) に統合しました。今後の更新は統合先で行います。

# .NET Core のサンプル集

.NET Core 3.1と.NET 5で、Webアプリ、gRPC、メッセージング、ログ出力などを試したサンプル集です。

## 構成

| フォルダ | 内容 |
|---|---|
| [`ASPNETCoreAction`](./ASPNETCoreAction) | ASP.NET Coreの基本 |
| `CloudNative` | RabbitMQの送受信、Amazon S3 |
| `DatabaseSample` | Entity Framework Coreによるデータベース操作 |
| `GrpcSamples` | gRPCのサービスとクライアント |
| `LogSamples` | NLog、Serilog、log4netによるログ出力 |
| [`Microservices`](./Microservices) | マイクロサービス（`RetailService`） |
| `MySQLWebApp` | MySQLを使うWebアプリ |
| `WindowsServiceSample` | Windowsサービス |

## 環境

- .NET Core 3.1 / .NET 5

## 開き方

`dotNetCore.sln` をVisual Studioで開きます。データベースなどの接続情報は、自分の環境に合わせて変更してください。
