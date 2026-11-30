# GitHub Changelog

取得元: <https://github.blog/changelog/feed/>

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

チェックポイント以降の GitHub Changelog は **2 件** です。いずれも前回の収集区切り `2026-11-27 02:00:19 UTC` 以前で、その後の新着は **0 件**です。以下は累積の記録で、期限が近づいたことと新しい告知を区別します。

## Copilot code review billing will default to the organization

- 公開日 (UTC): `2026-11-25 22:18:03`
- リンク: <https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization>

Copilot Business / Enterprise の組織・enterprise で、ライセンスを持つメンバーの code review の課金先が未設定なら、**2026 年 12 月 30 日から repository 所有組織の課金へ変わります**。
現状のメンバーの entitlement を使い続けるには、期日前に policy の **Member** を明示選択します。すでに Member / Organization を選んでいる場合は維持され、ライセンスのないメンバー向けの別設定も変わりません。
AI Credits の paid usage が無効、billing lock がある、または課金可能な customer がないアカウントは Member に設定されます。
組織課金は AI Credits の paid usage が必要で、組織の支出が増える可能性があります。enterprise が設定を管理している場合は enterprise owner が選択します。
[公式設定手順](https://docs.github.com/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)で未設定と明示選択の違いを確認してください。

## More predictable notifications on GitHub.com

- 公開日 (UTC): `2026-11-24 16:40:59`
- リンク: <https://github.blog/changelog/2026-11-24-more-predictable-notifications-on-github-com>

GitHub.com の通知は **2026 年 12 月 1 日から約 1 週間**かけて移行します。必須操作はなく、GitHub Enterprise Server は対象外ですが、段階展開中はユーザーごとに挙動が異なります。
手動 unsubscribe 後のコメント・review・thread 状態変更・merge queue 活動では再購読しなくなり、mention・assign・review request は引き続き再購読の契機になります。
team mention による今後の通知は現在の membership と mention に従います。team を離脱したり mention が消えたりすればその理由での通知は止まり、加入した場合は既存 mention のある thread の今後の通知を受けます。他の購読理由は独立して維持されます。
Subscriptions ページは手動で追加した購読だけを表示します。コメント・mention などに由来する通知の管理と一括解除は inbox で行います。
通知理由は最新活動ではなく優先順位で決まり、通常は mention、team mention、assign、review requested などの順、Issue は assign が最優先です。メールヘッダーは適用するすべての理由を含むため、理由に依存するフィルターや自動処理を確認してください。
watch 設定・custom thread subscription・配信済み通知は維持されます。security advisory の team mention 表示の変更は通知分類の改善で、製品のセキュリティ修正告知ではありません。
