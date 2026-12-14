# Solo-Mining-Interface-Bitaxe

Langue : Français / English 

<img width="3667" height="1592" alt="Capture d&#39;écran 2026-12-14 033641" src="https://github.com/user-attachments/assets/d45d7c18-1dac-4570-a949-1126ea36d3b2" />
<img width="3277" height="1615" alt="Capture d&#39;écran 2026-12-14 033633" src="https://github.com/user-attachments/assets/7a643686-e6c2-4917-937c-d9d58f7dd081" />
<img width="3785" height="1595" alt="Capture d&#39;écran 2026-12-14 033617" src="https://github.com/user-attachments/assets/d32ce9e4-0ce4-4428-b13d-527d44d41143" />
Votre tableau de bord complet pour le minage Bitcoin en Solo

**Surveillez. Analysez. Optimisez. Suivez le réseau Bitcoin.**

une interface web complète de supervision conçue pour les mineurs Bitaxe fonctionnant avec le firmware AxeOS.

Elle rassemble les données de minage en temps réel, l'analyse des performances, l'historique des shares, les informations du réseau Bitcoin, les statistiques des blocs solo et de nombreuses possibilités de personnalisation, le tout dans une seule interface.

## 1. Tableau de bord de minage en direct

Le tableau de bord principal vous donne une vue immédiate de votre activité de minage.

Surveillez notamment :

- Le hashrate en temps réel, mesuré directement par AxeOS.
- La température de la puce avec un seuil d'alerte configurable à 75 °C.
- La consommation électrique et le rendement énergétique en J/TH.
- La vitesse et le mode de fonctionnement du ventilateur.
- Les shares acceptées et rejetées.
- La meilleure difficulté obtenue pendant la session.
- La durée de fonctionnement et le nombre de hashes calculés.
- Les blocs réseau détectés depuis l'ouverture de l'interface.

Vous pouvez également consulter les dernières activités de minage et accéder au journal complet des événements.

## 2. Performances et statistiques avancées

La section Performances propose des graphiques détaillés et un historique de vos statistiques.

Suivez quatre indicateurs essentiels :

- L'évolution du hashrate.
- Le rendement énergétique (J/TH).
- La consommation électrique.
- La température de la puce.

Un graphique dédié aux shares par minute affiche les shares acceptées et rejetées, avec trois périodes disponibles : 15 minutes, 1 heure ou 6 heures.

Vous pouvez également suivre l'historique des shares acceptées, rejetées et le taux de rejet.

## 3. Refroidissement et surveillance électrique avancée

Gardez un œil sur les conditions de fonctionnement de votre Bitaxe.

La gestion du refroidissement comprend :

- Le contrôle automatique du ventilateur via AxeOS.
- Le réglage manuel de la vitesse du ventilateur.
- Une plage de réglage de 40 % à 100 %.

La section de surveillance électrique affiche les mesures disponibles en temps réel, notamment :

- La fréquence réelle de fonctionnement.
- La tension mesurée des cœurs.
- La tension d'entrée.
- La consommation électrique.
- La température du capteur secondaire / régulateur.

Les réglages de fréquence et de tension restent gérés par AxeOS.

## 4. Records, shares et analyse des difficultés

Gardez une trace de vos meilleurs résultats de minage.

Bitaxe Solo affiche :

- La meilleure share de la session actuelle.
- Le record personnel absolu.
- La difficulté actuelle du pool.
- L'évolution historique des difficultés.
- Les records personnels, classés du plus récent au plus ancien.
- Le classement des meilleures shares AxeOS, avec jusqu'à 50 entrées conservées par l'interface.

Le tableau des shares peut être filtré par nonce, job ou date, et trié par difficulté ou horodatage. Vous pouvez sélectionner une share pour consulter ses détails.

Une visualisation dédiée explique également le fonctionnement d'un hash Bitcoin en montrant les zéros en tête obtenus par rapport au seuil du pool, à la session actuelle ou à votre record personnel.

## 5. Surveillance du réseau Bitcoin

Restez connecté à la blockchain Bitcoin grâce aux informations en direct provenant de mempool.space.

Explorez notamment :

- Les blocs récents et les blocs à venir.
- La hauteur des blocs et les informations sur les transactions.
- L'identification des pools de minage.
- Les frais de transaction recommandés.
- Le cours du Bitcoin.
- Les ajustements de difficulté du réseau.
- Les détails du hash des blocs et des données Coinbase.
- L'identification du mineur et l'adresse de paiement lorsqu'elles sont disponibles.

