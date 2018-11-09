## ループ
* ループ文(while, for)や if 文に代入文は書けない  
(例)  
  ```kotlin
  var str: String
  while(( str = reader.readLine()) != null ) {    // <== コンパイルエラーになる
      // 処理
  }
  ```
  次のようにする  
  ```kotlin
  var str: String
  str = reader.readLine()
  while( str != null ) {
      // 処理
      str = reader.readLine()
  }
  ```
  次のような方法とか!  
  ```kotlin
  var str: String? = null
  while( reader.readLine().let{ str = it; it != null } ) {
      println( str )
  }
  ```
  次のような方法もある!  
  ```kotlin
  var str: String? = null
  while( run{ str = reader.readLine(); str != null } ) {
      println( str )
  }
  ```
  次のような方法もあるが、コンパイルすると、匿名クラス(classファイル)が作成されるので多用する場合は注意  
  ```kotlin
  var str: String? = null
  while( { str = reader.readLine(); str }() != null ) {
      println( str )
  }
  ```
### for
* 決められた回数繰り返す  
  下記はすべて同じ結果になる( 0 〜 2 まで繰り返す)  
  ```kotlin
  for( i in 0..2 ) { print( "$i, ") }
  ```
   ==> 0, 1, 2,  
  ```kotlin
  ( 0..2 ).forEach { print( "$it, ") }
  ```
  ==> 0, 1, 2,  
  ```kotlin
  repeat(3) { print( "$it, " )}
  ```
  ==> 0, 1, 2,  
* ステップ2 を指定  
  ```kotlin
  for( i in 1..10 step 5) println( i )
  ```
  ==> 1, 3, 5  
  ```kotlin
  (1..5 step 2).forEach{ println( it ) }
  ```
  ==> 1, 3, 5  
* 数字の大きい方から小さい方にループ  
  ```kotlin
  for( i in 3 downTo 1 ) println( i )
  ```
  ==> 3, 2, 1  
  ```kotlin
  ( 3 downTo 1 ).forEach{ println( it ) }
  ```
  ==> 3, 2, 1  
* ステップ 2 を指定  
  ```kotlin
  for( i in  5 downTo 1 step 2 ){ println( i ) }
  ```
  ==> 5, 3, 1  
  ```kotlin
  ( 5 downTo 1 step 2 ).forEach{ println( it ) }
  ```
  ==> 5, 3, 1

5 downTo 1 step 2 の IntProgression は Iterable なので、forEach の他にも map などのファンクションが使える  
Int.downTo は IntProgression を返す  
step は IntProgression のプロパティ

## while
whileループの中から一定の条件になった時、戻り値を返す  
(目的・条件)  
* メソッドは nullable な値を返さない  
  => メソッド呼び出し側で値が取得できたかどうかを判定しなくても良いようにする。値が取得できなかった場合は例外をスローする。  
* 「メソッド内で nullable な変数を宣言し、値が取得できた時にその変数にセットして、メソッドの最後に返す」といった、メソッド内で nullable な変数を使うことをしない  
 　=> 簡潔に書けるようにする


(例) WEBサーバから受信したヘッダの Last-Modified ヘッダの日付を返す
10回リトライして接続できない場合は例外をスローする => つまり null は返さない
```kotlin
fun getLastModified( url: String ): Date {
    var retryCount = 0

    while( true ) {
        try {
            val conn = URL( url ).openConnection()
            println( conn.inputStream.reader().use() { it.readText() }
            return Date( conn.lastModified )
        } catch( ex: Exception ) {
            if( retryCount == 10 ) {
                throw ex
            }
            println( ex.message )
        }
    }
}
```
* ポイント  
  while は true にする、つまり条件文にしない  
  「while( retryCount < 10 )」と書くとコンパイルエラーになる  
  while ループの中で break しない  
  while ループから抜けるようなコードを書くとコンパイルエラーになる  
