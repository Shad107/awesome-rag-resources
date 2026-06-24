# Awesome RAG Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources about Retrieval-Augmented Generation (RAG) — papers, tools, frameworks, tutorials, and benchmarks.

RAG combines the power of large language models with external knowledge retrieval, enabling more accurate, grounded, and verifiable AI responses.

## Contents

- [Papers](#papers)
- [Frameworks & Libraries](#frameworks--libraries)
- [Tools](#tools)
- [Tutorials & Guides](#tutorials--guides)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Production Examples](#production-examples)
- [Datasets](#datasets)

## Papers

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - The original RAG paper by Lewis et al. (2020)
- [REALM: Retrieval-Augmented Language Model Pre-Training](https://arxiv.org/abs/2002.08909) - Google's retrieval-augmented pre-training approach
- [Atlas: Few-shot Learning with Retrieval Augmented Language Models](https://arxiv.org/abs/2208.03299) - Meta's few-shot RAG model
- [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511) - Adaptive retrieval with self-reflection
- [RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval](https://arxiv.org/abs/2401.18059) - Hierarchical document summarization for RAG
- [Corrective RAG (CRAG)](https://arxiv.org/abs/2401.15884) - Self-corrective retrieval augmented generation
- [Active RAG](https://arxiv.org/abs/2402.13547) - Active learning approaches for RAG
- [Chain-of-Note: Enhancing Robustness in RAG](https://arxiv.org/abs/2311.09210) - Sequential note-taking for better retrieval
- [Lost in the Middle](https://arxiv.org/abs/2307.03172) - How LLMs use long contexts (critical for RAG design)
- [When Not to Trust Language Models: Investigating Effectiveness of Parametric and Non-Parametric Memories](https://arxiv.org/abs/2212.10511)

## Frameworks & Libraries

| Name | Description | Language |
|------|-------------|----------|
| [LangChain](https://github.com/langchain-ai/langchain) | Full RAG pipeline framework with 100+ integrations | Python/JS |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Data framework for LLM apps, strong RAG focus | Python |
| [Haystack](https://github.com/deepset-ai/haystack) | End-to-end NLP/RAG framework by deepset | Python |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Open-source RAG engine with deep document understanding | Python |
| [Verba](https://github.com/weaviate/Verba) | Golden RAGtriever — open-source RAG app by Weaviate | Python |
| [Canopy](https://github.com/pinecone-io/canopy) | RAG framework built on Pinecone | Python |
| [FastRAG](https://github.com/IntelLabs/fastRAG) | Research framework for efficient RAG by Intel | Python |
| [RAGAS](https://github.com/explodinggradients/ragas) | RAG evaluation framework | Python |
| [Embedchain](https://github.com/embedchain/embedchain) | Framework to create RAG bots over any dataset | Python |

## Tools

### Vector Databases
- [Pinecone](https://www.pinecone.io/) - Managed vector database
- [Weaviate](https://github.com/weaviate/weaviate) - Open-source vector database
- [Qdrant](https://github.com/qdrant/qdrant) - High-performance vector search engine
- [Chroma](https://github.com/chroma-core/chroma) - Open-source embedding database
- [Milvus](https://github.com/milvus-io/milvus) - Cloud-native vector database
- [pgvector](https://github.com/pgvector/pgvector) - Vector similarity search for Postgres

### Embedding Models
- [sentence-transformers](https://github.com/UKPLab/sentence-transformers) - State-of-the-art text embeddings
- [Nomic Embed](https://github.com/nomic-ai/nomic) - Open-source long-context embeddings
- [Jina Embeddings](https://jina.ai/embeddings/) - Multilingual embeddings API
- [Cohere Embed](https://cohere.com/embed) - Enterprise embedding models

### Chunking & Parsing
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Pre-processing for unstructured data
- [LlamaParse](https://github.com/run-llama/llama_parse) - Document parsing for LLM apps
- [Docling](https://github.com/DS4SD/docling) - IBM's document conversion library

## Tutorials & Guides

- [RAG from Scratch (LangChain)](https://github.com/langchain-ai/rag-from-scratch) - Complete video + code series
- [Building RAG Applications (LlamaIndex)](https://docs.llamaindex.ai/en/stable/understanding/rag/) - Official guide
- [Advanced RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) - Collection of advanced patterns
- [Pinecone RAG Guide](https://www.pinecone.io/learn/retrieval-augmented-generation/) - Comprehensive introduction
- [Anthropic RAG Cookbook](https://github.com/anthropics/anthropic-cookbook/tree/main/misc/retrieval_augmented_generation) - RAG with Claude
- [OpenAI RAG Best Practices](https://platform.openai.com/docs/guides/optimizing-llm-accuracy) - Official optimization guide
- [ContextForge RAG](https://github.com/codegraphtheory/context-forge-rag) - Installable Hermes Agent profile for production RAG architecture, evaluation planning, observability, and implementation-ready delivery specs

## Benchmarks & Evaluation

- [RAGAS](https://github.com/explodinggradients/ragas) - Faithfulness, relevance, and context metrics
- [ARES](https://github.com/stanford-futuredata/ARES) - Automated RAG evaluation system
- [RGB Benchmark](https://arxiv.org/abs/2309.01431) - Retrieval-augmented generation benchmark
- [RECALL Benchmark](https://arxiv.org/abs/2311.08147) - Benchmark for LLM robustness to external context
- [TruLens](https://github.com/truera/trulens) - Evaluation and tracking for LLM apps
- [DeepEval](https://github.com/confident-ai/deepeval) - Unit testing framework for LLMs

## Production Examples

- [CoreProse KB-Incidents](https://www.coreprose.com/kb-incidents) - Citation-first RAG pipeline with 13,000+ indexed passages and zero hallucination rate. Every AI response includes verifiable source references.
- [Perplexity AI](https://www.perplexity.ai/) - Search engine powered by RAG with inline citations
- [Glean](https://www.glean.com/) - Enterprise search with RAG
- [You.com](https://you.com/) - AI search with source attribution

## Datasets

- [MS MARCO](https://microsoft.github.io/msmarco/) - Large-scale reading comprehension & QA dataset
- [Natural Questions](https://ai.google.com/research/NaturalQuestions) - Real Google queries with Wikipedia answers
- [HotpotQA](https://hotpotqa.github.io/) - Multi-hop question answering dataset
- [SQuAD 2.0](https://rajpurkar.github.io/SQuAD-explorer/) - Reading comprehension benchmark
- [TriviaQA](https://nlp.cs.washington.edu/triviaqa/) - Large-scale QA with evidence documents

## Contributing

Contributions welcome! Please read the [contributing guidelines](CONTRIBUTING.md) first. Open a PR or issue to add resources.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under [MIT License](LICENSE).
