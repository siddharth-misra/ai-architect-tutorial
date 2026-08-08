# AI Solution Architect Roadmap — 6 Months

To become an AI Solution Architect (not just to pass interviews) you need **AI + Cloud + Software Architecture + LLM Engineering + Production Systems + Leadership**.

This plan assumes you can already build and operate production software — services, databases, queues, cloud infrastructure, CI. It deliberately skips relearning software engineering and focuses entirely on closing the **AI architecture gaps**.

---

## How to use this roadmap

**Depth markers.** Not everything here deserves equal time. Each topic is tagged:

| Marker | Means | Time to spend |
|---|---|---|
| 🟢 **Skim** | Know the vocabulary; recognize it in a diagram or conversation | Hours |
| 🟡 **Working** | Can explain the tradeoff and pick correctly under pressure | Days |
| 🔴 **Deep** | Can design it, debug it, and defend the decision to a skeptical CTO | Weeks |

**The one rule.** Every phase ends with something you built and something you can prove. Reading about RAG for three weeks makes you sound like an architect for about ninety seconds in an interview. Building one makes you one.

**What to deliberately skip.** Training models from scratch. Implementing transformers by hand. Kaggle competitions. CUDA. Research papers beyond the ~5 listed below. None of these show up in the job.

---

## Phase overview

| # | Phase | Weeks | Deliverable |
|---|---|---|---|
| 1 | AI Foundations | 2 | Written one-pager: "How an LLM actually produces a token" |
| 2 | LLM Fundamentals | 3 | Model selection matrix with cost/latency/quality data you measured |
| 3 | Prompt Engineering | 2 | Versioned, evaluated prompt library with a regression test suite |
| 4 | RAG | 3 | Working RAG service over your own documents, with citations |
| 5 | AI Agents | 3 | Multi-step agent with tool calling and a real escalation path |
| 6 | Cloud AI Platform Services | 3 | Same RAG service, rebuilt on Bedrock Knowledge Bases + Agents |
| 7 | AI System Design | 4 | 6 architecture diagrams you can whiteboard from memory |
| 8 | AI Security | 2 | Red-team report against your own Phase 4/5 systems |
| 9 | MLOps / LLMOps | 2 | CI/CD pipeline with prompt versioning and canary deploys |
| 10 | AI Evaluation | 1 | Eval harness with LLM-as-judge + cost/latency dashboards |

**Total: 25 weeks (~6 months) at 15–20 hrs/week.**

---

# Phase 1 — AI Foundations

**2 weeks.** Objective: understand how modern AI actually works, well enough to reason about it. Not well enough to publish.

## Mathematics — 🟢 Skim only

Do **not** spend months here. You need enough to follow a conversation, not to derive backprop.

| Area | What you actually need | Why it matters to an architect |
|---|---|---|
| Linear Algebra | Vectors, matrix multiplication, embeddings | Embeddings *are* vectors; similarity search is vector math. This is the one that pays off daily. |
| Probability | Bayes theorem, distributions | Explains why models hallucinate and why temperature/top-p behave as they do |
| Statistics | Mean, variance, standard deviation | Reading eval results and latency percentiles without embarrassing yourself |
| Calculus | Gradient, loss functions, optimization | Only needed to understand *why* fine-tuning works. One afternoon. |

## Machine Learning Basics — 🟢 Skim

Understand the paradigms:

- **Supervised** — labeled data, predict a known target
- **Unsupervised** — find structure without labels
- **Reinforcement** — learn from reward signal (this is how RLHF works, so it matters later)

Understand the task types: classification, regression, clustering.

**Know these algorithms by *where they're used*, not by implementing them:**

| Algorithm | Typical use you'd see in an architecture |
|---|---|
| Linear / Logistic Regression | Baseline models, propensity scoring |
| Decision Trees / Random Forest | Interpretable tabular predictions |
| XGBoost | The default winner for tabular data — still beats LLMs on structured prediction |
| SVM | Legacy classification systems you'll inherit |
| K-Means | Clustering, embedding-space analysis, document grouping |

> **Architect's takeaway:** a huge number of "AI projects" should be XGBoost on a table, not an LLM. Knowing when *not* to use an LLM is a senior signal.

## Deep Learning — 🟡 Working knowledge

| Concept | What to take away |
|---|---|
| Neural Networks | Layers, weights, activation, forward/backward pass |
| CNN | Vision; still the right tool for many image tasks |
| RNN / LSTM | Sequential data — and *why they lost* to transformers |
| Attention | The core idea: every token can look at every other token |
| Transformer | Attention + parallelism = trainable at scale |

**The one thing to be able to explain:** why transformers changed everything. Answer: RNNs process sequentially and can't parallelize across the sequence; attention removes that constraint, so you can throw enormous compute at enormous data. Scale did the rest.

### ✅ Phase 1 done when

- [ ] You can explain, on a whiteboard, the path from raw text → tokens → embeddings → attention → next-token probability distribution → sampled token
- [ ] You can name three problems you'd solve with XGBoost instead of an LLM, and say why
- [ ] You've written the one-pager

---

# Phase 2 — LLM Fundamentals

**3 weeks.** This is the heart of AI architecture. Spend the time.

## The model landscape — 🟡 Working

### Closed / hosted models

| Family | Models | Architect notes |
|---|---|---|
| Anthropic Claude | Opus 5, Sonnet 5, Haiku 4.5 | Available on Amazon Bedrock (IDs prefixed `anthropic.`, e.g. `anthropic.claude-opus-5`). Strong on long-horizon agentic work and coding. Opus = hardest tasks, Sonnet = balanced production workhorse, Haiku = high-volume/low-latency. |
| OpenAI GPT | GPT family | Largest ecosystem and tooling gravity |
| Google Gemini | Gemini family | Native GCP integration; strong multimodal |

