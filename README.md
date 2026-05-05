# PDF Tool — local instance

Application web locale de traitement de fichiers PDF et PNG.  
Aucune donnée ne transite par internet. Tout tourne sur `localhost:8000`.

## Fonctionnalités

- **01 — PNG → PDF** : assembler un ou plusieurs fichiers image en un seul PDF
- **02 — Merge PDF** : fusionner plusieurs PDFs en un seul fichier
- **03 — Split PDF** : découper un PDF en parties définies par des plages de pages

## Lancement

```bash
# 1. Créer un environnement virtuel
python -m venv .venv

# 2. L'activer
source .venv/bin/activate        # Linux / macOS
.venv\Scripts\activate           # Windows

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Démarrer le serveur
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Puis ouvrir : **http://localhost:8000**

## Structure

```
pdf_tool/
├── main.py          # Backend FastAPI
├── index.html       # Frontend complet (servi par FastAPI)
├── requirements.txt # Dépendances Python
└── README.md        # Ce fichier
```

## Dépendances Python

| Package           | Usage                          |
|-------------------|--------------------------------|
| fastapi           | Framework web / API            |
| uvicorn[standard] | Serveur ASGI                   |
| pypdf             | Lecture/écriture de PDFs       |
| Pillow            | Traitement d'images PNG/JPEG   |
| python-multipart  | Upload de fichiers multipart   |
