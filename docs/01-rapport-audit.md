# Rapport d'audit et diagnostic

Amélioration des pratiques DevOps — Projet StarMap

Yohan Bouchet, Responsable DevOps · novembre 2026

| Document | Rapport d'audit et diagnostic |
|---|---|
| Projet | StarMap, StarSail Inc. |
| Version | 1.0 — pour validation |
| Destinataire (validation) | Alyssa, Responsable Qualité et Amélioration Continue |
| Documents liés | Tableau de veille technologique (annexe A) ; spécifications techniques du pipeline modernisé |
| Diffusion | Interne StarSail |

<!-- sommaire : inséré à cet endroit par le générateur de PDF -->

## Synthèse

StarSail dispose d'un socle sain (conteneurs, Ansible, préproduction
identique à la production), mais le chemin du code à la production est
manuel, passe par e-mail et n'est pas tracé. Quatre problèmes en
découlent : des failles découvertes trop tard (des CVE sont déjà en
production), des images construites sur les postes et mal identifiées,
des tests et des mises en production manuels avec coupure, des retours
par e-mail et des savoirs portés par peu de personnes ; aucune
sauvegarde n'est par ailleurs décrite. Cinq axes sont recommandés, par
priorité : intégrer la sécurité dans la chaîne, automatiser la
construction des images, automatiser les tests et la mise en
production, remplacer les e-mails par des alertes et des tickets,
garantir la reprise d'activité. Ils reposent sur des outils gratuits ou
open source ; seul abonnement : GitHub Team, environ 22 € par mois.

## 1. Introduction et contexte

### 1.1 Présentation de l'entreprise

StarSail Inc. est une entreprise technologique fondée il y a cinq ans,
qui compte une trentaine de collaborateurs. Spécialisée dans la
géolocalisation par traitement d'images astronomiques, elle vise à rendre
la navigation possible dans les zones dépourvues de signal satellite.

Elle est organisée en quatre pôles : Recherche et Développement (R&D),
Développement logiciel (Dev), Opérations et infrastructure (Ops),
Qualité et Amélioration continue (QA).

Son projet phare, StarMap, détermine la position d'un utilisateur à
partir d'une photographie du ciel nocturne. Il est en phase de
pré-production.

StarSail identifie elle-même plusieurs limites dans ses processus :
livraisons manuelles, tests partiels, communication perfectible entre
Dev et Ops, absence d'automatisation complète de la chaîne CI/CD. C'est
dans ce contexte que la Responsable Qualité et Amélioration Continue a
confié cet audit au Responsable DevOps, avec un objectif : améliorer la
qualité, la sécurité et la rapidité des déploiements.

### 1.2 Périmètre de l'audit

L'audit porte sur la chaîne de livraison de StarMap, depuis le poste du
développeur jusqu'à la mise en production : construction, tests,
contrôles de sécurité, déploiement et supervision.

**Périmètre technique**

| Élément | Description |
|---|---|
| Environnement de développement | Postes des développeurs, Docker Compose, PostgreSQL |
| Environnement de test / préproduction (staging) | Serveur Debian « iso-production » ; il est supposé héberger aussi l'environnement de démonstration utilisé avec le client, absent du schéma d'infrastructure |
| Environnement de production | Serveur Debian, conteneurs déployés par Ansible et des scripts Bash, supervision des journaux et des métriques HTTP |
| Outils transverses | Registre Docker interne, Trivy, Git |

**Périmètre organisationnel**

| Acteur | Rôle dans la chaîne |
|---|---|
| Équipe Dev (4 personnes) | Développement, tests, construction des images, rédaction de la procédure de déploiement |
| Équipe Ops (2 personnes) | Analyse de sécurité, tests, déploiement, supervision |
| Client | Priorisation, campagnes de test, choix de la date de mise en production |

**Hors périmètre** : la version mobile de StarMap, citée sans aucune
description ; le modèle d'intelligence artificielle et le pôle R&D ;
l'architecture de l'application (par exemple l'ajout d'un cache Redis) ;
les processus internes du client.

**Premières hypothèses.** À la première lecture des documents, cinq
causes semblaient expliquer la plupart des difficultés : des images
construites sur les postes, avec un tag transmis par e-mail ; l'absence
de CI (Continuous Integration), qui fait découvrir bugs et CVE trop tard ; une
mise en production manuelle, avec coupure ; des retours par e-mail ;
des versions, secrets et droits non inventoriés. Les sections 3 à 5 les
vérifient et les complètent.

## 2. Méthodologie d'audit

### 2.1 Sources d'information

- Le document « Projet StarMap – Équipes et processus DevOps actuels » :
  présentation de l'entreprise et de l'infrastructure, questionnaires des
  équipes Dev et Ops, schéma d'infrastructure, frise du cycle DevOps et
  schéma des échanges entre le client, les Dev et les Ops (étapes E1 à
  E14).
- La demande de la Responsable Qualité et Amélioration Continue et les
  modèles de rapport fournis.
- Pour la veille : documentations officielles des outils, comparatifs,
  retours d'expérience publiés et dates de fin de support
  (endoflife.date).
- L'expérience de l'auditeur sur des projets antérieurs : analyse des
  images avec Trivy, contrôle des Dockerfile avec Hadolint, audit des
  dépendances, tests de bout en bout avec Cypress et tests de charge avec
  k6 ; puis chaîne CI/CD sous GitHub Actions avec SonarQube, Trivy,
  Gitleaks, Dependabot, zizmor et actionlint, mesure des indicateurs
  DORA, plan de reprise et rôles Ansible. Les limites relevées sur ces
  projets (charge générée depuis un seul poste, restauration mesurée sur
  un petit volume, rôles non tous testés) sont prises en compte dans les
  recommandations.