### Open-weight models

| Family | Why you'd choose it |
|---|---|
| Llama | Most mature open ecosystem, permissive-ish license |
| Qwen | Strong multilingual, strong small models |
| Mistral | Efficient, good price/performance at the mid-size range |
| DeepSeek | Strong reasoning at low cost |

**The question you'll actually be asked:** *"When would you use an open model instead of a hosted one?"*

Have a real answer ready. The honest one: data residency/sovereignty requirements, extreme volume where per-token cost dominates, need to fine-tune weights, air-gapped deployment, or regulatory constraints on third-party processing. **Not** "because it's cheaper" — self-hosting inference at low volume is usually *more* expensive once you count GPUs and engineers.

## Core mechanics — 🔴 Deep

These are the levers you'll pull in every design. Know them cold.

| Concept | What it controls | Where it bites you in production |
|---|---|---|
| **Tokens** | The unit of billing and context | Cost models, chunking decisions, truncation bugs |
| **Context window** | How much the model can see at once | Drives your entire RAG and memory architecture |
| **Temperature** | Randomness of sampling | Reproducibility vs. creativity |
| **Top-p / Top-k** | Which candidate tokens are eligible | Diversity control; usually leave alone |
| **Logits** | Raw pre-softmax scores | Underpins confidence scoring and structured decoding |
| **Sampling** | How the next token gets picked | The difference between deterministic-ish and creative output |

> ⚠️ **Note on current models:** Anthropic's Claude 4.6+ models (including Claude 5) have replaced manual thinking-token budgets with *adaptive thinking* plus an `effort` parameter, and the newest ones **reject** `temperature`/`top_p`/`top_k` outright. You steer behavior with prompting and `effort`, not sampling knobs. This is a real API-design shift and a great thing to bring up in an interview — it shows you're current.

## Model behavior and adaptation — 🟡 Working

| Concept | One-line definition | When an architect reaches for it |
|---|---|---|
| Prompt Engineering | Steering behavior via input | **Always first.** Cheapest, fastest, no infrastructure |
| Hallucination | Confident, wrong output | Mitigate with grounding + citations + evals, never "just prompt harder" |
| Reasoning / thinking | Model deliberates before answering | Trades latency and tokens for accuracy on hard tasks |
| RLHF | Aligning via human preference | Understand conceptually; you won't run it |
| Constitutional AI | Aligning via written principles | Anthropic's approach — worth knowing by name |
| Fine-tuning | Adapting weights to your data | When prompting + RAG genuinely fail. Rarely the first answer. |
| LoRA / PEFT | Cheap fine-tuning via small adapters | Makes fine-tuning economically viable |
| Distillation | Small model learns from large one | Cost reduction at scale |
| Quantization | Lower-precision weights | Self-hosting on smaller GPUs |

> **Interview trap:** "How would you make the model better at our domain?" The junior answer is "fine-tune it." The senior answer is: prompt engineering → RAG → evaluation-driven iteration → *then* fine-tuning, with a cost/benefit case for each step and a reason the earlier ones weren't sufficient.

## ✅ Phase 2 done when

- [ ] You've called at least three model families through code and measured cost, latency (p50/p95), and quality on the *same* task
- [ ] You have a written model-selection matrix backed by that data
- [ ] You can defend "prompt → RAG → fine-tune" as an escalation ladder

---

# Phase 3 — Prompt Engineering

**2 weeks.** Underrated. It's the highest-leverage, lowest-cost lever you have.

## Techniques — 🔴 Deep

| Technique | What it does | Use when |
|---|---|---|
| **Zero-shot** | Just ask | Default. Try this first, always |
| **Few-shot** | Show 2–5 examples | Output format matters; task is idiosyncratic |
| **Chain of Thought** | "Think step by step" | ⚠️ Largely obsolete on modern reasoning models — they do this natively. Know it for legacy systems and to explain *why* it's obsolete |
| **Tree of Thought** | Explore multiple reasoning branches | Rarely worth the cost in production |
| **Self-Consistency** | Sample N times, take majority | High-stakes decisions where cost is acceptable |
| **ReAct** | Reason + Act loop with tools | The conceptual foundation of every agent |
| **Prompt Chaining** | Break one task into a pipeline | Complex workflows; improves debuggability enormously |
| **Persona Prompting** | Assign a role | Mild effect; don't over-invest |
| **XML / structured tags** | Delimit sections clearly | Claude in particular responds well to this |
| **JSON Mode / Structured Outputs** | Schema-constrained output | **Use the API feature, not prompt begging.** Guarantees parseable output |
| **Function / Tool Calling** | Model invokes your code | The bridge between LLM and your systems |

## Production concerns — 🔴 Deep

This is what separates an engineer from an architect:

| Concern | What it means | Why it's an architecture problem |
|---|---|---|
| **Guardrails** | Input/output filtering and policy enforcement | Belongs in the platform, not in each prompt |
| **Prompt Evaluation** | Automated scoring against a test set | Without this you're changing prompts by vibes |
| **Prompt Versioning** | Prompts are code; they need version control, review, and rollback | An unversioned prompt in production is an unversioned deploy |
| **Prompt Caching** | Reuse the processed prefix across requests | ~90% cost reduction on the cached portion. This one is nearly free money |

> **Prompt caching is a prefix match.** Any byte change anywhere in the prefix invalidates everything after it. Which means: put stable content first (frozen system prompt, deterministic tool list), volatile content last (timestamps, per-request IDs, the actual question). Getting this ordering wrong is the single most common reason a team's caching "doesn't work."

## ✅ Phase 3 done when

