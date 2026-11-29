# Séance 6 — Exercices

**Thème :** Chaînes de caractères  
**Support :** *pseudocode* (`LENGTH`, indices, parcours, concaténation) + *trace table* (texte FR, *pseudocode* et *flowcharts* EN)

Dans les *flowcharts* : pas de littéraux numériques ni de chaînes concrètes (les valeurs apparaissent **uniquement** dans la *trace table*).

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

## 6.A : Compter les voyelles

Chaîne `word` (minuscules). Compter combien de caractères sont une **voyelle** parmi `a`, `e`, `i`, `o`, `u` (pas `y`). Afficher ce compte.

**Données de trace :** `word = "education"`.

1. Compléter une *trace table* (colonnes `i`, `word[i]`, voyelle ?, `count`).
2. Écrire le *pseudocode* (`LENGTH` + `FOR` + tests).
3. (Optionnel) Esquisse du *flowchart* (sans coller les littéraux de la trace).

<details class="corrige">
<summary>Corrigé</summary>

Voyelles dans `"education"` : `e`, `u`, `a`, `i`, `o` → **OUTPUT 5**.

| `i` | `word[i]` | voyelle ? | `count` |
| ---: | :---: | --- | ---: |
| (init) | | | 0 |
| 0 | e | Yes | 1 |
| 1 | d | No | 1 |
| 2 | u | Yes | 2 |
| 3 | c | No | 2 |
| 4 | a | Yes | 3 |
| 5 | t | No | 3 |
| 6 | i | Yes | 4 |
| 7 | o | Yes | 5 |
| 8 | n | No | 5 |

```text
n = LENGTH(word)
count = 0
FOR i = 0 TO n - 1 DO
  ch = word[i]
  IF ch = "a" OR ch = "e" OR ch = "i" OR ch = "o" OR ch = "u" THEN
    count = count + 1
  END IF
END FOR
OUTPUT count
```

```mermaid
flowchart TB
  A([START]) --> B["n = LENGTH(word)"]
  B --> C["count = 0"]
  C --> D["i = 0"]
  D --> E{i < n}
  E -->|Yes| F["ch = word[i]"]
  F --> G{ch is vowel}
  G -->|Yes| H["count = count + 1"]
  G -->|No| I["i = i + 1"]
  H --> I
  I --> E
  E -->|No| J[/OUTPUT count/]
  J --> K([END])
```

</details>

---

## 6.B : Inverser une chaîne

Chaîne `text`. Construire une nouvelle chaîne `rev` qui contient les caractères de `text` **dans l'ordre inverse**. Afficher `rev`.

**Données de trace :** `text = "method"`.

1. Quelle est la valeur finale de `rev` ?
2. Écrire le *pseudocode* (boucle qui part de la fin, ou boucle croissante avec `text[n - 1 - i]`).
3. *Edge :* que se passe-t-il si `text = ""` ?

<details class="corrige">
<summary>Corrigé</summary>

**OUTPUT `dohtem`**.

```text
n = LENGTH(text)
rev = ""
FOR i = n - 1 TO 0 STEP -1 DO
  rev = rev + text[i]
END FOR
OUTPUT rev
```

Variante (indices croissants) :

```text
n = LENGTH(text)
rev = ""
FOR i = 0 TO n - 1 DO
  rev = rev + text[n - 1 - i]
END FOR
OUTPUT rev
```

Si `text = ""` : `n = 0`, la boucle ne tourne pas, `rev` reste `""`.

| `i` (STEP -1) | `text[i]` | `rev` |
| ---: | :---: | --- |
| (init) | | `""` |
| 5 | d | `"d"` |
| 4 | o | `"do"` |
| 3 | h | `"doh"` |
| 2 | t | `"doht"` |
| 1 | e | `"dohte"` |
| 0 | m | `"dohtem"` |

</details>

---

## 6.C : Remplacer un caractère

Chaîne `text`, caractères `oldCh` et `newCh`. Construire une nouvelle chaîne `result` en **remplaçant** chaque occurrence de `oldCh` par `newCh` (les autres caractères restent inchangés). Afficher `result`.

**Données de trace :** `text = "coffee"`, `oldCh = "f"`, `newCh = "p"`.

1. Compléter une *trace table* (colonnes `i`, `text[i]`, remplacé ?, `result`).
2. Écrire le *pseudocode* (parcours + concaténation conditionnelle).
3. *Edge :* `oldCh` n'apparaît jamais → que vaut `result` ?

<details class="corrige">
<summary>Corrigé</summary>

**OUTPUT `coppee`**.

Si `oldCh` n'apparaît jamais : `result` est une copie de `text`.

| `i` | `text[i]` | remplacé ? | `result` |
| ---: | :---: | --- | --- |
| (init) | | | `""` |
| 0 | c | No | `"c"` |
| 1 | o | No | `"co"` |
| 2 | f | Yes | `"cop"` |
| 3 | f | Yes | `"copp"` |
| 4 | e | No | `"coppe"` |
| 5 | e | No | `"coppee"` |

