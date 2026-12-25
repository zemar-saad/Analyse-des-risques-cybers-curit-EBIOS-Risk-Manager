# 1. Contexte et périmètre

## Contexte métier

Le projet porte sur un environnement numérique universitaire désigné dans le rapport par les noms PROGRES et WEBETU. Le document présente WEBETU comme une application mobile donnant accès à des informations et services universitaires, et décrit également des fonctions de gestion administrative associées à PROGRES.

Le périmètre fonctionnel retenu dans l'étude couvre notamment :
- l'inscription des étudiants ;
- la gestion et la consultation des notes ;
- les paiements électroniques et services administratifs ;
- les accès aux services depuis des interfaces web et mobiles.

> **Précaution :** le cas d'étude s'appuie sur un contexte réel de système universitaire. Le travail réalisé reste une étude académique fondée sur les informations disponibles dans le projet ; il ne constitue pas une évaluation technique menée sur l'infrastructure de production.

## Biens essentiels

Le rapport identifie notamment :
- données personnelles, académiques et administratives des étudiants ;
- données du personnel ;
- attestations, diplômes et documents administratifs ;
- notes et résultats de concours.

Ces informations soutiennent des activités importantes : inscription, suivi académique, délivrance de documents et gestion administrative.

## Biens supports

Les supports considérés comprennent :
- serveurs et hébergement ;
- infrastructure réseau ;
- matériel bureautique et postes utilisateurs ;
- application web ;
- application mobile et API associées.

## Événements redoutés

Les événements redoutés examinés incluent la perte ou le vol de données, l'altération des notes et informations, l'indisponibilité de la plateforme, l'usurpation d'identité, les fraudes liées aux paiements, la falsification de documents, le chiffrement malveillant et la divulgation involontaire d'identifiants.

## Enjeux de sécurité

L'étude met en évidence les trois objectifs fondamentaux :
- **Confidentialité :** empêcher l'accès ou la divulgation non autorisés des informations.
- **Intégrité :** préserver l'exactitude des données, notamment les notes et documents administratifs.
- **Disponibilité :** maintenir l'accès aux services universitaires essentiels.
