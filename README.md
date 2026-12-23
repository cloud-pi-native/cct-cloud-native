![logo du ministère de l'intérieur](images/Logo_MI_CPiN.jpg)

```
Cadre de Cohérence Technique (CCT)

Volet  : Cloud π Native à portée interministérielle

Version : 2027

Auteur : Projet Cloud π Native
```

Cette version RFC (request for comment) vous permet de proposer vos commentaires en créant des issues dans ce dépôt.

# Introduction

## Objet

Le présent document constitue le volet Cloud Pi Native (CPiN) du cadre de cohérence technique (CCT). Il fixe les
exigences applicables à la conception, à la construction, au déploiement et à l'exploitation des applications
conteneurisées hébergées sur Kubernetes au moyen de l'offre CPiN du ministère de l'Intérieur.

Il s'inscrit dans la doctrine « Cloud au centre » de l'État et poursuit quatre objectifs :

- garantir la qualité, la sécurité et la résilience des applications tout au long de leur cycle de vie ;
- clarifier la répartition des responsabilités entre CPiN et les équipes projet ;
- favoriser des architectures modulaires, portables et sobres en ressources ;
- fournir une base contractuelle commune aux directions d'application et aux opérateurs économiques.

## Destinataires

Ce document s'adresse :

- aux directions d'application, qui expriment le besoin et veillent au respect du cadre dans la durée ;
- aux équipes projet, internes ou externes, qui conçoivent, développent et exploitent les applications ;
- aux opérateurs économiques qui répondent à un marché auquel le CCT est annexé ;
- aux acteurs de la sécurité et de l'homologation.

## Périmètre

Le CCT s'applique à la création d'une application ainsi qu'à l'évolution significative d'une application existante, dès
lors qu'elle utilise l'offre CPiN. Il couvre l'hébergement :

- sur les clusters Kubernetes opérés par le ministère, jusqu'au niveau Diffusion Restreinte (DR) ;
- sur le cloud public, lorsque la sensibilité des données le permet ;
- sur une infrastructure dédiée ou mixte.

Sa portée est interministérielle : les autres entités de l'État qui utilisent l'offre CPiN s'y réfèrent également.

## L'offre Cloud Pi Native

CPiN met à la disposition des équipes projet :

- un hébergement Kubernetes adapté à la sensibilité des données ;
- une console permettant aux projets de gérer leurs ressources en autonomie ;
- une chaîne DevSecOps qui construit les images, analyse le code et les vulnérabilités, puis déploie en GitOps ;
- des services socles : chaîne de service (CDS), gestion des identités, gestion des secrets, dépôt d'images et observabilité ;
- une documentation et des exemples pour faciliter la prise en main.

L'offre repose sur deux chaînes complémentaires. La chaîne primaire, sous la responsabilité de l'équipe projet, porte le
code source et constitue la source de vérité. La chaîne secondaire, hébergée par CPiN, reconstruit et déploie
l'application à partir de cette source ; son pipeline reste sous la responsabilité de l'équipe projet.

## Organisation du document

Le référentiel ci-après regroupe les exigences en sept sections : cadre général, responsabilités et compétences, chaîne
DevSecOps et déploiement, conception applicative, images et exécution Kubernetes, sécurité et données, exploitation et
résilience.

Chaque exigence est désignée par un identifiant unique, un niveau (**P** ou **I**) et un titre, par exemple
**EXI-IMG-7** · P · *Tag d'image explicite*.

# Référentiel d'exigences

**Note** : le terme « équipe projet » désigne l'individu ou l'organisation pluridisciplinaire chargée de produire et 
maintenir la base de code, le corpus de tests, les fichiers de description d'infrastructure ainsi que la documentation 
technique et usager. Elle est responsable de l'adéquation et de la qualité de la solution au besoin des usagers, en 
collaborant de manière étendue avec les autres acteurs impliqués.

**Principe directeur** : CPiN met à disposition l'outillage et remonte des indicateurs (qualité, vulnérabilités, 
supervision). Il revient à l'équipe projet de les évaluer, de les prendre en compte (corriger) ou d'accepter le risque 
de façon tracée.

