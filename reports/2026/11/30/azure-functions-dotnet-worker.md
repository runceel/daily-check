# Azure/azure-functions-dotnet-worker

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                       | 件数 |
| -------------------------- | ---- |
| マージ済み PR              | 3 |
| クローズ (未マージ) PR     | 2 |
| 新規 PR (オープン中)       | 8 |
| 新規 Issue                 | 0 |
| クローズ Issue             | 2 |

## ⚠ 重要な変更（要確認）

自動判定では重要度の高い変更（破壊的変更 / セキュリティ / 非推奨 / GA）は検出されませんでした。下の一覧も念のため確認してください。

## 主要な変更点

- **前回区切り後の新規 open** [Azure/azure-functions-dotnet-worker#3554](https://github.com/Azure/azure-functions-dotnet-worker/pull/3554) は Configuration sample に `HostBuilderContext` のある `ConfigureAppConfiguration` / `ConfigureServices` overload を追加する案です。環境名と `context.Configuration` を使う方法を示し、in-process の `GetContext()` に代わる設定経路を説明します。
- 変更対象は sample の Program と README の 2 ファイルで、worker の公開 API 追加ではありません。作者の sample build は .NET 9 SDK、Functions host の runtime 実行は未検証と明記されており、設定の実動作を独立再現したとはしません。
- **既出の merged / 公開 release** #3546 は WebJobs Storage 5.3.10 への更新、#3545 は WebJobs SignalR 2.3.0 への更新です。[Storage 6.8.3](https://github.com/Azure/azure-functions-dotnet-worker/releases/tag/storage-extension-6.8.3) と [SignalR 2.3.0](https://github.com/Azure/azure-functions-dotnet-worker/releases/tag/signalr-extension-2.3.0) の GitHub Release は 11 月 26 日公開で、今回の週末新着ではありません。NuGet 採用版は別途確認します。
- **新規 open** #3553 は F# / VB sample、#3552 は CI dependency-review-action 5.0.1 への更新です。**既出の open** #3551 は純粋なメモリ処理の MSBuild task の in-process 対応、#3548 は middleware binding sample、#3549 / #3550 は release 後の notes 整理です。全 task の並列化や新しい製品 release と混同しません。
- #3429 の ServiceBusOutput byte 配列案と #2777 の local.settings.json 警告案は未マージ closed。累積統計は checkpoint 以降で、前回区切り後の merged / 新公開 release は確認されませんでした。

## 変化のあった PR / Issue

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #3546 | Update Storage extensions to WebJobs Storage 5.3.10 | merged | fabiocav | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3546> |
| PR | #3543 | build(deps): bump dotnet-sdk from 10.0.403 to 10.0.404 | merged | dependabot[bot] | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3543> |
| PR | #3545 | Update isolated SignalR extension to WebJobs 2.3.0 | merged | Y-Sindo | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3545> |
| PR | #3429 | Fix ServiceBusOutput byte[] support | closed | Copilot | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3429> |
| PR | #2777 | Print warning when AddJsonFile is called with "local.settings.json" | closed | BogdanYarotsky | <https://github.com/Azure/azure-functions-dotnet-worker/pull/2777> |
| PR | #3548 | Add middleware binding sample | open | MaxonT | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3548> |
| PR | #3554 | [Samples] Show ConfigureAppConfiguration and IConfiguration in ConfigureServices in the Configuration sample | open | MaxonT | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3554> |
| PR | #3553 | Add F# and Visual Basic isolated worker samples | open | MaxonT | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3553> |
| PR | #3552 | build(deps): bump actions/dependency-review-action from 5.0.0 to 5.0.1 in the github-actions group | open | dependabot[bot] | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3552> |
| PR | #3551 | Mark pure in-memory Azure.Functions.Sdk tasks as MSBuildMultiThreadableTask | open | JanProvaznik | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3551> |
| PR | #3550 | Reset SignalRService release notes after 2.3.0 release | open | fabiocav | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3550> |
| PR | #3549 | Reset Storage extension release notes post storage-extension-6.8.3 release | open | fabiocav | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3549> |
| PR | #3547 | Add update-webjobs-extension Copilot skill | open | fabiocav | <https://github.com/Azure/azure-functions-dotnet-worker/pull/3547> |
| Issue | #3516 | Update and release worker Storage extensions for WebJobs Storage 5.3.10 | closed | fabiocav | <https://github.com/Azure/azure-functions-dotnet-worker/issues/3516> |
| Issue | #613 | Print warning when AddJsonFile is called with "local.settings.json" | closed | anthonychu | <https://github.com/Azure/azure-functions-dotnet-worker/issues/613> |
