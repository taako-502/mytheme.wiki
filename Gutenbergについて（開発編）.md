## 概要
ESNext記法を採用している。<br>
環境構築については、[Gutenbergについて（@wordpress scripts）](https://github.com/taako-502/mytheme/wiki/Gutenberg%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%EF%BC%88@wordpress-scripts%EF%BC%89)を参照すること。

## よくつかうコンポーネント
よく使う[コンポーネント](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components)についてです。
- [rich-text](https://github.com/WordPress/gutenberg/blob/master/packages/block-editor/src/components/rich-text/README.md)
- [inspector-controls](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components/inspector-controls)
- [color-palette](https://github.com/WordPress/gutenberg/tree/master/packages/components/src/color-palette)
- [media-upload](https://github.com/WordPress/gutenberg/tree/master/packages/block-editor/src/components/media-upload)

## 既存ブロックの拡張について
以下の記事を参考に実装しました。
- [block-filters（英語）](https://developer.wordpress.org/block-editor/reference-guides/filters/block-filters/)
- [Codex Block Filters（日本語）](https://ja.wordpress.org/team/handbook/block-editor/reference-guides/filters/)
- [Gutenbergで既存のブロックにカスタム設定を追加する方法](https://www.webopixel.net/wordpress/1499.html)
- [【WordPress】Gutenberg をカスタマイズするための情報](https://laboradian.com/info-customizing-wp-gutenberg/)
