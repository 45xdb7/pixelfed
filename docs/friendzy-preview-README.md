# Friendzy preview (UI)

Tu peux essayer un aperçu visuel immédiatement avec une page statique.

## 0) Si tu n’as pas le dossier du projet

Tu dois d’abord récupérer le code sur ton ordinateur.

### Option A — Avec Git (recommandé)
```bash
git clone <URL_DU_REPO>
cd pixelfed
```

### Option B — Sans Git
1. Télécharge le projet en `.zip` depuis l’interface du dépôt.
2. Décompresse l’archive.
3. Ouvre un terminal dans le dossier décompressé `pixelfed`.

## 1) Lancer en local

### macOS / Linux
```bash
cd /chemin/vers/pixelfed
python3 -m http.server 8787
```

### Windows PowerShell
```powershell
cd "C:\chemin\vers\pixelfed"
py -m http.server 8787
```

> Si `py` ne fonctionne pas, installe Python depuis python.org en cochant “Add Python to PATH”.

## 2) Ouvrir la preview
- `http://localhost:8787/docs/friendzy-preview.html`

## Ce que contient cette preview
- Carte de swipe (Like / Skip / Super)
- Apparition d’un “match toast”
- Liste de matchs mock
- Fenêtre de chat mock style moderne

> Note: c’est une démo UI (front statique), pas encore l’application complète connectée au backend.
