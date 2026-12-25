# Analyse des risques cybersécurité – EBIOS Risk Manager

> **Projet académique collectif · Master 1 ISII · 2024–2025**  
> **Cas d’étude :** plateforme universitaire PROGRES / application WEBETU  
> **Méthode :** EBIOS Risk Manager (EBIOS RM)

## Présentation

Comment protéger une plateforme universitaire qui participe à la gestion des inscriptions, des données étudiantes, des résultats académiques et de services administratifs ?

Dans ce projet collectif, nous avons étudié les risques de cybersécurité associés à l'environnement universitaire PROGRES / WEBETU. L'objectif était de comprendre quels événements pourraient perturber les services ou compromettre les informations, puis de proposer des mesures de sécurité et de continuité adaptées.

Nous avons suivi la démarche EBIOS Risk Manager pour structurer l'analyse : définir le périmètre, identifier les informations et composants importants, examiner les sources de risque, construire des scénarios de menace et proposer des mesures de traitement.

**Ce que ce travail apporte à une organisation :** une vision structurée des risques qui relie les menaces techniques aux impacts métier. Cette démarche aide à discuter des priorités de sécurité, à justifier les mesures à mettre en place et à préparer la continuité des services essentiels.

## Ma contribution et le cadre du travail

Le projet a été réalisé en groupe. Les travaux et livrables présentés dans ce dépôt sont issus d'une réalisation collective ; ils ne doivent pas être interprétés comme une production individuelle intégrale.

Le travail combinait :
- une étude de la démarche et de ses concepts ;
- une mise en pratique sur un cas réel de système universitaire, à partir des informations et hypothèses disponibles dans le cadre académique ;
- la production collective d'une analyse des risques, de propositions de règles de sécurité et de mesures de continuité.

Les contributions individuelles précises n'étant pas isolées dans le rapport final, ce dépôt décrit le travail collectif sans attribuer artificiellement chaque tableau ou recommandation à une seule personne.

## Périmètre étudié

Le rapport examine notamment les activités suivantes :
- inscriptions des étudiants ;
- gestion et consultation des résultats académiques ;
- paiements et services administratifs associés ;
- accès via les interfaces web et mobile.

Les biens essentiels identifiés comprennent notamment les données des étudiants et du personnel, les notes, les attestations et les résultats de concours. Les biens supports étudiés incluent les serveurs, le réseau, les postes de travail, l'application web, l'application mobile et les services associés.

## Démarche suivie

| Atelier | Travail réalisé |
|---|---|
| 1 – Cadrage et socle de sécurité | Définition du périmètre, identification des biens essentiels et supports, échelle de gravité et événements redoutés. |
| 2 – Sources de risque | Identification de sources internes et externes, malveillantes ou non malveillantes. |
| 3 – Scénarios stratégiques | Mise en relation des événements redoutés et de sources de risque, avec description des impacts possibles. |
| 4 – Scénarios opérationnels | Étude de modes opératoires et estimation de leur vraisemblance. |
| 5 – Traitement du risque | Proposition de mesures de sécurité, identification de responsables et examen des contraintes de mise en œuvre. |

Le projet comprend également une proposition de politique de sécurité des systèmes d'information (PSSI) et des mesures de continuité d'activité (PCA).

Pour une présentation détaillée des travaux et des points de vigilance, consulter [`docs/`](docs/).

## Principaux risques examinés

Les scénarios abordés couvrent notamment :
- perte, vol ou altération de données ;
- indisponibilité de la plateforme ;
- chiffrement malveillant des données ;
- usurpation d'identité et abus de privilèges ;
- compromission d'API et vulnérabilités applicatives ;
- erreurs humaines, fuite accidentelle et défauts de configuration ;
- panne matérielle ou interruption de services d'infrastructure.

## Compétences mobilisées

- Gestion et analyse des risques cybersécurité ;
- identification des biens essentiels et des biens supports ;
- analyse des sources de risque et des événements redoutés ;
- construction de scénarios stratégiques et opérationnels ;
- appréciation de la gravité et de la vraisemblance ;
- proposition et priorisation de mesures de sécurité ;
- sensibilisation aux enjeux de gouvernance, PSSI et continuité d'activité.

## Limites et précautions d'interprétation

Ce dépôt présente un **travail académique**, et non un audit de sécurité officiel de PROGRES ou de WEBETU. L'analyse repose sur le périmètre, les informations et les hypothèses du projet. Elle n'a pas été validée par l'exploitant du système ni par ses responsables métier ou techniques.

Le rapport initial contient des éléments qui mériteraient d'être approfondis dans une analyse professionnelle : justification des niveaux de risque, cohérence des scénarios entre ateliers, validation des mesures par les parties prenantes, évaluation du risque résiduel et définition d'objectifs mesurables de continuité (RTO/RPO). Ces limites sont explicitées dans [`docs/04-limites-et-pistes-damelioration.md`](docs/04-limites-et-pistes-damelioration.md).

## Structure du dépôt

```text
ebios-rm-progres/
├── README.md
├── CONTRIBUTIONS.md
├── .gitignore
├── docs/
│   ├── 01-contexte-et-perimetre.md
│   ├── 02-demarche-ebios-rm.md
│   ├── 03-pssi-et-continuite.md
│   └── 04-limites-et-pistes-damelioration.md
└── livrables/
    └── README.md
```

## Références

- ANSSI – [EBIOS Risk Manager](https://cyber.gouv.fr/la-methode-ebios-risk-manager)
- ANSSI – ressources et publications relatives à la gestion des risques.

---

**Langue :** français  
**Type :** projet académique collectif
