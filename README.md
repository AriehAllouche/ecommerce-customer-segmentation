# Analyse Commerciale & Segmentation Client (Online Retail II)

## Problématique Business
L'enjeu de ce projet est de transformer plus d'un million de transactions brutes en une stratégie de croissance actionnable pour un e-commerçant. Ce projet explore le dataset "Online Retail II" (2009-2011) pour répondre à trois enjeux majeurs :

* **Ciblage Marketing** : Identifier les clients à haute valeur via la segmentation RFM (Récence, Fréquence, Montant).
* **Fidélisation** : Analyser le cycle de vie client via les cohortes pour réduire le taux d'attrition (churn).
* **Logistique** : Anticiper les besoins en stock en fonction de la saisonnalité et de la répartition géographique.

## Résultats & Insights Clés
* **Loi de Pareto (80/20)** : L'analyse démontre que 20% des clients génèrent environ 77% du chiffre d'affaires total. Ce noyau dur de clients "Champions" porte la rentabilité de l'entreprise.
* **Alerte Rétention** : Le taux de retour chute de manière significative dès le deuxième mois. L'effort d'acquisition est actuellement freiné par une faible rétention initiale après le premier achat.
* **Saisonnalité critique** : Un pic de vente massif est observé chaque année en novembre. Une anticipation des stocks dès le mois de septembre est indispensable pour éviter les ruptures majeures.
* **Poids de l'International** : En dehors du Royaume-Uni, l'EIRE (Irlande), les Pays-Bas et l'Allemagne sont les trois marchés prioritaires. Cependant, les frais d'expédition impactent fortement les marges sur ces segments.

## Stack Technique
* **Manipulation de données** : Pandas, NumPy
* **Visualisation** : Matplotlib, Seaborn (Heatmaps de rétention, analyses de distribution)
* **Statistiques & ML** : Clustering K-Means, Scoring RFM, Analyse de Pareto
* **Frameworks Métiers** : Analyse de Cohortes, Segmentation Clientèle

## Structure du Notebook
1.  **Santé du Business** : Analyse des indicateurs clés de performance (KPIs), évolution du revenu et du panier moyen.
2.  **Segmentation RFM** : Attribution de scores et répartition des clients en segments homogènes.
3.  **Analyse de la Rétention** : Construction de matrices de cohortes pour visualiser le comportement client dans le temps.
4.  **Optimisation des Stocks** : Identification des produits phares par pays et analyse de la saisonnalité.
5.  **Machine Learning** : Affinement des segments via clustering pour valider la segmentation métier.

## Recommandations Stratégiques
* **Programme de Fidélité VIP** : Développer un programme exclusif pour le segment "Champions" incluant un accès prioritaire aux stocks et la gratuité des frais de port.
* **Marketing Automation** : Automatiser l'envoi d'une offre de relance 15 jours après le premier achat afin d'améliorer le taux de rétention du deuxième mois.
* **Optimisation Logistique** : Étudier l'implantation d'un centre de distribution en Europe continentale (ex: Allemagne) pour réduire les coûts logistiques liés aux marchés internationaux en forte croissance.
