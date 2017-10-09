# パーサーを組み立てる

独自のパーサーの組み立てのために取りうる方式として2つの選択肢があります：

* `Parsers`ユーティリティが提供する静的ファクトリーメソッドを使用する
* `Parser`・`ValParser<T>`抽象クラスの派生クラスを実装する

それぞれメリットとデメリットがあります。

`Parsers`ユーティリティは各種の`public static`なファクトリーメソッドを提供しています。このクラスは`import static`ステートメントとともに使用することをおすすめします。新しいクラス宣言・実装せず使用できるので導入の敷居は低いです。一方でパースに関連する定数や変数をカプセル化できない問題があります。これは最終的な生産性や品質に影響することでしょう。

`Parser`・`ValParser<T>`は`Parsers`が提供するのと同じ機能を持つ`protected`な（そして非`static`な）ファクトリーメソッドを提供しています。このクラスの派生クラスのコードは`import static`ディレクティブなしにこれらのメンバーにアクセスできます。`Parser`・`ValParser<T>`を継承することで独自の名前を持ち、パース処理に関連する定数や変数をカプセル化したパーサーを実装できます。加えて、完全独自の機能持つパーサーをゼロベースに組立てるのにも使用できます。

![クラス図](images/class-diagram-3.png)

## `Parser`・`ValParser<T>`の継承

そういうわけで、やや初期投資コストはかかりますが最終的に得るところの多い、`Parser`・`ValParser<T>`抽象クラスの派生クラスを実装する方式をベースに以降の説明をします。

`Parser`はパースの成否のみを返し値のキャプチャを行わないパーサーです。一方、`ValParser<T>`は値のキャプチャも行うパーサーで型パラメータはこの値の型を表します。一般にパーサーを実装する場合は後者の派生型として実装することの方が多いでしょう。

`Parser`で宣言されている主なメンバー：

シグネチャ|戻り値|説明
---|---|---
`parse(String)`|`Result`|パース処理を実行する具象メソッド。
`parse(TextReader)`|`Result`|パース処理を実行する具象メソッド。
`parse(Context)`|`Result`|パース処理を実行する具象メソッド。
`doParse(Context)`|`ResultCore`|`parse(...)`から呼び出される抽象メソッド。パーサー実装者はこのメソッドを実装しなくてはならない。
`success()`|`ResultCore`|`doParse(...)`実装コードのためのヘルパーメソッド。
`failure(String)`|`ResultCore`|同上。

`ValParser<T>`で宣言されている主なメンバー：

シグネチャ|戻り値|説明
---|---|---
`parse(String)`|`ValResult<T>`|パース処理を実行する具象メソッド。
`parse(TextReader)`|`ValResult<T>`|パース処理を実行する具象メソッド。
`parse(Context)`|`ValResult<T>`|パース処理を実行する具象メソッド。
`doParse(Context)`|`ValResultCore<T>`|`parse(...)`から呼び出される抽象メソッド。パーサー実装者はこのメソッドを実装しなくてはならない。
`<T>success(T)`|`ValResultCore<T>`|`doParse(...)`実装コードのためのヘルパーメソッド。
`<T>failure(String)`|`ValResultCore<T>`|同上。

これら以外に多くのファクトリーメソッドが提供されていますが、それについて知りたい場合は[ファクトリーメソッド](Factory-Methods.md)のページを参照してください。

まずは`"hello"`というキーワードを読みとるパーサーを作ってみます：

```java
// "hello"という文字列にマッチするパーサー
class HelloParser extends ValParser<String> {
	private final ValParser<String> _hello;
	HelloParser() {
		// - keyword(...)はValParser<T>が提供するprotectedなファクトリーメソッド。
		//   その名の通りあるキーワードにマッチするParserの派生型を生成する。
		// - val()はParser派生型をValParser<T>派生型に変換する。
		// - then(...)はレシーバのパーサーと引数のパーサーを連結してシーケンスを構成する。
		// - eof()もValParser<T>が提供するprotectedなファクトリーメソッド。入力データソースの末尾にのみマッチする。
		//   こうしてあえてEOFまで読み取ることを指定しない場合、パーサーは入力データソースにおいて
		//   条件に適合する部分まで読み進めて、それ以降の「まだパースしていない残りの部分」について関知せず結果を返す。
		//   例えばこの例では"hello"という文字列だけでなく"hello "や"hellox"といった文字列でもパース成功となる。
		_hello = keyword("hello").val().then(eof());
	}
	@Override
	protected ValResultCore<String> doParse(Context ctx) throws IOException {
		// - パーサーを実装するにはValParser<T>やParserで宣言された
		//   抽象メソッドdoParse(...)を実装する必要がある。
		// - この例では親クラスが宣言するメソッドにより組み立てたパーサーを内部的に利用しているが、
		//   完全にカスタムメイドのパース処理の実装を行うことも可能。
		// - Contextは入力データソースのTextReaderへのアクセスやデバッグログの出力機能などを提供するオブジェクト。
		//   この例ではそのまま内部パーサーの引数として引き渡している。
		return _hello.parse(ctx);
	}
}
```

