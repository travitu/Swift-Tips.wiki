# REPL (Read-Eval-Print Loop)
XcodeにはSwiftコンパイラのコマンドライン向けインターフェースの`swift`コマンドや`swiftc`コマンドがインストールされており、このコマンドを使ってREPLの実行環境が利用できる。

## `$ swift`
Macのターミナルで`switf`コマンドに引数なしで実行すると`REPL`が起動し、次のようなメッセージが出る。
```
$ swift
Welcome to Apple Swift version 3.0.1 (swiftlang-800.0.58.6 clang-800.0.42.1). Type :help for assistance.
  1> 
```

REPLは1行プログラムを入力する毎に結果を出力する。
```
  1> var a = 123
a: Int = 123
```
SwiftのREPLは、先頭に`:`を付けるとREPLコマンドとして認識される。  
REPLを終了するコマンドは`:exit`
```
  2> :exit
```

### スクリプトを実行する
単体のswiftファイルをスクリプトとして実行できる。  
プログラムの実行開始位置をエントリポイントと言い、Swiftスクリプトはファイルの先頭がエントリポイントとなっている。
```Swift
let title = "Hello"
print(title)
```
このようなスクリプトをhello.swiftというファイル名で保存し、swiftコマンドで実行できる。
```
$ swift hello.swift
Hello
```
## `& swiftc`
swiftcコマンドはSwiftで書かれたプログラムをコンパイルし、実行ファイルを作成するコマンド。
```
$ swiftc hello.swift
$ ./hello
Hello
```


