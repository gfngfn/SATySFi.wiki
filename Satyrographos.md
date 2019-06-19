
[Satyrographos]は、SATySFi用の仮設のパッケージマネージャです。

仮設であるため、「実際のパッケージの管理の処理はOPAMに任せて、『OPAMのパッケージ』として既にインストールされたSATySFiのパッケージファイルを、SATySFiのライブラリルート（`~/.satysfi`）以下に配置する」という設計になっています。

[Satyrographos]: https://github.com/na4zagin3/satyrographos

## インストール

Satyrographosを利用する場合は、原則的に、SATySFiとSatyrographosを一緒にOPAM経由でインストールすることになります。以下の記事を参照してください。

  * [*nix 向け SATySFi インストールバトル手引き 2019年1・2月版][install]

[install]: https://qiita.com/na4zagin3/items/a6e025c17ef991a4c923

## 使い方

```text
Simple SATySFi Package Manager

  satyrographos SUBCOMMAND

=== subcommands ===

  install       Install SATySFi runtime
  package       Install packages (experimental)
  package-opam  Inspect packages installed in the standard library
                (experimental)
  pin           Manipulate packages (experimental)
  status        Show status (experimental)
  version       print version information
  help          explain a given subcommand (perhaps recursively)
```

現状では`install`以外のコマンドは試験的という扱いです。

### “satyrographos install”― ライブラリルートへの配置

`satyrographos install`を実行すると、以下のディレクトリにある全てのファイルについて、そのリンクを`~/.satysfi/dist`の対応する場所に配置します。

  * `~/.opam/OCamlバージョン/share/satysfi/任意の名前`

※`~/.satysfi/dist`は完全に新しい内容に上書きされます。

## 例

### satyrographos-repoに登録済のパッケージをインストールする

Satyrographosが用意しているOPAMリポジトリである[satyrographos-repo]に既にいくつかのパッケージが登録されています。

※[先述の記事][install]に従ってSatyrographosをインストールした場合、satyrographos-repoは既に手元のOPAMに登録されているはずです。

例えば、[satysfi-siunitx]をインストールしたい場合は以下のコマンドを実行します。

```bash
opam install satysfi-siunitx
satyrographos install
```

### GitHubにあるパッケージをインストールする

OPAM用のパッケージを収めたGitHubのレポジトリからインストールできます。

例えば、[na4zagin3/SATySFi-grcnum]にあるsatysfi-grcnumをインストールしたい場合は以下のコマンドを実行します。

```bash
opam pin add "gi+https://github.com/na4zagin3/SATySFi-grcnum.git"
opam install satysfi-grcnum
satyrographos install
```

[na4zagin3/SATySFi-grcnum]: https://github.com/na4zagin3/SATySFi-grcnum
