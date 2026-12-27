# HourlySteps 日本語サポート

HourlySteps Ver.3.0／Build 6の紹介、プライバシーポリシー、使い方・サポートのWebページです。静的HTMLとCSSだけで構成し、外部ライブラリ、JavaScript、フォーム送信、外部フォント、解析タグ、Cookieは使用していません。

## 掲載情報

- 運営者：HourlySteps 開発・運営
- 問い合わせ・診断情報の削除依頼：[hourlysteps@gmail.com](mailto:hourlysteps@gmail.com)
- 旧版で任意共有された診断情報の利用目的：不具合調査・問い合わせ対応のみ
- 受領した診断情報：原則として受領日から30日以内に削除
- ポリシー改訂日：2026年12月27日（今回のローカル改訂日）
- 初回公開日・施行日：2026年12月24日（維持）

Build 6では開発用通知診断の記録・取得・共有機能を廃止しました。旧診断専用データは、更新後に各端末でアプリを起動した際に整理します。歩数履歴・一般設定・通知予約・達成状態を消す処理ではありません。旧版で運営者が受領した後の30日以内の削除、利用者が共有先に保存したコピー、OSバックアップ、通常のiPhoneとWatchの連携は区別して説明しています。アプリが独自サーバーへ歩数などの情報を自動送信する機能はありません。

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

既存の公開先は上記URLです。Build 6対応の今回のローカル変更は、承認後の反映まで公開サイトには適用しません。カスタムドメインは使いません。ページ間リンクとCSSは相対パスで、上記のサブディレクトリ配信に対応しています。

## 日付と今回の更新範囲

- 初回公開日・施行日2026年12月24日は変更しません。
- 今回のポリシー改訂日は、ローカルファイルを改訂した2026年12月27日です。初回公開日・施行日や、GitHub Pagesへ変更が反映された日と混同しません。
- 変更対象は `index.html`、`privacy/index.html`、`support/index.html`、`README.md` の4ファイルです。`assets/styles.css` と `.nojekyll` は維持します。
- アプリ本体・Xcode設定・Version 3.0／Build 6のコードは変更しません。

## 承認後の更新手順

今回はローカル整備のみです。GitHubへのpushと公開サイト更新は、内容確認後の明示的な承認を受けてから実施します。

1. 既存の `ooboke/hourlysteps-support` と `main` の最新内容を確認します。別の変更があれば上書きせず確認します。
2. 承認済みの上記4ファイルだけを、既存の階層を維持して更新します。公開対象は引き続き6ファイルで、アプリ本体や検証用ファイルは含めません。
3. 既存のGitHub Pages設定は変更しません。リポジトリを作り直さず、通常のコミット・push後に既存の配信処理の結果を確認します。
4. 公開後に3ページのHTTPS表示、日本語、スマートフォン幅、内部リンク、問い合わせメール、Version／Build表記、ポリシーの日付を確認します。

各ページの `noindex, nofollow` は検索結果への掲載を抑えるために維持しています。これはアクセス制限ではなく、URLを知っている人は閲覧できます。READMEを含め、Publicリポジトリ内のファイルは誰でも読めるものとして扱ってください。

## ローカル確認

`index.html` をブラウザで開くか、このディレクトリから次を実行します。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

同じコンピュータのブラウザで `http://127.0.0.1:8000/` を開きます。これは端末内の確認用で、インターネットへ公開する操作ではありません。終了時はControl-Cを押してください。

## アプリとの連携

Build 6のiPhoneアプリでは「設定 → このアプリについて」にプライバシーポリシー・サポートリンクとVersion／Buildを表示します。Watchでは歩数画面上部の「Hourly Steps ⓘ」から「アプリ情報」を開き、Version／Buildを確認できます。どちらもインストールされたBundleの値を表示します。

今回のWeb更新は、この既存実装の説明を整える作業です。アプリ内のリンク先URL、画面、歩数・通知・同期処理、Version／Build番号は変更しません。

## 内容確認の基準

- 実機確認済みBuild 6のソース別歩数、iPhone通知廃止、Watchの通知事前予約と達成時取消、400日分の履歴、開発用診断機能の廃止と各端末起動時の診断専用データ整理に照合しています。
- 正確な定刻実行、常時同期、達成済み通知の完全防止を保証する表現は使用していません。
- 設定の初期化、端末内データの消去、運営者が受領した情報の削除依頼は区別しています。
- メールソフトの動作・実際の受信返信・旧版で受領した診断情報の削除運用は、運営者が確認・実施します。

公式の確認先（確認日：2026年12月24日）：

- [Apple App Review Guidelines 5.1.1](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage)
- [GitHub Pagesの公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub PagesのHTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
