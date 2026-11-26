# Analyse-Risque-Credit
Analyse du risque de crédit à partir du dataset German Credit Risk avec Python
## 1. Description du projet
Ce projet porte sur l'analyse du risque de crédit à partir du jeu de données `german_credit_risk.csv`.
L'objectif principal est d'étudier les caractéristiques des clients classés comme bons ou mauvais payeurs, afin d'identifier les variables associées au risque de défaut de paiement.
Cette analyse permet de mieux comprendre les différences entre les deux catégories de clients et d'examiner les facteurs pouvant être liés au risque de crédit.
## 2. Technologies utilisées
Les technologies et bibliothèques utilisées dans ce projet sont :
- **Python** : langage de programmation utilisé pour l'analyse des données.
- **Jupyter Notebook** : environnement de développement et d'exécution du code.
- **Pandas** : manipulation, nettoyage et analyse des données.
- **NumPy** : opérations numériques et création de variables.
- **Matplotlib** : création et visualisation des graphiques.
## 3. Prérequis
Pour exécuter ce projet, les éléments suivants sont nécessaires :
- Python 3.13.12
- Jupyter Notebook
- Les bibliothèques Pandas, NumPy et Matplotlib.
## 4. Fichiers du projet
Le repository contient les fichiers suivants :
- `Analyse_credit.ipynb` : notebook contenant le chargement, la préparation et l'analyse des données.
- `german_credit_risk.csv` : jeu de données utilisé pour réaliser l'analyse.
- `age_mauvais_payeurs.png` : histogramme représentant la répartition des âges des mauvais payeurs.
- `montant_credit.png` : graphique relatif aux montants des crédits.
- `taux_risque_duree.png` : graphique représentant le taux de mauvais payeurs selon la durée du crédit.
- `variables_risque.png` : graphique présentant les variables associées au risque de crédit.
## 5. Analyses réalisées
### 5.1. Profil des mauvais payeurs
Cette première analyse permet d'étudier les caractéristiques des clients classés comme mauvais payeurs.
Les indicateurs étudiés sont :
- Le nombre de mauvais payeurs.
- L'âge moyen des mauvais payeurs.
- Le montant moyen du crédit.
- La répartition des mauvais payeurs selon la catégorie d'emploi.
- La distribution des âges à l'aide d'un histogramme.
### 5.2. Durée du crédit et risque
Cette partie étudie la relation entre la durée du crédit et le risque de défaut de paiement.
Les analyses réalisées sont :
- Comparaison de la durée moyenne du crédit entre les bons et les mauvais payeurs.
- Classement des crédits selon quatre catégories de durée :
  - De 1 à 12 mois.
  - De 13 à 24 mois.
  - De 25 à 36 mois.
  - Plus de 36 mois.
- Calcul du taux de mauvais payeurs pour chaque catégorie.
- Visualisation des résultats à l'aide d'un graphique.
### 5.3. Variables associées au risque
Cette analyse consiste à étudier les écarts de taux de mauvais payeurs selon plusieurs caractéristiques des clients :
- Âge.
- Emploi.
- Montant du crédit.
- Durée du crédit.
- Objet du crédit.
- Type de logement.
- Épargne.
- Compte courant.
Les catégories contenant moins de 20 clients sont exclues de cette comparaison afin de limiter l'influence des effectifs trop faibles.
## 6. Installation
Pour installer les bibliothèques nécessaires, ouvrez un terminal et exécutez la commande suivante :
```bash
pip install pandas numpy matplotlib jupyter
```
## 7. Exécution du projet
Pour exécuter le projet, suivez les étapes suivantes :
1. Téléchargez ou clonez le repository GitHub.
2. Placez les fichiers `Analyse_credit.ipynb` et `german_credit_risk.csv` dans le même dossier.
3. Ouvrez un terminal dans ce dossier.
4. Lancez Jupyter Notebook avec la commande :
```bash
jupyter notebook
```
5. Ouvrez le fichier `Analyse_credit.ipynb`.
6. Exécutez les cellules dans l'ordre pour obtenir les résultats de l'analyse.
## 8. Résultats et visualisations
L'analyse permet de comparer les caractéristiques des bons et des mauvais payeurs et d'étudier les variables associées au risque de crédit.
Les graphiques générés permettent de visualiser :
- La distribution des âges des mauvais payeurs.
- Les montants des crédits.
- Le taux de mauvais payeurs selon la durée du crédit.
- Les écarts de taux de risque selon les différentes variables étudiées.
## 9. Conclusion
Ce projet a permis d'explorer et d'analyser un jeu de données relatif au risque de crédit.
Grâce aux différentes analyses statistiques et aux visualisations réalisées, il est possible de mieux comprendre les caractéristiques des bons et des mauvais payeurs et d'identifier les variables présentant des différences de taux de risque.
Cette étude constitue une première étape dans la compréhension et l'analyse du risque de défaut de paiement.
## 10. Membres du groupe
- Elherradi Wissal
- El Kadiri Malak
- Mimouna Dehmej
## 11. Remarque
Le fichier CSV doit porter exactement le nom `german_credit_risk.csv`, car ce nom est utilisé dans le code du notebook.

Si le fichier porte un autre nom, il faut modifier le nom dans la fonction `pd.read_csv()`.
