# llm-cpp: Add ChatGPT or Claude to C++ with one file.

English | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

[![Latest release](https://img.shields.io/github/v/release/Mattbusel/llm-cpp)](https://gitlab.com/mattbusel/llm-cpp/-/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**The AI boom shipped SDKs for every language *except the one the world runs on.*** C++ runs the engines, trading systems and devices of the world, and it was left out of the AI SDK boom. llm-cpp is 26 single-header C++17 libraries: drop in one file and your code streams, retries, caches, prices prompts before sending, forces JSON to a schema and strips personal data. No SDK, no package manager.

| **26** | **0** | **271** | **14** |
|---|---|---|---|
| [single-header libraries](https://github.com/Mattbusel/llm-cpp/blob/main/docs/REFERENCE.md) | [SDKs or package managers required](https://github.com/Mattbusel/llm-cpp) | [release downloads](https://github.com/Mattbusel/llm-cpp/releases) | [GitHub stars](https://github.com/Mattbusel/llm-cpp/stargazers) |

```sh
curl -fsSLO https://gitlab.com/mattbusel/llm-cache/-/raw/main/include/llm_cache.hpp
```

then `#define LLM_CACHE_IMPLEMENTATION` and `#include "llm_cache.hpp"` in one .cpp · C++17

**Already done.**

- **26 libraries, one file each.** Streaming, retries, caching, cost estimates, schema-forced JSON, redaction and more.
- **Prices a prompt before it is sent.** Know the cost of a call before you make it.
- **Strips personal data and API keys.** Redaction runs before anything leaves the process.

**Where this goes.**

- **AI inside every native application.** Built so adding a model to a C++ codebase is an include, not a dependency project.
- **Models in engines and devices.** Where this goes: games, tools and hardware that reason locally or in the cloud.

Project site: https://mattbusel.github.io/llm-cpp/

## Install

```bash
curl -fsSLO https://gitlab.com/mattbusel/llm-cache/-/raw/main/include/llm_cache.hpp
```

## Use

```cpp
#define LLM_CACHE_IMPLEMENTATION
#include "llm_cache.hpp"
```

Do that in one `.cpp`. Compile as C++17.

[All 26 headers (.zip)](https://gitlab.com/mattbusel/llm-cpp/-/releases/permalink/latest/downloads/llm-cpp-headers.zip) · [Catalogue site](https://llm-cpp.vercel.app/) · [Reference](docs/REFERENCE.md)

More: [docs/DETAILS.md](docs/DETAILS.md)

License: MIT