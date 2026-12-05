# Synorex MCP

**Run your business on Synorex. Build the workflows that make it yours.**

![Planned Synorex architecture: MCP, CLI and SDK/API connect to one platform. A business event triggers a hosted extension, which writes the result back through the API.](./assets/synorex-extension-architecture.svg)

Synorex is an enterprise operating platform. Use the platform for day-to-day operations, and build extensions for the workflows that make your business different. The goal is to keep business records and standard processes in Synorex while giving your team room to write and deploy its own logic.

Synorex MCP is the planned AI entry point to that platform. It is designed to let an authorized assistant discover selected Synorex tools, work with your workspace, and help you build or operate extensions in plain language.

> **Product preview.** This page describes the planned experience. This repository does not yet ship an MCP server, a public endpoint, or a deployable extension runtime. The examples below are illustrative.

[What you could build](#what-you-could-build) · [Why deploy on Synorex?](#why-deploy-on-synorex) · [How the tools fit together](#how-the-tools-fit-together) · [Roadmap](#roadmap)

## Keep the platform. Customize the workflow.

Most teams don't need to replace a whole system to change how one approval, integration, or handoff works. Build just the part that differs. An extension could respond to a Synorex event, apply your rules, and write the result back through an authorized API. Your staff could keep working in Synorex instead of opening a separate tool for that step.

The same APIs could also support an application you already host elsewhere. Deploy on Synorex when you want to keep the workflow alongside your platform; integrate from your own infrastructure when that suits your team better.

## What you could build

### 1. Route an order using your own approval rules

A new order starts in Synorex. Your extension evaluates its value, region, or customer category, then routes it to the right reviewer. It writes the result back to Synorex so the operations team can see where the order stands. The extension owns the routing rule; Synorex remains the place your team works.

### 2. Bring Synorex data into an existing application

Your team already has an internal dashboard or customer portal. Instead of rebuilding the records it needs, use the planned SDK to pull permitted Synorex data into that app. For example, a customer portal could display order status while the operations team continues to manage orders in Synorex.

### 3. Understand why a workflow stopped

Ask an AI assistant to identify the last failed step in a staging workflow before anyone retries it.

> **You:** Why didn’t the staging order reach a reviewer?  
> **Assistant:** The run stopped at reviewer selection. The staging branch has no reviewer configured. Here’s the run to inspect. I haven’t changed anything.

This is the first experience we want to prove: find the right project, read its status, and explain what happened using the records the assistant can access.

## Why deploy on Synorex?

**If your code starts with a Synorex event and ends by updating a Synorex record, deploy it where that workflow already lives.**

General-purpose hosting gives you a place to run software. The planned Synorex extension runtime is for software that needs to participate in your business operations. The goal is to connect a deployment to the workspace, permissions, events, and records it already depends on, so you spend less time wiring those pieces together.

**Example:** An order triggers your custom approval rule. The extension evaluates it, writes the decision back to Synorex, and records the outcome. If the rule fails, the goal is to trace the run from the order that triggered it to the deployed version that handled it. Your team still works from the order, not from the hosting dashboard.

| What matters | Synorex-hosted extension (planned) | External hosting with Synorex API access |
| --- | --- | --- |
| **Business events** | Attach a workflow to supported Synorex events in its workspace. | Connect a supported webhook or poll the API, and manage delivery and retries in your own stack. |
| **Workspace permissions** | Design for workspace-scoped access and permissioned API write-back. | Configure and manage Synorex API credentials and permissions for your own service. |
| **Business records** | Keep Synorex as the system of record and write decisions back where staff already work. | You can keep the same system of record, but own the integration and any data synchronization you add. |
| **Troubleshooting** | Aim to link a business event, extension version, run, and outcome so a team can trace what happened. | Use your hosting provider’s logs and add the correlation between those logs and Synorex records. |
| **Runtime flexibility** | Best fit for workflows that can run within the supported Synorex runtime and limits. | More control over languages, infrastructure, regions, and long-running or standalone workloads. |
| **Best fit** | Approvals, routing, checks, and other rules tied closely to a Synorex workflow. | Independent products, specialized workloads, or integrations that already have a home in your stack. |

You do not have to pick one home for everything. Keep an existing website or application where it is, integrate it through supported Synorex APIs, and host only the workflows that benefit from running close to Synorex. The hosted experience described here is a roadmap, not a hosting availability or performance claim.

## How the tools fit together

These are different ways to use the same platform capabilities, not separate backends. Choose the interface that fits the job.

| Interface | What it is for |
| --- | --- |
| **Synorex API** | Direct integration from a website, application, or backend service. |
| **[Synorex SDK](https://github.com/SynorexGroup/synorex-sdk)** | A planned code library that wraps API calls so developers can build integrations and extensions with less request-handling code. |
| **[Synorex CLI](https://github.com/SynorexGroup/synorex-cli)** | A planned terminal interface for project checks and repeatable workflows, including deployment once supported. |
| **Synorex MCP** | A planned interface that exposes selected Synorex capabilities as tools an AI assistant can use. |

You won't need MCP to integrate with Synorex. Use it when a conversation is the most useful interface, the SDK when the work belongs in code, and the CLI when it belongs in a terminal or CI pipeline.

## Permissions and control

The goal is for people, scripts, and assistants to use only the data and actions their workspace grants them. We plan to begin with read-only tools, keep staging and production distinct, and require explicit confirmation for consequential actions such as production deployments. An assistant should be able to explain what it found and what it proposes before anyone changes a live workflow.

## Roadmap

1. **Connect and inspect.** Verify workspace authorization and deliver a small set of read-only tools for finding projects and checking deployment or run status.
2. **Prove one extension end to end.** Start with one Synorex event, one custom rule, and one authorized API write-back in staging.
3. **Make it repeatable.** Document the SDK integration, add CLI support for the verified workflow, and introduce permissioned deployment and troubleshooting tools.

This README is the developer starting point. Connection instructions, supported clients, runnable examples, and release notes will be added here as they become available.

**Synorex** · The Platform Behind Your Business.
