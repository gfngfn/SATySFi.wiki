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

 * SATySFiのファイルをダウンロードして解凍します。
 * satysfi-logo.jpgファイルを用意してdemoフォルダーに入れます。
 * コンパイルします。

```console
# satysfi demo.saty
 ---- ---- ---- ----
  target file: 'demo.pdf'
  dump file: 'demo.satysfi-aux' (will be created)
  parsing 'demo.saty' ...
  parsing 'stdjabook.satyh' ...
...(中略)...
 ---- ---- ---- ----
  reading 'demo.saty' ...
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
  output written on 'demo.pdf'.
```

## オンラインでSATySFi

  * [SATySFi Playground](http://satysfi-playground.tech/) (@pandaman64)

## パッケージ

  * [Steamer: presentation in SATySFi](https://github.com/konn/satysfi-steamer) (@konn)
      * [SATySFiを使ってみた](https://konn-san.com/math/tateyama-18-satysfi.pdf)
  * [SATySFi's package（stjarticle）](https://github.com/puripuri2100/stjarticle) (@puripuri2100)
      * [SATySFiの新しい"documentclass"を作ってみた](https://qiita.com/puripuri2100/items/ae99f8f66e6ec89b426a) (Qiita:puripuri2100)
  * [Math matrix library for SATySFi](https://github.com/nekketsuuu/satysfi-matrix) (@nekketsuuu)
      * [SATySFi 0.0.3 で行列を組版してみた](https://nekketsuuu.github.io/entries/2018/10/12/satysfi-matrix.html)

## 学習用資料

### 公式ドキュメント

### その他

  * [SATySFi構文メモ (2018/02/23)](https://gist.github.com/qnighy/951d1ee5a7ee7c8f95bb323e881eaf8a) (GIst:@qnighy)
  * [【2017年度未踏／No.2】型による静的検証能力の高い組版システムの開発](https://www.youtube.com/watch?time_continue=1&v=VPJCneHFyNM) (YouTube:ipajp)

## 大喜利

  * [SATySFiでgrassインタプリタできた](https://twitter.com/Yubeshi/status/992644852754989056)
      * [youz/grasses/SATySFi](https://github.com/youz/grasses/tree/master/SATySFi) (@youz)
  * [チョットSATySFiで文書を作ってみた](http://d.hatena.ne.jp/zrbabbler/20180211/1518303817)
  * [今日はアレの日！](http://d.hatena.ne.jp/zrbabbler/20180314/1520982097)
