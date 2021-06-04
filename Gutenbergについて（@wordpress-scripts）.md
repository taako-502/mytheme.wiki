### 環境構築
環境構築の方法はいくつかあるようです。
- [wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)@自由度が高い
- [create-block](https://ja.wordpress.org/team/handbook/block-editor/packages/packages-create-block/)@推奨<br>
- [create-guten-block](https://github.com/ahmadawais/create-guten-block)@カンタン<br>

本テーマの開発では、[wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)を使用します。

解説はこの記事がわかりやすかったです。<br>
⇒[WordPress Gutenberg ブロック開発の環境構築](https://www.webdesignleaves.com/pr/wp/wp_block_dev_env.html)

### コマンド
[wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)インストール後は、下記の手順でコンパイルすること。

1. コマンドプロンプトを開く。
2. ブロックエディタ開発用プラグインがあるディレクトリまで移動する。
  ```
  cd C:\Users\takao\Local Sites\test\app\public\wp-content\themes\mytheme\block
  ```
3. npmを開始する。
  ```
  npm start
  ```

### 最新バージョンにアップデートする方法
以下のコマンドを入力すること
```
npm -g i @wordpress/env
```

### [wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)インストール方法
本テーマをPullした後、`mytheme/block`ディレクトリに移動し、[wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)をインストールすること。<br>
インストールのコマンドは以下。
```
npm install @wordpress/scripts --save-dev
```

### トラブルシューティング
#### No Xcode or CLT version detected!
以下のエラーが発生した場合。
```
No Xcode or CLT version detected!
```

以下のコマンドを実行すること。
```
$ sudo rm -rf $(xcode-select -print-path)
$ sudo rm -rf /Library/Developer/CommandLineTools
$ xcode-select --install
```