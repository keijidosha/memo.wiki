次のように配列、map を含む JSON ファイルを読み込む
```json
{
    "name": "hoge",
    "id": 1,
    "enable": true,
    "vehicles": {
        "bycicle": {
            "parts": [ "tire", "handle", "spoke" ],
            "topspeed": 52.375
        },
        "car": {
            "topspeed": 256.295,
            "parts": [ "tire", "handle", "wheel" ]
        }
    }
}
```

PHP と Ruby は解析した JSON オブジェクトから値を取り出していく。  
Kotlin と Go は用意しておいたクラスにセットする。

# PHP
```php
<?php
    $root = json_decode( file_get_contents( "hoge.json" ), true );
    printf( "name=%s, id=%d, enable=%s\n", $root["name"], $root["id"], $root["enable"] );
    foreach( $root["vehicles"] as $k => $v ) {
        echo $k, "\n";
        foreach( $v["parts"] as $p ) {
            echo $p, ", ";
        }
        echo "\n" . $v["topspeed"] . "\n";
    }
?>
```

# Ruby
```ruby
require 'json'

root = JSON.parse( File.open( "hoge.json" ).read )
printf "name=%s, id=%d, enable=%s\n", root["name"], root["id"], root["enable"]
root["vehicles"].each { |k, v|
    puts k
    v["parts"].each { |part|
        printf "%s, ", part
    }
    printf "\n%s\n", v["topspeed"]
}
```

# Kotlin
```kotlin
import java.io.*
import java.math.*
import com.fasterxml.jackson.databind.*
import com.fasterxml.jackson.annotation.*

@JsonIgnoreProperties(ignoreUnknown=true)
class Hoge {
    lateinit var name: String
             var id: Int = 0
             var enable: Boolean = false
    @JsonIgnoreProperties(ignoreUnknown=true)
    class Vehicle {
        lateinit var parts: List<String>
        lateinit var topspeed: BigDecimal
    }
    lateinit var vehicles: Map<String, Vehicle>
}

fun main( args: Array<String> ) {
    val path = "hoge.json"

    val hoge = ObjectMapper().readValue( File( path ), Hoge::class.java )

    println( "name=${hoge.name}, id=${hoge.id}, enable=${hoge.enable}" )

    hoge.vehicles.forEach { k, v ->
        println( k )
        v.parts.forEach {
            print( "${it}, " )
        }
        println( "\n${v.topspeed}" )
    }

}
```

# Go
```go
package main

import (
    "encoding/json"
    "io/ioutil"
    "fmt"
    "log"
)

type Vehicle struct {
    Parts       []string    `json:"parts"`
    TopSpeed    float64     `json:"topspeed"`
}

type Hoge struct {
    Name        string  `json:"name"`
    Id          int     `json:"id"`
    Enalbe      bool    `json:"enable"`
    Vehicles    map[string]Vehicle  `json:"vehicles"`
}

func main() {
    log.SetFlags(log.Llongfile)

    var path string
    path = "hoge.json"

    bytes, err := ioutil.ReadFile( path )
    if err != nil {
        log.Fatal( err )
    }

    var hoge Hoge
    if err := json.Unmarshal( bytes, &hoge ); err != nil {
        log.Fatal( err )
    }

    fmt.Printf( "name=%s, id=%d, enable=%v\n", hoge.Name, hoge.Id, hoge.Enalbe )
    for key, vehicle := range hoge.Vehicles {
        fmt.Println( key )
        for _, part := range vehicle.Parts {
            fmt.Print( part + ", " )
        }
        fmt.Printf( "\n%f\n", vehicle.TopSpeed )
    }

}
```