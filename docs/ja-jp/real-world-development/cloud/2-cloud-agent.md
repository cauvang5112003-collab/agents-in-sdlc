---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどがその例です。GitHub Copilot cloud agent は、コードの更新や機能の追加といった作業を自律的に実行できます。作業が終わると、人間の開発者がレビューできる draft PR を作成します。これにより、面倒な作業を任せて開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次の内容を確認します。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- Issue のスコープを明確にする重要性を理解する。
- Copilot に Issue を割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者が十分なドキュメントを残していないため、まずアプリケーションのエクスポートされたすべての関数に TSDoc ドキュメントコメントを追加します。

また、デザインチームはゲームの発見方法を改善したいと考えています。ゲーム詳細ページに同じカテゴリーの他のタイトルを「関連ゲーム」として表示し、UX の受け入れテストに使えるようにします。洗練された実装はまだ必要ありません。現在はブロッカーですが、より優先度の高い Issue もあります。

こうした作業は優先順位が下がりやすく、Copilot cloud agent に任せるのに適しています。非同期で作業させれば、開発者は別のタスクを進め、後から Copilot の成果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行します。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップして作業を開始します。実行中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## スコープが明確な指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑さが見つかります。[Copilot cloud agent に任せるタスクのスコープ][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示とその働きを確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、この機会に確認してください。cloud agent に作業を割り当てる前に、リポジトリに用意された指示ファイルを読み、後でその影響を確認できるようにします。

GitHub の Web UI または起動済みの Codespace で、次のファイルを読み取り専用で確認します。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript 規約と TSDoc ドキュメントコメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が `**/*.test.ts` ファイルに指示を適用することを確認します。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てるとき、生成される pull request に TSDoc コメント、TypeScript 規約、コメントヘッダーが反映されているかを確認します。後の演習で PR をレビューするときにも、改めて取り上げます。

## Copilot cloud agent の開発環境をセットアップする

誰がコードを書く場合でも、通常は開発環境と初期化スクリプトが必要です。SWE (ソフトウェアエンジニア) と同様に作業する Copilot にタスクを割り当てる場合も同じです。

cloud agent は作業時に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップワークフロー][setup-workflow]を作成すると、作業前に必要な開発ツールと依存関係をインストールできます。このラボでは、演習が円滑に進むよう、あらかじめ設定されています。Node.js、プロジェクトの依存関係、E2E テスト用のブラウザーバイナリ、単一の Astro app 用にマイグレーションとシードを適用した SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローに似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` という単一のジョブがあり、Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブからワークフローを手動実行し、Copilot の実行を待たずに動作を確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、古い情報が残っていたり、ドキュメントが不足していたりするプロジェクトが少なくありません。こうした技術的負債は放置されやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成を得意とするため、cloud agent に依頼するのに適した作業です。後の演習で成果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。前述のワークフローを実行して環境を構築し、プロジェクトを分析して、問題への最適な取り組み方を検討しています。

13. リストと、実行予定のタスクを確認します。
14. pull request のタイムラインを下へスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot のセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ページの更新が必要な場合があります。

16. ライブセッションをスクロールして作業を確認します。Copilot はコードを調査して状態を把握し、計画を検討してからコードを作成します。

完了まで数分かかる場合があります。Copilot cloud agent の主な目的は、非同期にタスクを実行し、別の作業に集中できるようにすることです。もう1つのタスクを cloud agent に割り当ててから、アプリの機能を実装する作業に移ります。

## ゲーム詳細ページに関連ゲームセクションを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザインチームのために関連ゲームセクションを作成する作業は、長時間かからないかもしれません。それでも、その間に別の作業を進められます。cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

    ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が2つ目の依頼に取り組み始めました。Copilot cloud agent は SWE と同様に作業するため、積極的に監視する必要はありません。作業完了後にレビューできます。次は、カスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使うと、Issue を割り当てて非同期に作業を進められます。技術的負債の解消、新機能の作成、別のフレームワークからのコード移行などを依頼できます。

このレッスンでは、次の内容を確認しました。

- コード生成用環境をカスタマイズする。
- 操作を安全に行う。
- Issue のスコープを明確にする重要性を理解する。
- Copilot に Issue を割り当てる。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示も使用します。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
