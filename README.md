# Synorex MCP

**Run your business on Synorex. Build the workflows that make it yours.**

![Planned workflow: Deploy your workflow, link your business data, and ask AI.](./assets/synorex-extension-architecture.svg)

Synorex is an enterprise operating platform. Use the platform for day-to-day operations, and build custom workflows for the parts that make your business different. The goal is to keep business records and standard processes in Synorex while giving your team room to write and deploy its own logic.

Synorex MCP is the planned AI entry point to that platform. It is designed to let an authorized assistant discover selected Synorex tools, work with your workspace, and help you build or operate custom workflows in plain language.

> **Product preview.** This page describes the planned experience. This repository does not yet ship an MCP server, a public endpoint, or Synorex hosting tools. The examples and Synorex platform capabilities described here are planned, not available through this repository today.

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

**Choose Synorex when the code is part of a business process, not a separate product.**

1. **Build and deploy your process.** Write only the logic that makes your workflow different, such as how your company approves orders or routes enquiries.
2. **Store and link your data.** Keep workflow records in a database on Synorex, then map fields to the business modules you choose. For example, link a custom approval record to an existing sales order, so the team can see the status in Sales.
3. **Put that data to work with AI.** Make selected records from a connected module available to Synorex AI, subject to the user's permissions. Ask questions such as “Which orders are still waiting for approval?” without exporting a spreadsheet or building a separate AI interface.

You focus on **your workflow**. The platform is designed to provide the database, module connections, and AI access around it.

### Compare deployment platforms

| Benefit | Synorex (planned) | DigitalOcean | Vercel | Render |
| --- | :---: | :---: | :---: | :---: |
| Deploy your own code | ✓ | ✓ | ✓ | ✓ |
| Use a managed database without maintaining database servers | ✓ | ✓ | ✓ (Marketplace) | ✓ |
| Start with built-in business modules, such as Sales and Purchasing | ✓ | ✗ | ✗ | ✗ |
| Start custom workflows from built-in business events, such as a new order | ✓ | ✗ | ✗ | ✗ |
| Map custom records to fields in existing business modules | ✓ | ✗ | ✗ | ✗ |
| Ask built-in AI about connected business records, within user permissions | ✓ | ✗ | ✗ | ✗ |

**✓** Offered natively or through a listed integration. **✗** Not included as a built-in capability of the compared hosting product; you can build it yourself or add another service. Synorex checkmarks describe the planned combined offering. Other providers may offer AI infrastructure and general automation tools; those are different from a built-in experience for querying business records.

**The Synorex difference:** Start with a business system, not a blank application. Your team builds the part of the process that is unique to you. The platform is designed to connect that workflow to business events, shared records, and AI. For a standalone website or application, general-purpose hosting can be the better fit.

Provider references: [DigitalOcean App Platform](https://docs.digitalocean.com/products/app-platform/) and [databases](https://docs.digitalocean.com/products/app-platform/how-to/manage-databases/) · [Vercel deployments](https://vercel.com/docs/deployments) and [Postgres](https://vercel.com/docs/postgres) · [Render services](https://render.com/docs/service-types) and [Postgres](https://render.com/docs/postgresql).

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
2. **Prove one workflow end to end.** Start with an order, a custom approval rule, and a linked data record in a test workspace.
3. **Connect modules and AI.** Show how a permitted user can ask AI about the linked records, then document deployment and integration through the CLI and SDK.

This README is the developer starting point. Connection instructions, supported clients, runnable examples, and release notes will be added here as they become available.

**Synorex** · The Platform Behind Your Business.
