# RxJavaを使うための設計の仕方

（データアイテムを出す）Observableを作るのにRxJavaを使用し、（Observableオペレータを使うことで）正確なデータアイテムを手に入れるためにさまざまな方法でObservableを変換する。その時、（オブサーバとサブスクライバを実装して、結果を出している変換されたObservableにサブスクライブすることで）欲しいアイテムのシーケンスを監視して反応する。

## Observableのつくりかた

Observableを作るために、Observableの振る舞いを示す[`create()`](http://reactivex.io/documentation/operators/create.html)に関数を渡すことで手動でObservableの振る舞いを実装できるかどうか、もしくは、この目的を設計させるいくつかのObservableオペレータを使うことでObservableに存在するデータ構造を変換することができる。

### 存在するデータ構造からObservableを作る方法

オブジェクトを出すObservableにオブジェクト、リスト、オブジェクトの配列を変換するためにObservableの[`just()`](http://reactivex.io/documentation/operators/just.html)と[`from()`](http://reactivex.io/documentation/operators/from.html)メソッドを使う。

※バージョン2の変更でfrom()が再名義されて、fromArrayやfromIntegerみたいにわかりやすい名前に変更された。