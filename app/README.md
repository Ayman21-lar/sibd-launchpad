# Application Streamlit

## Lancer en local

```bash
cd app
pip install -r requirements.txt
cp .streamlit/secrets.toml.exemple .streamlit/secrets.toml   # puis compléter (ce fichier n'est jamais commité)
streamlit run app.py   # adapter au nom de votre fichier principal
```

## Déployer sur Streamlit Community Cloud

Créer l'application à partir de ce dépôt, puis coller le contenu de `secrets.toml` dans Settings > Secrets.
