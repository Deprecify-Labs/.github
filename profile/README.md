<p align="center">
  <a href="https://deprecify.pages.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/brand/png/deprecify-logo-white.png">
      <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/brand/png/deprecify-logo.png" alt="Deprecify" height="64">
    </picture>
  </a>
</p>

<p align="center">
  <b>Know what will break your app, and fix it first.</b>
  <br/>
  Deprecify is a free, open-source tool that checks your code for API shutdowns, unsafe packages,
  licence conflicts and risky lines. It runs on your own computer, and shows you every fix before
  anything changes.
</p>

<p align="center">
  <a href="https://pypi.org/project/deprecify/"><img src="https://img.shields.io/pypi/v/deprecify?label=PyPI" alt="PyPI"></a>
  <a href="https://github.com/marketplace/actions/deprecify"><img src="https://img.shields.io/badge/GitHub%20Marketplace-Deprecify-2b59ff?logo=github" alt="GitHub Marketplace"></a>
  <a href="https://deprecify.pages.dev"><img src="https://img.shields.io/badge/Website-deprecify.pages.dev-2b59ff" alt="Website"></a>
  <a href="https://github.com/Deprecify-Labs/deprecify/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <a href="https://deprecify.pages.dev/try"><b>Try it in your browser</b></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Deprecify-Labs/deprecify#whats-new-in-version-2">What's new in version 2</a> &nbsp;&middot;&nbsp;
  <a href="https://deprecify.pages.dev/docs">Docs</a>
</p>

<p align="center">
  <a href="https://github.com/Deprecify-Labs/deprecify"><img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/docs/images/readme-hero.jpg" alt="Deprecify, version 2: know what will break your app, and fix it first. The dashboard at sunset, with a health score of 50 out of 100" width="820"></a>
</p>

## Get started

You need Python 3.12 or newer.

```bash
pipx install deprecify        # or: uv tool install deprecify
deprecify ui                  # the dashboard, in your browser
deprecify audit               # the same list, in the terminal
```

No pipx? [Every way to install it](https://github.com/Deprecify-Labs/deprecify#get-started-in-30-seconds). It reads
Python, JavaScript, TypeScript and Java, on macOS, Linux and Windows.

## What it does

| | What you get |
|---|---|
| **API shutdowns** | The lines that use an API or an AI model with an end date: 153 announced changes from 19 providers |
| **Unsafe packages** | Known security problems and harmful packages, checked against a public list that is new every day |
| **Your own code** | Secret keys, unsafe database queries, switched-off certificate checks, risky workflows |
| **Packages and licences** | What is old or never used, which lines an upgrade breaks, and what each licence asks of you |
| **Fix it** | The change is made on a copy, tested with your own tests, and shown in red and green. Then you save it to a new branch |
| **Pull requests** | The [GitHub Action](https://github.com/marketplace/actions/deprecify) says what is new and what is fixed. It never merges anything |
| **AI assistants** | Claude Code, Codex, Cursor and Antigravity can ask before they write code or add a package |

<p align="center">
  <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/website/public/shots/packages.webp" alt="The Packages page: a chart with the app in the middle, the packages it chose around it, and what they bring in on the outside, coloured by how healthy each one is" width="820">
  <br/><em>Every package in one chart: your app in the middle, and what each package brings in.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Deprecify-Labs/deprecify/main/website/public/shots/fix.webp" alt="The Fix it page: the changed files in red and green, and the project's own tests passing before and after" width="820">
  <br/><em>Fix it: every changed line, and your own tests before and after.</em>
</p>

Your code is read, never run and never uploaded. There is no account and no tracking:
[what leaves your computer](https://deprecify.pages.dev/security).

## Our repositories

| Repository | What it is |
|---|---|
| [**deprecify**](https://github.com/Deprecify-Labs/deprecify) | The tool: the dashboard, the command line, the GitHub Action and the server for AI assistants |
| [**deprecify-demo**](https://github.com/Deprecify-Labs/deprecify-demo) | A small app that still uses retired OpenAI code. The Action runs on it for real, and opens the pull requests that fix it |
| [**.github**](https://github.com/Deprecify-Labs/.github) | This page |

## See it on real projects

We check [twelve open-source AI projects](https://deprecify.pages.dev/explore) every week, such as AutoGPT, mem0 and
LLM. Open one to see its whole dashboard.

[Website](https://deprecify.pages.dev) · [Guide](https://deprecify.pages.dev/docs/guide) · [How accurate it is](https://github.com/Deprecify-Labs/deprecify/blob/main/benchmarks/RESULTS.md) · [Limitations](https://github.com/Deprecify-Labs/deprecify/blob/main/docs/LIMITATIONS.md) · [Changelog](https://github.com/Deprecify-Labs/deprecify/blob/main/CHANGELOG.md) · [Security](https://github.com/Deprecify-Labs/deprecify/security/policy)

Built in public. Questions and ideas are welcome in
[Discussions](https://github.com/Deprecify-Labs/deprecify/discussions), and a star on
[deprecify](https://github.com/Deprecify-Labs/deprecify) helps others find it.
