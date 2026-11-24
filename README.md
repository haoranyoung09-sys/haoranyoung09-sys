<div align="center">

**简体中文** &nbsp;·&nbsp; [English](./README.en.md)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-zh-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-zh-light.svg" />
  <img src="./assets/hero-zh-light.svg" alt="Silas Yang (Haoran Yang) 个人主页横幅" width="100%" />
</picture>

</div>

<br />

## 简介

**Silas Yang (Haoran Yang)**，**宁波诺丁汉大学（University of Nottingham Ningbo China, UNNC）Engineering Group** 大一在读。

日常在 **Ubuntu 24.04**、**Windows 11** 与 **Kali Linux** 环境下进行开发与学习，关注 **Rust / C++ 系统与终端工具、AI Agent 安全与工程化工作流、机器人（ROS2）与深度学习（PyTorch）**，偏好本地优先、边界清晰、可验证的工程实现。

<table width="100%">
  <thead>
    <tr>
      <th width="33%" align="left">系统与终端工具</th>
      <th width="34%" align="left">AI Agent 工具与安全</th>
      <th width="33%" align="left">机器人与机器学习</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">使用 Rust、C++ 与 Python 构建本地优先 CLI、交互式终端应用与自动化诊断工具。</td>
      <td valign="top">探索可控的 Agent 工作流、浏览器纵深防御护栏、MCP 服务以及跨工具上下文交接。</td>
      <td valign="top">围绕 ROS2 与 PyTorch 开展工程基础训练、系统集成与模型实验。</td>
    </tr>
  </tbody>
</table>

<details>
<summary><code>$ cat ~/.profile</code> — 展开配置摘要</summary>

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

## 技术栈

<table width="100%">
  <tbody>
    <tr>
      <td width="22%"><strong>编程语言</strong></td>
      <td>
        <img src="https://img.shields.io/badge/Rust-1f242c?style=flat-square&logo=rust&logoColor=e2e8f0" alt="Rust" />
        <img src="https://img.shields.io/badge/C%2B%2B-1f242c?style=flat-square&logo=cplusplus&logoColor=659AD2" alt="C++" />
        <img src="https://img.shields.io/badge/Python-1f242c?style=flat-square&logo=python&logoColor=4B8BBE" alt="Python" />
      </td>
    </tr>
    <tr>
      <td><strong>AI 与机器人</strong></td>
      <td>
        <img src="https://img.shields.io/badge/PyTorch-1f242c?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
        <img src="https://img.shields.io/badge/ROS2-1f242c?style=flat-square&logo=ros&logoColor=e2e8f0" alt="ROS2" />
      </td>
    </tr>
    <tr>
      <td><strong>操作系统</strong></td>
      <td>
        <img src="https://img.shields.io/badge/Ubuntu_24.04-1f242c?style=flat-square&logo=ubuntu&logoColor=E95420" alt="Ubuntu 24.04" />
        <img src="https://img.shields.io/badge/Windows_11-1f242c?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzRCOUNFMiI%2BPHBhdGggZD0iTTAgMGgxMS4zNzd2MTEuMzcySDB6bTEyLjYyMyAwSDI0djExLjM3MkgxMi42MjN6TTAgMTIuNjIzaDExLjM3N1YyNEgwem0xMi42MjMgMEgyNFYyNEgxMi42MjN6Ii8%2BPC9zdmc%2B" alt="Windows 11" />
        <img src="https://img.shields.io/badge/Kali_Linux-1f242c?style=flat-square&logo=kalilinux&logoColor=5DA9E9" alt="Kali Linux" />
      </td>
    </tr>
  </tbody>
</table>

---

## 开源项目

<table width="100%">
  <thead>
    <tr>
      <th width="24%" align="left">项目</th>
      <th width="22%" align="left">技术方向</th>
      <th width="54%" align="left">说明</th>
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
        使用 Rust 构建的终端编程助手，支持 Anthropic 与 OpenAI 兼容 API，内置全屏终端宿主、进程内文件改动回退与本地会话归档。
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
        基于 Playwright 的 AI Agent Skill、本地浏览器安全代理与 stdio MCP 服务器；采用 DOM 元素引用（<code>@e1</code>、<code>@e2</code>），并实施人工登录门控、带外 OS 确认、写请求拦截与可验证审计日志。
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
        面向中英文课程写作的本地优先预检工具，支持 <code>.txt</code> / <code>.md</code> / <code>.docx</code> 与文字层 PDF 文本提取、隐藏字符清单、本地 SQLite 语料比对与离线报告生成（仅输出描述性复核信号）。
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
        零运行时依赖的离线 Python CLI，用于在 Codex、Claude Code 与 Cursor 之间交接项目上下文，将显式任务记录与 Git 元数据一并归档并生成可审查的交接提示词。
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
        CI 失败与 GitHub Actions 标红时的排障助手：自动对日志分类、引用脱敏后的关键证据、提出最小修复方案并说明验证步骤（仅作建议参考，不作为合并决策）。
      </td>
    </tr>
  </tbody>
</table>

---

## 联系方式

欢迎就工程项目、系统开发或学术问题交流联系。

<table width="100%">
  <tbody>
    <tr>
      <td width="22%"><strong>个人邮箱</strong></td>
      <td><a href="mailto:haoranyoung09@gmail.com"><code>haoranyoung09@gmail.com</code></a></td>
    </tr>
    <tr>
      <td><strong>教育邮箱</strong></td>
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
