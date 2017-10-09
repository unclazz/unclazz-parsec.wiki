# `TextReader`と`Context`

`TextReader`は`java.io.Reader`の派生型です。
`mark()`と`reset()`のメソッドをサポートするほか、
`capture()`によりマークした位置から現在の文字位置までの区間の文字列を取得する機能も提供します。

同クラスが提供する静的ファクトリーメソッドを使用して、
ファイル、ストリーム、`Reader`インスタンスそして文字列の各種データソースからインスタンスを生成できます。

`Context`は`Parser`および`ValParser<T>`の`parse(...)`メソッドの引数となるオブジェクトです。
`Context`はこれらのパーサーに対して、入力データソースである`TextReader`へのアクセスや、
デバッグのためのログ出力機能、空白文字などの自動スキップ機能を提供します。

![クラス図](images/class-diagram-2.png)
