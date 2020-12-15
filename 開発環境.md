## Win／Mac共通
### エディタ
- [Atom](https://atom.io/)

### SCSS
コンパイラは、`DartSass`を使用すること。<br>
[Prepros](https://prepros.io)が最も簡単でおすすめです。

### Gutenberg
テーマ開発の場合、`wp-scripts`を使用してください。<br>
[公式ドキュメント - @wordpress/env](https://ja.wordpress.org/team/handbook/block-editor/tutorials/devenv/)を参考に環境構築してください。<br>
私は、[WordPress Gutenberg ブロック開発の環境構築](https://www.webdesignleaves.com/pr/wp/wp_block_dev_env.html)が大変参考になりました。

## Windows
### WordPress
Windowsの場合、[Local](https://local.getflywheel.com/)が最も簡単だと思います。

## Mac
### WordPress
公式で用意している`wp-env`がおすすめです。<br>
Windowsだとうまくインストールできないという情報があります。<br>
下記のページを参考に環境構築してみてください。
- [公式ドキュメント - @wordpress/env](https://ja.wordpress.org/team/handbook/block-editor/packages/packages-env/)
- [WordPressの Docker環境が簡単に。wp-envを使ってみよう](https://tomosta.jp/2020/09/10/850/)

Xcodeのバージョンが正しくない場合、エラーになることがあります。<br>
[npm install でエラー。gyp: No Xcode or CLT version detected!　](https://qiita.com/baby-0105/items/18f6fbc073e160bf83ac)を参考にXcodeをインストールし直してください。

下記は、コマンドのメモです。

開始する場合
```
wp-env start
```
上記コマンドの実行後、`http://localhost:8888/`または`http://localhost:8889/`からWordPressの実行環境にアクセスできます。

終了する場合
```
wp-env stop
```