<!-- AI Use Disclosure: written with Claude Code (Anthropic), model Claude Opus 5.5, at the author's direction; "AI use" below says how. -->
# Fork notes

日本語版: [FORK.ja.md](FORK.ja.md)

This fork of [STBLarge](https://github.com/joyzhang14-14/STBLarge) is where NemoChonk-Nano-95B-A7B-Preview support
(model_type `mistral_large5`, text, the MTP draft head and images) was written. That support is now in upstream
([#27](https://github.com/joyzhang14-14/STBLarge/pull/27)), with the CUDA 13 cuBLAS fix
([#24](https://github.com/joyzhang14-14/STBLarge/pull/24)) and the serve hardening
([#25](https://github.com/joyzhang14-14/STBLarge/pull/25)) that came out of the same work. The model's options, checks,
licenses and AI-use disclosure are in [docs/nemochonk.md](docs/nemochonk.md).

**Modified version.** This repository is a modified version of upstream STBLarge. It is not affiliated with or endorsed
by upstream's author or by Mistral AI.

## What differs from upstream

The engine's code is upstream's as it is. This fork adds documentation only:

| File | What |
|---|---|
| `README.ja.md` | A Japanese translation of `README.md`. |
| `docs/nemochonk.ja.md` | A Japanese translation of `docs/nemochonk.md`. |
| `FORK.md`, `FORK.ja.md` | This file and its Japanese version. |
| `README.md`, `README.zh-CN.md` | A short fork notice at the top, and a link to `README.ja.md` in the language line. |
| `CONTRIBUTING.md` | A note at the top (English and Japanese) that it is upstream's guide. |

The translations follow the English files; where they disagree, the English file is right.

## Following upstream

This branch is upstream's `main` with the files above on top. To follow upstream, rebase it on upstream's `main`; only
the top of `README.md`, `README.zh-CN.md` and `CONTRIBUTING.md` can conflict. When upstream changes `README.md` or
`docs/nemochonk.md`, update `README.ja.md` or `docs/nemochonk.ja.md` to match.

## Licenses

- **This fork:** AGPL-3.0, as upstream STBLarge (`LICENSE`).
- **Serving it to others:** if you let others use a modified version over a network (for instance `stblarge serve` as an
  API), AGPL-3.0 section 13 asks you to offer them its Corresponding Source, such as this repository's URL and the commit
  you run (with your own changes, if any).
- **The model** is under Mistral's own license: see [docs/nemochonk.md](docs/nemochonk.md#licenses-and-sources).

## AI use

Written following the American Physical Society's policy on the appropriate use of AI tools. An AI tool is not an
author: the author of the commits is accountable for this work.

- **Tool and version:** Claude Code (Anthropic), command-line agent, with the model Claude Opus 5.5 (`claude-opus-5-5`),
  in December 2026.
- **How it assisted:** it wrote this file and the fork notices, and translated `README.md` and `docs/nemochonk.md` into
  Japanese. How the model support itself was written and verified is in [docs/nemochonk.md](docs/nemochonk.md#ai-use).
- **How it was directed and verified:** the author asked for the Japanese versions and for this branch to be upstream's
  `main` with the fork's documentation on top. The translations were checked against the English
  files section by section (the same headings, option lists and code blocks).
