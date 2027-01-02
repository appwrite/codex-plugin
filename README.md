# Appwrite Codex Plugin

![License](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg?style=flat-square)
![Version](https://img.shields.io/badge/version-0.4.1-blue.svg?style=flat-square)
[![X Account](https://img.shields.io/badge/follow-%40appwrite-000000?logo=x&style=flat-square)](https://x.com/appwrite)
[![Discord](https://img.shields.io/discord/564160730845151244?label=discord&style=flat-square)](https://appwrite.io/discord)

Appwrite tools for [Codex](https://github.com/openai/codex). This plugin packages Appwrite SDK skills, Appwrite deployment workflow skills, and the hosted Appwrite MCP server.

## Installation

### From the OpenAI Curated marketplace

1. Run `codex`, then run `/plugins`.
2. Switch to the **OpenAI Curated** marketplace.
3. Search for **Appwrite** and install the plugin.
4. Sign in to Appwrite and approve access when prompted, then start a new Codex session.

The plugin can also be installed from **Plugins** in the ChatGPT desktop app.

### From this repository

Add this repository as a marketplace and install the plugin from it:

```sh
codex plugin marketplace add appwrite/codex-plugin
codex plugin add appwrite@appwrite
```

Start a new Codex session to load the bundled skills.

### Manual setup

To use the skills and the MCP server without the plugin, copy the skills into your user skills folder and register the server.

macOS / Linux:

```sh
mkdir -p ~/.agents/skills
cp -R plugins/appwrite/skills/* ~/.agents/skills/
codex mcp add appwrite --url https://mcp.appwrite.io/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse plugins\appwrite\skills\* "$HOME\.agents\skills\"
codex mcp add appwrite --url https://mcp.appwrite.io/
```

Instead of `codex mcp add`, you can merge `plugins/appwrite/config.toml` into `~/.codex/config.toml`.

## Included skills

The plugin ships these skills under `plugins/appwrite/skills/`:

- `appwrite-typescript`
- `appwrite-dart`
- `appwrite-kotlin`
- `appwrite-swift`
- `appwrite-php`
- `appwrite-python`
- `appwrite-ruby`
- `appwrite-go`
- `appwrite-rust`
- `appwrite-dotnet`
- `appwrite-cli`
- `appwrite-deploy-site`
- `appwrite-deploy-function`
- `appwrite-review-status`
- `appwrite-review-loop`
- `appwrite-review-learn`
- `appwrite-review-setup`
- `appwrite-review-threads`

The language skills give Codex language-specific Appwrite context for authentication, database queries, storage, realtime, functions, and server-side administration. The `appwrite-deploy-site` and `appwrite-deploy-function` skills walk through deploying Appwrite Sites and Functions with the Appwrite CLI.

The `appwrite-review-*` skills work with Appwrite Review on GitHub pull requests: `review-status` reads the current tier and open findings without starting a review, `review-loop` fixes the pull request until Appwrite Review grades it **Tier S**, `review-learn` saves a lasting review rule by replying on a finding, `review-setup` writes `appwrite.review.json`, and `review-threads` keeps Codex from resolving Appwrite Review's threads. They need Appwrite Review set up on the repository (Console → your project → Review) and a way to talk to GitHub; the examples use the GitHub CLI. Each review counts toward the project's review usage.

Codex loads a skill when a task matches its `description`. To invoke one explicitly, type `$` or run `/skills` and pick it.

## Hosted MCP server

The plugin registers one `appwrite` server at `https://mcp.appwrite.io/`. It provides tools for working with your Appwrite organizations and projects, and for searching the latest Appwrite documentation.

The hosted server uses browser-based OAuth, so no API key, project ID, endpoint, or other manually configured secret is required. Codex asks you to sign in when you install the plugin. To sign in again, or after a manual setup, run:

```sh
codex mcp login appwrite
```

Then try:

> Use Appwrite to show my workspace context and list my projects.

If the browser does not open, use the authorization URL printed by Codex. Run `codex mcp logout appwrite` followed by `codex mcp login appwrite` to refresh the OAuth session, and `codex mcp list` to check that the server is configured.

## Structure

```text
.agents/plugins/marketplace.json            # Marketplace manifest
plugins/appwrite/
├── .codex-plugin/plugin.json             # Plugin manifest
├── .mcp.json                             # MCP server config for plugin installs
├── config.toml                           # MCP server config for manual setup
└── skills/
    ├── appwrite-typescript/SKILL.md
    ├── appwrite-dart/SKILL.md
    ├── appwrite-kotlin/SKILL.md
    ├── appwrite-swift/SKILL.md
    ├── appwrite-php/SKILL.md
    ├── appwrite-python/SKILL.md
    ├── appwrite-ruby/SKILL.md
    ├── appwrite-go/SKILL.md
    ├── appwrite-rust/SKILL.md
    ├── appwrite-dotnet/SKILL.md
    ├── appwrite-cli/SKILL.md
    ├── appwrite-deploy-site/SKILL.md
    ├── appwrite-deploy-function/SKILL.md
    ├── appwrite-review-status/SKILL.md
    ├── appwrite-review-loop/SKILL.md
    ├── appwrite-review-learn/SKILL.md
    ├── appwrite-review-setup/SKILL.md
    └── appwrite-review-threads/SKILL.md
```

## Learn more

- [Appwrite in Codex](https://appwrite.io/docs/tooling/ai/agents/codex)
- [Appwrite MCP server](https://appwrite.io/docs/tooling/ai/mcp-servers)
- [Codex plugins documentation](https://learn.chatgpt.com/docs/plugins)

## Contribution

This library is auto-generated by Appwrite custom [SDK Generator](https://github.com/appwrite/sdk-generator). To learn more about how you can help us improve this SDK, please check the [contribution guide](https://github.com/appwrite/sdk-generator/blob/main/CONTRIBUTING.md) before sending a pull-request.

## License

Please see the [BSD-3-Clause license](https://raw.githubusercontent.com/appwrite/appwrite/master/LICENSE) file for more information.
