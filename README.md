# Fabian Arfire

Final-year AI and Computer Science engineering student at CentraleSupélec (4.0 GPA). I work on foundation models, multimodal ML, RAG, and full-stack AI systems, with a focus on reproducible experiments and rigorous evaluation.

## Selected projects

### [Transaction Foundation Models for Fraud Detection](https://github.com/Farfire/transaction-foundation-models)
Pretrained a 6.15M-parameter causal transformer on **24.4 million synthetic [IBM TabFormer](https://github.com/IBM/TabFormer) transactions** via next-event prediction, then fine-tuned it end to end for card fraud detection. Reached **0.948 ± 0.002 average precision** across 3 seeds on a chronological holdout of 2.44M transactions, outperforming GRU (0.889), engineered-feature CatBoost (0.860), and raw XGBoost (0.210).

**Python · PyTorch · XGBoost · CatBoost**

### [AnomalyDINO](https://github.com/Farfire/anomalydino)
Reproducing and extending AnomalyDINO for few-shot industrial defect detection and localization across MVTec AD's 15 object and texture categories. Compares DINOv2 patch embeddings against a small normal reference bank via FAISS, and extends the benchmark in PyTorch to DINOv3, WinCLIP+ fusion, SAM mask refinement, and 0/1/4/16-shot studies. **Course project in progress.**

**Python · PyTorch · DINOv2 · FAISS · OpenCLIP · SAM**

### [Beacon Arousal Detection](https://github.com/Farfire/beacon-arousal-detection)
Sleep arousal detection for the Kaggle Beacon Biosignals Challenge: classifies every second of 12-channel, 250 Hz overnight polysomnography under strict leave-one-night-out validation. Benchmarks gradient boosting on spectral, wavelet, and multiscale temporal features alongside temporal queues, U-Net, TCN ensembles, and DINOv2 spectrogram LoRA adapters, reaching **0.7595 public Kaggle F1** (**0.7987** local dev F1).

**Python · PyTorch · scikit-learn · SciPy · DINOv2**

### [HotpotQA Multi-Hop RAG](https://github.com/Farfire/hotpotqa-multihop-rag)
Two-hop hybrid RAG pipeline over 48,466 Wikipedia paragraphs combining E5 dense search (FAISS), BM25, reciprocal rank fusion, and a fine-tuned MiniLM cross-encoder reranker. Evidence-grounded query rewriting retrieved both supporting paragraphs in the top 5 for **94%** of 200 HotpotQA validation questions (vs. **90%** for hybrid search), with contextual retrieval ablated in a separate [research experiment](https://github.com/Farfire/hotpotqa-multihop-rag/pull/1).

**Python · PyTorch · E5 · FAISS · BM25**

### [Mistral Documentation RAG](https://github.com/Farfire/mistral_doc_rag)
Local full-stack RAG assistant over scraped Mistral AI documentation, using Mistral function calling to route queries to FAISS semantic retrieval for grounded answers.

**Python · FastAPI · React · TypeScript · FAISS · Docker**

### [Job Research Dashboard](https://github.com/Farfire/job-research-dashboard) · Private repository
Private full-stack dashboard for AI internship search and networking. Daily pipelines pull openings from 110 employer boards (Greenhouse, Lever, Ashby) and web search, verify listings against official pages, deduplicate reposts, and use a Claude triage and enrichment pipeline to score CV fit, find verified contacts, and publish daily editions.

**Next.js · TypeScript · PostgreSQL · Claude API · Inngest**

### [WhatsApp Housing Watcher](https://github.com/Farfire/nyc-housing-watcher)
Always-on Node.js service deployed on Fly.io that monitors multiple WhatsApp groups via a linked-device client, filters incoming text messages with Gemini Flash-Lite, deduplicates cross-posts, and sends verified Slack alerts. Built with SQLite watermarks, outage catch-up, and daily API spend circuit breakers.

**Node.js · SQLite · Gemini API · Slack API · Docker · Fly.io**

## Focus

Foundation models, multimodal machine learning, retrieval-augmented generation, temporal modeling, and rigorous evaluation.
