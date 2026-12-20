<!-- AI Use Disclosure: Claude Code (Anthropic), model Claude Opus 5.5, wrote this file at the author's direction; 「AI 利用」 below says how. -->
# フォークについて

English: [FORK.md](FORK.md)

このフォークは、[STBLarge](https://github.com/joyzhang14-14/STBLarge) で NemoChonk-Nano-95B-A7B-Preview(model_type
`mistral_large5`。テキスト、MTP 下書きヘッド、画像)への対応を書いた場所です。この対応は upstream に取り込まれました
([#27](https://github.com/joyzhang14-14/STBLarge/pull/27))。同じ作業から出た CUDA 13 での cuBLAS の修正
([#24](https://github.com/joyzhang14-14/STBLarge/pull/24))とサーバーの堅牢化([#25](https://github.com/joyzhang14-14/STBLarge/pull/25))も
取り込まれています。このモデルのオプション、確認したこと、ライセンス、AI 利用の開示は [docs/nemochonk.ja.md](docs/nemochonk.ja.md)
(英語版 [docs/nemochonk.md](docs/nemochonk.md))にあります。

**改変版であること。** このリポジトリは upstream の STBLarge の改変版です。upstream の作者とも Mistral AI とも関係がなく、
承認も受けていません。

## upstream との違い

エンジンのコードは upstream のままです。このフォークが加えているのは文書だけです。

| ファイル | 内容 |
|---|---|
| `README.ja.md` | `README.md` の日本語訳。 |
| `docs/nemochonk.ja.md` | `docs/nemochonk.md` の日本語訳。 |
| `FORK.md`、`FORK.ja.md` | このファイルと英語版。 |
| `README.md`、`README.zh-CN.md` | 冒頭の短いフォークの注記と、言語の行の `README.ja.md` へのリンク。 |
| `CONTRIBUTING.md` | 冒頭の、upstream の規約であることの注記(英語と日本語)。 |

翻訳は英語のファイルに従います。食い違う場合は英語のファイルが正です。

## upstream への追従

このブランチは、upstream の `main` の上に上のファイルを載せたものです。upstream に追従するには、upstream の `main` の上に
rebase します。衝突しうるのは `README.md`、`README.zh-CN.md`、`CONTRIBUTING.md` の冒頭だけです。upstream が `README.md` や
`docs/nemochonk.md` を変えたときは、`README.ja.md` や `docs/nemochonk.ja.md` もあわせて直します。

## ライセンス

- **このフォーク:** upstream の STBLarge と同じく AGPL-3.0 です(`LICENSE`)。
- **ほかの人に使わせる場合:** 改変版をネットワーク越しにほかの人に使わせる場合(たとえば `stblarge serve` を API として公開する場合)、
  AGPL-3.0 の第 13 条により、利用者が対応するソースを入手できるようにする必要があります(このリポジトリの URL と、動かしている
  コミット、自分で変更したならその変更を示すなど)。
- **モデル**は Mistral 独自のライセンスに従います。[docs/nemochonk.ja.md](docs/nemochonk.ja.md#ライセンスと出典) を参照してください。

## AI 利用

米国物理学会(APS)の AI ツールの適切な利用に関する方針に沿って書いています。AI ツールは著者ではありません。この作業の責任は
コミットの著者が負います。

- **ツールとバージョン:** Claude Code(Anthropic)のコマンドラインエージェントと、モデル Claude Opus 5.5(`claude-opus-5-5`)。
  2026 年 12 月。
- **どう支援したか:** このファイルとフォークの注記を書き、`README.md` と `docs/nemochonk.md` を日本語に訳しました。モデルへの
  対応そのものをどう書き、どう検証したかは [docs/nemochonk.ja.md](docs/nemochonk.ja.md#ai-利用) にあります。
- **どう指示し、検証したか:** 著者が日本語版と、upstream の `main` の上にフォークの文書を載せたこのブランチを求めました。
  翻訳は英語のファイルと節ごとに照らし合わせました(同じ見出し、オプションの一覧、コードブロック)。
