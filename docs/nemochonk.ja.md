<!-- docs/nemochonk.md の日本語版です(このフォークで作った翻訳)。内容が食い違う場合は英語版の docs/nemochonk.md が正です。 -->
<!-- AI Use Disclosure: Claude Code (Anthropic), model Claude Opus 5.5, translated docs/nemochonk.md at the author's direction; its "AI use" section (「AI 利用」 below) says how the original was written. -->
# NemoChonk-Nano-95B-A7B-Preview

[mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)(リビジョン
`734979e`、model_type `mistral_large5`)を、公開されている Mistral ネイティブ形式のチェックポイント(`params.json`、`tekken.json`、
`consolidated-*.safetensors`)のまま動かします。変換は不要で、実行時に `mistral_common` も使いません。

```bash
stblarge run mistralai/NemoChonk-Nano-95B-A7B-Preview     # または: stblarge serve mistralai/NemoChonk-Nano-95B-A7B-Preview
```

以下の数値はすべて、GB10(DGX Spark のチップ)1 台、CUDA 13.0、リビジョン `734979e` のこのチェックポイントで計測したものです。

## 動くもの

- テキストのチャット、推論(`[THINK]`。`reasoning_effort` は low、high(既定)、max)、ツール呼び出し、`stblarge serve` の
  HTTP API。層ごとの prefill で、プロンプト全体に対して各層の experts を 1 回だけ読みます。モデルの MTP 下書きヘッドが
  1 回の forward で最大 3 トークンを提案します(既定でオン。`STBL_DSPARK=0` でオフにしても、貪欲法の出力はトークン単位で同じです)。
