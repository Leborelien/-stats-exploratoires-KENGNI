# Les centrales électriques du monde : puissance, âge du parc et facteur de charge

**Jeu de données :** *Centrales électriques du monde* ([fiche](catalogue/centrales/FICHE.md))

## Question

La puissance installée diffère-t-elle selon le combustible principal ? Le parc est-il plus ancien dans certaines régions du monde ? Le facteur de charge est-il plus élevé pour le nucléaire que pour l'éolien et le solaire ?

## Jeu de données

Global Power Plant Database (World Resources Institute), licence CC BY 4.0. Une ligne représente une centrale électrique ; 34 718 lignes sont gardées après la préparation.

## Reproduire l'analyse

```bash
git clone https://github.com/Leborelien/-stats-exploratoires-KENGNI.git
cd -stats-exploratoires-KENGNI
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. Puissance et production 2019 sont fortement liées (Pearson r = 0,865 ; Spearman ρ = 0,783).
2. La production médiane d'une centrale nucléaire est de 14 445 GWh, contre 1 873 GWh pour le charbon.
3. 63,9 % des centrales à charbon recensées sont en Asie.
4. Le facteur de charge moyen est de 0,883 pour le nucléaire, contre 0,211 pour l'éolien et le solaire réunis (écart de 0,672 ; test de Welch, p < 0,001).
5. L'année médiane de mise en service est 1995 en Europe, contre 2004 à 2009 dans les autres régions (ANOVA, η² = 0,05).

![Puissance et production en 2019](figures/puissance_production.png)

*Lecture :* la production tend à augmenter avec la puissance, et la dispersion s'élargit pour les grandes centrales.

![Production 2019 selon le combustible](figures/production_par_combustible.png)

*Lecture :* le nucléaire a la production médiane par centrale la plus élevée (échelle logarithmique).

![Répartition des régions selon le combustible](figures/regions_par_combustible.png)

*Lecture :* les profils régionaux diffèrent nettement d'un combustible à l'autre.

## Limites

- La production 2019 manque pour 72,4 % des centrales et l'année de mise en service pour 50,1 % (avant préparation).
- Le fichier n'est pas un tirage aléatoire, et une corrélation ne prouve pas une causalité.

## Répartition du travail

Le travail a été fait par moi uniquement.

## Usage de l'IA

Claude : aide au code de nettoyage du code, organisation de la syntaxe du resumé des figures.

## Sources

- Données : Global Power Plant Database, World Resources Institute (https://github.com/wri/global-power-plant-database), CC BY 4.0. *À remplacer par la citation exacte de la fiche.*
- Code repris d'un site ou d'un tutoriel : Code repris d'un tutoriel.
