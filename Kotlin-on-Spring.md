
#### コンストラクタ・インジェクション
普通にプライマリ・コンストラクタに必要なクラスをパラメータ指定すればよさそう。  
@Component を指定しておくと、自動的に AutoWired してくれる?
```
import org.springframework.stereotype.Component

@Component
class HogeComponent(val repository: HogeRepository) {
    // 処理記述
}
```

#### モデルを data class として作成する
コンストラクタのパラメーターにアノテーションを指定する場合は、フィールドに対するアノテーションであることを示すため @field を使う。  
Nullable であることを示すため、型指定に ? を付ける。  
=> Nullable でないと「NullPointerException: Parameter specified as non-null is null」というエラーがスローされる。
```
data class Person(
    @field: NotBlank
    @field: Size(max = 16)
    val name: String?,
    @field: Min(0)
    val age: Int?
)
```

#### モデルにPKなど自動採番するフィールドがあり、データ追加時に次のようにコンストラクタにパラメータ指定できない場合

```
var person = Person()
person.name = "太郎"
repository.save(person)
```

(案1) プライマリコンストラクタには普通にフィールドを宣言し、引数なしのセカンダリコンストラクタを用意してプライマリコンストラクタに null を渡す。
```
@Entity
data class Person(
    @field: Id
    @field: GeneratedValue
    var id: Long?,
    @field: NotBlank
    @field: Size(max = 16)
    var name: String?
) {
    constructor(): this(null, null)
}
```

(案2) data class をあきらめ、普通のクラスを用意する。
```
@Entity
class Person {
    @Id
    @GeneratedValue
    var id: Long? = null

    @NotBlank
    @Size(max = 40)
    var name: String? = null
}
```

#### Model.addAttribute() を map への代入のように書く。
Java で次のように書くところを
```
model.addAttribute("Persons", repository.findAll());
```
Kotlin で次のように書くには
```
model["comments"] = repository.findAll()
```
次のインポート文を追加する。
```
import org.springframework.ui.set
```

