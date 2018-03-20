
### launch
```kotlin
import kotlinx.coroutines.experimental.runBlocking
import kotlinx.coroutines.experimental.launch
import kotlinx.coroutines.experimental.delay

fun main( args: Array<String> ) = runBlocking<Unit> {
    val job = launch { doWorld() }
    println( "hello " )
    job.join()
}

suspend fun doWorld() {
    delay( 1000L )
    println( "world" )
}
```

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
