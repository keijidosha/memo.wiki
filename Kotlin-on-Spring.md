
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

