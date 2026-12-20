---
title: "レッスン 12 - GitHub Pages を使ってサイトをデプロイする"
description: "GitHub Copilot app を使って Pages のワークフローを構成し、pull request をレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、一般に利用できるようにします。Copilot はワークフローの準備とデプロイ手順を案内できますが、変更のレビューとサイトの稼働確認はあなたの責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイ構成を依頼する。
- マージ前にワークフローと pull request をレビューする。
- デプロイを監視し、公開されたサイトを確認する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に試せる公開方法が必要です。GitHub Pages を使って単一ファイルのサイトを公開すると、サーバーやランタイムの依存関係を追加せずに公開 URL で利用できます。

## Copilot にデプロイ準備を依頼する

> [!WARNING]
> pull request を作成すると、コードがコミットおよびプッシュされる場合があります。プロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を使用している場合は、個別の確認プロンプトが表示されない可能性があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. リポジトリに README がまだない場合にのみ、README が追加されたことを確認します。
2. pull request の変更を確認します。ワークフローのビルドおよびデプロイ手順、トリガー、権限が含まれます。
3. ワークフローがマージされていない pull request ではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要な pull request チェックがすべて成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みの pull request のマージ、リポジトリの Pages 設定変更、サイトの公開をエージェントに承認するものです。レビューとリポジトリ、pull request の確認が完了した後にだけ送信してください。承認設定によっては、別の確認プロンプトなしでこれらの操作が実行される場合があります。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えてから、次の別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図: マージされた space-quiz の pull request、Build website、Upload artifact、Deploy to Pages のステップを含む成功した GitHub Actions Deploy website 実行、公開された Space Quiz（yourname.github.io/space-quiz/）](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで監視します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化や pull request のマージを実行できない場合は、示された手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまで完了とはみなさないでください。

## まとめと次のステップ

Space Quiz は公開サイトとして利用できるようになり、エージェントの報告だけに頼らずデプロイを確認しました。[レッスン 13: レビューと次のステップ][next-lesson]に進んでください。

[next-lesson]: ../13-review/