クラスやメソッドの宣言から、`ValParser<T>`を継承・拡張する`HelloParser`は結果型として`String`を宣言するパーサーであることがわかります。
このクラスはベースクラスで抽象的に宣言されたメソッド`doParse(...)`を実装しています。
その内部ではベースクラスで宣言・実装されたファクトリーメソッド`keyword(String)`を使用して
`"hello"`というキーワードにマッチするパーサーを生成しています。
`keyword`以外にも多くの`protected`なファクトリーメソッドが提供されています（[ファクトリーメソッド](Factory-Methods.md)）。

戻り値型の宣言には `ValResultCore<String>` クラスが使用されています。
`ValResultCore<T>`は`ValResult<T>`からパース開始・終了の文字位置を示すプロパティを除去したものです。
`ValParser<T>.parse(...)`メソッドは、派生クラスで実装された`doParse(...)`が返した`ValResultCore<T>`に、
パース前後の文字位置情報を付与した`ValResult<T>`を呼び出し元に返します。

注意すべき点は、各種ファクトリーメソッドが返すパーサーはそのほとんどが
値のキャプチャを行わないパーサー `Parser`（型パラメータがない）のインスタンスであるということです。
これらのパーサーは例えば上記の例のように特定のキーワードをパースするものであったり、
特定の文字クラスに属する文字のシーケンスをパースするものであったりしますが、
いずれにせよパース成否に関わらず値のキャプチャを行いません。
パース結果を示すクラス`Result`（これにも型パラメータがない）はパースが成功したのか失敗したのかを示すだけです。

これらのパーサーが読み取った結果をキャプチャし、読み取られた値にアクセスしたい場合、
`val()`を呼び出して`String`型の値をキャプチャするパーサーに変換するか、
`map<T>(Function<String, T>)`を呼び出して任意の型をキャプチャするパーサーに変換するかします。
変換後のパーサーはパース結果として`ValResult<T>`を返します。
`ValResult<T>.value()`はキャプチャした値を返します。

ではこのパーサーを実行してみましょう。JUnitのアサーションでパース結果をチェックしています：

```java
// パーサーをインスタンス化
final HelloParser hello = new HelloParser();

// 正常系
// - HelloParserはValParser<T>の派生型なのでパース結果としてValResult<T>を返す。
// - "hello"という文字列のパースは成功し、キャプチャ結果を文字列として取得できる。
final ValResult<String> result1 = hello.parse("hello");
assertThat(result1.isSuccessful(), is(true));
assertThat(result1.value(), is("hello"));

// 異常系1
// - "hallo"という文字列のパースは失敗し、期待した文字が現れなかった旨のメッセージを取得できる。
final ValResult<String> result2 = hello.parse("hallo");
assertThat(result2.isSuccessful(), is(false));
assertThat(result2.message(), is("'e'(101) expected but 'a'(97) found."));

// 異常系2
// - "hello "という文字列のパースは失敗し、EOFに到達しなかった旨のメッセージが取得できる。
final ValResult<String> result3 = hello.parse("hello ");
assertThat(result3.isSuccessful(), is(false));
assertThat(result3.message(), is("EOF expected but ' '(32) found."));
```

`ValResult<T>`で宣言されている主なメンバー：

シグネチャ|戻り値|説明
---|---|---
`isSuccessful())`|`boolean`|パースの成否を示す。
`value()`|`T`|キャプチャした値。パース失敗時は`null`を返す。
`message()`|`String`|パース失敗の理由を示すメッセージ。パース成功時は`null`を返す。
`<U>map(Function<T,U>)`|`ValReult<U>`|キャプチャした値に関数を適用する。パース失敗時は何もしない。
`ifSuccessful(Consumer<T>)`|`void`|キャプチャした値を引数にアクションを実行する。パース失敗時は何もしない。

