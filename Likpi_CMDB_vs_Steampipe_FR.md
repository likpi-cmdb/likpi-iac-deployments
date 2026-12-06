# Comparaison : Likpi CMDB-as-Code vs Steampipe

| Critère d'exploitation | Likpi CMDB-as-Code (GitOps / YAML) | Steampipe (Découverte Cloud API) |
| :--- | :--- | :--- |
| **Source de vérité** | **Déclarative (Intention & Métier).** Lit les manifestes `likpi.yaml` directement depuis Git (GitHub, GitLab, Bitbucket) via webhooks. | **Réelle (Infrastructure active).** Interroge les API cloud (AWS, Azure, GCP) et Terraform en temps réel. |
| **Modélisation & Relations** | **Native et riche.** Définit les dépendances applicatives, les propriétaires, les environnements et la cartographie d'impact. | **Plate (Tables SQL).** Expose des ressources techniques brutes sans notion native d'application métier. |
| **Détection du Shadow IT** | **Aveugle.** Ne connaît que ce que les équipes ont pensé à déclarer dans leurs dépôts Git. | **Totale.** Voit 100 % des ressources créées manuellement (*ClickOps*) ou hors pipelines. |
| **Maintenance** | **Très faible.** Pas de middleware à maintenir grâce aux webhooks natifs et au moteur de réconciliation intégré. | **Faible (Zero-ETL).** Nécessite toutefois un petit script ou un ordonnanceur pour pousser les résultats vers l'API de Likpi. |

***

## En résumé : que choisir si vous devez démarrer simplement ?

* **Si vous cherchez avant tout la cartographie applicative et la responsabilisation des équipes DevOps :** Démarrez uniquement avec **Likpi CMDB-as-Code**. L'intégration GitOps native vous évite toute usine à gaz technique tout en gardant la CMDB alignée avec vos déploiements IaC.
* **Si votre priorité d'exploitation est l'audit technique, le FinOps ou le contrôle de conformité cloud :** Ajoutez **Steampipe** en amont de l'API Likpi pour garantir que rien ne vous échappe sur vos environnements cloud.

***

## Pourquoi l'architecture hybride est idéale avec Likpi

La documentation de **Likpi** met en avant deux mécanismes qui s'emboîtent parfaitement avec Steampipe : les **Virtual Staging Datasets** (jeux de données virtuels) et le **Reconciliation Engine** (moteur de réconciliation avec règles de priorité).

En exploitation, l'architecture la plus robuste consiste à utiliser **deux flux complémentaires vers Likpi** :

1. **Le flux « Métier & Architecture » via Likpi CMDB-as-Code (GitOps) :**
    * Vos équipes déclarent leurs applications, leurs microservices, leurs propriétaires, et leurs dépendances dans un fichier `likpi.yaml` au sein de leurs dépôts Terraform ou applicatifs.
    * À chaque `git push`, Likpi ingère ces données via webhook. C'est votre **source de vérité sur le contexte métier** (qui possède quoi, à quel service appartient tel serveur).

2. **Le flux « Réalité Terrain » via Steampipe (Discovery) :**
    * Steampipe interroge vos comptes Cloud (et éventuellement votre `tfstate`) pour récupérer l'inventaire technique exact (IP, tailles d'instances, tags, états réels).
    * Un job périodique (via cron ou Flowpipe) pousse ces données vers l'API de Likpi dans un *Dataset* distinct.

3. **L'arbitrage par le moteur de réconciliation de Likpi :**
    * Grâce aux règles de précédence de Likpi, vous définissez que **Git (CMDB-as-Code) fait foi pour les relations applicatives et les responsables**, tandis que **Steampipe fait foi pour les caractéristiques techniques réelles**.
    * Tout élément remonté par Steampipe qui n'a pas de correspondance dans le flux GitOps vous alerte immédiatement sur une dérive (*drift*) ou du *Shadow IT*.