- [ ] Your prompts live in version control with a review process
- [ ] You have an eval suite that fails the build when a prompt change regresses quality
- [ ] You can demonstrate a measured cost reduction from prompt caching
- [ ] You can explain why "add CRITICAL: YOU MUST to the prompt" is a *worse* answer on modern models than it was two years ago

---

# Phase 4 — RAG (Retrieval Augmented Generation)

**3 weeks.** One of the most-asked interview topics, and the most commonly *badly implemented* pattern in the industry.

## Why RAG — 🔴 Deep

Grounds model output in your data, keeps information current without retraining, enables citations, and enforces access control at retrieval time. It is the default answer to "how do we make it know about *our* stuff."

It is also where most projects fail, because teams treat it as "embed everything, cosine similarity, done." It isn't.

## The pipeline — 🔴 Deep

```
Documents → Chunk → Embed → Store → [Query] → Retrieve → Rerank → Compress → Inject → Generate → Cite
```

Every arrow is a design decision with a tradeoff.

### Ingestion

| Decision | Options | The tradeoff |
|---|---|---|
| **Chunk size** | 256 / 512 / 1024 tokens | Small = precise retrieval, lost context. Large = rich context, diluted relevance |
| **Chunk overlap** | 10–20% typical | Prevents cutting mid-thought; costs storage and duplication |
| **Chunking strategy** | Fixed / recursive / semantic / document-structure-aware | Structure-aware almost always wins on real documents |
| **Embeddings** | Model choice, dimensionality | Dimension count drives index size and query latency |

### Retrieval

| Technique | What it adds | Verdict |
|---|---|---|
| **Semantic search** | Meaning-based matching via vectors | Baseline |
| **BM25 / keyword** | Exact-term matching | Catches names, IDs, and jargon that embeddings miss |
| **Hybrid search** | Both, fused | ⭐ **This is the answer in interviews.** Neither alone is sufficient |
| **Metadata filtering** | Pre-filter by tenant, date, permission | **Non-negotiable for enterprise** — this is how access control works |
| **Reranking** | A second, more expensive model reorders top-N | Biggest single quality win per unit of effort |
| **Compression** | Strip irrelevant text from retrieved chunks | Cuts cost and reduces distraction |

### Generation

| Concern | What it means |
|---|---|
| **Context injection** | How retrieved chunks are placed into the prompt |
| **Context window optimization** | More context ≠ better; irrelevant context actively degrades output |
| **Grounding** | Instructing the model to answer *only* from provided context |
| **Citation** | Every claim traceable to a source chunk — the difference between a demo and an enterprise product |

## Vector databases — 🟡 Working

| Option | Choose when |
|---|---|
| **pgvector** | ⭐ If you already run PostgreSQL, start here. One less system to operate, and it's good enough for a very large fraction of workloads |
| **OpenSearch** | You need hybrid search out of the box and are already on AWS |
| **Qdrant** | Self-hosted, performance-focused, good filtering |
| **Pinecone** | Fully managed, you want zero ops |
| **Weaviate** | Hybrid search + built-in modules |

**Index types — 🟢 Skim, but know the names:**

| Index | Tradeoff |
|---|---|
| **HNSW** | Graph-based. Fast queries, high memory, slow build. The common default |
| **IVF** | Cluster-based. Lower memory, needs training, tunable recall |
| **ANN** (approximate nearest neighbor) | The general category — you trade exactness for speed |

> **Interview answer:** "Which vector DB should we use?" → "Probably the one you already run. If you're on Postgres, pgvector until you have a measured reason to leave. Introducing a new stateful system is a real operational cost that needs a real justification."

## Embedding models — 🟡 Working

| Model | Notes |
|---|---|
| **Amazon Titan Embeddings** | Native Bedrock integration — the path of least resistance on AWS |
| **Cohere Embed** | Also on Bedrock; strong multilingual |
| **OpenAI embeddings** | Widely used, well-documented baseline |
| **Voyage** | Strong retrieval quality, domain-specific variants |
| **BGE / E5** | Open-weight, self-hostable, strong for the price (free) |
| **Jina** | Long-context embeddings |

**What actually matters when choosing:** dimensionality (index cost), max input length (chunking constraint), multilingual support, domain fit, and whether you can afford to re-embed your entire corpus when you switch. That last one is the trap — **changing embedding models means reindexing everything.**

## ✅ Phase 4 done when

- [ ] You have a working RAG service over documents you care about
- [ ] It does hybrid search + reranking, and you can show the quality delta over naive semantic-only
- [ ] Every answer carries citations back to source chunks
- [ ] Metadata filtering enforces per-user access control
- [ ] You can whiteboard the full pipeline and name the tradeoff at every stage

---

# Phase 5 — AI Agents

**3 weeks.** Very important, and currently the most hype-inflated area — which means being clear-eyed about it is a differentiator.

## Core concepts — 🔴 Deep

| Concept | Definition |
|---|---|
| **Agent** | An LLM in a loop with tools and a goal |
| **Workflow** | Predetermined steps, code-controlled orchestration |
| **Planner** | Decomposes a goal into steps |
| **Executor** | Carries out individual steps |
| **Memory** | Short-term (conversation) and long-term (persisted across sessions) |
| **Reflection** | Agent critiques its own output and retries |
| **Critic / Evaluator** | A separate pass that judges the work |
| **Multi-agent** | Multiple specialized agents collaborating |
| **Coordinator** | Routes work to the right agent |
| **Delegation** | Handing a scoped subtask to a subagent with a fresh context window |
| **Task Graph** | Dependencies between steps (DAG) |

## The question that separates seniors from juniors

**"Workflow or agent?"**

Start with the simplest tier that works:

| Tier | Use when | Cost/risk |
|---|---|---|
| **Single LLM call** | Classification, extraction, summarization, Q&A | Lowest |
| **Workflow** (code-orchestrated, LLM steps) | Multi-step but the steps are known in advance | Low, debuggable, predictable |
| **Agent** (model-orchestrated) | Task is genuinely open-ended and can't be specified up front | Highest cost, latency, and failure surface |