## 完全独自のパーサー

ところで先程の例ではすべてをレディメイドのパーサーにより行っています。
しかしもちろん完全に独自のロジックでパースを行うパーサーを組み立てることもできます。
そのような場合は`doParse(Context)`にパースのロジックを記述します：

```java
class CustomParser : ValParser<String> {
	@Override
	protected ValResultCore<String> doParse(Context ctx) {
		// ...ここに独自のパースロジック...
		// ...inputから文字を読み、何かしらのチェックや変換を行う...

		// パースの結果を呼び出し元に返す
		return success(value);
	}
}
```

今更の説明ですが`TextReader`は`java.io.Reader`を大幅に機能拡張したクラスです。
このクラスは`mark/reset/unmark`という一連のメソッドで読み込みのUNDOをサポートし、
`capture()`メソッドで直近`mark`した文字位置から現在の文字位置までの文字列の取得をサポートします。

独自のパーサーを実装する場合この`Reader`からいくばくかの文字を読み取って、
その内容に応じて何かしらのチェックや変換の処理を行うことになるでしょう。
その上でパース結果を`ValResultCore<T>`クラスでラップして呼び出し元に返します。
このクラスのインスタンスを得るための手段として`ValParser<T>`は`success/failure`という2つのメソッド
およびそのオーバーロードを提供しています。

独自のパーサーを実装する際にとくに注意すべき点として、以下の原則にしたがってください。
これらが守られない場合、パーサーコンビネーターのパーサーコンビネーターたる所以である「コンビネーション」が破綻します：

* `doParse(...)`メソッドは原則として例外スローを行ってはなりません。
* 正常・異常を問わずこのメソッド内で起こったことはすべて`ResultCore`もしくは`ValResultCore<T>`を通じて呼び出し元に通知される必要があります。

## 順序 `then(...)`

例えばあるキーワードのあとに別のあるキーワードが続くとか、
ある文字のあとにある文字クラスに属する文字の並びが続くとかのシーケンスを表現する（それらにマッチするパーサーを組み立てる）には、
`then(...)`メソッドのオーバーロードを使用します：

```java
final Parser hello = keyword("hello");
final Parser world = keyword("world");

// パターンA： Parser & Parser -> Parser
// 値を返さないパーサー同士の連結結果は。同じく値を返さないパーサーとなる。
final Parser helloWorld = hello.then(world);
assertTrue(helloWorld.parse("helloworld ").isSuccessful());
assertFalse(helloWorld.parse("hello world").isSuccessful());

// パターンB： ValParser<String> & Parser -> ValParser<String>
// 値を返すパーサー（左辺）と値を返さないパーサー（右辺）の連結結果は、
// 値（左辺のパーサーが読み取ったもの）を返すパーサーとなる。
final ValParser<String> helloWorld2 = hello.val().then(world);
assertThat(helloWorld2.parse("hello world").value(), is(nullValue()));
assertThat(helloWorld2.parse("helloworld ").value(), is("hello"));

// パターンC： Parser & ValParser<String> -> ValParser<String>
// 値を返さないパーサー（左辺）と値を返すパーサー（右辺）の連結結果は、
// 値（右辺のパーサーが読み取ったもの）を返すパーサーとなる。
final ValParser<String> helloWorld3 = hello.then(world.val());
assertThat(helloWorld3.parse("hello world").value(), is(nullValue()));
assertThat(helloWorld3.parse("helloworld ").value(), is("world"));

// パターンD： ValParser<String> & ValParser<String> -> ValParser<Tuple2<String,String>>
// 値を返すパーサー（左辺）と値を返すパーサー（右辺）の連結結果は、
// 値（双方のパーサーが読み取ったものを要素とするタプル）を返すパーサーとなる。
final ValParser<Tuple2<String, String>> helloWorld4 = hello.val().then(world.val());
assertThat(helloWorld4.parse("hello world").value(), is(nullValue()));
assertThat(helloWorld4.parse("helloworld ").value().item1(), is("hello"));
```

## 繰り返し `rep(...)`・`repMin(...)`

ある文字やキーワードの繰り返しを表現する（それらにマッチするパーサーを組み立てる）には、`rep`もしくは`repMin`のオーバーロードをを使用します：

