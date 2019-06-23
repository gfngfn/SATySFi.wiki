
[Satyrographos]は、SATySFi用の仮設のパッケージマネージャです。

仮設であるため、「実際のパッケージの管理の処理はOPAMに任せて、『OPAMのパッケージ』として既にインストールされたSATySFiのパッケージファイルを、SATySFiのライブラリルート（デフォルトでは `~/.satysfi`）以下に配置する」という設計になっています。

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

`satyrographos install`を実行すると、以下のディレクトリにある全てのファイルについて、そのリンクを`~/.satysfi/dist`の対応する場所（環境変数`SATYSFI_RUNTIME`が設定されていた場合には `$SATYSFI_RUNTIME/dist`以下）に配置します。

  * `~/.opam/OCamlバージョン/share/satysfi/任意の名前`

※`~/.satysfi/dist`は完全に新しい内容に上書きされます。

※ハッシュファイル`hash/*.satysfi-hash`は各々中身が統合されます。

Mac OS X や Linux 等、fontconfig を用いている環境においては、`-system-font-prefix <system-font-name-prefix>`オプションにより、システムのフォントが SATySFi から使用できるように設定されます。`satyrographos install -system-font-prefix 'system:'` とした後、`$SATYSFI_RUNTIME/dist/hash/fonts.satysfi-hash`の内容を確認して下さい。

## 例

### satyrographos-repoに登録済のパッケージをインストールする

Satyrographosが用意しているOPAMリポジトリである[satyrographos-repo]に既にいくつかのパッケージが登録されています。

※[先述の記事][install]に従ってSatyrographosをインストールした場合、satyrographos-repoは既に手元のOPAMに登録されているはずです。

例えば、[satysfi-siunitx][puripuri2100/SATySFi-siunitx]をインストールしたい場合は以下のコマンドを実行します。

```bash
opam install satysfi-siunitx
satyrographos install
```

### GitHubにあるパッケージをインストールする

OPAM用のパッケージを収めたGitHubのレポジトリからインストールできます。

例えば、[na4zagin3/SATySFi-grcnum]にあるsatysfi-grcnumをインストールしたい場合は以下のコマンドを実行します。

```bash
opam pin add "git+https://github.com/na4zagin3/SATySFi-grcnum.git"
opam install satysfi-grcnum
satyrographos install
```

[na4zagin3/SATySFi-grcnum]: https://github.com/na4zagin3/SATySFi-grcnum

## パッケージ一覧
### フォントパッケージ
<!-- - [satysfi-fonts-geolab][na4zagin3/SATySFi-fonts-geolab] GeoLab により配布されているグルジア語（ジョージア語）用フォント集 -->
- [satysfi-fonts-theano][na4zagin3/SATySFi-fonts-theano] （古代）ギリシャ語用フォント [Theano]

### クラスパッケージ
- [satysfi-class-stjarticle][puripuri2100/stjarticle] @puripuri2100 作 stjarticle クラス

### 便利ツール
- [satysfi-siunitx][puripuri2100/SATySFi-siunitx] @puripuri2100 作 siunitx パッケージ


[na4zagin3/SATySFi-fonts-geolab]: https://github.com/na4zagin3/SATySFi-fonts-geolab
[na4zagin3/SATySFi-fonts-theano]: https://github.com/na4zagin3/SATySFi-fonts-theano
[Theano]: https://github.com/akryukov/theano
[na4zagin3/SATySFi-grcnum]: https://github.com/na4zagin3/SATySFi-fonts-geolab
[puripuri2100/stjarticle]: https://github.com/puripuri2100/stjarticle
[puripuri2100/SATySFi-siunitx]: https://github.com/puripuri2100/SATySFi-siunitx