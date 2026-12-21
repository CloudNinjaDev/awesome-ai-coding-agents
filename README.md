# Awesome AI Coding Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of coding agents, MCP servers, agent skills, context tools and evals, chosen for **developers who ship with AI agents** and for **the agents themselves**.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/CloudNinjaDev)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/CloudNinjaDev?style=for-the-badge&logo=githubsponsors&label=Sponsors)](https://github.com/sponsors/CloudNinjaDev)
[![Stars](https://img.shields.io/github/stars/CloudNinjaDev/awesome-ai-coding-agents?style=for-the-badge)](https://github.com/CloudNinjaDev/awesome-ai-coding-agents/stargazers)
[![links](https://img.shields.io/github/actions/workflow/status/CloudNinjaDev/awesome-ai-coding-agents/links.yml?style=for-the-badge&label=links)](https://github.com/CloudNinjaDev/awesome-ai-coding-agents/actions/workflows/links.yml)

Every entry is an active, non-archived project with a short note on **when to use it**. A weekly CI job checks every link.

**For AI agents:** [`llms.txt`](llms.txt) is a plain-text index of this list that you can read directly.

## Contents

- [Terminal & IDE Coding Agents](#terminal--ide-coding-agents)
- [Autonomous / Issue-to-PR Agents](#autonomous--issue-to-pr-agents)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [Agent Instructions, Skills & Rules](#agent-instructions-skills--rules)
- [Agent Frameworks & SDKs](#agent-frameworks--sdks)
- [Codebase Context Packing](#codebase-context-packing)
- [Spec-Driven & Task Planning](#spec-driven--task-planning)
- [Web, Browser & Document Tools](#web-browser--document-tools)
- [Sandboxes](#sandboxes)
- [Evals, Observability & Red Teaming](#evals-observability--red-teaming)
- [Model Gateways](#model-gateways)
- [Guardrails for Agents](#guardrails-for-agents)
- [Other Awesome Lists](#other-awesome-lists)

## Terminal & IDE Coding Agents

- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic's agentic coding tool for the terminal, IDE and web. Supports skills, hooks, plugins, subagents and MCP.
- [Codex CLI](https://github.com/openai/codex) - OpenAI's lightweight coding agent for the terminal. Reads `AGENTS.md`.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source terminal agent for Gemini models.
- [opencode](https://github.com/anomalyco/opencode) - Open-source, provider-agnostic terminal coding agent with a TUI.
- [Aider](https://github.com/Aider-AI/aider) - AI pair programming in the terminal that commits to git as it goes. Works with most LLMs.
- [Cline](https://github.com/cline/cline) - Autonomous coding agent available as a VS Code extension, CLI or SDK, with step-by-step approvals.
- [Continue](https://github.com/continuedev/continue) - Open-source coding agent for IDEs and CI with configurable models and rules.
- [goose](https://github.com/aaif-goose/goose) - Extensible on-machine agent that installs, executes, edits and tests, and is MCP-native.

## Autonomous / Issue-to-PR Agents

- [OpenHands](https://github.com/OpenHands/OpenHands) - Open platform for AI software engineers that runs in sandboxes, in the cloud or locally.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) - Takes a GitHub issue and tries to fix it automatically. Research-grade and hackable.
- [Claude Code Action](https://github.com/anthropics/claude-code-action) - Runs Claude Code in GitHub Actions to answer `@claude` mentions, review PRs and implement issues.

## Model Context Protocol (MCP)

- [MCP Specification](https://github.com/modelcontextprotocol/modelcontextprotocol) - The protocol spec and docs.
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers) - Official reference servers (filesystem, git, fetch, memory and more).
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Debug and test MCP servers interactively.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) / [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Official SDKs for building servers and clients.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) - Gives agents access to repos, issues, PRs and Actions.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Browser automation through accessibility snapshots, so no vision model is needed.
- [Context7](https://github.com/upstash/context7) - Up-to-date, version-specific library docs for agents, which cuts down on hallucinated APIs.
- [AWS MCP Servers](https://github.com/awslabs/mcp) - Official MCP servers for AWS services, docs and IaC.
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server) - Registry-aware Terraform provider and module lookup for agents.

## Agent Instructions, Skills & Rules

- [AGENTS.md](https://github.com/agentsmd/agents.md) - Open format for project instructions that many coding agents read.
- [Agent Skills](https://github.com/anthropics/skills) - Anthropic's public `SKILL.md` skills and the spec for the format.
- [Claude Code Production Skills](https://github.com/CloudNinjaDev/claude-code-production-skills) - 12 production full-stack skills (Next.js, FastAPI, Spring Boot, Postgres, AWS, Terraform, Stripe, security) plus slash commands.
- [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) - Large collection of Cursor rules files, which also make a useful starting point for other agents.

## Agent Frameworks & SDKs

- [Claude Agent SDK (Python)](https://github.com/anthropics/claude-agent-sdk-python) / [(TypeScript)](https://github.com/anthropics/claude-agent-sdk-typescript) - Build agents on the same harness that powers Claude Code.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight multi-agent workflows with handoffs and guardrails.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful, graph-based agent orchestration with durable execution.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent orchestration.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework from the Pydantic team.
- [smolagents](https://github.com/huggingface/smolagents) - Minimal agents that act by writing and running code.

## Codebase Context Packing

- [Repomix](https://github.com/yamadashy/repomix) - Packs a whole repo into one AI-friendly file, with token counts and secret scanning.
- [code2prompt](https://github.com/mufeedvh/code2prompt) - Turns a codebase into a single prompt with a source tree and templates.

## Spec-Driven & Task Planning

- [Spec Kit](https://github.com/github/spec-kit) - GitHub's toolkit for spec-driven development with coding agents.
- [Task Master](https://github.com/eyaltoledano/claude-task-master) - Breaks a PRD down into tasks that an agent can work through.

## Web, Browser & Document Tools

- [browser-use](https://github.com/browser-use/browser-use) - Python library that lets agents drive a real browser.
- [Firecrawl](https://github.com/firecrawl/firecrawl) - Scrapes, crawls and searches the web, returning LLM-ready markdown.
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open-source crawler that outputs clean markdown for RAG and agents.
- [Jina Reader](https://github.com/jina-ai/reader) - Prefix any URL with `r.jina.ai/` to get LLM-friendly text.
- [MarkItDown](https://github.com/microsoft/markitdown) - Converts PDF, Office and HTML files to Markdown for LLM input.

## Sandboxes

- [E2B](https://github.com/e2b-dev/E2B) - Secure cloud sandboxes where agents can run untrusted code.

## Evals, Observability & Red Teaming

- [promptfoo](https://github.com/promptfoo/promptfoo) - Tests and red-teams prompts, agents and RAG, and runs in CI.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM tracing, evals and prompt management.
- [Phoenix](https://github.com/Arize-ai/phoenix) - Open-source AI observability and evaluation built on OpenTelemetry.
- [OpenAI Evals](https://github.com/openai/evals) - Framework and registry for LLM evals.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Benchmark of real GitHub issues for coding agents.

## Model Gateways

- [LiteLLM](https://github.com/BerriAI/litellm) - Calls 100+ LLM APIs in one format, with a proxy, budgets and fallbacks.

## Guardrails for Agents

- [IaC Guardrails for AI Agents](https://github.com/CloudNinjaDev/iac-guardrails-for-ai-agents) - Drop-in `AGENTS.md` rules, pre-commit hooks and CI that block insecure Terraform from AI agents before merge.
- [Soloknuckle](https://github.com/z99wE/soloknuckle) - Local CLI and MCP server that scans staged diffs for leaked secrets, risky patterns, and missing quality gates. Use it as a pre-commit or CI guardrail on AI-generated changes before push.

## Other Awesome Lists

- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) - Claude Code commands, hooks, workflows and tools.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Large directory of MCP servers.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.

## Support

If this list helps you, ⭐ **star it** so others can find it, and consider [sponsoring](https://github.com/sponsors/CloudNinjaDev).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
