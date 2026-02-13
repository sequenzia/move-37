---
title: Parametric memory vs Non-parametric memory
---
# Parametric memory vs Non-parametric memory
### Definitions

- **Parametric memory**: Knowledge encoded in the model weights from pretraining or fine-tuning. Changing it requires training or targeted weight editing.
    
- **Non-parametric memory**: Knowledge the system fetches at inference from outside the weights. Examples include RAG corpora, databases, tools, user profiles, and chat summaries.
    

### Key differences

- **Location**: Parameters vs external stores.
    
- **Update path**: Retrain or edit weights vs edit documents, refresh indexes, change prompts.
    
- **Capacity**: Fixed by model size vs elastic and scalable.
    
- **Freshness**: Can become stale after training vs can track live sources.
    
- **Auditability**: Opaque and hard to cite vs explicit sources and citations.
    
- **Latency and cost**: Fast generation only vs retrieval and longer contexts add overhead.
    

### Typical uses

- **Parametric**: Skills, style, stable domain patterns, tool-use etiquette.
    
- **Non-parametric**: Long-tail facts, volatile data, private corpora, personal or session history.
    
### How they differ in practice

| Dimension        | Parametric memory                                  | Non-parametric memory                                            |
| ---------------- | -------------------------------------------------- | ---------------------------------------------------------------- |
| Where it lives   | Model weights                                      | External store: vector DB, search index, SQL, files, KV cache    |
| Update speed     | Slow: retrain, fine-tune, or edit weights          | Fast: edit docs, refresh index, change prompt context            |
| Capacity         | Fixed by model size                                | Elastic: scale storage independently                             |
| Freshness        | Risk of staleness after training                   | Naturally up-to-date if the source is                            |
| Latency          | No retrieval overhead                              | Retrieval, reranking, and longer prompts add latency             |
| Controllability  | Hard to target a single fact; risk of interference | Precise and auditable; you can cite sources                      |
| Hallucination    | More likely if the fact was never learned          | Reduced when retrieval is relevant and grounded                  |
| Privacy & safety | Sensitive data becomes baked into weights          | Keep secrets outside the model; restrict by policy at query time |
| Cost profile     | Training compute and deployment scale              | Retrieval infra and context costs at inference                   |
### Practical rule

Teach stable procedures to the weights. Keep changing facts and user-specific details in external memory retrieved into the context at run time.