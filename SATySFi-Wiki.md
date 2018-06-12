**皆で一緒にサティスファイ！**

えっ、Macrodown……？ 何ソレ？

## インストール

**現時点で有効な**インストール手順を示します。

### Linux

### Mac

### Windows

おとなしく[SATySFi for Windows](http://qnighy.hatenablog.com/entry/2018/03/18/220000)を利用しましょう。

## 最初の一歩

### はじめてのSATySFi

動作テストを兼ねて、簡単な文書をコンパイルしてみます。

hello.saty

```text
@require: stdja
StdJa.document (|
  title = {はじめての\SATySFi;};
  author = {オレオレ};
  show-title = true;
  show-toc = false;
|) '<
  +p {
    私と一緒にサティスファイ！
  }
>
```

```console
# satysfi hello.saty
 ---- ---- ---- ----
  target file: 'hello.pdf'
  dump file: 'hello.satysfi-aux' (will be created)
  parsing 'hello.saty' ...
  parsing 'stdja.satyh' ...
...(中略)...
 ---- ---- ---- ----
  reading 'hello.saty' ...
  type check passed. (document)
 ---- ---- ---- ----
  evaluating texts ...
  evaluation done.
 ---- ---- ---- ----
  breaking contents into pages ...
  all cross references were solved.
 ---- ---- ---- ----
  embedding fonts ...
 ---- ---- ---- ----
  writing pages ...
 ---- ---- ---- ----
  output written on 'hello.pdf'.
```

### デモ文書(demo.saty)をコンパイルする

demo.satyをコンパイルするための手順を示します。

## オンラインでSATySFi

  * [SATySFi Playground](http://satysfi-playground.tech/) (@pandaman64)

## 学習用資料

### 公式ドキュメント

### その他

## 大喜利
