## Optional\<Wrapped\>型
値が存在するか空のいずれかを表す型。
変数を宣言するときに、変数の型に`?演算子`を付ける。
* `Optional<Int>`や`Optional<String>`のように、Wrappedに具体的な型を指定して使用
* `Wrapped?`というシンタックスシュガーとなっているので、`Optional<Int>`は`Int?`と同じ。

## Optional\<Wrapped\>型のアンラップ
Optional\<Wrapped\>型の値からWrapped型の値を取り出すことを`アンラップ`という。  
アンラップには次の3つの方法がある。
* オプショナルバインディング（optional binding）
* ??演算子（Nil-Coalescing Operator）
* 強制アンラップ（forced unwrapping）
### オプショナルバインディング（optional binding）
`if-let`文を使ってWrapped型の値を取り出す方法。
```Swift
if let 定数名 = Optional<Wrapped>型の値 {
    値が存在する場合に実行する文
}
```
### ??演算子（Nil-Coalescing Operator） 
Coalescingの読み方（コアレシン）  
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
## 値を取り出す方法の使い分け
通常はオプショナルバインディングや??演算子を使って値を取り出すのがよい。強制アンラップやImplicitlyUnwrappedOptional\<Wrapped\>型は、シンプルなコードで値を取り出すことができるが、値が存在せずnilだった場合は実行時エラーとなるため、値が確実に存在する場合や意図的な実行時エラーを起こす場合以外での利用は避けたほうがよい。

#### 参考
http://qiita.com/YusukeHosonuma/items/f6b1e9320e375e678da9

## Optional\<Wrapped\>型を利用すべきとき
常にすべてのプロパティをOptional\<Wrapped\>型で宣言すれば、予期せぬnilアクセスで実行時エラーとなることを回避できるため安全ではあるが、無駄なnilチェックなどが必要となり冗長なコードになってしまう。  
基本的に値の不在が想定される場合にのみ使用するのがよい。

例：サーバからのJSONレスポンスからHumanインスタンスを生成する例で、idとnameの値は必須だが、emailは必須ではないという仕様で設定する場合

### idとnameがOptional<Wrapped>型なのでコンパイルエラーになる例
jsonの型は[String : Any]型のため、必ず指定したキーに対して想定した型の値が存在するかはわからないため、as演算子によってダウンキャストが必要だが、idとnameはOptional\<Wrapped\>型で宣言さていないためコンパイルエラーとなる。
```Swift
struct Human {

    let id: Int
    let name: String
    let email: String?
    
    init(json: [String : Any]) {
        id = json["id"] as? Int
        name = json["name"] as? String
        email = json["email"] as? String
    }
}
```
### すべてのプロパティをOptional<Wrapped>型で宣言した例
コンパイルエラーにはならないが、idやnameも使用するたびに値が存在するかチェックする必要があるため、idとnameの値は必須とする仕様とも異なり、冗長なコードにもなってしまう。
```Swift
struct Human {

    let id: Int?
    let name: String?
    let email: String?
    
    init(json: [String : Any]) {
        id = json["id"] as? Int
        name = json["name"] as? String
        email = json["email"] as? String
    }
}

let json: [String : Any] = [
    "id": 1,
    "name": "Taro"
]

let human = Human(json: json)

if let id = human.id, let name = human.name {
    print("id:\(id), name:\(name)")
} else {
    print("invalid json")
}
```
### 改善例
jsonからの値の取り出しに失敗した場合はインスタンス化自体の失敗とし、仕様通りのプロパティの宣言にすることで、インスタンスの利用を安全かつ簡潔にできる。
```Swift
struct Human {
    
    let id: Int
    let name: String
    let email: String?
    
    init?(json: [String : Any]) {
        guard let id = json["id"] as? Int, let name = json["name"] as? String else {
            return nil
        }
        self.id = id
        self.name = name
        self.email = json["email"] as? String
    }
}

let json: [String : Any] = [
    "id": 1,
    "name": "Taro"
]

if let human = Human(json: json) {
    print("id:\(human.id), name:\(human.name)")
} else {
    print("invalid json")
}
```
## ImplicitlyUnwrappedOptional\<Wrapped\>型を利用すべきとき
### 初期化の時だけ値が決まっておらず、値を利用するときは必ずnilではない場合
```Swift
@IBOutlet weak var button: UIButton!
```
このbuttonプロパティは、これを所有する型がインスタンス化されるタイミングでは値が入っていないが、そのあとにStoryboardから生成された値が必ず設定されるため、ImplicitlyUnwrappedOptional\<Wrapped\>型となっている。もし、これがOptional\<Wrapped\>型の場合は、値へアクセスするたびにオプショナルバインディングや強制アンラップなどが必要になる。

### サブクラスの初期化より前にスーパークラスの初期化が必要な場合
Swiftでは、スーパークラスのイニシャライザを呼び出す前にサブクラスのプロパティを初期化しておく必要があるため、サブクラスのプロパティをImplicitlyUnwrappedOptional\<Wrapped\>型で宣言することで、スーパークラスの初期化時にはnilとなり、それ以降では値が代入される。
```Swift
class SuperClass {
    var valueA: Int = 1
}

class SubClass : SuperClass {
    var valueB: Int! // ImplicitlyUnwrappedOptional<Wrapped>型で宣言する
    
    override init() {
        super.init()  // スーパークラスの初期化
        valueB = valueA + 1  // サブクラスのプロパティの初期化
    }
}

SubClass().valueA  // 出力結果：1
SubClass().valueB  // 出力結果：2
```
