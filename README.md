# Fabian Arfire

AI and computer science student at CentraleSupélec. I build applied machine-learning projects and care about reproducible experiments, careful evaluation, and usable systems.

## Selected projects · newest first

### [AnomalyDINO](https://github.com/Farfire/anomalydino) · Private repository
Reproducing few-shot industrial anomaly detection with AnomalyDINO: compare DINOv2 patch embeddings from a test image with a small bank of normal reference images to detect defects and pinpoint them in a spatial anomaly map across MVTec AD’s 15 object and texture categories. The project aims to reproduce the published baseline, then evaluate DINOv3 and WinCLIP comparisons and robustness to lighting changes. **Course project in progress.**

### [Beacon Arousal Detection](https://github.com/Farfire/beacon-arousal-detection) · Private repository
Built an offline classifier for brief sleep arousals in overnight polysomnography. It combines EEG band power, signal amplitude, sleep stages, and multiscale temporal context with histogram gradient boosting; validation holds out entire nights to test generalization across recordings.

**Python · scikit-learn · SciPy**

### [Job Research Dashboard](https://github.com/Farfire/job-research-dashboard) · Private repository
Built a full-stack dashboard that discovers openings, verifies them against employer listings, ranks them, and tracks applications. A scheduled pipeline refreshes listings and removes duplicates.

**Next.js · TypeScript · PostgreSQL · Inngest**

### [HotpotQA Multi-Hop RAG](https://github.com/Farfire/hotpotqa-multihop-rag)
Built a two-hop retrieval pipeline that combines FAISS dense search and BM25 keyword search via reciprocal rank fusion, then reranks passages with a cross-encoder. Evidence-grounded query rewriting retrieved both supporting paragraphs in the top five for **94%** of 200 HotpotQA validation questions, versus **90%** for hybrid search, over 48,466 Wikipedia paragraphs. Index-time passage enrichment is a separate [research experiment](https://github.com/Farfire/hotpotqa-multihop-rag/pull/1).

**Python · PyTorch · E5 · FAISS · BM25**

### [Transaction Foundation Models for Fraud Detection · Sia × CentraleSupélec](https://github.com/Farfire/transaction-foundation-models)
Pretrained a 6.15M-parameter causal transformer to predict the next transaction, then fine-tuned it end to end for card fraud detection. Across three seeds, it reached **0.948 ± 0.002 average precision** on a chronological holdout of **2.44 million synthetic [IBM TabFormer](https://github.com/IBM/TabFormer) transactions**. The research compared transformer models with XGBoost and CatBoost baselines.

**Python · PyTorch · XGBoost · CatBoost**

### [Mistral Documentation RAG](https://github.com/Farfire/mistral_doc_rag)
A local full-stack documentation assistant with a React/TypeScript client, FastAPI backend, vector retrieval, and Mistral function calling.

**Python · FastAPI · React · TypeScript · FAISS**

## Focus

Retrieval-augmented generation, model evaluation, temporal machine learning, and foundation models.
