タプルでリテラル型の数値を使うときは、Swiftが値の型を自動的に選択する。  
以下の例で`150.0`を`150`に置き換えると、SwiftによってInt型が自動的に選択され、コンパイルエラーとなる。

```swift
import Foundation;

let tuple = (100, 150.0, "tuple test")

func useTuple(value: (Int, Double, String)) {
    print("first:\(value.0)");
    print("second:\(value.1)");
    print("third:\(value.2)");
}

useTuple(value: tuple)
```