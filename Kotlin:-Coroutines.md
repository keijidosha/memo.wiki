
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

### async/await
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.delay
import kotlinx.coroutines.experimental.async
import kotlin.system.measureTimeMillis

fun doubler( num: Int ) = async {
    num + num
}

fun squre( num: Int ) = async {
    num * num
}

fun main( args: Array<String> ) = runBlocking<Unit> {
    val time = measureTimeMillis {
        val one = doubler( 10 )
        val two = squre( 10 )
        runBlocking {
            println( "The answer is ${one.await() + two.await()}" )
        }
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
