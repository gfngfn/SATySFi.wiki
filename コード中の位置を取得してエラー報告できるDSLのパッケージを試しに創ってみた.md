コード位置を取得できる文字列リテラルを利用し，ステージ0の前処理で構文エラーが見つかったときにそのエラー位置を報告してくれるようなDSLの例を創りました．汎用性皆無ですが，いわゆるあみだくじを描画するDSLです（commit hashは `d76e545`）：

* [gfngfn/satysfi-amidakuji](https://github.com/gfngfn/satysfi-amidakuji)

※ただし，これを作成している最中に足りなかった機能の追加と不具合の修正を行なって `satysfi-base` にpull requestを出しており，この `amidakuji` パッケージの実装はその修正に依存しているため，これを執筆している時点ではそのままでは使用できません．

* [Extend 'StringParser' for passing initial positions by gfngfn · Pull Request \#129 · nyuichi/satysfi-base](https://github.com/nyuichi/satysfi-base/pull/129)
* [Fix 'Parser.run' about accumulated errors by gfngfn · Pull Request \#130 · nyuichi/satysfi-base](https://github.com/nyuichi/satysfi-base/pull/130)

リポジトリの `doc/` にも置いていますが，以下のように記述すると，

```
@require: stdjareport
@require: amidakuji/amidakuji

document (|
  title  = {`amidakuji` パッケージ};
  author = {Takashi Suwa};
|) '<
  +p{
    \amidakuji@~(@```
      | | | | | |
      |X|-|=|/| |
      | |-|\|-|X|
      |=|X|-|\|=|
      |-|\|-|=|-|
      |X|=|-|\| |
      | | | | | |
    ```);
  }
>
```

以下のように出力できます：

![スクリーンショット 2020-12-20 23 20 01](https://user-images.githubusercontent.com/6876129/102715605-efb82c00-4319-11eb-8b7d-c611044fcf49.png)

で，重要なのは異常系です．上記のように出力すること自体はマクロではなく通常のコマンドで実現しても構わないのですが，通常のコマンドで実現すると，DSLの構文解析が組版処理と同じ段階で行なわれるため，例えば500ページある文書の490ページ目にあみだくじを入れたい場合，そこにあみだくじ用DSLコードとして構文エラーのある入力を与えてしまったら，手前の490ページ分の内容が組み上げられるのを待った後にしか構文エラーが報告されないという不都合があります（典型的には490ページ組むには1分程度はかかるはずです）．これを解決するためにマクロとして定義しているのです．こうした問題意識と多段階計算ベースのマクロという解決法についての詳細は以下をご覧ください：

* [SATySFiに多段階計算を入れる構想 · gfngfn/SATySFi Wiki](https://github.com/gfngfn/SATySFi/wiki/SATySFi%E3%81%AB%E5%A4%9A%E6%AE%B5%E9%9A%8E%E8%A8%88%E7%AE%97%E3%82%92%E5%85%A5%E3%82%8C%E3%82%8B%E6%A7%8B%E6%83%B3)

さて，上記の例でも試しに入力を少し間違えた場合を与えてみます：

```
@require: stdjareport
@require: amidakuji/amidakuji

document (|
  title  = {`amidakuji` パッケージ};
  author = {Takashi Suwa};
|) '<
  +p{
    \amidakuji@~(@```
      | | | | | |
      |X|-|=|/|^|
      | |-|\|-|X|
      |=|X|-|\|=|
      |-|\|-|=|-|
      |X|=|-|\| |
      | | | | | |
    ```);
  }
>
```

対応していない `^` という入力を与えてみました．処理すると以下のように出ます：

```
$ satysfi foo.saty
（中略）
  evaluating 'stream.satyg' ...
  evaluating 'parser.satyg' ...
  evaluating 'amidakuji0.satyh' ...
  preprocessing 'amidakuji.satyh' ...
  preprocessing 'foo.saty' ...
! [Error during Evaluation] syntax error of 'amidakuji' at line 11, column 15 in 'foo.saty': expected an element (-|, ␣|, X|, /|, \|, or =|)
```

たしかに11行目の15文字目に `^` を書いていたためにエラーになったという旨がパッケージによって報告されています．また，これは小さい文書ですが，実際に500ページくらいの大きな文書の中の末尾で使っても0.1秒オーダー程度の早さで報告されるはずです．