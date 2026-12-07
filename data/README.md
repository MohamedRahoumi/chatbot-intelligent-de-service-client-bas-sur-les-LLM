# Données

Ce dossier contient les données du projet. Il n'est pas versionné (voir `.gitignore`).

- `raw/` : dataset brut téléchargé depuis Hugging Face
  (*Bitext Customer Support LLM Chatbot Training Dataset*).
- `interim/` : données intermédiaires après nettoyage partiel.
- `processed/` : données finales prêtes pour l'entraînement.
  - `train/` : 80 %
  - `validation/` : 10 %
  - `test/` : 10 %
