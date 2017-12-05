```python
class Personne:

	def __init__(self):
		self.nom = "Espieux"
		self.prenom = "Pierre"
		self.age = 18
```

- Une classe se définit à l'aide du mot clef `class` suivi du nom de la classe, sans oublier les `:`.
- `__init__()` est le constructeur de la classe. Il prend toujours en premier paramètre une variable appelée par convention `self`.
- On déclare dans le constructeur toutes les variables de la classe.

**Exemple :**

On crée un objet `pierre` de type `Personne`.

```python
pierre = Personne()
pierre.nom
pierre.prenom
pierre.age
```

---

Si on veut spécifier `pierre`, il faut ajouter des paramètres au constructeur :
 
```python
class Personne:

	def __init__(self, nom, prenom, age):
		self.nom = nom
		self.prenom = prenom
		self.age = age
```

**Exemple :**

```python
pierre = Personne("Espieux", "Pierre", 18)
pierre.nom
pierre.prenom
pierre.age
```

---

Pour définir des valeurs par défaut, il suffit de faire comme ci-dessous :

```python
class Personne:

	def __init__(self, nom, prenom, age = 18):
		self.nom = nom
		self.prenom = prenom
		self.age = age
```

**Exemple :**

```python
pierre = Personne("Espieux", "Pierre")
pierre.nom
pierre.prenom
pierre.age
```
