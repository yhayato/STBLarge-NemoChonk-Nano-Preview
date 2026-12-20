<!-- README.md の日本語版です。README.md を変えたときは、このページもあわせて更新してください。 -->
<!-- NemoChonk-Nano (mistral_large5) fork; Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com> -->
<!-- AI Use Disclosure: Claude Code (Anthropic), model Claude Opus 5.5, translated README.md at the author's direction; FORK.ja.md ("AI 利用の開示") says how. -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <img src=".github/assets/logo.png" alt="STBLarge" width="440">
  </picture>
</p>

<p align="center"><b>ディスクの待ち時間をなくし、マシンの性能を限界まで引き出す、SSD ストリーミング推論エンジン。</b></p>

<p align="center">
  <a href="docs/STBLarge-technical-report.pdf"><img src="https://img.shields.io/badge/docs-Technical_report-blue" alt="docs: Technical report"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-green" alt="License: AGPL-3.0"></a>
</p>

<p align="center"><sub><a href="README.md">English</a>&ensp;·&ensp;<a href="README.zh-CN.md">简体中文</a>&ensp;·&ensp;<b>日本語</b></sub></p>

> **これは [STBLarge](https://github.com/joyzhang14-14/STBLarge) のフォークで、README の日本語版を置いています。**
> エンジンのコードは upstream と同じです。NemoChonk-Nano-95B-A7B-Preview への対応は upstream に取り込まれました
> ([#27](https://github.com/joyzhang14-14/STBLarge/pull/27))。このモデルの詳しい説明は [docs/nemochonk.ja.md](docs/nemochonk.ja.md) にあります。
> このフォークが upstream と違う点は [FORK.ja.md](FORK.ja.md) にまとめています。このフォークは upstream の作者とも Mistral AI とも関係がなく、承認も受けていません。
> 本文は upstream の README の翻訳で、一人称(「私」「私の DGX Spark」)、結果、「進行中」、商用パートナーシップの呼びかけ、連絡先は upstream の作者のものです。
> 日本語版はこのフォークで作った翻訳です。内容が食い違う場合は英語版の [README.md](README.md) が正です。

**NVIDIA DGX Spark 1 台 • メモリ 131 GB • シングルストリーム • コールドスタート**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/speed-dark.png">
    <img src=".github/assets/speed.png" alt="対応モデルごとの、DGX Spark 1 台での各サンプルと平均の速度" width="880">
  </picture>
</p>

<details>
<summary>NemoChonk-Nano-95B-A7B-Preview(<a href="https://github.com/yhayato">yhayato</a> さんによる)、GLM-5.3-Flash</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/speed-glm-dark.png">
    <img src=".github/assets/speed-glm.png" alt="NemoChonk-Nano-95B-A7B-Preview と GLM-5.3-Flash の、DGX Spark 1 台での各サンプルと平均の速度" width="880">
  </picture>
</p>
</details>

<p align="center">STBLarge が役に立ったら、スターをいただけるとより多くの人に届きます。⭐️</p>

## DGX Spark 1 台を超えて

このエンジンは、主に NVIDIA DGX Spark 1 台で開発とテストをしています。ほかのマシンをお持ちの方がいれば、この手法をそのマシンに持ち込む作業をぜひ一緒に進めたいと考えています。作っていただいたものは以下に掲載します。

<details>
<summary>NVIDIA DGX Spark と ASUS Ascent GX10 を 200G DAC ケーブルで接続</summary>

[azampatti](https://github.com/azampatti) さんによる計測です。モデルは DeepSeek-V4.1-Flash-1017、main の `bench_suite.py` を既定の設定で、64K ページのカーネル上で実行しています。

| サンプル | 2 台、decode トークン/秒 |
|---|---|
| c-hashtable | 42.65 |
| py-lru | 37.16 |
| bfcl-simple_python_0 | 29.63 |
| bfcl-parallel_0 | 30.17 |
| bfcl-multiple_0 | 33.04 |
| tau-airline-113 | 29.60 |
| chat | 24.06 |
| lbv2-66fcf2f2 | 27.09 |
| lbv2-66f39aa7 | 24.26 |
| lbw-en-98 | 23.94 |
| lbw-zh-95 | 21.76 |
| zh-essay | 21.02 |
| en-story | 20.99 |

decode は平均 **28.1 トークン/秒**、最大 **42.7**。prefill は **368 トークン/秒**です。出力トークンは 1 台のときと同じです。設定方法は [docs/cluster](docs/cluster/README.md) を参照してください。

</details>

<details>
<summary>NVIDIA DGX Spark 2 台を ConnectX-7(200 Gb/s)で接続</summary>

[hiboute](https://github.com/hiboute) さんによる計測です。モデルは DeepSeek-V4.1-Flash-1214、experts を使用頻度に応じて 2 台に分け、1,024 トークンで打ち切った 7 サンプルで測っています。

| サンプル | 2 台、decode トークン/秒 |
|---|---|
| c-hashtable | 41.27 |
| py-lru | 36.49 |
| en-story | 21.57 |
| zh-essay | 21.09 |
| chat | 25.24 |
| bfcl-simple_python_0 | 29.34 |
| bfcl-multiple_0 | 36.47 |

decode は平均 **30.2 トークン/秒**、最大 **41.3** です。出力トークンは 1 台のときと同じです。計測方法は [docs/cluster/04-usage-split.md](docs/cluster/04-usage-split.md) にあります。

</details>

プルリクエストを出す前に、[CONTRIBUTING.md](CONTRIBUTING.md) をお読みください。

## 考え方

モデルの出力の品質を常に最優先にします。量子化で品質と速度を引き換えにするのではなく、GPU の工夫、I/O のスケジューリング、ランタイムの設計でモデルを速くします(量子化済みのチェックポイントも歓迎しますが、公式の重みが常に優先です)。

品質はベンチマークではなく数学で測ります。各トークンを計算する重みは公開された重みのビットのままで、出力は公式実装と位置ごとに比べます。

すべてを第一原理からゼロから作り、浮動小数点演算が許す限り、公式の計算と出力に忠実であるようにしています。

[中核となる技術](docs/STBLarge-technical-report.pdf)と現在進めている研究によって、メモリが限られていても妥協する必要はなく、誰もが大きなモデルを本来の品質のまま速く動かせるべきだと考えています。

## 使い方

NVIDIA DGX Spark(CUDA 13)と Python 3.12 以降が必要です。

```bash
git clone https://github.com/joyzhang14-14/STBLarge.git && cd STBLarge
python3 -m venv .venv && . .venv/bin/activate && pip install -e . && make -C stbl
```

`stblarge doctor` は、エンジンに必要なものがマシンにそろっているかを確認します([docs/doctor.md](docs/doctor.md))。

`stblarge run MODEL` はすべてを 1 回で行います。初回はモデルをダウンロードし、モデルが必要とする場合は変換してから、チャットを開きます。2 回目以降はマシンにあるものから起動し、途中で止まったダウンロードや変換は止まったところから再開します。

`stblarge serve MODEL` は、ポート 8008 で HTTP API サーバーを起動します。`/v1/chat/completions`、`/v1/completions`、`/v1/responses`、`/v1/messages` があり、ストリーミングとツールに対応しています。オプションは下の「サーバーのパラメータ」にあります。

**[DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)**(ダウンロード 510 GB)

```bash
stblarge run deepseek-ai/DeepSeek-V4.1-Flash-1214
```

**[DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)**(ダウンロード 510 GB)

```bash
stblarge run deepseek-ai/DeepSeek-V4.1-Flash-1017
```

**[Hy4-flash](https://huggingface.co/tencent/Hy4-flash)**(ダウンロード 441 GB。初回だけの変換に約 4 分。空き容量は合計で約 776 GB 必要)

```bash
stblarge run tencent/Hy4-flash
```

**[GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)**(ダウンロード 328 GB。初回だけの変換に約 30 分。空き容量は合計で約 954 GB 必要で、そのうち 257 GB は後で削除できる中間コピー)

```bash
stblarge run zai-org/GLM-5.3-Flash
```

**[Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)**(ダウンロード 360 GB と初回だけの変換。空き容量は合計で約 646 GB 必要)

```bash
stblarge run Qwen/Qwen3.8-Flash-Next
```

**[Qwen3.8-Flash-Next、NVFP4 の重み](https://huggingface.co/local-inference-lab/Qwen3.8-Flash-Next-NVFP4)**(ダウンロード 106 GB。第三者が公開した 4 ビットの重み)

```bash
stblarge run local-inference-lab/Qwen3.8-Flash-Next-NVFP4
```

[abliterated 版](https://huggingface.co/huginnfork/Qwen3.8-Flash-Next-NVFP4-Abliterated)(ダウンロード 106 GB):

```bash
stblarge run huginnfork/Qwen3.8-Flash-Next-NVFP4-Abliterated
```

**[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**(ダウンロード 114 GB と初回だけの変換。空き容量は合計で約 264 GB 必要)

```bash
stblarge run Qwen/Qwen4-35B-A3B
```

**[NemoChonk-Nano-95B-A7B-Preview、MXFP4 の重み](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)**(ダウンロード 63 GB)

```bash
stblarge run mistralai/NemoChonk-Nano-95B-A7B-Preview
```

`stblarge run` は、始める前に空き容量を確認します。`stblarge list` は、このマシンにあるモデルと、中間コピーの場所を表示します。変換が必要なモデルでは、`stblarge convert MODEL` でチャットを開かずにダウンロードと変換だけを行えます。

<details>
<summary>起動時のパラメータ</summary>

### `stblarge run`

`stblarge run MODEL` は、モデルとその変換済みのコピーがなければ用意してから、ターミナルでチャットを開きます。モデルの後ろにプロンプトを書くか、`-p` を付けるか、パイプでテキストを渡すと、回答を 1 つ表示して終了します。パイプのテキストはプロンプトの前に置かれます。コピーを作れない、または使えない場合は、元の重みから(より遅く)動かし、起動のたびにその理由を表示します。`HF_HUB_OFFLINE=1` のときは何もダウンロードしません。

- `-p, --prompt TEXT`:プロンプトを 1 つ渡します。回答を表示して終了します。
- `-n, --max-tokens N`:1 回の回答の最大トークン数(既定 4096)。
- `--system TEXT`:システムプロンプト。
- `--think[=LEVEL]`、`--thinking`:思考モード。推論部分も表示します。`LEVEL` は `low` などモデルが受け付ける強さ、または `off`。
- `--hidethinking`:推論部分を表示しません。
- `--verbose`:各回答のあとに、最初のトークンまでの時間と、prefill と生成の速度を表示します。
- `--log`:エンジン自身の出力をターミナルに表示します。付けない場合、ターミナルでは履歴ファイルと同じ場所(`~/.local/state/stblarge/`)の `run.log` に書き、エラーのあとに最後の 12 行を表示します。
- `--format json`:JSON で回答します。
- `--ctx N`:文脈長(トークン数、既定 32768)。
- `--reserve GIB`:ほかのプログラムのために残すメモリ(既定 0、最速)。回答は変わりません。
- `--prefill-chunk-s S`:チャットで長いプロンプトを約 S 秒ずつに分けて処理し、Ctrl+C で約 S 秒以内に止められるようにします。回答は一度に処理した場合と同じですが、分けるたびに少し固定の時間がかかるので、prefill はわずかに遅くなります(既定 3。0 で一度に処理)。`-p`、モデルの後ろ、パイプで渡したプロンプトは、常に一度に処理します。
- `--revision REV`:Hugging Face リポジトリのリビジョン(既定は、このリリースで確認したリビジョン。マシンに別の完全なリビジョンしかない場合は、その旨を表示してそれを使い、何もダウンロードしません。upstream に新しいリビジョンがあっても、表示するだけです)。
- `--state-dir DIR`:エンジンがマシンの計測結果を保存する場所(既定 `~/.cache/stblarge`)。

チャットの中では、`/?` ですべてのコマンドを一覧できます。

- `/set temperature|top_k|top_p|seed VALUE`:サンプリングの設定。
- `/set think [on|off|EFFORT]`、`/set nothink`:思考モード。
- `/set system TEXT`:システムプロンプト(複数行は `"""`)。
- `/set accept R`:`draft_accept_ratio`([docs/server.md](docs/server.md) を参照)。
- `/set format json`、`/set noformat`:JSON で回答するか、自由形式で回答するか。
- `/set verbose`、`/set quiet`:各回答のあとに速度を表示するかどうか。
- `/set hidethinking`、`/set showthinking`:推論部分を隠すか表示するか。
- `/set contextshift on|off`:`context_shift`([docs/server.md](docs/server.md) を参照)。
- `/set history`、`/set nohistory`:入力した行を入力履歴に残すかどうか。
- `/show info|parameters|system|context`:モデル、設定、システムプロンプト、文脈の使用量。
- `/save NAME`、`/load NAME`:会話をエンジンの状態ごと、`/slots` と同じファイルに保存または読み込みします([docs/server.md](docs/server.md) を参照)。別のビルドのエンジンで保存したファイルは会話だけを読み込み、次のメッセージで全体をもう一度 prefill します。
- `/clear`:会話を消去します。`/bye`、`/quit`、`/exit`:終了します。
- `"""` で複数行のメッセージを始めます。Ctrl+C で今の回答を止めます。プロンプトで Ctrl+C を 2 回続けて押すと、Ctrl+D と同じく終了します。

### `stblarge list`

`stblarge list` は、このマシンにあるモデルについて、場所、サイズ、変換済みのコピー、動かせるかどうかを表示します。

</details>

<details>
<summary>サーバーのパラメータ</summary>

### `stblarge serve`

`stblarge serve MODEL` は HTTP API(`/v1/chat/completions`、`/v1/completions`、`/v1/responses`、`/v1/messages`)を提供し、ストリーミングとツールに対応しています。`/v1/models`、`/health`、`/metrics`、`POST /slots/{id}` にも応答します。`--parallel` がなければリクエストを 1 つずつ処理し、`--parallel N` では N 個を同時に処理します(NVFP4 の重みの Qwen3.8-Flash-Next のみ)。リクエストは、`temperature` を 0 より大きくしない限り貪欲法で生成します。`temperature` が 0 より大きいとサンプリングになり、`top_p`、`top_k`、`seed` が効きます。`stblarge run` と同じく、モデルに必要なもののダウンロードと変換も行います。その間もポートは開いていて、モデルの読み込みが終わるまでは、どのエンドポイントも 503 を返します。クライアントが切断すると、その生成は次のステップで止まります。

- `--host ADDR`:待ち受けるアドレス(既定 127.0.0.1。すべてのインターフェースなら 0.0.0.0)。
- `--port N`:ポート(既定 8008)。
- `--api-key KEY`:`/health` 以外のすべてのエンドポイントでこのキーを要求します。
- `--allow-host HOST`:ループバックの `--host` で `--api-key` がないとき、`Host` がこの名前のリクエストも受け付けます。`localhost` と IP アドレス以外のほかの名前は 403 です。名前ごとに 1 回ずつ指定します。`HOST:PORT` はそのポートだけを受け付けます(既定:なし)。
- `--max-n N`:1 つのリクエストが `n` で求められる応答の数の上限(既定 32)。
- `--max-body-mib MIB`:リクエスト本体がこれを超えると 413(既定 256)。
- `--socket-timeout-s S`:接続での 1 回の送信か受信が S 秒止まったら、その接続を閉じます。prefill と生成にかかる時間は数えません(既定 300。0 で閉じない)。
- `--ctx N`:文脈長(トークン数、既定 65536)。
- `--parallel N`:同時に処理するリクエストの数。それぞれが `--ctx` トークンのスロットを持ちます(既定 1、1〜64)。各リクエストの出力は、単独で動かした場合と同じです(貪欲法、または `seed` 付きのサンプリング)。prefill はまとめて処理せず、ほかのリクエストの生成と交互に行います。N が 2 以上で動くのは NVFP4 の重みの Qwen3.8-Flash-Next だけで、すべての expert がメモリに載り、追加の N − 1 個のスロットが、モデル読み込み後の空きメモリに 1 GiB の余裕を残して収まる場合に限ります。モデルが対応していない場合や条件を満たさない場合は、理由を表示してサーバーが終了します。このリリースより前にビルドしたエンジンライブラリは、ビルドし直す必要があります(`make -C stbl`)。
- `--max-queue N`:`--parallel` で、すべてのスロットが埋まっているときに来たリクエストは順番を待ちます。すでに N 個が待っていると 503 を返します(既定 0、上限なし)。待っているストリームにも、ハートビートの行は送られます。
- `--reserve GIB`:ほかのプログラムのために残すメモリ(既定では、サーバーは合計 15 GiB を空けておきます)。
- `--headroom GIB`:expert キャッシュの大きさを決めるときに空けておくメモリ。エンジン自身の余裕の代わりに使います(`--reserve` はこれに加算されます)。
- `--served-model-name NAME`:`/v1/models` と応答に出すモデル名。
- `--cache-max-gib GIB`:expert キャッシュの上限。
- `--session-budget-gib GIB`:ほかの会話の保存状態に使うメモリ(既定 2)。
- `--max-prefixes N`、`--prefix-min N`:保持するシステムプロンプトのプレフィックスの数(既定 8)と、保持する価値のある最短の長さ(トークン数、既定 64)。
- `--no-warm`:起動時に、前回の実行の expert キャッシュを読み込みません。
- `--default-chat-template-kwargs JSON`:思考の設定を指定しないリクエストに使う既定値(既定:思考なし)。
- `--override-generation-config JSON`:`temperature`、`top_k`、`top_p`、`min_p`、XTC と mirostat の設定を、それらを指定しないリクエストに使う既定値(既定:なし。そのようなリクエストは貪欲法)。モデルの `generation_config.json` の既定値は使いません。
- `--thinking-budget N`、`--draft-accept-ratio R`、`--context-shift`:リクエストのパラメータ `thinking_budget`、`draft_accept_ratio`、`context_shift` の既定値(既定:上限なし、1、オフ)。
- `--context-shift-ratio F`:コンテキストシフトがオンのとき、プロンプトが文脈の 1 − F 以下になるまでターンを捨てます(既定 0.25)。
- `--repetition-stop PERIOD,SPAN`:生成の最後の SPAN トークンが、長さ PERIOD 以下の区間の繰り返しになったら生成を終えます。このとき `finish_reason` は `length` です(既定 64,1024。0 でオフ)。
- `--heartbeat-s S`:ストリームが待っている間、S 秒ごとにコメント行を送ります(既定 15)。
- `--mid-system inline|merge|reject`:会話の途中にあるシステムメッセージを、その位置に置く(チャットテンプレートがそこに置けない場合は `<system-reminder>` タグで囲んだユーザーメッセージにする)、最初のシステムメッセージにまとめる、400 にする、のどれにするか(既定 inline)。
- `--prefill-chunk-s S`:ストリーミングのリクエストの長いプロンプトを約 S 秒ずつに分けて処理し、クライアントが切断したら次の区切りで止めます。出力は同じですが、prefill はわずかに遅くなります。`stream` のないリクエストは一度に処理します(既定 0、オフ)。
- `--no-prompt-checkpoint`:各プロンプトの履歴の終わりで会話の状態を保存しません(既定では保存します)。
- `--message-checkpoints`:それより前のメッセージの区切りでも会話の状態を保存し、途中が変わった履歴を、変更点より前の最後の区切りから prefill し直せるようにします。`--session-budget-gib` を共有します。最初の 1 回で状態の大きさも測り、全文脈の状態 3 つ分が予算に収まらない場合はそれ以上保存せず、ログにそう書きます(既定オフ)。
- `--responses-store N`:`/v1/responses` の直近 N 個の応答をメモリに保持し、`previous_response_id` と `GET /v1/responses/{id}` に使います。最も長く使われていないものから捨て、再起動するとすべて失われます(既定 256。0 で保持しない)。
- `--responses-strict-tools`:`/v1/responses` で、ホスト型のツールを無視せず 400 にします(既定オフ)。
- `--slot-save-path DIR`:`/slots` がファイルを保存・復元するフォルダ(既定:なし。保存と復元は 501 を返します)。
- `--revision REV`、`--state-dir DIR`:上と同じ。

エンドポイントとリクエストのパラメータ:[docs/server.md](docs/server.md)。

</details>

<details>
<summary>Docker</summary>

モデルのディレクトリ `M` がすでにマシンにある状態で、サーバーを Docker で動かすには次のようにします(各フラグの説明は [docs/docker.md](docs/docker.md))。

```bash
docker build -f docker/Dockerfile -t stblarge . && mkdir -p ~/.cache/stblarge
docker run --rm --gpus all --init --hostname stblarge --user "$(id -u):$(id -g)" \
  --ulimit memlock=-1 --security-opt seccomp=docker/seccomp-io_uring.json \
  -p 127.0.0.1:8008:8008 -v "$M:$M:ro" -v ~/.cache/stblarge:/home/stbl/.cache/stblarge -e HF_HUB_OFFLINE=1 \
  stblarge serve "$M" --host 0.0.0.0 --port 8008
```

</details>

## なぜ変換するのか

重みは量子化ではなく、詰め直しているだけです。変換したファイルは、公開された重みと同じビットに戻ります。小さく詰めているので、SSD から読む量が減り、メモリに載る experts が増えます。出力は元のファイルを使った場合と同じです。

## SSD は消耗しないか

消耗しません。ストリーミングは重みを**読む**だけで、SSD は読み出しではほとんど消耗しないからです。消耗の原因は書き込みです。

私の DGX Spark の内蔵 SSD は、容量の 2,000 倍を超える **8.8 PB** 以上を読み出しました。SSD 自身のログでは、寿命の使用は **0%**、メディアエラーはなく、警告温度になった時間もありません。

## 進行中

- 不具合の修正:メモリが逼迫しても decode の速度を保つ(エンジン自身のメモリをスワップに出さない)
- prefill の高速化と `STBL_PF_FAST` モード
- 複数ターンのエージェントのセッションの高速化
- 会話に合わせて大きくなる文脈のメモリ
- 公式の重みでの Inkling 2 Small(DGX Spark 1 台)
- NVFP4 の重みでの GLM-5.3-Flash
- AMD と macOS への移植(コミュニティによる)
- DGX Spark 4 台での Kimi K3.1 Pro(コミュニティによる)

## ライセンス

STBLarge のライセンスは [GNU Affero General Public License v3.0](LICENSE) です。商用のパートナーシップも歓迎しています。

## 連絡先(upstream の作者)

Email: joyzhang144@gmail.com<br>
Discord: `joyzhang14`
