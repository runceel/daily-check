# dotnet/extensions

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                       | 件数 |
| -------------------------- | ---- |
| マージ済み PR              | 2 |
| クローズ (未マージ) PR     | 1 |
| 新規 PR (オープン中)       | 4 |
| 新規 Issue                 | 7 |
| クローズ Issue             | 2 |

## ⚠ 重要な変更（要確認）

- **既存の非推奨化提案の更新** [dotnet/extensions#6594](https://github.com/dotnet/extensions/issues/6594) — default HybridCache で効果のない `HybridCacheOptions.DisableCompression` を warning / autocomplete 非表示にする API 提案です。Issue の close は `2026-10-27` で今回期間外、今回は本文更新を収集しました。`HybridCacheEntryFlags.DisableCompression` の保持と、warnings-as-errors への影響を確認する事項ですが、今回実装・公開版の採用は確認していません。

## 主要な変更点

- **前回区切り後の新規 Issue は 2 件**: [dotnet/extensions#7988](https://github.com/dotnet/extensions/issues/7988) は in-process document provider で構造要素 metadata・list・link 等を標準 model に表現できず AdditionalProperties に退避する API feedback、[dotnet/extensions#7987](https://github.com/dotnet/extensions/issues/7987) は UpDownCounter の code-generation attribute 不在への質問です。どちらも open で、新しい標準 API の提供ではありません。
- **前回区切り後の新規 PR / merge / close はなし**。既存 #6594 の本文更新を含む checkpoint 以降の累積です。Issue の updatedAt と closedAt を区別し、今回 compression が廃止されたとは扱いません。
- **既出 merged** [dotnet/extensions#7062](https://github.com/dotnet/extensions/pull/7062) は multi-TFM / package pruning による target import 順の変化で logging generator が二重実行される CS0757 を修正します。Telemetry の analyzer 除去 target に固有名を付け、Logging.Abstractions 側との上書きを避けます。
- **既出 merged** [dotnet/extensions#7810](https://github.com/dotnet/extensions/pull/7810) は category ごとの bounded reservoir と重み付き `sampling.count` を使う Bottom-K log sampling を追加します。options / reload / flushing と retain-all policy を含み、後続の background flush と単一 reservoir の Issue は open です。
- **既出 open** [dotnet/extensions#7986](https://github.com/dotnet/extensions/pull/7986) は OpenAIChatClient の `TextContent` tool result を内部 JSON wrapper ではなく text として送る案です。text のみの list は content parts、画像や混在 content は従来 serialization を維持します。#7985 は報告で、公開版の修正ではありません。
- #7984 の streaming FinishReason、#7983 の Markdown task list、#7980 の FakeTimeProvider UTC 正規化も open。#7969 は未マージ closed で、CS0757 の採用済み修正は上記 #7062 と区別します。

## 変化のあった PR / Issue

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #7062 | Fix CS0757 error when multi-targeting with Microsoft.Extensions.Telemetry.Abstractions | merged | Copilot | <https://github.com/dotnet/extensions/pull/7062> |
| PR | #7810 | Add Bottom-K sampling | merged | amadeuszl | <https://github.com/dotnet/extensions/pull/7810> |
| PR | #7969 | Fix duplicate logging generators causing CS0757 in net10.0 web projects | closed | caigen | <https://github.com/dotnet/extensions/pull/7969> |
| PR | #7986 | Send text tool results as text in OpenAIChatClient | open | shrutimane2409 | <https://github.com/dotnet/extensions/pull/7986> |
| PR | #7984 | Preserve null FinishReason in OpenAI streaming updates | open | jhrabchak | <https://github.com/dotnet/extensions/pull/7984> |
| PR | #7983 | Support task lists in MarkdownReader | open | Laurianti | <https://github.com/dotnet/extensions/pull/7983> |
| PR | #7980 | Normalize FakeTimeProvider timestamps to UTC | open | lqkhanh295 | <https://github.com/dotnet/extensions/pull/7980> |
| Issue | #7988 | [API Feedback]: Gaps found writing an in-process Office provider for DocumentExtractionClient | open | PrzemyslawKlys | <https://github.com/dotnet/extensions/issues/7988> |
| Issue | #7987 | Lack of UpDownCounterAttribute in Microsoft.Extensions.Telemetry.Abstractions | open | JarkoDubbeldam | <https://github.com/dotnet/extensions/issues/7987> |
| Issue | #7985 | OpenAIChatClient sends AIContent tool results to the model as serialized JSON instead of text | open | FICTURE7 | <https://github.com/dotnet/extensions/issues/7985> |
| Issue | #7982 | MarkdownReader throws NotSupportedException on task lists (- [ ]) | open | Laurianti | <https://github.com/dotnet/extensions/issues/7982> |
| Issue | #7979 | FakeTimeProvider keeps a non-UTC offset in GetUtcNow() | open | EamonHetherton | <https://github.com/dotnet/extensions/issues/7979> |
| Issue | #7978 | Background flushing for Bottom-K sampling | open | amadeuszl | <https://github.com/dotnet/extensions/issues/7978> |
| Issue | #7977 | Bottom-K single reservoir | open | amadeuszl | <https://github.com/dotnet/extensions/issues/7977> |
| Issue | #7061 | Compilation error when using Microsoft.Extensions.Telemetry.Abstractions with multiple TFMs | closed | evgenyfedorov2 | <https://github.com/dotnet/extensions/issues/7061> |
| Issue | #7945 | CS0757 in a net10.0 web project when Microsoft.Extensions.Logging.Abstractions 11.0.0 and Microsoft.Extensions.Telemetry.Abstractions are both referenced | closed | JonathanSchmidt | <https://github.com/dotnet/extensions/issues/7945> |
