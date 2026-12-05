# Synorex MCP

**Start here to build with Synorex.**

Synorex MCP is the planned Model Context Protocol server for connecting compatible AI assistants to Synorex. Its goal is to let a user authorize an assistant to work with Synorex projects and services from a conversation, without switching to a terminal.

> **Status: Planning.** This repository contains documentation only. There is no public MCP endpoint, installation process, or live tool access yet.

## Choose how you want to work

| If you want to… | Start with |
| --- | --- |
| Connect an AI assistant to Synorex | **Synorex MCP** (this repository) |
| Manage projects and run workflows from a terminal or CI | [Synorex CLI](https://github.com/SynorexGroup/synorex-cli) |
| Integrate Synorex into an application | [Synorex SDK](https://github.com/SynorexGroup/synorex-sdk) |

CLI and SDK are separate tools for different workflows. Neither is required just to read this guide, and a future connection guide will state any actual setup requirements.

## What we're building first

1. Define how a compatible AI client connects and how users authorize access.
2. Start with read-only tools, such as listing accessible projects and checking project status.
3. Add project changes and deployment workflows after permissions, confirmation, and activity logging are in place.

When a preview is available, this README will include the supported clients, connection URL, authorization steps, and a first read-only example. Do not enter credentials or configure a guessed endpoint.

## Development order

**MCP → [CLI](https://github.com/SynorexGroup/synorex-cli) → [SDK](https://github.com/SynorexGroup/synorex-sdk)**

Synorex · The Platform Behind Your Business.
