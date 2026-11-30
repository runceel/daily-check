# github/copilot-sdk *(詳細モード)*

対象期間: 2026-11-24 00:20:24 〜 2026-11-30 00:22:25 (UTC)

今回の API は旧 `github/copilot-sdk` から canonical **`microsoft/copilot-sdk`** を返し、`private: false` を確認しました。旧名の Search は失敗したため、検証済みの転送先から同じ UTC 区切りまで手動補完しています。スクリプトは変更していません。
11 月 27 日夕方の一時非公開という情報はユーザー提供の過去の文脈で、今回の SDK は取得可能でした。いつ公開状態が変わったか、非公開の原因・影響・公式発表は推測しません。

## 統計サマリー

| 区分                    | 件数 |
| ----------------------- | ---- |
| マージ済み PR           | 0 |
| オープン中の新規 PR     | 0 |
| クローズ (未マージ) PR  | 0 |
| 新規 Issue              | 8 |
| クローズ Issue          | 4 |
| 主要コントリビューター  | — |

## ⚠ 重要な変更（要確認）

PR / Issue の自動判定には重要項目がありませんでしたが、別途取得した **公開 Release** に以下の互換性・承認・信頼境界の変更があります。release notes に基づく説明で、個々の修正を本レポートで独立再現したわけではありません。

