ページやコンテンツを更新するための手順を記載するページです。

* [環境設定](#環境設定)
* [ページを編集する](#ページを編集する)
* [デザインを変更する](#デザインを変更する)

## 環境設定
### 1. GitHub にアカウントを作る
Team に招待します。

### 2. git をインストールする (Windows)
https://gitforwindows.org/

### 3. Hugo をインストールする
https://gohugo.io/getting-started/installing/

Japan Dreamin' の Web サイトは静的サイトジェネレータの Hugo を用いて作られています。MarkdownからHTMLが自動生成でき、高速なサイト生成が特徴です。インストールすると ``hugo`` コマンドを使用でき、ローカルでサイトを生成・プレビューできるようになります。

### 4. リポジトリを clone する
以下のコマンドを実行します。
```
git clone https://github.com/japandreamin/web-2021.git
```

### 5. テーマをインストールする
clone先のフォルダで、以下のコマンドを実行します。
```
git submodule add https://github.com/japandreamin/ohana-theme-hugo themes/ohana-theme-hugo
```

## ページを編集する
以下は VS Code を使用した操作を記載していますが、任意のエディタやターミナルを使用して構いません。[『Qiita - VSCodeでのGitの基本操作まとめ』](https://qiita.com/y-tsutsu/items/2ba96b16b220fb5913be)も合わせて確認してください。

### 1. 作業用のブランチを作成する。
画面左下に作成したブランチ名が表示されていればOKです。

<img width="243" alt="branch" src="https://user-images.githubusercontent.com/1404346/95016846-903e6e80-0690-11eb-9630-eb57b534553c.png">

### 2. ローカルで変更をプレビューする。
ターミナルで、
```
hugo server
```
を実行します。ブラウザで http://localhost:1313/ を開くとサイトをプレビューできます。

### 3. ブランチをプッシュする。

### 4. プルリクエストを作成する。
https://github.com/japandreamin/web-2021/pulls から `master` ブランチに対してプルリクエストを作成します。

プレビューサイトでの表示を確認します。

<img width="70%" border="1" src="https://user-images.githubusercontent.com/1404346/95017090-19a27080-0692-11eb-8bd7-63e1edca6699.png">

レビュー後、`master` にマージされると本番サイトが更新されます。

## デザインを変更する
Web サイトのテーマは、[@japandreamin/ohana-theme-hugo](https://github.com/japandreamin/ohama-theme-hugo) で管理しています。

### デザインのプレビュー
上記リポジトリを clone して、 `npm install` 後、`npm run start` (`hugo server` を実行中の場合は別ターミナルウィンドウで) すると、SCSSをリアルタイムプレビューできます。コンパイルするには `npm run build` を実行してください。

### 最新版のテーマを取り込む
```
git submodule update --remote
```
を実行すると、サブモジュールのパスが変更されるため、それを add & commit してください。