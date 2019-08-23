**皆で一緒にサティスファイ！**

## インストールする
SATySFiはLinux/macOS/Windows等のOSにインストールできます。
  * [[インストール]]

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
$ satysfi hello.saty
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

最初の文書が無事コンパイルできました。次は、SATySFiプロジェクトが用意しているデモ文書をコンパイルしてみましょう。

  * [[デモ文書をコンパイルする]]


## パッケージ

  * [Steamer: presentation in SATySFi](https://github.com/konn/satysfi-steamer) (@konn)
      * [SATySFiを使ってみた](https://konn-san.com/math/tateyama-18-satysfi.pdf)
  * [SATySFi's package（stjarticle）](https://github.com/puripuri2100/stjarticle) (@puripuri2100)
      * [SATySFiの新しい"documentclass"を作ってみた](https://qiita.com/puripuri2100/items/ae99f8f66e6ec89b426a) (Qiita:puripuri2100)
  * [Math matrix library for SATySFi](https://github.com/nekketsuuu/satysfi-matrix) (@nekketsuuu)
      * [SATySFi 0.0.3 で行列を組版してみた](https://nekketsuuu.github.io/entries/2018/10/12/satysfi-matrix.html)
  * [ExDesignクラス](https://github.com/puripuri2100/exdesign)
      * [SATySFiでカスタマイズが容易なクラスファイルを作成した](https://qiita.com/puripuri2100/items/519e5364297446b7071a)
  * [regexpパッケージ](https://github.com/hanachin/satysfi-examples/blob/master/regexp.satyh)
      * [Release Regexp正規表現（しなさい）](https://github.com/hanachin/SATySFiAdventCalendar2018/releases/tag/20181207)
  * [satysfi-lib](https://github.com/nyuichi/satysfi-lib)
      * 標準ライブラリにない汎用関数などを集めたパッケージ
  * [satysfi-zrbase](https://github.com/zr-tex8r/satysfi-zrbase)
      * SATySFiでのプログラミングをもっと快適にするためのパッケージ集
  * [SATySFi-fonts-theano](https://github.com/na4zagin3/SATySFi-fonts-theano)
      * ギリシャ文字やキリル文字に対応するフォントのパッケージ（要[パッケージマネージャ Satyrographos](https://github.com/gfngfn/SATySFi/wiki/Satyrographos)）

## 学習用資料

※以下の記事にも情報がよくまとめられています。

  * [SATySFiに関すること]（Qiita:puripuri2100）
  * [SATySFi My Soul] (@nekketsuuu)

[SATySFiに関すること]: https://qiita.com/puripuri2100/items/a63e0c48f245dfcb0446
[SATySFi My Soul]: https://nekketsuuu.github.io/satysfi-my-soul/

### The SATySFibook（公式マニュアル）

SATySFiの公式のマニュアルは『The SATySFibook』という書籍です。

現在、オンラインショップの「[BOOTH]」にて販売されています。

  * [The SATySFibook - gfnbooth]（BOOTH:gfnbooth）

**電子書籍版(PDF)が公開されました！** 詳細は以下のページをご覧ください。

  * [[The SATySFi​book Web公開版 第1版]]

[BOOTH]: https://booth.pm/ja
[The SATySFibook - gfnbooth]: https://booth.pm/ja/items/1046747
[技術書典｜ヤバイテックトーキョー]: https://techbookfest.org/event/tbf05/circle/26720001

### その他の公式ドキュメント

レポジトリにあるテキスト文書：

  * [README-ja](/gfngfn/SATySFi/blob/master/README-ja.md)／[README](/gfngfn/SATySFi/blob/master/README.md)
  * [使用方法](/gfngfn/SATySFi/blob/master/memo-ja-how-to-use.md)
  * [CHANGELOG](/gfngfn/SATySFi/blob/master/CHANGELOG.md)

レポジトリの`doc/`以下にあるSATySFi文書：  
※[y-yu氏のレポジトリ][y-yu/SATySFi-docs]で組版されたPDF文書を見ることができます。

  * doc-lang.saty： SATySFi言語仕様
  * doc-primitives.saty： SATySFiの基本型とプリミティヴ
  * math1.saty： Math Test

[y-yu/SATySFi-docs]: https://github.com/y-yu/SATySFi-docs

### このWikiのページ

  * [[SATySFiコマンド一覧（仮）]]
  * [[コマンドライン書式]]
  * [[SATySFiによるMarkdown文書からのPDF出力]]
  * [[SATySFiのテキスト出力モードのプロトタイプ]]
  * [[PDFハイパーリンク]]
  * [[SATySFiに多段階計算を入れる構想]]

### その他の文献

  * [SATySFi構文メモ (2018/02/23)](https://gist.github.com/qnighy/951d1ee5a7ee7c8f95bb323e881eaf8a) (GIst:@qnighy)
  * [【2017年度未踏／No.2】型による静的検証能力の高い組版システムの開発](https://www.youtube.com/watch?time_continue=1&v=VPJCneHFyNM) (YouTube:ipajp)
  * [SATySFiの可換図式パッケージの使い方](http://youz.hatenablog.com/entry/2018/12/11/000000)  
    標準のcdパッケージの解説。
  * [SATySFiでフォントを変更する方法](https://qiita.com/puripuri2100/items/e2241588c26d3c5e2ae7)

## いろいろやろうぜ／大喜利

  * [SATySFi Advent Calendar 2018](https://adventar.org/calendars/3418)
      * [Herokuでも元気に動くSATySFi](https://github.com/hanachin/SATySFiAdventCalendar2018/releases/tag/20181202.0)
      * [SATySFi でイオニア式記数法](https://qiita.com/na4zagin3/items/ae566b888f9a980fc34b)
      * [SATySFiで数式を生成する ～アッカーマン関数編～](http://youz.hatenablog.com/entry/2018/12/06/000000)
      * [SATySFiで数式を生成する ～ラムダ計算編～](http://youz.hatenablog.com/entry/2018/12/13/232909)
      * [SATySFiの標準クラスで長いタイトルを無事に出力する（アレな）方法](https://qiita.com/zr_tex8r/items/b8bcee6d2aff8bee5a12)
      * [SATySFiでお絵描き](http://youz.hatenablog.com/entry/2018/12/16/000000)
      * [SATySFiでテントを描くコマンド作った](http://youz.hatenablog.com/entry/2018/12/20/000000)
      * [SATySFiで複数行コメントの簡単な実現方法について](https://qiita.com/mumum/items/5b9892c4d29594bb75a9)
      * [SATySFiでTeX関係のロゴ](https://qiita.com/puripuri2100/items/9aac293423fdf48e63eb)
      * [SATySFiで素敵な文字を出力する](https://qiita.com/zr_tex8r/items/56dee4364b05974d7a54)
      * [SATySFi で文書作成が容易なクラスファイルを作成した（※ただし画期的）](http://d.hatena.ne.jp/zrbabbler/20181218/1545123628)
      * [SATySFi で文書作成が容易なMarkdown用のクラスファイルを作成した（※ただし画期的）](https://puripuri2100.hatenablog.com/entry/2018/12/25/000805)
  * [SATySFiでgrassインタプリタできた](https://twitter.com/Yubeshi/status/992644852754989056)
      * [youz/grasses/SATySFi](https://github.com/youz/grasses/tree/master/SATySFi) (@youz)
  * [チョットSATySFiで文書を作ってみた](http://d.hatena.ne.jp/zrbabbler/20180211/1518303817)
  * [今日はアレの日！](http://d.hatena.ne.jp/zrbabbler/20180314/1520982097)

## コミュニティ

  * [Slack](https://satysfi.slack.com)  
   参加はこちら→[参加可能な招待リンク](https://join.slack.com/t/satysfi/shared_invite/enQtNzE2NDIyNzM4NDE3LTljYTcwYjlkMjY3MjgwZmVjOTI5NTFlNDE1MmU5ODkyODhhYjVjODk2YzkwM2FkNTNhYjI0MDIzMjdmMTIyNTU)
   もしくは、[puripuri2100のTwitter](https://twitter.com/puripuri2100)のDMにメッセージを送ってください
