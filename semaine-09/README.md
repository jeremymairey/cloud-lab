# Semaine 9 - Cloud Azure : modèles IaaS / PaaS / SaaS

## Objectif

- Comprendre les trois modèles cloud (IaaS, PaaS, SaaS)
- Découvrir le portail Azure et ses ressources
- Créer un Resource Group et explorer le Marketplace
- Préparer la certification AZ-900

---

## 1. Les trois modèles cloud

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| Signification | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Ce qu'Azure gère | Matériel, réseau, stockage | Matériel + OS + runtime | Tout |
| Ce qu'on gère | OS, middleware, app, données | App et données uniquement | Rien |
| Exemple Azure | Virtual Machines | Azure SQL Database, App Service | Microsoft 365 |
| Usage typique | Migrer un serveur on-premise | Déployer une app sans gérer l'OS | Utiliser un logiciel prêt à l'emploi |

**Globalement** : plus on monte vers le SaaS, moins on gère — mais moins on a de contrôle. En IaaS on est responsable de l'OS et de tout ce qui tourne dessus. En PaaS, on se concentre sur l'application. En SaaS, on est simple utilisateur.

### Exemples concrets

**IaaS : Virtual Machine Azure**
On choisit l'OS (Windows Server, Debian...), on l'installe, on le patche, on gère tout. C'est l'équivalent d'un serveur physique, mais hébergé chez Azure.

**PaaS : Azure SQL Database**
On arrive directement à la base de données. Azure gère l'OS, le moteur SQL, les mises à jour, la haute disponibilité. On s'occupe uniquement des données/requêtes.

**SaaS → Microsoft 365**
On ouvre Outlook, on envoie un mail. On ne gère rien : ni les serveurs, ni l'OS, ni l'application.

## 2. Concepts Azure fondamentaux

### Régions et disponibilité

Une **région** Azure est un ensemble de datacenters situés dans une même zone géographique (ex : France Central = datacenter près de Paris).

Les **Availability Zones** sont des datacenters physiquement séparés au sein d'une même région. Si l'un tombe en panne, les autres prennent le relais (redondance).

Pourquoi c'est important :
- **Latence** : choisir une région proche des utilisateurs
- **Conformité** : certaines données doivent rester en Europe (RGPD)
- **Résilience** : les Availability Zones protègent contre les pannes locales

### Resource Groups

Un **Resource Group** est un conteneur logique qui regroupe les ressources Azure d'un même projet ou d'une même application (VMs, bases de données...).

Avantages :
- Visualiser et gérer toutes les ressources d'un projet au même endroit
- Supprimer toutes les ressources d'un coup en supprimant le groupe
- Appliquer des permissions et des politiques au niveau du groupe

## 3. Lab : création du Resource Group

<img src="captures/RG.png" width="600">

## 4. Exploration du Marketplace Azure

Le Marketplace Azure liste tous les services disponibles à la création. On y retrouve les trois modèles :

- **Virtual Machines** (Windows Server, Debian...) > IaaS
- **Azure SQL Database > PaaS
- **Microsoft 365** > SaaS (externe au portail Azure)

<img src="captures/IaaS.png" width="600">

<img src="captures/PaaS.png" width="600">

## 5. Ce qu'il faut retenir

- **IaaS** : on loue l'infra, on gère l'OS et tout le reste (ex : VM Azure)
- **PaaS** : Azure gère l'OS et la plateforme, on se concentre sur l'app (ex : Azure SQL Database)
- **SaaS** : on utilise un logiciel prêt à l'emploi, on ne gère rien (ex : Microsoft 365)
- Une **région** Azure = datacenters dans une même zone géographique
- Les **Availability Zones** = redondance au sein d'une région
- Un **Resource Group** = conteneur logique pour organiser ses ressources Azure
