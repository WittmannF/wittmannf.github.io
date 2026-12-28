---
title: 'Beyond RAG: Designing Long-Term Memory for AI Agents'
description: 'A literature-guided exploration of how AI agents can turn noisy event streams into auditable knowledge, track an evolving world, and retrieve the right context across sessions.'
pubDate: 2026-12-28
tags: ['AI', 'Agents', 'Context Engineering', 'RAG', 'Agent Memory']
lang: 'en'
---

> [Leia a versão em português](/pt/blog/agent-memory-longitudinal-pt). This article continues the [Context Engineering guide](/blog/context-engineering) and focuses on what happens to context between sessions, over months or years.

Imagine an AI assistant that has access to years of your emails, meetings, notes, project documents, and conversations. New information arrives every day. Most of it is mundane. Some of it is important today and irrelevant next month. A seemingly trivial comment may become essential six months later.

You can index everything and build a retrieval-augmented generation (RAG) pipeline. But how should the assistant know which project decisions are still current? How should it connect an email from March, a meeting in June, and a code change in December? Should it rediscover every conclusion each time you ask a question? What happens when its previous conclusions turn out to be wrong?

These are not merely retrieval questions. They are questions about **long-term agent memory**: how a system forms, maintains, and uses knowledge from experience.

My hypothesis is that a useful memory engine needs both searchable original evidence and evolving representations of what that evidence means. The details depend on the workload, and the empirical literature offers good starting points rather than a universal winner.

## 1. Context is not memory

Context engineering is the discipline of deciding what information enters a model's context window during a task. Memory concerns the information that remains available after a session ends and can shape later tasks.

| Concept | Question it answers |
| --- | --- |
| Corpus | What information has been collected? |
| Search index | How can relevant records be found? |
| Working context | What does the agent need for this task right now? |
| Persistent memory | What should survive the session? |
| Knowledge representation | What can we say about the corpus, and why? |
| State projection | What is true now, as distinct from what was true before? |