- **承認の範囲（stable v2.0.4）**: built-in permission kind と同名の MCP server（shell / memory 等）への session / location 承認が built-in 側にも及ぶ問題を修正し、その server の tool のみに限定します。権限 host は resume 後を含む承認の対応を確認してください。
- **信頼境界（stable v2.0.4 と preview.0）**: sandbox 下の既存 Copilot / Claude repository 設定の read-only 保護、skill Git discovery の terminal prompt 抑止・security setting、Unix SDK host を child input pipe の終了で停止させない修正を含みます。適用 OS・設定と runtime の採用版を確認し、今回の一時非公開の原因に結び付けません。
- **互換性（stable v2.0.4）**: Entra callback は ID token を返さず opaque accountId / tenantId を返す契約、account inventory は accountId 選択へ統一、Rust の exhaustive managed-policy struct / pattern は新 field への対応が必要です。独自 host・生成型利用者は upgrade diff を確認します。
- **streaming の既定（stable v2.0.4）**: Fusion の staged phases は provisional delta を既定で SDK へ stream せず、`HYDRAFUSION_STAGED_STREAMING` で opt-in。Fusion Single は継続します。段階の暫定出力に依存する host は確認が必要です。
- **未解決の互換性**: [公式 MAF guide](https://github.com/microsoft/copilot-sdk/blob/main/docs/integrations/microsoft-agent-framework.md) は .NET / Python の旧 adapter と SDK V2 を併用しないよう明記します。[microsoft/copilot-sdk#2937](https://github.com/microsoft/copilot-sdk/issues/2937) は対応計画・時期の新規質問で、adapter の提供告知ではありません。

## このリポジトリの要点

前回区切り後に stable **v2.0.4** と **v2.0.5-preview.0 / .1 / .2** の GitHub Release を確認しました。preview.0 は Python tool の重複実行修正、preview.1 は MCP 設定更新・policy route / refresh・shutdown / loopback 改善、preview.2 は SDK-facing changes なしと明記します。
PR は累積 0 件、一意 Issue 10 件（新規 8、close 4、両方に含まれる 2）です。今回の新規は MAF V2 adapter の質問 #2937 と shell-first persistence の報告 #2938、既存 #2926 は completed close です。
#2935 の MCP descriptor と #2936 の Ask 経路の modifiedArgs は引き続き open。今回 release の修正がこれらも解決したとは扱いません。
前回 11 月 27 日の SDK 既収集分と今回の取得を区別し、本体 Agent Framework は別途未収集です。

## 公開 Release（前回区切り後）

| Release | 公開日時 (UTC) | 段階 | 内容 |
| --- | --- | --- | --- |
| [v2.0.4](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.4) | `2026-11-27 13:23:09` | stable、prerelease=false | 承認範囲・host / account 契約・shutdown / resume・tool / usage 改善 |
| [v2.0.5-preview.0](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.0) | `2026-11-27 20:26:02` | preview、prerelease=true | Python duplicate tool、session lifetime・token / trace reporting・host 信頼境界 |
| [v2.0.5-preview.1](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.1) | `2026-11-27 23:16:24` | preview、prerelease=true | MCP concurrent settings、policy / agent identity、shutdown / loopback |
| [v2.0.5-preview.2](https://github.com/microsoft/copilot-sdk/releases/tag/v2.0.5-preview.2) | `2026-11-28 01:13:54` | preview、prerelease=true | No SDK-facing changes in this release |

### v2.0.4：host の承認・tool exposure・session 契約

**変更概要**

MCP server 承認の built-in permission kind への波及を止め、extension は execution approval を必要とする `extension-launch` に整理します。再利用可能な legacy grant は該当範囲で保持し、拒否状態も reconciliation 後に保持します。
全 6 言語の SDK に `onlyOverridesBuiltInTool` を追加し、同名 built-in がある場合だけ model に代替 tool を公開します。`overridesBuiltInTool` より優先し、MCP は対象外、tool filter より前に照合し、model / Fusion route / tools 更新で再評価します。
logical model turn の上限 `maxToolTurns` は、次の turn が上限を超えると request error にします。shutdown では各言語の独立 detach を共通 deadline 内で重ね、terminal event acknowledgement・tool completion と teardown の順序を保持する修正もあります。

**API・互換性の詳細**

Entra callback の opaque accountId / tenantId、accountId による選択・logout、Rust の `managed_allowed_sources` 追加は型・host 契約の確認対象です。Java は URL prompt の domain 承認 API と `UrlPermissionPrompt` を追加します。
`assistant.usage` の `inputTokens` は cache read / write を含むことが明文化され、cache token を別加算すると二重計上になります。これは説明の訂正で、token reporting の変更ではありません。
GitHub Release の公開は確認しましたが、各言語の package registry 公開を個別に検証したものではありません。

**既存利用者への影響**

独自 host の account / permission callback、Rust の exhaustive literal / pattern、Fusion 暫定 delta と token 集計を確認してください。互換性の変更と追加機能を stable という表示だけで無条件に安全と判断しません。

### v2.0.5 preview：重複 tool と MCP settings、提供段階を分ける

**変更概要**

preview.0 は Python の最初の result RPC が進行中に duplicate custom-tool request を受けても handler を再実行しない修正を記載します。[microsoft/copilot-sdk#2926](https://github.com/microsoft/copilot-sdk/issues/2926) は 11 月 27 日 15:19 UTC に completed close ですが、修正の確認根拠は release notes であり、Issue close だけではありません。
preview.1 は別々の MCP server の concurrent enable / disable 成功が shared settings を上書きし合う問題を修正します。実際の inference route の organization policy、authoritative refresh による撤去済み pin の解除、agent reload identity、Python callback join と各言語 shutdown、spawned TCP の loopback family も記載しています。
preview.2 は SDK 向け変更がないので、preview 番号が進んだことを新機能の追加とは説明しません。

**API・互換性の詳細**

preview.0 の `user.settings.diagnoseProblems` は `allowLocalhostHooks` / `allowHttpAuthHooks` により server の緩和を狭めることだけができ、関連 key のない問題は `rawKey: null` ではなく field を省きます。provider が cache read を報告しない call の `assistant.usage.cacheReadTokens` も 0 ではなく省略されます。
OTel の `gen_ai.tool.definitions` は per-request `chat` span（subagent を含む）へ移し、観測された request の tools が空なら `[]`、不明なら省略します。session catalog への fallback はなくなります。

**既存利用者への影響**

修正を使うため preview の採用を判断する必要があります。SDK / bundled runtime の組を確認し、別 ID の新しい tool request の idempotency や #2935 / #2936 の解決まで保証されたとはしません。

## 新規・未解決の報告

[microsoft/copilot-sdk#2938](https://github.com/microsoft/copilot-sdk/issues/2938) は model inference 前に shell を実行できても、`sessions.save` で resumable event journal が作られないという報告です。内部 `session.persistence.flush` を公開 wrapper で呼んでも「original session host が必要」と拒否されたとされ、SDK-owned session の正式な initialization 経路を求めています。
報告者は 2.0.2-preview.4 / runtime 1.0.115-5 と、2.0.5-preview.2 snapshot / 1.0.118-2 を確認しています。本レポートの独立再現ではなく、公開 API で解決済みとも扱いません。

#2935 は実行 connection の MCP title / inputSchema / annotations の欠落、#2936 は `permissionDecision: "ask"` のとき modifiedArgs を失う報告です。両者は open のままで、preview.6 は当該報告で runtime 未実行と明記されていました。新しい SDK Release が存在することと、各報告が修正済みであることは別です。

## その他の変更

| 種別 | 番号 | タイトル | 状態 | 作者 | リンク |
| ---- | ---- | -------- | ---- | ---- | ------ |
| Issue | #2938 | Support durable shell-first SDK sessions without an inference warm-up | open | cclauson | <https://github.com/microsoft/copilot-sdk/issues/2938> |
| Issue | #2937 | Microsoft Agent Framework adapter for Copilot SDK V2 (Microsoft.Copilot.SDK): plans and timeline? | open | AbdelHamdi | <https://github.com/microsoft/copilot-sdk/issues/2937> |
| Issue | #2935 | SDK 2.0.1: session.mcp.listTools omits title, inputSchema, and annotations | open | shabtay-matan | <https://github.com/microsoft/copilot-sdk/issues/2935> |
| Issue | #2936 | preToolUse modifiedArgs discarded when permissionDecision is ask | open | shabtay-matan | <https://github.com/microsoft/copilot-sdk/issues/2936> |
| Issue | #2934 | Copilot uses lowest prompt caching option from provider | open | filip-be | <https://github.com/microsoft/copilot-sdk/issues/2934> |
| Issue | #2933 | https://www.advancedgsc.com/api/mcp | closed | aszazs534 | <https://github.com/microsoft/copilot-sdk/issues/2933> |
| Issue | #2932 | Return the Cost when using BYOK | open | runxc1 | <https://github.com/microsoft/copilot-sdk/issues/2932> |
| Issue | #2931 | Feature request: fetch GitHub organization custom instructions for SDK sessions | closed | andreamah | <https://github.com/microsoft/copilot-sdk/issues/2931> |
| Issue | #2926 | Python: redelivered external_tool.requested executes non-idempotent handler twice while its result RPC is in flight | closed | heejaechang | <https://github.com/microsoft/copilot-sdk/issues/2926> |
| Issue | #2834 | Documentation can be updated for assistant.usage events | closed | JasonYeMSFT | <https://github.com/microsoft/copilot-sdk/issues/2834> |
