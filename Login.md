# Login

La requête est envoyée directement à l'api lors de la création d'un objet Session, aucune méthode ne doit être appelé pour se connecter.
```python
USERNAME = "Your username"
PASSWORD = "Your password"

from ecoledirecte import Session

session = Session(USERNAME, PASSWORD)
```