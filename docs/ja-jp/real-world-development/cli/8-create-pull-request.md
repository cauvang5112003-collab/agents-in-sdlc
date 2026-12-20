---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストはすべて1つのブランチに保存されています。これらをまとめてレビューし、pull request を作成します。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にマージの作業を任せます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。このワークショップでは手順を簡略化するため、フィルター機能と品質ワークフローを同じ会話とブランチで作業し、1つの PR にまとめました。

このレッスンでは、次の内容を学びます。

- Agent Merge とは何か、マージまでの流れをどう自動化するかを確認する。
- 機能全体の変更と検証結果を確認する。
- フィルター機能の PR を作成する。
- レビュー後にのみ Agent Merge を有効化し、PR がマージされたことを確認する。

## シナリオ

フィルター機能のワークフローでは、Copilot を使って機能の計画、実装、検証を行いました。Tailspin Toys は、マージの許可を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、pull request をマージするために残っている作業を自動化します。有効にすると、Copilot は PR を妨げている問題 (失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースなど) に取り組みます。その後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは **Merge pull request** を自分で選択していました。Agent Merge にその役割を任せることもできます。Agent Merge を有効にする前に作業をレビューし、マージできる状態であることを確認します。

## Agent Merge で PR を管理する

コードの作成が完了したら、変更をまとめてレビューし、PR を作成して、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功すると、マージを実行します。
7. 「PR #14 was squash-merged successfully.」のような Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須レビュー、ブランチ保護、マージキュー、リポジトリ設定、権限の不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可される場合はレビュー済みの変更を手動でマージします。

## まとめと次のステップ

コードの生成、テストと検証に続き、pull request の処理も自動化しました。このレッスンでは、次の内容を学びました。

- Agent Merge とは何か、マージまでの流れをどう自動化するかを確認した。
- 機能全体の変更と検証結果を確認した。
- フィルター機能の PR を作成した。
- レビュー後に Agent Merge を有効化し、PR がマージされたことを確認した。

次は、コンテキスト、モデル、共有、任意のクラウドへの委任など、[Copilot CLI の便利なスラッシュコマンドを確認します][next-lesson]。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
