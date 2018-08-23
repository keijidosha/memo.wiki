## 高階関数
2つの関数を渡す
```kotlin
fun main( args: Array<String> ) {
    // 丸括弧の中に 2つのラムダ式を記述する
    run( { println( "hoge" ) }, { println( "fuga" ) } )
    // 名前付き引数を使って渡す
    run( act2 = { println( "hoge" ) }, act1 = { println( "fuga" ) } )
}

fun <T> run( act1: () -> Any?, act2: () -> T ): T {
    act1()
    return act2()
}
```

## SAM変換
* Runnable を渡す  
  ```
  Executors.newSingleThreadExecutor().submit(
      object: Runnable {
          override fun run() {
              println("Hello")
          }
      }
  )
  ```  
  の代わりに  
  ```
  Executors.newSingleThreadExecutor().submit{ println( "Hello" ) }
  ```

## ファンクション参照(Function Reference)

* 引数が　1つ  
  `listOf("a", "ab", "abc").map(String::length)`
* 引数が 2つも OK  
  `listOf(1,2,3,4,5).reduce(Int::plus)`
* Koltinドキュメントに記載されていた例
  * その1  
    ```
    fun isOdd(x: Int) = x % 2 != 0
    fun isOdd(s: String) = s == "brillig" || s == "slithy" || s == "tove"
    val numbers = listOf(1, 2, 3)
    println(numbers.filter(::isOdd)) // refers to isOdd(x: Int), prints [1, 3]
    ```
  * その2  
    ```
    fun <A, B, C> compose(f: (B) -> C, g: (A) -> B): (A) -> C {
        return { x -> f(g(x)) }
    }
    
    fun length(s: String) = s.length
    val oddLength = compose(::isOdd, ::length)
    val strings = listOf("a", "ab", "abc")
    println(strings.filter(oddLength)) // Prints "[a, abc]"
    ```
* ファンクション参照を使って Unix パイプ的に処理を流してみる  
    ```
    fun afterComma(str: String): String {
        val idx = str.indexOf(",")
        if( idx >= 0) {
            return str.substring(idx + 1)
        } else {
            return str
        }
    }

    fun toUpper(str: String) = str.toUpperCase()

    fun main( args: Array<String>) {
        "Hello,today is sunny day !".let(::afterComma).let(::toUpper).let(::println)
    }
    ```
* その2  
  ```
  fun hoge(p: Map.Entry<String, Int>) = p.key.substring(p.value)

  fun main( args: Array<String>) {
      val map = mapOf("Hello" to 3, "Good morning" to 5, "Good evening" to 7)
      map.map(::hoge).let(::println)
  }
  ```