**Four checks before you build an agent:**

1. **Complexity** — is the task genuinely hard to specify in advance?
2. **Value** — does the outcome justify higher cost and latency?
3. **Viability** — is the model actually capable at this task type?
4. **Cost of error** — can mistakes be caught and recovered from (tests, review, rollback)?

If any answer is "no," stay at a simpler tier. *Saying this in an interview is a strong signal* — most candidates reach for agents reflexively.

## Frameworks — 🟡 Working

| Framework | Position |
|---|---|
| **LangGraph** | Graph-based orchestration, explicit state. Currently the strongest general choice |
| **LangChain** | Huge ecosystem, heavy abstraction. Know it; be skeptical of it |
| **CrewAI** | Role-based multi-agent, opinionated |
| **AutoGen** | Conversational multi-agent, research-leaning |
| **Anthropic Claude Agent SDK** | Batteries-included coding/filesystem agent harness, self-hosted |
| **Amazon Bedrock Agents** | Managed agents on AWS — your most likely production path given your background |
| **Spring AI** | ⭐ JVM-native. The natural choice in a Java/Spring estate |

> **Architect's opinion worth holding:** frameworks are optional. A tool-calling loop is ~50 lines of code. Frameworks earn their keep through observability, state management, and team conventions — not through the loop itself. Be able to explain what you'd give up by *not* using one.

## Protocols and integration — 🟡 Working

| Term | What it is |
|---|---|
| **Tool / Function Calling** | The model requests your code be executed and receives the result |
| **MCP** (Model Context Protocol) | Open standard for connecting models to tools and data sources — the "USB-C for AI context." Rapidly becoming the integration standard |
| **A2A** (Agent-to-Agent) | Emerging protocols for inter-agent communication |

**MCP is worth real time.** It's the direction enterprise integration is going, and knowing it well is currently a strong differentiator.

## ✅ Phase 5 done when

- [ ] You've built an agent with real tool calling — not a demo, one that touches a real system
- [ ] It has an escalation path to a human and an approval gate on destructive actions
- [ ] You've built the same feature *twice* — once as a workflow, once as an agent — and can compare cost, latency, and reliability with numbers
- [ ] You've connected something over MCP

---

# Phase 6 — Cloud AI Platform Services

**3 weeks.** Master AWS. This is your existing moat — deepen it.

## Amazon Bedrock — 🔴 Deep

Know this cold. It's the most likely centerpiece of any architecture you propose.

| Feature | What it gives you | Architect relevance |
|---|---|---|
| **Foundation Models** | Multi-vendor model access via one API (Claude, Llama, Titan, Mistral, and others) | Model portability without rewriting your integration layer |
| **Knowledge Bases** | Managed RAG — ingestion, chunking, embedding, retrieval | Compare honestly against a hand-built pipeline. Managed = faster; custom = more control over chunking and reranking |
| **Agents** | Managed agent orchestration with action groups | Reduces undifferentiated heavy lifting |
| **Guardrails** | Content filtering, PII redaction, denied topics, contextual grounding checks | ⭐ Centralized policy enforcement — a genuine architectural advantage over per-app filtering |
| **Prompt Management** | Versioned prompts as a managed resource | Ties directly to Phase 3 |
| **Model Evaluation** | Automated and human eval workflows | Ties directly to Phase 10 |
| **Batch Inference** | Async bulk processing at reduced cost | The right answer for non-latency-sensitive volume |
| **Provisioned Throughput** | Reserved capacity | Predictable latency and cost at scale, at the price of commitment |
| **Cross-region Inference** | Automatic routing across regions | Availability and throughput headroom — check data-residency implications first |

> Bedrock model IDs carry a provider prefix — `anthropic.claude-opus-5`, not `claude-opus-5`. Small detail, but getting it wrong in a code screen is avoidable.

## Amazon SageMaker — 🟡 Working

You are unlikely to live here day-to-day, but you must be able to say when it's the right answer.

| Capability | When it matters |
|---|---|
| **Training** | Custom models, fine-tuning at scale |
| **Deployment / Endpoints** | Hosting your own or open-weight models |
| **JumpStart** | Pre-built model deployment |
| **Pipelines** | ML workflow orchestration |
| **Model Registry** | Versioning and approval gates |
| **Auto Scaling** | Endpoint capacity management |
| **Feature Store** | Shared features across training and serving |
| **Clarify** | Bias detection and explainability |

**When SageMaker beats Bedrock:** you need custom model weights, self-hosted open models, classical ML alongside GenAI, or full control over the serving stack.

## Supporting AWS services — 🟡 Working

You already know most of this. The skill here is knowing the *AI-specific* role each plays.

**Compute & API**

| Service | AI-specific role |
|---|---|
| Lambda | Tool implementations, lightweight orchestration |
| ECS / EKS | Long-running agents, self-hosted inference |
| Step Functions | ⭐ Deterministic workflow orchestration — often the correct alternative to an agent |
| API Gateway | Rate limiting, auth, throttling at the edge |

**Data & State**

| Service | AI-specific role |
|---|---|
| S3 | Document corpus, model artifacts |
| OpenSearch | ⭐ Vector + hybrid search |
| Aurora / RDS (pgvector) | ⭐ Vectors alongside your relational data |
| Redis / ElastiCache | ⭐ Semantic cache, session memory, rate limiting |

**Eventing**

| Service | AI-specific role |
|---|---|
| Kafka / MSK | Streaming ingestion into your RAG index |
| EventBridge, SNS, SQS | Async agent triggers, retry/DLQ for failed generations |
| Kinesis | Real-time ingestion pipelines |

