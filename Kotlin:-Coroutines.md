[[launch|launch]]  
[[cancel and join|cancel and join]]  
[[中断関数を実行しないとキャンセルできない|中断関数を実行しないとキャンセルできない]]

### launch
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay

suspend fun doWorld() {
    delay( 1000L )
    println( "world" )
}

fun main( args: Array<String> ) = runBlocking<Unit> {
    val job = launch { doWorld() }
    println( "hello " )
    job.join()
}
```

### cancel and join
#### 中断関数を実行しないとキャンセルできない
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.cancelAndJoin

fun main( args: Array<String> ) = runBlocking<Unit> {
    val startTime = System.currentTimeMillis()
    val job = launch {
        var nextPrintTime = startTime
        var i = 0

        while( i < 10 ) {
            if( System.currentTimeMillis() > nextPrintTime ) {
                println( "I'm running ${i++} ..." )
                nextPrintTime += 500L
            }
        }
    }

    delay( 1300L )
    println( "main: I'm tired of waiting" )
    job.cancelAndJoin()
    println( "main: Now I can quit" )
}
```

#### isActive をチェックする
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.cancelAndJoin

fun main( args: Array<String> ) = runBlocking<Unit> {
    val startTime = System.currentTimeMillis()
    val job = launch {
        var nextPrintTime = startTime
        var i = 0

        while( isActive ) {
            if( System.currentTimeMillis() > nextPrintTime ) {
                println( "I'm running ${i++} ..." )
                nextPrintTime += 500L
            }
        }
    }

    delay( 1300L )
    println( "main: I'm tired of waiting" )
    job.cancelAndJoin()
    println( "main: Now I can quit" )
}
```

#### delay() を実行する
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.cancelAndJoin

fun main( args: Array<String> ) = runBlocking<Unit> {
    val startTime = System.currentTimeMillis()
    val job = launch {
        var nextPrintTime = startTime
        var i = 0

        while( i < 10 ) {
            if( System.currentTimeMillis() > nextPrintTime ) {
                println( "I'm running ${i++} ..." )
                nextPrintTime += 500L
            }
            delay( 1 )
        }
    }

    delay( 1300L )
    println( "main: I'm tired of waiting" )
    job.cancelAndJoin()
    println( "main: Now I can quit" )
}
```

#### yield() を実行する
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.yield
import kotlinx.coroutines.experimental.cancelAndJoin
import kotlinx.coroutines.experimental.CancellationException

fun main( args: Array<String> ) = runBlocking<Unit> {
    val startTime = System.currentTimeMillis()
    val job = launch {
        var nextPrintTime = startTime
        var i = 0

        try {
            while( i < 10 ) {
                if( System.currentTimeMillis() > nextPrintTime ) {
                    println( "I'm running ${i++} ..." )
                    nextPrintTime += 500L
                }
                yield()
            }
        } catch( ex: CancellationException ) {
            println( "job was cancelled" )
        } finally {
            println( "finally" )
        }
    }

    delay( 1300L )
    println( "main: I'm tired of waiting" )
    job.cancelAndJoin()
    println( "main: Now I can quit" )
}
```

キャンセルされると CancellationException がスローされる。  
try - catch - finally でキャンセル時の処理を記述できる。

#### タイムアウトを設定する
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.withTimeout
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.yield
import kotlinx.coroutines.experimental.cancelAndJoin
import kotlinx.coroutines.experimental.CancellationException

fun main( args: Array<String> ) = runBlocking<Unit> {
    val startTime = System.currentTimeMillis()
    val job = launch {
        withTimeout( 1500L ) {
            var nextPrintTime = startTime
            var i = 0

            try {
                while( i < 10 ) {
                    if( System.currentTimeMillis() > nextPrintTime ) {
                        println( "*** I'm running ${i++} ..." )
                        nextPrintTime += 500L
                    }
                    yield()
                }
            } catch( ex: CancellationException ) {
                println( "*** job was cancelled" )
            } finally {
                println( "*** finally" )
            }
        }
    }

    delay( 300L )
    println( "main: I'm tired of waiting" )
    job.join()
    println( "main: Now I can quit" )
}
```

タイムアウトを設定した場合も、yield() などの中断関数を入れておかないとタイムアウトしない。

### async/await
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.async
import kotlin.system.measureTimeMillis

suspend fun doubler( num: Int ) = async {
    num + num
}

suspend fun squre( num: Int ) = async {
    num * num
}

fun main( args: Array<String> ) = runBlocking<Unit> {
    val time = measureTimeMillis {
        val one = doubler( 10 )
        val two = squre( 10 )
        println( "The answer is ${one.await() + two.await()}" )
    }

    println( "Completed in $time ms" )
}
```

次のように async ブロック内で呼び出してもよい。(が、生成されるコードは異なるような黄がする。。)

```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.async
import kotlin.system.measureTimeMillis

suspend fun doubler( num: Int ) = num + num

suspend fun squre( num: Int ) = num * num

fun main( args: Array<String> ) = runBlocking<Unit> {
    val time = measureTimeMillis {
        val one = async { doubler( 10 ) }
        val two = async { squre( 10 ) }
        println( "The answer is ${one.await() + two.await()}" )
    }

    println( "Completed in $time ms" )
}
```

### Channel
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.channels.Channel

fun main( args: Array<String> ) = runBlocking<Unit> {
    val channel = Channel<Int>()
    launch {
        for( ii in 1..5 ) channel.send( ii + ii )
        channel.close()
    }
    for( num in channel ) { println( num ) }
    println( "Done" )
}
```
Channel に対して send でデータを送信し、for で受信。  
Channel を close すると for を抜ける。

#### チャネルバッファ
#### 同期パイプライン(coroutineContext)
#### 非同期パイプライン(commonPool)とキャンセル
#### Channel を複数の coroutine で受信して処理
#### Channel に対して複数の coroutine から送信

### produce
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.channels.produce
import kotlinx.coroutines.experimental.channels.consumeEach

fun produceDouble() = produce<Int> {
    for( x in 1..5 ) send( x + x )
}

fun main( args: Array<String> ) = runBlocking<Unit> {
    val doubles = produceDouble()
    doubles.consumeEach{ println( it ) }
    println( "Done" )
}
```
produce のブロック内で send した値を、produce の戻り値に対する consumeEach で順次受け取る。  
最後の値を受け取ると consumeEach を抜ける。
