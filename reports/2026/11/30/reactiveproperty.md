# runceel/ReactiveProperty

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

## 統計サマリー

| 区分                       | 件数 |
| -------------------------- | ---- |
| マージ済み PR              | 1 |
| クローズ (未マージ) PR     | 0 |
| 新規 PR (オープン中)       | 0 |
| 新規 Issue                 | 0 |
| クローズ Issue             | 1 |

## ⚠ 重要な変更（要確認）

自動判定では重要度の高い変更（破壊的変更 / セキュリティ / 非推奨 / GA）は検出されませんでした。下の一覧も念のため確認してください。

## 主要な変更点

- **前回区切り後に #576 が merged、#569 が closed** になりました。[runceel/ReactiveProperty#569 の判断](https://github.com/runceel/ReactiveProperty/issues/569#issuecomment-7214026321)（11 月 27 日 08:52 UTC）は、初回に同期的に adapter を作り、その後は型付き compiled path、非互換引数は DynamicInvoke fallback とする現行実装を維持すると説明しています。
- always-DynamicInvoke は cold subscription が速くても warm notification が約 108〜141 ns、現行は約 12.5〜12.8 ns と報告されています。background compilation は worker 側の約 19 KB の割り当てと scheduling / failure-handling を増やすため採用しません。これは Windows ARM64 の .NET 10 / 11 の microbenchmark に基づく maintainer の判断で、アプリ全体の性能保証ではありません。
- **新着 merged** [runceel/ReactiveProperty#576](https://github.com/runceel/ReactiveProperty/pull/576)（11 月 27 日 05:50 UTC）は `Delegate.DynamicInvoke(object[])` の MethodInfo を cache して getter / setter fallback の `Expression.Call` に渡します。trimming の IL2026 を避け、従来 fallback を維持する変更です。
- #576 の作者は構築時割り当て約 8〜10% 減を報告する一方、時間の明確な改善はなく、既存 IL2070 / IL2075 警告も残るとしています。初回コスト解消・warm call 高速化をこの PR の効果とは扱いません。#576 単体は #569 を閉じず、後の maintainer 判断による close と区別します。

## 変化のあった PR / Issue

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| PR | #576 | [Performance] Cache DynamicInvoke method metadata | merged | runceel | <https://github.com/runceel/ReactiveProperty/pull/576> |
| Issue | #569 | [Performance] Optimize property-path access, validation, and collection notifications | closed | runceel | <https://github.com/runceel/ReactiveProperty/issues/569> |
