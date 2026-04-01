# n8n-ai-engine

A collection of n8n workflows building a modular AI reasoning and retrieval system. Built progressively across a multi-week project — from deterministic LLM execution to RAG pipelines, intent routing, and ML-gated policy decisions.

## Stack
- **LLM**: OpenAI (via n8n LangChain nodes)
- **Vector store**: Supabase pgvector
- **Database**: PostgreSQL / Supabase
- **Orchestration**: n8n

## Workflows

### LLM Execution
| Workflow | Description |
|----------|-------------|
| `LLM_Deterministic_Executor - W1D3-B` | Structured LLM execution with deterministic output handling |
| `Deterministic LLM Response Module - W1D4-5` | Reusable sub-workflow module for consistent LLM responses with retry logic |

### RAG Pipeline
| Workflow | Description |
|----------|-------------|
| `pgvector ingestion` | Ingests documents into Supabase pgvector for semantic search |
| `Embedding Backfill (documents)-W2D3` | Backfills embeddings for existing documents in batches |
| `RAG_evalHarness-W2D4` | Evaluation harness for testing RAG retrieval quality |

### Intent Routing
| Workflow | Description |
|----------|-------------|
| `Intent-First Routing+retrieval gating-W2D5` | Routes queries by intent before deciding whether to retrieve context |
| `Hybrid Intent Router-W3D1` | Combines rule-based and LLM-based routing logic |
| `RulesFirstRouter-W3D2` | Applies deterministic rules before falling back to LLM routing |
| `Rule Proposal Generator-W3D4` | Uses an AI agent to propose new routing rules from patterns |

### Policy & Scoring API
| Workflow | Description |
|----------|-------------|
| `ReviewRiskScore_LogOnly_W4D1` | Scores review risk and logs results without enforcement |
| `ML_Policy_Gating_W4D2` | Applies ML-derived policy gates to LLM outputs |
| `API_runs_list_W3D5_1` | Webhook API — lists policy evaluation runs |
| `API_run_detail_W3D5_2` | Webhook API — returns detail for a single run |
| `API_proposals_list_W3D5_3` | Webhook API — lists pending rule proposals |
| `API_proposals_decision_W3D5_4` | Webhook API — accepts or rejects rule proposals |

## Setup
1. Import workflows into n8n via **Settings > Import**
2. Configure credentials: OpenAI API, Supabase (URL + service key)
3. Run `pgvector ingestion` first to populate the vector store
4. Workflows are designed to be run in the order indicated by their week/day suffix (W1D1, W2D3, etc.)
