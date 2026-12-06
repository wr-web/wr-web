<div align="center">
  <img src="assets/avatar-circle.svg" width="96" height="96" alt="Wang Rui" />
</div>

<p align="center">
  <strong>Wang Rui</strong><br/>
  I build code-reading agents and the runtimes they need.
</p>

I work on agent systems: code-reading agents, agent runtimes, and the tooling around them. I am a graduate student at UCAS HIAS, advised by [Jian Zhang](https://lcs.ios.ac.cn/~zj/zj_chn.html) at the State Key Lab of Computer Science, ISCAS. Most of my open-source work is in [openclaw](https://github.com/openclaw/openclaw).

## Agent work

- ***RCSAgent: An LLM Agent Approach to Reference-Counting Semantics Recovery*** (ICSME 2026, first author) — a ReAct agent for reference-counting semantics. [DOI](https://doi.org/10.1109/ICSME67971.2026.00052)
- **[openclaw](https://github.com/openclaw/openclaw)**: 93 pull requests, 41 merged, across agent orchestration, the AI runtime, streaming markdown, and chat integrations.

## Development

Most of my engineering is in the agent runtime: orchestration, tool permissions, provider routing, streaming, and delivery edges.

- [#197323](https://github.com/openclaw/openclaw/pull/197323) — suspended subagent descendants no longer hold a completion
- [#186942](https://github.com/openclaw/openclaw/pull/186942) — LiteLLM thought signatures round-trip on `openai-completions` routes
- [#197483](https://github.com/openclaw/openclaw/pull/197483) — an escaped backtick no longer opens a streamed code span
- [#186751](https://github.com/openclaw/openclaw/pull/186751) — Telegram keeps reply text when delivery-time media loading fails

I work mostly in TypeScript, Python, and C/C++; the rest of the stack is Linux, Git, Docker, LLVM, and angr.

## Defect work

Reference counting is a second thread. A failed `PyList_SetItem` or `PyTuple_SetItem` steals a reference; a second decref frees memory the caller still owns. RCSAgent recovers those semantics; the patches below are the same bug reproduced across codebases.

- [calibre](https://github.com/kovidgoyal/calibre/pull/3119) (27k stars), [PaddlePaddle](https://github.com/PaddlePaddle/Paddle/pull/77448) (24k), [Apache Arrow](https://github.com/apache/arrow/pull/49916) (17k), [astropy](https://github.com/astropy/astropy/pull/19720) (5.4k), and a dozen smaller codebases: the same stolen-reference pattern
- [CPython](https://github.com/python/cpython) (78k stars): three issues on reference-counting semantics and memory errors ([#142618](https://github.com/python/cpython/issues/142618), [#141037](https://github.com/python/cpython/issues/141037), [#123722](https://github.com/python/cpython/issues/123722)); the [`PyList_SetItem` contract](https://discuss.python.org/t/105805) and [reference-counting semantics](https://discuss.python.org/t/105283) were discussed on Python Discourse
- [ROS2 `rosidl_python`](https://github.com/ros2/rosidl_python/issues/217): a Clang Static Analyzer memory-bug report; maintainer clalancette's merged [PR #218](https://github.com/ros2/rosidl_python/pull/218), opened from the report, fixed the first bug

## Background

- **Hangzhou Dianzi University**: undergraduate, Vidar-Team, CTF and security.
- **UCAS HIAS**: graduate student, computer science.
- **ISCAS**: State Key Lab of Computer Science, research.

Before openclaw, I spent time in CTF with Vidar-Team at HDU, and wrote a [solve script](https://github.com/angr/angr-doc/pull/416) for angr's Android-native examples.

## Contact

- Blog: [wr-web.github.io](https://wr-web.github.io)
- Python Discourse: [@wr-web](https://discuss.python.org/u/wr-web)
- X: [@RustRt168](https://twitter.com/RustRt168)
- Bilibili: [13582048](https://space.bilibili.com/13582048)

<sub>Last updated December 2026.</sub>
