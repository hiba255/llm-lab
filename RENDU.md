## Étape 5 — Lab 7 : RAG

### Tâche 1 — Lecture du code (`app/main.py`)

- **Opération mathématique :** le produit scalaire entre le vecteur de la question et celui de chaque passage (`rechercher`, ligne 115). Les vecteurs étant normalisés (`normaliser`), ce produit scalaire est la similarité cosinus.
- **Où les passages sont ajoutés :** dans la route `/api/chat`, `consigne(sources)` ajoute les passages à la fin du prompt système (message de rôle `system`), placé avant la conversation.
- **Si aucun passage ne dépasse le seuil (0,45) :** la liste `sources` est vide, rien n'est ajouté ; le modèle répond avec le prompt système seul, à partir de ce qu'il sait déjà.