The original [RAG paper](https://arxiv.org/abs/2005.11401) combines a model with non-parametric external information. A simple retrieval pipeline might fetch passages and generate an answer without storing the resulting synthesis. That is not a limitation of every RAG architecture; it is a useful baseline to compare against systems that maintain knowledge between queries.

The survey [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564) organizes the field along representation, function, and lifecycle dimensions. For an engineer, this suggests separating the storage medium (files, structured records, vectors, graphs) from the reason for remembering (facts, experience, current work) and from the policy that updates and retrieves memory.

The distinction matters because the best retriever cannot retrieve a conclusion that was never represented, and a beautifully written summary cannot recover details that were discarded.

## 2. The information retrieval foundation still matters

A memory system does not eliminate the need for search. It makes the search problem more interesting.

A first useful baseline combines:

1. Lexical search (BM25 or full-text search) for names, IDs, exact terms, and dates.
2. Dense retrieval for semantic similarities and paraphrases.
3. Rank fusion, such as [Reciprocal Rank Fusion](https://research.google/pubs/reciprocal-rank-fusion-outperforms-condorcet-and-individual-rank-learning-methods/), to combine the candidates.
4. Optional cross-encoder reranking of a limited candidate set.
5. Evidence assembly under a token budget, with deduplication, permission filters, timestamps, and source references.

[Dense Passage Retrieval](https://arxiv.org/abs/2004.04906), [ColBERT](https://arxiv.org/abs/2004.12832), and [BEIR](https://arxiv.org/abs/2104.08663) give different perspectives on retrieval, efficiency, and generalization. [Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval) shows why a piece of text may need information about its surrounding document before indexing.

Long context is a legitimate alternative when the corpus fits, but a large context window does not guarantee reliable use of every token. [Lost in the Middle](https://arxiv.org/abs/2307.03172) demonstrates positional sensitivity in long contexts. The practical question is not just whether an evidence set fits, but whether the model can use it without unnecessary distraction.

The raw corpus should remain searchable. You cannot know today every question that might be asked next year.

## 3. From retrieval to consolidation

There is a difference between remembering an event and knowing something because several events happened.

Consider an imaginary software project:

| Date | Event |
| --- | --- |
| May 2 | The team agrees to evaluate a candidate model. |
| May 5 | A test finds errors on long documents. |
| May 9 | A second run reproduces errors in that subset. |
| May 12 | The team decides to retain the current model and investigate segmentation. |

A raw event store preserves the original messages and reports. A search index helps find them. A memory processor can construct an evidence-backed record of the evaluation and decision. It can also propose a hypothesis about the relationship between document length and errors, clearly marked as a hypothesis rather than a demonstrated causal relationship.

This is knowledge consolidation. The key is not to generate more text, but to make subsequent retrieval and reasoning cheaper or more accurate while retaining the evidence needed to audit the synthesis.

Several research streams provide relevant mechanisms:

- [Generative Agents](https://arxiv.org/abs/2304.03442) connects a stream of experiences to higher-level reflections and later decisions.
- [MemGPT](https://arxiv.org/abs/2310.08560) separates limited active context from a larger persistent memory, drawing on operating-system abstractions.
- [RAPTOR](https://arxiv.org/abs/2401.18059) retrieves at different levels of a summary hierarchy.
- [GraphRAG](https://arxiv.org/abs/2404.16130) organizes relationships and community summaries to support questions across a corpus.
- [HippoRAG](https://arxiv.org/abs/2405.14831) uses associative graph-based retrieval.
- [A-MEM](https://arxiv.org/abs/2502.12110) explores linked notes that evolve as new experiences arrive.
- [Mem0](https://arxiv.org/abs/2504.19413) explores extracting, consolidating, and retrieving salient information.
- [Hindsight](https://arxiv.org/abs/2512.12818) differentiates facts, experiences, synthesized entities, and beliefs.

These are not interchangeable packages. Some are predominantly retrieval architectures, others are memory systems that decide what to store, and others organize information into representations that can be searched later. Their evaluation setups also differ.

### Why an LLM-maintained wiki?

An [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) is an appealing intermediate representation: linked Markdown pages derived from raw material, maintained incrementally. It is navigable by people and agents, easy to diff, and independent of the model provider. It may contain summaries of projects, decisions, objects, themes, and relationships.

The important word is *derived*. A wiki is not necessarily the source of truth. An unsupported statement in a page does not become reliable because it looks authoritative. Each consequential claim needs a traceable source.

Anthropic's November 2026 engineering report, [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), describes an experiment on approximately 350,000 files and 420 million tokens. On 25 questions about the corpus, it reported:

| Access method | Criteria met |
| --- | ---: |
| Search alone | 53% |
| Best wiki-only result | 48% |
| Wiki + search | 61% |

Combining the wiki with search also saved approximately 20,000 tokens per question in that experimental setting. The report describes cases where a wiki gave little benefit or grew excessively. This is a useful illustration of complementarity, not proof that every wiki beats every RAG system.

A wiki is most valuable when it has already organized relationships across documents. It is least valuable when it merely duplicates text that was easy to search in the first place.

## 4. A project is a changing state, not a collection of tags

Suppose the delivery date for an imaginary project was initially March 1 and is later changed to March 10. Searching for the date may return both messages. A semantic ranker has no inherent guarantee of choosing the currently valid deadline.

This is where data management meets agent memory.

[Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) suggests modeling changes as events and deriving a materialized projection of the current state. A memory system can apply this idea to decisions, constraints, obligations, preferences, and other evolving facts. Extracting a proposed event from a natural-language conversation is probabilistic; it is different from receiving an already validated event from an application.

[Bitemporal history](https://www.martinfowler.com/articles/bitemporal-history.html) addresses a related issue: distinguish when a fact was valid in the world from when the system learned about it. If a change happened February 7 but was reported February 10, those two dates answer different questions.

A simplified record could look like this:

```json
{
  "subject": "project-orion",
  "predicate": "delivery_deadline",
  "value": "2027-03-10",
  "valid_from": "2027-02-07",
  "recorded_at": "2027-02-10T12:00:00Z",
  "supersedes": "claim-023",
  "source_refs": ["meeting-2027-02-10#decision-4"],
  "status": "confirmed"
}
```

The previous claim still exists for historical questions. It simply should not be treated as current.

[Zep / Graphiti](https://arxiv.org/abs/2501.13956) studies temporally aware knowledge graphs, and the 2026 [StateMemBench paper](https://arxiv.org/abs/2608.19652) directly evaluates agents' ability to track evolving state, including supersession. The latter illustrates why ordinary recall tests do not fully capture the problem. It is a research preprint rather than a production guarantee.

Whenever a reliable source can answer an operational question directly, the agent should consider querying it live. A GitHub PR's current merge state should be read from GitHub; memory is particularly valuable for the rationale behind the PR and the history of decisions.

## 5. An architecture for a portable personal memory engine

Here is the architecture I would start with:

```text
Emails, chats, meetings, notes, project systems
                     |
              Ingestion pipeline
                     |
               Raw event store
                 /          \
       Retrieval index     Memory processor
       (lexical/dense)       |
                 |     Claims, state, LLM wiki
                 |           |
                 +-----+-----+
                       |
                 Context engine
                       |
                 Memory API / MCP
                       |
        Chat assistants, coding agents, custom harnesses
```

### The write path

Normalize messages and files into events with source identifiers, timestamps, scope, and provenance. Deduplicate exact copies, but do not collapse near-identical updates if their differences matter. Search related memory before proposing new facts; resolve identities; link evidence; update affected projections; record a diff. A dedicated processor can consolidate asynchronously.

Do not turn every message into permanent core memory. A private or unauthorized event should not be captured at all. An authorized but unimportant observation may stay in the raw corpus without promotion. An important decision may be promoted immediately.

### The read path

The context engine routes a request depending on what it asks:

| Query | First retrieval path |
| --- | --- |
| Where was an exact term mentioned? | Lexical and semantic source search |
| What did we decide and why? | Decision record, wiki, original evidence |
| What is the current project status? | Structured state plus live verification if needed |
| What were our plans last April? | Temporal lookup |
| What recurring patterns exist? | Consolidated representations plus multi-source evidence |
| How do I perform a recurring task? | Validated procedural notes and current environment |

A router need not be an elaborate machine-learning model at first. A few explicit paths plus search fallback are a good baseline. Expose a narrow API through MCP or another interface, returning scoped evidence, IDs, dates, and validity; the harness chooses or receives the appropriate information. Store the memory separately from the model itself.

### A file-based starting point

For human auditability, Markdown and PARA-inspired navigation are useful:

```text
memory/
  inbox/
  sources/
  wiki/
    projects/
    areas/
    resources/
    archive/
    insights/
  state/
  context/
  rules/
```

[PARA](https://fortelabs.com/blog/para/) is a method for organizing work, not a retrieval algorithm. A physical folder provides a navigation path; metadata and links allow cross-cutting retrieval. A relational store or graph database can be introduced later if actual failure cases justify it.

Git can version wiki representations and review changes, but raw personal data and secrets need stronger retention, deletion, and access controls than an ordinary repository history provides.

## 6. Dreaming versus just-in-time retrieval

If we receive hundreds of messages each day, should an LLM process all of them in the background?

There are two competing incentives. In [Sleep-time Compute](https://arxiv.org/abs/2504.13171), work is moved offline in anticipation of future questions. Anthropic describes a related approach called dreaming, in which memory representations can be corrected, expanded, or reorganized between sessions. This can amortize the cost of synthesizing recurring knowledge.

But anticipating future questions is inherently difficult. A consolidation policy might discard a detail that later matters. [Just-In-Time Agent Memory](https://arxiv.org/abs/2609.34385), a 2026 preprint, explores query-conditioned research over an organized history instead of relying only on query-agnostic memory construction.

I would combine both:

- Register authorized events and make them searchable.
- Promote obvious decisions and explicit user instructions eagerly.
- Consolidate frequently used, changing, or related knowledge periodically.
- Revisit originals when a question needs detail, evidence, or a fresh interpretation.
- Treat generated insights as claims to verify, not as privileged evidence.

A useful cost model is ingestion + indexing + maintenance + queries multiplied by per-query cost. Ahead-of-time synthesis may pay off when questions recur; expensive global rewrites may be wasted when facts quickly change. The 2026 [systems characterization of agent memory](https://arxiv.org/abs/2606.06448) and [agent-native memory system study](https://arxiv.org/abs/2606.24775) examine this lifecycle perspective.

## 7. Memory is also a security boundary

Long-term memory increases the impact of an incorrect or untrusted entry. A source message may contain a misleading instruction; that content must not become system policy. A generated summary may confidently invent a fact; a later consolidation pass must not treat repetition as independent corroboration.

An auditable design distinguishes explicit facts from inference, maintains provenance and time, and restricts retrieval to the permitted scope before the model receives the evidence. [W3C PROV-O](https://www.w3.org/TR/prov-o/) offers useful language for provenance even if the system starts with plain JSON or Markdown.

Retention and forgetting are part of memory engineering. Removing a source may require invalidating claims, reindexing, regenerating summaries, and clearing caches. Scope boundaries should prevent a personal query from revealing client or team information. Secrets do not belong in a general-purpose memory index.

The [OpenAI memory documentation](https://help.openai.com/en/articles/8590148-memory-in-chatgpt) and [Claude memory documentation](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) describe a combination of persistent memory, access to prior chats, and user controls. These published descriptions do not establish their exact database schemas or retrieval algorithms. A portable memory engine is attractive precisely because users can choose what to keep and how to audit it.

## 8. What would make a good research benchmark?

An information retrieval benchmark is necessary but not sufficient. Recall@k can tell me whether the correct meeting was found; it cannot tell me whether my assistant used the latest decision.

[LongMemEval](https://arxiv.org/abs/2410.10813) evaluates information extraction, cross-session reasoning, temporal reasoning, knowledge updates, and abstention. [LoCoMo](https://arxiv.org/abs/2402.17753) explores very long conversational memory. [LongMemEval-V2](https://arxiv.org/abs/2605.12493) and [MemoryArena](https://arxiv.org/abs/2602.16313) extend the focus toward agent experience and interdependent tasks.

[Harness the Memory](https://arxiv.org/abs/2608.15008) compares memory substrates across controlled regimes. Its approach reinforces the need to vary representation, task type, and operating conditions rather than assume an optimal substrate for all uses.

I would compare these systems under a common reader, time-based evidence split, and token budget:

| Baseline | Representation |
| --- | --- |
| A | Full context when feasible |
| B | Lexical search |
| C | Dense RAG |
| D | Hybrid RAG + reranking |
| E | Wiki only |
| F | Wiki + hybrid retrieval |
| G | Temporal claims / graph + source retrieval |
| H | Adaptive routing and JIT investigation |

Vary corpus size, proportion of noise, rate of factual change, context budget, number of queries, evidence dispersion, and model. Include questions where an answer is unknown, an outdated fact is highly similar, and a trivial early event becomes relevant months later. Keep evaluation split by time so future evidence cannot leak backward.

Measure at least:

- Retrieval coverage, answer accuracy, and citation correctness.
- Whether the current rather than superseded fact was used.
- Abstention on questions that cannot be answered.
- Memory write and update correctness.
- Cost and latency per ingestion, consolidation, and query.
- Data leakage across scopes and deletion propagation.

The hypothesis to falsify is not simply that adding a wiki improves retrieval. It is that **an intelligently maintained memory representation, combined with search of original evidence, increases context utility under realistic workloads and budgets.**

## 9. Starting small

My recommendation is to begin with a chronological corpus, source IDs, file-based knowledge, a simple search baseline, and a small evaluation set. Then add incremental consolidation, temporal claims, and richer retrieval only as evidence of failure demands them. Keep state and evidence inspectable. Make the memory interface model-independent from the beginning.

The deeper opportunity is to study how the knowledge itself can improve. Context retrieval optimizes the context selected from a corpus. Context learning optimizes the evolving representation of the corpus. Both matter.

What would make a personal AI truly useful after years of interaction is not that it remembers every sentence. It is that, when the right question is asked, it can find the relevant experience, understand its place in time, distinguish the evidence from its own conclusions, and let the user correct it.

## Reading path

If you want to explore this literature, start with the [agent memory survey](https://arxiv.org/abs/2512.13564) and [Anthropic's engineering report](https://www.anthropic.com/research/components-of-agent-memory), then read [MemGPT](https://arxiv.org/abs/2310.08560), [Generative Agents](https://arxiv.org/abs/2304.03442), [Zep](https://arxiv.org/abs/2501.13956), [Sleep-time Compute](https://arxiv.org/abs/2504.13171), and [LongMemEval](https://arxiv.org/abs/2410.10813). Contrast the wiki proposal with [Just-In-Time Agent Memory](https://arxiv.org/abs/2609.34385) and [StateMemBench](https://arxiv.org/abs/2608.19652).

*This is a narrative, literature-guided engineering proposal, not a systematic review or a report of my own benchmark results. Research links include preprints and vendor reports; reported findings are specific to their evaluation conditions. Literature cutoff: December 28, 2026.*
