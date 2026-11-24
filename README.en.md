<div align="center">

[简体中文](./README.md) &nbsp;·&nbsp; **English**

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-en-light.svg" />
  <img src="./assets/hero-en-light.svg" alt="Silas Yang (Haoran Yang) Profile Banner" width="100%" />
</picture>

</div>

<br />

## Overview

**Silas Yang (Haoran Yang)** — Year 1 **Engineering Group** student at the **University of Nottingham Ningbo China (UNNC)**.

Working across **Ubuntu 24.04**, **Windows 11**, and **Kali Linux**, I focus on **Rust / C++ systems and CLI tooling, AI agent security and workflows, robotics (ROS2), and deep learning (PyTorch)**—favoring local-first, well-bounded, and verifiable engineering.

<table width="100%">
  <thead>
    <tr>
      <th width="33%" align="left">Systems &amp; CLI Tooling</th>
      <th width="34%" align="left">AI Agent Tooling &amp; Security</th>
      <th width="33%" align="left">Robotics &amp; Machine Learning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">Building local-first CLIs, full-screen terminal applications, and diagnostic utilities with Rust, C++, and Python.</td>
      <td valign="top">Designing controllable agent workflows, defense-in-depth browser guardrails, MCP servers, and cross-tool context handoff.</td>
      <td valign="top">Studying and experimenting with robotics pipelines and deep learning systems using ROS2 and PyTorch.</td>
    </tr>
  </tbody>
</table>

<details>
<summary><code>$ cat ~/.profile</code> — Profile Summary</summary>

```toml
[profile]
name = "Silas Yang (Haoran Yang)"
institution = "University of Nottingham Ningbo China (UNNC)"
program = "Engineering Group (Year 1)"

[environment]
os = ["Ubuntu 24.04", "Windows 11", "Kali Linux"]
languages = ["Rust", "C++", "Python"]
frameworks = ["PyTorch", "ROS2"]

[contact]
personal = "haoranyoung09@gmail.com"
education = "ssyhy21@nottingham.edu.cn"
```

</details>

---

## Technical Stack

<table width="100%">
  <tbody>
    <tr>
      <td width="22%"><strong>Languages</strong></td>
      <td>
        <img src="https://img.shields.io/badge/Rust-1f242c?style=flat-square&logo=rust&logoColor=e2e8f0" alt="Rust" />
        <img src="https://img.shields.io/badge/C%2B%2B-1f242c?style=flat-square&logo=cplusplus&logoColor=659AD2" alt="C++" />
        <img src="https://img.shields.io/badge/Python-1f242c?style=flat-square&logo=python&logoColor=4B8BBE" alt="Python" />
      </td>
    </tr>
    <tr>
      <td><strong>AI &amp; Robotics</strong></td>
      <td>
        <img src="https://img.shields.io/badge/PyTorch-1f242c?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
        <img src="https://img.shields.io/badge/ROS2-1f242c?style=flat-square&logo=ros&logoColor=e2e8f0" alt="ROS2" />
      </td>
    </tr>
    <tr>
      <td><strong>Operating Systems</strong></td>
      <td>
        <img src="https://img.shields.io/badge/Ubuntu_24.04-1f242c?style=flat-square&logo=ubuntu&logoColor=E95420" alt="Ubuntu 24.04" />
        <img src="https://img.shields.io/badge/Windows_11-1f242c?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzRCOUNFMiI%2BPHBhdGggZD0iTTAgMGgxMS4zNzd2MTEuMzcySDB6bTEyLjYyMyAwSDI0djExLjM3MkgxMi42MjN6TTAgMTIuNjIzaDExLjM3N1YyNEgwem0xMi42MjMgMEgyNFYyNEgxMi42MjN6Ii8%2BPC9zdmc%2B" alt="Windows 11" />
        <img src="https://img.shields.io/badge/Kali_Linux-1f242c?style=flat-square&logo=kalilinux&logoColor=5DA9E9" alt="Kali Linux" />
      </td>
    </tr>
  </tbody>
</table>

---

## Selected Projects

<table width="100%">
  <thead>
    <tr>
      <th width="24%" align="left">Project</th>
      <th width="22%" align="left">Focus</th>
      <th width="54%" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/haoranyoung09-sys/original-agent">original-agent</a></strong>
      </td>
      <td valign="top">
        <code>Rust</code> <code>TUI</code><br />
        <code>Coding Agent</code>
      </td>
      <td valign="top">
        Rust terminal coding agent supporting Anthropic and OpenAI-compatible backends, with a full-screen terminal UI, in-process file undo, and local session archives.
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/haoranyoung09-sys/passguard-web-agent">passguard-web-agent</a></strong>
      </td>
      <td valign="top">
        <code>Python</code> <code>Playwright</code><br />
        <code>MCP</code> <code>Security</code>
      </td>
      <td valign="top">
        Playwright-based AI Agent Skill, local browser security proxy, and stdio MCP server using DOM element refs (<code>@e1</code>, <code>@e2</code>) with human-in-the-loop auth, out-of-band OS confirmation, write interception, and verifiable audit logs.
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/haoranyoung09-sys/course-integrity">course-integrity</a></strong>
      </td>
      <td valign="top">
        <code>Rust</code> <code>SQLite</code><br />
        <code>CLI</code>
      </td>
      <td valign="top">
        Local-first coursework precheck CLI for English and Chinese writing—extracting <code>.txt</code>, <code>.md</code>, <code>.docx</code>, and text-based PDFs, auditing hidden characters, checking local SQLite corpus overlap, and generating offline reports (descriptive review signals only).
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/haoranyoung09-sys/contextbridge-handoff">contextbridge-handoff</a></strong>
      </td>
      <td valign="top">
        <code>Python</code> <code>CLI</code><br />
        <code>Zero-Dep</code>
      </td>
      <td valign="top">
        Offline, zero-dependency Python CLI for handing project context between Codex, Claude Code, and Cursor—combining explicit task snapshots with Git metadata into reviewable handoff prompts.
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong><a href="https://github.com/haoranyoung09-sys/ci-diagnose">ci-fail-diagnose</a></strong>
      </td>
      <td valign="top">
        <code>CI/CD</code> <code>Diagnostics</code><br />
        <code>GitHub Actions</code>
      </td>
      <td valign="top">
        Diagnostic assistant for failing CI and GitHub Actions—classifying logs, quoting redacted evidence, proposing one minimal fix, and outlining verification steps (advisory only, not a merge decision).
      </td>
    </tr>
  </tbody>
</table>

---

## Contact

Open to discussions on engineering projects, systems tooling, and academic collaboration.

<table width="100%">
  <tbody>
    <tr>
      <td width="22%"><strong>Personal Email</strong></td>
      <td><a href="mailto:haoranyoung09@gmail.com"><code>haoranyoung09@gmail.com</code></a></td>
    </tr>
    <tr>
      <td><strong>Education Email</strong></td>
      <td><a href="mailto:ssyhy21@nottingham.edu.cn"><code>ssyhy21@nottingham.edu.cn</code></a></td>
    </tr>
  </tbody>
</table>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img src="./assets/footer-light.svg" alt="Footer" width="100%" />
  </picture>
</div>
