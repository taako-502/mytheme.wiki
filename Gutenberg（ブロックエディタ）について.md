## Gutenbergの開発について
MY THEMEのブロックエディタのリポジトリは[mytheme-block](https://github.com/taako-502/mytheme-block)です。<br>
ESNext記法で実装しています。

### 環境構築
環境構築の方法はいくつかあるようです。
- [wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)@自由度が高い
- [create-block](https://ja.wordpress.org/team/handbook/block-editor/packages/packages-create-block/)@推奨<br>
- [create-guten-block](https://github.com/ahmadawais/create-guten-block)@カンタン<br>

本テーマの開発では、[wp-scripts](https://www.npmjs.com/package/@wordpress/scripts)を使用します。

解説はこの記事がわかりやすかったです。<br>
⇒[WordPress Gutenberg ブロック開発の環境構築](https://www.webdesignleaves.com/pr/wp/wp_block_dev_env.html)

### よくつかうコンポーネント
よく使う[コンポーネント](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components)についてです。
- [rich-text](https://github.com/WordPress/gutenberg/blob/master/packages/block-editor/src/components/rich-text/README.md)
- [inspector-controls](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components/inspector-controls)
- [color-palette](https://github.com/WordPress/gutenberg/tree/master/packages/components/src/color-palette)