# 文字クラス

`Parsers`・`Parser`・`ValParser<T>`が提供するファクトリーメソッド`charIn(...)`や`charsWhileIn(...)`の引数型として`CharClass`というクラスが登場します。
このクラスは文字通り「文字クラス」を表すもので、複数の派生型を持っています。
これらの派生型のインスタンスは`CharClass`の静的ファクトリーメソッドから得られます。
アルファベットや数字や改行文字などいくつかの定義済み文字クラスは`CharClass`の静的プロパティから得られます。

## 静的ファクトリーメソッド

`CharClass`が提供する静的ファクトリーメソッドには次のようなものがあります。

### 集合の要素のうちいずれか `anyOf(...)`

`anyOf(...)`は文字の集合（`char[]`や`String`）を引数にとって、「集合の要素のうちいずれか」を表す文字クラスを返します。

```java
CharClass clazz = CharClass.anyOf('a', 'b', 'c'); // == anyOf("abc")
boolean result0 = clazz.contains('c'); // result0 == true.
boolean result1 = clazz.contains('d'); // result1 == false.
```

### 文字範囲に属するいずれか `between(...)`

`between(char, char)`は範囲の始点となる文字と終点となる文字を引数にとって、「文字範囲に属するいずれか」を表す文字クラスを返します。

```java
CharClass clazz = CharClass.between('a', 'c'); // == AnyOf("abc")
boolean result0 = clazz.contains('c'); // result0 == true.
boolean result1 = clazz.contains('d'); // result1 == false.
```

### まさにその文字 `exact(...)`

`exact(char)`は特定の1文字を引数にとって、「まさにその文字」を表す文字クラスを返します。

```java
CharClass clazz = CharClass.exact('a');
boolean result0 = clazz.contains('a'); // result0 == true.
boolean result1 = clazz.contains('b'); // result1 == false.
```

### 文字クラスに属さない `not(...)`

`not(CharClass)`は文字クラスを引数にとって、「その文字クラスに属さない文字」を表す文字クラスを返します。

```java
CharClass clazz = CharClass.not(CharClass.anyOf("abc"));
boolean result0 = clazz.contains('c'); // result0 == false.
boolean result1 = clazz.contains('d'); // result1 == true.
```

## 文字クラスの組み合わせ

ここまで文字クラスを作成する方法を見てきました。これらの文字クラスが提供するインスタンスメソッドを使用することで、文字クラスを組み合わせより複雑なクラスを構築することができます。

### 2つのクラスの統合 `union(...)`

`CharClass#union(...)`を使用することで、すでにある2つの文字クラスを統合した新しい文字クラスを作成することができます。

```java
CharClass clazz0 = CharClazz.anyOf("0123");
CharClass clazz1 = CharClazz.between('3', '6');
CharClass clazz2 = clazz0.union(clazz1); // == CharClazz.anyOf("0123456")
```

### 文字クラスへの要素追加 `plus(...)`

`CharClazz.plus(...)`を使用することで、すでにある文字クラスに要素を追加して新しい文字クラスを作成することができます。

```java
CharClass clazz0 = CharClazz.anyOf("0123");
CharClass clazz2 = clazz0.plus('4'); // == CharClazz.anyOf("01234")
```
