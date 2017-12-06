# Structure en `if`

```python
age = input("Donne-moi ton age:")
age = int(age) # On effectue ici un `cast` !

if age < 7:
	print("Tu n'as pas l'âge de raison.")
elif age < 18:
	print("Tu es mineur.")
else:
	print("Tu es majeur.")
```
