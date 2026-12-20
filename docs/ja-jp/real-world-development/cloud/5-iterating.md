---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的とする複数のタスクで GitHub Copilot を使いました。コードへのドキュメント追加、デザインチームが反復改善するための関連ゲーム機能、ハイコントラストとライトモードを含むアクセシビリティ機能を依頼しました。コードの変更を確認し、必要であれば Copilot にフィードバックを送ります。

### シナリオ

これまでに何度も説明したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チームにレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認しましょう。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期に、監督なしでタスクを実行するため、安全を保つための制約があります。

- Copilot はリポジトリに対する読み取りアクセスと、コード変更に使うブランチに対する書き込みアクセスのみを持ちます。
- cloud agent は GitHub Actions 内で、独立した一時的な環境を作成して実行します。
- GitHub Actions ワークフローを実行するには、人間の承認が必要です。
- [外部リソースへのアクセス][agent-firewall]は、MCP サーバーも含め、既定で制限されています。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent がコードにドキュメントを追加した pull request (PR) を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。MCP サーバーなどの外部リソースへのアクセスが既定で制限されているためで、想定された動作です。必要であれば、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリへ戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は作業の完了を待ちます。数分かかることがあるので、休憩したり、これまでに学んだことを振り返ったりしてください。

4. **Files changed** タブを選択し、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc ドキュメントコメントなど、追加されたドキュメントを含むコードを確認します。変更内容は状況によって異なります。Exercise 2 の最初に確認したカスタム指示ファイルが反映されているか、TSDoc コメント、TypeScript 規約、ファイルヘッダーを確認してください。
6. 更新内容に問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローがキューとして追加されます。問題がなければ、単一の Astro app のプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との PR 作業は一方通行ではありません。チームメンバーに依頼するように、PR のコメントやコードのインラインコメントで Copilot をメンションできます。Copilot はコメントを確認し、対応する別のセッションを開始します。結果は確定的でないため、必須の依頼文はありません。次のような更新を依頼できます。

- 各コードファイルの先頭に、役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro app の構造を説明する README を作成する。

1. 上記の例などを使い、ドキュメントの変更を依頼するコメントを **@copilot** にメンションして追加します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![pull request に戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得できるまで反復できます。問題がなければ draft PR をレビュー可能な状態にし、`main` ブランチにマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue 用に、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブで生成されたコードを確認します。
5. 更新内容を確認したら **Conversation** タブへ戻り、下にスクロールします。
6. ワークフローが承認待ちであることを示すインジケーターを確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローがキューとして追加されます。単一の Astro app のプロジェクトチェックが成功するまで待ちます。
9. **任意:** Codespace で Copilot が作成したブランチに切り替え、関連ゲーム機能を手動でテストできます。`<branch-name>` を Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように cloud agent に更新を依頼できます。たとえば、表示する関連ゲームの数を変えたり、コメントヘッダーと TSDoc コメントを追加したりできます。後者を依頼する場合、このタスクはカスタム指示の更新前に割り当てられたことに注意してください。PR の **Conversation** タブでコメントすると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントが実装した機能を確認します。この PR には、Exercise 3 で依頼したハイコントラストモードと、Exercise 4 で mission control から追加依頼したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。作業の完了を待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードを確認します。
5. 実装をレビューし、次の点を確認します。
   - モード切り替え用の UI コンポーネント
   - ユーザー設定を保存する local storage の使用
   - ハイコントラストとライトモードに関する CSS またはスタイルの変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 更新内容に問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. ワークフローが承認待ちであることを示すインジケーターを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローがキューとして追加されます。単一の Astro app のプロジェクトチェックが成功するまで待ちます。
10. **任意:** Codespace で Copilot が作成したブランチに切り替えて、アクセシビリティ機能を手動でテストできます。`<branch-name>` を Copilot が作成したブランチ名に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリを起動し、ハイコントラストとライトモードの切り替えが期待どおりに動作し、ページを再読み込みしても設定が保持されることをブラウザーで確認します。

アクセシビリティカスタムエージェントが、アクセシビリティのベストプラクティスに沿って機能を実装するよう Copilot をガイドしたことを確認します。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** をメンションして更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent は、バックログの実作業を任せて別の作業に取り組むときに役立ちます。いくつか Issue を作成し、Copilot に割り当ててみましょう。次のようなタスクが考えられます。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ワークショップを完了しました。各レッスンを通じて、次の作業を行いました。

- このリポジトリに含まれるカスタム指示ファイルを確認し、cloud agent の出力への影響を確認した。
- Issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認した。
- アクセシビリティ向けのカスタムエージェントを作成して使用し、ハイコントラストとライトモードの切り替えを追加した。
- Copilot agents ページを mission control として使い、実行中のアクセシビリティセッションを監視して操作した。
- cloud agent の pull request をレビューして反復し、`@copilot` をメンションして変更を依頼し、ワークフローを承認した。

## レビューと次のステップ

Cloud agent ワークショップを完了しました。必要に応じて、他のワークショップで関連する機能を確認できます。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — IDE を離れずに Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ワークショップ](../../cli/)** — Plan、Autopilot、agent skills、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への連携を使い、ターミナルから2つの変更をレビューしてリリースします。

自分のリポジトリで、次の作業を試してみましょう。

- リファクタリングまたはテストカバレッジに関する Issue を cloud agent に割り当てる。
- 別の分野のカスタムエージェントを作る。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