**Security & Ops**

| Service | AI-specific role |
|---|---|
| IAM | Per-model and per-agent access control |
| Secrets Manager | API keys, model credentials |
| CloudWatch | Token usage, latency, error rates |
| CloudFront | Edge delivery, streaming responses |

**AI/ML managed services** — 🟢 Skim. Know they exist and roughly what they cost, so you don't build what you could buy:

| Service | Use |
|---|---|
| Textract | Document/OCR extraction |
| Comprehend | NLP: entities, sentiment, PII detection |
| Transcribe / Polly | Speech-to-text / text-to-speech |
| Rekognition | Image and video analysis |
| Translate | Machine translation |

> **Real design question:** Textract + Claude, or Claude's vision capability alone? Answer with numbers: Textract is cheaper and more deterministic for structured forms; a vision-capable model handles layout ambiguity and reasoning better. Frequently the right answer is both — Textract for extraction, the model for interpretation.

## ✅ Phase 6 done when

- [ ] Your Phase 4 RAG service is rebuilt on Bedrock Knowledge Bases, and you can compare the two honestly
- [ ] Bedrock Guardrails is enforcing a real policy in front of it
- [ ] You can draw the full AWS architecture for an enterprise AI system without looking anything up

---

# Phase 7 — AI System Design

**4 weeks.** This is where Solution Architects earn the title — and it's the bulk of your interview time.

## Reference architectures to design

Design each of these end-to-end. Diagram, component list, data flow, failure modes, cost estimate.

| # | System | The hard part |
|---|---|---|
| 1 | **Enterprise Chatbot** | Conversation state, multi-tenancy, cost per conversation |
| 2 | **Customer Support AI** | Escalation to human, CRM integration, tone consistency |
| 3 | **Healthcare AI** | HIPAA, PHI redaction, clinical accuracy, audit trail |
| 4 | **Legal AI** | Citation fidelity, hallucination is catastrophic, document scale |
| 5 | **Banking AI** | Regulatory audit, explainability, PII, transaction safety |
| 6 | **Document Processing / OCR** | Layout variance, human review loop, extraction confidence |
| 7 | **Resume Parser** | Schema extraction at volume, bias risk |
| 8 | **Enterprise Search** | Permission-aware retrieval across heterogeneous sources |
| 9 | **Recommendation Engine** | Where an LLM genuinely helps vs. where it's pure overhead |
| 10 | **Fraud Detection** | Latency budget, LLM as *explainer* over an ML detector |
| 11 | **Voice AI** | End-to-end latency budget, streaming, barge-in |
| 12 | **Meeting Assistant** | Diarization, long-context summarization, action extraction |
| 13 | **Coding Assistant** | Repository indexing, context selection, safe execution |
| 14 | **Knowledge Assistant** | Freshness, source-of-truth conflicts |

> Don't design all 14. Design **6 deeply** and be able to reason about the rest. Depth beats breadth in a design interview — every time.

## Non-functional requirements — 🔴 Deep

For each system, be able to answer:

### Performance

| Concern | Key questions |
|---|---|
| **Latency** | What's the budget? Time-to-first-token or time-to-completion? Streaming? |
| **Streaming** | Are you streaming responses? What breaks if you do (guardrails, structured output)? |
| **Caching** | Prompt cache, semantic cache, embedding cache — which layers apply? |
| **Scalability** | Where's the bottleneck — model throughput, vector DB, or your own service? |
| **Autoscaling** | What signal do you scale on? Token throughput, not CPU |

### Reliability

| Concern | Key questions |
|---|---|
| **Rate limiting** | Per-tenant quotas? Token-based or request-based? |
| **Retry** | Exponential backoff with jitter. Which errors are retryable (429, 5xx) vs. not (400) |
| **Circuit breaker** | What happens when the model provider degrades? |
| **Fallback** | Alternate model, cached response, or graceful degradation? |
| **Multi-region / DR** | RTO/RPO. Is your vector index replicated? |

### Operations

| Concern | Key questions |
|---|---|
| **Observability** | Can you trace one user request through retrieval, generation, and tools? |
| **Monitoring** | Token usage, cost per request, latency percentiles, quality scores |
| **Tracing** | Distributed tracing across the agent loop is genuinely hard — have an answer |
| **Logging** | What do you log when the payload contains PII? |

### Cost

| Concern | Key questions |
|---|---|
| **Cost per request** | Can you compute it? Attribute it per tenant? |
| **Cost optimization** | Model routing, caching, batch, smaller models — see the appendix |
| **Budget guardrails** | What stops a runaway agent loop from burning $10k overnight? |

> **The question that gets asked in every senior interview:** *"How do you control cost?"* Have a layered answer: prompt caching → semantic caching → model routing (cheap model first, escalate on failure) → batch inference for async work → hard budget caps per session. Numbers make it credible.

## ✅ Phase 7 done when

- [ ] 6 architectures diagrammed, each with failure modes and a cost model
- [ ] You can whiteboard any of the 6 from memory in 15 minutes
- [ ] For each, you can name the single biggest risk and how you'd mitigate it

---

# Phase 8 — AI Security

**2 weeks.** Increasingly the thing that kills enterprise deals. Know it properly.

## The threat model — 🔴 Deep