**Niveaux d'exigence**
- **P** : primordiale, le non-respect entraîne un rejet administratif de l'offre lors d'un appel d'offres et un plan de 
remédiation obligatoire lors de l'exécution du marché.
- **I** : importante, permet de maximiser la qualité de la solution.

---

## Cadre général

**EXI-GEN-1** · I · *Hiérarchie des normes*

Dans le cadre d'un appel d'offres, en cas d'incohérence entre les documents et hors mentions explicites, le CCT, y
compris son référentiel d'exigences, est de niveau supérieur.

**EXI-GEN-2** · I · *Durée d'applicabilité*

Le respect des exigences du CCT est limité à la durée du marché pour un opérateur économique, mais permanent pour la
direction d'application.

**EXI-GEN-3** · I · *Normes et standards applicables*

Respect des standards et des normes applicables (industrielles, européennes et étatiques) pour la conception de
solutions numériques cloud native (Kubernetes) : Design Système de l'État, RGAA, RGS, RGI, doctrine Cloud au centre.

**EXI-GEN-4** · I · *Éco-conception*

Respect du [Référentiel général d'écoconception de services numériques (RGESN) - 2024](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/) :
conception frugale vis-à-vis des ressources d'infrastructure consommées et de l'impact sur le terminal de l'usager.

**EXI-GEN-5** · P · *Choix de l'hébergement*

Choix d'un hébergement adapté à la nature des données manipulées (usuel / DR) et au cadre légal applicable : 
Cloud Pi (on-prem), cloud public, infrastructure dédiée ou mixte.

---

## Responsabilités et compétences

**EXI-RESP-1** · P · *Modèle de responsabilité Cloud Pi Native*

Conformité au modèle de responsabilité Cloud Pi Native : CPiN est responsable de la mise à disposition de l'outillage et
de la remontée des indicateurs ; l'équipe projet est responsable de la qualité et de la sécurité de sa solution.

**EXI-RESP-2** · P · *Exploitation et soutien par l'équipe projet*

Conformité au modèle de responsabilité « you build it – you run it – you secure it – you support it » de l'offre Cloud Pi 
Native. L'équipe projet est responsable d'organiser le bon fonctionnement de l'application en production et le soutien 
aux usagers. Un modèle de collaboration, précisant les responsabilités de chaque acteur, est établi dans la convention 
d'utilisation de l'offre avec l'hébergeur. Cela peut inclure d'autres conventions avec d'autres services (supervision 
applicative, SOC ministériel). Les normes d'interface sont à demander lors de la contractualisation de l'hébergement.

**EXI-RESP-3** · I · *Contribution à l'offre*

Les équipes projet contribuent à l'enrichissement de l'offre Cloud Pi Native : elles signalent les défauts éventuels ou
les besoins d'évolution et soumettent, le cas échéant, une rectification ou une évolution sur le dépôt de code après
l'avoir testée.

**EXI-RESP-4** · I · *Formation de l'équipe*

L'équipe projet est formée aux bonnes pratiques des technologies cloud native (Kubernetes), à la construction et au
maintien en qualité d'une base de code, à l'agilité, au DevSecOps et à l'intégration continue (fournir les
certifications en preuve).

**EXI-RESP-5** · I · *Accompagnement par des experts certifiés*

L'équipe projet s'appuie de préférence sur un ou plusieurs coachs et experts certifiés Cloud Pi Native pour
l'initialisation du programme et une revue régulière des pratiques.

---

## Chaîne DevSecOps et déploiement

**EXI-CICD-1** · I · *Chaîne primaire, source de vérité*