```java
final Parser a = exact('a');
final Parser comma = exact(',');

// パターンA： 最小最大を指定した繰返し
final Parser min2Max3 = a.rep(2, 3);
assertFalse(min2Max3.parse("a___").isSuccessful());
assertTrue(min2Max3.parse("aa__").isSuccessful());
assertTrue(min2Max3.parse("aaaa").isSuccessful());// 3文字だけ読み取る

// パターンB： 厳密な回数を指定した繰返し
final Parser exactly2 = a.rep(2);
assertFalse(exactly2.parse("a___").isSuccessful());
assertTrue(exactly2.parse("aa__").isSuccessful());
assertTrue(exactly2.parse("aaaa").isSuccessful());// 2文字だけ読み取る

// パターンC： 0回以上の繰返し
final Parser gteZero = a.rep();
assertTrue(gteZero.parse("____").isSuccessful());
assertTrue(gteZero.parse("aaaa").isSuccessful());// 最後まで読み取る

// パターンD： n回以上の繰返し
final Parser gteOne = a.repMin(1);
assertFalse(gteOne.parse("____").isSuccessful());
assertTrue(gteOne.parse("aaaa").isSuccessful());// 最後まで読み取る

// パターンE： セパレータを伴う繰返し
// 最小最大指定、厳密な回数指定、そして0回以上とn回以上の繰返し
// いずれのrep(...)メソッドもセパレータを指定するオーバーロードを持つ。
final Parser sepComma = a.rep(comma);
assertTrue(sepComma.parse("a,a,a,b").isSuccessful());

// パターンF： リダクションを伴う繰返し
// ValParser.rep(...)が返すパーサーはリダクションをサポートしている。
// reduce(...)メソッドには1～3つの関数型インターフェースの引数をとるオーバーロードが存在する。
final ValParser<String> reduction = a.val().rep()
		.reduce(StringBuilder::new, // Supplier<T1>
				StringBuilder::append, // BiFunction<T1, T2, T1>
				StringBuilder::toString); // Function<T1, T3>
assertThat(reduction.parse("aaa_").value(), is("aaa"));
```

## オプション `opt()`

あるトークンが存在するケースとそうでないケースがあるという場合、`opt()`を使用します。
例によって`Parser#opt()`は`Parser`の派生クラスを返すため結果型なしですが、
`ValParser<T>.opt()`は`Parser<T>`の派生クラスを返すため結果型ありです。
ただし後者の場合でも対象のトークンの存否は実際にパースしてみないと確定しないため`ValParser<Optional<T>>`となります。
`parse(...)`は`ValResult<Optional<T>>`を返します：

```java
Parser a = exact('a');

// ValParser<T>.opt()が返すパーサーはValParser<Optional<T>>となる。
// （対照的にParser.opt()が返すパーサーはParserとなる。）
ValParser<Optional<String>> bOpt = exact('b').val().opt();
ValParser<Optional<String>> a_bOpt = a.then(bOpt);

// 存在すればその値をラップしたOptionalが返される。
ValResult<Optional<String>> result1 = a_bOpt.parse("abc");
assertTrue(result1.isSuccessful());
assertThat(result1.value().orElse("x"), is("b"));

// 存在しなければ空のOptionalが返される。
ValResult<Optional<String>> result2 = a_bOpt.parse("acd");
assertTrue(result2.isSuccessful());
assertThat(result2.value().orElse("x"), is("x"));
```

## いずれか `or(...)`

いくつかの選択肢のうちいずれか1つに該当するという場合、`or(...)`メソッドのオーバーロードを使用します：

```java
final Parser a = exact('a');
final Parser b = exact('b');
final Parser cd = charIn("cd");
final Parser abcd = a.or(b.or(cd));

assertTrue(abcd.parse("a___").isSuccessful());
assertTrue(abcd.parse("d___").isSuccessful());
assertFalse(abcd.parse("e___").isSuccessful());
```

## BOFとEOF `bof()`・`eof()`

`unclazz-parsec`のコンビネーターAPIで構築したパーサーは、
入力となるテキストのうち`TextReader`の現在の文字位置から条件にマッチする部分まで読み進めて、
そこでそれ以上は読み進めずに処理を終えます。

この通常の動作を変更し必ずデータソースの開始位置（BOF）にマッチするパーサーを構築するには`bof()`を使用します。
また必ずデータソースの終了位置（EOF）にマッチするパーサーを構築するには`eof()`を使用します。

