Swiftのオープンソースプロジェクトには、以下のようなコンパイラやライブラリ群や開発ツールが含まれている。

# ライブラリ群
## Standard Library
数値や文字列などの基本的なデータ型や配列や辞書などのデータ構造を表す型が提供されている。これらを組込型といい、Standard Libraryに含まれているものはimport不要で常に利用できる。
## Core Library
非同期処理や通信、ファイル操作などの高いレベルの機能を提供するライブラリ。
* swift-corelibs-foundation  
多くのアプリケーションで必要となる機能を提供するライブラリ
* swift-corelibs-libdispatch   
マルチコアハードウェア上の並列処理を抽象化するライブラリ
* swift-corelibs-xctest  
ユニットテストのためのライブラリ

# 開発ツール
## Swift Package Manager
プログラムの配布や再利用を支援するためのツール。ビルド設定や依存パッケージを記述したマニフェストファイルを用意し、自動的に依存パッケージをダウンロードしてビルドし、利用可能にする。同様のツールとしては、すでにCocoaPodsやCarthageが普及している。
## LLDB debugger
LLDBはオープンソースのデバッガで、SwiftプロジェクトではSwiftに対応した開発を行っている。LLDBはSwiftのREPLの実装にも使われており、LLDBはREPLと同様に操作できる。

# Naming
ここをしっかり読む  
https://swift.org/documentation/api-design-guidelines/#naming
