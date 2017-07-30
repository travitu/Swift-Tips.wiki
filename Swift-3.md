## Optional\<Wrapped\>型のアンラップ
Optional\<Wrapped\>型の値からWrapped型の値を取り出すことを`アンラップ`という。  
アンラップには次の3つの方法がある。
* オプショナルバインディング（optional binding）
* ??演算子
* 強制アンラップ（forced unwrapping）
### オプショナルバインディング（optional binding）
`if-let`文を使ってWrapped型の値を取り出す方法。
```Swift
if let 定数名 = Optional<Wrapped>型の値 {
    値が存在する場合に実行する文
}
```
### ??演算子
`??演算子`を使って値が存在しない場合のデフォルト値を指定できる。
```Swift
let intValue: Int? = 1
let newIntValue = intValue ?? 2  // intValueの値は存在するので、出力結果：1
```
```Swift
let intValue: Int? = nil
let newIntValue = intValue ?? 2  // intValueの値はnilで存在しないので、出力結果：2
```
### 強制アンラップ（forced unwrapping）
`!演算子`を使ってOptional\<Wrapped\>型からWrapped型の値を取り出す方法。  
値が存在しない場合は実行時エラーになるので、値が必ず存在する箇所や意図的に実行時エラーを起こしたい箇所以外では使用しない方がよい。
```Swift
let a: Int? = 100
let b: Int? = 200
let result = a! + b! // 出力結果：300
```
## オプショナルチェイン（optional chaining）
アンラップをせずにWrapped型のプロパティやメソッドにアクセスする方法。  
Optional\<Wrapped\>型の式に`?`を書いて、Wrapped型のプロパティ名やメソッド名を記述する。  
オプショナルチェインは、Optional\<Wrapped\>型の変数や定数が`nil`だった場合は、`?`以降に記述したプロパティやメソッドへのアクセスは行われず`nil`が返る。
```Swift
let doubleValue = Optional(1.0)
let infiniteValue = doubleValue?.isInfinite  // 出力結果：Optional(false)
```
```Swift
var optionalValue = Optional("a")
optionalValue = nil
let result = optionalValue?.isEmpty  // 出力結果：nil
```
## ImplicitlyUnwrappedOptional\<Wrapped\>型　暗黙的に強制アンラップ
変数を宣言するときに、変数の型に`!演算子`を付ける方法。`IBOutlet`などで使わている。
Optional\<Wrapped\>型からWrapped型の値を取り出すには明示的にアンラップする必要があるが、`ImplicitlyUnwrappedOptional<Wrapped>型`は値へアクセスするときに**暗黙的に強制アンラップを行う**ため、nilを許容しつつもWrapped型と同様に扱える。シンプルに変数にアクセスできるが、値が存在せず`nil`だった場合は実行時エラーとなる。
```Swift
let a: Int! = 100
a + 2  // Int型と同様に演算可能
let b: Int! = nil
b + 3  // 実行時エラー
```
## Optional\<Wrapped\> と ImplicitlyUnwrappedOptional\<Wrapped\> の使い分け
通常はオプショナルバインディングや??演算子を使って値を取り出すのがよい。強制アンラップやImplicitlyUnwrappedOptional\<Wrapped\>型は、シンプルなコードで値を取り出すことができるが、値が存在せずnilだった場合は実行時エラーとなるため、値が確実に存在する場合や意図的な実行時エラーを起こす場合以外での利用は避けたほうがよい。

#### 参考
http://qiita.com/YusukeHosonuma/items/f6b1e9320e375e678da9