| Threat | What it is | Mitigation |
|---|---|---|
| **Prompt Injection** | User input hijacks instructions | Never trust user text as instruction. Structural separation, not prompt pleading |
| **Indirect Prompt Injection** | ⭐ Malicious instructions hidden in *retrieved content* — a document, a web page, a tool result | The genuinely hard one. Treat all retrieved content as untrusted; constrain tool permissions; require approval for consequential actions |
| **Jailbreak** | Bypassing safety behavior | Provider guardrails + your own output filtering |
| **Data Leakage** | Model exposes data across tenants or from training | Retrieval-time access control, output filtering, per-tenant isolation |
| **PII Exposure** | Personal data in prompts, logs, or outputs | Detect and redact at the boundary (Comprehend, Bedrock Guardrails) |
| **Secrets Exposure** | Credentials in prompts or agent context | Never put secrets in prompts — they persist in conversation history and logs |
| **Model Abuse** | Your endpoint used as a free LLM | Auth, rate limiting, cost caps per tenant |
| **Excessive Agency** | Agent takes destructive action | Least-privilege tools, human approval for irreversible actions |

**Study the OWASP Top 10 for LLM Applications.** It's the shared vocabulary in every enterprise security review you will sit in.

## Defenses — 🔴 Deep

| Layer | Mechanism |
|---|---|
| **Input** | Injection detection, PII redaction, rate limiting |
| **Retrieval** | ⭐ Permission filtering *before* retrieval — never retrieve what the user can't see and hope the model stays quiet about it |
| **Generation** | Grounding instructions, structured outputs, restricted tools |
| **Output** | Content filtering, PII scrubbing, hallucination/grounding checks, citation validation |
| **Action** | Human approval gates for irreversible operations |
| **Audit** | Full request/response logging with retention policy |

> **The architecture principle:** an agent's blast radius equals the union of its tool permissions. Design the tool surface, not just the prompt. A read-only agent that gets prompt-injected is embarrassing; one with database write access is an incident.

## ✅ Phase 8 done when

- [ ] You've successfully prompt-injected your *own* Phase 4/5 systems and written it up
- [ ] You've implemented layered defenses and re-tested
- [ ] You can walk through the OWASP LLM Top 10 with a mitigation for each
- [ ] You can explain why indirect prompt injection is harder than direct

---

# Phase 9 — MLOps / LLMOps

**2 weeks.** The difference between a prototype and a product.

## The lifecycle — 🔴 Deep

| Stage | LLM-specific concern |
|---|---|
| **Versioning** | ⭐ Prompts, models, retrieval configs, *and* eval sets all need versions. A prompt change is a deploy |
| **CI/CD** | Evals run in the pipeline. A quality regression should fail the build like a test failure |
| **Model Registry** | Which model version is in production, and who approved it |
| **Testing** | Unit tests for tools, eval suites for prompts, integration tests for the whole chain |

## Deployment strategies — 🟡 Working

| Strategy | LLM-specific note |
|---|---|
| **Canary** | Route 5% of traffic to the new prompt/model, watch quality *and* cost metrics |
| **Blue/Green** | Instant rollback — valuable because prompt regressions are often subtle and delayed |
| **Shadow** | Run the new config in parallel, compare outputs, ship nothing to users. ⭐ Ideal for LLM changes |
| **A/B Testing** | Statistical comparison on real traffic. Needs a quality metric, not just clicks |

## Continuous operations — 🔴 Deep

| Concern | What to watch |
|---|---|
| **Quality monitoring** | Automated eval scores on a sample of production traffic |
| **Cost monitoring** | Tokens per request, cost per tenant, trend alerts |
| **Latency monitoring** | Time-to-first-token and total, at p50/p95/p99 |
| **Drift detection** | Input distribution shifts; provider model updates changing behavior underneath you |
| **Feedback loop** | Thumbs up/down → eval set → prompt improvement. Close the loop or you're flying blind |

> **The thing most teams miss:** your provider can update the model under you. Behavior shifts without a deploy on your side. Pin model versions where the API allows it, and monitor quality continuously — not just at release.

## ✅ Phase 9 done when

- [ ] Prompt changes flow through CI/CD with automated evals as a gate
- [ ] You've done a canary or shadow deployment of a prompt change
- [ ] Cost and quality dashboards exist and alert
- [ ] You can explain what happens when the provider silently improves the model

---

# Phase 10 — AI Evaluation

**1 week.** The shortest phase and the one that makes everything else measurable.

## Metrics — 🟡 Working

### Traditional NLP metrics — 🟢 Skim

| Metric | What it measures | Reality check |
|---|---|---|
| **BLEU** | N-gram overlap (translation) | Largely obsolete for LLM output. Know the name |
| **ROUGE** | N-gram recall (summarization) | Same — legacy, but appears in interviews |
| **BERTScore** | Semantic similarity via embeddings | Better than BLEU/ROUGE, still limited |
| **Exact Match** | Literal correctness | Genuinely useful for extraction and structured output |

### RAG-specific metrics — 🔴 Deep

| Metric | Question it answers |
|---|---|
| **Faithfulness** | Is the answer supported by the retrieved context? |
| **Answer Relevancy** | Does it actually address the question? |
| **Context Precision** | Was the retrieved context relevant? |
| **Context Recall** | Did retrieval find everything needed? |
| **Hallucination Rate** | How often does it assert unsupported claims? |

> ⭐ Splitting *retrieval* quality from *generation* quality is the key insight. When RAG output is bad, these metrics tell you which half to fix. Most teams can't answer that question, and it costs them weeks.

### Operational metrics — 🔴 Deep

Latency (p50/p95/p99), token usage (in/out), cost per request, error rate, cache hit rate. These are your SLOs.

## Evaluation approaches — 🔴 Deep

| Approach | Strengths | Weaknesses |
|---|---|---|
| **Human Evaluation** | Gold standard for quality | Slow, expensive, doesn't scale |
| **LLM-as-Judge** | ⭐ Scales, surprisingly well-correlated with human judgment | Needs its own calibration; judges have biases (position, verbosity, self-preference) |
| **Golden Dataset** | Fast, deterministic, CI-friendly | Only covers what you thought to include |
| **Production Sampling** | Reflects reality | Lagging indicator; needs labeling |

