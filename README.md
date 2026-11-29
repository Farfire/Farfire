# Fabian Arfire

AI and computer science student at CentraleSupélec. I build applied machine-learning projects and care about reproducible experiments, careful evaluation, and usable systems.

## Selected projects · newest first

### AnomalyDINO
Early-stage deep learning course project to reproduce the [AnomalyDINO paper](https://openaccess.thecvf.com/content/WACV2025/html/Damm_AnomalyDINO_Boosting_Patch-Based_Few-Shot_Anomaly_Detection_with_DINOv2_WACV_2025_paper.html) on MVTec AD. The method detects and localizes industrial defects by comparing DINOv2 patch embeddings with embeddings from a few normal reference images.

### Beacon Arousal Detection
Built an offline classifier for brief sleep arousals in overnight polysomnography. The pipeline combines EEG band power, signal amplitude, sleep stages, and multiscale temporal context with histogram gradient boosting. Validation splits hold out entire nights.

**Python · scikit-learn · SciPy**

### Job Research Dashboard
Built a full-stack dashboard that discovers openings, verifies them against employer listings, ranks them, and tracks applications. A scheduled pipeline refreshes listings and removes duplicates.

**Next.js · TypeScript · PostgreSQL · Inngest**

### [HotpotQA Multi-Hop RAG](https://github.com/Farfire/hotpotqa-multihop-rag)
Built a two-hop retrieval pipeline that combines FAISS dense search and BM25 keyword search via reciprocal rank fusion, then reranks passages with a cross-encoder. Evidence-grounded query rewriting retrieved both supporting paragraphs in the top five for **94%** of 200 HotpotQA validation questions, versus **90%** for hybrid search, over 48,466 Wikipedia paragraphs. Index-time passage enrichment is a separate [research experiment](https://github.com/Farfire/hotpotqa-multihop-rag/pull/1).

**Python · PyTorch · E5 · FAISS · BM25**

### Transaction Foundation Models for Fraud Detection · Sia × CentraleSupélec
Pretrained a 6.15M-parameter causal transformer to predict the next transaction, then fine-tuned it end to end for card fraud detection. It reached **0.946 average precision** on a chronological holdout of **2.44 million synthetic [IBM TabFormer](https://github.com/IBM/TabFormer) transactions**. The research compared the transformer with XGBoost and CatBoost baselines.

**Python · PyTorch · XGBoost · CatBoost**

### [Mistral Documentation RAG](https://github.com/Farfire/mistral_doc_rag)
A local full-stack documentation assistant with a React/TypeScript client, FastAPI backend, vector retrieval, and Mistral function calling.

**Python · FastAPI · React · TypeScript · FAISS**

## Focus

Retrieval-augmented generation, model evaluation, temporal machine learning, and foundation models.
