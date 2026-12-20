---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、GitHub Copilot cloud agent にユーザー体験の改善と機能追加を目的とする3つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進捗を監視できることも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェントページ][agents-page]など、さまざまなツールで管理できます。この mission control では、オープンな pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、実行中のセッションに追加指示を送ったりできます。

このレッスンでは、次の内容を学びます。

- エージェントページで cloud agent のタスクを監視する。
- 実行中のセッションに追加機能を依頼する。

## シナリオ

ハイコントラストモードを作成するようエージェントに割り当てた後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイルと切り替え機能を更新する作業が進んでいるため、同じ作業に含めるのが合理的です。ハイコントラストに加えてライトモードも実装するよう、エージェントに追加指示を送ります。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)へ移動します。
2. メインペインと左ペインの両方に表示されるタスク一覧を確認します。割り当てたタスクには、コードベースのドキュメント更新、ゲームを変更する API の生成、Web サイトへのハイコントラストモード追加などがあります。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、タスク完了に向けた各種手順が表示されます。

> [!NOTE]
> 表示される手順は、Copilot の進捗と採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更されたファイルを確認し、進捗を監視できます。

## cloud agent に追加指示を送る

実行中のハイコントラストモードの作業に、ライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。タイトルは Copilot が付けた名前や作業状態によって異なります。

    ![mission control の Accessibility セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントページで、実行中の cloud agent に追加指示を送るダイアログを示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が追加指示を受け取り、作業に組み込むことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えた後、新しい依頼をワークフローに組み込みます。

完了まで数分かかるので、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページを使い、GitHub Copilot cloud agent のタスクを監視してガイドする方法を確認しました。この mission control では、進行中と完了済みのタスクを追跡し、作業を確認し、進行中のタスクに追加指示を送れます。

このレッスンでは、次の内容を学びました。

- mission control とエージェントページで cloud agent のタスクを監視した。
- 実行中のセッションに追加機能を依頼した。

Copilot がアクセシビリティ機能を実装している間に、次は[Copilot が作成した pull request を反復改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
