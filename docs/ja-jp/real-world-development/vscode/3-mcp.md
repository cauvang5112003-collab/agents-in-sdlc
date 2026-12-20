---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を実装しました。pull request を開く前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能を試してもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学びます。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot に Playwright MCP サーバーを使わせ、ブラウザーでフィルター機能を手動テストします。
- ブランチを公開し、フィルター機能の作業についてプルリクエストを作成します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にアクセスできるとさらに便利になります。Copilot が外部のツールやサービスと通信するために使う標準が Model Context Protocol (MCP) です。

![エージェントモードとコンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信する仕組みです。リソースを使って最新情報にアクセスしたり、ツールを使って代理で操作したりできます。

これらのツールとリソースには、AI エージェントと外部サービスをつなぐ MCP サーバーを介してアクセスします。MCP サーバーは既存の API や NPM パッケージなどのローカルツールとの通信を管理し、エージェントが使えるツールとリソースを提供します。

よく使われる MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。新しいリポジトリの作成、既存リポジトリの更新、Issue や pull request の管理などをエージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。ページへの移動、フォームの入力、ボタンの選択などを行えます。

ほかにも多くの MCP サーバーがあります。GitHub は、エコシステム内での発見や貢献を促進するために[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> MCP サーバーは他のプロジェクト依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できるサーバーのみを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースの MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次のように、`github` サーバーが設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

テンプレートに含まれるこの設定を使って、前の演習で Copilot がバックログの Issue を読み取りました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を HTTP 経由で使うため、ローカルへのインストールは不要です。Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot がブラウザーを操作して機能をテストできます。

1. `.vscode/mcp.json` で `github` の隣に `playwright` を追加し、次のようにします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` と異なり、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は、Codespace のようにブラウザーを表示するデスクトップがない環境で、ウィンドウを表示せずに実行するためのフラグです。

> [!NOTE]
> Tailspin Toys は E2E テストに Playwright を使っているため、必要なブラウザーも通常はインストール済みです。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行するよう依頼します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot がツールを初めて使うときに、VS Code がサーバーを起動して信頼を確認します。

1. `.vscode/mcp.json` で `playwright` の上にある **Start** 操作を選択し、サーバーを起動して設定を確認します。
2. 信頼するか確認されたら構成を確認し、サーバーを信頼して起動します。

手動で起動しなくてもかまいません。その場合は、次の手順で Copilot がツールを初めて使うときにサーバーが起動し、信頼を求めます。

## フィルター機能をテストする

Playwright MCP サーバーを使うと、Copilot は実際のブラウザーを操作できます。自分でアプリをクリックして確認する代わりに、エージェントがページを開き、移動し、フィルターを適用し、結果を読み取って、確認内容をまとめます。会話を離れずに機能が期待どおりに動作することを確かめる、手早い方法です。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]から情報を読み取ります。エージェントはボタン、リンク、リスト項目など、ラベル付きの構造化要素を支援技術と同様に扱います。そのため、機能テストがアクセシビリティの基本確認にもなります。

サーバーを接続してアプリを実行した状態で、Copilot に次のプロンプトを送ります。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、手順に沿って操作して結果を報告します。Issue の受け入れ条件と照らし合わせます。問題があれば質問し、PR を開く前に修正を依頼します。

> [!NOTE]
> テストにはアプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は再起動します。初回利用時にブラウザーをダウンロードする場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行するよう依頼し、もう一度試します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認したので、チームのレビュー用に PR を開きます。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![Copilot の変更を示す Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## pull request を作成する

github.com や GitHub コマンドラインインターフェイス (CLI) などで PR を作成できます。ここでは GitHub Copilot に関連する Issue を見つけ、紐付けた PR を作成してもらいます。

1. Copilot Chat パネルを開き、**New Chat** を選択します。
2. エージェントドロップダウンで **Agent** を選択し、GitHub ツールを使えるようにします。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を取得したり操作を実行したりするとき、必要に応じて **Continue** を選択します。GitHub ツールの初回利用時に認証を求められた場合は、指示に従います。
5. Copilot が Issue を検索し、該当するものを見つけて PR を作成したことを確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。ただし、まだマージしないでください。

## まとめと次のステップ

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にツールを追加する仕組みを学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- リリース前に、ブラウザーでフィルター機能を手動テストしました。
- ブランチを公開し、作業の PR を作成しました。

MCP サーバーを使って機能をテストしましたが、MCP は Copilot を拡張する方法の1つにすぎません。次は、アクセシビリティレビューなど、対象を絞ったタスクを効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
