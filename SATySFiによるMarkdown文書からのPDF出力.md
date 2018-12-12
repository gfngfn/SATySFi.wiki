<!-- (|
  title = {SATySFiによるMarkdown文書からのPDF出力};
  author = {\@gfngfn};
|) -->

# 概要

SATySFiにはMarkdownで書かれた文書をPDFへと組み上げて出力する機能が実装されています．2018年12月12日現在はまだリリースしていない機能ですが，次のヴァージョンであるv0.0.4に入れる豫定であり，`master` ブランチの `HEAD` をcloneすれば既に使えます．コマンドラインで `--markdown` オプションをつけて

```
$ satysfi --markdown 〈s:体裁設定名〉 〈foo.md:入力文書〉 -o 〈out.pdf:出力先ファイル名〉
```

を叩くことによりMarkdown文書からPDFが生成できます．体裁設定名 `〈s〉` を変えることで様々な体裁のPDFを出力できるようにしており，現在のところリポジトリが提供しているのは `mdja` という名前の設定のみですが，ユーザ自身が設定を用意することも可能です（後述）．体裁設定を用意するにはSATySFi言語に関する素養が必要ですが，単にMarkdown文書を（あらかじめ他者によって用意された体裁設定を用いて）PDFに組み上げるだけならSATySFi言語はおろかSATySFi文書の書き方を一切知らなくとも使うことができます．つまり，[markdown-pdf](https://github.com/alanshaw/markdown-pdf)のような，Markdown文書を処理する専用のソフトウェアであるかのようにSATySFiをブラックボックス視することさえ可能です．

仕組みとしては，Markdown文書からの入力は通常のSATySFi文書の処理の流れと型検査にかけられる前の抽象構文木の段階で合流します．体裁設定では，どんなパッケージを読み込み，Markdown中の各記法をどのコマンドに対応づけるかを指定します．

# 既存ツールに対する優位性（？）

SATySFiがMarkdownに対応することに関して（前述のようなmarkdown-pdfなどのツールに比べて）現時点で嬉しい点は

* 和欧混植が多少まとも（例えばmarkdown-pdfでは和欧間スペースが挿入されない）
* その気になればSATySFi言語でユーザが体裁設定を書いてかなり柔軟にカスタマイズできる

などにあると言えるかと思います．

# 対応している構文

対応しているMarkdownの構文の範囲は，実は開発者も正確には把握しきれていません．というのも，Markdown文書のデコード自体はOCamlの[omdパッケージ](https://github.com/ocaml/omd)にほぼタダ乗りしているためです（omdパッケージの実装は公開されているので，多少読んで追ってはいます）．ただし，少なくとも次のような範囲は対応しています：

* `#` の前置による章題 (ATX headings)
* 下線による章題 (setext headings)
* 4文字インデントによるコードブロック
* ```` ``` 〜 ``` ```` によるコードブロック
* `>` による引用
* 罫線
* 番号なしの箇条書き
* 番号つきの箇条書き
* `*` や `_` による強調
* `[ 〜 ]( 〜 )` によるリンク
* `[ 〜 ][ 〜 ]` （または `[ 〜 ]`）と `[ 〜 ]: 〜` とによるリンク
* コメント `<!-- 〜 -->`

一方，次のような構文は（omdパッケージ自体が対応していないため）未対応です：

* `~~~ 〜 ~~~` によるコードブロック
* （[GitHub Flavored Markdown](https://github.github.com/gfm/)のような）表組み

また，omdパッケージが対応しているものの，SATySFi側で利用をためらっているため以下は対応していません：

* HTMLタグ（コメント `<!-- 〜 -->` を除く）
* 画像へのリンク `![ 〜 ]( 〜 )`

# 体裁設定の仕組み

体裁設定名 `〈s〉` に対応する設定ファイルは `〈LIBROOT〉/dist/md/〈s〉.satysfi-md` です（ただし `〈LIBROOT〉` は **ライブラリルート** とします．ライブラリルートについては[The SATySFi​book](https://booth.pm/ja/items/1127224)参照．）．これはYOJSON形式（[yojsonパッケージ](https://github.com/ocaml-community/yojson)によって拡張されたJSON形式）で，例えば `mdja` は以下のようになっています：

```
{
  "depends": ["mdja"],
  "document": "MDJa.document",
  "header-default": "(| title = {}; author = {}; |)",
  "paragraph": "+p",
  "hr": "+hr",
  "h1": "+h1",
  "h2": "+h2",
  "h3": "+h3",
  "h4": "+h4",
  "h5": "+h5",
  "h6": "+h6",
  "ul-inline": "+ul",
  "ul-block": "+ul-block",
  "ol-inline": "+ol",
  "ol-block": "+ol-block",
  "code-block": [
    ("console", "+console")
  ],
  "code-block-default": "+code",
  "blockquote": "+quote",
  "err-block": "+error",

  "emph": "\\emph",
  "bold": "\\bold",
  "hard-break": <None>,
  "code": [
  ],
  "code-default": "\\code",
  "url": "\\link",
  "reference": "\\reference",
  "embed-block": "\\embed-block",
  "err-inline": "\\error"
}
```

ファイルの中身はひとつの辞書（JSONオブジェクト）です．各エントリーにそれぞれ以下のような内容を指定します（抜粋）：

* `"depends"`： 依存するパッケージの名前のリスト．
* `"document"`： 文書を処理する “document函数”．
* `"header-default"`： Markdown文書で **ヘッダ** が省略されていたときに使うデフォルトのヘッダとなるSATySFiコード（ヘッダについては後述）．典型的にはレコード式です．
* `"paragraph"`： HTMLの `<p>` タグに相当する `[inline-text] block-cmd` 型のコマンド．
* `"hr"`： 罫線に相当する `[] block-cmd` 型のコマンド．
* `"h1"` 〜 `"h6"`： 章題に相当する `[inline-text; block-text] block-cmd` 型のコマンド．
* `"ul-inline"`，`"ol-inline"`： tight listに相当する `[inline-text] block-cmd` 型のコマンド．
* `"ul-block"`，`"ol-block"`： loose listに相当する `[block-text] block-cmd` 型のコマンド．
* `"blockquote"`： 引用に相当する `[block-text] block-cmd` 型のコマンド．
* `"emph"`，`"bold"`： HTMLの `<i>` と `<b>` に相当する `[inline-text] inline-cmd` 型のコマンド．
* `"hard-break"`： 文書中の改行文字を無視したい場合は `<None>` を，無視しない場合は対応させる `[] inline-cmd` 型のコマンド `〈cmd〉` を `<Some:"〈cmd〉">` の形で指定する．
* `"url"`： リンクに相当する `[string; inline-text] inline-cmd` 型のコマンド．ここに指定されたコマンドは第1引数としてURLなどのリンク先を，第2引数としてリンクが貼られる部分の内容を受け取る．

以下のエントリーは次のリリースまでに書き方を変更する豫定なので，改めて解説を加筆します：

* `"code-block"`
* `"code-block-default"`
* `"code"`
* `"code-default"`
* `"reference"`

例に挙げた `mdja.satysfi-md` に指定された各コマンドの実装は `〈LIBROOT〉/dist/packages/mdja.satyh` にあり，その気になればユーザがこれをもとに別の体裁設定をつくることができます．

# ヘッダ

ヘッダは，文書のタイトルや著者名などを記録する部分です．Markdownにはこれらを与える広く共有された方法はありません．これを補うためにSATySFiがとっているのが

> ファイルの先頭に特殊なコメント `<!-- 〜 -->` としてヘッダを与える

です．ここに直接ヘッダとなるSATySFiコードを書きます．したがって `mdja` で処理することを意図したMarkdown文書は

```
<!-- (|
  title = {こんなところにタイトルが！};
  author = {組 版太郎};
|) -->

# はじめに

…
```

という具合に書き，これがSATySFiで内部的に

```
@require: mdja

MDJa.document (|
  title = {こんなところにタイトルが！};
  author = {組 版太郎};
|) '<
  +h1{はじめに}<
    …
  >
  …
>
```

であるかのように扱われることになります．

# Future Work

* ヘッダ機能をもう少しマシな仕様に変える
* `"code-block"` などのエントリーの指定方法を変える
* omdパッケージを拡張し，
  - HTMLの `<p>` タグではなく，意味段落を区切る機能をつける
  - 表組みに対応する
* そもそも（わりとアドホックな）プリプロセスに相当する処理が処理系本体にハードコードされているのは不自然であり，またMarkdown以外にreStrucuturedTextなど他形式に対応する際に逐一処理系に手を加えなければならないのは厄介なので，SATySFiに多段階計算に基づくプリプロセシング機能を実装し，Markdown（やreStructuredTextなど）の入力はその機能を利用したパッケージへと切り離したい

# まとめ

* SATySFiがMarkdown文書の入力に（簡易的ながら）対応しました，次のリリースに入れたいと考えています
* MarkdownからPDFを生成するだけならSATySFi言語などを知らなくても使えます
* SATySFi言語の素養があればユーザレヴェルで出力PDFの体裁をいじることも可能でず
* まだまだアドホックな仕組みなのでFuture Workは重いです
