# Résumé - Cours Python Basics

## Informations générales

**Formation** : Python Basics  
**Fournisseur** : KodeKloud  
**Certification** : Approuvée par le Python Institute  
**Niveau** : Débutant (aucune expérience requise)  
**Pages** : 659 slides

## Contenu détaillé du cours

### 1. Introduction à Python

**Caractéristiques de Python**
- Langage de programmation facile et intuitif
- Gratuit et Open Source
- Peut être utilisé pour une grande variété de tâches

**Environnement de développement**
- Utilisation de l'interpréteur Python (python3)
- Console interactive (REPL)
- Exécution de scripts Python (`.py`)

---

### 2. Fonction Print() et bases

**La fonction `print()`**
- Fonction intégrée (built-in) utilisable sans import
- Affiche des valeurs dans la console
- Arguments multiples possibles
- Caractères spéciaux avec backslash `\` (ex: `\n` pour nouvelle ligne)

**Paramètres avancés**
- `sep` : définit le séparateur entre plusieurs arguments
- `end` : définit le caractère de fin (par défaut `\n`)

```python
print("Hello", "World", sep="-", end="!\n")
# Output: Hello-World!
```

---

### 3. Littéraux (Literals)

**Types de littéraux en Python**

1. **Entiers (Integers)**
   - Nombres décimaux : `200`, `-89`, `1_000_000`
   - Nombres octaux : `0o123`
   - Nombres hexadécimaux : `0x1F`

2. **Nombres à virgule flottante (Float)**
   - Représentation décimale : `3.14`, `-0.5`
   - Notation scientifique possible

3. **Chaînes de caractères (Strings)**
   - Entre guillemets simples ou doubles
   - Chaînes multi-lignes

4. **Booléens (Booleans)**
   - `True` et `False`

---

### 4. Variables et opérateurs

**Variables**
- Stockage de valeurs en mémoire
- Noms significatifs recommandés
- Typage dynamique

**Opérateurs arithmétiques**
- Addition (`+`), Soustraction (`-`)
- Multiplication (`*`), Division (`/`)
- Division entière (`//`), Modulo (`%`)
- Puissance (`**`)

**Opérateurs de comparaison**
- `==` (égal), `!=` (différent)
- `<`, `>`, `<=`, `>=`

---

### 5. Fonction Input() et conversion de types

**La fonction `input()`**
- Demande une saisie utilisateur depuis la console
- Accepte un paramètre optionnel pour afficher un message
- Retourne toujours une chaîne de caractères (string)
- Un programme sans `input()` est appelé "programme sourd"

**Type Casting (conversion de types)**
- `int()` : conversion en entier
- `float()` : conversion en nombre à virgule flottante
- `str()` : conversion en chaîne de caractères

```python
age = int(input("Quel âge avez-vous ? "))
print(age - 10)
```

---

### 6. Méthodes de chaînes (String Methods)

**Opérations sur les chaînes**
- Concaténation avec `+` : `"Hello" + " " + "World"`
- Répétition avec `*` : `"ha" * 3` → `"hahaha"`

**Méthodes courantes**
- Manipulation de texte
- Formatage de chaînes
- Recherche et remplacement

---

### 7. Opérateurs logiques et binaires

**Opérateurs logiques**
- `and` : ET logique
- `or` : OU logique
- `not` : NON logique
- Retournent des valeurs booléennes

**Opérateurs binaires (bitwise)**
- `&` : ET binaire
- `|` : OU binaire
- `^` : OU exclusif (XOR)
- `~` : NON binaire
- `<<` : décalage à gauche
- `>>` : décalage à droite

```python
print(15 & 22)  # 6
print(15 | 22)  # 31
```

---

### 8. Instructions conditionnelles

**Structure de base**
```python
if condition:
    # code si condition vraie
elif autre_condition:
    # code si autre_condition vraie
else:
    # code si aucune condition n'est vraie
```

**Caractéristiques**
- Indentation obligatoire (définit les blocs de code)
- Conditions multiples avec `elif`
- Clause `else` optionnelle

---

### 9. Boucles

**Boucle `for`**
- Itération sur des séquences (listes, chaînes, etc.)
- Syntaxe : `for element in sequence:`

```python
ages = [56, 72, 24, 46]
total = 0
for age in ages:
    total += age
```

**Boucle `while`**
- Exécution tant qu'une condition est vraie
- Attention aux boucles infinies

---

### 10. Listes (Lists)

**Création et manipulation**
- Collection ordonnée et modifiable d'éléments
- Indexation à partir de 0
- Index négatifs pour accéder depuis la fin

**Méthodes principales**
- `append()` : ajouter un élément
- `insert()` : insérer à un index spécifique
- `remove()` : supprimer un élément
- `pop()` : supprimer et retourner un élément
- `reverse()` : inverser l'ordre
- `sort()` : trier la liste

**Slicing (découpage)**
```python
letters = ["A", "B", "C", "D", "E"]
firstTwo = letters[0:2]    # ["A", "B"]
fromSecond = letters[1:]   # ["B", "C", "D", "E"]
upToThird = letters[:3]    # ["A", "B", "C"]
```

---

### 11. Fonctions

**Définition de fonctions**
```python
def input_number():
    return int(input("Entrez un nombre : "))
```

**Concepts clés**
- Mot-clé `def` pour définir une fonction
- Paramètres et arguments
- Instruction `return` pour retourner une valeur
- Réutilisabilité du code
- Modularité et organisation

---

### 12. Tuples

**Caractéristiques**
- Collection ordonnée et **immuable** (non modifiable)
- Création avec parenthèses : `tuple1 = (1, 2, 3)`
- Ou sans parenthèses : `tuple2 = 1, 2, 3`

**Opérations**
- Indexation similaire aux listes
- Slicing possible
- Itération avec boucle `for`
- **Impossible de modifier** les éléments après création

```python
tuple1 = (1, 2, 3)
for item in tuple1:
    print(item)
print(tuple1[0:1])  # (1,)
```

---

### 13. Dictionnaires (Dictionaries)

**Structure clé-valeur**
- Collection de paires clé-valeur
- Non ordonnée (avant Python 3.7)
- Clés uniques et immuables
- Valeurs de tout type

**Méthodes principales**
- `dictionary.keys()` : obtenir toutes les clés
- `dictionary.values()` : obtenir toutes les valeurs
- `dictionary.items()` : obtenir paires clé-valeur

```python
person = {
    "name": "John",
    "age": 30,
    "city": "Paris"
}
```