### 2.2 Démarche d'analyse

L'audit a suivi cinq étapes :

1. Analyse des documents et définition du périmètre.
2. Cartographie du pipeline actuel (diagramme AS-IS).
3. Analyse SWOT, puis priorisation des constats selon leur impact sur la
   qualité, la sécurité et les délais.
4. Veille technologique ciblée sur les besoins identifiés.
5. Formulation de recommandations stratégiques.

Deux règles ont été appliquées tout au long de l'audit :

- **Règle de preuve** : chaque constat cite le document et la page dont
  il provient ; ce qui n'est pas documenté est présenté comme une
  hypothèse.
- **Traçabilité** : les points de friction (F1 à F7), les points du
  SWOT (S, W, O, T), les problématiques (P1 à P4) et les axes (A1 à A5)
  sont numérotés ; chaque recommandation renvoie aux constats qu'elle
  traite.

**Limites de l'audit.** L'audit repose sur les documents fournis, sans
entretien ni accès aux systèmes. Les versions exactes, les mesures
(durées, fréquences, incidents), l'hébergement, les secrets et les
sauvegardes n'ont donc pas pu être vérifiés : ils sont signalés comme
hypothèses ou points à vérifier.

Les risques de sécurité sont analysés à l'aide de référentiels publics :
l'OWASP Top 10 (risques des applications web) et l'OWASP Top 10 des
risques CI/CD (risques des chaînes d'intégration et de déploiement).

Une IA (Claude, d'Anthropic) a été utilisée comme assistant pour relire
les documents, proposer des formulations et vérifier la cohérence.
L'analyse, les choix et le contenu final ont été décidés par l'auditeur.

## 3. État des lieux technique

### 3.1 Infrastructure et stack technologique

StarMap est hébergé sur deux serveurs Debian, l'un de test et
préproduction, l'autre de production, auxquels s'ajoutent les postes des
développeurs. Les images Docker sont stockées dans un registre interne
partagé et analysées avec Trivy avant chaque déploiement.

Le tableau suivant reprend les technologies citées par les équipes, leur
rôle dans la chaîne, leur niveau déclaré dans les questionnaires et l'état
de leur fin de support (source : endoflife.date, consulté le 17/11/2026).

| Technologie | Rôle dans la chaîne | Équipe | Niveau déclaré | Version documentée | Fin de support |
|---|---|---|---|---|---|
| PHP / Symfony | Langage et framework du backend | Dev | Très bon | « PHP 8 » ; Symfony non précisé | PHP 8.0 et 8.1 terminés ; 8.2 jusqu'au 31/12/2026 ; 8.3 à 8.5 maintenus |
| TypeScript / Stimulus | Interface web (front-end) | Dev | Bon | non précisée | — |
| Composer / NPM | Gestion des dépendances PHP et JavaScript | Dev | Bon | non précisée | Node.js 22, 24 et 26 maintenus |
| PHPUnit / Jest | Tests unitaires et d'intégration | Dev | Très bon / Moyen | non précisée | — |
| Docker Compose / Docker | Environnement de développement ; images et conteneurs en préproduction et en production | Dev / Ops | Moyen / Bon | non précisée | Docker Engine 29 maintenu ; 25.0 jusqu'au 04/12/2026 |
| PostgreSQL | Base de données (catalogue d'étoiles) | Dev et Ops | Moyen | non précisée | 14 terminé le 12/11/2026 ; 15 à 18 maintenus |
| Debian | Système des deux serveurs | Ops | Bon | « stable » | 13 (stable) maintenue ; 12 en support étendu jusqu'au 30/06/2028 |
| Apt | Gestion des paquets des serveurs Debian | Ops | Bon | — | — |
| Bash / Ansible | Configuration des serveurs et déploiement des conteneurs | Ops | Très bon / Bon | non précisée | — |
| TestInfra / BashUnit | Tests d'infrastructure | Ops | Bon | non précisée | — |
| Trivy | Analyse des failles (CVE) de l'image avant déploiement | Ops | non indiqué | non précisée | — |
| Git, VS Code | Gestion des versions du code ; éditeur | Dev | non indiqué | — | — |

### 3.2 Processus de développement et déploiement

```mermaid
---
config:
  flowchart:
    wrappingWidth: 200
    nodeSpacing: 30
    rankSpacing: 70
    subGraphTitleMargin:
      top: 8
      bottom: 14
---
flowchart TB
  subgraph CLIENT["Client"]
    direction LR
    C1["Priorise les évolutions"] ~~~ C2["Teste la démonstration avec les Dev"]
  end
  subgraph DEV["Équipe Dev"]
    direction LR
    D1["Développement et tests unitaires<br/><i>Docker Compose, PHPUnit, Jest</i>"]
    D2["Livraison de démonstration<br/><i>environnement de démonstration</i>"]
    D3["F1 · Construction de l'image sur le poste<br/><i>Docker</i>"]
    D4["F2 · Envoi au registre et procédure écrite<br/><i>registre interne</i>"]
    D1 --> D2 --> D3 --> D4
  end
  subgraph OPS["Équipe Ops"]
    direction LR
    O1["F4 · Analyse de l'image<br/><i>Trivy</i>"]
    O2["F5 · Préproduction et tests de la procédure<br/><i>Ansible, Bash</i>"]
    O3["F6 · Mise en production, accès coupé<br/><i>Ansible, Bash</i>"]
    O4["Supervision<br/><i>journaux, métriques HTTP</i>"]
    O1 --> O2 -->|date fixée avec le client| O3 --> O4
  end
  CLIENT <-->|"évolutions, campagne de test"| DEV
  DEV ==>|"F3 · e-mail : tag et procédure"| OPS
  OPS -.->|"F7 · e-mail : bugs, erreurs 5xx, CVE"| DEV

  classDef manuel fill:#ffe0b2,stroke:#e65100,color:#000
  classDef friction fill:#ffcdd2,stroke:#b71c1c,stroke-width:3px,color:#000
  classDef neutre fill:#eeeeee,stroke:#616161,color:#000
  class D1,D2,D4,O1,O2,O4 manuel
  class D3,O3 friction
  class C1,C2 neutre
  linkStyle 8,9 stroke:#b71c1c,stroke-width:3px
```

*Figure 1 – Pipeline actuel de StarMap (AS-IS).*

| Repère | Signification |
|---|---|
| Orange | Étape manuelle |
| Rouge (cadre épais) | Étape manuelle et point de friction majeur |
| Flèche rouge | Passage de relais par e-mail entre Dev et Ops |
| Gris | Intervention du client |
| F1 à F7 | Points de friction, repris dans les sections 4 à 6 |

Une évolution suit le chemin suivant. Le client priorise les évolutions
avec l'équipe Dev, qui développe et lance les tests unitaires sur ses
postes, puis livre une démonstration testée avec le client. L'image
Docker est ensuite construite sur le poste d'un développeur (F1), envoyée
au registre interne et accompagnée d'une procédure écrite (F2). Le tag de
l'image et la procédure sont transmis aux Ops par e-mail (F3). Les Ops
analysent l'image avec Trivy (F4), la déploient en préproduction et
rejouent les tests de la procédure (F5), puis fixent une date avec le
client et mettent en production en coupant l'accès (F6). Les anomalies
détectées par la supervision, les bugs et les alertes de sécurité
reviennent aux Dev par e-mail (F7).

### 3.3 Analyse des workflows Dev et Ops

**Passages de relais entre équipes**

| Échange | Sens | Canal | Source |
|---|---|---|---|
| Tag de l'image et procédure de déploiement | Dev → Ops | e-mail | p. 3 ; questionnaire Ops p. 7 |
| Bugs ou questions sur la procédure de déploiement | Ops → Dev | e-mail | questionnaires Dev p. 5 et Ops p. 7 |
| Erreurs HTTP 5xx constatées en production | Ops → Dev | e-mail | questionnaire Ops p. 7 |
| Alertes de sécurité (CVE dans l'image en production) | Ops → Dev | e-mail | p. 3 ; questionnaires Dev p. 5 et Ops p. 7 |
| Date de mise en production | Ops ↔ client | non précisé | questionnaire Ops p. 7 |
| Notification de mise en production | Ops → client et Dev | e-mail | questionnaire Ops p. 7 |

Les équipes Dev et Ops citent les trois mêmes types d'échanges : bugs liés
au déploiement, anomalies après la mise en production et alertes de
sécurité. Elles s'accordent donc sur les difficultés. Ces retours passent
par e-mail, « souvent avec retard » (p. 3).

**Tâches manuelles ou réalisées deux fois**

- Les tests sont menés deux fois à la main : d'abord par le client et
  les Dev sur l'environnement de démonstration, puis par les Ops en
  préproduction.
- La procédure de déploiement est rédigée par les Dev, puis rejouée pas
  à pas par les Ops.
- Le tag de l'image est recopié à la main dans un e-mail.

**Aspects humains**

- Le problème de nommage des images est signalé par les Ops dans une
  question réservée aux Dev, avec cette remarque : « Je ne sais pas si les
  développeurs en ont discuté » (questionnaire Ops, p. 6).
- L'équipe Ops compte deux personnes : le Lead Ops, spécialiste de Bash et
  d'Ansible, et un Senior Ops, responsable de la sécurité et de la
  supervision. Côté Dev, l'automatisation (Docker, NPM) est confiée au
  stagiaire (questionnaires Dev p. 4 et Ops p. 6).

## 4. Analyse SWOT

La matrice croise ce qui dépend de StarSail (forces, faiblesses) et ce
qui vient de son environnement (opportunités, menaces). Les points sont
numérotés et renvoient aux points de friction F1 à F7 de la figure 1 ;
les risques de sécurité figurent dans les faiblesses et les menaces.

| | Utile | Nuisible |
|---|---|---|
| **Interne** | **Forces**<br>S1 Application conteneurisée, registre interne<br>S2 Préproduction identique à la production<br>S3 Analyse Trivy avant chaque déploiement<br>S4 Ansible et tests d'infrastructure<br>S5 Très bon niveau PHP/Symfony et PHPUnit<br>S6 Équipes coordonnées, démonstration au client, propositions d'outils<br>S7 Supervision de la production | **Faiblesses**<br>W1 Images construites sur les postes (F1)<br>W2 Nommage des images non respecté (F2)<br>W3 Relais et retours par e-mail, avec retard (F3, F7)<br>W4 Tests manuels, partiels et refaits deux fois (F5)<br>W5 Résultats de Trivy non suivis, CVE en production (F4)<br>W6 Mise en production manuelle avec coupure (F6)<br>W7 Aucune preuve de SAST, SCA, signature ni gestion des secrets<br>W8 Versions non inventoriées<br>W9 Savoirs portés par peu de personnes<br>W10 Aucune sauvegarde décrite, un seul serveur de production |
| **Externe** | **Opportunités**<br>O1 Socle existant (Docker, Ansible, registre)<br>O2 Outils CI/CD et de sécurité gratuits ou open source<br>O3 Pratiques DevSecOps et indicateurs DORA<br>O4 Notifications et tickets automatiques<br>O5 Équipes demandeuses d'automatisation | **Menaces**<br>T1 Faille exploitée en production<br>T2 Fin de support d'une brique non inventoriée<br>T3 Attaque par la chaîne d'approvisionnement<br>T4 Déploiement d'une mauvaise version<br>T5 Départ d'une personne clé<br>T6 Perte de réactivité face à la concurrence<br>T7 Perte du serveur de production |

*Figure 2 – Matrice SWOT de la chaîne de livraison de StarMap.*

### 4.1 Forces

- **S1** : l'application est livrée en images Docker, stockées dans un
  registre interne partagé (p. 2).
- **S2** : chaque version est testée sur un environnement
  « iso-production » (questionnaire Ops, p. 7).
- **S3** : chaque image est analysée avec Trivy avant son déploiement
  (p. 3).
- **S4** : l'infrastructure est décrite avec Ansible, et les Ops
  maîtrisent TestInfra et BashUnit (questionnaire Ops, p. 6).
- **S5** : très bon niveau déclaré en PHP/Symfony et PHPUnit
  (questionnaire Dev, p. 4).
- **S6** : équipes coordonnées (p. 3), démonstration au client à
  mi-itération (Dev p. 5), outils proposés par les équipes elles-mêmes.
- **S7** : la production est supervisée et les erreurs 5xx sont
  détectées (schéma p. 8, Ops p. 7).

### 4.2 Faiblesses

Les faiblesses sont détaillées et classées dans la section 5.

- **W1** : images construites sur les postes, sans CI
  (p. 3).
- **W2** : nommage des images « pas toujours respecté », ce qui « peut
  provoquer » des erreurs de déploiement (Ops p. 6-7).
- **W3** : travail et retours par e-mail, « souvent avec retard » (p. 3) ;
  communication Dev/Ops jugée « perfectible » (p. 2).
- **W4** : tests « partiels » (p. 2), lancés à la main et refaits deux
  fois (Dev p. 5, Ops p. 7).
- **W5** : résultats de Trivy non suivis (p. 3) ; CVE signalées dans
  l'image en production (Dev p. 5, Ops p. 7).
- **W6** : mise en production manuelle, avec coupure d'accès (Ops p. 7).
- **W7** : aucune preuve de SAST, de SCA, de signature des images ni de
  gestion des secrets ; les Dev envoient eux-mêmes leurs images dans le
  registre (schéma p. 8).
- **W8** : versions non inventoriées (« PHP 8 », « Debian (stable) »,
  PostgreSQL et Symfony sans numéro), fins de support invérifiables.
- **W9** : deux Ops ; l'automatisation côté Dev est confiée au stagiaire
  (Dev p. 4, Ops p. 6).
- **W10** : aucune sauvegarde décrite ; un seul serveur de production
  (p. 2).

### 4.3 Opportunités

- **O1** : le socle existe (Docker, Ansible, registre) : automatiser
  sans le remplacer.
- **O2** : de nombreux outils de CI/CD, de test et de sécurité sont
  gratuits ou open source, adaptés à une petite équipe (annexe A).
- **O3** : les pratiques DevSecOps placent la sécurité dès le début de la
  chaîne, et les indicateurs DORA mesurent les progrès de la livraison.
- **O4** : les alertes peuvent devenir des notifications et des tickets
  automatiques, à la place des e-mails.
- **O5** : les équipes demandent déjà de l'automatisation : Cypress côté
  Dev, Kubernetes côté Ops (Dev p. 5, Ops p. 7).

### 4.4 Menaces

- **T1** : une CVE déjà présente en production peut être exploitée avant
  d'être corrigée.
- **T2** : une brique non inventoriée peut être en fin de support : PHP
  8.2 n'est plus maintenu après le 31/12/2026, PostgreSQL 14 depuis le
  12/11/2026 (endoflife.date, consulté le 17/11/2026).
- **T3** : les outils de la chaîne peuvent être compromis : en mars 2026,
  des versions piégées de Trivy ont volé des secrets de chaînes CI
  (CVE-2026-33634), risque A03 de l'OWASP Top 10:2025.
- **T4** : un tag erroné peut faire déployer une mauvaise version.
- **T5** : le départ du stagiaire ou d'un Ops ferait perdre des savoirs
  nécessaires aux livraisons.
- **T6** : des livraisons lentes et des coupures de service réduisent la
  réactivité face aux concurrents.
- **T7** : la perte du serveur de production arrêterait le service ;
  sans sauvegarde testée, des données pourraient être perdues.

**En résumé**, StarSail dispose d'un socle solide (conteneurs, Ansible,
préproduction identique à la production), mais les étapes qui relient
le code à la production restent manuelles et peu tracées, et la reprise
après une panne n'est pas décrite.

## 5. Constats et besoins identifiés

Les faiblesses de la section 4 sont d'abord classées selon leur impact
sur la qualité, la sécurité et les délais. Le niveau est **élevé** quand
le problème touche déjà la production ou peut exposer l'application, et
**moyen** quand il cause des erreurs ou des retards sans exposition
directe.

| Faiblesse | Qualité | Sécurité | Délais | Niveau |
|---|---|---|---|---|
| W1 Images construites sur les postes | ✓ | ✓ | | élevé |
| W2 Tag non respecté, risque d'erreurs de déploiement | ✓ | | ✓ | élevé |
| W3 Relais et retours par e-mail, en retard | | | ✓ | moyen |
| W4 Tests manuels, partiels et refaits deux fois | ✓ | | ✓ | moyen |
| W5 Résultats de Trivy non suivis, CVE en production | | ✓ | | élevé |
| W6 Mise en production manuelle avec coupure | ✓ | | ✓ | moyen |
| W7 Aucune preuve de SAST, SCA, signature ni gestion des secrets | | ✓ | | élevé |
| W8 Versions non inventoriées | | ✓ | | moyen |
| W9 Savoirs portés par peu de personnes | | | ✓ | moyen |
| W10 Aucune sauvegarde décrite, un seul serveur de production | | ✓ | ✓ | élevé |

Les risques de sécurité sont classés de la même façon. Ils couvrent la
confidentialité, l'intégrité et la disponibilité des données. La colonne
« Nature » distingue ce qui est constaté dans les documents de ce
qu'aucun élément fourni ne permet de vérifier.

| Risque de sécurité | Nature | Impact |
|---|---|---|
| CVE dans l'image en production | constaté (questionnaires Dev p. 5, Ops p. 7) | élevé |
| Analyse Trivy non automatisée, résultats non suivis | constaté (p. 3) | élevé |
| Image construite sur un poste et non signée | constaté pour la construction (p. 3) ; non prouvé pour la signature | élevé |
| Tag non maîtrisé | constaté (questionnaire Ops, p. 6-7) | élevé |
| Absence d'analyse du code (SAST) et des dépendances (SCA) | non prouvé | élevé |
| Gestion des secrets | non prouvé | élevé |
| Droits sur le registre : les développeurs y envoient eux-mêmes leurs images | indice (schéma p. 8) | moyen |
| Perte de données ou arrêt prolongé du service | constaté pour le serveur unique (p. 2) ; non prouvé pour la sauvegarde | élevé |

Ces constats sont regroupés en quatre problématiques, P1 à P4,
présentées par ordre de priorité.

### 5.1 Problématique 1 – Les failles de sécurité sont découvertes trop tard et ne sont pas suivies

**Constat.** Les Ops analysent chaque image avec Trivy avant de la
déployer, mais les résultats ne sont intégrés à aucun outil de suivi
(p. 3). Les deux équipes signalent pourtant des CVE dans l'image en
production (questionnaires Dev p. 5 et Ops p. 7). Aucun élément ne montre
d'analyse du code, des dépendances Composer et NPM, de signature des
images ni de gestion des secrets (W7). Enfin, les versions utilisées ne
sont pas inventoriées (W8).

**Impact.** Sécurité, niveau élevé : des failles connues sont déjà
présentes en production (T1), une brique peut avoir atteint sa fin de
support sans que l'équipe le sache (T2), et la chaîne ne contrôle pas
l'origine de ce qu'elle déploie (T3).

**Besoin.** Détecter les failles du code, des dépendances et des images
avant la mise en production, empêcher une faille critique connue
d'atteindre la production, suivre chaque faille jusqu'à sa correction et
connaître les versions utilisées.

### 5.2 Problématique 2 – La construction et l'identification des images ne sont pas maîtrisées

**Constat.** Les images Docker sont construites sur les postes des
développeurs (p. 3), puis envoyées au registre avec une procédure écrite
(questionnaire Dev, p. 5). Le tag de l'image est transmis aux Ops par
e-mail (p. 3). Selon les Ops, le schéma de nommage « n'est pas toujours
respecté », ce qui « peut provoquer des incompréhensions et donc des
erreurs au moment du déploiement » (questionnaire Ops, p. 6-7).

**Impact.** Qualité et délais : un tag erroné peut faire déployer une
mauvaise version, qu'il faut ensuite identifier et retirer (T4).
Sécurité : rien ne permet de vérifier que l'image déployée correspond au
code validé. Le niveau est élevé, car une mauvaise version peut atteindre
la production.

**Besoin.** Construire les images de la même façon à chaque fois, à
partir du code partagé, et les identifier sans ambiguïté, de la
construction jusqu'à la production.

### 5.3 Problématique 3 – Les tests et les mises en production sont manuels

**Constat.** StarSail qualifie elle-même ses tests de « partiels » (p. 2).
Ils sont lancés à la main (p. 2) et menés deux fois : par le client et
les Dev sur l'environnement de démonstration, puis par les Ops en
préproduction (questionnaires Dev p. 5 et Ops p. 7). Le niveau déclaré en
Jest est « moyen » (p. 4). La mise en production est manuelle, sa date
est fixée avec le client, et l'accès à l'application est coupé pendant
l'opération (questionnaire Ops, p. 7). Les deux équipes échangent sur des
bugs apparus au déploiement et sur la dernière version déployée
(questionnaires Dev p. 5 et Ops p. 7).

**Impact.** Qualité : des bugs passent jusqu'au déploiement et à la
production. Délais : les tests doublés et la planification de chaque
mise en production allongent la livraison. Disponibilité : chaque mise en
production interrompt le service.

**Besoin.** Des tests rejoués automatiquement à chaque modification et
une mise en production reproductible, sans interruption de service.

### 5.4 Problématique 4 – Les retours passent par e-mail et les savoirs reposent sur peu de personnes

**Constat.** Le tag, la procédure, les bugs, les erreurs 5xx et les
alertes de sécurité circulent par e-mail, « souvent avec retard » (p. 3,
questionnaire Ops p. 7). StarSail juge elle-même la communication Dev/Ops
« perfectible » (p. 2). Le problème de nommage des images est signalé par
les Ops dans une question réservée aux Dev (questionnaire Ops, p. 6).
L'équipe Ops compte deux personnes, et l'automatisation côté Dev est
confiée au stagiaire (questionnaires Dev p. 4 et Ops p. 6).

**Impact.** Délais : les corrections attendent que le bon message soit
lu. Qualité : une anomalie peut rester en production pendant ce temps.
Organisation : le départ d'une personne ferait perdre une partie des
savoirs (T5).

**Besoin.** Faire arriver chaque alerte et chaque retour rapidement à la
bonne personne, de façon traçable, et partager les savoirs entre les
membres des équipes.

### 5.5 Autres constats

**Sauvegarde et reprise (W10, T7).** Aucun élément fourni ne décrit de
sauvegarde ni de restauration de la base PostgreSQL, et la production
dispose d'un seul serveur (p. 2). Ce constat relève de l'exploitation
plutôt que de la chaîne de livraison, mais son niveau est élevé : la
perte de ce serveur arrêterait le service, et des données pourraient
être perdues. **Besoin** : pouvoir restaurer les données et reprendre le
service dans un délai connu.

Les constats suivants sont secondaires :

- L'environnement de démonstration, utilisé avec le client, n'apparaît
  pas sur le schéma d'infrastructure (questionnaire Dev p. 5, schéma
  p. 8).
- Le niveau déclaré en PostgreSQL est « moyen » dans les deux équipes
  (p. 4 et p. 6).
- Le pôle Qualité et Amélioration continue n'apparaît dans aucun des
  cycles décrits (p. 2, p. 5, p. 7, p. 9).
- L'outil de supervision de la production n'est pas nommé (schéma p. 8).

## 6. Recommandations stratégiques

Les cinq axes répondent aux besoins de la section 5 ; l'annexe A
détaille les alternatives, les coûts et les sources. L'architecture et
la migration relèvent des spécifications techniques.

### 6.1 Axes d'amélioration prioritaires

La colonne « Appuis » applique la matrice TOWS (Weihrich, 1982) : chaque
axe s'appuie sur des forces (S) et des opportunités (O) pour réduire des
faiblesses (W) et des menaces (T).

| Priorité | Axe | Répond à | Appuis | Impact attendu |
|---|---|---|---|---|
| 1 | **A1** Intégrer la sécurité dans la chaîne | P1 : W5, W7, W8 ; T1, T2, T3 | S3, O2, O3 | Failles détectées avant la production, suivies jusqu'à correction |
| 2 | **A2** Automatiser la construction et l'identification des images | P2 : W1, W2 ; T4 | S1, O1 | Plus d'image construite sur un poste ni de mauvaise version déployée |
| 3 | **A3** Automatiser les tests et la mise en production | P3 : W4, W6 ; T6 | S2, S4, S5, O5 | Tests rejoués à chaque modification, mise en production sans coupure |
| 4 | **A4** Remplacer les e-mails par des alertes et des tickets | P4 : W3 | S7, O4 | Alertes et retours tracés, reçus par la bonne personne |
| 5 | **A5** Garantir la reprise d'activité et partager les savoirs | P4 : W9 ; T5 ; W10, T7 | S2, S4 | Données restaurables dans un délai connu, savoirs écrits |

**Priorité et ordre de démarrage.** La priorité suit le niveau des
constats (section 5) ; l'ordre de démarrage suit les dépendances. A2
commence en premier, car les contrôles de A1 et les tests de A3
s'exécutent dans la chaîne qu'il crée. La vérification des sauvegardes
existantes (A5) commence aussi dès le début : elle ne dépend de rien, et
W10 est de niveau élevé.

### 6.2 Solutions proposées par axe

**A1 – Intégrer la sécurité dans la chaîne**

- **Trivy**, déjà utilisé, est lancé à chaque construction et bloque les
  failles critiques ; sa version est figée par son digest (T3).
- **Semgrep** analyse le code PHP et TypeScript (SAST).
- **Gitleaks** détecte les secrets dans le code ; ceux-ci sont rangés
  dans les secrets chiffrés de GitHub et dans Ansible Vault.
- **Dependabot** propose les mises à jour Composer et NPM (SCA).
- **Dependency-Track** inventorie les composants de chaque version (SBOM)
  et suit leurs failles, avec alerte par e-mail et ticket.

Chaque personne et chaque étape ne reçoivent que les droits nécessaires,
avec un compte nominatif sur chaque service.

**A2 – Automatiser la construction et l'identification des images**

- **GitHub Actions** construit les images à chaque modification ; un
  runner auto-hébergé déploie avec Ansible. Les dépôts sont à placer sur
  GitHub (seul « Git » est cité, p. 4).
- **Nommage automatique** : version et identifiant du commit ; plus
  aucun tag saisi à la main.
- **Hadolint** vérifie les Dockerfile ; **Cosign** signe chaque image, et
  la signature est vérifiée avant le déploiement.
- Seule la chaîne écrit dans le registre.

**A3 – Automatiser les tests et la mise en production**

| Famille de tests | Solution | Moment |
|---|---|---|
| Unitaires, intégration, static analysis | PHPUnit, Jest, PHPStan, ESLint, Semgrep, ShellCheck | Chaque modification |
| Infrastructure | Molecule et TestInfra, sur tous les rôles Ansible | Chaque modification de l'infrastructure |
| Bout en bout, sécurité en fonctionnement | Cypress, ZAP | Préproduction |
| Charge | k6, depuis une autre machine que celle testée | Avant une version importante |
| Après déploiement | Smoke test par Ansible, Uptime Kuma | Chaque mise en production |
| Restauration | pgBackRest, sur un volume représentatif | Régulièrement (A5) |

La chaîne met en production avec Ansible, sans coupure : la nouvelle
version démarre à côté de l'ancienne, le trafic ne bascule qu'après le
smoke test, sinon la version précédente est redéployée. Seule la
branche principale, relue et approuvée, est déployable ; la date reste
fixée avec le client. Les évolutions du schéma de la base doivent rester
compatibles avec la version précédente, pour qu'un rollback
n'oblige pas à restaurer la base (non décrit dans les documents : à
vérifier avec les Dev). Les précisions sur la charge, la restauration et
les rôles Ansible viennent de retours d'expérience (section 2.1).

**A4 – Remplacer les e-mails par des alertes et des tickets automatiques**

- **VictoriaMetrics, Grafana et Alertmanager** déclenchent les alertes,
  en complément de l'outil actuel, non nommé (p. 8), ou à sa place ;
  **GlitchTip** regroupe les erreurs de l'application ; **Uptime Kuma**
  vérifie la disponibilité depuis l'extérieur.
- Chaque alerte part par e-mail, en notification sur téléphone et
  ordinateur (**ntfy**) et en ticket **Jira**, avec le lien vers sa
  procédure (A5) ; **PagerDuty** est une option si un on-call est mis en place. Les
  retours entre équipes passent aussi par Jira.
- Ces outils sont hébergés hors du serveur de production, pour qu'une
  panne de celui-ci ne coupe pas aussi les alertes.

**A5 – Garantir la reprise d'activité et partager les savoirs**

- **Plan de reprise d'activité (PRA)** : **pgBackRest** sauvegarde la
  base selon la règle 3-2-1 de la CNIL (trois copies, deux supports, une
  hors ligne), dont une copie chiffrée, illisible par l'hébergeur, dans
  un stockage distant en Europe. Ce qui est décrit en code se reconstruit
  (serveurs par Ansible, images par la chaîne) ; le reste se sauvegarde
  (base, clés des secrets).
- La direction fixe la durée maximale d'interruption acceptable (DMIA)
  et la perte de données maximale admissible (PDMA), notions du guide du
  SGDSN ; restauration et exercices de reprise réguliers, recommandés par
  la CNIL, mesurent la durée réelle. Hypothèse à vérifier : la
  préproduction « iso-production » pourrait servir de secours (capacité
  non documentée).
- **Base documentaire** dans le dépôt, relue comme le code : déploiement
  et rollback, une procédure par alerte, PRA, décisions techniques,
  guide d'arrivée. Elle remplace la procédure envoyée par e-mail à chaque
  livraison (Dev p. 5, Ops p. 7). **Confluence** est une option pour la
  documentation générale, portée par le pôle Qualité.

### 6.3 Justification des orientations

**Alignement.** Chaque axe répond à un besoin de la section 5 (tableau
6.1) ; ensemble, ils couvrent sept des dix risques de l'OWASP Top 10
CI/CD :

| Risque OWASP Top 10 CI/CD | Constat chez StarSail | Réponse |
|---|---|---|
| CICD-SEC-1 · contrôle du flux | Contrôles manuels, non imposés (W4, W6) | Branche protégée et relue (A3) |
| CICD-SEC-2 · identités et accès | Les Dev envoient leurs images (W7) | Seule la chaîne écrit dans le registre (A2) |
| CICD-SEC-3 · dépendances | Non contrôlées (W7), Trivy piégé (T3) | Dependabot, outils figés (A1) |
| CICD-SEC-6 · secrets | Gestion non prouvée (W7) | Gitleaks, secrets chiffrés (A1) |
| CICD-SEC-8 · services tiers | Nouveaux services (GitHub, Jira) | Comptes nominatifs, droits minimaux (A1) |
| CICD-SEC-9 · intégrité des artefacts | Images faites sur les postes, non signées (W1, W7) | Chaîne et Cosign (A2) |
| CICD-SEC-10 · visibilité | Trivy non suivi, e-mails (W5, W3) | Dependency-Track, alertes, tickets (A1, A4) |

Les trois autres risques naissent de la nouvelle chaîne : code piégé
exécuté (CICD-SEC-4), droits trop larges (CICD-SEC-5), configuration non
sécurisée (CICD-SEC-7). Sa configuration est donc relue comme le code et
analysée par **zizmor** et **actionlint**, avec des droits minimaux. Le
risque A03 de l'OWASP Top 10:2025 (T3) est traité par A1 et A2.

**Faisabilité.** Les solutions prolongent ce que les équipes utilisent
(Docker, Ansible, Trivy, PHPUnit), avec des outils gratuits ou open
source et une mise en place progressive. Seul abonnement : GitHub Team,
environ 22 € (24 $) par mois pour six membres, nécessaire pour protéger
une branche d'un dépôt privé ; à prévoir aussi une machine pour les
outils auto-hébergés et un stockage distant des sauvegardes.

**Impact attendu.** Chaque axe a un résultat mesurable : failles
critiques en production (A1), part des images construites par la chaîne
(A2), fréquence, délai et taux d'échec des mises en production (A3),
délai de prise en charge d'une alerte (A4), durée réelle d'une reprise
(A5) ; ceux de A3 font partie des cinq indicateurs DORA (O3). Faute de
mesure dans les
documents, les valeurs actuelles seront relevées avant tout changement,
et les cibles fixées dans les spécifications techniques.

**Évolutions.** Kubernetes (K3s), demandé par les Ops, puis GitOps
(Argo CD ou Flux), quand les tests de charge auront mesuré le besoin ;
c'est aussi le moment d'étudier l'hébergement (serveurs actuels ou cloud
européen, décrit avec OpenTofu), en tenant compte du RGPD, StarMap
traitant la position de ses utilisateurs, et de la réversibilité.
Viennent ensuite un plan de continuité d'activité (PCA) avec un second
serveur, SonarQube Community Build (Cloud en option), OpenBao pour les
secrets, et MLflow et Evidently pour le modèle d'IA, hors périmètre.

