**皆で一緒にサティスファイ！**

えっ、Macrodown……？ 何ソレ？

## インストール

**現時点で有効な**インストール手順を示します。

### 手動でビルド（Linux／Mac）

OPAM（OCamlのパッケージマネージャ）を通してSATySFiをビルドします。

 1. 公式README-jaの「[OPAM を使ったインストール方法]」の節の手順に従って、SATySFiをビルドする。
 2. `~/.opam/4.06.0/share/satysfi`ディレクトリをそのまま`~/.satysfi/`にコピーする。

注意点：

  * v0.0.3からOPAMのv2.0が必要となります。
  * もし`opam init`においてシェル設定（`.profile`等）への書込を行わなかった場合、シェル起動ごとに``eval `opam env` ``の実行が必要です。

[OPAM を使ったインストール方法]: (https://github.com/gfngfn/SATySFi/blob/master/README-ja.md#opam-%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95)

### Homebrewでインストール（macOS）

```console
$ brew install --HEAD nyuichi/satysfi/satysfi
```

※既定（非`--HEAD`）ではv0.0.2がインストールされる。

### Debianパッケージ（Debian／Ubuntu）

  * [matsud224/satysfi-unofficial]（packageCloud:matsud224）

※v0.0.3。

[matsud224/satysfi-unofficial]: (https://packagecloud.io/matsud224/satysfi-unofficial)

### SATySFi for Windows

普通のWindowsデスクトップアプリのように「インストーラを実行してインストール」ができます。ただしバージョンが少し古いです。

  * [SATySFi for Windows]（qnighy）
      * [SATySFi for Windows を作った]

※v0.0.1以前の2018-07-01の版。

最新版を使いたい場合は以下の方法があります。

  * Windows Subsystem for Linux（WSL）上に構築したLinux環境に、通常通りSATySFiをインストールする。
  * Dockerを利用する。

[SATySFi for Windows]: (https://github.com/qnighy/satysfi-cross-windows)
[SATySFi for Windows を作った]: (https://qnighy.hatenablog.com/entry/2018/03/18/220000)

### Docker

  * [pandaman64/satysfi]（Docker Hub:pandaman64）

    ```text
    docker run --rm -it -v "(現在ディレクトリ):/home/opam/SATySFi" pandaman64/satysfi satysfi (引数...)
    ```

    ※v0.0.1。

  * [Docker container that can do SATySFi]（Gist:zr-tex8r）

    準備：ダウンロードしたDockerfileだけを置いたディレクトリに移動して、以下を実行してコンテナをビルドする。

    ```text
    docker build -t mysatysfi .
    ```

    後は次のコマンドでSATySFiを起動できる。

    ```text
    docker run --rm -it -v "(現在ディレクトリ):/home/opam/work" mysatysfi satysfi (引数...)
    ```

    ※ビルドした時点の最新版になる。

[pandaman64/satysfi]: (https://hub.docker.com/r/pandaman64/satysfi/)
[Docker container that can do SATySFi]: (https://gist.github.com/zr-tex8r/bf38067a0d302eba5ab52acb8c0f9f30)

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