```java
final Parser a = exact('a');
final Parser b = exact('b');
final Parser x = a.or(bof()).then(b).rep().then(eof());

// 'a'もしくはBOFで始まり、その後baba...と繰り返してEOFに至る文字列にのみマッチする
assertTrue(x.parse("abab").isSuccessful());
assertTrue(x.parse("babab").isSuccessful());
assertFalse(x.parse("abb").isSuccessful());

// パース開始時の文字位置が'a'でもBOFでもない場合は結果NG
final TextReader tr = TextReader.from("ababab");
tr.read(); // 文字位置が1前進し、残りの文字列は"babab"
assertFalse(x.parse(tr).isSuccessful());
```

## 先読み `lookahead(...)`

`lookahead(...)`を使用すると肯定先読みと否定先読みを実現できます。
引数で指定した元のパーサーがパース成功する状況でのみ`lookahead(...)`が返すパーサーもパース成功します。
しかし元のパーサーと異なってこのパーサーは文字位置を前進させません。
もちろんキャプチャされる文字列にもこの先読み部分は反映されません。

したがって、次に示すように`Then(...)`メソッドと組わせて、先読みを行うパーサーを構築できます
（`not(...)`ファクトリーメソッドと組み合わせれば否定先読みも実現できます）：

```java
final Parser p1 = keyword("hello").then(keyword("world"));
final Parser p2 = keyword("hello").then(lookahead(keyword("world")));

final Result p1Result1 = p1.parse("helloworld_");
final Result p2Result1 = p2.parse("helloworld_");
final Result p2Result2 = p2.parse("hello world_");

// パース成功となる文字列は単なるthen(...)の場合と同じ
assertTrue(p1Result1.isSuccessful());
assertTrue(p2Result1.isSuccessful());
assertFalse(p2Result2.isSuccessful());

// しかしlookahead(...)の場合パースした後の文字位置が異なってくる
assertThat(p1Result1.end().index(), is(10)); // 文字位置は'_'の位置
assertThat(p2Result1.end().index(), is(5)); // 文字位置は'w'の位置
```

## パース結果値の変換 `map(...)`

`map<U>(Function<T,U>)`を使用すると元になるパーサー（レシーバー）の読み取り結果に関数を適用し、
別の型の値に変換するパーサーを構築できます：

```java
final ValParser<String> binary = charIn("01").repMin(1).val();
final ValParser<Integer> binaryNum = binary.map(a -> Integer.parseInt(a, 2));

assertThat(binary.parse("1100").value(), is("1100"));
assertThat(binaryNum.parse("1100").value(), is(12));
```

元になるパーサーが失敗した場合には関数は呼び出されません。適用する対象の値が存在しないからです。

関数の中で例えば値の変換に失敗して例外がスローされた場合でも、
そのエラーメッセージが`ValResult<U>.message()`に反映されるだけで、パーサー外部への例外再スローは行われません。
これはパーサーを構成する個々のパーサーからの例外スローを許してしまうと、
パーサーコンビネーターとしての動作に支障をきたす可能性があるからです。
しかしときとして例外をパーサー外部でキャッチしたいケースがあるかもしれません。
この挙動は`map(...)`の第2引数に`true`をアサインすることで変更可能です。

## パース結果値からのパーサー構築 `flatMap(...)`

`map(...)`の例では元になるパーサーのパース結果から別のパース結果を作り出しました。
これをもう一歩進めてみます。
`flatMap<T,U>(Function<T,ValParser<U>>)`を使用すると元になるパーサーによるパース結果を使用して、
動的に別のパーサーを構築することができます。具体例を見てもらったほうが良いでしょう：

```java
// 後述のロジックで利用するフィールドとメソッド
final Parser lt = exact('<');
final Parser gt = exact('>');
ValParser<String> rightTag(String a) {
	return lt.then(exact('/').then(keyword(a).val())).then(gt);
}

// flatMapを利用して空のXMLタグをパースするロジック
ValParser<String> leftTag = lt.then(except('>').repMin(1).val()).then(gt);
ValParser<String> tag = leftTag.flatMap(this::rightTag);

assertThat(tag.parse("<a></a>").value(), is("a"));
assertThat(tag.parse("<a></b>").value(), is(nullValue()));
```

