---
title: API d’apprentissage externes Adobe Learning Manager - Guide du développeur
description: Capture de l’apprentissage terminé en dehors de Adobe Learning Manager et aide les élèves à gérer leurs envois.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# API d’apprentissage externe Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Intégrer l’apprentissage terminé en dehors de Adobe Learning Manager dans l’historique de soumission de l’apprentissage externe d’un élève. Utilisez ces API pour lire les champs de soumission du compte, capturer une expérience d&#39;apprentissage externe et afficher à l&#39;élève son statut de soumission et de révision.

Ce guide couvre cinq opérations d’API d’apprentissage externe. Tous les cinq utilisent l’accès d’élève et opèrent dans le compte de l’élève connecté. Les responsabilités de configuration administrative et de révision ne font pas de ces points de terminaison des API d’administration.

**Avant de commencer :** enregistrez votre application et obtenez les autorisations d&#39;élève requises. Utiliser un compte de test pour créer ou mettre à jour les envois. Les exemples d’ID, d’UUID, de noms, d’horodatages et d’URL sont fournis à titre indicatif ; remplacez-les par les valeurs du compte. Les exemples ne garantissent pas le succès avec des valeurs d’exemple ou une configuration de champ différente.

[Choisissez votre référence API Swagger régionale](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration et d’intégration](#admin-and-integration-setup-dependencies)
4. [Authentification, zones géographiques, confidentialité et sécurité en écriture](#authentication-regions-privacy-and-write-safety)
5. [Conventions, pagination et prise en charge de l’inclusion](#conventions-pagination-and-include-support)
6. [Champs de ressources et valeurs autorisées](#resource-fields-and-allowed-values)
7. [Point de terminaison 1 : GET /externalLearningSettings](#endpoint-1)
8. [Point de terminaison 2 : GET /externalLearnings](#endpoint-2)
9. [Point de terminaison 3 : POST /externalLearnings](#endpoint-3)
10. [Point de terminaison 4 : GET /externalLearnings/{id}](#endpoint-4)
11. [Point de terminaison 5 : PUT /externalLearnings/{id}](#endpoint-5)
12. [Résolution des erreurs](#troubleshoot-errors)
13. [Notes d’utilisation importantes](#important-usage-notes)
14. [Création de workflows communs](#build-common-workflows)
15. [Préparation pour le lancement](#prepare-for-launch)
16. [FAQ](#faq)
17. [Ressources supplémentaires](#17-additional-resources)

## Portée et mappage des ressources

La famille d&#39;API **apprentissage externe** prend en charge les envois d&#39;un élève. Elle est distincte de l’enregistrement des utilisateurs externes et des opérations d’inscription ou de progression pour les formations dispensées via Adobe Learning Manager.

| Ressource ou tâche | Ce qu’elle représente | Pris en charge ici |
| --- | --- | --- |
| Paramètres d’apprentissage externes | État activé et définitions du compte pour les champs d’envoi principaux et personnalisés | Lire |
| Soumission d’apprentissage externe | Champs soumis par un élève, URL de pièce jointe facultative et informations de révision | Répertorier, créer, lire, mettre à jour en attente |
| Définition du champ | ID d’un champ, libellé, type, état activé, état requis et toute option déroulante | Lire dans les paramètres |
| Réponse du champ | Une réponse avec un ID, un type facultatif et une valeur | Envoyer dans une soumission |
| Réviseur | Utilisateur qui a révisé une soumission, lorsque la liaison est disponible | Liaison en lecture ; recherche d’utilisateur autorisé séparément |
| Modifications de l&#39;approbation, du rejet ou des paramètres | Administration de compte et tâches de révision | Aucune opération d’écriture dans cette famille d’API publique |

### Terminologie importante

- Le terme **Apprentissage externe** désigne une expérience d’apprentissage soumise par le biais de cette famille. Il ne s’agit pas d’un utilisateur externe ou d’un profil d’enregistrement externe.
- **Envoi** est la ressource principale, avec le type JSON `externalLearning`. Une soumission nouvellement créée est en attente de révision et n&#39;est pas automatiquement approuvée.
- **Les paramètres** utilisent le type JSON `externalLearningSettings`. L’ID de ressource des paramètres identifie le compte ; il ne s’agit pas d’un ID d’envoi.
- **Le champ principal** est un champ d&#39;envoi défini par la plateforme. **Le champ personnalisé** est un champ défini par le compte. Utilisez les définitions renvoyées pour le compte plutôt que de supposer que chaque champ est activé.
- **Le type de champ** décrit une valeur de réponse, telle que `TEXT` ou `DROPDOWN`. Il ne s&#39;agit pas d&#39;un type de ressource associée JSON:API.
- Le terme **contexte de l’élève** désigne un élève inscrit authentifié utilisant son propre accès. Une personne qui a également un rôle d’administrateur ou de responsable a toujours besoin d’un jeton de contexte d’élève pour ces appels.

### Où obtenir des identifiants

| Identifiant utilisé ou affiché | Obtenez-le auprès de | Où le lire ? | Comment l’utiliser |
| --- | --- | --- | --- |
| ID de soumission | `POST /externalLearnings` ou `GET /externalLearnings` | Création `data.id` ou liste `data[].id` | Utiliser inchangé dans `GET` ou `PUT /externalLearnings/{id}` |
| Paramètres/ID de compte | `GET /externalLearningSettings` | `data.id` | Identifiez les paramètres renvoyés ; il n’existe aucun paramètre ID de compte pour ces cinq opérations |
| ID de champ principal ou personnalisé | `GET /externalLearningSettings` | `data.attributes.coreFields[].id` ou `data.attributes.customFields[].id` | Envoyer en tant que réponse sur `id` ; ne pas générer un nouvel UUID |
| ID de l’option de liste déroulante | `GET /externalLearningSettings` | La définition sélectionnée est `options[].option_id` | Envoyer en tant que `value` de cette réponse déroulante, et non son libellé |
| ID utilisateur de l’élève actuel | `GET /user`, avec `learner:read` | `data.id` | Confirmez le contexte d’élève du jeton ; il ne s’agit pas d’un paramètre de ciblage pour ces envois |
| ID utilisateur du réviseur | `GET /externalLearnings/{id}` | `data.relationships.reviewerUserId.data.id` lorsqu&#39;il est renvoyé | Utiliser dans un `GET /users/{id}` autorisé séparément ; la visibilité de l&#39;utilisateur s&#39;applique toujours |

Traitez tous les ID comme des chaînes et conservez-les exactement. Les UUID et les ID numériques dans les exemples sont des valeurs factices, pas des ID à utiliser dans une demande de production.

## Référence rapide et matrice des rôles

Tous les chemins sont relatifs à l’hôte régional du compte, suivis de **/primeapi/v2**. Les noms de chemin et de champ sont sensibles à la casse.

| # | Opération | Objectif | Autorisation de l’élève | Contexte d’administration | Réponse réussie |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | Lire la configuration d’envoi du compte | `learner:read` | Non pris en charge | 200, une ressource de paramètres |
| 2 | `GET /externalLearnings` | Répertorier les envois de l’élève connecté | `learner:read` | Non pris en charge | 200, tableau de ressources |
| 3 | `POST /externalLearnings` | Créer une soumission pour l’élève connecté | `learner:write` | Non pris en charge | **201 Créé**, une soumission |
| 4 | `GET /externalLearnings/{id}` | Lire la propre soumission de l’élève | `learner:read` | Non pris en charge | 200, une soumission |
| 5 | `PUT /externalLearnings/{id}` | Mettre à jour l’envoi en attente de l’élève | `learner:write` | Non pris en charge | 200, une soumission |

La référence API répertorie **15 demandes par minute** pour chaque opération prise en charge. Cette valeur est une étiquette d’information, et non la limite imposée (voir la note sur les limites de demande en haut de ce guide). Gardez le trafic de lecture et d&#39;écriture bien à l&#39;intérieur, respectez HTTP 429 et `Retry-After`, et gérez la réponse réelle renvoyée par le service.

**L’administrateur n’est pas un sur-ensemble de l’accès des élèves.** La sélection d’Admin dans la référence de l’API ou l’utilisation d’un jeton de contexte d’administration n’autorise pas cette famille. Il n&#39;existe aucune opération d&#39;approbation publique, de rejet, de suppression, de liste administrative ou de mise à jour des paramètres sous cette balise.

## Dépendances de configuration d’administration et d’intégration

### Préparation de l’application et du compte

1. **Administrateur d&#39;intégration :** ouvrez **Applications**, enregistrez l&#39;application et sélectionnez les autorisations d&#39;élève nécessaires au workflow. La lecture des paramètres et la vérification des envois nécessitent `learner:read` ; la création ou la mise à jour nécessite `learner:write`. Un workflow qui effectue ces deux tâches nécessite les deux octrois.
2. **Administrateur :** vérifiez que l&#39;apprentissage externe est disponible pour le compte et passez en revue les paramètres d&#39;apprentissage externe du compte. Décidez quels champs sont activés et obligatoires, y compris le champ de pièce jointe et les options déroulantes.
3. **Développeur :** lisez `GET /externalLearningSettings` avec le jeton de l&#39;élève. Générez le formulaire d&#39;envoi à partir de `coreFields` et `customFields`, y compris le champ renvoyé et les ID d&#39;option.
4. **Élève :** Envoyez sa propre expérience d&#39;apprentissage dans son propre contexte d&#39;élève inscrit. N’utilisez pas de jeton d’élève partagé pour plusieurs personnes.
5. **Responsable ou réviseur désigné :** révisez les envois via le workflow de révision du compte. Ces cinq opérations publiques n&#39;effectuent pas cet examen.
6. **Développeur :** lisez l&#39;envoi ultérieurement pour afficher son statut actuel et les informations de révision disponibles.

### Mappage de dépendance de configuration à API

| Propriétaire ou paramètre | Impact de l’API | Éléments à vérifier |
| --- | --- | --- |
| Administrateur d’intégration : autorisations d’application et d’élève | Accès aux lectures et écritures prises en charge | Autorisations de lecture/écriture de l’élève de l’application et contexte d’élève effectif du jeton |
| Administrateur : état apprentissage externe activé | Les nouvelles soumissions nécessitent l’activation de la fonctionnalité | `GET /externalLearningSettings` et les paramètres d’apprentissage externe du compte |
| Administrateur : champs activés et obligatoires | ID de champ acceptés, réponses requises et tableau de mises à jour complet | Définitions `coreFields` et `customFields` actuelles |
| Administrateur : options déroulantes | Valeurs de réponse déroulante acceptées | `options[].option_id` actuel ; les libellés sont du texte d&#39;affichage |
| Administrateur : champ Pièces jointes | Indique si une nouvelle URL est acceptée et si sa création en nécessite une | Valeurs `enabled` et `mandatory` de la définition `attachments` |
| Élève et réviseur : état de la soumission | Les envois en attente peuvent être modifiés ; les envois approuvés et rejetés ne le peuvent pas | L&#39;envoi est `attributes.status` |
| Auteur | Aucun prérequis de création de cours ni aucune autorisation personnalisée pour cette famille | Ne modifiez pas la publication du cours, les modules ou les notes pour corriger une demande d’apprentissage externe |

### Responsabilités de l’interface utilisateur et de l’API

L’administration du compte détermine la configuration des champs, tandis que les API des élèves lisent cette configuration et gèrent les envois des élèves. Configurez les paramètres via le workflow d&#39;administration pris en charge, et non via un appel `PUT /externalLearningSettings` inventé.

Un jeton API n’accorde pas l’autorité de révision simplement parce que son propriétaire est un responsable dans l’interface utilisateur. De même, un auteur ne peut pas remplacer les restrictions de propriété de la soumission ou de l’état de révision. Vérifier le contexte actuel de l&#39;élève et la soumission actuelle avant une écriture.

## Authentification, zones géographiques, confidentialité et sécurité en écriture

Les portées OAuth sont des octrois à une application ; il ne s’agit pas simplement des rôles répertoriés sur le profil d’une personne. Utilisez l’hôte régional attribué au compte pour les demandes d’autorisation et d’API. Les informations d’identification administratives ne doivent pas être exposées dans une application destinée aux élèves.

### Test dans la référence API Swagger

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Ouvrez la référence pour la région du compte. Dans **Sélectionner un rôle**, sélectionnez **Élève** pour cette famille. Le sélecteur de rôle modifie la référence affichée ; il n’accorde pas d’autorisations et ne modifie pas un jeton existant.
2. Sélectionnez **Autoriser** et autorisez l&#39;accès pour le compte et le contexte d&#39;élève correspondants. Demandez à l’administrateur d’intégration de confirmer les autorisations de l’application lorsque l’autorisation est insuffisante.
3. Développez **apprentissage externe** et ouvrez une opération. Lisez les conditions d’autorisation et de paramètre associées. Commencez par les paramètres lus avant de créer une soumission.
4. Entrez les valeurs réelles du chemin d&#39;accès/de la requête. Pour POST ou PUT, collez un corps de demande JSON complet après avoir remplacé les exemples d’ID et de valeurs de champ et rempli les conditions préalables du compte.
5. Sélectionnez **Tester !**. Il envoie une vraie demande. Inspect **URL de demande**, la valeur **Curl** générée, l&#39;état et le corps de la réponse. Confirmez que l’URL de demande utilise l’hôte attribué au compte.
6. Supprimez les jetons d’accès, les informations de signature, les données personnelles et les URL de pièces jointes sensibles des URL de demande, de boucle et des réponses avant de les partager.

Utiliser un compte de test pour les écritures. N’envoyez pas de modification de production simplement pour vérifier qu’un exemple analyse.

L’administrateur d’intégration peut utiliser **Ressources pour les développeurs > Jetons d’accès pour le test et le développement** pour accéder au développement. Gardez les jetons de test privés et utilisez le flux OAuth pris en charge pour le workflow déployé de l’application.

### En-têtes de demande

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour les organismes JSON POST et PUT, envoyez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

les demandes de GET n&#39;ont **aucun corps**. Les deux mutations de cette famille utilisent des corps JSON ; il n’y a pas de mutation de requête uniquement pour les remplacer.

### Confidentialité et modifications sécurisées

- Utilisez ces API uniquement pour les workflows d’élèves enregistrés et authentifiés. N’exposez pas un jeton d’élève en tant que flux d’envoi anonyme ou partagé.
- Les envois, les pièces jointes, les commentaires de révision et les liens des réviseurs peuvent contenir des informations personnelles. Limitez l’accès, la journalisation et la rétention au workflow prévu.
- Un ID de réviseur n’est pas autorisé à afficher chaque champ du profil utilisateur de cette personne. Appliquez les règles de visibilité de l’API utilisateur autorisée séparément.
- Enregistrez la soumission et les champs prévus avant une écriture. Ces opérations ne fournissent pas de clé de prévention des doublons documentée ni de paramètre de mise à jour conditionnelle.
- Après un dépassement de délai ou une erreur incertaine, inspectez les envois de l’élève avant de répéter le POST. Une erreur peut se produire lors du renvoi d’une ressource après qu’une modification a déjà été apportée.
- Le PUT peut faire avancer `modifiedAt` même lorsqu&#39;aucune valeur de fond ne change. Évitez les écritures périodiques sans modification.

## Conventions, pagination et prise en charge de l’inclusion

### Navigation dans les ressources JSON

| Informations | Ressource unique | Liste |
| --- | --- | --- |
| Ressource principale | `data` | Chaque membre de `data[]` |
| Type de ressource et ID | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| Valeurs ordinaires | `data.attributes` | `data[index].attributes` |
| Réponses aux champs | `data.attributes.fields[]` | `attributes.fields[]` de chaque ressource |
| Liaison du réviseur | `data.relationships.reviewerUserId.data` lorsqu&#39;il est présent | Relation correspondante à chaque ressource lorsqu’elle est présente |
| Ressources connexes augmentées par : | Non pris en charge par cette famille | Non pris en charge par cette famille |
| Pagination | Non applicable aux détails/paramètres | Niveau supérieur `links.self` et `links.next` dans la liste d&#39;envoi |

Une réponse de champ comporte `id`, `type` facultatif et `value`. Faire correspondre son ID à la définition de champ de compte correspondante. Ne traitez pas ces entrées de réponse comme des ressources dans un tableau `included`.

Les attributs nuls ou la liaison du réviseur peuvent être omis. Un réviseur absent n’établit pas à lui seul qu’aucune révision n’a eu lieu : par exemple, une modification du cycle de vie d’un utilisateur peut supprimer les informations d’identification du réviseur. Utilisez l’état disponible et l’horodatage de révision.

### Pagination, tri et limites

Seul `GET /externalLearnings` est paginé.

| Paramètre ou contrôle | Comportement |
| --- | --- |
| `page[offset]` | 0 par défaut ; nombre entier non négatif inférieur à 5 000 |
| `page[limit]` | Valeur par défaut : 10 ; valeur maximale : 100 sans inclure ; utiliser une valeur positive |
| Limite supérieure | Refusé avec une erreur de limite de page, pas réduit en silence |
| Limite 0 | Accepté comme valeur numérique, mais peut produire un lien suivant non avancé ; ne l’utilisez pas pour les numérisations |
| Commande fixe | Modifié en premier ; ne dépend pas d’un ordre secondaire pour des horodatages identiques |
| `sort`, `filter`, `ids`, `page[cursor]` | Non pris en charge par cette liste |
| Limite de lots d’ID | Non applicable : il n’existe aucune requête par lots d’ID prise en charge |
| Inclure la profondeur | Non applicable : l’inclusion n’est pas prise en charge |

1. Commencez par `page[offset]=0&page[limit]=10` et aucun paramètre de requête non pris en charge.
2. Lire toutes les entrées de `data`, pas seulement la première entrée. Ne modifiez pas le format de page positif demandé.
3. Suivez `links.next` si disponible, après avoir vérifié qu&#39;il avance et reste sur l&#39;origine régionale approuvée et en dessous du plafond de décalage.
4. Arrêter sur un résultat vide ou en l&#39;absence de suite. Une dernière page complète peut toujours fournir un lien suivant qui renvoie un résultat vide.
5. Arrêtez-vous avant de demander un décalage supérieur ou égal à 5 000, même si un lien suivant pointe vers celui-ci. Ne remplacez pas le décalage par un curseur de fantaisie ou un lot d’ID.
6. Pour une numérisation ultérieure, démarrez une nouvelle séquence et comparez les enregistrements par type de ressource et par ID. Les envois peuvent se déplacer dans la liste lors de la modification ou de la révision, de sorte que la pagination décalée n&#39;est pas un instantané stable ou un point de contrôle de synchronisation durable.

Ne partez pas du principe que l&#39;historique complet de chaque utilisateur peut être récupéré au-delà du plafond de décalage à l&#39;aide de ces paramètres. Évitez les clés de requête non prises en charge : incluez la validation de la limite de page des modifications et une requête IDS peut supprimer la génération du lien suivant sans devenir un filtre pris en charge.

### Sélectionner les champs de réponse

La sélection commune des champs de réponse peut réduire les attributs renvoyés. Cela ne modifie pas les autorisations, ne sélectionne pas un autre élève et ne modifie pas les champs d’écriture acceptés.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

Utilisez `fields[externalLearningSettings]` pour la ressource de paramètres et `fields[externalLearning]` pour les réponses d&#39;envoi. Séparez les noms par des virgules et utilisez les noms exacts des ressources et des champs. Inclure `reviewerUserId` dans les noms sélectionnés lorsque sa liaison disponible est nécessaire. Les clés de ressource ou les noms de champ non valides peuvent renvoyer une erreur de sélection de champ 400.

### Inclure le support par opération et rôle

| Opération | Les élèves comprennent | Les administrateurs comprennent | Appel propre et alternative prise en charge |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | Non pris en charge | Opération non prise en charge | Lire les paramètres sans inclure ; les définitions sont des attributs |
| `GET /externalLearnings` | Non pris en charge | Opération non prise en charge | Lire la liste paginée sans inclure ; inspecter chaque ressource |
| `POST /externalLearnings` | Non pris en charge | Opération non prise en charge | Créer avec JSON ; utiliser l’ID de soumission renvoyé dans ses détails lus |
| `GET /externalLearnings/{id}` | Non pris en charge | Opération non prise en charge | Lisez les détails ; utilisez une recherche d’utilisateur autorisé pour obtenir des informations sur le réviseur |
| `PUT /externalLearnings/{id}` | Non pris en charge | Opération non prise en charge | Effectuez une mise à jour avec JSON ; inspectez la ressource renvoyée et lisez-la si nécessaire |

Il n’existe aucun chemin d’inclusion de premier niveau ou imbriqué pris en charge pour ces opérations. Une relation de réviseur dans le modèle de ressource n&#39;ajoute pas de paramètre include. L&#39;ajout de `include=reviewerUserId` ne développe pas le réviseur. Dans la liste, une requête include non vide réduit également la limite de pages à 10 ; omettez-la.

### Commencez à nettoyer, puis récupérez les informations supplémentaires dont vous avez besoin

Obtenez l’ID de soumission à partir de la création ou de la liste de l’élève avant la demande détaillée suivante. Les ID numériques ci-dessous sont des valeurs factices.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

Exemple abrégé de soumission révisée :

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. Lire l&#39;envoi de `data`. Confirmez `type=externalLearning` et l&#39;ID d&#39;envoi renvoyé.
2. Lire les valeurs affichées sous `data.attributes`. Ne recherchez pas de relation générique `model`.
3. Si une liaison de réviseur est présente, lisez `data.relationships.reviewerUserId.data`. Ses `type=user` et `id=48201` identifient un utilisateur, et non une autre soumission.
4. Pour récupérer les détails de l’utilisateur autorisé, envoyez l’appel autorisé séparément ci-dessous. Les lectures utilisateur en contexte élève nécessitent `learner:read` ; une recherche administrative approuvée nécessite `admin:read`. Aucune de ces subventions ne rend disponibles les lectures administratives d’apprentissage externe.

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. Faites correspondre la réponse de l&#39;utilisateur par **type et id**, puis lisez ses attributs renvoyés. Ne supposez pas que l’adresse e-mail ou d’autres champs privés sont visibles pour un élève.
6. Si la liaison est absente ou si la recherche d&#39;utilisateur n&#39;est pas disponible, conservez le statut disponible et le commentaire de la soumission sans inventer les détails du réviseur. Il n’existe pas de parcours d’apprentissage externe approfondi à utiliser à la place.

Le `value` dans une réponse de champ est également variable dans sa forme : il peut s&#39;agir d&#39;une valeur de texte, d&#39;un nombre, d&#39;un booléen, d&#39;un ID d&#39;option déroulante ou d&#39;un objet structuré. Sélectionnez son interprétation dans la définition du champ et, pour les champs système ci-dessous, l’ID du champ. Il s’agit de la navigation par valeur, et non de l’extension des ressources associées.

## Champs de ressources et valeurs autorisées

### Soumission d’apprentissage externe

| Emplacement JSON | Valeur | Comportement de lecture/écriture |
| --- | --- | --- |
| `data.id` | Chaîne d’ID de soumission | Renvoyé lors de la création/liste/détail ; PUT cible l’ID de chemin, pas un ID de corps |
| `data.type` | `externalLearning` | Utiliser ce type exact dans les corps de requête |
| `attributes.title` | Titre de la soumission | Projection en lecture seule de la réponse avec l&#39;ID `title` ; écrivez la réponse dans `fields` |
| `attributes.submissionUrl` | URL de la pièce jointe si disponible | Écriture conditionnelle ; les règles de création/mise à jour d’URL diffèrent |
| `attributes.fields` | Tableau d’objets de réponse | Obligatoire à la création ; facultatif à la mise à jour ; une baie fournie remplace les réponses stockées. |
| `attributes.creationSource` | Source de la création | Jeux de création `LEARNER` ; non accessible en écriture ici |
| `attributes.status` | `PENDING`, `APPROVED` ou `REJECTED` | Jeux de création en attente ; le statut de révision n’est pas accessible en écriture ici |
| `attributes.createdAt` | Horodatage de création | Attribué par le serveur, en lecture seule |
| `attributes.modifiedAt` | Horodatage de modification | Géré par le serveur, lecture seule |
| `attributes.reviewedAt` | Vérifier l’horodatage lorsqu’il est disponible | Lecture seule ; peut être omis |
| `attributes.reviewerComment` | Commentaire du réviseur lorsqu’il est disponible | Lecture seule ; peut être omis |
| `relationships.reviewerUserId.data` | Liaison type/ID utilisateur lorsqu’elle est disponible | Lecture seule ; pas d’extension include |

### Paramètres et définitions de champ

| Attribut Settings | Signification |
| --- | --- |
| `enabled` | Indique si les nouvelles demandes d’apprentissage externe sont activées pour le compte |
| `coreFields` | Définitions des champs de base avec la configuration du compte |
| `customFields` | Définitions des champs définis par le compte |
| `updatedAt` | Les paramètres mettent à jour l’horodatage lorsqu’ils sont disponibles |

| Clé de définition de champ | Signification pour l’intégration |
| --- | --- |
| `id` | ID de champ stable à utiliser dans une réponse d’envoi |
| `label`, `description` | Pour un champ de base, une chaîne de clé de localisation telle que `text.externallearning.title` et `text.externallearning.title.desc` ; il ne s&#39;agit pas d&#39;un mappage de paramètres régionaux. Dans le cas d’un champ personnalisé, les paramètres régionaux sont mappés au texte pour la présentation du champ |
| `type` | Type de valeur ; utilisez-le pour choisir la valeur d’entrée et la valeur JSON appropriées |
| `enabled` | Seules les définitions activées acceptent les réponses envoyées |
| `mandatory` | Un champ obligatoire activé doit être présent lorsqu’un tableau de champs est fourni ; les pièces jointes sont traitées séparément |
| `editable` | Indique si la définition peut être configurée par le biais de l’administration, et non l’autorisation donnée à un élève de modifier les paramètres |
| `default` | Indique une définition de base/par défaut plutôt qu’un champ créé par compte |
| `order` | Ordre de présentation des champs |
| `options` | Entrées déroulantes contenant `option_id` et informations d&#39;étiquette |

Les tableaux contiennent des objets et non des chaînes simples. Si la référence API présente ces tableaux sous forme de listes de chaînes, utilisez les formes d’objet et les touches exactes illustrées ici.

### Valeurs de champ autorisées

| Type | Valeur à envoyer | Règle importante |
| --- | --- | --- |
| `TEXT` | Chaîne non vide | Dans le POST et le PUT, une réponse `TEXT` (y compris les champs de base `title` et `description_notes`) est rejetée avec HTTP 400 et « Champ »<fieldId>&#39; a une valeur non valide » s&#39;il contient l&#39;une de ces séquences, comparée sans tenir compte de la casse : `<script`, `javascript:`, `--`, `/*`, `*/`, `; drop `, ou un guillemet simple ou double suivi d&#39;un espace, `or`, et d&#39;un espace. Il s’agit d’une liste fixe de séquences rejetées et non d’un désinfectant général. Envoyer des informations d’apprentissage simples et précises |
| `NUMBER` | valeur compatible avec l&#39;Entier | Rester dans la plage d’entiers ; ce type scalaire est distinct du champ de score structuré |
| `CHECKBOX` | JSON `true` ou `false` | Les chaînes true/false normalisées sont également acceptées ; oui/non et 1/0 ne sont pas équivalents |
| `DROPDOWN` | Chaîne `option_id` sélectionnée | Utilisez l’ID d’option renvoyé par les paramètres, et non l’étiquette |
| `TIMESTAMP` | Horodatage ISO 8601 pour une définition scalaire | Utilisez une valeur UTC avec Z ; le champ de date système utilise un objet à la place |
| `FILE_UPLOAD` | URL de la pièce jointe dans `attributes.submissionUrl` | Ne pas mettre de réponse de téléchargement de fichier dans `fields` |
| `JSON_OBJECT` | Valeur système structurée | Utilisé pour le score, la date et la durée, et non pour une réponse arbitraire d’objet personnalisé |

La réponse `type` peut être omise. Lorsqu’elle est fournie pour un champ ordinaire, elle doit correspondre à la définition. Les champs système structurés `score`, `date` et `duration` acceptent également leurs anciens libellés de type valides, mais leurs valeurs utilisent toujours les structures d&#39;objet ci-dessous. Préférez le type actuel renvoyé par les paramètres.

### Champs système structurés

Les **entrées de réponse individuelles** suivantes ne sont pas des corps de POST ou de PUT complets. Obtenez chaque ID de champ à partir de `GET /externalLearningSettings`, confirmez qu&#39;il est activé et incluez d&#39;autres réponses obligatoires dans une soumission complète.

**Durée** utilise `timeSpan` et `period` :

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan` doit être un entier positif. Les valeurs de période autorisées sont **MINUTES, HEURES, JOURS, SEMAINES, MOIS, ANNÉES**, exactement en majuscules.

**Date** utilise `start_date` et `end_date` :

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

Fournissez au moins un horodatage lorsque la réponse de date est requise ou renseignée. La date de début ne doit pas être antérieure à **1900-01-01T00:00:00Z**. Si les deux dates sont fournies, début doit être antérieur ou égal à fin. Les dates de début futures ne sont pas rejetées par cette règle de date. Appliquez donc les vérifications de précision du workflow d&#39;apprentissage. Les valeurs de date interne nulles sont supprimées au lieu d’être conservées en tant qu’horodatages.

**Le score** utilise `max_score` et `achieved_score` :

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

Les deux valeurs de score doivent être entiers lorsqu&#39;elles sont renseignées. Le score maximum ne peut pas être négatif et le score obtenu ne peut pas le dépasser. Définissez le score atteint sur une valeur non négative dans votre intégration ; un score négatif atteint n&#39;est pas explicitement rejeté par la même vérification négatif-maximum.

Aucun score par défaut, aucune date d&#39;apprentissage ni aucune durée ne sont renseignés dans une réponse omise. Une réponse structurée facultative peut être vide, mais il est préférable d’omettre une réponse facultative lorsqu’il n’y a aucune valeur à enregistrer. Les définitions et les règles de valeur obligatoires s’appliquent toujours.

### Les champs de demande sont plus étroits que les champs de réponse

Seuls `submissionUrl` et `fields` sont acceptés en tant qu&#39;attributs d&#39;écriture d&#39;envoi. Ne copiez pas une réponse de GET directement dans une écriture. En particulier, n&#39;envoyez pas `attributes.title`, l&#39;état, la source de création, les horodatages, les commentaires de révision ou les relations de réviseur en tant que modifications.

Les valeurs non inscriptibles connues peuvent renvoyer un **champ inattendu**, tandis que les attributs inconnus peuvent être ignorés. Les attributs ignorés ne sont pas la preuve d’une mise à jour prise en charge. Omettez `data.id` dans les deux exemples d&#39;écriture : la création affecte un ID et le PUT utilise l&#39;ID de chemin.

Dans PUT, la valeur Null ou l&#39;omission de `fields` ne modifie pas les réponses existantes. Un tableau fourni les remplace. Un `submissionUrl` nul, omis ou vide ne supprime pas la pièce jointe existante. Il n&#39;y a pas d&#39;opération de pièce jointe-suppression publique dans cette famille.

## Point de terminaison 1

**GET /externalLearningSettings**

### Objectif et accès

Lisez la configuration d’apprentissage externe du compte avant de présenter un formulaire ou de préparer une écriture. La réponse fournit les ID de champ réels, les valeurs activées/obligatoires, les types de valeur et les ID d’option de liste déroulante nécessaires aux autres opérations.

| Gestion | Administrateur | Autorisation | Fréquence | Succès |
| --- | --- | --- | --- | --- |
| Pris en charge dans le compte de l’élève | Non pris en charge | `learner:read` | 15 demandes/minute | 200 ; ressource `externalLearningSettings` |

La capacité d’un administrateur à configurer le compte n’autorise pas ce GET avec un jeton de contexte d’administration.

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Valeur par défaut ou signification |
| --- | --- | --- | --- |
| Aucun pour la sélection du compte | Chemin d’accès/requête | Non applicable | Le compte provient du contexte de l’élève authentifié |
| `fields[externalLearningSettings]` | Requête | Non | Sélection facultative des champs renvoyés ; sinon champs non nuls disponibles |

**Aucun corps.** La demande de nettoyage est :

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse et découverte des champs

Le compte comporte six champs principaux par défaut : `title`, `description_notes`, `date`, `score`, `duration` et `attachments`. Par défaut, seul `title` est obligatoire et `title` ne peut pas être modifié. Un administrateur peut modifier les paramètres activés et obligatoires des autres champs principaux. Lisez donc les définitions actuelles avant de créer une soumission. L&#39;**exemple de configuration de compte** abrégé suivant affiche `title` comme requis, les autres champs principaux répertoriés comme facultatifs et une liste déroulante personnalisée facultative. Le champ de base `description_notes` est omis. Ces exemples d&#39;indicateurs et d&#39;UUID ne sont pas des valeurs par défaut universelles.

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

Lisez `data.id` comme identifiant de paramètres/compte. Pour chaque champ envoyé, copiez son `id` à partir de `coreFields` ou de `customFields`. Pour la liste déroulante d&#39;exemple, copiez un `options[].option_id` renvoyé dans le `value` de la réponse. Pour un champ personnalisé ou une option de liste déroulante, résolvez l’étiquette de son mappage de paramètres régionaux pour l’affichage. Pour un champ de base, `label` et `description` sont des clés de localisation telles que `text.externallearning.title`. N&#39;affichez pas de texte et ne modifiez pas les paramètres régionaux. Ne les analysez pas en tant que mappages et affichez votre propre texte pour les champs de base. Ne remplacez jamais un libellé par `id` du champ.

Lorsqu&#39;aucun enregistrement de paramètres de compte n&#39;est configuré, une ressource de paramètres peut toujours être renvoyée avec `enabled=false`, les définitions de base par défaut et `customFields=[]`. `updatedAt` peut être absent. Un schéma par défaut ne prouve pas que la création est activée.

### Pagination, tri et inclusion

Il existe une ressource de paramètres, sans commandes de pagination ou de tri. L’option Inclure n’est pas prise en charge pour les appels des élèves ; les appels administrateur ne sont pas pris en charge du tout. Les définitions de base et personnalisées sont des attributs et non des ressources incluses.

### Erreurs et vérifications

| Condition | Réponse à l’inspection | Vérification suivante |
| --- | --- | --- |
| Mauvais rôle effectif | 401; `Unauthorized Access` | L’administrateur d’intégration vérifie les attributions d’applications ; le développeur utilise le contexte de l’élève |
| Clé ou valeur de champ dispersé non valide | 400 ; `Incorrect field key` ou `Incorrect field value` | Le développeur corrige la requête ; il ne s’agit pas d’un changement de configuration du champ de compte |
| Échec de la demande interne | Titre/détails de l’erreur, qui peut inclure un titre contenant 400 erreurs internes | Suivez les [étapes de défaillance interne](#troubleshoot-errors) |

Une réponse `enabled=false` correspond à des données de configuration et non à un GET en échec. Demandez à l’administrateur de vérifier la disponibilité et les paramètres des champs avant une nouvelle soumission.

## Point de terminaison 2

**GET /externalLearnings**

### Objectif et accès

Afficher l&#39;historique de soumission de l&#39;élève connecté et les statuts de révision actuels. La liste ne peut pas être ciblée pour un autre utilisateur ni transformée en exportation de compte d’administration.

| Gestion | Administrateur | Autorisation | Fréquence | Succès |
| --- | --- | --- | --- | --- |
| Propres soumissions dans le compte du jeton | Non pris en charge | `learner:read` | 15 demandes/minute | Tableau 200; `data` |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Utilisation autorisée |
| --- | --- | --- | --- | --- |
| `page[offset]` | Requête | Non | 0 | Nombre entier non négatif inférieur à 5 000 |
| `page[limit]` | Requête | Non | 10 | Maximum 100 sans inclure ; utiliser une limite positive |
| `fields[externalLearning]` | Requête | Non | Champs non nuls disponibles | Noms des champs de réponse séparés par des virgules |

Il n’existe aucun ID utilisateur, filtre d’état, lot d’ID, tri ou paramètre de curseur pris en charge. N’ajoutez pas include : cette option ne développe pas les résultats et réduit la validation de la limite de pages à 10.

### Exemple de requête et de pagination propres

**Aucun corps.** Démarrer sans ajout de requête :

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour afficher une petite page :

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

Une page abrégée à deux enregistrements, en utilisant l’hôte américain uniquement comme exemple :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Les enregistrements sont classés par heure de modification, et non par titre ou date de création. Lisez chaque membre de la baie et conservez chaque `data[].id` pour plus de détails ou pour mettre à jour les appels. Utilisez l’hôte régional du compte lors de la poursuite de l’opération.

Un résultat vide est une réponse réussie, par exemple :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### Pagination, tri et inclusion

Respectez les [mesures de protection de la pagination](#conventions-pagination-and-include-support), notamment les limites positives, les vérifications par liens répétés et le plafond de décalage. Un lien suivant ne garantit pas un autre enregistrement. Les analyses de décalage ne sont pas des points de contrôle incrémentiels durables.

Le tri est défini sur le tri modifié en dernier. L’option Inclure n’est pas prise en charge pour les élèves ; les opérations d’administration ne sont pas prises en charge. La présence d’une liaison de réviseur n’étend pas un profil utilisateur.

### Erreurs et vérifications

| Condition | HTTP/title | Vérification suivante |
| --- | --- | --- |
| Décalage ou limite négatif | 400 ; titre de demande incorrecte | Le développeur corrige la requête numérique |
| Limite supérieure à la limite maximale | 400; `Page limit exceeded` | Le développeur utilise 100 ou moins sans inclure ; supprimer les inclusions non prises en charge |
| Décalage supérieur ou égal à 5 000 | 400; `Page limit exceeded` | Le développeur s’arrête au plafond pris en charge ; il n’existe aucun substitut de curseur |
| Valeur de requête non entier | 400 ; input-error title | Le développeur fournit des nombres entiers |
| Rôle ou accès au jeton incorrect | 401 ; erreur d’autorisation | L’administrateur d’intégration vérifie les autorisations ; le développeur utilise le contexte de l’élève |
| Échec de la demande interne | Titre/détails de l’erreur | Suivre le [dépannage](#troubleshoot-errors) |

Aucune correspondance ne retourne `data=[]`, erreur introuvable. Un administrateur ne peut pas rendre visibles les envois d’un autre élève en ajoutant une requête ID utilisateur à ce point de terminaison.

## Point de terminaison 3

**POST /externalLearnings**

### Objectif et accès

Créez une nouvelle soumission pour l’élève authentifié. Chaque POST créé un nouvel enregistrement. Le nouvel enregistrement commence à l&#39;état `PENDING` avec `creationSource=LEARNER`.

| Gestion | Administrateur | Autorisation | Fréquence | Succès |
| --- | --- | --- | --- | --- |
| Créer sa propre soumission | Non pris en charge | `learner:write` | 15 demandes/minute | **201 créés** ; une ressource `externalLearning` |

Utilisez également `learner:read` lorsque le workflow lit les paramètres, prépare les informations de téléchargement ou confirme le résultat. Il n&#39;y a pas de paramètre de chemin/requête d&#39;ID utilisateur ni de création administrative au nom de dans cette famille.

### Paramètres et charge utile

| Paramètre ou clé JSON | Lieu | Obligatoire | Signification |
| --- | --- | --- | --- |
| `data.type` | Corps du fichier JSON | Oui | Valeur exacte `externalLearning` |
| `data.attributes.fields` | Corps du fichier JSON | Oui | Tableau de réponses ; inclure tous les champs obligatoires non joints activés |
| `data.attributes.submissionUrl` | Corps du fichier JSON | Conditionnel | URL de chargement S3 prise en charge ; obligatoire lors de la création lorsque les pièces jointes sont activées et obligatoires. |
| `fields[externalLearning]` | Requête | Non | Sélection facultative des champs de réponse ; ne modifie pas la validation de la charge utile |

N&#39;envoyez pas `data.id`, une relation d&#39;élève, un statut, des horodatages, un changement de titre de niveau supérieur ou des informations de réviseur. Placez la réponse au titre dans `fields`.

### Conditions préalables et valeurs à remplacer

1. **Administrateur d&#39;intégration :** confirmez `learner:write` et le contexte de l&#39;élève ; accordez `learner:read` pour le workflow de lecture/confirmation.
2. **Administrateur et développeur :** lisez les paramètres actuels et confirmez `enabled=true`. Confirmez les champs activés/obligatoires et la définition des pièces jointes.
3. **Développeur :** obtenez tous les ID de champ et les ID d&#39;options déroulantes à partir de `GET /externalLearningSettings`. Remplacez les UUID factices et les valeurs d’apprentissage dans l’exemple choisi.
4. **Élève :** confirmez que l&#39;expérience, les dates, la durée, le score et les preuves soumis décrivent leur propre apprentissage.
5. **Développeur :** si vous incluez une pièce jointe, terminez le téléchargement pris en charge et remplacez l&#39;URL S3 fictive par l&#39;URL du fichier réellement chargé avant d&#39;envoyer le POST.

Choisissez l’un des exemples suivants ; il s’agit d’alternatives et non d’une séquence à deux demandes. L’envoi des deux crée deux envois.

### Exemple A : soumission en titre uniquement, pas de pièce jointe

**Méthode/chemin :** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Autorisation requise :** `learner:write`.

**Prérequis de compte :** la définition `title` est activée et constitue le seul champ de non-pièce jointe obligatoire ; les pièces jointes sont facultatives ou désactivées. Cela correspond aux hypothèses du champ obligatoire dans les paramètres de l’exemple. Si le compte comporte des champs obligatoires supplémentaires ou des pièces jointes obligatoires, ce corps ne suffit pas.

**Remplacer :** le titre d&#39;apprentissage. Confirmez l&#39;ID de champ `title` par rapport aux paramètres renvoyés.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON prêt pour le collage :

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### Exemple B : champs et preuve d’achèvement

**Méthode/chemin :** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`.

**Autorisation requise :** `learner:write` ; les informations et paramètres de téléchargement nécessitent en outre `learner:read`.

**Conditions préalables du compte :** le titre, la durée, la date, le score, la liste déroulante personnalisée sélectionnée et les pièces jointes sont activés. Incluez tous les autres champs obligatoires configurés par le compte. Les indicateurs facultatifs/obligatoires de l&#39;exemple ne sont pas des valeurs par défaut universelles.

**Remplacer :** l&#39;URL S3, l&#39;UUID de champ personnalisé, l&#39;UUID d&#39;option, le titre, les dates, la durée et le score. Les UUID de champ/d&#39;option proviennent de `GET /externalLearningSettings` ; l&#39;URL de pièce jointe provient du téléchargement pris en charge terminé, et non d&#39;un chemin d&#39;accès CDN construit.

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON prêt pour le collage :

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Cette URL est un exemple de stockage fictif et n’identifie pas un fichier chargé. Le champ `attachments` est représenté par `submissionUrl`. Ne placez pas non plus de réponse `FILE_UPLOAD` dans `fields`.

### Prise en charge des API de téléchargement

Ceux-ci prennent en charge les opérations **misc**, et non les opérations supplémentaires sous la balise d’apprentissage externe.

| Lecture prise en charge | Autorisation de l’élève | Paramètres | Informations renvoyées |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | Aucun ; aucun corps | Informations de chargement d&#39;objet brut avec les clés `awsKey`, `bucket`, `key`, `region` |
| `GET /uploadSignature` | `learner:read` | Requête requise `to_sign` et `datetime` ; aucun corps | Valeur de l&#39;objet brut `Signature` |

Utilisez le programme de chargement pris en charge du compte avec ses informations de chargement et ses exigences de signature. Ne publiez pas les informations d’identification de téléchargement, les entrées de signature, les signatures ou les URL de fichiers sensibles. Le POST d’apprentissage externe envoie l’URL du fichier chargé et les champs d’envoi, et non le contenu du fichier binaire.

Une URL de création fournie doit être une URL HTTPS S3 prise en charge. Un site Web arbitraire, un chemin de fichier local ou une URL CDN renvoyée ne remplace pas cette entrée de création. Le service transfère les preuves acceptées vers son emplacement de diffusion de contenu, de sorte que le `submissionUrl` renvoyé peut différer de l&#39;URL S3 envoyée.

### Réponse et confirmation

Par exemple, A est un exemple de réussite : **201 Créé** :

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. Lisez les `data.id` et `data.type` renvoyés. Conservez l’ID d’envoi attribué par la réponse ; n’utilisez pas l’ID d’exemple comme entrée sans découvrir un enregistrement réel.
2. Confirmez le tableau de titres et de réponses. Pour une soumission de pièce jointe, inspectez le `submissionUrl` retourné plutôt que de supposer qu&#39;il est égal à l&#39;entrée S3.
3. Confirmez `status=PENDING`. Une création réussie ne signifie pas que la preuve a été approuvée ou que d&#39;autres réalisations d&#39;apprentissage ont été accordées.
4. Lire `GET /externalLearnings/{id}` avec le même contexte d&#39;élève et l&#39;ID réel renvoyé lorsque la confirmation est nécessaire. La liste fournit également les ID de soumission.
5. Si une demande expire ou renvoie une erreur incertaine, inspectez la liste avant de renvoyer le POST. Le renvoi du résultat peut échouer après une modification et un autre POST peut créer une soumission en double.

Le panneau de réponse de référence API peut répertorier 200 pour la création ; gérer la réponse de ressource **201 créée** pour cette opération. Ne pas exiger une relation de réviseur ou un commentaire de révision sur un enregistrement en attente. La remise des notifications n’est pas un critère de réussite pour la création.

### Pagination, tri, inclusion et erreurs

La réponse de création est une ressource, pas une liste paginée. Il n&#39;existe aucun contrôle de tri ou d&#39;inclusion. La création et l’inclusion d’administrateurs ne sont pas prises en charge.

| Condition | Réponse du public | Récupération |
| --- | --- | --- |
| Tableau de données manquantes ou de champs obligatoires | 400 ; titre de données/de champ manquant | Corriger le corps JSON complet |
| Fonctionnalité désactivée | 403; `ERROR_NO_PERMISSION` | L’administrateur vérifie l’état apprentissage externe activé |
| Champ ou réponse manquant/désactivé/non valide | 400 ; `ERROR_BAD_REQUEST` avec les détails du champ | Actualiser les paramètres et corriger les ID, les réponses requises et les valeurs |
| URL de pièce jointe non autorisée ou non valide | 400 ; `ERROR_BAD_REQUEST` avec les détails de l&#39;URL | Vérifier les paramètres des pièces jointes et l&#39;URL de téléchargement S3 réelle |
| Valeurs de charge utile en lecture seule | 400; `Field Unexpected` | Supprimer les modifications en réponse seule |
| Rôle/accès de jeton incorrect | 401 ; erreur d’autorisation | Vérifier le contexte de l’élève et les subventions |
| Échec du transfert, du transfert interne ou de la lecture | Détails de l’erreur ; une erreur interne peut être 400 | Vérifier l’état existant avant de répéter la création |

Utilisez les étapes ordonnées et spécifiques au propriétaire dans [Résoudre les erreurs](#troubleshoot-errors).

## Point de terminaison 4

**GET /externalLearnings/{id}**

### Objectif et accès

Lisez la propre soumission de l’élève authentifié, y compris les champs disponibles et les informations de révision. Utilisez-le pour confirmer une écriture ou afficher le statut d&#39;une soumission.

| Gestion | Administrateur | Autorisation | Fréquence | Succès |
| --- | --- | --- | --- | --- |
| Propre envoi dans le compte du jeton | Non pris en charge | `learner:read` | 15 demandes/minute | 200 ; une ressource `externalLearning` |

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Signification |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | ID d’envoi renvoyé par le POST ou la liste de l’élève |
| `fields[externalLearning]` | Requête | Non | Sélection de champ de réponse facultative |

**Aucun corps.** Remplacez l’ID fictif par un ID réel obtenu à partir de `POST /externalLearnings` ou de `GET /externalLearnings` dans le même contexte d’élève.

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Exemple abrégé de soumission approuvée :

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### Lire la réponse

- `data.id` et `data.type` identifient l&#39;envoi.
- `data.attributes.fields` contient des entrées de réponse. Faites correspondre chaque entrée aux paramètres par ID de champ, puis interprétez son `value` à l&#39;aide des règles de champ de définition/système.
- `reviewedAt`, `reviewerComment` et `relationships.reviewerUserId` peuvent être omis. Leur absence n’est pas une garantie universelle de non-révision.
- Lorsqu&#39;une liaison de réviseur existe, son `type=user` et son ID peuvent être utilisés dans un `GET /users/{id}` autorisé. Voir la [procédure pas à pas pour un appel propre](#conventions-pagination-and-include-support) ; aucun profil utilisateur inclus n&#39;est renvoyé par ce point de terminaison.

### Pagination, tri, inclusion et erreurs

Il s’agit d’une lecture à ressource unique, sans pagination ni tri. Les parcours d’inclusion inclus et imbriqués ne sont pas pris en charge pour les élèves ; les opérations d’administration ne sont pas prises en charge.

Un ID d&#39;envoi manquant, étranger ou non numérique renvoie **400**, avec `code=OBJECT_DOESNT_EXIST` et le titre **L&#39;objet n&#39;existe pas**. Il ne s’agit pas d’une réponse détaillée vide et réussie. La liste des élèves, en revanche, peut renvoyer un tableau vide.

| Condition | Réponse à l’inspection | Vérification suivante |
| --- | --- | --- |
| Envoi non disponible pour l’élève | 400; `OBJECT_DOESNT_EXIST` | Redécouvrez un propre ID d’envoi dans la liste ; conservez le contexte du jeton/compte |
| Rôle/accès incorrect | 401 ; erreur d’autorisation | L’administrateur d’intégration vérifie les autorisations ; le développeur utilise le contexte de l’élève |
| Champs sélectionnés non valides | 400 ; titre de la sélection de champs | Corriger la requête de champ de réponse |
| Défaillance interne | Titre/détails de l’erreur | Suivre [Dépannage des erreurs](#troubleshoot-errors) |

Un administrateur ne peut pas autoriser cette lecture en fournissant un ID copié à partir du compte ou de l’envoi d’un autre élève.

## Point de terminaison 5

**PUT /externalLearnings/{id}**

### Objectif et accès

Mettez à jour l’envoi en attente de l’élève. Cette opération utilise PUT, mais les attributs d’écriture omis restent inchangés. Un tableau `fields` fourni remplace toutes les réponses stockées ; il ne s&#39;agit pas d&#39;une fusion des seules entrées modifiées.

| Gestion | Administrateur | Autorisation | Fréquence | Succès |
| --- | --- | --- | --- | --- |
| Propre soumission en attente | Non pris en charge | `learner:write` | 15 demandes/minute | 200 ; ressource `externalLearning` mise à jour |

Les envois approuvés et rejetés ne peuvent pas être modifiés avec cette opération. Les envois en attente existants peuvent rester modifiables lorsque le compte désactive les nouveaux envois d’apprentissage externe. Les vérifications de propriété et de champ/valeur s’appliquent toujours.

### Paramètres et charge utile

| Paramètre ou clé JSON | Lieu | Obligatoire | Signification |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | Propre ID de soumission obtenu à partir du POST ou de la liste/des détails de l’élève |
| `data.type` | Corps du fichier JSON | Oui | `externalLearning` |
| `data.attributes.fields` | Corps du fichier JSON | Non | Le cas échéant, complétez le tableau de réponses de remplacement avec les champs obligatoires activés |
| `data.attributes.submissionUrl` | Corps du fichier JSON | Non | Nouvelle URL S3 prise en charge pour le remplacement des pièces jointes ; URL CDN renvoyée réelle non remplacée |
| `fields[externalLearning]` | Requête | Non | Sélection de champ de réponse facultative |

La demande est un PUT **JSON-body**, pas un appel en mode requête uniquement ni un PATCH. N&#39;incluez pas `data.id` : le chemin d&#39;accès identifie la cible et un ID de corps n&#39;est pas utilisé comme contrôle d&#39;égalité ou de simultanéité.

### Conditions préalables et valeurs à remplacer

1. **Administrateur d&#39;intégration :** confirmez `learner:write` et le contexte de l&#39;élève, plus `learner:read` pour la préparation et la confirmation.
2. **Développeur :** obtenez l&#39;ID d&#39;envoi réel du POST ou de `GET /externalLearnings`, puis lisez ses détails dans le même contexte d&#39;élève.
3. **Élève et développeur :** confirmez `status=PENDING`. L’exemple approuvé avec ID 86002 est en lecture seule ; les exemples de mise à jour ciblent les pseudo-86001 d’ID en attente.
4. **Administrateur et développeur :** passez en revue les définitions de champ actuelles. Incluez tous les champs obligatoires activés lors du remplacement des réponses et conservez toutes les réponses facultatives qui doivent rester stockées.
5. **Développeur :** remplacez tous les exemples d&#39;ID/UUID et de valeurs. Pour une nouvelle pièce jointe, utilisez le téléchargement S3 réel terminé et confirmez que les pièces jointes acceptent la nouvelle URL.

### Exemple A : remplacer le tableau de réponses, conserver la pièce jointe

**Méthode/chemin :** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Autorisation requise :** `learner:write`.

**Conditions préalables :** la cible réelle appartient à l&#39;élève et est en attente. Les cinq définitions de réponse répertoriées sont activées ; le corps inclut chaque champ obligatoire activé. Le champ déroulant fictif et les ID d&#39;option doivent être remplacés par les valeurs de `GET /externalLearningSettings`.

**Remplacer :** l&#39;ID d&#39;envoi du chemin à partir de la création/liste, les UUID de liste déroulante à partir des paramètres et les valeurs d&#39;apprentissage. L&#39;omission de `submissionUrl` ne modifie pas les pièces jointes stockées.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON prêt pour le collage :

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

Ne réduisez pas ce corps à la seule entrée de score si le titre ou d&#39;autres champs sont obligatoires. Une réponse facultative omise dans la baie de remplacement fournie n&#39;est pas automatiquement conservée.

### Exemple B : remplacer uniquement la pièce jointe

**Méthode/chemin :** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`.

**Autorisation requise :** `learner:write` ; les paramètres/lectures de téléchargement nécessitent `learner:read`.

**Conditions préalables :** propre cible en attente et un chargement S3 terminé pris en charge ; les pièces jointes acceptent une nouvelle URL. Aucun tableau de réponses n&#39;est fourni, les réponses existantes restent donc inchangées.

**Remplacer :** l&#39;ID de chemin de création/liste et l&#39;URL fictive par l&#39;URL S3 réellement téléchargée.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON prêt pour le collage :

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

L’exemple d’URL n’est pas un téléchargement réel. Ne modifiez pas une pièce jointe en modifiant une URL CDN ou en renvoyant une autre URL CDN renvoyée : une entrée CDN reconnue est ignorée pour le remplacement. Une URL nulle, manquante ou vide n’efface pas non plus la pièce jointe.

### Réponse et confirmation

Par exemple A, une ressource illustrative **200 OK** est :

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. Confirmez que `data.id` est la cible du chemin d&#39;accès prévu et `data.type=externalLearning`.
2. Comparez le tableau de réponses retourné avec le remplacement complet que vous avez prévu. Vérifiez le titre via sa réponse `title` et sa projection de titre en lecture seule.
3. Pour le remplacement des pièces jointes, inspectez le `submissionUrl` renvoyé et le workflow d&#39;affichage/téléchargement des preuves autorisées. Il peut s’agir d’une URL de diffusion de contenu plutôt que de l’URL S3 soumise.
4. Lire `GET /externalLearnings/{id}` avec le même contexte d&#39;élève lorsque la confirmation est nécessaire. Ne traitez pas une mise à jour vide ou un `modifiedAt` modifié seul comme preuve qu&#39;un attribut ignoré a changé.
5. Avant de réessayer une écriture incertaine, inspectez l’enregistrement. N’utilisez pas les demandes répétées du PUT comme mécanisme d’actualisation du statut ; utilisez le GET.

### Pagination, tri, inclusion et erreurs

La réponse est une ressource unique, sans pagination, tri ou inclusion. La mise à jour et l’inclusion d’administrateur ne sont pas prises en charge.

| Condition | HTTP/détail public | Récupération |
| --- | --- | --- |
| Cible numérique manquante lorsque la fonctionnalité est activée | 404; `ERROR_NOT_FOUND` | Redécouvrir un ID cible et un contexte de compte propres |
| Autre propriétaire | 403; `ERROR_NO_PERMISSION` | Utilisez le contexte d&#39;élève approprié ; n&#39;ajoutez pas de requête d&#39;ID utilisateur |
| Déjà approuvé/rejeté | 409; `ERROR_UPDATE_CONFLICT` | Lire l’état et utiliser le workflow de révision/nouvelle-soumission, et non une autre tentative de modification |
| Fonction désactivée sans cible en attente éligible | 403; `ERROR_NO_PERMISSION` | L’administrateur vérifie l’état activé ; le développeur confirme la cible réelle |
| Tableau de réponses incomplet/non valide | 400; `ERROR_BAD_REQUEST` | Actualiser les paramètres et envoyer le remplacement prévu complet |
| Nouvelle URL non autorisée/non valide | 400; `ERROR_BAD_REQUEST` | Vérifier les pièces jointes et le téléchargement S3 terminé |
| Valeurs en lecture seule ou corps mal formé | 400 ; payload title/details | Corrigez le fichier JSON ; ne copiez pas la ressource de GET complète |
| Rôle/accès incorrect | 401 ; erreur d’autorisation | Vérifier le contexte de l’élève et les subventions |
| Échec de lecture/lecture interne | Détails des erreurs | Etat d’Inspect avant la répétition de la modification |

La validation peut d’abord signaler un échec de condition préalable antérieure. Une demande de compte désactivé avec une cible non disponible ne garantit pas d’atteindre la même vérification introuvable qu’une demande de compte activé. Utilisez les étapes ordonnées dans [Résoudre les erreurs](#troubleshoot-errors).

## Résolution des erreurs

Lisez d&#39;abord l&#39;**état HTTP**, puis les `code`, `errorId`, `title` et `source.info` disponibles. Ne pas supposer qu&#39;il existe une seule structure `meta.error` pour cette famille. Toutes les erreurs ne contiennent pas de code ni d’errorId.

Une réponse abrégée au conflit peut ressembler à ceci :

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

L’ID d’erreur et les informations spécifiques peuvent être plus utiles que le titre général. Les tableaux ci-dessous indiquent les étapes de dépannage **dans l&#39;ordre**. Remplacez les balises d&#39;emplacement de message telles que `<fieldId>`, `<type>` et `<submissionId>` par les valeurs rapportées dans la réponse réelle.

**Propriété de l&#39;interface utilisateur :** l&#39;administrateur d&#39;intégration possède les autorisations et la configuration des autorisations dans **Applications**. L’administrateur possède la configuration des champs d’apprentissage externe du compte. Le gestionnaire/réviseur désigné est propriétaire des décisions de révision. Les auteurs ne corrigent pas les formats de jeton, le JSON de réponse aux champs, la propriété ni les verrous de révision en modifiant les paramètres du cours. Lorsqu’aucune modification de l’interface utilisateur ne s’applique, le développeur corrige la demande ; n’inventez pas de solution de contournement de la configuration.

### Erreurs d’authentification et de rôle

| Réponse ou condition | Étapes de dépannage ordonnées |
| --- | --- |
| 401; `Unauthorized Access`, rôle effectif incorrect ou échec de l&#39;accès au jeton | &#x200B;1. **Développeur :** vérifiez l’autorisation de l’hôte régional et du porteur ; utilisez le jeton de l’élève connecté plutôt que le contexte d’administration.<br>2. **Administrateur d&#39;intégration :** vérifiez les autorisations de lecture/écriture des élèves de l&#39;application dans Applications et le contexte compte/utilisateur autorisé. Un jeton incorrect ou expiré doit être corrigé via OAuth, et non un paramètre de fonctionnalité Auteur/Administrateur.<br>3. **Développeur :** réessayez la lecture ou l&#39;écriture requises avec l&#39;autorisation de l&#39;élève corrigée ; ne modifiez pas le sélecteur de référence d&#39;API comme correctif d&#39;autorisation. |

Pour un jeton non valide, utilisez le workflow de renouvellement/réautorisation OAuth pris en charge. N’envoyez jamais de secrets client ou de jetons d’actualisation à une interface d’élève publique et ne les incluez jamais dans un exemple de support.

### Corps de la demande, paramètres et champs de réponse

| Titre ou condition public | Étapes de dépannage ordonnées |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **Développeur :** ajoutez l&#39;objet `data` de niveau supérieur et exact `type=externalLearning` au corps JSON.<br>2. **Développeur :** comparez avec l&#39;exemple complet de POST/PUT. Aucun paramètre d&#39;interface utilisateur d&#39;administrateur ou d&#39;auteur ne corrige l&#39;enveloppe.<br>3. **Développeur :** renvoyez le corps corrigé dans un compte de test et inspectez la ressource renvoyée. |
| 400 ; `Field Missing`, avec `source.info=fields` à la création | &#x200B;1. **Développeur :** fournissez un tableau `data.attributes.fields` non nul.<br>2. **Administrateur et développeur :** la révision a activé les définitions de champs obligatoires ; la baie doit également répondre à ces exigences de compte. Ne supprimez pas les paramètres obligatoires pour compenser un membre JSON manquant.<br>3. **Développeur :** envoyez le corps complet de la création et confirmez les réponses dans la réponse 201. |
| 400; `Field Unexpected` | &#x200B;1. **Développeur :** supprimez les modifications connues en réponse seule, telles que l&#39;état, les horodatages, `attributes.title` ou les relations de réviseur ; seuls les champs et submissionUrl sont des attributs d&#39;écriture.<br>2. **Développeur :** utilisez l&#39;exemple d&#39;écriture, et non une ressource de GET copiée. Aucune autorisation d&#39;interface utilisateur d&#39;administrateur/auteur ne rend ces membres accessibles en écriture ici.<br>3. **Développeur :** réessayez et confirmez les modifications prises en charge prévues. |
| 400; `Field Type incorrect` | &#x200B;1. **Développeur :** vérifiez le type JSON de l&#39;attribut nommé ; fields est un tableau et submissionUrl est une chaîne.<br>2. **Administrateur et développeur :** pour les valeurs de réponse, comparez-les avec la définition de champ du compte ; aucune modification de l&#39;interface utilisateur ne corrige une incompatibilité d&#39;enveloppe tableau/chaîne.<br>3. **Développeur :** envoyez des valeurs correctement saisies et inspectez le tableau de champs obtenu. |
| 400 ; `Allowed fields` ou un titre au format body/attribute non valide | &#x200B;1. **Développeur :** restaurez la forme complète données/type/attributs et utilisez uniquement les attributs d&#39;écriture autorisés.<br>2. **Développeur :** vérifiez le fichier JSON valide et le corps réel, et pas seulement le modèle de réponse de la référence. Aucune modification de l’interface utilisateur Administrateur/Auteur ne s’applique à un fichier JSON incorrect.<br>3. **Développeur :** renvoyez le POST ou l&#39;exemple de PUT approprié avec les valeurs de compte réelles. |
| 400; `Incorrect field key` | &#x200B;1. **Développeur :** utilisez `fields[externalLearning]` ou `fields[externalLearningSettings]` pour le type de réponse réel.<br>2. **Développeur :** corrigez la clé de requête. Il ne s&#39;agit pas d&#39;une demande de modification de la définition de champ d&#39;un compte dans l&#39;interface utilisateur d&#39;administration.<br>3. **Développeur :** réessayez sans sélection de champ d&#39;abord, puis ajoutez la sélection corrigée. |
| 400 ; `Incorrect field value` pour la sélection de la réponse | &#x200B;1. **Développeur :** utilisez le nom exact de l&#39;attribut/de la relation de la ressource, tel que title, status ou reviewerUserId.<br>2. **Développeur :** séparez la sélection des réponses des ID de réponse personnalisés ; la configuration des champs Administrateur/Auteur n&#39;est pas un correctif pour une requête de champ de réponse mal orthographiée.<br>3. **Développeur :** réessayez un nouvel appel, puis la requête corrigée. |
| 400 ; pagination négative/non entier ou erreur d’entrée numérique générique | &#x200B;1. **Développeur :** utilisez des nombres entiers ; le décalage doit être non négatif et la limite doit être positive.<br>2. **Développeur :** supprimez les clés de requête non prises en charge. Aucune modification de l&#39;interface utilisateur de l&#39;administrateur/auteur ne corrige la syntaxe de requête numérique.<br>3. **Développeur :** réessayez le décalage 0/limite 10, puis avancez normalement. |
| 400 ; `Page limit exceeded` car la limite est trop grande | &#x200B;1. **Développeur :** utilisez 100 ou moins sans inclure ; supprimez l&#39;inclusion non prise en charge. Une requête include non vide est limitée à 10.<br>2. **Développeur :** taille de page correcte plutôt que de modifier les paramètres du compte ou de l&#39;auteur.<br>3. **Développeur :** recommencez la séquence de pages avec une limite positive valide. |
| 400 ; `Page limit exceeded` à un décalage supérieur ou égal à 5 000 | &#x200B;1. **Développeur :** arrêtez-vous avant le plafond ; ne suivez pas un lien suivant au-delà.<br>2. **Développeur :** n&#39;introduisez pas de lot ou de curseur d&#39;ID pour contourner la limite. Aucun remplacement d&#39;interface utilisateur administrateur/auteur ne fait partie de ce point de terminaison.<br>3. **Développeur :** redémarrez les numérisations ultérieures à partir de la première page avec des protections contre les doublons/liens répétés. |
| 400; `Unsupported Media Types` | &#x200B;1. **Développeur :** envoyez l’en-tête Accepter de l’API JSON et, pour le POST/PUT, le type de contenu JSON indiqué dans ce guide.<br>2. **Développeur :** vérifiez les en-têtes et le corps de la demande. Aucun paramètre d&#39;interface utilisateur d&#39;administrateur/auteur ne modifie une demande multimédia incorrecte.<br>3. **Développeur :** réessayez la méthode/le chemin pris en charge avec les en-têtes corrigés. |
| 400; `Method Not Supported` | &#x200B;1. **Développeur :** utilisez la méthode dans la matrice du point de terminaison ; la mise à jour de l&#39;envoi est PUT, pas PATCH.<br>2. **Développeur :** n&#39;ajoutez pas de méthodes de révision, de suppression ou d&#39;écriture de paramètres sous ces chemins. Aucun changement de rôle dans l&#39;interface utilisateur ne crée une opération publique manquante.<br>3. **Développeur :** réessayez la demande prise en charge. |

Les attributs inconnus peuvent également être ignorés plutôt que rejetés. Une réponse réussie n’est pas une preuve qu’un champ non documenté a changé. Lisez les champs de résultats pris en charge.

### Cible, propriété, état de révision et disponibilité

| Réponse et message | Étapes de dépannage ordonnées |
| --- | --- |
| GET detail : 400 ; `code=OBJECT_DOESNT_EXIST`, title `Object doesn't exist` | &#x200B;1. **Développeur :** obtenez votre propre ID d&#39;envoi à partir du POST ou de la liste de l&#39;élève ; ne devinez pas les ID et n&#39;utilisez pas l&#39;ID d&#39;un autre élève.<br>2. **Administrateur/élève :** confirmez le compte et le contexte d&#39;élève prévus. L&#39;accès à l&#39;interface utilisateur d&#39;administration ne remplace pas la visibilité de cette API réservée aux élèves.<br>3. **Développeur :** réessayez les détails sous le même élève autorisé ; gérez l&#39;enregistrement non disponible sans créer de données. |
| PUT : 404 ; `ERROR_NOT_FOUND` ; Envoi d’apprentissage externe avec l’ID «<submissionId>&#39; introuvable | &#x200B;1. **Développeur :** redécouvrez un ID d’envoi numérique dans la liste de l’élève et vérifiez le contexte régional/de compte.<br>2. **Administrateur/élève :** confirmez l’élève et l’enregistrement prévus ; ne traitez pas un jeton d’administration comme un autre lecteur cible.<br>3. **Développeur :** mettez à jour uniquement un enregistrement existant en attente. Une vérification de disponibilité antérieure peut produire un échec différent lorsque la fonctionnalité est désactivée. |
| PUT : 403 ; `ERROR_NO_PERMISSION` ; l&#39;envoi n&#39;appartient pas à l&#39;utilisateur spécifié | &#x200B;1. **Développeur :** arrêtez la demande de propriétaire croisé et confirmez quel jeton d’élève est utilisé.<br>2. **Administrateur/Administrateur d’intégration :** vérifiez l’autorisation de compte/d’utilisateur prévue ; ni les paramètres de l’auteur ni les autorisations de l’API du contexte administrateur n’autorisent la modification de l’envoi d’un autre élève ici.<br>3. **Développeur :** utilisez un workflow d&#39;enregistrement personnel autorisé, et non une requête d&#39;ID utilisateur ajoutée. |
| PUT : 409 ; `ERROR_UPDATE_CONFLICT` ; l&#39;envoi ne peut pas être mis à jour car il est déjà APPROUVÉ ou REJETÉ | &#x200B;1. **Développeur :** lisez le statut actuel et arrêtez les nouvelles tentatives de la même modification.<br>2. **Responsable/réviseur désigné :** vérifiez la décision de révision enregistrée. Aucun bouton d&#39;autorisation Administrateur/Auteur ne permet de modifier un enregistrement fermé via ce PUT.<br>3. **Élève :** utilisez un workflow de nouvelle soumission approprié si un nouvel enregistrement d&#39;apprentissage est nécessaire et si la création de compte est activée ; ne remplacez pas l&#39;état de révision. |
| Création ou mise à jour non éligible : 403 ; `ERROR_NO_PERMISSION` ; la fonctionnalité Apprentissage externe n’est pas activée pour ce compte | &#x200B;1. **Développeur :** lisez les paramètres et, pour la mise à jour, lisez/identifiez le propre enregistrement prévu.<br>2. **Administrateur :** vérifiez l&#39;état d&#39;apprentissage externe activé et le compte prévu. Les autorisations d&#39;intégration ou les paramètres du cours Auteur n&#39;activent pas une fonctionnalité désactivée.<br>3. **Développeur :** créer uniquement lorsque cette option est activée ; un enregistrement existant en attente peut être éligible pour la mise à jour, mais il ne s&#39;agit pas d&#39;un contournement général de la propriété, de l&#39;état de révision ou des vérifications de champs. |

### Définitions de champs et valeurs ordinaires

Ces échecs de champ d&#39;activité utilisent **400**, `errorId=ERROR_BAD_REQUEST` et le message détaillé dans `source.info`.

| Message | Étapes de dépannage ordonnées |
| --- | --- |
| Champs obligatoires manquants : <fieldIds> | &#x200B;1. **Développeur :** lisez les paramètres et incluez chaque champ non joint obligatoire activé signalé.<br>2. **Administrateur :** vérifiez la configuration des champs obligatoires/activés. Dans PUT, vérifiez que le remplacement prévu contient les réponses requises, et pas seulement les entrées modifiées.<br>3. **Développeur :** renvoyez le tableau de champs prévu complet et inspectez les réponses renvoyées. |
| Champ avec l’ID « »<fieldId>&#39; n&#39;est pas défini dans les paramètres du compte | &#x200B;1. **Développeur :** remplacez l&#39;ID deviné/obsolète par un autre renvoyé dans coreFields/customFields.<br>2. **Administrateur :** vérifiez les définitions de champ configurées du compte ; ne créez pas d&#39;UUID dans la demande.<br>3. **Développeur :** réessayez avec l&#39;ID actuel exact et la forme de valeur correcte. |
| Champ &#39;<fieldId>&#39; n&#39;est pas activé | &#x200B;1. **Développeur :** supprimez la réponse désactivée de la demande, sauf si la configuration de compte prévue change.<br>2. **Administrateur :** vérifiez l&#39;état activé de ce champ ; l&#39;activation doit être une décision de stratégie délibérée, et non une solution de contournement du formatage.<br>3. **Développeur :** actualisez les paramètres et renvoyez la baie complète appropriée. |
| Champ &#39;<fieldId>&#39; incompatibilité de type : attendue &#39;<type>&#39; | &#x200B;1. **Développeur :** utilisez le type de la définition renvoyée ou omettez le type de réponse ; conservez la valeur correctement saisie.<br>2. **Administrateur :** vérifiez le type de champ configuré et le contrôle de formulaire prévu. Les auteurs ne modifient pas cela en publiant le contenu du cours.<br>3. **Développeur :** réessayez avec la définition/valeur correcte ; le score/la date/la durée du système nécessitent toujours les formes de leurs objets. |
| Champ &#39;<fieldId>&#39; a une valeur non valide | &#x200B;1. **Développeur/élève :** indiquez une valeur valide. Les réponses obligatoires ne peuvent pas être Null et les réponses `TEXT` ne doivent pas contenir les séquences rejetées répertoriées dans [Valeurs de champ autorisées](#allowed-field-values).<br>2. **Administrateur :** vérifiez le type, l&#39;état activé et l&#39;état obligatoire de la définition. Ne remplacez pas une autorisation ou une vérification de contenu via des paramètres d&#39;interface utilisateur sans rapport.<br>3. **Développeur :** envoyez la valeur corrigée et confirmez-la dans la réponse. |
| Champ &#39;<fieldId>&#39; valeur doit être un nombre compris dans la plage d&#39;entiers | &#x200B;1. **Développeur :** envoyez un scalaire compatible avec l&#39;entier dans la plage d&#39;entiers, et non un objet ou une valeur fractionnaire/sous forme de chaîne qui ne peut pas être analysée.<br>2. **Administrateur :** confirmez que la définition prévue est un NOMBRE scalaire et non le champ de score structuré.<br>3. **Développeur :** réessayez avec la réponse numérique corrigée. |
| Champ &#39;<fieldId>&#39; valeur doit être booléenne (true/false) | &#x200B;1. **Développeur :** envoyez un fichier JSON true ou false ; n’utilisez pas yes/no ou 1/0.<br>2. **Administrateur :** vérifiez que le champ est CHECKBOX et que l&#39;intégration utilise le contrôle approprié.<br>3. **Développeur :** réessayez et inspectez la valeur booléenne. |
| Champ &#39;<fieldId>La valeur n&#39;est pas une option valide | &#x200B;1. **Développeur :** envoyez l&#39;option_id actuelle à partir des options de ce champ, et non un libellé d&#39;affichage.<br>2. **Administrateur :** passez en revue la liste déroulante configurée et ses ID d’option ; le développeur actualise les paramètres après les modifications d’option.<br>3. **Développeur :** réessayez à l&#39;aide de l&#39;ID d&#39;option du champ sélectionné. |
| Champ &#39;<fieldId>&#39; doit être un horodatage UTC ISO 8601 valide | &#x200B;1. **Développeur :** envoyez un horodatage UTC ISO 8601 valide avec Z ; le message détaillé inclut un exemple d&#39;horodatage.<br>2. **Administrateur :** confirmez la définition d&#39;HORODATAGE scalaire prévue. Pour le champ de date système, le développeur utilise l’objet date à la place. Aucune modification de l&#39;interface utilisateur ne répare une chaîne d&#39;horodatage non valide.<br>3. **Développeur :** réessayez la valeur correctement formée et lisez-la à nouveau. |
| Champ &#39;<fieldId>&#39; a un type non pris en charge | &#x200B;1. **Développeur :** utilisez une combinaison définition/valeur prise en charge ; JSON_OBJECT concerne les champs système structurés, et non un objet personnalisé arbitraire.<br>2. **Administrateur :** vérifiez le type configuré du champ ; ne réinterprétez pas une définition désactivée ou incompatible dans le client.<br>3. **Développeur :** actualisez les paramètres et soumettez la forme de réponse prise en charge. |

### Échecs de score, de date et de durée

Ces échecs utilisent également **400 ERROR_BAD_REQUEST**. Les réponses structurées facultatives vides ne créent pas de valeurs d’apprentissage par défaut.

| Message ou condition | Étapes de dépannage ordonnées |
| --- | --- |
| le champ score doit contenir les valeurs numériques max_score et completed_score | &#x200B;1. **Développeur :** envoyez un objet score avec les deux clés renseignées. Si la réponse est facultative et inconnue, omettez-la à la place.<br>2. **Administrateur :** vérifiez si le score est activé et obligatoire. Aucun paramètre d&#39;évaluation de l&#39;auteur ne remplit un score d&#39;apprentissage externe.<br>3. **Développeur :** réessayez le score complet et confirmez ses valeurs stockées. |
| le champ de score max_score et le score atteint doivent être entiers | &#x200B;1. **Développeur :** utilisez des valeurs entiers, et non des fractions ou des chaînes non numériques.<br>2. **Administrateur :** confirmez la définition de score structurée ; aucun paramètre d&#39;interface utilisateur ne répare le JSON numérique.<br>3. **Développeur :** réessayez avec des entiers valides. |
| max_score ne peut pas être négatif | &#x200B;1. **Développeur/élève :** corrigez le score maximal à un entier non négatif et assurez-vous que les données d&#39;apprentissage sont exactes.<br>2. **Administrateur :** examinez les exigences de champ de score, pas les notes de cours sans rapport.<br>3. **Développeur :** envoyez le score corrigé ; conservez également le score obtenu non négatif dans l&#39;intégration. |
| le score obtenu ne peut pas dépasser le score max | &#x200B;1. **Développeur/élève :** score maximal ou obtenu correct en fonction du résultat réel.<br>2. **Administrateur :** vérifiez la définition de score ; un changement d&#39;autorisation n&#39;est pas un correctif numérique.<br>3. **Développeur :** réessayez et inspectez les deux valeurs de score. |
| la valeur du champ de date doit être un objet JSON avec au moins l’une des options start_date ou end_date fournies | &#x200B;1. **Développeur :** utilisez l&#39;objet date indiqué dans ce guide et incluez une date_début ou une date_fin valide si nécessaire/remplie ; le texte d&#39;erreur complet inclut également l&#39;exemple d&#39;objet.<br>2. **Administrateur :** la date de révision est activée/la configuration obligatoire. Aucun paramètre de module Auteur ne fournit cette valeur.<br>3. **Développeur :** réessayez l&#39;entrée de date correctement formée. |
| La valeur du champ « date_début » ou « date_fin » doit être un horodatage UTC ISO 8601 valide | &#x200B;1. **Développeur :** corrigez la chaîne d&#39;horodatage nommée dans l&#39;objet date.<br>2. **Administrateur :** confirmez les exigences de champ de date ; aucune modification de l&#39;interface utilisateur ne rend valide une chaîne d&#39;horodatage non valide.<br>3. **Développeur :** réessayez les valeurs UTC valides et confirmez la navigation par date sous fields[].value. |
| start_date doit être antérieure ou égale à end_date | &#x200B;1. **Développeur/élève :** corrigez l&#39;ordre chronologique pour refléter l&#39;expérience d&#39;apprentissage réelle.<br>2. **Administrateur :** vérifiez la définition de la date ; il n&#39;y a pas de remplacement d&#39;auteur/autorisation pour les dates inversées.<br>3. **Développeur :** réessayez et inspectez les deux dates renvoyées. |
| start_date ne doit pas être antérieure à 1900-01-01T00:00:00Z | &#x200B;1. **Développeur/élève :** corrigez une valeur historique non valide pour une date de début prise en charge précise.<br>2. **Administrateur :** passez en revue les exigences de date ; ne créez pas une date uniquement pour ignorer la validation.<br>3. **Développeur :** envoyez la valeur prise en charge corrigée. |
| la valeur du champ de durée doit être un objet JSON avec timeSpan et period fournis | &#x200B;1. **Développeur :** fournissez l&#39;objet de durée complète ; le message complet inclut un exemple timeSpan/period.<br>2. **Administrateur :** la durée de la révision est activée/la configuration obligatoire. Aucun paramètre de durée de cours d&#39;auteur ne remplit cette réponse externe.<br>3. **Développeur :** réessayez avec les deux valeurs et inspectez le résultat. |
| durée timeSpan doit être un entier positif | &#x200B;1. **Développeur/élève :** indiquez un entier positif précis. N&#39;utilisez pas de valeurs nulles, négatives ou fractionnaires.<br>2. **Administrateur :** confirmez la définition de durée prévue ; aucun paramètre d&#39;interface utilisateur ne corrige un nombre non valide.<br>3. **Développeur :** réessayez et lisez la valeur de durée. |
| la durée doit être de MINUTES, HEURES, JOURS, SEMAINES, MOIS, ANNÉES (sensible à la casse) | &#x200B;1. **Développeur :** utilisez l&#39;une de ces valeurs majuscules exactes.<br>2. **Développeur :** formatage correct de la demande ; aucun changement d&#39;interface utilisateur administrateur/auteur n&#39;est nécessaire pour la casse des lettres.<br>3. **Développeur :** réessayez l&#39;objet de durée complète. |

### Échecs de pièces jointes

Ces échecs utilisent **400 ERROR_BAD_REQUEST**, sauf si un autre prérequis échoue plus tôt.

| Message ou condition | Étapes de dépannage ordonnées |
| --- | --- |
| submissionUrl est obligatoire | &#x200B;1. **Développeur :** terminez le téléchargement pris en charge et incluez l&#39;URL S3 réelle lors de la création.<br>2. **Administrateur :** vérifiez les pièces jointes activées/la configuration obligatoire. Modifiez la stratégie uniquement si cela est prévu, sans ignorer les preuves requises.<br>3. **Développeur :** réessayez le corps de la création complet et inspectez l&#39;URL de pièce jointe renvoyée. |
| submissionUrl n’est pas accepté lorsque le champ de pièces jointes est désactivé | &#x200B;1. **Développeur :** supprimez la nouvelle URL de la demande lorsque les pièces jointes ne sont pas autorisées.<br>2. **Administrateur :** vérifiez l&#39;état activé des pièces jointes prévues. Un paramètre d&#39;autorisation ou d&#39;auteur ne le contourne pas.<br>3. **Développeur :** actualisez les paramètres et renvoyez la demande appropriée. |
| submissionUrl doit être une URL S3 valide | &#x200B;1. **Développeur :** utilisez l&#39;URL de téléchargement S3 HTTPS prise en charge terminée, et non un chemin local, un site arbitraire ou un exemple d&#39;URL CDN.<br>2. **Administrateur/développeur d&#39;intégration :** vérifiez l&#39;autorisation de lecture de l&#39;élève pour les informations de chargement/appels de signature pris en charge ; l&#39;administrateur vérifie si les pièces jointes sont acceptées. Aucun paramètre d&#39;interface utilisateur ne corrige une URL incorrecte.<br>3. **Développeur :** réessayez avec l&#39;URL réelle du fichier chargé et confirmez le résultat. |
| Champ &#39;<fieldId>&#39; de type FILE_UPLOAD doit être fourni en tant que submissionUrl, et non dans des champs | &#x200B;1. **Développeur :** déplacez la gestion des pièces jointes vers attributes.submissionUrl et supprimez la réponse FILE_UPLOAD.<br>2. **Administrateur :** vérifiez la configuration des pièces jointes ; ne modifiez pas le type de valeur pour prétendre que le contenu du fichier est du texte.<br>3. **Développeur :** envoyez le corps correctement formé. |
| Échec du téléchargement de l&#39;envoi à partir de S3 ou échec du téléchargement de l&#39;envoi vers CDN | &#x200B;1. **Développeur :** vérifiez que le téléchargement réellement pris en charge existe et que l&#39;URL est intacte ; supprimez les secrets des exemples de diagnostic.<br>2. **Administrateur/développeur d&#39;intégration :** vérifiez l&#39;autorisation du workflow de téléchargement ; l&#39;administrateur confirme la configuration des pièces jointes. Les échecs de transfert/service ne sont pas corrigés via les paramètres du cours d&#39;auteur.<br>3. **Développeur :** soumissions Inspect existantes avant de relancer la création ; signaler un échec de transfert persistant avec les détails de la demande biffés. |

Une URL CDN existante reconnue sur le PUT peut être ignorée sans erreur. Confirmez le remplacement de la pièce jointe à partir de l’URL stockée renvoyée, et non à partir d’un seul état de réussite.

### Défaillances internes et résultats incertains

1. **Développeur :** état d’Inspect, errorId/code, titre et source.info biffé. Certaines échecs internes ou de retour de ressource utilisent 400 avec **Une erreur interne s&#39;est produite** ; ne supposez pas que toutes les 400 sont une erreur de format JSON.
2. **Développeur :** lisez la liste/les détails de l&#39;élève pour déterminer si le changement prévu s&#39;est produit avant de répéter une mutation. Conservez l’ID cible et les valeurs prévues disponibles.
3. **Administrateur d&#39;intégration :** vérifiez que l&#39;autorisation de l&#39;application est toujours valide. **Administrateur :** confirmez le compte et la configuration prévus. Ni le rôle ni l’auteur ne doivent modifier des paramètres indépendants pour masquer une défaillance de service.
4. **Développeur/support :** réessayez les lectures appropriées avec des retards limités lorsque la défaillance est temporaire. Transférez les erreurs persistantes avec la méthode/le chemin d’accès, l’état HTTP, les champs d’erreur pertinents et les configurations/ID biffés. N’incluez pas de jetons, de secrets, de valeurs de signature, d’URL de preuve sensibles ou de diagnostics internes.

## Notes d’utilisation importantes

- **En attente n&#39;est pas approuvé.** Le POST crée un enregistrement en attente. Ni une création réussie, ni un certificat chargé ne signifie que la révision est terminée.
- **Seuls les enregistrements de l’élève sont exposés ici.** Il n&#39;y a pas de filtre ID utilisateur pris en charge ou d&#39;itinéraire d&#39;administration/de création/de mise à jour dans cette famille.
- **Le mot de PUT ne remplace pas toutes les ressources.** Les attributs d’écriture omis restent inchangés, tandis qu’un tableau de champs fournis remplace le tableau de réponses stocké. Les réponses facultatives omises dans ce tableau ne sont pas automatiquement fusionnées.
- **Il n&#39;y a pas d&#39;opération de suppression/effacement ici.** La valeur Null, missing ou empty submissionUrl ne supprime pas de pièce jointe ; une URL CDN renvoyée n&#39;est pas une nouvelle entrée de pièce jointe.
- **Les champs en lecture seule restent en lecture seule.** Envoyez le titre en tant que réponse de champ, et non attributes.title. Le statut, la source de création, les horodatages et les informations du réviseur ne sont pas modifiables par le biais de ces écritures.
- **L&#39;ID de chemin contrôle le PUT.** Un ID de corps n’est pas une vérification d’égalité d’identité, de prévention des doublons ou de simultanéité. Omettez-le.
- **La désactivation des fonctionnalités ne ferme pas les enregistrements en attente existants.** Les envois détenus en attente peuvent rester éligibles pour la mise à jour. Lorsque cette option est désactivée, la validation des champs de base pour ces modifications suit les définitions de base par défaut au lieu de supposer que les remplacements de base stockés restent actifs ; examinez les réponses de base requises avec l’administrateur si la validation des champs diffère de la configuration stockée affichée.
- **Aucune valeur de fantaisie n&#39;est remplie.** Le score, la durée ou les dates d’apprentissage omis ne deviennent pas des dates d’accomplissement ou d’achèvement par défaut. Les horodatages créés/modifiés par le serveur sont distincts des dates d’apprentissage soumises.
- **L&#39;absence n&#39;est pas une preuve de non-existence.** Les attributs nulles et la liaison du réviseur peuvent être omis ; les modifications du cycle de vie de l&#39;utilisateur peuvent supprimer les informations d&#39;identification de révision sans effacer l&#39;état de révision.
- **La pagination n&#39;est pas un flux de modification.** Les enregistrements modifiés peuvent être déplacés entre les pages décalées ; il n’y a pas de curseur pris en charge, de requête Modifié depuis, de point de contrôle durable ou de flux de suppression ici.
- **Un lien suivant n&#39;est pas une garantie.** Cela peut générer une page vide ou au-delà du plafond décalé. Des limites positives, des contrôles d’origine et des dispositifs de protection à liens répétés sont nécessaires pour une navigation fiable sur les pages.
- **Ne dépend pas d&#39;une entrée ignorée.** Les attributs inconnus et les clés de requête non prises en charge ne permettent pas d’ajouter de fonctionnalités. L’option Inclure non prise en charge affecte les limites de liste et les ID peuvent affecter la génération du lien suivant sans sélectionner de lot pris en charge.
- **Ces envois correspondent à des dossiers d’apprentissage distincts.** Ne pensez pas que cette famille inscrit l&#39;élève à une formation, met à jour la progression du cours ou délivre une récompense ALM comme effet secondaire.

## Création de workflows communs

### Création d’un formulaire de soumission basé sur la configuration

1. Obtenir l’autorisation de lecture/écriture de l’élève pour le workflow prévu.
2. Lisez GET /externalLearningSettings. Cochez l’état activé avant la création de l’offre ; les enregistrements propres existants peuvent toujours être affichés lorsque de nouvelles soumissions sont désactivées.
3. Présenter les champs principaux/personnalisés activés en utilisant les étiquettes renvoyées, les types de valeurs, l’ordre et les valeurs obligatoires. Cochez une case pour les valeurs booléennes et les ID d’option réels pour les valeurs de la liste déroulante.
4. Conserver les entrées de pièce jointe séparément des réponses ordinaires. Déterminez si le champ Pièces jointes accepte ou nécessite un téléchargement.
5. Conservez les ID de champ et les ID d’option de la réponse avec le formulaire. Actualisez les définitions avant d’envoyer un formulaire obsolète après les modifications de la configuration.
6. Soumettre uniquement les attributs autorisés et afficher l’ID/le statut de la soumission retourné. N’envoyez pas de champs de révision ou d’horodatage en lecture seule dans un formulaire.

### Soumettre l’apprentissage avec des preuves

1. Confirmez que l’apprentissage et les preuves appartiennent à l’élève authentifié.
2. Lisez les exigences actuelles en matière de champs/pièces jointes avec accès en lecture à l’élève.
3. Terminez le téléchargement pris en charge en utilisant ses informations de téléchargement et ses exigences de signature. Gardez les informations d’identification de téléchargement et les URL sensibles privées.
4. Envoyez le POST /externalLearnings avec l’URL S3 réelle et le tableau des réponses complet requis.
5. Handle 201 Créé et conserver data.id. Afficher le statut en attente renvoyé et les informations de pièces jointes stockées disponibles.
6. Lire l’enregistrement ultérieurement pour connaître l’état de la révision. Ne déduisez pas l’approbation d’un e-mail, d’un téléchargement de fichier ou d’une réussite HTTP uniquement.

### Réviser une soumission en attente

1. Découvrez l’ID de soumission propre à partir de la création ou de la liste de l’élève.
2. Lisez les détails actuels et confirmez le statut en attente avant de modifier. Le réviseur peut modifier l’état lorsque le formulaire de l’élève est ouvert.
3. Actualiser les paramètres. Construisez le tableau de réponses prévu complet, en conservant les réponses facultatives qui doivent rester stockées.
4. Envoyez un PUT avec cette baie, une nouvelle URL S3 prise en charge en cas de remplacement de la preuve, ou les deux. Omettez un attribut qui doit rester inchangé.
5. Comparez l&#39;enregistrement retourné avec les valeurs prévues. Gérer 409 en lisant l’état de révision actuel plutôt que de retenter la même modification.
6. Pour un enregistrement approuvé/rejeté, utilisez le flux de travaux de nouvelle soumission/révision approprié ; ces API ne le rouvrent pas.

### Actualiser l’historique des envois d’un élève

1. Démarrez GET /externalLearnings au décalage 0 avec une limite positive et le même contexte d’élève/de compte tout au long de l’analyse.
2. Traitez chaque membre de données et comparez les enregistrements à l’aide du type et de l’ID. Traiter modifiedAt comme des informations renvoyées, et non comme un filtre modifié depuis pris en charge.
3. Suivez les liens suivants uniquement sur l’origine régionale approuvée et sous le décalage 5 000. Arrêter si les résultats sont vides ou si la suite est absente.
4. Protégez-vous des enregistrements en double, des enregistrements déplacés et des liens répétés pendant que l’historique de l’élève change.
5. Démarrer les actualisations ultérieures à partir de la première page. N&#39;enregistrez pas un décalage ou un curseur inventé comme position de synchronisation durable.

## Préparation pour le lancement

| Vérifier | Propriétaire | Confirmation |
| --- | --- | --- |
| Compte régional et contexte de l’élève | Administrateur/développeur d’intégration | L’autorisation et les demandes utilisent l’hôte attribué et l’élève prévu |
| Subventions OAuth requises | Administrateur d’intégration | Les lectures utilisent l&#39;élève:read ; les écritures utilisent l&#39;élève:write ; un workflow combiné possède les deux |
| Configuration du compte et des champs | Administrateur/développeur | Les paramètres lus fournissent les champs activés/obligatoires actuels et les ID de champ/option réels |
| Écrire la forme du corps | Développeur | enveloppe data/type/attributes ; only fields/submissionUrl ; no copied-only values or body ID |
| Précision de la valeur d’apprentissage | Élève/développeur | Dates/durée/score valides et informations d’apprentissage véridiques ; aucune valeur par défaut fabriquée |
| Flux de preuves | Développeur/Administrateur | URL de téléchargement prise en charge terminée réelle et configuration de pièce jointe appropriée |
| Création/mise à jour des résultats | Développeur | Poignée 201 pour le POST, 200 pour le PUT et confirmation des identifiants/champs/statuts réels |
| Verrouillages de propriété et de révision | Développeur/Réviseur | Les modifications entre propriétaires et approuvées/rejetées sont traitées sans solutions de contournement des autorisations |
| Pagination et inclusion | Développeur | Limites positives, plafond décalé, gestion des liens vides/répétés ; aucune touche include/filter/ID/cursor non prise en charge |
| Confidentialité et récupération | Développeur/Administrateur d’intégration | Aucun secret ou URL de preuve sensible dans les journaux/exemples ; vérification des écritures incertaines avant nouvelle tentative |

Utilisez un compte de test pour les créations représentatives, les mises à jour en attente, la validation des champs, la gestion des pièces jointes et le comportement d’état de révision. Préparez un enregistrement d’assistance biffé contenant la méthode/le chemin d’accès, l’état HTTP, les champs d’erreur publics pertinents et l’action prévue. Conservez la preuve de l’action de l’application séparément des jetons au porteur et des preuves personnelles.

## FAQ

**Un jeton d’administration peut-il lire toutes les demandes d’apprentissage externe ?**
Non. Les cinq opérations de cette famille sont réservées aux élèves et concernent le compte/les envois de l’élève authentifié. La configuration administrative et les responsabilités de révision sont distinctes de ces points de terminaison publics.

**L&#39;apprentissage externe est-il identique à un profil d&#39;inscription externe ?**
Non. Cette famille enregistre les envois d&#39;apprentissage externes. Il ne crée pas de profil d&#39;enregistrement d&#39;utilisateur externe et n&#39;effectue pas de workflow d&#39;inscription.

**Pourquoi crée-t-il un retour 201 lorsque le panneau de référence affiche 200 ?**
Gérer **201 créé** avec la ressource externalLearning renvoyée pour le POST /externalLearnings. Conservez data.id et confirmez le statut/les réponses de cette ressource.

**Existe-t-il une opération de PATCH ?**
Non. La mise à jour utilise le PUT /externalLearnings/{id}. Les attributs omis sont conservés ; un tableau de champs fournis remplace les réponses stockées.

**Puis-je envoyer uniquement le score modifié dans un tableau de champs ?**
Uniquement si cette baie de disques contient également l&#39;ensemble de réponses stockées prévu complet et remplit les champs obligatoires activés. Un tableau de remplacement ne fusionne pas les réponses inchangées de l&#39;enregistrement précédent.

**Puis-je modifier attributes.title, status ou reviewerComment ?**
Non. Modifiez la réponse au titre dans les champs. Les statuts/commentaires de révision, la source de création et les horodatages sont en lecture seule pour ces mutations.

**Puis-je modifier une soumission rejetée ou rouvrir une soumission approuvée ?**
Pas avec ce PUT. Les envois approuvés et rejetés sont verrouillés pour les modifications des élèves. Utilisez un flux de travail de nouvelle soumission/révision approprié lorsqu’un nouvel enregistrement est nécessaire.

**Pourquoi une mise à jour en attente peut-elle toujours fonctionner si elle est activée est fausse ?**
Les propres enregistrements en attente existants présentent une exception d&#39;éligibilité de mise à jour. La nouvelle création reste bloquée et les restrictions de propriété, de validation des champs et d’état de révision s’appliquent toujours.

**Dois-je envoyer une URL CDN ou une URL S3 ?**
Pour une création avec des preuves, utilisez l’URL de téléchargement S3 réellement prise en charge. Pour le remplacement des pièces jointes dans le PUT, utilisez une nouvelle URL S3 prise en charge. Une URL CDN renvoyée reconnue sur le PUT ne remplace pas la pièce jointe stockée ; elle est ignorée à cette fin.

**Comment supprimer une pièce jointe ?**
Aucune opération de suppression de pièces jointes n&#39;est prise en charge ici. SubmissionUrl manquante, nulle ou vide ne l&#39;efface pas.

**Où puis-je obtenir les ID des champs personnalisés et des options déroulantes ?**
Lisez GET /externalLearningSettings. Les ID de champ se trouvent dans coreFields/customFields ; les ID d&#39;option d&#39;une liste déroulante se trouvent dans ses options[].option_id. Les étiquettes et les UUID générés par le client ne sont pas des substituts.

**Puis-je utiliser include=reviewerUserId ou un chemin de réviseur plus approfondi ?**
Non. Il n’existe aucun chemin d’inclusion pris en charge pour ces cinq opérations. Lire le lien de réviseur disponible et utiliser un GET /users/{id} autorisé séparément ; faire correspondre le type et l&#39;ID et respecter la visibilité de l&#39;utilisateur.

**Un réviseur absent signifie-t-il que l&#39;enregistrement n&#39;a jamais été révisé ?**
Pas nécessairement. La liaison et d&#39;autres valeurs nullables peuvent être omises, y compris après une modification du cycle de vie de l&#39;utilisateur. Utilisez l’état disponible et l’horodatage de révision plutôt que d’inventer une identité.

**Puis-je enregistrer un curseur ou un décalage pour ma prochaine synchronisation ?**
Aucun curseur pris en charge n’existe ici et les pages décalées ne sont pas des points de contrôle durables. Commencez un nouveau balayage et utilisez des limites positives, le plafond décalé et des mesures de protection en double ou à liaisons répétées.

**Toutes les 400 signifient-elles que mon fichier JSON est incorrect ?**
Non. Inspect affiche le titre réel, le code/errorId et source.info. Certains échecs internes ou de retour de résultat utilisent 400, et une mutation peut être terminée avant que sa ressource puisse être retournée. Vérifiez l’état avant de réessayer le POST.

## &#x200B;17. Ressources supplémentaires

- [Choisissez la référence API Swagger États-Unis, UE ou APAC](#test-in-the-swagger-api-reference).
- [Manuel du développeur Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/integration/developer-manual).
- [Guide de l&#39;utilisateur Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/user-guide).

Utilisez la référence régionale pour l’hôte affecté au compte. Sélectionnez Rôle pour modifier la vue API et non les autorisations de l’application. Conservez les jetons et les données personnelles en dehors des exemples de requête, d’URL, de boucle et de réponse partagés.
