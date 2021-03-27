## コマンドのメモ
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

## トラブルシューティング
### Xcodeのバージョンが正しくない場合、エラーになることがあります。<br>
[npm install でエラー。gyp: No Xcode or CLT version detected!　](https://qiita.com/baby-0105/items/18f6fbc073e160bf83ac)を参考にXcodeをインストールし直してください。