```text
n = LENGTH(text)
result = ""
FOR i = 0 TO n - 1 DO
  IF text[i] = oldCh THEN
    result = result + newCh
  ELSE
    result = result + text[i]
  END IF
END FOR
OUTPUT result
```

```mermaid
flowchart TB
  A([START]) --> B["n = LENGTH(text)"]
  B --> C["result = empty"]
  C --> D["i = 0"]
  D --> E{i < n}
  E -->|Yes| F{text[i] = oldCh}
  F -->|Yes| G["result = result + newCh"]
  F -->|No| H["result = result + text[i]"]
  G --> I["i = i + 1"]
  H --> I
  I --> E
  E -->|No| J[/OUTPUT result/]
  J --> K([END])
```

(`empty` = `""` : valeur seulement dans la *trace*.)

</details>

---

## 6.D : Filtrer les chiffres

Chaîne `raw` (lettres, chiffres, éventuellement autres symboles). Construire `digits` en **ne gardant que** les caractères chiffres `"0"` … `"9"`, dans le même ordre. Afficher `digits`.

Un caractère `ch` est un chiffre si `"0" <= ch AND ch <= "9"` (ordre lexicographique des caractères chiffres).

**Données de trace :** `raw = "a1b23c"`.

1. Valeur finale de `digits` ?
2. *Pseudocode* (parcours + concaténation conditionnelle).
3. *Edge :* `raw = "hello"` → que vaut `digits` ?

<details class="corrige">
<summary>Corrigé</summary>

**OUTPUT `123`**.

Si `raw = "hello"` : aucun chiffre → `digits = ""`.

| `i` | `raw[i]` | chiffre ? | `digits` |
| ---: | :---: | --- | --- |
| (init) | | | `""` |
| 0 | a | No | `""` |
| 1 | 1 | Yes | `"1"` |
| 2 | b | No | `"1"` |
| 3 | 2 | Yes | `"12"` |
| 4 | 3 | Yes | `"123"` |
| 5 | c | No | `"123"` |

```text
n = LENGTH(raw)
digits = ""
FOR i = 0 TO n - 1 DO
  ch = raw[i]
  IF ch >= "0" AND ch <= "9" THEN
    digits = digits + ch
  END IF
END FOR
OUTPUT digits
```

```mermaid
flowchart TB
  A([START]) --> B["n = LENGTH(raw)"]
  B --> C["digits = empty"]
  C --> D["i = 0"]
  D --> E{i < n}
  E -->|Yes| F["ch = raw[i]"]
  F --> G{ch is digit}
  G -->|Yes| H["digits = digits + ch"]
  G -->|No| I["i = i + 1"]
  H --> I
  I --> E
  E -->|No| J[/OUTPUT digits/]
  J --> K([END])
```

(`empty` = `""` : valeur seulement dans la *trace*.)

</details>

---

## 6.E : Encadrer un titre

Lire une chaîne `title` et un entier `n` (`n >= 0`). Afficher **trois** lignes :

1. une ligne de `n` caractères `"*"`
2. la chaîne `title`
3. une autre ligne de `n` caractères `"*"`

**Données de trace :** `title = "ISIB"`, `n = 5`.

1. Que s'affiche-t-il exactement (trois lignes) ?
2. Écrire le *pseudocode* (construire la ligne d'étoiles **une fois**, puis l'afficher deux fois, **ou** deux boucles séparées).
3. *Edge :* `n = 0` → que devient la ligne d'étoiles ?

<details class="corrige">
<summary>Corrigé</summary>

Affichage :

```text
*****
ISIB
*****
```

Si `n = 0` : la ligne d'étoiles est la chaîne vide (ligne blanche / vide selon le support d'affichage).

```text
INPUT title
INPUT n
stars = ""
FOR i = 1 TO n DO
  stars = stars + "*"
END FOR
OUTPUT stars
OUTPUT title
OUTPUT stars
```

Variante sans stocker `stars` (deux boucles d'affichage caractère par caractère) possible, mais construire une fois évite la duplication.

```mermaid
flowchart TB
  A([START]) --> B[/INPUT title/]
  B --> C[/INPUT n/]
  C --> D["stars = empty"]
  D --> E["i = 1"]
  E --> F{i <= n}
  F -->|Yes| G["stars = stars + star"]
  G --> H["i = i + 1"]
  H --> F
  F -->|No| I[/OUTPUT stars/]
  I --> J[/OUTPUT title/]
  J --> K[/OUTPUT stars/]
  K --> L([END])
```

(`empty` = `""`, `star` = `"*"`.)

</details>

---

<nav class="page-nav">
  <a href="../../index.html">Accueil</a>
  <a href="cours_seance_06.html">Slides</a>
  <a href="syllabus_seance_06.html">Syllabus</a>
  <a href="quiz_seance_06.html">Quiz</a>
</nav>

<footer class="site-footer"><a href="mailto:shuraux@he2b.be">Sylvain Huraux - HE2B - ISIB</a></footer>
