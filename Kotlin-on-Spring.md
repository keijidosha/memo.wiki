
#### コンストラクター・インジェクション
普通にプライマリ・コンストラクターに必要なクラスをパラメーター指定すればよさそう。  
@Component を指定しておくと、自動的に @AutoWired してくれる?
```
import org.springframework.stereotype.Component

@Component
class HogeComponent(val repository: HogeRepository) {
    // 処理記述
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

