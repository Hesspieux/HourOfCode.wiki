# Boucle `for`

```python
ma_liste = ["Pierre", "Paul", "Jacques"]
for prenom in ma_liste:
	print(prenom)
```

# Boucle `while`

```python
continuer = True

while continuer:
	age = input("Ton age:")
	age = int(age)
	continuer = age >= 18
```