### 環境構築
環境構築の方法はいくつかあるようです。
- [wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)@自由度が高い
- [create-block](https://ja.wordpress.org/team/handbook/block-editor/packages/packages-create-block/)@推奨<br>
- [create-guten-block](https://github.com/ahmadawais/create-guten-block)@カンタン<br>

本テーマの開発では、[wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)を使用します。

解説はこの記事がわかりやすかったです。<br>
⇒[WordPress Gutenberg ブロック開発の環境構築](https://www.webdesignleaves.com/pr/wp/wp_block_dev_env.html)

### コマンド
create-blockインストール後は、下記の手順でコンパイルすること。

1. コマンドプロンプトを開く。
2. ブロックエディタ開発用プラグインがあるディレクトリまで移動する。
  ```
  cd C:\Users\takao\Local Sites\test\app\public\wp-content\themes\mytheme\block
  ```
3. npmを開始する。
  ```
  npm start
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

### よくつかうコンポーネント
よく使う[コンポーネント](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components)についてです。
- [rich-text](https://github.com/WordPress/gutenberg/blob/master/packages/block-editor/src/components/rich-text/README.md)
- [inspector-controls](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components/inspector-controls)
- [color-palette](https://github.com/WordPress/gutenberg/tree/master/packages/components/src/color-palette)
- [media-upload](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components/media-upload)