Vous pouvez également voir sur quel travail votre Bitaxe est actuellement positionné, avec le bloc ciblé, le dernier hash connu, la difficulté du réseau et les informations de démarrage du job.

## 6. Explorateur des blocs trouvés en Solo

Une section entière est consacrée aux blocs Bitcoin trouvés grâce au minage solo.

Découvrez :

- Le nombre de blocs solo connus.
- Le total de BTC gagné sur les blocs chargés.
- Le nombre de mineurs identifiés.
- Le dernier bloc solo connu.
- L'historique des blocs solo.
- Les statistiques et comparaisons entre pools de minage.

Filtrez l'historique par pool, consultez les récompenses des blocs et les adresses des mineurs, et chargez davantage d'entrées historiques.

Les catégories de pools prises en charge comprennent CKPool Solo, Public Pool, Braiins Solo, Parasite, FutureBit Apollo Solo et SoloPool.com.

Lorsque l'historique des blocs le permet, le hashrate individuel d'un mineur peut également être estimé. Ces valeurs sont des estimations et non des mesures directes.

## 7. Logs AxeOS en temps réel

Accédez directement au flux de logs fourni par votre Bitaxe.

Il s'agit du même flux technique que celui disponible dans l'interface web AxeOS.

Les fonctionnalités comprennent :

- Affichage des logs en direct.
- Filtres : tous les messages, avertissements ou erreurs.
- Filtrage par texte.
- Commandes de pause et d'effacement.
- Copie des logs dans le presse-papiers.
- Téléchargement des logs.
- Personnalisation des couleurs du texte.
- Thèmes de fond personnalisables.
- Couleurs spécifiques pour les erreurs et avertissements.
- Réinitialisation de l'affichage des logs.

Cette section permet de comprendre beaucoup plus précisément ce qui se passe à l'intérieur de votre mineur.

## 8. Alertes intelligentes et notifications

Restez informé des événements importants.

Le système de notifications prend en charge :

- La découverte de nouveaux blocs sur le réseau Bitcoin.
- Les nouveaux records personnels de difficulté.
- Les températures élevées de la puce.
- La perte de connexion avec le Bitaxe.
- Les baisses importantes de hashrate.
- Les notifications sonores pour les nouveaux records et les blocs trouvés par votre propre Bitaxe.
- Les notifications de bureau du navigateur.
- Les alertes directement dans l'interface.

Vous pouvez activer ou désactiver individuellement les différentes catégories d'alertes et tester les notifications sonores.

## 9. Connexion et configuration du minage

Configurez la connexion entre votre ordinateur et votre Bitaxe.

L'interface peut récupérer automatiquement depuis AxeOS les informations du pool et l'adresse Bitcoin de paiement.

Les pools prédéfinis comprennent :

- CKPool Solo.
- CKPool Solo Europe.
- Public Pool.
- Configuration personnalisée du pool.

Vous pouvez également configurer l'adresse réseau de votre Bitaxe et l'adresse de votre portefeuille Bitcoin destiné à recevoir les récompenses.

L'interface comprend les commandes de démarrage et de pause du minage, ainsi que la fonction de redémarrage du Bitaxe.

## 10. Interface entièrement personnalisable

Bitaxe Solo est conçu pour s'adapter à vos préférences.

Les possibilités de personnalisation comprennent :

- Les thèmes automatique, clair et sombre.
- Plusieurs couleurs d'accentuation.
- Une densité d'affichage confortable ou compacte.
- Une taille de texte normale ou agrandie.
- L'affichage facultatif d'aides contextuelles expliquant les termes du minage.
- La personnalisation des indicateurs du tableau de bord.
- Le réagencement des indicateurs.
- L'affichage ou le masquage de certaines sections.
- La restauration des paramètres d'affichage par défaut.

Vous pouvez organiser votre tableau de bord autour des informations qui comptent le plus pour vous.

---

## BITAXE SOLO – Bien plus qu'un simple moniteur de minage

Bitaxe Solo rassemble la surveillance en temps réel, les statistiques avancées, l'historique du minage, les commandes de refroidissement, les mesures électriques, l'exploration de la blockchain et l'analyse du minage solo.

Que vous souhaitiez surveiller votre mineur, analyser ses performances, examiner vos meilleures shares ou suivre l'univers du minage solo Bitcoin, tout est accessible depuis une seule interface.

**Un Bitaxe. Un tableau de bord. Toute votre activité de minage solo sous contrôle.**

**BITAXE SOLO – Conçu pour les passionnés du minage Bitcoin en Solo.**
