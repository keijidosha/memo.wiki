## annotation

* Json の項目名を別名にする  
(例) Java: itemId ==> Json: itemid
  ```
  import com.fasterxml.jackson.annotation.JsonProperty

  class Item {
      @JsonProperty( "itemid" )
      var itemId: String
  }
  ```
* Json を読み込む時、Json に存在しない項目は無視する(エラーにしない)  
  ```
  import com.fasterxml.jackson.annotation.JsonIgnoreProperties

  class Item {
      var id: String
      var name: String
      @JsonIgnoreProperties( ignoreUnknown=true )
      var remark: String?
  }
  ```
* null の場合は出力(シリアライズ)に含めない  
  ```
  import com.fasterxml.jackson.annotation.JsonInclude

  class Item {
      var id: String
      var name: String
      @JsonInclude( value = JsonInclude.Include.NON_NULL )
      var remark: String?
  }
  ```
