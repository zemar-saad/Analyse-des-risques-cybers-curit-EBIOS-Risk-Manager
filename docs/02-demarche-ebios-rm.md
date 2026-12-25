# 2. Démarche EBIOS Risk Manager

Le projet s'organise autour des cinq ateliers de la méthode EBIOS Risk Manager. Cette page résume le travail présenté dans le rapport source.

## Atelier 1 – Cadrage et socle de sécurité

Le périmètre fonctionnel est défini autour des services universitaires étudiés. Les biens essentiels et les biens supports sont recensés. Une échelle de gravité est utilisée pour qualifier les conséquences des événements redoutés.

**Résultat attendu :** disposer d'une base commune pour comprendre ce qui doit être protégé et les impacts à éviter.

## Atelier 2 – Sources de risque

Le rapport recense des sources de risque internes et externes, avec des comportements malveillants ou non malveillants. Il prend notamment en compte les étudiants, le personnel et des entités externes.

Les exemples d'actions étudiées comprennent le vol ou la suppression de données, la modification non autorisée d'informations, les erreurs de saisie, les oublis de déconnexion et le partage involontaire d'informations sensibles.

## Atelier 3 – Scénarios stratégiques

Les scénarios stratégiques rapprochent des événements redoutés et des sources de risque. Ils décrivent les conséquences possibles pour les données et les services : perte de données, divulgation, altération d'informations ou interruption de la plateforme.

**Point d'attention :** dans une analyse EBIOS RM approfondie, les objectifs visés par les sources de risque et les dépendances de l'écosystème doivent être explicités et justifiés. Le rapport constitue ici une première formalisation, qui gagnerait à être complétée.

## Atelier 4 – Scénarios opérationnels

Le rapport décrit des modes opératoires susceptibles d'affecter les biens supports. Les exemples couvrent notamment :
- attaques applicatives et requêtes non autorisées ;
- compromission de comptes et usurpation d'identité ;
- phishing et ingénierie sociale ;
- vulnérabilités de formulaires, XSS ou CSRF ;
- compromission d'API ;
- mauvaise configuration des permissions ;
- ransomware, panne matérielle et interruption électrique ;
- fuite accidentelle ou exposition de supports de stockage.

Une échelle de vraisemblance est utilisée pour apprécier les scénarios.

## Atelier 5 – Traitement du risque

Des mesures sont proposées pour réduire les risques : contrôle d'accès, authentification renforcée, journalisation, protection réseau et applicative, sauvegardes, chiffrement, sensibilisation et surveillance.

Le rapport associe également des responsables et examine certaines contraintes de mise en œuvre.

**Point d'attention :** pour rendre le traitement pleinement exploitable, chaque mesure devrait être reliée à un scénario précis, à un responsable désigné, à une échéance, à un indicateur de suivi et à une estimation du risque résiduel.

## Logique générale retenue

La démarche permet de passer :
1. de la compréhension du périmètre métier ;
2. à l'identification des événements pouvant nuire aux activités ;
3. à la construction de scénarios de menace ;
4. puis à la proposition de mesures de réduction du risque.

L'intérêt principal est de ne pas limiter l'analyse à une liste de vulnérabilités techniques : les risques sont examinés en fonction de leurs conséquences sur les services et les informations de l'organisation.