## Conclusion

L'audit montre des équipes compétentes et un socle technique sain,
freinés par une chaîne de livraison manuelle et des échanges par
e-mail. Les risques les plus urgents touchent la sécurité (failles en
production, images non signées) et la reprise après une panne (aucune
sauvegarde décrite, un seul serveur de production). Les cinq axes
s'appuient sur l'existant et se mettent en place progressivement.
Prochaine étape : les spécifications techniques du pipeline modernisé,
qui préciseront l'architecture cible (diagramme TO-BE), les choix
d'outils, le plan de migration par phases avec son rollback, et
les indicateurs avec leur valeur actuelle et leur cible.

## Annexes

### Annexe A – Tableau de veille technologique

Le tableau de veille est fourni à part (livrable 2,
[fichier XLSX](../veille/tableau-de-veille.xlsx)) : 46 outils en dix
catégories, comparés sur 18 critères, avec leur verdict et leurs
sources. Sa feuille « Méthode et légende » explique les critères, les
verdicts, le budget et les familles de licences.

### Annexe B – Glossaire

| Terme | Définition |
|---|---|
| Artefact | Produit de la construction du code ; ici, l'image Docker. |
| AS-IS, TO-BE | Fonctionnement actuel (« tel quel ») et fonctionnement visé. |
| CI/CD | *Continuous Integration / Continuous Delivery* : chaîne automatique qui construit, teste et livre chaque modification du code. |
| CVE | *Common Vulnerabilities and Exposures* : identifiant public d'une faille de sécurité connue. |
| DevSecOps | Pratiques qui intègrent la sécurité à chaque étape de la chaîne DevOps. |
| Digest | Identifiant calculé à partir du contenu d'une image : il change si un seul octet change, contrairement à un tag. |
| DMIA, PDMA | Durée maximale d'interruption acceptable ; perte de données maximale admissible (guide du SGDSN). |
| DORA | *DevOps Research and Assessment* : programme de recherche qui définit cinq indicateurs de la livraison logicielle (délai entre une modification et sa mise en production, fréquence des déploiements, taux d'échec, temps de rétablissement après un déploiement raté, part des déploiements imprévus dus à un incident). |
| GitOps | Déploiement piloté par un dépôt Git qui décrit l'état voulu ; un outil aligne l'infrastructure sur ce dépôt. |
| On-call | Permanence : une personne joignable en dehors des heures de travail pour traiter les alertes. |
| OWASP | *Open Worldwide Application Security Project* : fondation qui publie des référentiels de sécurité, dont les « Top 10 ». |
| PRA, PCA | Plan de reprise d'activité (redémarrer après un incident) ; plan de continuité d'activité (continuer pendant l'incident). |
| Pull request | Proposition de modification du code, relue et approuvée avant d'être intégrée. |
| Registre | Serveur qui stocke les images Docker. |
| RGPD | Règlement général sur la protection des données (règlement européen 2016/679). |
| Rollback | Retour à la version précédente après un échec. |
| Runner | Machine qui exécute les étapes de la chaîne CI/CD. |
| SAST | *Static Application Security Testing* : analyse de sécurité du code source, sans l'exécuter. |
| SBOM | *Software Bill of Materials* : inventaire des composants d'un logiciel. |
| SCA | *Software Composition Analysis* : analyse des dépendances et de leurs failles connues. |
| Smoke test | Test rapide, juste après un déploiement, qui vérifie que l'application répond. |
| SWOT, TOWS | Forces, faiblesses, opportunités, menaces ; la matrice TOWS croise ces cases pour en tirer des stratégies. |
| Tag | Nom qui identifie la version d'une image Docker ; il peut être déplacé, contrairement au digest. |

### Annexe C – Sources et références

**Documents fournis**

- « Projet StarMap – Équipes et processus DevOps actuels » :
  présentation, questionnaires Dev et Ops, schéma d'infrastructure,
  cycle DevOps.
- Modèle « Rapport d'audit et diagnostic ».

**Référentiels et guides** (consultés du 17 au 18/11/2026)

- OWASP Top 10:2025, A03 Software Supply Chain Failures :
  <https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/>
- OWASP Top 10 CI/CD Security Risks :
  <https://owasp.org/www-project-top-10-ci-cd-security-risks/>
- DORA, « DORA's software delivery performance metrics » :
  <https://dora.dev/guides/dora-metrics/>
- SGDSN, *Guide pour réaliser un plan de continuité d'activité*, 2013 :
  <https://armement.defense.gouv.fr/sites/default/files/2022-04/20130612_NP_SGDSN_guide_pca.pdf>
- CNIL, « Sauvegarder » : <https://www.cnil.fr/fr/securite-sauvegarder> ;
  « Prévoir la continuité et la reprise d'activité » :
  <https://cnil.fr/fr/securite-prevoir-la-continuite-et-la-reprise-dactivite>
- RGPD, article 4 (CNIL) :
  <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre1>
- H. Weihrich, « The TOWS Matrix – A Tool for Situational Analysis »,
  *Long Range Planning*, vol. 15, n° 2, 1982, p. 54-66.

**Faits datés**

- Fins de support (endoflife.date, consulté le 17/11/2026) :
  <https://endoflife.date/php>, <https://endoflife.date/postgresql>,
  <https://endoflife.date/debian>, <https://endoflife.date/symfony>
- Compromission de Trivy : CVE-2026-33634,
  <https://www.cve.org/CVERecord?id=CVE-2026-33634> ; avis
  GHSA-69fq-xp46-6x23,
  <https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23>
- Taux de change de la BCE du 17/11/2026 : <https://data.ecb.europa.eu/>

**Outils** : la documentation officielle et la page de prix de chaque
outil sont citées dans la colonne « Sources » du tableau de veille
(annexe A), consultées les 18 et 19/11/2026.

**Retours d'expérience de l'auditeur** : projets DataShare
(<https://github.com/yohanbouchet/datashare>) et Orion
(<https://github.com/yohanbouchet/orion>).
