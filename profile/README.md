<p align="center">
  <a href="https://deprecify.pages.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/brand/png/deprecify-logo-white.png">
      <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/brand/png/deprecify-logo.png" alt="Deprecify" height="64">
    </picture>
  </a>
</p>

<p align="center"><b>Catch API changes before they break your app.</b></p>

<p align="center">
  AI models and APIs are retired on fixed dates. We build open-source tools that find the code
  still using them, say how long you have, and fix the common cases, checked by your own tests.
</p>

<p align="center">
  <a href="https://pypi.org/project/deprecify/"><img src="https://img.shields.io/pypi/v/deprecify?label=PyPI" alt="PyPI"></a>
  <a href="https://github.com/marketplace/actions/deprecify"><img src="https://img.shields.io/badge/GitHub%20Marketplace-Deprecify-2b59ff?logo=github" alt="GitHub Marketplace"></a>
  <a href="https://deprecify.pages.dev"><img src="https://img.shields.io/badge/Website-deprecify.pages.dev-2b59ff" alt="Website"></a>
  <a href="https://github.com/Deprecify-Labs/deprecify/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/images/readme-hero.jpg" alt="deprecify check on a small project: two overdue deprecations and GPT-4o shutting down on 14 January 2027, beside a 3D tower of API calls at sunset" width="820">
</p>

## 📦 Our repositories

| Repository | What it is |
|---|---|
| 🌅 [**deprecify**](https://github.com/Deprecify-Labs/deprecify) | The tool. A command line, a local dashboard, a GitHub Action and an MCP server that find deprecated APIs and retired AI models in Python, JavaScript/TypeScript and Java code, and fix the common cases with tested recipes. |
| 🧪 [**deprecify-demo**](https://github.com/Deprecify-Labs/deprecify-demo) | A small support bot that still calls OpenAI the 0.x way with `gpt-4o`. The Action runs on it for real: the checks, the code scanning alerts, and the pull requests it opens, each with the tests run before and after. |
| 🏠 [**.github**](https://github.com/Deprecify-Labs/.github) | This page, and the organisation's shared settings. |

## ⚡ Try it in 30 seconds

```bash
pipx install deprecify        # or: uv tool install deprecify
deprecify check .             # what is retiring, where, and when
deprecify ui .                # the dashboard (pipx install "deprecify[ui]")
```

No pipx? `uvx deprecify check .` runs it with nothing installed.
[Every way to install](https://github.com/Deprecify-Labs/deprecify#get-started-in-30-seconds).

## 🔍 What it does

| Step | What happens |
|---|---|
| 🔎 **Find** | Every call, endpoint and model ID a known deprecation reaches, from 153 deprecations across 19 providers (OpenAI, Google Gemini, Anthropic, Mistral, Groq and more). |
| ⏳ **Sort by deadline** | Overdue, within 30 days, within 90 days, later: with the provider's own notice for each one. |
| 🛠️ **Fix** | `deprecify migrate` rewrites what its recipes cover, and `--verify` keeps only what passes your tests. |
| 🤖 **In CI** | The [GitHub Action](https://github.com/marketplace/actions/deprecify) comments on pull requests, fills code scanning, and opens one pull request per fix. It never merges anything. |
| 🔒 **Local** | `check` reads your code on your machine and never runs it. No account, no upload. |

<p align="center">
  <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/images/how-it-works.png" alt="How Deprecify works: scan the code, match it against known deprecations, sort by deadline, then fix with recipes checked by the project's tests" width="820">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/images/dashboard-overview.jpg" alt="The Deprecify dashboard: what is past its sunset, the next deadline, and every API by risk" width="820">
  <br/><em>The dashboard, <code>deprecify ui</code>, on your own machine.</em>
</p>

## 🧭 Explore

[Deprecify on twelve open-source AI projects](https://deprecify.pages.dev/explore), such as AutoGPT,
mem0 and LLM: what each one uses that is retiring, and where.

## 🔗 Links

[Website](https://deprecify.pages.dev) · [Docs](https://deprecify.pages.dev/docs) · [Guide](https://github.com/Deprecify-Labs/deprecify/blob/main/docs/GUIDE.md) · [Limitations](https://github.com/Deprecify-Labs/deprecify/blob/main/docs/LIMITATIONS.md) · [Changelog](https://github.com/Deprecify-Labs/deprecify/blob/main/CHANGELOG.md) · [Security](https://github.com/Deprecify-Labs/deprecify/security/policy)

🚧 Built in public by one developer. Questions and ideas are welcome in
[Discussions](https://github.com/Deprecify-Labs/deprecify/discussions), and a ⭐ on
[deprecify](https://github.com/Deprecify-Labs/deprecify) helps others find it.
