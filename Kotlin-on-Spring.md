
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
