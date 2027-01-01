![Awesome AI Model & Artifact Registry Banner](assets/banner.svg)

# Awesome AI Model & Artifact Registry

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Curated MLOps Model Registry, OCI Distribution & Artifact Versioning Ecosystem

**A Comprehensive Directory of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI Model Registries, LLM Weight Versioning, OCI Model Packaging, Lineage Tracking & MLOps Governance*  
**Last updated: January 2027**

This repository tracks leading **SaaS AI model registries** and **open-source model/artifact registry projects** for machine learning and generative AI teams. These platforms centralize model storage, semantic versioning, dataset-to-model lineage, lifecycle stage transitions (`Staging` / `Production`), cryptographic signing, and high-speed OCI distribution for ML models, LLM weights, datasets, and MCP/agent artifacts.

**Category leaders** include Azure ML, Vertex AI, AWS SageMaker, Databricks Unity Catalog, Hugging Face Hub, JFrog AI Asset Registries, Weights & Biases, Comet ML, and ClearML.

**Open-source & self-hosted focus**: Compare every major active project for self-hosted model registries, OCI-compliant model packaging (ModelKits, ORAS, Harbor), Git-like large artifact versioning (DVC, lakeFS, Git LFS), and Kubernetes-native MLOps registries.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global MLOps and AI model/artifact registry market is estimated at **$2.5B–$4.0B+** (projected to exceed **$15B+ by 2030** as enterprise GenAI and agentic workloads scale). The sector is **moderately fragmented**: hyperscalers (AWS, Google Cloud, Azure) and data platforms (Databricks) bundle registries into cloud ecosystems, while specialized platforms (Hugging Face, JFrog, Weights & Biases) compete on open-weight distribution, security governance, and experiment-to-production lineage.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Machine Learning Model Registry](https://azure.microsoft.com/en-us/products/machine-learning)** | Cloud-native enterprise registry supporting cross-workspace model sharing, MLflow integration, responsible AI scorecards, and managed online/batch endpoints. | $0.018/GB/mo (Azure Blob; workspace free) | $200 in free Azure credits for 30 days + 12 months select free services | ~$3.1T market cap |
| **[Google Cloud Vertex AI Model Registry](https://cloud.google.com/vertex-ai)** | Central repository for managing the lifecycle of ML and custom foundation models on GCP with version control, alias tagging, and direct endpoint deployment. | $0.020/GB/mo (GCS storage; registry APIs free) | $300 in free Google Cloud credits for 90 days for new accounts | ~$2.3T market cap |
| **[AWS SageMaker Model Registry](https://aws.amazon.com/sagemaker/)** | Managed cloud model catalog enabling teams to version models, track training metadata, manage approval statuses, and automate CI/CD deployment pipelines on AWS. | $0.023/GB/mo (S3 storage; registry APIs free) | 2-month AWS Free Tier (250 hrs/mo `ml.t3.medium`, 50 hrs/mo training) | ~$2.2T market cap |
| **[Databricks Unity Catalog](https://databricks.com)** | Unified governance solution for data and AI providing cross-workspace model registration, fine-grained RBAC, lineage tracking, and alias-based model deployment. | $0.07/DBU (Premium workspace compute) | 14-day free trial with up to $400 in cloud compute credits | ~$62B valuation ($2.4B+ ARR) |
| **[Hugging Face Hub](https://huggingface.co)** | Leading collaborative AI platform and model/dataset registry hosting hundreds of thousands of open-weight models, SafeTensors repositories, model cards, and inference endpoints. | $9/mo (PRO) / $20/user/mo (Teams) | 100 GB private storage, 1,000 API reqs/5 min, ~3.5–5 min/day ZeroGPU | ~$4.5B valuation |
| **[JFrog AI Asset Registries (Artifactory)](https://jfrog.com)** | Enterprise binary and AI asset registry offering Hugging Face-compatible model repositories, security scanning, curation policies, and unified software/ML artifact governance. | $150/mo (Cloud Pro, 25 GB included) | Short-term free trial (no permanent free cloud tier) | ~$4.0B market cap ($400M+ ARR) |
| **[Weights & Biases Registry](https://wandb.ai)** | Centralized enterprise model and artifact registry connecting experiment runs, dataset lineage, evaluation benchmarks, and automated webhook promotion workflows. | $50/user/mo (Team) | 1 user seat, 5 GB cloud storage/mo, 1 GB Weave ingestion/mo (non-commercial) | ~$1.25B valuation |
| **[Comet ML](https://comet.com)** | Enterprise MLOps and LLMOps platform featuring a central model registry with version lineage, experiment comparison, production monitoring, and automated stage transitions. | $49/user/mo (Pro) | 1 user, 100 GB data storage (fair usage); Opik: 10 users, 25k spans/mo | ~$250M est. valuation |
| **[ClearML Enterprise](https://clear.ml)** | End-to-end MLOps suite combining experiment orchestration, data versioning, and a searchable model repository for hybrid and on-premises AI infrastructure. | $15/user/mo (Pro) | Up to 3 users, 100 GB artifact storage, 1M API calls/mo (no CC required) | ~$50M est. valuation |



## 🛠️ Open-Source GitHub Projects

- **[Ollama Registry / Library](https://github.com/ollama/ollama)** [![GitHub stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Open-source local LLM runtime and OCI-inspired model distribution framework enabling reproducible Modelfile packaging, pulling, and self-hosted registry serving.

- **[MinIO](https://github.com/minio/minio)** [![GitHub stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, self-hosted S3-compatible object storage widely used to back MLflow, DVC, and Kubeflow model artifact stores.

- **[MLflow Model Registry](https://github.com/mlflow/mlflow)** [![GitHub stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Industry-standard open-source MLOps platform providing a centralized model store, APIs, and UI for model versioning, alias management, lineage tracking, and GenAI prompt/agent registries.

- **[Harbor](https://github.com/goharbor/harbor)** [![GitHub stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source OCI registry supporting AI/ML model artifacts, Cosign cryptographic signing, Trivy vulnerability scanning, and multi-site replication.

- **[DVC (Data Version Control)](https://github.com/iterative/dvc)** [![GitHub stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Git-native open-source versioning system for large ML models, datasets, and pipelines backed by S3, GCS, Azure Blob, or local storage with reproducible experiments.

- **[Git LFS (Large File Storage)](https://github.com/git-lfs/git-lfs)** [![GitHub stars](https://img.shields.io/github/stars/git-lfs/git-lfs?style=social&color=white)](https://github.com/git-lfs/git-lfs/stargazers)  
  Open-source Git extension for versioning large binary model weights and checkpoints directly inside Git repositories.

- **[BentoML](https://github.com/bentoml/BentoML)** [![GitHub stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Open-source framework for packaging models and dependencies into standardized, versioned Bento artifacts ready for production inference.

- **[ClearML (Open-Source)](https://github.com/allegroai/clearml)** [![GitHub stars](https://img.shields.io/github/stars/allegroai/clearml?style=social&color=white)](https://github.com/allegroai/clearml/stargazers)  
  Self-hosted open-source MLOps platform offering automatic model tracking, artifact storage, dataset versioning, and remote execution agents.

- **[Aim](https://github.com/aimhubio/aim)** [![GitHub stars](https://img.shields.io/github/stars/aimhubio/aim?style=social&color=white)](https://github.com/aimhubio/aim/stargazers)  
  Fast, open-source AI metadata and artifact explorer engineered to track, compare, and query thousands of training runs, checkpoints, and system metrics.

- **[Pachyderm](https://github.com/pachyderm/pachyderm)** [![GitHub stars](https://img.shields.io/github/stars/pachyderm/pachyderm?style=social&color=white)](https://github.com/pachyderm/pachyderm/stargazers)  
  Open-source data-centric pipeline and artifact versioning platform providing immutable data lineage from raw ingestion through trained model output.

- **[ZenML](https://github.com/zenml-io/zenml)** [![GitHub stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers)  
  Extensible open-source MLOps and LLMOps framework featuring built-in artifact stores, lineage tracking, and native integrations with MLflow, AWS, GCP, and Hugging Face registries.

- **[lakeFS](https://github.com/treeverse/lakefs)** [![GitHub stars](https://img.shields.io/github/stars/treeverse/lakefs?style=social&color=white)](https://github.com/treeverse/lakefs/stargazers)  
  Open-source Git-like version control layer over object storage enabling atomic branching, committing, tagging, and rollback for massive training datasets and model checkpoints.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open-source, multi-modal catalog for data and AI assets (tables, volumes, functions, and ML models) under the Linux Foundation.

- **[Hugging Face huggingface_hub](https://github.com/huggingface/huggingface_hub)** [![GitHub stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social&color=white)](https://github.com/huggingface/huggingface_hub/stargazers)  
  Official open-source Python client and CLI for programmatic model downloading, uploading, commit-level versioning, and cache management.

- **[Zot Registry](https://github.com/project-zot/zot)** [![GitHub stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Lightweight, vendor-neutral OCI-native registry ideal for storing ModelKits and LLM weights.

- **[ORAS (OCI Registry As Storage)](https://github.com/oras-project/oras)** [![GitHub stars](https://img.shields.io/github/stars/oras-project/oras?style=social&color=white)](https://github.com/oras-project/oras/stargazers)  
  CNCF open-source CLI and SDKs for pushing, pulling, and managing arbitrary AI model weights and non-container artifacts inside standard OCI registries.

- **[ModelDB (Verta)](https://github.com/VertaAI/modeldb)** [![GitHub stars](https://img.shields.io/github/stars/VertaAI/modeldb?style=social&color=white)](https://github.com/VertaAI/modeldb/stargazers)  
  Open-source machine learning model versioning, metadata, and experiment management system built to log and query model artifacts across training frameworks.

- **[KitOps (ModelKits)](https://github.com/kitops-ml/kitops)** [![GitHub stars](https://img.shields.io/github/stars/kitops-ml/kitops?style=social&color=white)](https://github.com/kitops-ml/kitops/stargazers)  
  Open-source OCI-compliant packaging and versioning standard (ModelKits) that bundles model weights, datasets, code, and configurations into tamper-evident artifacts stored in any container registry.

- **[Sigstore Model Transparency](https://github.com/sigstore/model-transparency)** [![GitHub stars](https://img.shields.io/github/stars/sigstore/model-transparency?style=social&color=white)](https://github.com/sigstore/model-transparency/stargazers)  
  Open-source cryptographic signing and provenance verification tooling for stored AI/ML model artifacts.

- **[CNCF ModelPack](https://github.com/modelpack/model-spec)** [![GitHub stars](https://img.shields.io/github/stars/modelpack/model-spec?style=social&color=white)](https://github.com/modelpack/model-spec/stargazers)  
  Open-source OCI artifact specification and tooling developed under Cloud Native AI to standardize packaging, distribution, and layer deduplication of large LLM weights.

- **[Kubeflow Model Registry](https://github.com/kubeflow/model-registry)** [![GitHub stars](https://img.shields.io/github/stars/kubeflow/model-registry?style=social&color=white)](https://github.com/kubeflow/model-registry/stargazers)  
  Kubernetes-native open-source metadata and artifact registry designed to bridge model experimentation and production serving across KServe, Triton, and Kubeflow Pipelines.



**Frameworks for building custom systems**: Combine **MLflow Model Registry** or **Kubeflow Model Registry** (metadata & lifecycle) with **KitOps + Harbor** (OCI packaging, signing & scanning), **DVC** (Git-linked dataset/weight versioning), and **MinIO** (high-speed S3 storage) for a complete self-hosted AI model & artifact registry.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Model-Artifact-Registry&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Model-Artifact-Registry&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated directory of AI model and artifact registries! If you found this resource helpful, please **star**, **fork**, and **share** the repository with your team and community.

☕ **[Sponsor / Buy me a coffee on GitHub](https://github.com/sponsors/ishandutta2007)**

- Model registries should enforce strict access controls, cryptographic signature verification, and static serialization scanning (such as SafeTensors policies) before promoting artifacts to production.

- Self-hosted open-source solutions require proper storage redundancy, backup policies, and network security.



---



**Made for MLOps engineers, AI platform architects, data scientists, and open-source builders.**  

Let's make AI model management more reproducible, governed, and open.