**The practical answer:** golden dataset in CI (fast gate) + LLM-as-judge on production samples (broad coverage) + periodic human review (calibrates the judge). All three, layered.

## ✅ Phase 10 done when

- [ ] An eval harness runs against your Phase 4 RAG system
- [ ] Retrieval and generation quality are measured separately
- [ ] LLM-as-judge is calibrated against a human-labeled sample
- [ ] Cost and latency are on the same dashboard as quality

---

# Portfolio Projects

Build these. They *are* your interview answers — every design question becomes "here's how I actually did it."

| # | Project | Demonstrates | Priority |
|---|---|---|---|
| 1 | **Enterprise RAG Platform**<br>Multi-source ingestion, hybrid search, citations, access control | The single most-asked architecture | ⭐⭐⭐ Build first |
| 2 | **Multi-Agent Customer Support**<br>Planner, retriever, tool executor, escalation workflow | Agent orchestration + human-in-the-loop | ⭐⭐⭐ |
| 3 | **Intelligent Document Processing**<br>OCR, classification, entity extraction, validation, human review | Hybrid AI/ML pipeline, confidence thresholds | ⭐⭐⭐ |
| 4 | **AI Code Review Assistant**<br>Repo indexing, explanation, PR review, security checks | Large-context handling, code understanding | ⭐⭐ |
| 5 | **AI Financial Advisor**<br>Portfolio analysis, RAG over filings, risk analysis, report generation | Regulated domain, grounding, accuracy stakes | ⭐⭐ |
| 6 | **Voice AI Assistant**<br>STT → LLM reasoning → tool calling → TTS | Latency budgeting, streaming architecture | ⭐ |
| 7 | **AI Workflow Automation Platform**<br>Agent orchestration, connectors, scheduling, human approvals | Platform thinking, multi-tenancy | ⭐ |

**Build 3 well. Don't build 7 badly.** A single production-quality system with real evals, monitoring, and a written architecture doc beats seven demos every single time.

Every project should ship with: a README with an architecture diagram, an eval suite with results, a cost analysis, and a "what I'd do differently" section. That last one signals seniority more than the code does.

---

# Interview Preparation

## Be ready to design and defend

- End-to-end AI architecture from a vague business requirement
- Model selection — why Claude vs. GPT vs. Gemini vs. open weights, with cost/latency/governance reasoning
- RAG optimization — the whole pipeline, with the tradeoff at each stage
- Agent orchestration — and when *not* to use an agent
- Security and guardrails — including indirect prompt injection
- Cost optimization — layered, with numbers
- Latency optimization — streaming, caching, model routing
- Multi-region deployment and disaster recovery
- Monitoring and evaluation strategy
- Explicit trade-off analysis on every decision

## How senior candidates actually differentiate

| Junior answer | Senior answer |
|---|---|
| "We'd use an agent" | "We'd start with a workflow; here's the specific condition under which I'd escalate to an agent" |
| "We'd fine-tune it" | "Prompting, then RAG, then evals — fine-tuning only if those measurably fail, and here's the cost case" |
| "We'd use Pinecone" | "We're already on Postgres; pgvector until we have measured a reason to add a system" |
| "It's fast" | "p95 time-to-first-token is 800ms; here's the budget breakdown and where it goes" |
| "We'd add guardrails" | "Guardrails at four layers: input, retrieval, output, and action — because injection can arrive through retrieved content" |
| "It works well" | "Faithfulness 0.91, answer relevancy 0.87, and here's the failure mode in the remaining 9%" |

**Practice whiteboarding.** Draw the architecture, then justify every box and every arrow. Interviewers probe the arrows — the integration points, the failure modes, the data flow — far more than the boxes.

**Have three numbers memorized for each project you built:** cost per request, p95 latency, and a quality metric. Specificity is the credibility signal.

---

# Suggested Weekly Schedule

**15–20 hours/week.**

| Day | Focus | Time |
|---|---|---|
| Monday | AI / LLM theory | 2–3 hrs |
| Tuesday | AWS AI services | 2–3 hrs |
| Wednesday | Build project features | 2–3 hrs |
| Thursday | RAG & agent frameworks | 2–3 hrs |
| Friday | System design & architecture | 2–3 hrs |
| Saturday | Hands-on project + reading | 4–5 hrs |
| Sunday | Mock interviews, diagrams, revision | 3–4 hrs |

**Protect Saturday.** It's the only block long enough for real building. Theory days can slip; build days cannot.

---

# Reference Appendix

The following are cross-cutting skills you'll use throughout every phase. Treat them as reference, not as a sequential curriculum.

## Programming skills

Audit yourself against this list; strengthen what's weak and add what's missing.

| Skill | Priority | Note |
|---|---|---|
| **Python** | 🎯 Non-negotiable | The entire AI ecosystem is Python-first. You don't need to be excellent — you need to be fluent enough to read libraries and prototype |
| Your primary backend language | ✅ Keep | Enterprise depth in *any* mature stack is a genuine differentiator — most AI candidates don't have it |
| An LLM framework for that language | 🎯 Add | Spring AI on the JVM, LangChain/LlamaIndex or the raw SDK in Python, the Vercel AI SDK in TypeScript |
| REST / gRPC / GraphQL | ✅ Keep | gRPC matters for low-latency internal inference calls |
| Docker / Kubernetes | ✅ Keep | Self-hosted inference and agent runtimes |
| Terraform | 🎯 Deepen | AI infrastructure as code |
| CI (GitHub Actions or equivalent) | 🎯 Deepen | Where your eval gates will live |

## Databases

| Database | AI-specific role |
|---|---|
| PostgreSQL + **pgvector** | ⭐ Relational + vector in one system. The default worth beating |
| Redis | Semantic cache, session memory, rate limiting |
| OpenSearch | Hybrid (vector + BM25) search |
| MongoDB | Flexible document storage for varied source formats |
| **Neo4j / Knowledge Graphs** | GraphRAG — relationship-aware retrieval. Emerging and differentiating |

