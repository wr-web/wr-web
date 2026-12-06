<div align="center">
  <img src="assets/masthead.svg?v=2" width="100%" alt="Wang Rui. Program analysis and LLM agents. 41 pull requests merged in openclaw, 16 other Python/C projects with merged fixes, and 97.7% precision on documented APIs." />
</div>

I work on program analysis and LLM agents, and the question I keep returning to is ownership: when a C function returns a pointer, who is responsible for the reference?

RCSAgent is my attempt to answer that for CPython by reading the source instead of the documentation. The same ownership bug has taken me through the C extensions of calibre, PaddlePaddle, and Apache Arrow. I am a graduate student at UCAS HIAS and work with the State Key Lab of Computer Science at ISCAS; I also spend a lot of time in openclaw, fixing the edges that only show up in real use.

## Research

RCSAgent infers reference-counting semantics for Python/C APIs from the CPython source. It is a ReAct-style agent with tools for function- and file-level reading, cross-reference tracking, and `PyObject` inspection, which lets it follow ownership across macro expansion, field assignments, and inter-procedural control flow.

On documented public APIs it reaches 97.7% precision and 96.1% F1. On undocumented `PyAPI_FUNC` entries it reaches 94.9% precision and 97.3% F1. It also finds every instance of CPython's recently introduced immortal-object semantics.

<img src="assets/paper.svg" width="100%" alt="ICSME 2026 paper: RCSAgent, An LLM Agent Approach to Reference-Counting Semantics Recovery. 97.7% precision and 96.1% F1 on documented APIs; 94.9% precision and 97.3% F1 on undocumented APIs." />

The paper appeared at ICSME 2026, pages 514–525. Read it through its [DOI record](https://doi.org/10.1109/ICSME67971.2026.00052), on [IEEE Xplore](https://ieeexplore.ieee.org/document/11756117), or on the [conference site](https://conf.researchr.org/details/icsme-2026/icsme-2026-papers/18/RCSAgent-An-LLM-Agent-Approach-to-Reference-Counting-Semantics-Recovery).

## Open source

Most of my work is in [openclaw](https://github.com/openclaw/openclaw) (396k stars): 93 pull requests, 41 merged, across agents, the AI runtime, streaming markdown, and chat integrations.

The rest is mostly one bug in the Python/C ecosystem. A failed `PyList_SetItem` or `PyTuple_SetItem` steals a reference; a second decref frees memory the caller still owns. The patch is small, but each codebase needs its own reproduction:

- [calibre](https://github.com/kovidgoyal/calibre/pull/3119) (27k stars), [PaddlePaddle](https://github.com/PaddlePaddle/Paddle/pull/77448) (24k), [Apache Arrow](https://github.com/apache/arrow/pull/49916) (17k): use-after-free on `PyTuple_SetItem` and `PyList_SetItem`
- [astropy](https://github.com/astropy/astropy/pull/19720) (5.4k), [hyperion.ng](https://github.com/hyperion-project/hyperion.ng/pull/2010) (4k), [domoticz](https://github.com/domoticz/domoticz/pull/6814) (3.9k): the same stolen-reference pattern
- [python-igraph](https://github.com/igraph/python-igraph/pull/885), [pygame-ce](https://github.com/pygame-community/pygame-ce/pull/3793), [jep](https://github.com/ninia/jep/pull/636), [zfec](https://github.com/tahoe-lafs/zfec/pull/137), [CleverCSV](https://github.com/alan-turing-institute/CleverCSV/pull/163), [pyquante2](https://github.com/rpmuller/pyquante2/pull/20), [neologdn](https://github.com/ikegami-yukino/neologdn/pull/31), [morloc](https://github.com/morloc-project/morloc/pull/53), [geaflow](https://github.com/apache/geaflow/pull/725): smaller codebases, related memory fixes
- [CPython](https://github.com/python/cpython) (78k stars): three issues on reference-counting semantics and memory errors ([#142618](https://github.com/python/cpython/issues/142618), [#141037](https://github.com/python/cpython/issues/141037), [#123722](https://github.com/python/cpython/issues/123722))
- [angr-doc](https://github.com/angr/angr-doc/pull/416): a solve script for the Android-native example, 2022

In openclaw, the changes are also small and specific:

- [#197323](https://github.com/openclaw/openclaw/pull/197323) — suspended subagent descendants no longer hold a completion
- [#186942](https://github.com/openclaw/openclaw/pull/186942) — LiteLLM thought signatures round-trip on `openai-completions` routes
- [#197483](https://github.com/openclaw/openclaw/pull/197483) — an escaped backtick no longer opens a streamed code span
- [#186751](https://github.com/openclaw/openclaw/pull/186751) — Telegram keeps reply text when delivery-time media loading fails

Before openclaw, I spent time in CTF with Vidar-Team at HDU. The habits stuck: read the binary, question the documentation, and reproduce the bug before fixing it.

## Projects

- **[agent-deck](https://github.com/wr-web/agent-deck)**: a local browser workspace for running several agent CLIs and shells in one saved, resizable deck. TypeScript.
- **[dsh-context-tree](https://github.com/wr-web/dsh-context-tree)**: trajectory-tree context, exact-turn forks, and bounded cross-session recall for DeepSeek Harness. JavaScript.
- **[wr-web.github.io](https://wr-web.github.io)**: notes on CTF, kernel internals, symbolic execution, and LLVM. Hexo.

## Background

- **Hangzhou Dianzi University**: undergraduate, Vidar-Team, CTF and security.
- **UCAS HIAS**: graduate student, computer science.
- **ISCAS**: State Key Lab of Computer Science, research.

I work mostly in C and C++, Python, and TypeScript, with Kotlin and Bash when the problem asks for them. The tools around that are LLVM, angr, the CPython C API, Linux, Git, and Docker.

## Contact

- Blog: [wr-web.github.io](https://wr-web.github.io)
- X: [@RustRt168](https://twitter.com/RustRt168)
- Bilibili: [13582048](https://space.bilibili.com/13582048)

<sub>Last updated December 2026.</sub>
