# Chatbot intelligent de service client (LLM)

Projet de fine-tuning d'un LLM (Qwen2.5-1.5B-Instruct) pour le service client e-commerce,
basé sur le dataset *Bitext Customer Support LLM Chatbot Training Dataset*.

> Les étapes 1 et 2 du cahier des charges sont implémentées. Les étapes 3 à 5
> sont en cours d'ajout.

## Arborescence

```text
bot/
├── cahier_charge.md              # Cahier des charges du projet
├── README.md                     # Ce fichier
├── .gitignore                    # Fichiers à exclure de Git
├── .env.example                  # Variables d'environnement (exemple)
├── requirements.txt              # Dépendances Python
│
├── configs/                      # Configuration des expériences
│   ├── lora_config.yaml
│   ├── qlora_config.yaml
│   ├── training_config.yaml
│   └── vllm_config.yaml
│
├── data/                         # Données (jamais versionnées)
│   ├── raw/                      # Dataset brut téléchargé
│   ├── interim/                  # Données intermédiaires
│   ├── processed/                # Données nettoyées et découpées
│   │   ├── train/
│   │   ├── validation/
│   │   └── test/
│   └── README.md
│
├── notebooks/                    # Exploration et expérimentations
│   ├── 01_exploration_data.ipynb
│   ├── 02_preprocessing_nlp.ipynb
│   ├── 03_transformers_basics.ipynb
│   ├── 04_finetuning_lora.ipynb
│   ├── 05_qlora.ipynb
│   └── 06_evaluation.ipynb
│
├── src/                          # Code source réutilisable
│   ├── data/                     # Étape 1 : chargement, nettoyage, tokenisation, split
│   │   ├── load_dataset.py
│   │   ├── explore.py
│   │   ├── clean.py
│   │   ├── tokenize.py
│   │   └── split.py
│   ├── models/                   # Étape 2 : chargement du LLM, LoRA, QLoRA
│   │   ├── load_model.py
│   │   ├── lora.py
│   │   └── qlora.py
│   ├── training/                 # Étape 3 & 4 : entraînement LoRA / QLoRA
│   │   ├── train_lora.py
│   │   ├── train_qlora.py
│   │   └── callbacks.py
│   ├── evaluation/               # Étape 4 : métriques et comparaison
│   │   ├── metrics.py
│   │   ├── compare_models.py
│   │   └── human_eval.py
│   ├── inference/                # Étape 5 : Transformers / vLLM
│   │   ├── transformers_backend.py
│   │   ├── vllm_backend.py
│   │   └── chatbot.py
│   └── utils/                    # Utilitaires transverses
│       ├── config.py
│       ├── logging.py
│       └── seed.py
│
├── app/                          # Interface Streamlit
│   ├── streamlit_app.py
│   └── components/
│       ├── chat.py
│       └── sidebar.py
│
├── scripts/                      # Points d'entrée CLI
│   ├── download_dataset.ps1
│   ├── prepare_data.py
│   ├── train_lora.py
│   ├── train_qlora.py
│   ├── evaluate.py
│   ├── serve_vllm.py
│   └── run_app.py
│
├── docker/                       # Conteneurisation
│   ├── Dockerfile
│   ├── Dockerfile.vllm
│   ├── docker-compose.yml
│   └── .dockerignore
│
├── models/                       # Poids et adaptateurs (hors Git)
│   ├── base/                     # Modèle de base Qwen2.5-1.5B-Instruct
│   ├── lora_adapters/            # Adaptateurs LoRA
│   └── qlora_adapters/           # Adaptateurs QLoRA
│
├── outputs/                      # Artefacts d'entraînement et résultats
│   ├── logs/                     # Logs d'entraînement
│   ├── checkpoints/              # Checkpoints
│   └── results/
│       ├── metrics/              # BLEU, ROUGE, BERTScore
│       └── figures/              # Courbes de loss, comparaisons
│
├── tests/                        # Tests unitaires
│   ├── test_data.py
│   ├── test_model.py
│   ├── test_evaluation.py
│   └── test_api.py
│
└── docs/                         # Documentation
    ├── architecture.md
    ├── dataset.md
    ├── experiments.md
    └── evaluation.md
```

## Avancement

- [x] **Étape 1** — Exploration des données et preprocessing NLP
      (`notebooks/01_exploration_data.ipynb`, `notebooks/02_preprocessing_nlp.ipynb`)
- [x] **Étape 2** — Transformers et préparation du modèle de base
      (`notebooks/03_transformers_basics.ipynb`)
- [ ] **Étape 3** — Fine-tuning avec LoRA
- [ ] **Étape 4** — QLoRA (4-bit) et évaluation comparative
- [ ] **Étape 5** — vLLM, Streamlit et Docker

## Correspondance avec le cahier des charges

| Étape | Contenu | Emplacement |
|-------|---------|-------------|
| 1 | Exploration des données et preprocessing NLP | `data/`, `src/data/`, `notebooks/01-02` |
| 2 | Transformers et préparation du LLM | `src/models/`, `notebooks/03` |
| 3 | Fine-Tuning avec LoRA (10 epochs) | `src/training/`, `configs/lora_config.yaml`, `notebooks/04` |
| 4 | QLoRA (4-bit) et évaluation comparative | `src/models/qlora.py`, `src/evaluation/`, `notebooks/05-06` |
| 5 | vLLM, Streamlit et Docker | `src/inference/`, `app/`, `docker/`, `scripts/serve_vllm.py` |

## Conventions

- `data/`, `models/` et `outputs/` ne sont pas versionnés (voir `.gitignore`).
- Les notebooks servent à l'exploration ; le code réutilisable vit dans `src/`.
- Les scripts de `scripts/` appellent uniquement le code de `src/`.
