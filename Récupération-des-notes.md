# Récupération de notes


Pour récupéré les notes il suffit d'appeler la méthode getNotes de l'objet Session créé au préalable. Cette méthode retourne un objet NoteList.
```python
notes = session.getNotes()

best = notes.getBests()[0]
worst = notes.getWorsts()[0]

print("La meilleur note est :", bests.note)
print("La pire note est :", worst.note()

for note in notes:
    print(note)
```