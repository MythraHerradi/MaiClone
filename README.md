# MaiClone

MaiClone helps you build a personal chat clone from your Instagram archive.

The repository contains:
- a Python CLI to extract training examples and run LoRA fine-tuning;
- a lightweight frontend (`index.html`) to prepare parameters locally.

## Requirements

- Python 3.11+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## Installation

From `/home/runner/work/MaiClone/MaiClone`:

```bash
uv sync
```

If you want model training support, install training extras:

```bash
uv sync --extra train
```

## Instagram archive format

MaiClone expects your extracted Instagram archive to contain thread files under:

`messages/inbox/**/message_*.json`

Example:

```text
instagram_export/
└── messages/
    └── inbox/
        └── some_thread_id/
            └── message_1.json
```

## CLI usage

The project exposes a `maiclone` command with two subcommands:
- `prepare`: build JSONL training examples from your archive
- `train`: prepare data and run LoRA fine-tuning

### 1) Prepare training examples

```bash
maiclone prepare \
  --archive /absolute/path/to/instagram_export \
  --target-name "Your Instagram Name" \
  --output data/training.jsonl
```

What it does:
- reads all `message_*.json` files from your archive;
- extracts prompt/response pairs where `target-name` is the response author;
- writes JSONL rows with `prompt`, `response`, and `context`.

### 2) Train a LoRA adapter

```bash
maiclone train \
  --archive /absolute/path/to/instagram_export \
  --target-name "Your Instagram Name" \
  --base-model TinyLlama/TinyLlama-1.1B-Chat-v1.0 \
  --output-dir models/maiclone \
  --epochs 1 \
  --batch-size 1
```

Output:
- adapter files are saved in `models/maiclone/adapter` (or your selected output directory).

## Frontend usage

- Open `/home/runner/work/MaiClone/MaiClone/index.html` in your browser.
- `index.html`: configure prepare/train parameters locally.
- `index1.html`: send an error report in background via `/api/report`.

To enable automatic GitHub issue creation from `index1.html`, start `server.py` with:
- `GITHUB_TOKEN` (required): token with issue write access on the repository
- `GITHUB_OWNER` (optional, default `MythraHerradi`)
- `GITHUB_REPO` (optional, default `MaiClone`)

## État d'avancement & Évaluation

Le projet est en phase d'itération initiale. Il comprend actuellement :

- le chargement d'une archive Instagram déjà extraite, depuis `messages/inbox/**/message_*.json`, puis la préparation d'exemples au format JSONL ;
- un script d'entraînement LoRA dans `src/maiclone/train.py` ;
- un frontend statique (`index.html`, `index1.html`) utilisable sans serveur back-end. La première page prépare une configuration côté navigateur ; elle ne lance pas la préparation ni l'entraînement.

Le pipeline Python et le frontend sont donc distincts à ce stade. La préparation produit des paires à partir de messages consécutifs ; le dépôt ne fournit pas encore d'évaluation de la qualité des exemples ou du modèle entraîné.

### Limites et points d'attention

- **Confidentialité :** les conversations peuvent contenir des données personnelles. Le dépôt ne met pas en œuvre d'anonymisation ; les données et les fichiers générés doivent être protégés et partagés avec précaution.
- **Bruit des fils :** la préparation s'appuie sur des messages consécutifs et des règles simples de filtrage. Les fils peuvent contenir du bruit ou manquer de contexte, ce qui peut affecter les exemples d'entraînement.
- **Pas de back-end applicatif :** le frontend ne transmet pas l'archive et n'exécute pas la CLI. Les commandes `maiclone prepare` et `maiclone train` sont lancées séparément dans l'environnement Python.

### Trame de présentation orale (3 minutes)

- **Problème — 30 s :** présenter l'objectif, construire un clone conversationnel personnel à partir de son archive Instagram.
- **Archive et pipeline — 60 s :** expliquer l'entrée (`messages/inbox/**/message_*.json`), la préparation des paires en JSONL, puis l'entraînement LoRA.
- **État actuel et limites — 60 s :** décrire la CLI et les pages statiques, puis préciser l'absence de back-end, d'anonymisation et d'évaluation formelle.
- **Prochaines étapes — 30 s :** proposer d'améliorer le nettoyage et la vérification des exemples, d'évaluer les résultats du modèle et, si nécessaire, de définir une intégration applicative.

## Run tests

From `/home/runner/work/MaiClone/MaiClone`:

```bash
python -m unittest discover -s tests
```

## Project structure

```text
src/maiclone/cli.py         # CLI entrypoint (prepare/train)
src/maiclone/instagram.py   # Archive loading and example building
src/maiclone/train.py       # JSONL export and LoRA training logic
tests/test_instagram.py     # Core parsing/example tests
index.html                  # Main frontend page
index1.html                 # Local report page
v0/, v1/                    # Frontend assets
```

## Troubleshooting

- `Could not find Instagram inbox folder...`  
  Check that `--archive` points to the root of your extracted Instagram export.

- `No message_*.json files found...`  
  Confirm your export includes message threads and that files are not nested in an unexpected directory.

- `Training dependencies are missing...`  
  Install extras with `uv sync --extra train`.
