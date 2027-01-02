![n8n Automations](./assets/banner.png)

# n8n Automations (`@zeedan27`)

Curated, sanitized, import-ready **n8n workflow blueprints** maintained by [Zesrab Tanjeel Khan](https://github.com/zeedan27) ([zesrab.pages.dev](https://zesrab.pages.dev)). Every JSON workflow in this repository is scrubbed of `instanceId`, `webhookId`, `pinData`, credential IDs, and secret tokens before commit.

---

## Repository Taxonomy

| Folder | Focus |
|---|---|
| [`workflows/ai-research-and-rag/`](./workflows/ai-research-and-rag) | Academic paper digests, embeddings, and vector-store RAG pipelines |
| [`workflows/assistant-and-comms/`](./workflows/assistant-and-comms) | Telegram multimodal agents and human-in-the-loop email responders |
| [`workflows/document-and-data-ops/`](./workflows/document-and-data-ops) | Natural-language SQL querying and database operations |
| [`workflows/security-and-triage/`](./workflows/security-and-triage) | Phishing and suspicious email threat triage pipelines |
| [`workflows/devops-and-ci/`](./workflows/devops-and-ci) | Automated n8n GitOps backups and CI/CD engineering workflows |
| [`scripts/`](./scripts) | Deterministic JSON sanitizer and pre-commit verification (`sanitize-workflow.mjs`) |

---

## Workflow Catalog

| Workflow | Category | Trigger & Core Stack | File |
|---|---|---|---|
| **Hugging Face Daily Papers to Notion** | AI Research & RAG | Schedule Trigger, HTTP Request, HTML Parser, OpenAI, Notion | [`hf-paper-digest-to-notion.json`](./workflows/ai-research-and-rag/hf-paper-digest-to-notion.json) |
| **Notion to Supabase Vector Store RAG** | AI Research & RAG | Notion Trigger, Token Splitter, OpenAI Embeddings, Supabase Vector Store | [`notion-supabase-vector-rag.json`](./workflows/ai-research-and-rag/notion-supabase-vector-rag.json) |
| **Context-Aware Chunking RAG (Drive to Pinecone via OpenRouter & Gemini)** | AI Research & RAG | Manual Trigger, Google Drive, Extract From File, OpenRouter Chat, LangChain Agent, Gemini Embeddings, Pinecone Vector Store | [`context-aware-rag-pinecone-gemini.json`](./workflows/ai-research-and-rag/context-aware-rag-pinecone-gemini.json) |
| **Local Financial Documents RAG Assistant (Qdrant & Mistral AI)** | AI Research & RAG | Local File Trigger, Chat Trigger, Read File, Mistral Cloud Embeddings, Qdrant Vector Store, Retrieval QA Chain, Mistral Cloud Chat | [`local-docs-rag-qdrant-mistral.json`](./workflows/ai-research-and-rag/local-docs-rag-qdrant-mistral.json) |
| **GitHub OpenAPI Docs RAG Chatbot (Pinecone & OpenAI)** | AI Research & RAG | Chat Trigger, Manual Trigger, HTTP Request, Recursive Text Splitter, OpenAI Embeddings, Pinecone Vector Store, LangChain Agent, Window Memory | [`github-openapi-rag-chatbot-pinecone.json`](./workflows/ai-research-and-rag/github-openapi-rag-chatbot-pinecone.json) |
| **PDF Citation RAG Assistant (Quoting Sources with Pinecone & OpenAI)** | AI Research & RAG | Chat Trigger, Manual Trigger, Google Drive, OpenAI Embeddings, Pinecone Vector Store, Structured Output Parser, LLM Chain | [`pdf-citation-rag-pinecone.json`](./workflows/ai-research-and-rag/pdf-citation-rag-pinecone.json) |
| **Dynamic GitHub Prompt Loader with Ollama Agent** | AI Research & RAG | Manual Trigger, GitHub, Extract From File, Set, Code, If, Stop And Error, LangChain Agent, Ollama Chat | [`github-dynamic-prompt-loader-ollama.json`](./workflows/ai-research-and-rag/github-dynamic-prompt-loader-ollama.json) |
| **Autonomous AI Web Crawler with Supabase** | AI Research & RAG | Manual Trigger, HTTP Request, HTML, Markdown, Split Out, Remove Duplicates, Filter, Aggregate, Merge, Structured Output Parser, OpenAI Chat, LangChain Agent, Tool Workflow, Supabase | [`autonomous-ai-web-crawler-supabase.json`](./workflows/ai-research-and-rag/autonomous-ai-web-crawler-supabase.json) |
| **PostgreSQL Natural Language SQL Agent** | Document & Data Ops | Chat Trigger, LangChain Agent, OpenAI Chat, Postgres Tool, Window Memory | [`postgres-natural-language-agent.json`](./workflows/document-and-data-ops/postgres-natural-language-agent.json) |
| **Schema-Only MySQL AI Query Generator** | Document & Data Ops | Chat Trigger, Manual Trigger, MySQL, Read/Write File, LangChain Agent, OpenAI Chat, Window Memory | [`schema-only-mysql-ai-query-generator.json`](./workflows/document-and-data-ops/schema-only-mysql-ai-query-generator.json) |
| **Productboard to Snowflake Analytics ETL Pipeline** | Document & Data Ops | Schedule Trigger, HTTP Request (Productboard), Split Out, Split In Batches, Snowflake, Slack | [`productboard-snowflake-etl.json`](./workflows/document-and-data-ops/productboard-snowflake-etl.json) |
| **PostgreSQL SQL Agent with QuickChart Visualization** | Document & Data Ops | Chat Trigger, Execute Workflow Trigger, LangChain Agent, Postgres, Text Classifier, Information Extractor, OpenAI, HTTP Request (QuickChart) | [`sql-agent-quickchart-visualization.json`](./workflows/document-and-data-ops/sql-agent-quickchart-visualization.json) |
| **Google Sheets to MySQL Incremental Dataset Sync** | Document & Data Ops | Schedule Trigger, Manual Trigger, Google Sheets, MySQL, Compare Datasets, If | [`google-sheets-mysql-incremental-sync.json`](./workflows/document-and-data-ops/google-sheets-mysql-incremental-sync.json) |
| **SQLite Local Database AI Agent** | Document & Data Ops | Chat Trigger, Manual Trigger, HTTP Request, Compression, Read/Write File, LangChain Agent, OpenAI Chat, Window Memory | [`sqlite-langchain-ai-agent.json`](./workflows/document-and-data-ops/sqlite-langchain-ai-agent.json) |
| **MongoDB AI Agent** | Document & Data Ops | Chat Trigger, LangChain Agent, OpenAI Chat, MongoDB Tool, Tool Workflow, Window Memory | [`mongodb-ai-agent.json`](./workflows/document-and-data-ops/mongodb-ai-agent.json) |
| **Human-in-the-Loop Gmail RAG Autoresponder** | Assistant & Comms | IMAP Trigger, Qdrant Vector Store, Summarization Chain, Gmail Approval | [`hitl-gmail-triage-responder.json`](./workflows/assistant-and-comms/hitl-gmail-triage-responder.json) |
| **Telegram Multimodal AI Agent** | Assistant & Comms | Telegram Trigger, Text Classifier, OpenAI (Text/Audio/Image), Switch Router | [`telegram-multimodal-agent.json`](./workflows/assistant-and-comms/telegram-multimodal-agent.json) |
| **Suspicious Email Threat Analyzer** | Security & Triage | Gmail / Outlook Trigger, HTTP Request, Code IOC Parser, OpenAI, Jira | [`suspicious-email-analyzer.json`](./workflows/security-and-triage/suspicious-email-analyzer.json) |
| **SIEM Alert Enrichment with MITRE ATT&CK, Qdrant & Zendesk** | Security & Triage | Chat Trigger, Manual Trigger, Google Drive, Extract From File, Token Splitter, OpenAI Embeddings, Qdrant Vector Store, LangChain Agent, Window Memory, Structured Output Parser, Zendesk | [`siem-mitre-attack-qdrant-enrichment.json`](./workflows/security-and-triage/siem-mitre-attack-qdrant-enrichment.json) |
| **Scheduled n8n Workflows Backup to GitHub** | DevOps & CI/CD | Schedule Trigger, Execute Workflow Trigger, n8n API, Code Diff Checker, GitHub, Slack | [`n8n-workflows-backup-to-github.json`](./workflows/devops-and-ci/n8n-workflows-backup-to-github.json) |
| **GitLab Merge Request Automated AI Code Review** | DevOps & CI/CD | Webhook Trigger, HTTP Request (GitLab API), Code Diff Parser, Split Out, OpenAI Chat, Basic LLM Chain | [`gitlab-mr-ai-code-review.json`](./workflows/devops-and-ci/gitlab-mr-ai-code-review.json) |
| **Visual Regression Testing with Apify and Gemini Vision** | DevOps & CI/CD | Schedule Trigger, HTTP Request (Apify), Google Drive, Gemini Vision, Structured Output Parser, Google Sheets, Linear | [`visual-regression-testing-apify-gemini.json`](./workflows/devops-and-ci/visual-regression-testing-apify-gemini.json) |
| **Linear Bug Auto-Triage and Team Router** | DevOps & CI/CD | Linear Trigger, Filter, Linear, HTTP Request, OpenAI, Slack | [`linear-bug-triage-team-router.json`](./workflows/devops-and-ci/linear-bug-triage-team-router.json) |
| **Global n8n Error Handler Auto-Attacher** | DevOps & CI/CD | Error Trigger, Schedule Trigger, n8n API, Code, If, Gmail | [`default-error-handler-auto-attacher.json`](./workflows/devops-and-ci/default-error-handler-auto-attacher.json) |
| **Multi-Repo GitHub Webhook Monitor** | DevOps & CI/CD | Manual Trigger, Webhook Trigger, Split Out, HTTP Request, Set, Slack, Telegram | [`multi-repo-github-webhook-monitor.json`](./workflows/devops-and-ci/multi-repo-github-webhook-monitor.json) |
| **Restore Backed-Up n8n Workflows from GitHub** | DevOps & CI/CD | Manual Trigger, GitHub, If, Merge, Set, NoOp, n8n API | [`n8n-workflows-restore-from-github.json`](./workflows/devops-and-ci/n8n-workflows-restore-from-github.json) |

---

## Adding New Workflows

1. **Import & sanitize** a raw n8n JSON export directly into a category folder:
   ```bash
   npm run sanitize -- --import raw-exports/my-flow.json workflows/ai-research-and-rag/my-flow.json --name "My Flow"
   ```
2. **Verify zero leaked credentials or instance IDs:**
   ```bash
   npm run check
   ```
3. **Commit and push** only clean, verified `.json` files (never commit `.env` or `raw-exports/`).

## Importing into n8n
1. Open your n8n instance → **Workflows → Import from File** and select any `.json` file under `workflows/`.
2. Bind your own n8n credentials where nodes show `<CONFIGURE_IN_N8N>` (reference variable names in [`.env.example`](./.env.example)).
