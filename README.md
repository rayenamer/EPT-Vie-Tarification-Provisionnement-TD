# Projet 01 – Assurance temporaire décès en couverture de prêt (TD 99)

**Module : Calcul actuariel** – Compagnie d'assurances EPT
**Classe / Groupe :** 5INFINI2 – Groupe 17

---

## 1. Présentation du projet

La compagnie EPT commercialise un contrat **temporaire décès en couverture de prêt** : si l'assuré décède pendant la durée du contrat, l'assureur verse au bénéficiaire le **capital restant dû (CRD)** du prêt. Le prêt est remboursé mensuellement, de façon **linéaire** ou **selon un taux d'emprunt**, après une éventuelle **période de franchise** (couverte par la garantie).

### Objectif

À partir de la table de mortalité **TD 99** et du portefeuille clients d'EPT (≈ 1,09 million de polices), le script calcule **pour chaque police** :

1. la **prime pure** ;
2. la **prime d'inventaire** (prime pure + frais de gestion) ;
3. la **prime commerciale** (prime d'inventaire / (1 − α)) ;
4. la **provision mathématique d'inventaire au 31/12/2014**.

Les résultats sont enregistrés dans un fichier **CSV** (une ligne par police).

### Bases techniques

| Paramètre | Valeur |
|---|---|
| Table de mortalité | TD 99 |
| Taux technique *i* | 4 % |
| Chargement de gestion β | 0,05 % |
| Chargement d'acquisition α | 15 % |
| Âge *x* | âge le plus proche (40 ans 6 mois → 41 ans) |
| Âge maximal en fin de contrat | 70 ans |

### Hypothèses de calcul retenues

- Âge *x* calculé à la date d'effet, arrondi à l'année la plus proche.
- Durée *n* = nombre de mois entre la date d'effet et le lendemain de la date de fin.
- Le taux d'emprunt du fichier est considéré **annuel** et converti en taux mensuel : `te = (1 + t)^(1/12) − 1` (paramètre `TAUX_ANNUEL`).
- Taux d'emprunt = 0 → capital restant dû **linéaire**.
- Provision = 0 si le contrat n'a pas encore commencé ou est terminé au 31/12/2014.
- Les lignes incohérentes sont conservées et signalées dans la colonne `anomalie`.

---

## 2. Contenu du dossier

```
.
├── Projet01_TD_pret.ipynb   # notebook (code + formules)
├── TD99.csv                 # table de mortalité (age ; lx)
├── DATA.csv                 # portefeuille clients
├── README.md                # ce fichier
└── env_actuariat/           # environnement virtuel (NE PAS inclure dans le zip de rendu)
```

---

## 3. Créer et utiliser l'environnement Python

Se placer dans le dossier du projet, puis :

### 3.1 Créer l'environnement virtuel

```bash
python3 -m venv --copies env_actuariat
```

> Sous Windows, remplacer `python3` par `python` (ou `py`).

### 3.2 L'activer

**macOS / Linux :**
```bash
source env_actuariat/bin/activate
hash -r
```

**Windows (cmd) :**
```bat
env_actuariat\Scripts\activate.bat
```

**Windows (PowerShell) :**
```powershell
env_actuariat\Scripts\Activate.ps1
```
Si PowerShell bloque : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

Le préfixe `(env_actuariat)` apparaît au début de la ligne de commande.

### 3.3 Vérifier les chemins Python

```bash
which python
which python3
which pip
```
*(Windows : `where python`, `where pip`.)*

Les trois doivent pointer à l'intérieur de `.../env_actuariat/bin/` (ou `\env_actuariat\Scripts\` sous Windows).

### 3.4 Installer les dépendances

```bash
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib scipy jupyter notebook ipykernel
```

### 3.5 Enregistrer le kernel Jupyter

```bash
python -m ipykernel install --user --name env_actuariat --display-name "Python (Actuariat)"
```

### 3.6 Lancer Jupyter

```bash
jupyter notebook
```

Ouvrir `Projet01_TD_pret.ipynb`, choisir le kernel **Python (Actuariat)** (menu *Kernel → Change kernel*), puis *Kernel → Restart & Run All*.

### 3.7 Désactiver / supprimer l'environnement

```bash
deactivate                 # désactiver
rm -rf env_actuariat       # supprimer (Windows : rmdir /s /q env_actuariat)
```

Pour retirer aussi le kernel : `jupyter kernelspec uninstall env_actuariat`.

---

## 4. Exécuter le projet

1. Placer `TD99.csv` et `DATA.csv` dans le même dossier que le notebook.
2. Vérifier `CLASSE` et `GROUPE` dans la cellule de paramètres : le fichier de sortie s'appelle `Classe{CLASSE}_groupe{GROUPE}.csv`.
3. *Restart & Run All* (durée estimée : 3 à 5 minutes pour tout le portefeuille).

### Lire le CSV de sortie

- Séparateur : **point-virgule uniquement** ; décimale : **point**.
- Excel / LibreOffice : *Données → Texte/CSV*, séparateur `;` (décocher la virgule).
- Python : `pd.read_csv("Classe5INFINI2_groupe....csv", sep=";")`.

Colonnes : `ID, capital_initial, age, duree_mois, franchise_mois, mois_ecoules, prime_pure, prime_inventaire, prime_commerciale, provision_31_12_2014, anomalie`.

---
