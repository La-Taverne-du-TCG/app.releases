# Politique de sécurité

Ce dépôt distribue l'application de bureau La Taverne du TCG (installeurs Windows et fichiers de
mise à jour). Le code source est privé.

## Versions prises en charge

Seule la dernière version publiée reçoit des correctifs. L'application se met à jour d'elle-même
(bouton « MAJ »).

| Version | Prise en charge |
| --- | --- |
| Dernière version publiée (1.1.x) | Oui |
| Versions antérieures | Non : mettez à jour |

## Signaler une vulnérabilité

**N'ouvrez pas d'issue publique**, et n'en parlez pas sur un salon Discord ouvert.

- **Signalement privé GitHub (recommandé) :** onglet *Security* → *Report a vulnerability*.
  Seuls les responsables de l'association voient le signalement.
- **Sans compte GitHub :** écrivez en message privé à un administrateur de l'association sur le
  serveur Discord de La Taverne du TCG, en indiquant qu'il s'agit d'un problème de sécurité.

Indiquez si possible :

- le composant touché (application, API, site) et sa version ;
- les étapes pour reproduire le problème, ou une preuve de concept ;
- l'impact que vous constatez (accès à des données, contournement de la connexion…).

N'envoyez pas de données personnelles d'adhérents dans votre signalement.

## Ce qui se passe ensuite

1. Accusé de réception sous 7 jours.
2. Évaluation, puis correctif : en priorité pour tout ce qui touche à la connexion Discord, à la
   liste blanche d'accès ou aux données des adhérents.
3. Publication du correctif (nouvelle version de l'application, ou déploiement de l'API ou du
   site), puis information de la personne qui a fait le signalement.

## Périmètre

Font partie du périmètre :

- l'application de bureau : connexion Discord, stockage local (base SQLite, sauvegardes
  `.taverne` chiffrées) ;
- le mécanisme de mise à jour : artefacts signés publiés ici, vérification de la signature par
  l'application ;
- l'API `api.latavernedutcg.fr` utilisée par l'application.

N'en font pas partie : l'avertissement SmartScreen à l'installation (l'installeur n'est pas signé
par un certificat Microsoft, voir le README), les attaques par déni de service, l'ingénierie
sociale, les failles de Discord, de Cloudflare ou de GitHub eux-mêmes, et les rapports produits
par un scanner sans scénario d'exploitation.

**Ne téléchargez l'application que depuis la page des versions de ce dépôt.** Signalez-nous tout
installeur diffusé ailleurs.
