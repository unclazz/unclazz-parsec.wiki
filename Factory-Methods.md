# ファクトリーメソッド

`Parsers`・`Parser`・`ValParser<T>`は次のような一連のファクトリーメソッドをライブラリのユーザーに提供します（オーバーロードが存在するものなのなど、ここで紹介していないものもあります）。

シグネチャ|戻り値|説明
---|---|---
`exact(char)`|`Parser`|特定の1文字にマッチするパーサーを返します。
`except(char)`|`Parser`|特定の1文字 *以外* にマッチするパーサーを返します。
`charBetween(char,char)`|`Parser`|特定の範囲の文字にマッチするパーサーを返します。
`charsWhileIn(CharClass)`|`Parser`|特定の文字クラスに属する文字の並びにマッチするパーサーを返します。
`charsWhileBetween(char,char)`|`Parser`|特定の範囲の文字の並びにマッチするパーサーを返します。
`keyword(String)`|`Parser`|特定のキーワードにマッチするパーサーを返します。
`keywordIn(String[])`|`Parser`|特定のキーワード（複数）のうちいずれかにマッチするパーサーを返します。
`lazy(ParserFactory)`|`Parser<T>`|関数型インターフェース`ParserFactory`に適合するラムダ式もしくはメソッド参照が返すパーサーにパースを委譲します。主に再帰下降するパーサーを組み立てる際に使用します。
`<T>lazy(ValParserFactory<T>)`|`Parser<T>`|関数型インターフェース`ValParserFactory<T>`に適合するラムダ式もしくはメソッド参照が返すパーサーにパースを委譲します。主に再帰下降するパーサーを組み立てる際に使用します。
`lookahead(Parser)`|`Parser`|先読みのためのパーサーを返します。パーサーはパース成功しても文字位置を前進させません。
`lookahead(ValParser<T>)`|`Parser`|先読みのためのパーサーを返します。パーサーはパース成功しても文字位置を前進させません。
`not(Parser)`|`Parser`|パーサーの成否を反転したパーサーを返します。
`not(ValParser<T>)`|`Parser`|パーサーの成否を反転したパーサーを返します。
`<T>produce(T)`|`ValParser<T>`|いかなる状況でもパース成功し結果値として指定した値を返すパーサーを返します。
`bof()`|`Parser`|入力データソースのBOFにのみマッチするパーサーを返します。
`eof()`|`Parser`|入力データソースのEOFにのみマッチするパーサーを返します。
`space()`|`Parser`|空白文字（実際はASCIIコードポイント32以下のすべて）を読み飛ばすパーサーを返します。