この例では`leftTag`のパース成功時のみ、パース結果であるタグ名の文字列が`rightTag`に渡され、
その値を使用して動的に構築されたパーサーがパースを試みます。

## バックトラックの無効化 `cut()`

先程、`or(...)`の例を見てもらいましたが、実は`or(...)`にはちょっとした問題があります。
左辺のパーサーが失敗したら右辺のパーサーへ（これが入れ子の`or()`場合はさらに第3・第4のパーサーが続く）、
というようにバックトラックが行われることで、結果としてパース失敗時のエラーメッセージが不親切なものとなってしまうのです。

これを解消するのが`cut()`メソッドの役割です。
「不親切な」メッセージとなる例と、その解決のために`cut()`を使用する例を続けて見てもらいましょう：

```java
// ケース1： もっともプリミティブなOR演算
// → バックトラックが効いてしまい、事実ではあるが不親切なエラーメッセージになってしまう。
Parser _true1 = keyword("true");
Parser _false = keyword("false");
Parser _trueOrFalse1 = _true1.or(_false);
assertThat(_trueOrFalse1.parse("troo").message(),
		is("'f'(102) expected but 't'(116) found."));//事実だが不親切なメッセージ

// ケース2： 明示的にcut()を使用してOR演算
// → 所定の位置までパース成功すると以後バックトラックが無効化されるので、より親切なエラーメッセージになる。
Parser _true2 = exact('t').cut().then(keyword("rue"));
Parser _trueOrFalse2 = _true2.or(_false);
assertThat(_trueOrFalse2.parse("troo").message(),
		is("'u'(117) expected but 'o'(111) found."));//より親切なメッセージ

// ケース3： keyword(...)の第2引数でcutIndexを指定してOR演算
// → keyword(...)パーサーの場合だけ使用できるショートカット。ケース2と同じ効果。
Parser _true3 = keyword("true", 1); // cutIndexを引数で指定
Parser _trueOrFalse3 = _true3.or(_false);
assertThat(_trueOrFalse3.parse("troo").message(),
		is("'u'(117) expected but 'o'(111) found."));

// ケース4： keywordIn(...)は自動的にcutIndexを算出する
// → この例の場合1文字目（'t'もしくは'f'）がパース成功となった時点で他の候補に有効なものがなくなる。
//    このため1文字目のパース成功とともに、自動的にバックトラックが無効化される。
Parser _trueOrFalse4 = keywordIn("true", "false");
assertThat(_trueOrFalse4.parse("troo").message(),
		is("'u'(117) expected but 'o'(111) found."));
assertThat(_trueOrFalse4.parse("folse").message(),
		is("'a'(97) expected but 'o'(111) found."));
```

## パース成功すなわち… `means(...)`

パース成功したときパースされた文字列ではなく、それが意味的に示すところの特定の値を返したいことがあるかもしれません。
このようなケースでは`means(...)`メソッドを使用します：

```java
ValResult<String> r = keyword("true").means("false").parse("true__");

assertThat(r.isSuccessful(), is(true));
assertThat(r.value(), is("false"));//キャプチャ値はあくまでも引数で指定された値
assertThat(r.end().index(), is(4));//文字位置はあくまでも元のパース結果に基づく
```

## パーサーはあとで調達… `lazy(...)`

パーサーを構築している時、その部品となるパーサーの初期化を遅らせたいことがあります。
これはパーサーの初期化に比較的大きなコストが必要とされるケースです。
あるいはコスト云々の問題ではなくとにかく今すぐ初期化するわけにはいかないということもあります。
これは再帰下降パーサーを組み立てており、パーサーAがパーサーBに依存し、パーサーBがパーサーCに依存し、
パーサーCがパーサーAに依存する・・・といった再帰－循環構造を実現したいケースです。
これらのケースでは`lazy(...)`ファクトリーメソッドを使用します：

```java
// パーサーを戻り値とするメソッド
Parser createHello() {
	return keyword("hello");
}

// lazy(...)を使用したロジック
Parser p = lazy(this::createHello);
Result r1 = p.parse("hello ");
Result r2 = p.parse("hallo ");

assertTrue(r1.isSuccessful());
assertFalse(r2.isSuccessful());
```

再帰の具体的な例については`src/test/java`配下に格納されている
`org.unclazz.parsec.sample`パッケージの`MathParser`や`JsonParser`を参照してみてください。
