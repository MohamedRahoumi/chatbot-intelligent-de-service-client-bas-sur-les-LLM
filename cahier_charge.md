Développement et optimisation d’un chatbot intelligent de service client basé sur les LLM
Contexte du projet
Une entreprise spécialisée dans le commerce en ligne souhaite automatiser son service client afin de répondre aux demandes des utilisateurs concernant les commandes, les paiements, les remboursements, les livraisons et la gestion des comptes.

Vous êtes chargés de développer un chatbot intelligent basé sur les Large Language Models (LLM), capable de comprendre les demandes des utilisateurs et de générer des réponses pertinentes.

Le projet consiste à préparer un dataset conversationnel, comprendre les architectures Transformers et adapter un modèle pré-entraîné avec LoRA. Vous expérimenterez ensuite QLoRA pour optimiser la consommation mémoire, avant d'évaluer les résultats et d'utiliser vLLM pour optimiser l'inférence.

Source des données
Dataset : Bitext Customer Support LLM Chatbot Training Dataset

Lien : https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset

Le dataset contient environ 26 872 exemples de demandes et réponses liées au service client, répartis entre plusieurs catégories et intentions : commandes, paiements, remboursements, livraisons et gestion des comptes.

Modèle proposé : Qwen2.5-1.5B-Instruct.

Objectifs du projet
Développer un chatbot spécialisé dans le service client en adaptant un LLM pré-entraîné.

Le projet doit permettre de :

Préparer un dataset conversationnel avec les techniques de preprocessing NLP.
Comprendre les architectures Transformers et les mécanismes des LLM.
Réaliser un Fine-Tuning avec LoRA sur 10 epochs.
Expérimenter QLoRA et la quantification 4-bit.
Comparer les performances des modèles initial, LoRA et QLoRA.
Évaluer la qualité des réponses avec des métriques automatiques et humaines.
Optimiser l'inférence avec vLLM.
Développer une interface avec Streamlit et conteneuriser la solution avec Docker.
Travail à réaliser
Étape 1 — Exploration des données et preprocessing NLP
Charger et explorer le dataset avec Hugging Face Datasets.
Analyser les catégories, les intentions et les paires instruction/réponse.
Identifier les doublons, les valeurs manquantes et les incohérences.
Appliquer les techniques de normalisation et de nettoyage textuel.
Étudier la tokenisation classique et par sous-mots, ainsi que le tokenizer du LLM.
Préparer les conversations avec le Chat Template du modèle.
Créer les ensembles Train, Validation et Test (80/10/10).
Étape 2 — Transformers et préparation du LLM
Comprendre l'architecture Transformer et le mécanisme Self-Attention.
Étudier Query, Key, Value, Multi-Head Attention et Positional Encoding.
Comprendre les architectures Encoder-only, Decoder-only et Encoder-Decoder.
Découvrir les modèles BERT, GPT, T5 et Qwen.
Comprendre le pré-entraînement, l'Instruction Tuning et le Fine-Tuning.
Charger Qwen2.5-1.5B-Instruct avec Transformers et tester le modèle initial.
Étape 3 — Fine-Tuning avec LoRA
Comprendre le principe du PEFT et de LoRA.
Étudier Rank, Alpha, Dropout et les matrices d'adaptation.
Configurer les adaptateurs avec Hugging Face PEFT.
Utiliser TRL et SFTTrainer pour le Supervised Fine-Tuning.
Configurer les hyperparamètres et entraîner le modèle sur 10 epochs.
Suivre les Training Loss et Validation Loss.
Sauvegarder les adaptateurs et tester le modèle entraîné.
Étape 4 — Optimisation avec QLoRA et évaluation des modèles
Expérimentation QLoRA :

Comprendre la quantification et les précisions FP16, BF16 et INT4.
Étudier QLoRA, NF4 et Double Quantization.
Charger le modèle en 4-bit avec BitsAndBytes et appliquer LoRA.
Entraîner le modèle sur 10 epochs et analyser la consommation mémoire.
Évaluation comparative :

Comparer le modèle initial, LoRA et QLoRA.
Utiliser les métriques BLEU, ROUGE et BERTScore.
Analyser les Training Loss, Validation Loss et temps d'entraînement.
Réaliser une évaluation humaine : pertinence, exactitude, cohérence et qualité des réponses.
Identifier les hallucinations et justifier le choix du modèle final.
Étape 5 — Optimisation avec vLLM et développement de l'application
Utilisation de vLLM :

Comprendre PagedAttention, KV Cache et Continuous Batching.
Déployer le modèle final avec vLLM et configurer son API.
Comparer Transformers et vLLM selon le temps de réponse, TTFT, Throughput et consommation mémoire.