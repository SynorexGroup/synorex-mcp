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
| Connect a managed database | ✓ | ✓ | ✓ (Marketplace) | ✓ |
| Start with ready-made business modules, such as Sales and Purchasing | ✓ | ✗ | ✗ | ✗ |
| Customize one step of an existing business workflow instead of building the whole system | ✓ | ✗ | ✗ | ✗ |
| Map data from your custom code to records in existing business modules | ✓ | ✗ | ✗ | ✗ |
| Use built-in AI with mapped business data, within each user's permissions | ✓ | ✗ | ✗ | ✗ |
| Apply existing business roles and record permissions to custom workflows | ✓ | ✗ | ✗ | ✗ |
| Trace and recover a failed workflow from the business record it affected | ✓ | ✗ | ✗ | ✗ |

**✓** Offered by the platform or through the listed integration. **✗** Not offered as a built-in business feature of the hosting product. You can still build it yourself or connect another service. Synorex checkmarks describe the planned combined offering, not current availability.

**The difference: start with the business system, not a blank app.** General-purpose hosting gives you a place to deploy an application you build. Synorex is designed to give you the business modules, records, and workflow framework first. You write only the rule or step that makes your process different.

- **AI infrastructure:** Map selected fields once so Synorex AI can use approved data from connected modules without giving it unrestricted database access.
- **Security:** Use your business roles and record permissions for the people and tools involved in the workflow.
- **Recovery:** Trace a failure from the affected record to the specific run. The goal is to support safe retry or a manual handoff without repeating completed business actions.

Other providers also offer infrastructure security, backup, rollback, or AI services. The distinction here is whether those capabilities are already connected to a business workflow and its records. A standalone app can still be a better fit for general-purpose hosting.

Provider references: [DigitalOcean App Platform](https://docs.digitalocean.com/products/app-platform/), [databases](https://docs.digitalocean.com/products/app-platform/how-to/manage-databases/) and [backups](https://docs.digitalocean.com/support/how-do-i-back-up-my-app-on-app-platform/) · [Vercel deployments](https://vercel.com/docs/deployments), [Postgres](https://vercel.com/docs/postgres) and [rollback](https://vercel.com/docs/instant-rollback) · [Render services](https://render.com/docs/service-types), [Postgres](https://render.com/docs/postgresql) and [recovery](https://render.com/docs/postgresql-backups).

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
