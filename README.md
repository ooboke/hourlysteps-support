# HourlySteps 日本語サポート

HourlySteps Ver.3.0／Build 4の紹介、プライバシーポリシー、使い方・サポートのWebページです。静的HTMLとCSSだけで構成し、外部ライブラリ、JavaScript、フォーム送信、外部フォント、解析タグ、Cookieは使用していません。

## 掲載情報

- 運営者：HourlySteps 開発・運営
- 問い合わせ・診断情報の削除依頼：[hourlysteps@gmail.com](mailto:hourlysteps@gmail.com)
- 任意共有された診断情報の利用目的：不具合調査・問い合わせ対応のみ
- 受領した診断情報：原則として受領日から30日以内に削除
- ポリシー改訂日：2026年12月24日
- ポリシー施行日：本Webサイトの初回公開日

端末内の診断保持（最大200件・約72時間）と、運営者が受領した後の30日以内の削除は別です。OSバックアップ、iPhoneとWatchの連携、利用者が選ぶ外部共有も区別して説明しています。アプリが独自サーバーへ歩数や診断情報を自動送信する機能はありません。

## 公開対象

```text
index.html            紹介
privacy/index.html    プライバシーポリシー
support/index.html    使い方・サポート
assets/styles.css     共通スタイル
.nojekyll             Jekyll処理を使わず静的配信する指定
README.md             この案内
```

この6ファイルだけを専用リポジトリ `ooboke/hourlysteps-support` の `main` ブランチのルートへ配置します。HourlyStepsアプリのSwiftコード、Xcodeプロジェクト、アプリ側のGit履歴、診断ログ、署名情報、秘密情報、個人用設定ファイルは含めません。

## 配信先

- 紹介：<https://ooboke.github.io/hourlysteps-support/>
- プライバシーポリシー：<https://ooboke.github.io/hourlysteps-support/privacy/>
- サポート：<https://ooboke.github.io/hourlysteps-support/support/>

これらは指定された配信先です。URLの記載だけでは公開完了を意味しません。カスタムドメインは使いません。ページ間リンクとCSSは相対パスで、上記のサブディレクトリ配信に対応しています。

## 公開日・施行日の記録

ポリシーは本Webサイトの初回公開日から施行します。公開作業を行う日の具体的な年月日をHTMLに反映し、実際の公開完了日との一致を確認します。

公開の承認後、次の順序で日付を確定します。

1. 実際に公開を行う日の日本時間の日付を確認します。
2. `privacy/index.html` の `policy-dates` にある公開日・施行日を、その公開日の具体的な年月日に合わせます。改訂日「2026年12月24日」と区別します。
3. 公開処理が日をまたいだ場合は、実際に公開が完了した日に合わせて表示日付を修正します。
4. 公開されたページをHTTPSで開き、公開日と施行日が実公開日と一致することを確認します。

## 承認後の公開手順

利用者の明示的な承認を得るまでは、Publicリポジトリの作成、push、GitHub Pagesの有効化を行いません。

1. GitHubに `ooboke` でサインインし、同名リポジトリの有無を確認します。APIや未ログイン画面の404だけでは、未作成とアクセス権不足を区別できません。既存リポジトリがあれば上書きせず、状態を報告して停止します。
2. 新規作成する場合は **New repository** でOwnerを **ooboke**、Repository nameを **hourlysteps-support**、Visibilityを **Public** にします。自動のREADME・ライセンス・.gitignoreは追加せず、公開対象を6ファイルに限定します。
3. 公開日表示を整えた6ファイルだけを、階層を保って `main` のルートへ配置します。空の `.nojekyll` を含めてください。アプリ本体のリポジトリからpushしません。
4. **Settings → Pages → Build and deployment** で **Source: Deploy from a branch**、**Branch: main**、フォルダ **/(root)** を選び、**Save** します。
5. 公開処理の成功を確認し、Pages欄のURLを開きます。**Enforce HTTPS** を確認します。反映には時間がかかる場合があります。
6. 3ページ、日本語、スマートフォン幅、ページ間リンク、mailtoの宛先、公開日・施行日を確認します。ログインなしで読めることも確認します。

各ページの `noindex, nofollow` は検索結果への掲載を抑えるために維持しています。これはアクセス制限ではなく、URLを知っている人は閲覧できます。READMEを含め、Publicリポジトリ内のファイルは誰でも読めるものとして扱ってください。

## ローカル確認

`index.html` をブラウザで開くか、このディレクトリから次を実行します。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

同じコンピュータのブラウザで `http://127.0.0.1:8000/` を開きます。これは端末内の確認用で、インターネットへ公開する操作ではありません。終了時はControl-Cを押してください。

## アプリとの連携

Web公開とHTTPSでの確認後、アプリ内のプライバシーポリシー・サポートリンク追加、iPhone／Watch内のVersion・Build表示は別作業として扱います。このWebページの作業でアプリ本体、Xcode設定、Version 3.0／Build 4、Watchの通知・計測・同期は変更しません。

Appleのガイドライン5.1.1は、App Store Connectとアプリ内の見つけやすい場所の両方にプライバシーポリシーのリンクを求めています。Webページの準備だけでアプリ内リンクの対応が完了するわけではありません。

## 内容確認の基準

- 現行実装のソース別歩数、iPhone通知廃止、Watchの通知事前予約と達成時取消、400日分の履歴、任意診断の件数・期間・容量制限と照合しています。
- 正確な定刻実行、常時同期、達成済み通知の完全防止を保証する表現は使用していません。
- 設定の初期化、端末内データの消去、運営者が受領した情報の削除依頼は区別しています。
- メールソフトの動作・実際の受信返信・診断情報の削除運用は、運営者が確認・実施します。

公式の確認先（確認日：2026年12月24日）：

- [Apple App Review Guidelines 5.1.1](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage)
- [GitHub Pagesの公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub PagesのHTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
