# Awesome Agent Skills

A curated list of AI agent skills, MCP servers, and agent tooling that you can actually install and use today. Every entry links to the project real GitHub repository or official page, and every link was checked before it was added.

The list is maintained by Second Desk. It favors projects that are open source, actively maintained, and useful to people who build or run agents for real work, not just demos.

## Contents

- [Coding assistants](#coding-assistants)
- [Data and files](#data-and-files)
- [Web and browser](#web-and-browser)
- [Business and productivity](#business-and-productivity)
- [Security and guardrails](#security-and-guardrails)
- [Frameworks and runtimes](#frameworks-and-runtimes)
- [How to judge a skill or server before installing it](#how-to-judge-a-skill-or-server-before-installing-it)
- [Contributing](#contributing)

## Coding assistants

- [Aider](https://github.com/Aider-AI/aider): Terminal based AI pair programmer that edits code in your local git repository and commits the changes.
- [Cline](https://github.com/cline/cline): Autonomous coding agent that plans and edits code from inside your IDE sidebar.
- [Codex CLI](https://github.com/openai/codex): OpenAI coding agent that runs in your terminal and works on your local codebase.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli): Google open source AI agent that brings Gemini to your terminal.
- [Goose](https://github.com/aaif-goose/goose): Local AI agent that automates engineering tasks from the terminal or a desktop app.
- [OpenHands](https://github.com/OpenHands/OpenHands): Platform for AI software developer agents that write code, run commands, and browse the web.
- [SWE-agent](https://github.com/SWE-agent/SWE-agent): Research agent that fixes real GitHub issues by editing codebases on its own.

## Data and files

- [Docling](https://github.com/docling-project/docling): Parses documents and exports them to structured formats that AI pipelines can use.
- [MarkItDown](https://github.com/microsoft/markitdown): Microsoft tool that converts files like PDF, Word, and HTML into clean Markdown for language models.
- [MinerU](https://github.com/opendatalab/MinerU): Turns PDFs and office documents into Markdown and JSON for use with language models.
- [Unstructured](https://github.com/Unstructured-IO/unstructured): Tools for extracting clean text and elements from messy documents before they reach a model.
- [Whisper](https://github.com/openai/whisper): OpenAI speech recognition model that transcribes audio in many languages.

## Web and browser

- [Browser Use](https://github.com/browser-use/browser-use): Library that lets AI agents control a real web browser to complete tasks on websites.
- [Crawl4AI](https://github.com/unclecode/crawl4ai): Open source web crawler built to turn web pages into content that language models can use.
- [Exa MCP Server](https://github.com/exa-labs/exa-mcp-server): MCP server that gives agents web search and page fetching through the Exa search API.
- [Firecrawl](https://github.com/firecrawl/firecrawl): Service and library that turn websites into clean Markdown and structured data for language models.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp): Microsoft MCP server that gives agents control of a real browser through Playwright.
- [Skyvern](https://github.com/Skyvern-AI/skyvern): Automates browser workflows using language models and computer vision.
- [Stagehand](https://github.com/browserbase/stagehand): Browser automation framework that mixes plain code with natural language actions.

## Business and productivity

- [Activepieces](https://github.com/activepieces/activepieces): Open source automation platform whose integrations can also run as MCP servers for agents.
- [Anthropic Agent Skills](https://github.com/anthropics/skills): Anthropic public collection of Agent Skills covering documents, design, and everyday workflows.
- [Chatwoot](https://github.com/chatwoot/chatwoot): Open source customer support platform with an omnichannel inbox and a built in AI support agent.
- [Documenso](https://github.com/documenso/documenso): Open source document signing platform you can host yourself as an alternative to DocuSign.
- [LibreChat](https://github.com/danny-avila/LibreChat): Self hosted chat client with agents and MCP support across many model providers.
- [n8n](https://github.com/n8n-io/n8n): Workflow automation platform with native AI steps and hundreds of integrations.
- [Open WebUI](https://github.com/open-webui/open-webui): Self hosted chat interface for Ollama and OpenAI compatible APIs, with tools and retrieval built in.
- [SocialMediaScraper Research Skills](https://github.com/aistudio12/socialmediascraper-skills): 20 MIT instruction workflows for source-linked comment, creator, competitor and campaign research; live data needs customer authorization and prepaid balance. [Setup/docs](https://socialmediascraper.org/docs/) · [Website](https://socialmediascraper.org/).
- [Twenty](https://github.com/twentyhq/twenty): Open source CRM with custom objects, workflows, and a built in MCP server.

## Security and guardrails

- [garak](https://github.com/NVIDIA/garak): NVIDIA LLM vulnerability scanner that probes models for jailbreaks, prompt injection, and data leakage.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails): Framework that adds input and output validation guardrails around language model calls.
- [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails): NVIDIA toolkit for adding programmable guardrails to LLM based conversational applications.
- [Promptfoo](https://github.com/promptfoo/promptfoo): Command line tool for evaluating and red teaming prompts, agents, and RAG pipelines.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan): Scanner for installed MCP servers, agents, and skills that looks for prompt injection and tool poisoning. It began as the mcp-scan project from Invariant Labs.

## Frameworks and runtimes

- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers): Large community curated directory of MCP servers organized by category.
- [CrewAI](https://github.com/crewAIInc/crewAI): Python framework for building multi agent automations with role based crews and event driven flows.
- [Dify](https://github.com/langgenius/dify): Visual platform for building agentic workflows and RAG pipelines, hosted or self hosted.
- [FastMCP](https://github.com/jlowin/fastmcp): Python framework for building MCP servers and clients with simple decorators.
- [GitHub MCP Server](https://github.com/github/github-mcp-server): GitHub official MCP server for working with repositories, issues, and pull requests.
- [LangChain](https://github.com/langchain-ai/langchain): Framework for building applications powered by language models, with agents and tool use.
- [Langflow](https://github.com/langflow-ai/langflow): Visual builder for AI agents and workflows that can deploy as APIs or MCP servers.
- [LlamaIndex](https://github.com/run-llama/llama_index): Data framework for connecting language models to your own data sources.
- [MCP Reference Servers](https://github.com/modelcontextprotocol/servers): Official reference MCP servers for files, git, memory, web fetch, and more.
- [Ollama](https://ollama.com): Runs open weight language models locally with a simple command line and API. The link goes to the official site, where downloads and the model library live.
- [smolagents](https://github.com/huggingface/smolagents): Hugging Face library for small agents that act by writing and running Python code.
- [Windmill](https://github.com/windmill-labs/windmill): Code first platform that turns scripts into workflows, internal apps, and AI agents.

## How to judge a skill or server before installing it

Agent skills and MCP servers run with real access to your files, your accounts, and your data, so a quick check before installing is worth it.

- **Source.** Install from the project official repository or official page. Be careful with copies, forks with changed code, and download links from random posts. If a listing links somewhere other than the project home, treat that as a warning sign.
- **Permissions.** Read what the skill or server can touch before you run it. Check which files it reads, which commands it can run, which network services it calls, and what credentials it asks for. Prefer the smallest access that still does the job, and be wary of tools that ask for broad access they do not explain.
- **Maintenance.** Look at the recent commit history and releases. A project with steady commits, answered issues, and a named maintainer is a safer bet than one that has been silent for a year. Archived repositories can still run, but nobody is fixing their security problems.
- **Contents.** For skills, read the SKILL.md file and any bundled scripts before installing. For MCP servers, read the tool descriptions, since hidden instructions in a tool description are a known attack. If you cannot understand what a script does, do not run it with real credentials.
- **Reputation.** Working examples, real documentation, and users who are not the author are good signs. Star counts alone are not proof, since stars can be gamed and say nothing about safety.

## Contributing

Contributions are welcome. To add a project, open a pull request that follows these rules.

1. The link must work and must point to the project real GitHub repository or official page.
2. Write a one line description that says plainly what the project does.
3. Put the entry in the right category and keep the category in alphabetical order.
4. Add the same entry to sources.csv with its name, category, URL, and a short note.
5. Only suggest projects that people can actually install and use today, and that are still maintained.

Entries with dead links, vague descriptions, or no working install path will not be merged.

## License

This list is released under the MIT License. See the LICENSE file for the full text. Each project listed here keeps its own license, so check the project repository before you use it.