## Infrastructure

Docker · Kubernetes · ECS · EKS · Helm · NGINX · Load Balancers · CDN · DNS · TLS · VPN · IAM · Autoscaling

**AI-specific note:** autoscale on *token throughput*, not CPU. GPU-backed inference scales on entirely different signals than stateless web services, and cold starts are measured in minutes, not seconds.

## Architecture patterns

You know these. The skill is applying them to AI systems.

| Pattern | AI-specific application |
|---|---|
| Microservices | Separate retrieval, generation, and orchestration services |
| Event Driven | Async ingestion pipelines, agent triggers |
| CQRS | Separate read-optimized vector index from write-side source of truth |
| Saga | Multi-step agent actions with compensating transactions |
| DDD | Bounded contexts map cleanly to specialized agents |
| Hexagonal / Clean | ⭐ Keeps model providers swappable — genuinely valuable given how fast models change |
| Serverless | Lambda-based tool implementations |
| Multi-tenant | Per-tenant retrieval isolation, quotas, and cost attribution |
| API Gateway / BFF | Rate limiting, streaming response handling |
| Strangler | Incrementally replacing legacy logic with AI components |

## AI design patterns

| Pattern | What it solves |
|---|---|
| **RAG** | Grounding in your data |
| **Agentic RAG** | Model decides *what* and *whether* to retrieve |
| **Graph RAG** | Relationship-aware retrieval over a knowledge graph |
| **Hierarchical Agents** | Coordinator delegates to specialists |
| **Planner–Executor** | Separate planning from doing |
| **Reflection** | Self-critique and retry |
| **Evaluator / Critic** | Independent quality gate |
| **Router** | Classify the request, dispatch to the right handler |
| **Model Routing** | ⭐ Cheap model first, escalate to expensive only when needed. Large cost lever |
| **Multi-Model** | Different models for different subtasks |
| **Fallback** | Alternate model or cached response on failure |
| **Hybrid Search** | Semantic + keyword |
| **Semantic Cache** | Serve cached answers for semantically similar queries |
| **Prompt Cache** | ⭐ Reuse the processed prefix — ~90% cheaper on the cached span |

## Observability

| Tool | Role |
|---|---|
| **OpenTelemetry** | ⭐ Vendor-neutral tracing. Trace a request across retrieval → generation → tools |
| Prometheus / Grafana | Metrics and dashboards |
| CloudWatch | AWS-native metrics, logs, alarms |
| Jaeger | Distributed tracing |
| ELK / OpenSearch | Log aggregation and search |

**What to instrument specifically for AI:** tokens in/out per request, cost per request and per tenant, time-to-first-token, cache hit rate, retrieval latency and result count, tool call success rate, eval scores on sampled traffic.

## Cost optimization

Ordered by typical impact-per-effort:

| Lever | Typical impact | Effort |
|---|---|---|
| **Prompt caching** | Very high | Low ⭐ start here |
| **Model routing** (cheap → expensive) | Very high | Medium |
| **Semantic caching** | High | Medium |
| **Smaller models** for simple tasks | High | Low |
| **Batch inference** for async work | High (~50% typical discount) | Low |
| **Embedding cache** | Medium | Low |
| **Prompt compression** | Medium | Medium |
| **Provisioned throughput** | Medium (at scale) | High commitment |
| **Streaming responses** | Perceived latency, not cost | Low |
| **Spot instances / autoscaling** | Only for self-hosted inference | Medium |

> **Measure before optimizing.** Instrument cost per request first. Most teams optimize the wrong layer because they never attributed the spend.

---

# Learning Resources

## Books

| Book | Why |
|---|---|
| **AI Engineering** — Chip Huyen | ⭐ Closest thing to a textbook for this exact role. Start here |
| **Designing Machine Learning Systems** — Chip Huyen | Production ML systems thinking |
| **Designing Data-Intensive Applications** — Kleppmann | ⭐ Not AI-specific, and still the most valuable architecture book on the list |
| **Building LLM-Powered Applications** | Practical implementation patterns |
| **Machine Learning System Design Interview** | Interview-shaped practice |

## Primary documentation

Read the docs over the blog posts. This field moves faster than books can track.

- **Anthropic documentation** — models, prompting, tool use, agents
- **AWS Bedrock documentation** — the service you'll build on
- **Model Context Protocol (MCP) specification** — the emerging integration standard
- **Spring AI** — the JVM-native path, if that is your estate
- **LangGraph** — agent orchestration patterns

## Practice

| Platform | Purpose |
|---|---|
| **AWS Workshops** | ⭐ Hands-on Bedrock labs — highest signal per hour |
| **GitHub** | Your portfolio. This is what gets read |
| **Hugging Face** | Open models, datasets, embedding leaderboards |
| **LeetCode** | Coding-round maintenance only. Do not over-invest — this role isn't won on algorithms |

---

# Final Outcome

By following this roadmap, you should be able to:

- **Design** enterprise-grade AI solutions starting from ambiguous business requirements
- **Select** models based on cost, latency, quality, and governance — and defend the choice with data
- **Build** production-ready RAG and agentic systems with citations, evals, and access control
- **Architect** secure, observable, scalable AI platforms on AWS
- **Evaluate** systems rigorously and improve them based on measurement rather than intuition
- **Lead** technical discussions with both engineering teams and non-technical stakeholders
- **Interview** strongly for senior AI Solution Architect roles at product companies, consultancies, and large enterprises

**The differentiator won't be knowing more terms than the next candidate.** It will be having built real systems, measured them honestly, and being able to explain every tradeoff you made — including the ones you got wrong.
