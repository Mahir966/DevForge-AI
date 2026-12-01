<div align="center">
  <img src="assets/devforge-ai-banner.svg" alt="DevForge AI — Build better software" width="100%" />

  <h1>DevForge AI</h1>
  <p><strong>A practical, skills-based AI developer assistant.</strong></p>
  <p>Understand · Debug · Review · Refactor · Architect · Document</p>

  <p>
    <img alt="Version" src="https://img.shields.io/badge/version-0.1.2-6366f1?style=for-the-badge" />
    <img alt="Plugin type" src="https://img.shields.io/badge/type-skills--based-0ea5e9?style=for-the-badge" />
    <img alt="Languages" src="https://img.shields.io/badge/languages-18-8b5cf6?style=for-the-badge" />
    <img alt="Status" src="https://img.shields.io/badge/status-active-16a34a?style=for-the-badge" />
  </p>
  <p>
    <a href="#features">Features</a> ·
    <a href="#supported-languages">Languages</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#project-structure">Structure</a> ·
    <a href="#safety--limitations">Safety</a>
  </p>
</div>

---

## ✨ Overview

**DevForge AI** is a skills-based developer assistant for practical software engineering work. It helps explain code, investigate bugs, review implementation quality, suggest focused refactors, plan maintainable architectures, design APIs, and produce technical documentation.

The project is delivered as an agent plugin with a reusable `developer-workflow` skill. It provides guidance and analysis based on the code and context supplied by the user; it is not a code execution environment.

## 🚀 Features

| Capability | What it helps with |
|---|---|
| 🧠 Code understanding | Explain purpose, control flow, modules, functions, classes, and dependencies |
| 🐛 Debugging | Identify likely root causes and propose focused fixes |
| 🔍 Code review | Prioritize findings by severity, impact, and remediation |
| ♻️ Refactoring | Improve readability and maintainability while preserving behavior |
| 🏗️ Architecture | Plan components, boundaries, data flow, and technical trade-offs |
| 🔌 API design | Define endpoints, methods, schemas, authentication, and error behavior |
| 📝 Documentation | Draft clear setup guides, references, and developer documentation |
| 🛡️ Secure coding | Review defensive coding practices and recommend safer patterns |

## 🧰 Supported languages

DevForge AI's workflow includes guidance for these 18 languages:

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=222" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img alt="HTML" src="https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white" />
  <img alt="CSS" src="https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white" />
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" />
  <img alt="C" src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=222" />
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white" />
  <img alt="C sharp" src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white" />
  <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white" />
  <img alt="Bash" src="https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white" />
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
  <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white" />
  <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white" />
  <img alt="Ruby" src="https://img.shields.io/badge/Ruby-CC342D?logo=ruby&logoColor=white" />
</p>

## 📦 Installation

This repository contains the plugin source package. It is not a standalone desktop application or a command-line tool.

1. Download this repository as a ZIP, or clone it:
   ```bash
   git clone https://github.com/OWNER/REPOSITORY.git
   ```
2. Keep the root `plugin.json`, `.codex-plugin/`, `assets/`, and `skills/` paths intact.
3. Import or upload the plugin folder using the plugin/agent installation flow supported by your ChatGPT or compatible host environment.
4. Open the plugin and try one of the prompts below.

> The exact import steps depend on the host platform and its current plugin support. This repository does not include a remote server or an MCP service to deploy.

## 💬 Example prompts

```text
Explain the structure of this code and identify the main responsibilities.

Debug this error. Explain the likely root cause before suggesting a minimal fix.

Review this code for correctness, maintainability, and defensive security issues.

Suggest a maintainable architecture for this project and explain the trade-offs.

Create clear technical documentation for the supplied project files.
```

## 🗂️ Project structure

```text
DevForge-AI/
├── .codex-plugin/
│   └── plugin.json                 # Host/plugin metadata
├── assets/
│   ├── devforge-ai-icon.png        # Light/default icon
│   ├── devforge-ai-icon-dark.png   # Dark-theme icon
│   └── devforge-ai-banner.svg      # Animated repository banner
├── skills/
│   └── developer-workflow/
│       └── SKILL.md                # Core developer workflow instructions
├── plugin.json                     # Plugin manifest
└── README.md
```

## 🧭 How the workflow responds

DevForge AI follows a consistent engineering workflow:

1. **Understand the context** — identify the language, goal, constraints, and available evidence.
2. **Analyze** — explain the relevant code path, likely causes, or design considerations.
3. **Recommend** — prioritize focused, maintainable changes over unnecessary rewrites.
4. **Verify responsibly** — suggest tests and checks without claiming they were run unless an authorized tool actually ran them.
5. **Document** — provide copy-ready explanations, examples, and technical notes.

## 🔐 Safety & limitations

- Do not include API keys, passwords, private tokens, or personal credentials in prompts or repository files.
- Review and redact secrets before sharing source code, logs, or configuration.
- Security guidance is intended for defensive analysis, secure coding, and systems the user owns or is explicitly authorized to assess.
- The skills-only edition does **not** execute code, run builds or tests, access a local filesystem, or independently connect to GitHub repositories or external services.
- Direct repository operations require a separately configured and authorized integration.
- Treat generated fixes as proposals until they have been reviewed and tested in the appropriate environment.

## 🏷️ Repository topics

`ai-assistant` `developer-tools` `coding-assistant` `code-analysis` `debugging` `code-review` `refactoring` `software-architecture` `technical-documentation` `secure-coding` `agent-plugin` `developer-workflow`

## 🤝 Contributing

Suggestions and improvements are welcome. Before opening a pull request:

1. Keep changes focused and explain the problem they solve.
2. Preserve the plugin's manifest structure and relative asset paths.
3. Update documentation when behavior, supported workflows, or package structure changes.
4. Never commit credentials, private user data, or unrelated project files.
5. Clearly distinguish verified behavior from assumptions.

## 📄 License

No license has been declared in this repository yet. Until a license is added by the project owner, do not assume that the source is available for unrestricted reuse, modification, or redistribution.

---

<div align="center">
  <sub>Built for clearer code, safer changes, and better engineering workflows.</sub>
</div>
