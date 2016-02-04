![Interface Gen-O-Mix](https://github.com/wolvi-lataniere/Gen-O-Mix/raw/master/public/images/Gen-O-Mix-FR-Initial.png)

1. Réinitialiser la simulation : Ce bouton permet de réinitialiser la simulation en effaçant les résultats des précédentes générations,
2. Simuler la prochaine génération : Selon l'état actuel de la simulation:
  2.1. Simulation non initialisée : Génère la première génération composée d'un nombre égal d'individus pour chaque allèle.
  2.2. Simulation déjà initialisée : Génère une nouvelle génération à partir de couples pris au hasard parmi les membres acifs de la génération actuelle.
3. Démarrage de la simulation automatique : Démarre la simulation automatique en générant une nouvelle génération toutes les secondes jusqu'à atteindre la génération indiquée dans Nombre de générations.
4. Paramétrage de la simulation : Configuration dynamique de la simulation :
  4.1. Nombre d'élément à chaque génération : Configure le nombre d'individus à générer pour la/les prochaine(s) génération(s) : actif en mode simple pas ou automatique,
  4.2. Nombre de générations : Nombre de générations à simuler en mode automatique.
  4.3. Ajouter des mutations aléatoires : Si coché, cette case permet d'ajouter des mutation au cours de la nouvelle génération (et donc de voir des enfants exprimer des allèles qui ne dépendent pas de celles présentes chez les parents),
  lorsque cette case est cochée, un curseur permet de régler le taux de mutation, en pourcentage de probabilité d'avoir une mutation lors de la prochaine génération.
5. Graphique d'évolution de la population : Graphique indiquant l'évolution du nombre d'individus pour chaque allèle au cours des générations (les allèles sont repérées par les mêmes couleurs que celles des blobs),
6. Numéro de la dernière génération : Numéro de la dernière génération simulée
Individus de la dernière génération : Représentation graphique de la dernière génération simulée à partir de blobs de couleurs.
Note : Il est possible, en mode pas-à-pas, de simuler la sélection naturelle (mort d'individus avant leur reproduction au cours d'une génération) en cliquant sur les individus qui possèdent un allèle désavantageux dans un milieu donné.