- 画像:ユーザーまたはツール結果のメッセージに入れた PNG、JPEG、GIF、WebP を、`stblarge serve` とチャットで扱えます。前処理は公式と
  同じで、チェックポイントの Pixtral 画像エンコーダを GPU で動かします(`pip install -e ".[mistral-images]"`。詳細と制限は
  [images.md](images.md#nemochonk-nano))。
- `--parallel` には対応していません。1 より大きい値を指定すると、`stblarge serve` は起動時に理由を示して止まります。
- 速度(貪欲法、README の速度グラフの 13 サンプル、推論の強さ high):下書きヘッドありで decode は平均 34.7 トークン/秒、
  prefill は全サンプルのプロンプト合計で 349 トークン/秒(16K と 22K トークンのプロンプトでは約 500 トークン/秒)。
  下書きヘッドなしの decode は、以前のビルドの同じサンプルで 23.1 トークン/秒でした。下書きヘッドはサンプルごとに
  1.06〜1.82 倍速く、遅くなったサンプルはありません。
- prefill は既定で厳密です。各位置の値は、その位置を decode したときの値とビット単位で同じです(routed experts は、誤差のない
  整数の和でテンソルコアを使って計算します)。`STBL_PF_FAST` はこの厳密さと引き換えに速くします([下記](#stbl_pf_fast))。

## 重み

公開されたまま使いますが、CONTRIBUTING.md の「同じ重み」に対して例外が 1 つあります。`qscale_weight` を持つ trunk の重み
(注意層の wq / wk / wv / wo、indexer の `wq_b`、密な FFN と shared expert、約 12 億パラメータ)は、ブロックごとのスケールとともに
BF16 で保存されていて、公式実装(Mistral の vLLM フォーク)は読み込み時にこれをスケールとともに FP8(e4m3)に丸め、入力を
MXFP8 に量子化します。エンジンも、出力が公式に従うよう同じことをします。routed experts(MXFP4)とそのほかの重みは、
公開されたビットのままです。

## 確認したこと

- 公式実装を PyTorch に書き写したもの(`ref/run_ref_nemochonk.py`):その参照実装が自分の 2 通りの実行方法の間で示す
  ばらつきの範囲に収まりました。DSA indexer が選択を始める 2048 位置を超えたところでも同じです。
- 公式実装そのもの(Mistral の vLLM フォークを同じマシンで実行):そのフォーク自身の実行ごとのばらつきの範囲に収まりました。
  画像も、前処理のピクセル値は公式とビット単位で同じで、サーバーを通した出力は公式実装自身の実行ごとのばらつきの範囲に
  収まっています。

## ふだん使う設定

| 設定 | 働き | 代償 |
|---|---|---|
| `STBL_URING=0 STBL_CALIB=0` | seccomp のプロファイルが io_uring を禁止しているコンテナ向け。`STBL_URING=0` は io_uring を使わずに読み、`STBL_CALIB=0` は起動時の読み出しの較正(io_uring を使う)を省きます。 | このファイルの数値はすべて、この 2 つを設定して計測しました(計測したマシンのコンテナは io_uring を禁止しています)。 |
| `STBL_DSPARK=0` | MTP 下書きヘッドをオフにします(`stblarge run`、`serve`、`scripts/bench_suite.py` は既定で読み込みます)。 | 13 の速度サンプルで decode は平均 23.1 トークン/秒(以前のビルド、ヘッドなし)、ヘッドありでは 34.7。貪欲法の出力はトークン単位で同じです。ヘッドのメモリ(1 層分)が空きます。 |
| `STBL_MTP_DRAFTS=N` | 検証 1 回あたりに提案する下書きの数、1〜7(既定 3。公式の `num_speculative_tokens` と同じ)。 | このファイルの速度は既定の 3 で計測しました。 |
| `STBL_PF_FAST=1\|2\|3\|4`、`stblarge serve --prefill fast`(モード 2) | 速い prefill([下記](#stbl_pf_fast))。既定はオフ。 | 出力は厳密な経路とビット単位では同じでなくなります。 |

## `STBL_PF_FAST`

オプトインの速い prefill([cluster/06-fast-dense-prefill.md](cluster/06-fast-dense-prefill.md))を、このモデルの層ごとの
prefill に使います。

| モード | テンソルコアの cuBLAS GEMM で計算するもの |
|---|---|
| 1 | MXFP8 の trunk の重み(注意層の wq / wk / wv / wo、indexer の wq_b、密な FFN と shared expert の w1 / w2、下書きヘッドの mtp_linear)。使う値(BF16 で厳密に表せる)を BF16 の GEMM で、入力はモデル自身の規則で MXFP8 に量子化します。 |
| 2 | さらに BF16 の行列(GDP の in-proj と wo、latent の down / up、indexer の wk / weights_proj)を、重みを FP32 に広げて FP32 の GEMM で。 |
| 3、4 | それらを BF16 の GEMM で(入力は BF16 の値です)。ここではモード 4 はモード 3 と同じです。routed experts は、厳密な経路ですでにテンソルコアで計算しているためです。 |

- 32 位置未満のパス(短いプロンプトや、ターンごとの少ない新しいトークン)と、アリーナ(`STBL_PF_FAST_GIB`)に収まらない重みは、
  厳密なカーネルで計算します。注意層、DSA indexer、routed experts は常に厳密なカーネルのままです。
- 速度(下書きヘッドあり):16K 位置でモード 3 は 15.5 秒(1,031 トークン/秒)、厳密な場合は 30.3 秒(526 トークン/秒)。8K 位置で
  8.0 秒と 15.7 秒、2K 位置で 2.2 秒と 4.1 秒。モード 1 と 2 はその間です(下書きヘッドのプロンプトのパスを速くする前の計測で、
  16K で 520 と 590 トークン/秒、厳密な場合は 450)。
- このとき出力は厳密な経路と異なることがあり、まず僅差の候補のところで違いが出ます。
- `STBL_PF_FAST_CHECK=N`:最初の N 個の積を、速い経路でも作業領域に計算し、2 つの出力の違いを 1 行で表示します。使うのは
  厳密な出力です。

## 確認専用の設定

行に別の記載がない限り、どれも出力を既定とビット単位で同じに保ちます。経路を比べるためのもので、遅くなります。

| 設定 | 働き |
|---|---|
| `STBL_ML5_PF_XTC=0\|1\|2` | 厳密な prefill の routed experts をテンソルコアで計算します(誤差のない整数の和、`kernels_ml5_xtc.cu`)。1(既定)はバッチの expert あたりのペアが平均 12 以上のとき、0 は使わない、2 は常に使い、バッチごとに CUDA コアのカーネルと比べた 1 行を表示します。 |
| `STBL_ML5_PF_X=0` | prefill の routed experts を decode の経路のカーネル(行列あたり 8 列)で計算します。 |
| `STBL_ML5_PF_G=0` | prefill の常駐の行列を、ストライドのあるカーネルで 1 回の起動あたり 8 列ずつ計算します。 |
| `STBL_ML5_MTP_PF=0` | 下書きヘッドのプロンプトのパスを以前の方法で行います。各層のステップを、プロンプトに対して 8 行ずつ decode の flush として実行します(16K 位置で約 5 秒長くかかります)。 |
| `STBL_PREFILL_LAYERWISE=0` | 共通のスイッチ。層ごとの prefill の代わりに、プロンプトを 8 位置ずつの forward で処理します(値は同じで、ずっと遅くなります)。 |
| `STBL_ML5_MTP_INDUCTOR=1` | 下書きヘッドの norm を、公式のフォークのコンパイル済み(Inductor)グラフが丸める形で計算します。下書きは変わることがありますが、貪欲法の出力は変わりません。 |
| `STBL_ML5_DUMP=FILE` | 各ブロックの位置 0 の residual stream を、1 位置ずつの forward で FILE に書き出します。CUDA グラフはオフになります。 |
| `STBL_ML5_MTP_TRACE=FILE` | 下書きヘッドのすべての行を FILE に書き出します。プロンプトのパスは 8 行ずつの経路になります。 |

## 画像

- `pip install -e ".[mistral-images]"` で、公式の前処理が使うライブラリである Pillow と OpenCV(`opencv-python-headless`)が入ります。
- `STBL_IMAGE_BACKEND` は確認され(`torchvision` と `pil` 以外の値はエラー)、ここでは何も変えません。公式の前処理は経路が 1 つです。
- 画像エンコーダ(重み 3.11 GiB)は最初の画像のときに開き、`stblarge serve` で約 7 秒かかります。空きメモリは約 3.3 GiB 減ります。
  エンコードには 448 x 448 で 65 ms、1540 x 1540 で 1.11 秒かかります(作業領域 311 MiB)。

## ライセンスと出典

- モデルは Mistral 独自のライセンス、Mistral 5 Ecosystem Open-Weight License に従います(写しはモデルの `params.json` とともに
  `stbl/testdata/NemoChonk-Nano-95B-A7B-Preview/` にあります)。その第 2 条:連続する 12 か月の売上高が 10 億米ドルを超える組織、
  または「Model as a Service」の事業(第三者が入力やパラメータを実質的に制御できる形でモデルを使わせること。API による提供など)を
  運営する者は、用途を問わずモデルを使う前に、Mistral と別途商用ライセンスを結ぶ必要があります。第 2 条は、特定の機能にモデルの
  能力を組み込んだだけのエンドユーザー向け製品と、他所がホストするモデルへのリクエストの中継を除いています。第 3 条は、第三者に
  モデルを提供しない一時的な内部テストを除いています。判断はライセンスの原文によります。ここは要約です。
- この移植が従った出典(Apache License 2.0。本文は `stbl/models/mistral_large5/LICENSE-Apache-2.0.txt`。どちらにも NOTICE ファイルはありません):
  mistral_common(github.com/mistralai/mistral-common、Mistral AI)。`stbl/tekken.py` と `stbl/models/mistral_large5/chat.py` は
  これを書き直したものです。Mistral の vLLM フォーク(github.com/mistral/Mistral5-NemoChonk-Preview @ 16916ca、Copyright
  contributors to the vLLM project)。`ref/run_ref_nemochonk.py` とレシピはその `MistralLarge5ForCausalLM` の計算に、
  `stbl/models/mistral_large5/tools.py` はそのパーサに、画像エンコーダ(`vision.h`、`kernels_vision.cu`、`vision_tower.cpp`)は
  その Pixtral の計算に従っています。`stbl/models/mistral_large5/vision_pre.py` は両方に従っています。どのファイルも冒頭にその旨を
  書いていて、リポジトリのほかの部分とともに AGPL-3.0 で配布しています。

## AI 利用

米国物理学会(APS)の AI ツールの適切な利用に関する方針に沿って書いています(ツールとバージョン、どう支援したか、出力をどう指示し
検証したか)。AI ツールは著者ではありません。この作業の責任はコミットの著者が負います。

- **ツールとバージョン:** Claude Code(Anthropic)のコマンドラインエージェントと、モデル Claude Opus 5.5(`claude-opus-5-5`)。
  2026 年 12 月。サブエージェントも同じモデルで動かしました。
- **どう支援したか:** この移植のコードと文章を書きました。新しいファイル、共有ファイルのフック、テスト、このファイル、コミット
  メッセージです。結果に影響するコードの生成とデバッグも含みます。CUDA カーネル、層ごとの prefill、MXFP8 の重みの格納、
  トークナイザ、チャットのエンコードです。公式実装(Mistral の vLLM フォーク)を読み、その計算を PyTorch に書き写しました
  (`ref/run_ref_nemochonk.py`)。
- **どう指示したか:** 範囲と判断は著者が決めました。まずテキストのみ、trunk のあとに MTP 下書きヘッドを段階的に、そのあと画像。
  ダウンロードした重みを使い、著者のマシンで検証すること。MXFP8 の trunk の重みは公式実装と同じく丸めること(CONTRIBUTING.md の
  「同じ重み」の例外。[重み](#重み)を参照)。FP8 の重みの格納より先に、層ごとの prefill と 2048 を超える位置を扱うこと。norm は
  公式実装の配信用カーネルと同じく丸めること。共有ファイルへの変更を短いフックにとどめる構成にすること。
- **出力をどう検証したか:** 証明ではなく、マシンでの実行によって検証しました。トークナイザは約 1,400 万トークンで mistral_common と、
  チャットのエンコードは 28 のケースで一致しました。エンジンは PyTorch の参照実装と、参照実装自身のばらつきの範囲で一致しました
  (最初の違いは僅差の位置。64 トークンで max |Δlogit| 2.51、KL 2.0e-2。2048 位置を超えたところでは 12 トークンすべて同じ)。
  層ごとの prefill と FP8 の重みの格納は、置き換え前の経路とビット単位で同じトークン ID と logits を出しました。CONTRIBUTING.md に
  挙げたテストは通ります。root で実行すると失敗するものは root 以外のアカウントで実行して通りました。ただし `test_cli_run` の
  ロックメモリの確認は、`RLIMIT_MEMLOCK` のハードリミットが 64 MiB を超える必要があり(計測したマシンのコンテナは 8 MiB)、
  main でも同じく失敗します。参照実装そのものも同じツールが書き写したもので、公式のソースと読み比べて確認しています。
  公式実装(Mistral の vLLM フォークに、tonyd2wild さんの DGX Spark 向けレシピの sm_121 ディスパッチのパッチ 1 つを当てたもの、
  Apache-2.0)を、のちに同じマシンで実行しました。エンジンの上位 20 の logprob と公式との差は、公式自身の 2 回の実行の差と同程度
  でした(平均約 0.2)。MTP 下書きヘッドをオンにしても、13 の速度サンプルを最後まで生成した貪欲法の出力はオフのときと同じで、
  巻き戻しとセッションの状態は下書きをしなかった実行とバイト単位で同じです。エンジンの下書きは、同じ入力を与えた参照実装の
  MTP ヘッドと一致しました(argmax 99〜100%)。画像:前処理の BF16 のピクセル値とトークンの配置は、生成した 665 枚の画像で
  フォークと一致しました。画像エンコーダの各段階とフォークの差は、フォーク自身の 2 つの注意層のバックエンドの差と同程度です。
  サーバーを通した 6 つの画像のケースでは、6 つのうち 4 つで 64 トークン中に違うトークンがなく、上位 1 位は 240 のうち 238 で
  一致しました。フォーク自身の再実行では、6 つのうち 2 つ、187 のうち 183 でした。norm の変更後の trunk の数値:段階的な参照実装に
  対して、64 トークンで max |Δlogit| 1.42、KL 1.12e-2。2048 位置を超えたところで 2.00、1.36e-2。