La chaîne primaire (dépôts de code applicatif et de code d'infrastructure, outillage du projet) est la source de vérité 
de l'équipe projet. L'équipe projet est responsable de son intégration technique à la chaîne DevSecOps de CPiN et de son 
maintien en condition de disponibilité et de sécurité. La chaîne secondaire reconstruit et déploie à partir de cette source.

**EXI-CICD-2** · P · *Pipeline de la chaîne secondaire*

L'équipe projet est responsable du pipeline de la chaîne secondaire de construction applicative (pipeline GitLab). Elle 
s'appuie sur les outils et les exemples proposés par la documentation et met en œuvre les vérifications nécessaires : 
qualité du code, vérifications fonctionnelles automatiques, mesures de sécurité spécifiques issues de la démarche 
d'homologation.

**EXI-CICD-3** · I · *Qualité du code et tests*

L'équipe projet est responsable de la qualité de son code, de la politique de test et de la non-régression.

**EXI-CICD-4** · I · *Livraison continue*

L'équipe projet met en place un principe de livraison continue, de préférence par lots de taille réduite.

**EXI-CICD-5** · P · *Déploiement exclusivement GitOps*

Seul le mode de déploiement GitOps est mis en œuvre. L'équipe projet versionne son code applicatif et son code 
d'infrastructure dans Git. Les déploiements par manifest « à la main » ne sont pas autorisés.

---

## Conception applicative

**EXI-APP-1** · I · *Principes des 12 facteurs*

L'application doit être cloud native et respecter les principes des 12 facteurs : https://12factor.net/

**EXI-APP-2** · I · *Approche modulaire*

Il est conseillé d'avoir une approche modulaire à l'intérieur des projets CPiN afin d'éviter les charges de travail (pod) 
nécessitant des requests (CPU/RAM) importantes.

**EXI-APP-3** · P · *Redémarrage des pods stateless*

Les pods applicatifs stateless doivent pouvoir être redémarrés rapidement et à tout instant, sans affinité de session par 
l'orchestrateur. L'application est conçue pour minimiser les pertes de données et de transactions en cours en cas de 
bascule de nœud.

**EXI-APP-4** · I · *Externalisation de la configuration*

La configuration de l'application (valeurs et secrets) est séparée du code et de l'image, et fournie à l'exécution : 
ConfigMap, Secret ou variables d'environnement (par exemple via le mécanisme `values.yaml` des charts Helm).

**EXI-APP-5** · P · *Utilisation des services socles*

L'équipe projet utilise les services socles de l'offre Cloud Pi Native : chaîne de service (CDS), IAM, Vault et gestion
des secrets, observabilité (logs et télémétrie), dépôt d'images. Elle se conforme aux contraintes d'usage de l'offre
de service CPiN (pas de dérogation par projet).

---

## Images et exécution Kubernetes

**EXI-IMG-1** · P · *Choix des images*

Il est conseillé de s'appuyer sur des images et des charts Helm issus de communautés reconnues et actives, à cycle de
maintien en condition opérationnelle et de sécurité (MCO/MCS) fréquent. Vérifier systématiquement la date de dernière
mise à jour, les vulnérabilités connues et l'accès au code source. Le choix de l'image de base reste celui de l'équipe
projet. Les images doivent être adaptées à un usage sécurisé sous OpenShift.

**EXI-IMG-2** · I · *Image minimaliste*

L'image est minimaliste, centrée sur une fonction primaire ou atomique, et conçue pour démarrer très rapidement avec le 
moins de dépendances possible, dans l'intérêt de la résilience et du bon fonctionnement de l'orchestrateur.

**EXI-IMG-3** · I · *Construction multi-stage*

La construction d'images en plusieurs étapes (*multi-stage build*) est possible et encouragée : elle ne recopie dans 
l'image finale que les fichiers utiles.

**EXI-IMG-4** · P · *Exécution rootless et système de fichiers en lecture seule*

Les images de conteneurs s'exécutent en « rootless », sur des ports réseau internes supérieurs à 1024, sans élévation de 
privilèges et sans se modifier elles-mêmes au lancement. L'écriture dans les pods n'est possible que sur un volume monté 
(par exemple un volume `emptyDir` sur `/tmp`, le système de fichiers étant en lecture seule). L'exécution du pod est 
bloquée si ces règles ne sont pas respectées.

**EXI-IMG-5** · I · *securityContext et montages depuis le nœud*

Les déploiements Kubernetes n'imposent pas d'éléments de securityContext (runAsUser, runAsGroup, fsGroup, capabilities 
ajoutées, etc.). Il n'est pas autorisé de monter des ressources depuis le nœud (hostPath, par exemple).

**EXI-IMG-6** · P · *Certificats de la PKI interne*

Les certificats racines (et intermédiaires) de la PKI interne du ministère doivent être mis à la disposition des
conteneurs, par configuration ou à la construction de l'image, afin que les services consommant des endpoints HTTPS
puissent en valider les certificats. *Conseil : si le runtime permet de monter les CA depuis un fichier ou un
répertoire, les monter depuis une ConfigMap ou un Secret ; si le service utilise le CA-bundle de l'OS, exécuter
`update-ca-certificates` à la construction de l'image.*

**EXI-IMG-7** · P · *Tag d'image explicite*

Le tag des images est une valeur explicite de version. La valeur `latest` est proscrite.

**EXI-IMG-8** · P · *Politique de téléchargement des images*

Si le paramètre `imagePullPolicy` est spécifié, il est positionné à `IfNotPresent`, ce qui permet de découpler le
cluster du dépôt d'images.

---

## Sécurité et données

**EXI-SEC-1** · P · *Prise en compte des vulnérabilités*

L'équipe projet est responsable de la prise en compte des vulnérabilités de son application, y compris celles
découvertes après le dernier déploiement stable. CPiN remonte les indicateurs (scans de vulnérabilités, qualité du
code) ; l'équipe projet les évalue, puis corrige ou accepte le risque de manière tracée.

**EXI-SEC-2** · I · *Séparation des flux*

L'application prend en compte dans sa conception la séparation des flux et des usages : flux usagers, flux de services, 
flux d'administration.

**EXI-SEC-3** · I · *Chiffrement HTTPS*

L'usage du protocole HTTPS est obligatoire jusqu'à la chaîne de service (CDS). Il est possible de faire du HTTPS de bout
en bout sur l'ensemble des composants, à la charge de l'équipe projet.

**EXI-SEC-4** · P · *Protection des données personnelles*

L'équipe projet est responsable de la protection des données personnelles traitées par son application. Pour la
persistance de données soumises au RGPD, elle intègre dès la conception l'identification des données personnelles, des
règles et processus d'anonymisation, et une politique de gestion des droits des personnes.

---

## Exploitation et résilience

**EXI-EXP-1** · I · *Supervision et points de santé*

L'application est monitorable techniquement et fonctionnellement. L'usage des probes Kubernetes (*liveness*, *readiness*, 
*startup*) est fortement conseillé. L'application expose une API de santé auto-descriptive `/health` (JSON + problem) 
et des métriques `/metrics` (Prometheus), et s'intègre dans la ou les chaînes de supervision.

**EXI-EXP-2** · I · *Journalisation*

Les logs sont redirigés vers la sortie standard et sont suffisants pour permettre à l'équipe projet d'exploiter son
application. En cas d'interconnexion avec le C2MI, Centre de Cyberdéfense du Ministère de l’Intérieur, un format de log 
peut être imposé, à la charge de l'équipe projet.

**EXI-EXP-3** · P · *Mesure des performances*

L'équipe projet est responsable de l'exploitation de son application et de ses performances. Elle met en place la mesure 
des performances pour contrôler la qualité de service et soutenir les investigations en cas de dysfonctionnement.

**EXI-EXP-4** · I · *Alerting*

CPiN met en place l'outillage d'alerting. L'équipe projet l'implémente dans son contexte : règles d'alerte et
destinataires.

**EXI-EXP-5** · P · *Disponibilité et PRA*

Afin de répondre aux exigences de disponibilité (durée d'interruption maximale admissible, DIMA, et perte de données
maximale admissible, PDMA), l'équipe projet peut mettre en place un plan de reprise d'activité (PRA) et déployer son
application sur plusieurs régions. Les modalités de mise en place, d'activation et de test du PRA sont de la
responsabilité de l'équipe projet. Des opérateurs liés aux bases de données sont mis à disposition par CPiN pour
faciliter la haute disponibilité de la persistance (par exemple CNPG). Le stockage S3 est accessible depuis les
différentes régions. La mise en place de plusieurs réplicas permet de limiter l'indisponibilité pendant les opérations
de maintenance.

**EXI-EXP-6** · P · *Orchestration de la sauvegarde*

L'orchestration de la sauvegarde est de la responsabilité de l'équipe projet.

**EXI-EXP-7** · I · *Stockage des sauvegardes*

L'utilisation du stockage objet (S3) du ministère est conseillée pour le stockage des sauvegardes.

**EXI-EXP-8** · I · *Tests de restauration*

L'équipe projet teste régulièrement sa capacité à restaurer l'ensemble de l'architecture et des données de l'application, 
avec un scénario de test connu à l'avance.
