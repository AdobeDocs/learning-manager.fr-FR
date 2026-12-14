---
title: API d’apprentissage par les réseaux sociaux Adobe Learning Manager - Guide du développeur
description: Créez des expériences d’apprentissage par les réseaux sociaux avec des profils, des forums, des publications, des commentaires et des réponses.
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 5%
---

# API d’apprentissage par les réseaux sociaux Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Connectez les élèves et les discussions avec les API d’apprentissage par les réseaux sociaux Adobe Learning Manager. Utilisez les profils sociaux, les forums, les publications, les commentaires et les réponses pour créer une expérience de connexion autorisée.

Ce guide couvre 46 opérations. Les ID et valeurs de demande sont illustratifs : remplacez-les par des enregistrements d’un compte de test avant d’envoyer une écriture. Le format JSON de réponse est abrégé pour afficher les clés pertinentes et ne garantit pas que chaque attribut est renvoyé pour chaque appelant.

## Table des matières

1. [Portée et mappage des ressources](#scope)
2. [Matrice des opérations et des rôles](#matrix)
3. [Configuration du compte et de l’intégration](#setup)
4. [Authentification et référence API régionale](#authentication)
5. [ID, charges, pagination et limites](#conventions)
6. [Référence du champ de ressource](#fields)
7. [Inclure les procédures pas à pas](#includes)
- [Profil de réseau social](#social-profile)
- [Tableau](#board)
- [Publier](#post)
- [Commentaire](#comment)
- [Répondre](#reply)
- [Résolution des erreurs](#errors)
- [Workflows et FAQ](#workflows)

<a id="scope"></a>

## Portée et mappage des ressources

Utilisez ces API pour connecter des profils d’élève et des discussions dans une expérience d’apprentissage par les réseaux sociaux connectée. Le guide suit cet ordre : **Profil de réseau social, Forum, Publication, Commentaire, Réponse**. Un post appartient à un forum, un commentaire appartient à un post, et une réponse appartient à un commentaire. La lecture d&#39;un profil social est utile pour présenter un élève, mais ce n&#39;est pas un premier appel obligatoire pour chaque écriture.

| groupe d’API | Opérations | Ressource principale | Tâche standard |
| --- | --- | --- | --- |
| profil social | 6 | socialProfile | Lire les statistiques d&#39;activité et suivre les personnes. |
| panorama | 14 | forum, utilisateur, searchResult | Découvrez des forums, gérez les détails des forums pris en charge et recherchez des personnes dans un contexte de forum. |
| publication | 10 | publication | Contenu des discussions, questions et sondages Publish. |
| commentaire | 8 | commentaire | Discutez d’une publication et marquez une réponse à une question lorsque cela est autorisé. |
| répondre | 8 | répondre | Continuer un fil de commentaires. |

Les 46 opérations sont des API de contexte d’élève. Les fonctionnalités de l’interface utilisateur administrative n’en font pas des API contextuelles d’administration. Les types de ressources et les noms de paramètres respectent la casse.

<a id="matrix"></a>

## Matrice des opérations et des rôles

Chaque ligne ci-dessous n’est pas disponible dans le contexte d’administration. Les tarifs sont les demandes par minute. Les subventions OAuth énumérées ensemble sont déclarées ensemble pour l’opération.

| # | Opération | Subventions OAuth pour les élèves | Contexte d’administration | Fréquence |
| --- | --- | --- | --- | --- |
| 1 | [GET /socialProfiles](#endpoint-1) | `learner:read` | Non disponible | 15 |
| 2 | [GET /socialProfiles/{id}](#endpoint-2) | `learner:read` | Non disponible | 15 |
| 3 | [GET /socialProfiles/{id}/suivi](#endpoint-3) | `learner:read` | Non disponible | 15 |
| 4 | [GET /socialProfiles/{id}/abonnés](#endpoint-4) | `learner:read` | Non disponible | 15 |
| 5 | [POST /socialProfiles/{id}/abonnés](#endpoint-5) | `learner:write` | Non disponible | 15 |
| 6 | [DELETE /socialProfiles/{id}/abonnés](#endpoint-6) | `learner:write` | Non disponible | 15 |
| 7 | [GET/tableaux](#endpoint-7) | `learner:read` | Non disponible | 10 |
| 8 | [GET /boards/{id}](#endpoint-8) | `learner:read` | Non disponible | 15 |
| 9 | [POST/tableaux](#endpoint-9) | `learner:read`, `learner:write` | Non disponible | 15 |
| 10 | [PATCH /boards/{id}](#endpoint-10) | `learner:read`, `learner:write` | Non disponible | 15 |
| 11 | [DELETE /boards/{id}](#endpoint-11) | `learner:write` | Non disponible | 15 |
| 12 | [POST /boards/{id}/favori](#endpoint-12) | `learner:write` | Non disponible | 15 |
| 13 | [DELETE /boards/{id}/favori](#endpoint-13) | `learner:write` | Non disponible | 15 |
| 14 | [GET /boards/{id}/modérateurs](#endpoint-14) | `learner:read` | Non disponible | 15 |
| 15 | [POST /boards/{id}/modérateurs](#endpoint-15) | `learner:write` | Non disponible | 15 |
| 16 | [GET /boards/{id}/users](#endpoint-16) | `learner:read` | Non disponible | 15 |
| 17 | [POST /boards/{id}/users](#endpoint-17) | `learner:write` | Non disponible | 15 |
| 18 | [POST /boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | Non disponible | 15 |
| 19 | [POST /boards/{id}/views](#endpoint-19) | `learner:write` | Non disponible | 15 |
| 20 | [GET /social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | Non disponible | 15 |
| 21 | [GET /boards/{id}/posts](#endpoint-21) | `learner:read` | Non disponible | 15 |
| 22 | [POST /boards/{id}/posts](#endpoint-22) | `learner:read`, `learner:write` | Non disponible | 15 |
| 23 | [GET /posts](#endpoint-23) | `learner:read` | Non disponible | 15 |
| 24 | [GET /posts/{id}](#endpoint-24) | `learner:read` | Non disponible | 15 |
| 25 | [PATCH /posts/{id}](#endpoint-25) | `learner:read`, `learner:write` | Non disponible | 15 |
| 26 | [DELETE /posts/{id}](#endpoint-26) | `learner:read`, `learner:write` | Non disponible | 15 |
| 27 | [POST /posts/{id}/pollvote](#endpoint-27) | `learner:write` | Non disponible | 15 |
| 28 | [POST /posts/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | Non disponible | 15 |
| 29 | [POST /posts/{id}/vote](#endpoint-29) | `learner:read`, `learner:write` | Non disponible | 15 |
| 30 | [DELETE /posts/{id}/vote](#endpoint-30) | `learner:read`, `learner:write` | Non disponible | 15 |
| 31 | [GET /posts/{id}/comments](#endpoint-31) | `learner:read` | Non disponible | 15 |
| 32 | [POST /posts/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | Non disponible | 15 |
| 33 | [GET /comments/{id}](#endpoint-33) | `learner:read` | Non disponible | 15 |
| 34 | [PATCH /comments/{id}](#endpoint-34) | `learner:read`, `learner:write` | Non disponible | 15 |
| 35 | [DELETE /comments/{id}](#endpoint-35) | `learner:read`, `learner:write` | Non disponible | 15 |
| 36 | [POST /comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | Non disponible | 15 |
| 37 | [POST /comments/{id}/vote](#endpoint-37) | `learner:read`, `learner:write` | Non disponible | 15 |
| 38 | [DELETE /comments/{id}/vote](#endpoint-38) | `learner:read`, `learner:write` | Non disponible | 15 |
| 39 | [GET /commentaires/{id}/réponses](#endpoint-39) | `learner:read` | Non disponible | 15 |
| 40 | [POST /comments/{id}/réponses](#endpoint-40) | `learner:read`, `learner:write` | Non disponible | 15 |
| 41 | [GET /réponses/{id}](#endpoint-41) | `learner:read` | Non disponible | 15 |
| 42 | [PATCH /réponses/{id}](#endpoint-42) | `learner:read`, `learner:write` | Non disponible | 15 |
| 43 | [DELETE /réponses/{id}](#endpoint-43) | `learner:read`, `learner:write` | Non disponible | 15 |
| 44 | [POST /réponses/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | Non disponible | 15 |
| 45 | [POST /réponses/{id}/vote](#endpoint-45) | `learner:read`, `learner:write` | Non disponible | 15 |
| 46 | [DELETE /réponses/{id}/vote](#endpoint-46) | `learner:read`, `learner:write` | Non disponible | 15 |

### Autorisations au niveau de l’objet

Les autorisations OAuth dans le tableau ci-dessus déterminent si votre application peut appeler une opération. L’Apprentissage par les réseaux sociaux vérifie ensuite l’élève connecté par rapport au forum, à la publication, au commentaire ou à la réponse que la demande nomme. Un élève dont le jeton dispose de la bonne autorisation peut toujours être rejeté.

Un forum est visible par un élève lorsqu’il est actif et que l’élève fait partie de son public ou qu’il est membre du forum privé. Les paramètres utilisateur spécial n’accordent pas l’appartenance à un forum privé.

| Objet | Action et fonctionnement | Qui est autorisé | Notes |
| --- | --- | --- | --- |
| Tableau | Créer : [POST /boards](#endpoint-9) | Un élève avec l’autorisation de création de forums | Le compte le définit sous **Autorisations de création de forums** : tous les élèves ou un groupe d’élèves approuvé. Le créateur est l&#39;appelant. |
| Tableau | Lecture : [GET/tableaux](#endpoint-7), [GET/tableaux/{id}](#endpoint-8) | Un élève qui peut voir le tableau | Les listes ne renvoient que les tableaux visibles par l’élève. |
| Tableau | Modifier ou supprimer : [PATCH /boards/{id}](#endpoint-10), [DELETE /boards/{id}](#endpoint-11) | Un modérateur du forum | Un membre ordinaire ou un spectateur ordinaire est rejeté. |
| Tableau | Ajouter des modérateurs : [POST /boards/{id}/modératrices](#endpoint-15) | Un modérateur du forum | |
| Tableau | Ajouter des utilisateurs : [POST /boards/{id}/users](#endpoint-17) | Un modérateur du forum, sur un forum PRIVÉ | Les forums publics et restreints renvoient HTTP 400. |
| Tableau | Favori, afficher et signaler : [POST /boards/{id}/favori](#endpoint-12), [DELETE /boards/{id}/favori](#endpoint-13), [POST /boards/{id}/views](#endpoint-19), [POST /boards/{id}/reportAbuse](#endpoint-18) | Un élève qui peut voir le tableau | |
| Publier | Lecture : [GET /boards/{id}/posts](#endpoint-21), [GET /posts](#endpoint-23), [GET /posts/{id}](#endpoint-24) | Un élève qui peut voir le tableau | Une seule lecture peut renvoyer une publication active, inactive ou retirée à un tel élève. Une publication supprimée renvoie HTTP 400. |
| Publier | Créer : [POST /boards/{id}/posts](#endpoint-22) | Un élève autorisé à publier sur le forum | L&#39;attribut `postingAllowed` de la ressource forum donne une indication de contexte d&#39;appelant. Le propriétaire est toujours l&#39;appelant. |
| Publier | Modifier le contenu : [PATCH /posts/{id}](#endpoint-25) | Propriétaire de la publication uniquement | Un modérateur de forum ou un administrateur est rejeté. |
| Publier | Modifiez l&#39;épingle : [PATCH /posts/{id}](#endpoint-25) avec une autre valeur `isPinned` | Le propriétaire de la publication qui est également modérateur du forum ou administrateur | Seule l’épingle change dans cette demande. |
| Publier | Supprimer : [DELETE /posts/{id}](#endpoint-26) | Le propriétaire de la publication ou un modérateur du forum | |
| Publier | Vote, rapport et vote : [POST /posts/{id}/vote](#endpoint-29), [DELETE /posts/{id}/vote](#endpoint-30), [POST /posts/{id}/reportAbuse](#endpoint-28), [POST /posts/{id}/pollvote](#endpoint-27) | Un élève qui peut voir le tableau | Un vote ou un rapport nécessite un poste actif sur un forum actif. Un vote de sondage nécessite un `optionId` qui appartient au sondage. |
| Commentaire | Lecture : [GET /posts/{id}/commentaires](#endpoint-31), [GET /commentaires/{id}](#endpoint-33) | Un élève qui peut voir le tableau | |
| Commentaire | Créer : [POST /posts/{id}/comments](#endpoint-32) | Un élève qui peut voir le tableau | La publication doit être active. |
| Commentaire | Modifier le texte : [PATCH /comments/{id}](#endpoint-34) | Propriétaire du commentaire uniquement | Un modérateur, un administrateur et le propriétaire de la publication sont rejetés pour une modification de texte. |
| Commentaire | Marquer ou démarquer une réponse correcte : [PATCH /comments/{id}](#endpoint-34) avec `isCorrectAnswer` | Le propriétaire de la publication QUESTION uniquement | Un commentateur qui ne possède pas la publication est rejeté. Une publication d&#39;un autre type renvoie HTTP 400 `Post is not of type QUESTION`. |
| Commentaire | Supprimer : [DELETE /comments/{id}](#endpoint-35) | Le propriétaire du commentaire ou un modérateur du forum | |
| Commentaire | Vote et rapport : [POST /comments/{id}/vote](#endpoint-37), [DELETE /comments/{id}/vote](#endpoint-38), [POST /comments/{id}/reportAbuse](#endpoint-36) | Un élève qui peut voir le tableau | Le commentaire, sa publication et le forum doivent être actifs. |
| Répondre | Lecture : [GET /commentaires/{id}/réponses](#endpoint-39), [GET /réponses/{id}](#endpoint-41) | Un élève qui peut voir le tableau | |
| Répondre | Créer : [POST /comments/{id}/réponses](#endpoint-40) | Un élève qui peut voir le tableau | Le commentaire doit être actif. |
| Répondre | Modifier : [PATCH /réponses/{id}](#endpoint-42) | Propriétaire de la réponse uniquement | Le propriétaire de la publication, le propriétaire du commentaire, un modérateur et un administrateur sont rejetés. |
| Répondre | Supprimer : [DELETE /réponses/{id}](#endpoint-43) | Le propriétaire de la réponse ou un modérateur du forum | |
| Répondre | Vote et rapport : [POST /réponses/{id}/vote](#endpoint-45), [DELETE /réponses/{id}/vote](#endpoint-46), [POST /réponses/{id}/reportAbuse](#endpoint-44) | Un élève qui peut voir le tableau | La réponse, son poste et le forum doivent être actifs. |

Une vérification de propriété, de modérateur ou de visibilité ayant échoué renvoie HTTP 401 avec le titre `Unauthorized Access` et non `source.info`. Un objet manquant ou inactif renvoie HTTP 400 avec un titre et `source.info` ; voir [Résolution des erreurs](#errors). Les modifications sont effectuées par le propriétaire uniquement. Par conséquent, une modification de contenu qui échoue avec la version 401 n’est pas corrigée par un jeton de modérateur ou d’administrateur.

<a id="setup"></a>

## Configuration du compte et de l’intégration

### Administrateur d’intégration

1. Dans l’application Administrateur d’intégration, enregistrez une application avec les subventions OAuth des élèves requises par ses opérations.
2. Obtenir un jeton d’accès individuel au contexte de l’élève pour l’utilisateur connecté. Utilisez `learner:read` pour les autorisations de lecture et d&#39;écriture répertoriées dans chaque opération.
3. Conservez les secrets d’application et les informations d’identification administratives sur un serveur de confiance. Une opération `learner:write` peut également nécessiter `learner:read` si l&#39;application effectue un GET de confirmation.
4. Confirmez la zone géographique du compte et le public approuvé avant de présenter le profil, le forum ou les données utilisateur.

### L’administrateur

1. Ouvrez **Apprentissage par les réseaux sociaux > Paramètres** et activez l&#39;apprentissage par les réseaux sociaux pour la population cible. Pour la première configuration, le contrôle Activer est également disponible sur la page Activité.
2. Configurez l’étendue de l’élève interne en utilisant la caractéristique utilisateur ou le champ actif applicable. Configurez l’étendue de l’élève externe à l’aide du profil externe prévu.
3. Vérifiez les **autorisations de création de forum** avant qu’un élève ne crée un forum. Choisissez tous les élèves ou un groupe d&#39;élèves approuvé en fonction de la stratégie de compte.
4. Choisissez le mode de curation de contenu applicable et configurez l’expertise et les experts en la matière pour le workflow de curation pris en charge.
5. Configurez des groupes d&#39;utilisateurs spéciaux uniquement lorsqu&#39;une participation entre plusieurs portées est prévue. Les paramètres utilisateur spécial ne sont pas des autorisations OAuth et ils n’accordent pas d’adhésion à un conseil privé.
6. Confirmez que les compétences utilisées par les forums sont actives et appartiennent au compte.

L’aide de l’administrateur décrit une période de propagation allant jusqu’à 60 minutes pour les modifications pertinentes de la portée, de la création du forum et des paramètres d’utilisateur spécial. N’utilisez pas ces conseils sur l’interface utilisateur comme une réponse garantie ou un temps de traitement pour une demande d’API individuelle.

Les appels API d’apprentissage par les réseaux sociaux vérifient que l’apprentissage par les réseaux sociaux est activé pour le compte et l’appelant avant de valider les paramètres de la demande. S&#39;il n&#39;est pas activé, l&#39;appel est rejeté avec HTTP 401 et le titre `Unauthorized Access`, sans `source.info`. L’API conserve un résultat activé jusqu’à 30 minutes par utilisateur, de sorte que les appels peuvent continuer à fonctionner jusqu’à 30 minutes après la désactivation de l’apprentissage par les réseaux sociaux.

### Participants au forum et auteurs

Utilisez l’interface utilisateur Apprentissage par les réseaux sociaux pour vérifier le forum sélectionné et son public actuel avant de le modifier. Le partage de groupe d’utilisateurs au sein d’un forum privé est un workflow distinct de l’interface utilisateur administrative. Les corps d’appartenance de ce guide identifient les utilisateurs individuels. Un rôle d’auteur en lui-même n’accorde pas de jeton d’élève, d’autorisation de gestion de forum ou d’autorisation pour modifier la publication d’une autre personne.

Pour les réponses aux questions, distinguez le **propriétaire du post** du **propriétaire du commentaire**. Le propriétaire de la publication contrôle le marqueur de réponse correcte ; le propriétaire du commentaire contrôle le contenu du commentaire. Un modérateur de forum ou un administrateur ne peut pas se substituer à ces contrôles de propriété sur les opérations du PATCH de contenu.

<a id="authentication"></a>

## Authentification, zones géographiques et sécurité en écriture

Ces opérations nécessitent un élève connecté et un jeton OAuth associé au contexte de l’élève. **Les portées sont des octrois OAuth, pas des rôles de compte.** Une autorisation `admin:read` ou `admin:write` n&#39;est pas un sur-ensemble de l&#39;accès des élèves. La sélection d’un rôle dans la référence API modifie les opérations affichées, et non les autorisations d’un jeton existant.

<a id="api-reference"></a>

### Test dans la référence API

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence US](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Ouvrir la référence UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Ouvrir la référence APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| France | [Ouvrir la référence France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Ouvrez la référence de la région affectée au compte. Utilisez le même hôte pour les autorisations et les demandes.
2. Dans **Sélectionner un rôle**, choisissez **Élève**. Choisir **Administrateur** ne fournit pas les opérations d&#39;apprentissage par les réseaux sociaux décrites ici.
3. Sélectionnez **Autoriser** et autorisez l’application pour l’élève et le compte corrects.
4. Développez le groupe d’API et l’opération correspondante. Remplacez les exemples d’ID de chemin et de valeurs de requête par les ID du compte de test. Pour une écriture JSON-body, collez son exemple JSON distinct dans le champ body.
5. Sélectionnez **Tester !**. Vérifiez l&#39;**URL de demande**, la valeur **Curl** générée, ainsi que l&#39;état et le corps de la réponse.
6. Biffez les jetons d’accès, les données personnelles, les URL de médias signés et les secrets d’application avant de partager une sortie.

**Essayez-le ! envoie une demande réelle.** Utilisez un compte de test pour la création de forums, les modifications d’abonnement, les publications, les commentaires, les réponses, les votes et les suppressions. Ne testez pas les modifications destructives par rapport au contenu de production de l’élève.

### En-têtes de demande

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour une demande avec un corps JSON, envoyez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Tous les chemins de requête ci-dessous commencent par /primeapi/v2. Ajoutez-y un préfixe avec l’hôte d’API attribué au compte. Les actions de POST sans corps et de DELETE ne doivent pas être réécrites en tant que demandes JSON-body non documentées.

### Confidentialité et récupération

Utilisez un contexte d’élève autorisé par utilisateur connecté. Ces API ne sont pas une source de données d’utilisateur anonyme ou partagé. Réduisez les données de profil et de mention affichées dans l’application et ne transformez pas les classements des réseaux sociaux à l’échelle du compte en annuaire des utilisateurs sans restriction.

Conserver l&#39;opération et la cible prévues avant une écriture. Après un dépassement de délai ou une erreur, vérifiez l’objet ou la liste en cours avant de réessayer. En particulier, une demande de création de tableau qui a échoué peut laisser un tableau sans l’association de compétences prévue. N’utilisez pas l’option de restauration, de prévention des doublons ou de résultat identique.

<a id="conventions"></a>

## ID, charges, pagination et limites

<a id="ids"></a>

### Obtenir les bons ID

| ID ou valeur | Télécharger depuis | Utilisez-le pour |
| --- | --- | --- |
| ID utilisateur actuel | `GET /user`: `data.id` | Appels de profil social en libre-service et identification de l&#39;appelant. |
| Autre ID utilisateur | `GET /users` ou `GET /users/{id}` : utilisateur renvoyé `data.id` | Suivez les cibles, les membres du forum, les modérateurs et les filtres utilisateur pris en charge. La découverte des élèves reste soumise à sa propre visibilité. |
| ID de profil de réseau social | `GET /socialProfiles` : `data[].id` ; il correspond à l&#39;ID utilisateur | `GET /socialProfiles/{id}` et chemins de liste de suivi. Un utilisateur de compte n’a pas nécessairement d’enregistrement de statistiques sociales. |
| ID du forum | `GET /boards` : `data[].id` ou `POST /boards` : `data.id` | Détails du forum, appartenance, publications, favoris, rapports, vues et recherche d’utilisateurs du forum. |
| ID de publication | `GET /boards/{id}/posts` ou `GET /posts` : `data[].id` ; réponse de création `data.id` | Publier les détails, les commentaires, le vote par sondage, les votes par post et les rapports par post. |
| ID du commentaire | `GET /posts/{id}/comments` : `data[].id` ; réponse de création `data.id` | Détails des commentaires, réponses, votes de commentaires et rapports de commentaires. |
| ID de réponse | `GET /comments/{id}/replies` : `data[].id` ; réponse de création `data.id` | Détails des réponses, votes de réponse et rapports de réponse. Ne remplacez pas un ID de commentaire. |
| ID de définition de compétence | `GET /skills` ou `GET /skills/{id}` : compétence renvoyée `data.id` | Associations de compétences de tableau et filter.board.skills. Utilisez des ID de compétence numériques actifs, et non des ID de niveau de compétence ou des ID d’exemple complexes. |
| Poll optionId | `GET /posts/{id}` : options dans la chaîne JSON à `data.attributes.otherData` | `POST /posts/{id}/pollvote`. Utilisez une option renvoyée pour ce sondage. |

`GET /user`, /users et /skills sont des API de découverte d’ID en dehors de ces cinq groupes. Leur autorisation de lecture est `learner:read` dans le contexte de l’élève ou `admin:read` dans le contexte de l’administrateur. Un appel de découverte d’administrateur n’autorise pas l’écriture Apprentissage par les réseaux sociaux. Utiliser le même compte et la même région pour la détection et l&#39;opération ultérieure.

Conservez les ID sous forme de chaînes exactement telles qu’elles sont renvoyées. Les ID d’utilisateur, de forum, de publication, de commentaire et de réponse identifient des ressources différentes même lorsque les valeurs semblent similaires. Ne divisez pas un ID, ne pluralisez pas un type pour inventer un point de terminaison ou ne remplacez pas un ID numérique par un UUID. Les exemples utilisent des pseudo-ID et des noms ; il est nécessaire de les remplacer, et aucun pseudo-ID ne garantit le succès.

### Familles de charge utile

Les écritures de ressources ordinaires utilisent un objet de données avec type, attributs et toutes relations prises en charge. L’appartenance au forum et les ajouts de modérateurs utilisent plutôt un ensemble de données d’identifiants utilisateur. Les champs lisibles d&#39;une ressource ne sont pas automatiquement accessibles en écriture.

Utiliser un minimum de corps. Les décomptes, les horodatages, le statut de vote calculé et plusieurs autres champs de réponse ne sont pas des modifications. Les types corrects restent importants même lorsqu’un champ est ignoré. Un ID de corps est omis lors de la création et doit correspondre au chemin sur le PATCH. L’URI détermine le forum parent, la publication ou le commentaire pour une création d’enfant.

### Pagination

Les listes décalées commencent à la page[offset]=0 et utilisent normalement la page[limit]=10. Le maximum normal est de 10 avec et sans inclusion. Utilisez un format de page positif ; une page de format zéro peut produire une suite qui ne progresse pas.

Seule la recherche d&#39;utilisateur de forum utilise la page[curseur] dans ce guide. Utilisez les liens renvoyés.suite suivante pour le même compte, le même élève, les mêmes filtres, inclusions et la même commande. Un curseur n&#39;est pas un point de contrôle de synchronisation durable, un instantané stable ou un flux de données de type « Exactement une fois ». Lancez une nouvelle analyse pour une exécution de synchronisation ultérieure et évitez les continuations répétées.

La modification des listes peut produire des doublons, des omissions ou des données associées partiellement disponibles. Suivez les ressources par type et id, et non par position de tableau. Une page courte ou une relation manquante n’est pas un signal de suppression universel.

### Lots et taux d&#39;ID de requête

La requête ID est publiée sur `GET /boards`, `GET /boards/{id}/posts`, `GET /posts/{id}/comments` et `GET /comments/{id}/replies`. Envoyez une liste de 10 ID au maximum, séparés par des virgules. Le mode ID peut contourner la gestion ordinaire du format de page, mais il ne contourne pas les contraintes de compte ou de chemin parent. La limite de requête 10-ID ne définit pas de limite d’appartenance-corps JSON.

`GET /boards` publie 10 demandes par minute. Une opération sur deux publie ici 15 demandes par minute. Passez des appels et évitez les rafales. Utilisez le taux indiqué pour l’opération plutôt que de copier une limite à partir d’une autre famille d’API.

### Exemples de demande de pagination et de réponse

#### Exemple de décalage

Utilisez un format de page délibérément petit de 2. Ces enregistrements fictifs montrent comment fonctionne une continuation de décalage lorsqu’une page complète est renvoyée.

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

Suivez links.next sans modifier le tri, le filtre, la taille de la page, le compte ou le contexte de l’élève. L’URL affichée concerne un compte américain ; utilisez l’hôte affecté au compte réel. Évitez une répétition et ne réutilisez pas une liste de décalages comme point de contrôle incrémentiel durable.

#### Exemple de curseur

Pour une recherche d’utilisateur de tableau, commencez sans curseur. Si la réponse fournit links.next, suivez l&#39;URL renvoyée ou réutilisez sa valeur page[curseur] pour le même contexte de requête.

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-return-cursor est un pseudo-substitut pour une suite opaque retournée par le service, et non un curseur valide à coller dans une requête dynamique. Ne dériver pas un curseur d&#39;un ID utilisateur et ne pas le décoder pour créer un point de contrôle de synchronisation. Démarrez une nouvelle séquence de recherche lorsque la requête, l&#39;inclusion ou le contexte de l&#39;élève change.

<a id="fields"></a>

## Champ de ressource et référence de relation

Les listes utilisent des données sous forme de tableau, tandis que les détails utilisent un objet de données. Chaque ressource de niveau supérieur a un type et un ID. Lire les valeurs ordinaires des attributs. La liaison de relation contient uniquement le type et l’ID liés ; utilisez une inclusion ou une lecture détaillée autorisée pour l’objet associé complet. La présence des attributs peut différer selon le contexte de l&#39;appelant et la disponibilité des données.

### Profil de réseau social

| Touche JSON exacte | Type | Limite d’utilisation/d’écriture |
| --- | --- | --- |
| `data.id` | String | ID utilisateur. Utilisez `GET /user`, `GET /users` ou `GET /socialProfiles` pour l’ID approprié. |
| `data.type` | String | profil social. |
| `data.attributes.postCount` | Entier | Nombre de publications retournées ; non accessible en écriture dans ces opérations. |
| `data.attributes.commentCount` | Entier | Nombre de commentaires renvoyés ; non modifiable. |
| `data.attributes.followerCount` | Entier | Nombre d’abonnés retournés ; suivi/désabonnement sont des actions distinctes. |
| `data.attributes.socialPoints` | Entier | Points de réseau social renvoyés ; filter.window ne convertit pas ce résultat en un total pour fenêtre uniquement. |
| `data.attributes.windowedStats.postCount` | Entier | Nombre de publications intégrées pour la fenêtre allTime/7/14/30 sélectionnée de la liste. |
| `data.attributes.user` | Objet | Attributs utilisateur incorporés, et non `relationships.user`. L&#39;objet incorporé omet l&#39;id ; utilisez `data.id`. |

### Tableau

| Touche JSON exacte | Type | Limite d’utilisation/d’écriture |
| --- | --- | --- |
| `data.attributes.name` | String | Nom non vide obligatoire lors de la création et du PATCH. |
| `data.attributes.description` | String | Description simple ; champ d’écriture pris en charge. |
| `data.attributes.richTextdescription` | String | Orthographe publiée exacte. Le texte enrichi non vide est prioritaire pour une écriture de description. |
| `data.attributes.visibility` | String | PUBLIC, PRIVÉ ou RESTREINT ; requis pour la création et le PATCH. |
| `data.attributes.state` | String | État du cycle de vie de lecture. Utiliser ACTIVE dans les exemples et DELETE pour la suppression ; ne pas PATCH DELETED/RETIRED. |
| `data.attributes.url` | String | URL du tableau renvoyé ; ne l’utilisez pas comme point de terminaison ID ou OAuth. |
| `data.attributes.activityLevel` | String | Classification d&#39;activité renvoyée, et non un score d&#39;activité inscriptible. |
| `data.attributes.dateCreated / dateUpdated` | String | Informations de date renvoyées ; horodatages non modifiables. |
| `data.attributes.postCount / viewsCount / userCount` | Entier | Compteurs renvoyés ; pas de modifications directes. Afficher l’enregistrement est une action distincte. |
| `data.attributes.isFavorite` | Booléen | Marqueur favori de l&#39;appelant ; utilisez le POST/DELETE préféré plutôt que le PATCH. |
| `data.attributes.postingAllowed` | Booléen | Indication du contexte de l’appelant renvoyée, et non une autorisation OAuth ou de propriétaire de contenu. |
| `data.relationships.createdBy.data` | Identificateur | type=id utilisateur et créateur. La création utilise l&#39;appelant ; il ne s&#39;agit pas d&#39;un contrôle de création en tant qu&#39;utilisateur. |
| `data.relationships.skills.data[]` | tableau d&#39;Identifiants | type=skill avec les ID de définition de compétence de `GET /skills`. Liaison d&#39;association de compétence non vide prise en charge. |

### Publier

| Touche JSON exacte | Type | Limite d’utilisation/d’écriture |
| --- | --- | --- |
| `data.attributes.text / richText` | String | Contenu. Le texte enrichi non vide est prioritaire ; un post-PATCH sans texte peut l’effacer. |
| `data.attributes.postingType` | String | DEFAULT, QUESTION ou POLL pour les écritures de post fournies. |
| `data.attributes.state` | String | État du cycle de vie en lecture ; l’état post-écriture fourni accepte ACTIF. Utiliser le DELETE pour la suppression. |
| `data.attributes.otherData` | String | Pour POLL, chaîne JSON contenant son tableau d’options. Il ne s’agit pas d’un tableau d’attributs JSON directs. |
| `data.attributes.thumbnailUrl` | String | Valeur de vignette saisie facultative lors de l’utilisation. |
| `data.attributes.isPinned` | String | Forme de chaîne telle que « true » ou « false », et non booléenne JSON. |
| `data.attributes.isAnswered` | Booléen | Marqueur de réponse renvoyé. false peut l’effacer dans le PATCH du propriétaire ; true ne sélectionne pas de commentaire de réponse. |
| `data.attributes.isCurated` | Booléen | Les informations de curation renvoyées sont présentes, mais pas une modification directe. |
| `data.attributes.dateCreated / dateUpdated` | String | Dates renvoyées ; dateUpdated peut inclure une activité. Horodatage non accessible en écriture. |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | Entier | Compteurs renvoyés ; utiliser les actions prises en charge distinctes. |
| `data.attributes.myVoteStatus` | String | Informations sur le vote de l&#39;appelant retournées ; pas une valeur de requête de vote ou une commande de vote inscriptible. |
| `data.attributes.pollStats` | String | Statistiques de sondage retournées si présentes ; non inscriptibles. |
| `data.attributes.myPoll.optionId` | Entier | Sélection de l’appelant intégrée le cas échéant ; utilisez pollvote pour soumettre un ID d’option réel. |
| `data.attributes.myPoll.dateCreated` | String | L’horodatage de la sélection a été renvoyé ; aucun ID autonome de sélection de sondage n’est exposé ici. |
| `data.attributes.resource` | Objet | Attributs de ressources incorporés. Ce n&#39;est pas une liaison `relationships.resource`. |
| `data.relationships.createdBy.data` | Identificateur | Propriétaire du post : type=utilisateur et id. Le PATCH de contenu utilise le contexte d’élève de ce propriétaire. |
| `data.relationships.parent.data` | Identificateur | type=board et l&#39;ID du forum parent réel. |
| `data.relationships.userMentions.data[]` | tableau d&#39;Identifiants | Liaison utilisateur renvoyée pour les mentions. Non transmis en tant que création/modification de mention garantie par ces organismes. |

### Commentaire

| Touche JSON exacte | Type | Limite d’utilisation/d’écriture |
| --- | --- | --- |
| `data.attributes.text / richText` | String | Commenter le contenu ; le texte enrichi non vide est prioritaire. La modification de contenu nécessite le propriétaire du commentaire. |
| `data.attributes.otherData` | String | Données supplémentaires facultatives lorsqu’elles sont utilisées. |
| `data.attributes.commentMarker` | String | Marqueur de position du contenu lorsqu’il est utilisé ; pas d’ID de publication/de commentaire. |
| `data.attributes.isPinned` | String | Valeur d’épingle de chaîne, et non booléenne JSON. |
| `data.attributes.isCorrectAnswer` | Booléen | La modification nécessite le propriétaire parent de la publication QUESTION. |
| `data.attributes.state` | String | État de cycle de vie renvoyé ; non transféré en tant que transition d&#39;écriture de contenu. |
| `data.attributes.dateCreated / dateUpdated` | String | Horodatages renvoyés ; non accessibles en écriture. |
| `data.attributes.upVote / downVote / replyCount` | Entier | Compteurs renvoyés ; pas de modifications directes. |
| `data.attributes.myVoteStatus` | String | Informations sur le vote de l’appelant retournées ; attribut de vote non modifiable. |
| `data.attributes.resource` | Objet | Attributs de ressources incorporés lorsqu’ils sont présents. |
| `data.relationships.createdBy.data` | Identificateur | type=user et l&#39;ID du propriétaire du commentaire. |
| `data.relationships.parent.data` | Identificateur | type=post et l&#39;ID de post parent. |
| `data.relationships.userMentions.data[]` | tableau d&#39;Identifiants | Liaison de la mention de l’utilisateur renvoyé ; n’accorde pas lui-même l’autorisation d’écriture/balise. |

### Répondre

| Touche JSON exacte | Type | Limite d’utilisation/d’écriture |
| --- | --- | --- |
| `data.attributes.text / richText` | String | Contenu de réponse ; le texte enrichi non vide est prioritaire. Le PATCH de contenu nécessite le propriétaire de la réponse. |
| `data.attributes.otherData` | String | Données supplémentaires facultatives lorsqu’elles sont utilisées. |
| `data.attributes.isPinned` | String | Valeur d’épingle de chaîne, et non booléenne JSON. |
| `data.attributes.state` | String | État de cycle de vie renvoyé ; non transféré en tant que transition d&#39;écriture de contenu. |
| `data.attributes.dateCreated / dateUpdated` | String | Horodatages renvoyés ; non accessibles en écriture. |
| `data.attributes.upVote / downVote` | Entier | Compteurs renvoyés ; utiliser des actions de vote plutôt que d&#39;écrire des compteurs. |
| `data.attributes.myVoteStatus` | String | Informations de vote de l&#39;appelant retournées ; pas une commande d&#39;entrée. |
| `data.attributes.resource` | Objet | Attributs de ressources incorporés lorsqu’ils sont présents. |
| `data.relationships.createdBy.data` | Identificateur | type=user et l&#39;ID de propriétaire de la réponse. |
| `data.relationships.parent.data` | Identificateur | type=comment et l&#39;ID du commentaire parent. |
| `data.relationships.userMentions.data[]` | tableau d&#39;Identifiants | Liaison de mention d’utilisateur renvoyée ; action d’écriture/balise non garantie. |

### Ressources sociales intégrées et données de sondage

| Touche JSON exacte | Type | Limite d’utilisation/d’écriture |
| --- | --- | --- |
| `attributes.resource.contentType` | String | Type de contenu de ressource renvoyé. Utilisez le workflow de contenu/chargement pris en charge par le compte prévu pour une écriture de ressource. |
| `attributes.resource.data` | String | Données de la ressource ou URL. Une ressource de création de commentaire/réponse fournie a besoin de données non vides. |
| `attributes.resource.sourceUrl` | String | URL source renvoyée le cas échéant ; non transférée en tant que modification ordinaire de la création de ressources dans ces corps de contenu. |
| `attributes.resource.state` | String | L’état renvoyé peut décrire le traitement/le succès/l’échec. Ce n&#39;est pas une garantie de délai de traitement. |
| `attributes.resource.duration` | Entier | Durée renvoyée en secondes ; non transférée en tant que modification de la durée du corps de contenu. |
| `attributes.resource.id` | Absent | Ces réponses incorporées ne fournissent pas d&#39;ID de ressource. N’inventez pas un filtre d’ID de ressource à partir de cet objet. |
| `attributes.myPoll` | Objet | Embedded optionId et dateCreated. Aucune liaison ID/type wrapper ou `relationships.myPoll` n&#39;est requise. |

### Développements d’utilisateur, de compétence et de niveau de compétence

Un utilisateur inclus est une ressource type=user de niveau supérieur avec son propre identifiant, ses propres attributs et ses propres relations autorisées. L&#39;objet `attributes.user` d&#39;un profil de réseau social est un objet d&#39;attributs incorporés, pas le même wrapper de niveau supérieur. Les champs Pair et Auto peuvent différer. Utilisez les champs de nom/avatar requis par l’application et ne divulguez pas les détails d’utilisateur privés simplement parce qu’ils apparaissent dans une liste de champs partagés.

| Ressource associée | Touches de champ à lire | Clés de relation |
| --- | --- | --- |
| l&#39;interface | `attributes.name`, avatarUrl, bio, contentLocale, email, enrollOnClick, fields, gamificationEnabled, lastLoginDate, metadata, pointsEarned, pointsReeded, preferencesResolution, profile, roles, state, timeZoneCode, uiLocale, userType, userUniqueId ; champ UUUID binUserId renvoyé | `relationships.account.data` et `relationships.manager.data` lorsque cela est autorisé. Tous les champs de pairs ou liens de responsables ne sont pas disponibles. |
| skill | `attributes.name`, description, état | `relationships.levels.data[]` avec type=skillLevel et ses propres ID. |
| skillLevel | `attributes.name`, niveau (chaîne), maxCredits (nombre), type le cas échéant | `relationships.skill.data` ; facultatif `relationships.badge.data` lorsqu&#39;il est renvoyé. |

Obtenez un ID de responsable à partir du `relationships.manager.data` ou du `GET /user?include=manager` d&#39;un utilisateur renvoyé lorsque cela est autorisé, puis utilisez un `GET /users/{id}` autorisé séparément. Obtenez un ID de compte de `GET /user?include=account` ou a renvoyé `relationships.account.data`. Il ne remplace pas l&#39;hôte régional ni un champ de corps dans ces opérations. Obtenez des ID de niveau de compétence à partir de `GET /skills/{skillId}?include=levels` ou de la liaison des niveaux renvoyés par la compétence. Si une liaison de badge facultative est utilisée pour l&#39;affichage, obtenez son ID de badge à partir du niveau de compétence retourné `relationships.badge.data` (par exemple, via `GET /skills/{skillId}?include=levels`), puis utilisez un `GET /badges/{id}` autorisé séparément. Ne remplacez pas un ID de badge par un ID de définition de compétence de forum.

### Résultat de la recherche d’utilisateur de forum

| Touche exacte | Signification |
| --- | --- |
| `data[].type` / id | Identité de la ressource principale searchResult. |
| `data[].attributes.name`, modelType, modelSubType, state, description | Les informations de recherche/d’affichage renvoyées sont renseignées. Cette recherche d’utilisateur de forum n’est pas une recherche de catalogue ou de cours. |
| `data[].attributes.snippets[].snippet` / snippetType | Extrait de texte incorporé et indication de champ de correspondance. Le texte d’extrait de code peut inclure un balisage de mise en surbrillance. |
| `data[].attributes.email` | Non renseigné en tant qu&#39;attribut de résultat de recherche d&#39;élève de niveau supérieur sur cette opération. Un extrait de code n’est pas une exportation par e-mail illimitée. |
| `data[].relationships.model.data` | Type/ID associé réel. La relation partagée est polymorphe ; l&#39;extension prise en charge par cette opération cible les utilisateurs. |
| inclus[] | Ressources complètes associées, le cas échéant ; jointure par type et par identifiant, et non par position dans les résultats de recherche. |

### Informations sur le corps et l’erreur du rapport

Les corps de rapport pour les publications, les commentaires et les réponses utilisent `data.type`=reportAbuse et `data.attributes.reason` comme chaîne. La création de rapports réussie ne renvoie aucune ressource de rapport. Les rapports du conseil d&#39;administration sont une action qui ne concerne personne. Pour les échecs de demande traités, lisez les informations d&#39;état/de titre/de source plates décrites dans [Résoudre les erreurs](#errors) et inspectez le code/errorId uniquement lorsqu&#39;il est présent.

Les attributs inconnus peuvent être ignorés, tandis que des types incorrects sur les champs reconnus peuvent toujours échouer. Utilisez les corps de point de terminaison minimaux et confirmez les valeurs prévues après chaque écriture ; ne collez pas une réponse entière dans le PATCH.

<a id="includes"></a>

## Utilisation de l’option Inclure pour récupérer les informations associées

### Lecture différente des attributs de liaison et incorporés

Utilisez l’option Inclure uniquement lorsque l’opération publie et consomme l’élément. Une requête clean est une requête sans requête include. Une réponse propre peut toujours contenir des liens de relation, des objets incorporés ou des utilisateurs de mention automatiquement inclus. Les exemples abrégés ci-dessous illustrent les touches de navigation ; ils ne garantissent pas que chaque objet lié ou attribut de pair est renvoyé.

| Emplacement de la réponse | Comment l’utiliser |
| --- | --- |
| données ou données[] | Ressource(s) principale(s) ; conserver à la fois le type et l’ID. |
| `data.attributes` | Attributs lisibles ordinaires et objets incorporés. |
| `data.relationships.<name>.data` | Liaison type/id associée. Un identifiant de liaison n’est pas l’objet associé complet. |
| inclus[] | Ressources associées complètes si disponibles ; correspondance par paire (type, id). |
| `attributes.user` / windowsStats sur un profil de réseau social | Attributs incorporés, et non `relationships.user` ou un wrapper d&#39;utilisateur inclus. Utiliser le profil `data.id` pour l&#39;ID utilisateur. |
| `attributes.resource` / myPoll sur le contenu | Valeurs incorporées, et non liaison d’ID à une ressource incluse distincte. |
| `meta.errors[]` si présent | Une réponse HTTP réussie peut contenir des informations de chargement partiel. La liaison associée peut également être omise lorsqu’elle ne peut pas être résolue. |

À chaque étape, associez le **type et l&#39;ID liés** à un objet dans inclus. Ne correspond pas à l&#39;ID seul ou à la position du tableau. Ne dérive pas un URI de suivi en pluralisant un type de ressource. Utilisez les points d’entrée détaillés ou de découverte d’ID pris en charge décrits dans ce guide.

La virgule demande généralement des chemins de relation frère, tels que createdBy, des compétences sur une lecture de tableau. Le point suit une chaîne, telle que skills.levels. **La recherche d&#39;utilisateur de forum est une exception :** utilisez un chemin séparé par des points par demande ; ne combinez pas ses extensions de modèle avec des virgules.

| Exemples : | Signification |
| --- | --- |
| createdBy, compétences | Créateur de forums et compétences associées. |
| skills.levels | Compétences de tableau, puis les niveaux de compétence liés. |
| parent.parent | Pour un commentaire : son post, puis le forum du post. Pour une réponse : son commentaire, puis le post du commentaire. |
| parent.parent.parent | Pour une réponse : commentaire, publication, puis forum. |
| model.manager | Pour la recherche d’utilisateur de forum : l’utilisateur lié, puis le responsable de cet utilisateur si cela est autorisé. |
| `data.relationships.parent` | Incorrect : les clés de conteneur de réponse ne sont pas des segments de chemin d’accès inclus. |
| `attributes.resource` | Syntaxe d’inclusion incorrecte : la ressource est un attribut incorporé à lire et non une expression de chemin de réponse à envoyer. |

Conservez les filtres, l’ordre et le format de page d’origine lors de l’ajout d’une inclusion. Commencez à la première page lorsque le contexte d’inclusion change et conservez le même contexte tout en suivant les étapes suivantes. Le nombre maximal de pages reste 10. Pour la recherche d’utilisateur de tableau, chaque chemin d’inclusion comporte un maximum de sept segments séparés par des points.

### Inclure le support par opération et rôle

| # | Opération | Inclure les élèves | Inclure les administrateurs | Extension/Alternative | La clé d’Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | Non publié/consommé | Non disponible | Lire user et windowsStats directement à partir des attributs retournés. | `data[].attributes.user` / windowsStats |
| 2 | `GET /socialProfiles/{id}` | Non publié/consommé | Non disponible | Lire user et windowsStats directement à partir des attributs retournés. | `data.attributes.user` / windowsStats |
| 3 | `GET /socialProfiles/{id}/followed` | Non publié/consommé | Non disponible | Lire user et windowsStats directement à partir des attributs retournés. | `data[].attributes.user` / windowsStats |
| 4 | `GET /socialProfiles/{id}/followers` | Non publié/consommé | Non disponible | Lire user et windowsStats directement à partir des attributs retournés. | `data[].attributes.user` / windowsStats |
| 5 | `POST /socialProfiles/{id}/followers` | Non publié/consommé | Non disponible | Lire user et windowsStats directement à partir des attributs retournés. | Aucun corps de ressource renvoyé. |
| 6 | `DELETE /socialProfiles/{id}/followers` | Non publié/consommé | Non disponible | Lire user et windowsStats directement à partir des attributs retournés. | Aucun corps de ressource renvoyé. |
| 7 | `GET /boards` | Publié | Non disponible | createdBy ; compétences ; puis compétences.niveaux | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | Publié | Non disponible | createdBy ; compétences ; puis compétences.niveaux | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 10 | `PATCH /boards/{id}` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 11 | `DELETE /boards/{id}` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 12 | `POST /boards/{id}/favorite` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 13 | `DELETE /boards/{id}/favorite` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 14 | `GET /boards/{id}/moderators` | Publié | Non disponible | compte ; responsable autorisé ou manager.manager | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | Aucun corps de ressource renvoyé. |
| 16 | `GET /boards/{id}/users` | Publié | Non disponible | compte ; responsable autorisé ou manager.manager | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | Aucun corps de ressource renvoyé. |
| 18 | `POST /boards/{id}/reportAbuse` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 19 | `POST /boards/{id}/views` | Publié mais ignoré | Non disponible | Utilisez `GET /boards/{id}` séparément pour les données de carte associées. | Aucun corps n&#39;est renvoyé. |
| 20 | `GET /social/board/{boardId}/user/search` | Publié | Non disponible | Un chemin par appel : modèle, puis model.manager si autorisé | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | Publié | Non disponible | parent ; createdBy ; puis parent.skills ou parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 23 | `GET /posts` | Publié | Non disponible | parent ; createdBy ; puis parent.skills ou parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | Publié | Non disponible | parent ; createdBy ; puis parent.skills ou parent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 26 | `DELETE /posts/{id}` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 27 | `POST /posts/{id}/pollvote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 28 | `POST /posts/{id}/reportAbuse` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | Aucun corps de ressource renvoyé. |
| 29 | `POST /posts/{id}/vote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 30 | `DELETE /posts/{id}/vote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 31 | `GET /posts/{id}/comments` | Publié | Non disponible | parent ; createdBy ; puis parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 33 | `GET /comments/{id}` | Publié | Non disponible | parent ; createdBy ; puis parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 35 | `DELETE /comments/{id}` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 36 | `POST /comments/{id}/reportAbuse` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | Aucun corps de ressource renvoyé. |
| 37 | `POST /comments/{id}/vote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 38 | `DELETE /comments/{id}/vote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 39 | `GET /comments/{id}/replies` | Publié | Non disponible | parent ; createdBy ; puis parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 41 | `GET /replies/{id}` | Publié | Non disponible | parent ; createdBy ; puis parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | La liaison de ressource renvoyée n&#39;ajoute pas de requête include à cette écriture. |
| 43 | `DELETE /replies/{id}` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 44 | `POST /replies/{id}/reportAbuse` | Non publié/consommé | Non disponible | Non inclus dans cette écriture ; utilisez son GET de confirmation le cas échéant. | Aucun corps de ressource renvoyé. |
| 45 | `POST /replies/{id}/vote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |
| 46 | `DELETE /replies/{id}/vote` | Non publié/consommé | Non disponible | Utilisez l&#39;opération de nettoyage ; aucune extension de ressource associée n&#39;est fournie. | Aucune réponse inclusive n’est promise. |

### Tableau : créateur, compétences et niveaux de compétence

Utilisez `learner:read` et un ID de tableau renvoyé par `GET /boards`. Les mêmes champs apparaissent sous les données[] pour la liste des forums. Remplacez chaque exemple d’ID par les valeurs du compte de test.

#### Commencez par un appel au tableau clair

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

Lisez `data.attributes.name` et la liaison disponible. `data.relationships.createdBy.data` est un identifiant utilisateur ; `data.relationships.skills.data[]` contient des identifiants de compétence. L&#39;exemple est lié uniquement, et ne garantit pas que les réponses propres ne contiennent jamais d&#39;objets inclus.

#### Ajouter le créateur

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

Suivez createdBy.data avec type=user/id=48213, recherchez cette paire dans inclus et lisez le `attributes.name` de l&#39;utilisateur correspondant. Ne pas lire un utilisateur complet à `relationships.createdBy.data.attributes`.

#### Ajout des compétences en même temps que le créateur

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Suivez chaque identifiant skills.data[] avec type=skill. Lisez l&#39;état `attributes.name` de la compétence correspondante et la liaison de ses niveaux. Les ID de définition de compétence proviennent de `GET /skills` ; les ID de niveau de compétence proviennent de la liaison des niveaux renvoyés ou de `GET /skills/{skillId}?include=levels`.

#### Passer des compétences aux niveaux

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

Commencez par faire correspondre le tableau -> compétence par type/id, puis suivez la compétence `relationships.levels.data[]` à type=skillLevel/id=5107_1. Niveau de lecture.`attributes.level` sous la forme d’une chaîne et de maxCredits sous la forme d’un nombre. L’exemple d’ID de niveau est une valeur renvoyée à titre indicatif ; ne le construisez pas à partir de l’ID de compétence.

### Publication : tableau des parents et compétences du tableau

Utilisez un ID de publication de `GET /boards/{id}/posts` ou `GET /posts`. Conservez le filtre de tri et d’état explicite de la liste lors du développement d’une réponse de liste.

#### Lire un post sans inclure

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

Lire `data.type`=post et `data.relationships.parent.data`. Le parent a type=board, pas type=post. Cette liaison fournit l&#39;ID de la carte pour les lectures ultérieures.

#### Résolution du panneau parent

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Faire correspondre parent.data type=board/id=72101 dans inclus. Lisez le `attributes.name` de ce forum et son propre lien créateur/compétence.

#### Élargir les compétences du forum

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

Le deuxième chemin d&#39;accès continue à partir des `relationships.skills.data[]` du forum, pas des attributs de la publication. Type de correspondance=skill/id=5107 et lisez son nom. parent.skills.levels peut continuer à utiliser la même relation de niveau de compétence retournée, le cas échéant.

### Commentaire : publication, puis forum

#### Commencer par un commentaire clair

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

La liaison parent du commentaire est type=post/id=93101. Son lien createdBy identifie le propriétaire du commentaire, pas le propriétaire de la question.

#### Résoudre le post

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Recherchez type=post/id=93101 dans inclus. Lisez PostType et le lien du créateur et du parent de la publication. Ces touches sont utiles pour le flux de travaux questions-réponses autorisé séparément.

#### Continuer vers le forum

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Suivez le message `relationships.parent.data` inclus dans type=board/id=72101. Faites correspondre cette paire en inclus et lisez son nom. Ne traitez pas parent.parent comme un deuxième attribut parent sur le commentaire principal.

### Réponse : commentaire, publication et forum

#### Commencez par une réponse claire

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

Le lien parent de la réponse est type=comment/id=112101. Il ne s’agit pas d’un identifiant de poste ou de conseil.

#### Résoudre le commentaire

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

Faire correspondre le commentaire parent dans inclus. Lisez son texte et son propre lien de publication. Ne réutilisez pas l’ID de réponse principal en tant qu’ID de commentaire.

#### Ajouter le post parent

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

Suivez le fichier parent.data du commentaire inclus sur type=post/id=93101. Lisez le texte de la publication, le type de publication et le lien du forum.

#### Continuer vers le forum

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

Parcourir la réponse -> commentaire -> publication -> tableau, type et ID correspondants à chaque étape. Les ressources correspondantes peuvent apparaître dans n’importe quel ordre dans inclus. Le chemin d’accès correspond à trois segments de relation et non à trois noms de conteneur JSON.

### Listes d’utilisateurs et de modérateurs du forum

Les deux lectures de listes renvoient des ressources utilisateur, mais elles représentent des rôles d’appartenance différents. Utilisez les relations autorisées de l’utilisateur pour une option include ; ne demandez pas include=board. Le même modèle d’extension s’applique à /moderators.

#### Lire une liste d’utilisateurs claire

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Lisez chaque utilisateur `data[].id` et les attributs d&#39;affichage requis. Une liste vide ne valide pas en elle-même l’existence d’un forum ni ne prouve l’existence d’aucun autre rôle de participant.

#### Ajout d’une relation de compte autorisée

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

Lorsque la relation de compte est disponible, la correspondance type=account/id=9011 est incluse. Obtenez les ID de compte à partir de la liaison de compte d&#39;utilisateur retournée ou de `GET /user?include=account`, et non à partir d&#39;un objet utilisateur incorporé de profil social. Une extension de gestionnaire autorisée suit le même modèle de liaison utilisateur ; une chaîne de gestionnaire de pairs privés peut être absente.

### Recherche d&#39;utilisateur de carte et modèle polymorphe

La ressource searchResult partagée a une relation de modèle polymorphe. Lisez le `relationships.model.data.type`/id réel avant de choisir comment naviguer dans l&#39;objet inclus. Cette opération entre les tableaux et les utilisateurs étend les utilisateurs ; la modification de l&#39;inclusion n&#39;est pas un moyen de rechercher un cours, un catalogue ou une autre famille de modèles.

#### Commencez par une recherche plus précise de l’utilisateur du forum

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

Le type principal est searchResult, tandis que la liaison de modèle a type=user. Faites correspondre en utilisant la liaison de modèle, et non en supposant que chaque ID principal appartient à un type d’utilisateur/de ressource arbitraire.

#### Demander l’utilisateur lié

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

Faites correspondre model.data type=user/id=48214 et lisez le `attributes.name` de l&#39;utilisateur inclus. Un attribut d&#39;e-mail de résultat de recherche d&#39;élève de niveau supérieur n&#39;est pas renseigné par cette opération.

#### Étendre avec un chemin de responsable, si possible

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

Si la liaison autorisée est renvoyée, faites d&#39;abord correspondre l&#39;utilisateur du modèle, puis le `relationships.manager.data` de cet utilisateur à type=user/id=48216. L’ID du responsable provient de la liaison renvoyée ou d’une lecture utilisateur autorisée distincte. Il s’agit d’un exemple de forme conditionnelle ; aucun gestionnaire n’est fabriqué lorsque la liaison est absente. Utilisez un seul chemin, model.manager, plutôt que include=model, model.manager.

### Lire du contenu incorporé sans inventer de relation

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

Dans cette forme abrégée, myPoll et resource sont des attributs incorporés. Lisez myPoll.optionId comme sélection renvoyée et resource.data comme valeur/URL de la ressource. Aucun des deux objets ne fournit d&#39;ID à utiliser comme filtre de ressources séparé dans ces cinq groupes. Les ID d&#39;option proviennent des options représentées par la chaîne otherData de la publication ; utilisez l&#39;un de ces ID d&#39;option réels dans pollvote. Les exemples d’URL sont des valeurs fictives et non des ressources téléchargées prêtes à l’emploi.

### Traitement des données manquantes et partiellement associées

1. Distinguez une clé de relation manquante, une liaison nulle/vide explicite, un identifiant sans son objet complet et un objet inclus disponible. N’inventez pas les attributs manquants.
2. Si une liaison est présente, effectuez une correspondance par type et par id ; si aucune correspondance n&#39;est disponible, maintenez la relation non résolue plutôt que de prétendre que l&#39;objet lié n&#39;existe pas.
3. Inspect `meta.errors` lorsqu&#39;il est renvoyé, et n&#39;oubliez pas que la liaison non résolue peut également être omise. Une réponse 200 ne prouve pas que toutes les extensions demandées sont terminées.
4. Utilisez le point de terminaison détaillé autorisé correct pour résoudre séparément les données nécessaires. Conservez le même compte/la même région et n’envoyez pas de jeton porteur vers une origine renvoyée non approuvée.
5. Administrateur ou participant au forum : vérifiez si l’objet et le public sous-jacents dans l’interface utilisateur présentent un problème d’accès/de données réel. L’intégration corrige un chemin non valide ; un auteur ne peut pas remplacer la visibilité des pairs ou la portée du jeton.

<a id="social-profile"></a>

## API de profil de réseau social

Lisez les statistiques sociales et suivez les gens. Un ID de profil social est égal à l’ID utilisateur, mais le résultat d’un profil social dépend des statistiques de réseaux sociaux disponibles.

<a id="endpoint-1"></a>

### Point de terminaison 1

**GET /socialProfiles**

Lisez les profils sociaux triés par points de réseaux sociaux ou par nombre de publications, avec une fenêtre de temps facultative après le nombre de publications.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un jeton d’élève pour le compte prévu. Considérez ce classement comme une vue d’activité sociale à l’échelle du compte, et non comme une réplique du tableau des scores de l’interface utilisateur ou un répertoire sans restriction.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | Chaîne ; default -socialPoints | Valeurs autorisées : socialPoints, -socialPoints, postCount, -postCount. |
| filter.window | Requête | Non | Chaîne ; allTime par défaut | Valeurs autorisées : allTime, 7, 14, 30. S’applique au nombre de publications fenêtrées, et non aux points sociaux à vie. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK. Réponse abrégée ; les attributs visibles dépendent de l’enregistrement renvoyé.

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; décalage par défaut 0 et limite 10 ; maximum normal 10. |
| Tri | Utilisez les quatre valeurs de tri autorisées. L’ordre décroissant correspondant est sélectionné par un signe moins. |
| Les élèves comprennent | Non publié ou consommé. Les détails de l’utilisateur et les statistiques fenêtrées sont des attributs incorporés, et non une extension include. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Type de champ incorrect | Utilisez une valeur sort et filter.window prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].id` et `data[].attributes`. Le nom d&#39;utilisateur est à `attributes.user.name`. Lisez `attributes.windowedStats.postCount` pour la fenêtre demandée et `attributes.socialPoints` pour les points de réseau social renvoyés.

**Notes d&#39;utilisation**

- Ne pas lire `attributes.user.id` : l&#39;objet utilisateur incorporé omet son ID. Le profil `data.id` est l&#39;ID utilisateur.
- La fenêtre modifie les statistiques de post-comptage, pas le total des points sociaux sur la vie. Commencez une nouvelle séquence de pages si le tri ou la fenêtre change.

<a id="endpoint-2"></a>

### Point de terminaison 2

**GET /socialProfiles/{id}**

Lisez les statistiques sociales et les détails d’utilisateur intégrés pour un utilisateur.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez l’ID utilisateur à partir de `GET /user`, de `GET /users` ou de la liste des profils. Un enregistrement d’utilisateur de compte seul ne garantit pas un enregistrement de statistiques sociales.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID utilisateur de `GET /user`, `GET /users` ou `GET /socialProfiles`. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une ressource socialProfile. Forme de succès abrégée :

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé. Les détails de l’utilisateur et les statistiques fenêtrées sont des attributs incorporés, et non une extension include. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | Le résultat de profil social demandé n’est pas disponible. | [Étapes ordonnées](#error-object) |
| 400 | Erreur générique. Vérifiez votre saisie. | Corrigez un ID utilisateur numérique incorrect. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data.id` en tant qu&#39;ID utilisateur. Lire les statistiques sous `data.attributes` et les détails de l&#39;utilisateur sous `data.attributes.user`. Aucune liaison `data.relationships.user` n&#39;est requise pour lire l&#39;utilisateur incorporé.

**Notes d&#39;utilisation**

- Aucun paramètre filter.window n&#39;est publié ici ; utilisez le point de terminaison de liste pour une fenêtre de post-comptage sélectionnée.
- Il ne s’agit pas d’une API permettant de modifier le nom, l’adresse électronique ou la biographie d’un utilisateur de compte.

<a id="endpoint-3"></a>

### Point de terminaison 3

**GET /socialProfiles/{id}/suivi**

Répertoriez les personnes suivies par l’élève authentifié.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Appelez `GET /user` avec le même jeton d’élève et utilisez son `data.id` dans le chemin d’accès. Cette opération est autonome.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID utilisateur actuel requis de `GET /user` avec ce même jeton. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | Chaîne ; date de création par défaut | Valeurs autorisées : dateCreated, -dateCreated. Commande la date de création de la relation suivante. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une liste de profils sociaux. Un tableau de données vide peut signifier que l’élève ne suit aucune personne correspondante.

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. |
| Tri | dateCreated ou -dateCreated ; dateCreated par défaut. |
| Les élèves comprennent | Non publié ou consommé. Les détails de l’utilisateur et les statistiques fenêtrées sont des attributs incorporés, et non une extension include. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Incompatibilité d’utilisateur | L’utilisateur dans la variable de chemin ne correspond pas à l’utilisateur actuel | [Étapes ordonnées](#error-self) |
| 400 | Type de champ incorrect | Utilisez une valeur de tri prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Chaque `data[].id` est un utilisateur suivi par l&#39;appelant. Utilisez cet ID pour son profil de réseau social ou pour une lecture d’utilisateur autorisée séparément.

**Notes d&#39;utilisation**

- La description de référence de l’API peut indiquer la direction opposée. Ce chemin renvoie les personnes suivies par l&#39;appelant.
- Ne remplacez pas l’ID d’une autre personne, même lorsque cette personne est visible dans l’interface utilisateur.

<a id="endpoint-4"></a>

### Point de terminaison 4

**GET /socialProfiles/{id}/abonnés**

Répertoriez les personnes qui suivent l’utilisateur identifié dans le chemin.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez l&#39;ID utilisateur cible renvoyé par `GET /users`, `GET /user` ou `GET /socialProfiles` dans le même compte.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID utilisateur de `GET /user`, `GET /users` ou `GET /socialProfiles`. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | Chaîne ; date de création par défaut | Valeurs autorisées : dateCreated, -dateCreated. Commande la date de création de la relation suivante. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une liste de profils sociaux. Forme abrégée :

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. |
| Tri | dateCreated ou -dateCreated ; dateCreated par défaut. |
| Les élèves comprennent | Non publié ou consommé. Les détails de l’utilisateur et les statistiques fenêtrées sont des attributs incorporés, et non une extension include. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Type de champ incorrect | Utilisez une valeur de tri prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Erreur générique. Vérifiez votre saisie. | Corrigez un ID utilisateur numérique incorrect. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Chaque `data[].id` identifie un abonné de l&#39;utilisateur du chemin d&#39;accès. Une liste vide n’établit pas que l’utilisateur du compte n’existe pas.

**Notes d&#39;utilisation**

- La description de référence de l’API peut indiquer la direction opposée. Ce chemin renvoie les abonnés de la cible, et non la liste des abonnés de la cible.

<a id="endpoint-5"></a>

### Point de terminaison 5

**POST /socialProfiles/{id}/abonnés**

Suivez un utilisateur actif dans le compte actuel en tant qu’élève authentifié.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Choisissez un autre utilisateur de test. Obtenez l&#39;ID cible de `GET /users` ou `GET /users/{id}` et vérifiez le compte prévu et l&#39;utilisateur actif. Un GET de confirmation nécessite également `learner:read`.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID utilisateur cible à suivre, à partir de `GET /users` ou `GET /users/{id}`. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

201 Créé sans corps de réponse. Ne vous attendez pas à recevoir un profil ou un ID de suivi.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé. Les détails de l’utilisateur et les statistiques fenêtrées sont des attributs incorporés, et non une extension include. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | La cible n&#39;est pas un utilisateur actif disponible dans ce compte. | [Étapes ordonnées](#error-object) |
| 400 | Erreur générique. Vérifiez votre saisie. | Corrigez un ID utilisateur cible incorrect. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Avec `learner:read`, appelez `GET /socialProfiles/48213/followed` à l&#39;aide de l&#39;ID d&#39;appelant de `GET /user`. Recherchez la cible suivie par son profil `data.id`, en suivant les pages décalées selon vos besoins.

**Notes d&#39;utilisation**

- La réponse positive est 201, et non la déclaration générique 200 de la référence d’API.
- N’ajoutez pas de corps de demande non documenté et ne supposez pas que la répétition d’un suivi est une nouvelle tentative non performante. Lisez d’abord la liste suivante après un résultat incertain.

<a id="endpoint-6"></a>

### Point de terminaison 6

**DELETE /socialProfiles/{id}/abonnés**

Arrêtez de suivre l’utilisateur cible en tant qu’élève authentifié.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez l’ID utilisateur cible, et non l’ID d’appelant ou un ID d’enregistrement de suivi construit. Lisez d&#39;abord la liste suivante de l&#39;appelant lors du rapprochement d&#39;une demande antérieure incertaine.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID utilisateur cible à ne pas suivre, de la liste `GET /users` ou `GET /socialProfiles/{id}/followed` de l&#39;appelant. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

204 Aucun contenu. Il n’existe pas de corps de réponse JSON.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé. Les détails de l’utilisateur et les statistiques fenêtrées sont des attributs incorporés, et non une extension include. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | L’utilisateur cible n’est pas disponible dans le compte actuel. | [Étapes ordonnées](#error-object) |
| 400 | Erreur générique. Vérifiez votre saisie. | Corrigez l’ID utilisateur cible ou une demande incorrecte. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Avec `learner:read`, appelez le `GET /socialProfiles/{id}/followed` de l&#39;appelant et vérifiez que la cible ne se trouve plus dans la séquence suivante renvoyée.

**Notes d&#39;utilisation**

- La réponse positive est 204, et non le 200 générique indiqué dans la référence API.
- N&#39;utilisez pas `DELETE /socialProfiles/{id}`, car il ne s&#39;agit pas d&#39;une opération dans cette famille.

<a id="board"></a>

## API de forums

Découvrez les forums et utilisez les détails des forums pris en charge, les favoris, l’abonnement utilisateur, les modérateurs, les vues et la recherche d’utilisateurs de forums. Les listes d’utilisateurs et de modérateurs représentent différents rôles d’abonnement, et non une liste complète de participants.

<a id="endpoint-7"></a>

### Point de terminaison 7

**GET/tableaux**

Répertorier les tableaux visibles dans le contexte du compte actuel et de l’appelant, en utilisant les filtres et l’ordre pris en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 10 demandes par minute |

**Avant D&#39;Appeler**

Utilisez le contexte de l’élève prévu. Obtenez les Creator ID de `GET /user` ou `GET /users` et les skill definition ID de `GET /skills` avant d&#39;appliquer ces filtres.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| inclure | Requête | Non | String | Chemins associés tels que createdBy et compétences. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | Chaîne ; nom par défaut | Autorisé : nom, -nom, dateCreated, dateUpdated, pertinence, -pertinence, -dateCreated, -dateUpdated, activityDate, -activityDate. |
| filter.boardType | Requête | Non | String | Autorisé : MyBoards, FavoriteBoards. Ignorer pour la liste normale des panneaux visibles. |
| id | Requête | Non | ID séparés par des virgules ; max. 10 | ID de forum retournés par `GET /boards` ; les contraintes de compte et de visibilité s&#39;appliquent toujours. |
| filter.createdBy | Requête | Non | Chaîne d’ID utilisateur | ID créateur de `GET /user` ou `GET /users`. |
| filter.state | Requête | Non | String | Autorisé : ACTIF, SUPPRIMÉ. Activez délibérément la vue de tableau actif. |
| filter.board.skills | Requête | Non | ID de compétence séparés par des virgules | ID de définition de compétence actifs de `GET /skills`. Valider avant le filtrage. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une liste de tableaux. Forme abrégée :

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. Les lots d’ID publiés contiennent au maximum 10 ID et peuvent ignorer la pagination ordinaire. |
| Tri | Utilisez les valeurs de tri répertoriées ; nom par défaut. Sélectionnez activityDate ou -activityDate pour la commande des activités. |
| Les élèves comprennent | Publié. Commencez par createdBy ou des compétences ; combinez les chemins frères sur ces lectures et prolongez skills.levels là où les niveaux de compétence associés sont renvoyés. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Plus de 10 entrées de requête d’ID. | [Étapes ordonnées](#error-ids) |
| 400 | Type de champ incorrect | Filtre ou valeur de tri non pris en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].id` pour les opérations suivantes sur le forum. Vérifiez la visibilité, l’état, la publication autorisée et les relations renvoyées avant de présenter les actions.

**Notes d&#39;utilisation**

- MyBoards couvre les forums créés ou auxquels l’élève a participé et l’abonnement privé pertinent ; FavoriteBoards est l’affichage du raccourci/favori. Il ne s’agit pas non plus d’une exportation de compte sans restriction.
- MesTableaux et Tableaux favoris sélectionnent les tableaux actifs. La combinaison de l&#39;une ou l&#39;autre catégorie avec filter.state=DELETED produit un résultat vide.
- Si tous les ID de filtre de compétence de tableau sont inexistants, le filtre peut devenir inefficace et renvoyer des tableaux non filtrés. Vérifiez les ID de compétence avant de l’utiliser en tant qu’audience ou filtre de contenu.

<a id="endpoint-8"></a>

### Point de terminaison 8

**GET /boards/{id}**

Lire le forum sélectionné et ses liens de créateur et de compétence associés.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de forum renvoyé, et non un ID de publication ou un ID de raccourci favori. Utilisez le contexte d&#39;élève prévu pour afficher ce forum.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| inclure | Requête | Non | String | Commencez par createdBy ou des compétences, puis utilisez une relation imbriquée prise en charge. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une ressource de tableau. Forme abrégée :

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Publié. Commencez par createdBy ou des compétences ; combinez les chemins frères sur ces lectures et prolongez skills.levels là où les niveaux de compétence associés sont renvoyés. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 401 | Accès non autorisé | Le tableau n&#39;est pas disponible pour cet appelant ou la recherche de tableau visible n&#39;a pas de correspondance. | [Étapes ordonnées](#error-board-missing) |
| 400 | L&#39;objet n&#39;existe pas | Impossible de renvoyer un résultat de tableau demandé ou un objet associé. | [Étapes ordonnées](#error-object) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data.id` en tant qu&#39;ID de forum. Utilisez `relationships.createdBy.data` pour la liaison créateur et `relationships.skills.data[]` pour la liaison de définition de compétence. Les objets associés complets, lorsqu’ils sont demandés et disponibles, sont inclus dans.

**Notes d&#39;utilisation**

- Ne traitez pas la publication autorisée comme une autorisation OAuth ou comme une autorisation de modifier le contenu d’une autre personne.
- L’accès au forum privé n’est pas créé en favorisant le forum.

<a id="endpoint-9"></a>

### Point de terminaison 9

**POST/tableaux**

Créez un forum avec un nom, une visibilité d’audience et une association de compétences.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Administrateur : activez l’apprentissage par les réseaux sociaux, confirmez l’autorisation de création de forum pour l’appelant et confirmez les compétences actives. Développeur : remplacez l&#39;ID de compétence 5107 par un ID de définition de compétence numérique actif de `GET /skills`. Utilisez un compte de test et ne fournissez pas d’ID de création.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| corps | Body | Oui | Objet de données JSON | type=board ; nom obligatoire, visibilité et liaison de compétences non vide. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | panorama. |
| `data.id` | Omettre lors de la création. |
| `data.attributes.name` | Obligatoire ; non vide après rognage. |
| `data.attributes.visibility` | Obligatoire : PUBLIC, PRIVÉ ou RESTREINT. |
| `data.relationships.skills.data[]` | Liaison de compétence non vide obligatoire ; ID de `GET /skills`, avec type=skill. |
| `data.attributes.description` / richTextdescription | Description facultative. La description richTextdescription non vide est prioritaire ; conservez les minuscules d dans son nom publié. |
| `data.attributes.state` | L&#39;exemple envoie délibérément ACTIVE. Ne pas envoyer DELETED ou RETIRED. |
| champs createdBy/owner | L&#39;appelant est utilisé pour la création. N’utilisez pas ces champs pour créer un forum en tant qu’autre utilisateur. |

**Réponse**

200 OK avec la carte créée. Forme de succès abrégée :

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Champ manquant/valeur de champ incorrecte/demande incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez le nom, la visibilité, l’ID du corps et les champs saisis. | [Étapes ordonnées](#error-board-body) |
| 400 | Type de champ incorrect | Utilisez les types de champs publiés et les types de relation. | [Étapes ordonnées](#error-body) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | ID de création ou ID de compétence manquants, incorrects ou indisponibles. | [Étapes ordonnées](#error-board-create) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

La lecture a renvoyé `data.id`, puis `GET /boards/{id}`. Vérifiez le nom, la visibilité, l’état et `relationships.skills`. Si le POST a échoué ou a expiré, vérifiez les forums récents créés par l’appelant avant de réessayer.

**Notes d&#39;utilisation**

- Le nom, la visibilité et une association de compétences valide sont nécessaires ; le libellé du nom de la référence uniquement est incomplet.
- Une demande ayant échoué peut quitter un forum sans l’association de compétences prévue. Vérifier les résultats obtenus et utiliser un PATCH autorisé, le cas échéant, au lieu de répéter aveuglément le POST.
- N’utilisez pas d’exemples d’ID de niveau compétence composée dans cette liaison de définition de compétence.

<a id="endpoint-10"></a>

### Point de terminaison 10

**PATCH /boards/{id}**

Mettez à jour les détails pris en charge et, lorsqu’ils sont fournis, remplacez la liste d’association de compétences du forum.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lisez d’abord le tableau actuel. Utilisez son `data.id` à la fois dans le chemin et le corps ; conservez un nom non vide et la visibilité souhaitée. Récupérez chaque ID de compétence de remplacement à partir de `GET /skills`.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=board ; le nom et la visibilité de `data.id` correspondants sont requis pour ce PATCH. |

**Demande**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.id` | Obligatoire et doit correspondre à l’ID de tableau dans le chemin d’accès. |
| `data.type` | panorama. |
| `data.attributes.name` | Nom non vide obligatoire. Ce PATCH n’est pas une modification sans nom. |
| `data.attributes.visibility` | Public, PRIVÉ ou RESTREINT requis. |
| `data.relationships.skills.data[]` | Liste de remplacement non vide facultative des ID de définition de compétence valides. Omettez la relation pour laisser les associations de compétences inchangées. |
| description/richTextdescription | Facultatif ; la description rtextecadrée non vide est prioritaire. |
| l&#39;état | Ne pas écrire DELETED ou RETIRED. Utiliser le DELETE pour la suppression. |

**Réponse**

200 OK avec la carte résultante. Forme abrégée :

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Champ manquant/valeur de champ incorrecte/demande incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez le nom, la visibilité, l’ID du corps et les champs saisis. | [Étapes ordonnées](#error-board-body) |
| 400 | Type de champ incorrect | Utilisez les types de champs publiés et les types de relation. | [Étapes ordonnées](#error-body) |
| 400 | L&#39;objet n&#39;existe pas | Un ID de compétence numérique est absent, inactif ou indisponible. | [Étapes ordonnées](#error-object) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Le forum n’est pas actif pour cette modification. | [Étapes ordonnées](#error-board-missing) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

`GET /boards/72101` et comparez les attributs et la liaison de compétences prévus par type et id. Lisez à nouveau chaque modification demandée ; une réponse de 200 ne suffit pas à prouver que tous les champs fournis ont changé.

**Notes d&#39;utilisation**

- La fourniture d’une liaison de compétence valide remplace l’ensemble d’associations plutôt que de simplement ajouter une compétence. Un tableau de données de compétences vide est rejeté ; l’omission préserve le jeu actuel.
- Les ID de compétence non numériques peuvent ignorer les mises à jour d’association en mode silencieux. Validez tous les ID de compétence et vérifiez les associations renvoyées.
- Les compteurs, dates, isFavorite et postsAllowed lisibles ne sont pas des modifications via ce PATCH.

<a id="endpoint-11"></a>

### Point de terminaison 11

**DELETE /boards/{id}**

Supprimez le forum sélectionné via l’opération de suppression prise en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lire et confirmer la carte cible et l&#39;action destructrice prévue dans un compte de test. Conservez l’ID et le nom du tableau retourné avant la suppression.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

204 Pas de contenu, sans corps de tableau JSON.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | L&#39;ID du forum n&#39;est pas présent dans le compte actuel. | [Étapes ordonnées](#error-object) |
| 400 | Échec de la suppression. Vérifier les entrées. | Tableau introuvable :: `<boardId>`, y compris un tableau déjà supprimé. | [Étapes ordonnées](#error-delete) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Utilisez un détail de tableau ou une liste de tableaux autorisés séparément lus pour réconcilier son état. Si un tableau supprimé est renvoyé là où il est visible, inspectez `attributes.state`. N&#39;utilisez pas un numéro 400 ou 401 sans rapport comme preuve de suppression réussie.

**Notes d&#39;utilisation**

- Ne vous attendez pas à ce que le modèle de réponse de la carte soit affiché sous la réponse générique 200 de la référence API.
- La suppression d’un favori est une action différente et ne supprime pas un forum.

<a id="endpoint-12"></a>

### Point de terminaison 12

**POST /boards/{id}/favori**

Ajoutez le forum sélectionné aux raccourcis favoris de l’appelant.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez un ID de tableau actif de `GET /boards` et utilisez-le dans le chemin d&#39;accès. Un GET de confirmation nécessite `learner:read`.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

201 Créé sans corps de réponse.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Le forum est introuvable ::`<boardId>` ; choisissez un forum actif. | [Étapes ordonnées](#error-board-missing) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lisez `GET /boards?filter.boardType=FavoriteBoards` ou `GET /boards/{id}` avec `learner:read` et vérifiez l&#39;affichage favori ou `attributes.isFavorite`.

**Notes d&#39;utilisation**

- Cela crée un favori/raccourci, et non un accès au forum privé ou un corps d’abonnement de publication.
- Aucun ID de raccourci n’est renvoyé par cette action et aucun n’est nécessaire pour le chemin de suppression.

<a id="endpoint-13"></a>

### Point de terminaison 13

**DELETE /boards/{id}/favori**

Supprimez le forum sélectionné des raccourcis favoris de l’appelant.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez l&#39;ID de forum renvoyé par `GET /boards` ou sa vue FavoriteBoards. Ne pas créer ou transmettre d’ID de raccourci.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de tableau de `GET /boards` ou `GET /boards?filter.boardType=FavoriteBoards` ; il ne s&#39;agit pas d&#39;un ID de raccourci. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

201 Créé sans corps de réponse. Cette opération utilise réellement 201 pour une suppression réussie.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Le forum est introuvable ::`<boardId>` ; l&#39;action vérifie un forum actif. | [Étapes ordonnées](#error-board-missing) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lisez la vue FavoriteBoards ou les détails du forum avec `learner:read` et vérifiez l&#39;état favori obtenu.

**Notes d&#39;utilisation**

- La description du paramètre dans la référence API mentionne un ID de raccourci ; ce chemin consomme l’ID de la carte.
- Ne normalisez pas ce succès à 204 ou attendez-vous à une ressource renvoyée.

<a id="endpoint-14"></a>

### Point de terminaison 14

**GET /boards/{id}/modérateurs**

Répertoriez les utilisateurs enregistrés en tant que modérateurs du forum sélectionné.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utiliser un ID de tableau de `GET /boards`. Cochez le tableau séparément lorsqu’un résultat modérateur vide nécessite une interprétation.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| inclure | Requête | Non | String | Relations utilisateur telles que le compte ou le responsable autorisé. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une liste d&#39;utilisateurs et non des ressources de tableau. Forme abrégée :

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. |
| Tri | Sans objet. |
| Les élèves comprennent | Publié sur cette liste d&#39;utilisateurs lue. Utiliser le compte ou le responsable et les relations utilisateur imbriquées autorisées. Ceci n&#39;est pas include=board. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire chaque utilisateur `data.id`. Cette liste est la liste des modérateurs ; utilisez la liste d’utilisateurs distincte pour l’abonnement UTILISATEUR et la liaison createdBy pour le créateur.

**Notes d&#39;utilisation**

- Une liste vide de 200 peut apparaître pour un ID de tableau sans lignes correspondantes, y compris un tableau inexistant. Il ne valide pas l&#39;existence du conseil.
- Aucun paramètre de tri n&#39;est publié sur cette opération de liste.
- Une valeur `include` non valide ne renvoie pas d&#39;erreur sur cette opération. L&#39;appel renvoie 200 avec un tableau `data` vide, la même réponse qu&#39;une liste d&#39;utilisateurs sans utilisateurs correspondants. Si une demande qui utilise `include` renvoie une liste vide, répétez-la sans `include` avant de conclure que la liste est vide.

<a id="endpoint-15"></a>

### Point de terminaison 15

**POST /boards/{id}/modérateurs**

Soumettez des identifiants d’utilisateur individuels pour un ajout de modérateur au forum sélectionné.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utiliser une carte que l&#39;appelant est autorisé à gérer. Obtenez l&#39;ID de forum de `GET /boards` et les ID de modérateur proposés de `GET /users`. Confirmez les personnes et le forum prévus dans Apprentissage par les réseaux sociaux avant l’écriture d’un compte d’essai.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| corps | Body | Oui | Tableau de données JSON | Chaque identifiant utilise type=user et une chaîne d&#39;ID utilisateur. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

| Champ Courant | Exigence |
| --- | --- |
| data | Tableau d’identifiants utilisateur individuels, et non d’objets de tableau. |
| `data[].type` | utilisateur. |
| `data[].id` | ID utilisateur de chaîne requis de `GET /users` ou `GET /users/{id}`. |

**Réponse**

204 Aucun contenu sans corps de réponse.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Objet de données manquant / Type de champ incorrect / Type ou ID manquant. Vérifiez votre saisie. | Corps identifiant-tableau incorrect. | [Étapes ordonnées](#error-members) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

Avec `learner:read`, `GET /boards/72101/moderators` et recherchez les ID utilisateur envoyés dans la liste des modérateurs, en suivant les pages de décalage selon vos besoins.

**Notes d&#39;utilisation**

- La référence API affiche un schéma de corps en forme de carte et une réponse 200 générique. Cette opération utilise un tableau d’identifiant utilisateur et renvoie 204.
- Un tableau de données vide est un no-op et ne prouve pas que la carte a été validée. Utilisez la liste des modérateurs pour confirmation.

<a id="endpoint-16"></a>

### Point de terminaison 16

**GET /boards/{id}/users**

Répertoriez les utilisateurs enregistrés dans le rôle d’appartenance UTILISATEUR du forum.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utiliser l&#39;ID de tableau de `GET /boards`. Pour un flux de travail de carte privée, lisez et confirmez la carte prévue séparément.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| inclure | Requête | Non | String | Relations utilisateur telles que le compte ou le responsable autorisé. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une liste d’utilisateurs. Forme abrégée :

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. |
| Tri | Sans objet. |
| Les élèves comprennent | Publié sur cette liste d&#39;utilisateurs lue. Utiliser le compte ou le responsable et les relations utilisateur imbriquées autorisées. Ceci n&#39;est pas include=board. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].id` en tant qu&#39;ID utilisateur. Cochez `GET /boards/{id}/moderators` séparément lors de la confirmation d&#39;une personne qui peut déjà être modérateur. Les deux listes ne sont pas des listes de participants interchangeables. L&#39;absence de la liste UTILISATEUR ne suffit pas à établir que la personne n&#39;a pas de rôle dans le forum. Utilisez les pages pertinentes des deux listes et confirmez le tableau séparément.

**Notes d&#39;utilisation**

- Cette opération ne publie pas le tri.
- Une valeur `include` non valide ne renvoie pas d&#39;erreur sur cette opération. L&#39;appel renvoie 200 avec un tableau `data` vide, la même réponse qu&#39;une liste sans utilisateurs correspondants. Si une demande qui utilise `include` renvoie une liste vide, répétez-la sans `include` avant de conclure que la liste est vide.
- Un résultat vide de 200 n’est pas la preuve que le forum existe, qu’il est accessible ou qu’il n’a pas d’autres rôles de participant.

<a id="endpoint-17"></a>

### Point de terminaison 17

**POST /boards/{id}/users**

Soumettez des utilisateurs individuels pour une adhésion à un forum privé.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lire un forum PRIVATE que l&#39;appelant est autorisé à gérer. Remplacez 72102 par son ID et 48214 par l&#39;ID utilisateur de compte prévu à partir de `GET /users`. Utilisez un compte de test et confirmez le public cible. Avant d’ajouter un utilisateur, vérifiez les listes USER et MODERATOR existantes pour ce forum et enregistrez tout rôle existant. La demande n’est pas une opération de conversion de rôle garantie.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| corps | Body | Oui | Tableau de données JSON | Identifiants utilisateur individuels, chacun avec type=user et un id de chaîne. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| Champ Courant | Exigence |
| --- | --- |
| data | Tableau d’identifiants utilisateur. |
| `data[].type` | utilisateur, et non userGroup ou board. |
| `data[].id` | ID utilisateur requis de `GET /users` ou `GET /users/{id}`. |

**Réponse**

204 Aucun contenu sans corps de réponse.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Objet de données manquant / Type de champ incorrect / Type ou ID manquant. Vérifiez votre saisie. | Corps d’identifiant incorrect. | [Étapes ordonnées](#error-members) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | La visibilité publique ou restreinte du forum empêche cet ajout d’utilisateur. | [Étapes ordonnées](#error-member-visibility) |
| 400 | L&#39;objet n&#39;existe pas | Le tableau sélectionné est introuvable pour cette opération. | [Étapes ordonnées](#error-board-missing) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

1. Avec `learner:read`, lisez `GET /boards/72102/users` et faites correspondre les ID utilisateur soumis avec `data[].id` sur les pages concernées. Cette liste contient des lignes d&#39;appartenance UTILISATEUR.
2. Si un ID est manquant ou si la personne est peut-être déjà un modérateur, lisez également `GET /boards/72102/moderators` et faites correspondre le même ID utilisateur. Un modérateur existant ne peut apparaître que dans cette liste, même après que la demande users-path a renvoyé HTTP 204.
3. Notez si la personne est confirmée en tant que membre UTILISATEUR ou MODÉRATEUR. HTTP 204 n&#39;est pas la preuve qu&#39;une nouvelle ligne USER a été créée ou qu&#39;un modérateur existant a été converti en membre régulier.
4. Confirmez le forum privé sélectionné et les personnes prévues auprès du propriétaire du forum autorisé ou du modérateur dans l’interface utilisateur. Ne rétrogradez pas un modérateur ou ne modifiez pas la visibilité d&#39;un forum simplement pour faire apparaître un ID dans la liste UTILISATEUR.

**Notes d&#39;utilisation**

- Le corps est un tableau d&#39;identifiant utilisateur, malgré le schéma de référence en forme de carte.
- Il ne s’agit pas du workflow de l’interface utilisateur de partage de groupe d’utilisateurs privé et n’accepte pas les identifiants userGroup.
- Un tableau de données vide est une validation 204 no-op avant la carte ; ne l&#39;utilisez pas comme test d&#39;accès ou d&#39;existence.

<a id="endpoint-18"></a>

### Point de terminaison 18

**POST /boards/{id}/reportAbuse**

Signaler le forum sélectionné pour le workflow de modération pris en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de tableau actif de `GET /boards` et vérifiez qu’il s’agit du tableau que l’élève a l’intention de signaler. N’envoyez pas d’ID de publication, de commentaire ou de réponse.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

201 Créé sans corps de réponse.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Le forum est introuvable ::`<boardId>` ; le forum doit être actif pour cette action. | [Étapes ordonnées](#error-board-missing) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Vérifiez le résultat 201 pour l&#39;action de tableau prévue. Cette opération ne renvoie pas d’ID de rapport et ne fournit pas de point de terminaison de lecture à l’état du rapport dans ces cinq groupes.

**Notes d&#39;utilisation**

- Aucun corps de motif JSON n’est publié pour les rapports du forum. Les rapports de publication/commentaire/réponse de contenu utilisent différentes opérations JSON-body.
- N’ajoutez pas de corps de rapport non documenté et ne promettez pas l’achèvement de la modération à partir de cette seule réponse.

<a id="endpoint-19"></a>

### Point de terminaison 19

**POST /boards/{id}/views**

Enregistrer une action d&#39;affichage pour le forum sélectionné.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez l&#39;ID de tableau renvoyé et le contexte d&#39;élève autorisé à l&#39;afficher. Une lecture détaillée pour confirmation nécessite `learner:read`.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de forum de `GET /boards` ou réponse de création de forum `data.id`. |
| inclure | Requête | Non | String | Publié mais ignoré par cette opération de réponse sans corps. Omettez-le. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | La référence publie include, mais cette opération l&#39;ignore et ne renvoie aucun corps de ressource associé. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 401 | Accès non autorisé | Le tableau n&#39;est pas visible par l&#39;appelant pour cette action. | [Étapes ordonnées](#error-board-missing) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `GET /boards/72101` avec `learner:read` et inspecter `attributes.viewsCount` à l&#39;endroit où il est renvoyé. Une autre activité peut également modifier les compteurs ; le compteur n&#39;est pas un identifiant de transaction d&#39;écriture.

**Notes d&#39;utilisation**

- Un bodyless 200 est un succès, pas un échec d’analyse JSON.
- N’utilisez pas d’appels répétés comme stratégie de nouvelle tentative d’écriture incertaine ou ne supposez pas qu’un tableau renvoyé sera développé avec include.

<a id="endpoint-20"></a>

### Point de terminaison 20

**GET /social/board/{boardId}/user/search**

Recherchez les résultats d’utilisateur dans un contexte de forum, y compris la correspondance de nom/d’extrait de code d’e-mail.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de forum de `GET /boards` et un terme de recherche pour les utilisateurs de compte prévus. Pour une extension prise en charge, demandez un chemin de modèle à la fois.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| boardId | Chemin | Oui | String | ID du forum de `GET /boards` ou réponse à la création du forum. |
| requête | Requête | Oui | String | Terme de recherche. Aucune longueur de caractère minimale n&#39;est spécifiée par cette table de paramètres. |
| inclure | Requête | Non | String | Un tracé tel que model ou model.manager ; pas plus de sept segments séparés par des points. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. |
| page[curseur] | Requête | Non | String | Utilisez la suite renvoyée dans links.next, inchangée dans la même séquence de demande. |
| filter.snippetTypes | Requête | Non | Chaîne ; nom par défaut, adresse électronique | Champs utilisés pour les extraits de recherche. Utilisez la valeur par défaut publiée, sauf si le workflow du compte nécessite une autre demande prise en charge. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec les ressources searchResult. Forme abrégée :

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Curseur ; limite par défaut/10. Suivez links.next et ne créez pas de curseur à partir d’un ID utilisateur. |
| Tri | Aucun paramètre de tri n&#39;est publié pour cette opération. |
| Les élèves comprennent | Publié. Utilisez un chemin d&#39;accès tel que modèle, puis une demande distincte pour model.manager lorsque cela est autorisé. Les extensions combinées par des virgules ne sont pas traitées comme une requête à chemins multiples générale ici. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Utilisez une limite de pages inférieure ou égale à 10. | [Étapes ordonnées](#error-page) |
| 400 | Le chemin du modèle n’existe pas / Chemin du modèle trop long | Incorrect : inclure le tracé ou plus de sept segments de tracé. | [Étapes ordonnées](#error-include) |
| 400 | Paramètre manquant | La requête requise est manquante. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].relationships.model.data.type` et l&#39;ID. Pour cette recherche d’utilisateur de forum, résolvez le lien d’utilisateur plutôt que de traiter l’ID searchResult comme un format d’ID utilisateur universel. Avec include=model, match type=user et l&#39;ID lié dans included.

**Notes d&#39;utilisation**

- Le modèle searchResult partagé a une relation de modèle polymorphe ; l&#39;extension de cette opération cible les utilisateurs, pas un cours ou catalogue arbitraire d&#39;une autre famille de recherche.
- Les extraits de code peuvent contenir un balisage de mise en surbrillance. Effectuez uniquement le rendu du contenu d’affichage sécurisé prévu.
- Cette lecture ne crée pas de mention utilisateur et ne garantit pas une notification.

<a id="post"></a>

## API de publication

Créez et lisez le contenu du forum, mettez à jour les publications actives détenues, soumettez les sélections de sondage et utilisez les actions de vote et de rapport distinctes. Un ID de publication n’est pas son ID de forum et ses compteurs lisibles ne sont pas des champs de progression accessibles en écriture.

<a id="endpoint-21"></a>

### Point de terminaison 21

**GET /boards/{id}/posts**

Répertoriez les publications sous le forum sélectionné, en indiquant explicitement l’état et la date, si nécessaire.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez l&#39;ID du forum à partir de `GET /boards` ou `GET /boards/{id}`. Utilisez le contexte d’élève autorisé à lire ce forum.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID du forum parent à partir de `GET /boards` ; il ne s&#39;agit pas d&#39;un ID de publication. |
| inclure | Requête | Non | String | Chemins de publication associés tels que parent et createdBy. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | String | Autorisé : dateCreated, dateUpdated, -dateCreated, -dateUpdated. Envoyez une valeur explicite ; voir la note d’ordre par défaut. |
| id | Requête | Non | ID de publication séparés par des virgules ; max. 10 | ID de publication de la liste des publications de ce forum ou d&#39;une réponse détaillée de la publication ; la contrainte parente est conservée. |
| filter.state | Requête | Non | String | Valeurs de filtre autorisées : ACTIVE, DELETED. Définissez explicitement ACTIVE pour la vue Active-Post. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec ressources de publication. Forme abrégée :

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut, valeur supérieure normale 10. Au maximum 10 entrées de requête ID. |
| Tri | Envoyez explicitement l’un des quatre tris de date pris en charge. dateUpdated fait référence aux informations de la dernière activité/mise à jour. |
| Les élèves comprennent | Publié. Commencez par parent ou createdBy ; étendez parent.createdBy ou parent.skills pour le contexte du forum. userMentions est renvoyé en tant que lien utilisateur et peut avoir des utilisateurs inclus associés. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 401 | Accès non autorisé | La carte parent n&#39;est pas disponible pour l&#39;appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Plus de 10 entrées d&#39;ID de requête. | [Étapes ordonnées](#error-ids) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Type de champ incorrect | État ou valeur de requête de tri non pris en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].id` en tant qu&#39;ID de publication. Utilisez `relationships.parent.data` de chaque publication pour conserver son contexte de forum. Ne reconstruisez pas l&#39;ID de forum à partir de l&#39;ID de forum.

**Notes d&#39;utilisation**

- Lorsque le tri est omis, la sélection de page utilise l’ordre de l’activité de dernière mise à jour, tandis que la page renvoyée est organisée par date de création. Utilisez un tri explicite tel que -dateCreated pour éviter de dépendre de cette valeur par défaut mixte.
- Utilisez filter.state=ACTIVE pour le flux actif prévu. L’absence de filtrage d’état n’est pas une promesse de collection active uniquement.
- Un post d&#39;un autre forum ne devient pas lisible ici simplement parce qu&#39;il apparaît dans un lot d&#39;identifiants.

<a id="endpoint-22"></a>

### Point de terminaison 22

**POST /boards/{id}/posts**

Créez une publication dans un forum sous la forme d’un contenu ordinaire, d’une question ou d’un sondage.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lire un tableau que l&#39;appelant est autorisé à utiliser et remplacer 72101 par l&#39;ID qu&#39;il a renvoyé. Vérifiez l’activation de l’apprentissage par les réseaux sociaux, la visibilité des forums, les autorisations de publication et le workflow de curation prévu dans le compte de test.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID du forum parent de `GET /boards` ou `GET /boards/{id}`. |
| corps | Body | Oui | Objet de données JSON | type=post ; texte prévu ou richText, et type/état de publication pris en charge. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | post. |
| `data.id` | Omettre lors de la création. |
| `data.attributes.text` / richText | Envoyez le contenu prévu. Le texte enrichi non vide est prioritaire sur le texte. |
| `data.attributes.postingType` | DEFAULT, QUESTION, ou POLL. L&#39;exemple choisit délibérément QUESTION. |
| `data.attributes.state` | Utilisez ACTIVE si elle est fournie. BROUILLON, RETIRÉ et SUPPRIMÉ ne sont pas des valeurs d&#39;écriture acceptées ici. |
| `data.attributes.otherData` | Requis pour POLL ; chaîne JSON contenant des options, et non un tableau d’attributs. |
| parent / createdBy | L&#39;URI sélectionne le tableau et l&#39;appelant fournit le contexte de création. N’utilisez pas ces champs pour publier en tant qu’autre élève ou sur un autre parent. |
| userMentions, counters, dates, myPoll, pollStats, myVoteStatus, isCurated | N’utilisez pas de champs lisibles comme modifications. La liaison userMentions n&#39;est pas transférée par cette écriture. |

**Réponse**

200 OK avec le poteau obtenu. Forme abrégée :

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 401 | Accès non autorisé | L&#39;appelant ne peut pas utiliser le forum sélectionné. | [Étapes ordonnées](#error-post-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Un ID de création a été fourni. | [Étapes ordonnées](#error-content-id) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | État ou type de validation fourni non valide. | [Étapes ordonnées](#error-post-state) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | POLL sans otherData. | [Étapes ordonnées](#error-poll-body) |
| 400 | Type de champ incorrect | Champ de corps ou type de relation incorrect. | [Étapes ordonnées](#error-body) |
| 403 | MOT_INCORRECT_TROUVÉ | Mot non acceptable fourni dans la demande. | [Étapes ordonnées](#error-profanity) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

La lecture a renvoyé `data.id`, puis `GET /posts/{id}`. Vérifiez le texte, le type de publication, l’état, la liaison parente et toute ressource jointe renvoyée. Une demande pour ACTIVE ne remplace pas les paramètres de compte et de contenu du forum.

**Notes d&#39;utilisation**

- La création renvoie 200 avec un post, et non un 201 vide.
- Pour du texte ordinaire, utilisez la fonction posterType=DEFAULT avec la même forme de requête. Pour une question, utilisez QUESTION. Pour un sondage, utilisez l’exemple séparé ci-dessous.
- Ne vous engagez pas à ce que la définition de la liaison userMentions crée des balises ou des notifications ; cette liaison n&#39;est pas envoyée dans le cadre de ce corps d&#39;écriture.

#### Créer un sondage avec la même opération

Utilisez les mêmes autorisations `learner:read` et `learner:write` et un ID de forum renvoyé. Cet organe alternatif remplace le corps de la question ci-dessus. Les ID d’option affichés sont des exemples d’identifiants dans les nouvelles options d’interrogation. Après la création, lisez la publication renvoyée et utilisez ses ID d’option réels pour le vote par sondage.

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

L’exemple laisse resourceId null et n’associe pas de ressource à une option. Ne fournissez pas myPoll pour créer un vote. Lisez `GET /posts/{returnedPostId}` et confirmez le paramètre postingType et le paramètre otherData renvoyé avant de voter.

<a id="endpoint-23"></a>

### Point de terminaison 23

**GET /posts**

Lire un flux de publication à l’aide de la catégorie de tableau, de l’état du tableau et des filtres de publication sélectionnés.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez le contexte compte/élève prévu. Pour un flux sur les tableaux visibles, choisissez filter.board.category=allBoards explicitement. Obtenez un Creator ID exclu de `GET /users` ou `GET /user`.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| inclure | Requête | Non | String | Chemins de publication associés tels que parent et createdBy. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | Chaîne ; default -dateCreated | Autorisé : dateCreated, dateUpdated, -dateCreated, -dateUpdated, pertinence, -pertinence. |
| filter.state | Requête | Non | String | Valeurs de filtre autorisées : ACTIVE, DELETED. Définissez explicitement ACTIVE pour la vue Active-Post. |
| filter.board.state | Requête | Non | Chaîne ; active par défaut | Autorisé : ACTIF, SUPPRIMÉ. |
| filter.board.category | Requête | Non | String | Autorisé : tous les tableaux, mes tableaux. L&#39;option Omission sélectionne la branche Mes tableaux. |
| excludePostBy | Requête | Non | Chaîne d’ID utilisateur | ID créateur de `GET /users` ou `GET /user` dont les publications doivent être exclues. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une liste de publications. Forme abrégée :

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. Une requête ID n&#39;est pas publiée sur cette opération de flux. |
| Tri | Tris de date pris en charge plus pertinence et -pertinence ; date de création par défaut descendante. |
| Les élèves comprennent | Publié. Commencez par parent ou createdBy ; étendez parent.createdBy ou parent.skills pour le contexte du forum. userMentions est renvoyé en tant que lien utilisateur et peut avoir des utilisateurs inclus associés. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Type de champ incorrect | Filtre ou valeur de tri non pris en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Erreur générique. Vérifiez votre saisie. | ID de créateur exclu incorrect. | [Étapes ordonnées](#error-format) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lisez `data[].id` et chaque liaison du forum parent. Utilisez les ID de publication renvoyés pour les détails, les commentaires, les votes et les rapports dans le même contexte de compte.

**Notes d&#39;utilisation**

- L&#39;omission de filter.board.category ne demande pas le flux allBoards. Utilisez la catégorie explicitement.
- allBoards respecte toujours le contexte de l&#39;appelant/du compte du flux ; il ne s&#39;agit pas d&#39;une exportation anonyme.
- dateUpdated peut refléter l’activité de la publication et pas seulement une modification de texte.

<a id="endpoint-24"></a>

### Point de terminaison 24

**GET /posts/{id}**

Lire une publication sélectionnée, ses attributs de contenu et les informations associées sur le parent ou le créateur.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez l&#39;ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou sa réponse de création. Conserver la liaison réelle du panneau parent pour les actions ultérieures.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |
| inclure | Requête | Non | String | Commencez par parent ou createdBy, puis ajoutez les chemins imbriqués pris en charge. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une ressource post. Forme abrégée :

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Publié. Commencez par parent ou createdBy ; étendez parent.createdBy ou parent.skills pour le contexte du forum. userMentions est renvoyé en tant que lien utilisateur et peut avoir des utilisateurs inclus associés. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Post introuvable pour la ressource spécifiée. | [Étapes ordonnées](#error-post-access) |
| 400 | L&#39;objet n&#39;existe pas | Le forum parent de la publication n’est pas disponible. | [Étapes ordonnées](#error-post-access) |
| 401 | Accès non autorisé | Le tableau n&#39;est pas accessible à l&#39;appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `attributes.text`/richText, postType, state et parent linkage. Pour un sondage, lisez la chaîne JSON à `attributes.otherData` pour obtenir les ID d&#39;option réels avant d&#39;utiliser pollvote.

**Notes d&#39;utilisation**

- Lorsqu’il est accessible, ce chemin d’accès détaillé peut indiquer les publications actives, provisoires ou retirées. Il ne s’agit pas du chemin d’accès à la liste des publications supprimées.
- resource et myPoll sont incorporés sous les attributs ; il ne s&#39;agit pas d&#39;une liaison `relationships.resource` ou `relationships.myPoll`.
- Les utilisateurs mentionnés peuvent apparaître dans inclus sans requête include explicite. Correspondance par type et par ID.

<a id="endpoint-25"></a>

### Point de terminaison 25

**PATCH /posts/{id}**

Mettez à jour une publication active appartenant à l’élève authentifié.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

GET de la publication actuelle et confirmation que l’appelant est le propriétaire du contenu. Utilisez son `data.id` à la fois dans le chemin et dans le corps. Envoyez la valeur de texte intégral prévue même en cas de modification d’un autre attribut pris en charge.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=post avec un id correspondant et le contenu prévu. |

**Demande**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.id` | Obligatoire, correspondant à l’ID de publication dans le chemin d’accès. |
| `data.type` | post. |
| `data.attributes.text` / richText | Toujours envoyer le contenu prévu. Le texte omis devient une chaîne vide ; le texte enrichi non vide est prioritaire. |
| type/état de publication | Le cas échéant, utilisez DEFAULT, QUESTION ou POLL et ACTIVE. POLL requiert otherData. |
| isPinned | Chaîne telle que « true » ou « false », et non un booléen JSON. La modification de l’épingle nécessite une autorisation spéciale ; consultez les règles d’épingle dans les notes d’utilisation ci-dessous. |
| isAnswered | false peut effacer un marqueur de réponse. La définition de true ne sélectionne pas un commentaire comme réponse ; utilisez le PATCH de commentaires isCorrectAnswer. |
| myPoll | Ignoré ; utilisez l’opération pollvote distincte. |
| userMentions, dates, compteurs, pollStats, myVoteStatus, isCurated | Modifications non courantes via ce PATCH. |

**Réponse**

200 OK avec le poteau obtenu. Forme abrégée :

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 401 | Accès non autorisé | L’appelant n’est pas le propriétaire du contenu ou ne peut pas accéder au forum. | [Étapes ordonnées](#error-auth) |
| 400 | Champ manquant/valeur de champ incorrecte | ID de corps ou incohérence d’ID manquants dans la payload de la demande. | [Étapes ordonnées](#error-content-id) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Publication inactive/indisponible ou état/type de publication fourni non valide. | [Étapes ordonnées](#error-post-state) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | POLL sans otherData. | [Étapes ordonnées](#error-poll-body) |
| 400 | Type de champ incorrect | Type de champ incorrect, y compris un booléen isPinned. | [Étapes ordonnées](#error-body) |
| 403 | MOT_INCORRECT_TROUVÉ | Mot non acceptable fourni dans la demande. | [Étapes ordonnées](#error-profanity) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

`GET /posts/93101` et comparez le texte prévu, le type de publication, l&#39;état, le marqueur d&#39;épingle, le marqueur de réponse et toute modification de ressource demandée. Cochez les valeurs renvoyées plutôt que de supposer que chaque champ accepté a été modifié.

**Notes d&#39;utilisation**

- L’omission de texte n’est pas une mise à jour de texte préservé. Lire et envoyer le contenu prévu avant ce PATCH.
- Un modérateur de forum ou un administrateur ne remplace pas l’exigence de post-propriétaire pour cette modification de contenu.
- **Règles d&#39;Épingle.** Cette opération nécessite que l&#39;appelant soit le propriétaire de la publication. Pour modifier l&#39;épingle (envoyer une valeur `isPinned` différente de la valeur stockée), l&#39;appelant doit également être modérateur du forum ou administrateur. Lorsque l&#39;épingle change, la demande modifie uniquement l&#39;épingle : les autres attributs de la même demande, y compris `text`, ne sont pas appliqués et les valeurs stockées sont conservées. Modifiez l’épingle dans une demande distincte de toute modification de contenu. L&#39;envoi de la valeur d&#39;épingle inchangée, ou l&#39;omission de `isPinned`, est traité comme une modification de contenu ordinaire. L&#39;épinglage d&#39;un poteau désépingle les autres poteaux épinglés du forum.
- Une modification de contenu d’une publication POLL qui a déjà des votes est rejetée avec une erreur. Lire la réponse `title` et `source.info`.
- Ne modifiez pas une sélection d&#39;option via myPoll ; le vote par POST utilise l&#39;ID d&#39;option de sondage réel.

<a id="endpoint-26"></a>

### Point de terminaison 26

**DELETE /posts/{id}**

Supprimez une publication via son action de suppression prise en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lisez la publication cible et conservez son ID, son nom/son contenu et son ID de forum à partir de `relationships.parent.data`. Confirmez l&#39;action destructrice autorisée dans un compte de test.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

204 Aucun contenu sans corps JSON post.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | L&#39;ID de publication est absent de ce compte. | [Étapes ordonnées](#error-object) |
| 400 | Échec de la suppression. Vérifier les entrées. | publication introuvable :: `<postId>`, y compris une cible déjà supprimée. | [Étapes ordonnées](#error-delete) |
| 401 | Accès non autorisé | L&#39;action ou le tableau parent sélectionné n&#39;est pas disponible pour l&#39;appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Effectuez une réconciliation via la liste des publications du forum parent conservé, par exemple `GET /boards/72101/posts?ids=93101&filter.state=DELETED` lorsque cela est autorisé. Inspect a renvoyé l’état si un enregistrement supprimé est visible. Un détail qui n’a pas pu être lu seul n’est pas une preuve de suppression.

**Notes d&#39;utilisation**

- La réponse positive réelle est 204, et non le modèle générique de 200 post de la référence.
- La suppression d’un message est différente de la suppression du vote de l’appelant ou du signalement du message.

<a id="endpoint-27"></a>

### Point de terminaison 27

**POST /posts/{id}/pollvote**

Envoyez l’option sélectionnée par l’appelant pour un sondage.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Avec `learner:read`, effectuez un GET de la publication cible, cochez la case posterType=POLL et lisez ses options à partir de `attributes.otherData`. Remplacez les ID de publication et d&#39;option par les valeurs réellement retournées pour ce sondage.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |
| optionId | Requête | Oui | String | ID d&#39;une option retournée dans le tableau d&#39;options `attributes.otherData` de ce sondage. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | l’option sélectionnée est introuvable ; revérifiez la publication, le type de sondage et l’option. | [Étapes ordonnées](#error-poll-option) |
| 400 | Paramètre manquant | OptionId obligatoire est manquant. | [Étapes ordonnées](#error-format) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | L&#39;appelant a déjà voté sur ce sondage. Aucun `source.info` n&#39;est renvoyé. | [Étapes ordonnées](#error-format) |
| 401 | Accès non autorisé | La carte parent n&#39;est pas disponible pour l&#39;appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Avec `learner:read`, `GET /posts/93102` et inspectez `attributes.myPoll.optionId` une fois renvoyé. La sélection des options de sondage et les votes HAUT/BAS sont des actions différentes.

**Notes d&#39;utilisation**

- Pas de corps. Ne soumettez pas le fichier JSON myPoll et n’utilisez pas d’ID de publication en tant qu’optionId.
- Utilisez une option du sondage retourné, pas un exemple d&#39;option d&#39;une autre publication.
- Cochez `attributes.myPoll.optionId` avant d&#39;envoyer. Un appelant qui a déjà voté sur le sondage reçoit un 400 avec le titre générique et aucun détail, pas un message « déjà voté ».
- La réponse ne renvoie pas d&#39;ID de ressource de sélection de sondage.

<a id="endpoint-28"></a>

### Point de terminaison 28

**POST /posts/{id}/reportAbuse**

Signaler le post sélectionné avec une explication.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

GET la publication et confirme que l’élève a l’intention de signaler ce contenu spécifique. Utilisez l’ID de publication renvoyé et un motif de compte de test clair.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=reportAbuse ; indiquez le motif sous attributs. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Chaîne explicative pour le rapport prévu. |
| `data.id` | N’inventez pas un identifiant de rapport : l’action sélectionne sa cible à partir du chemin. |

**Réponse**

201 Créé sans corps de réponse. Aucune ressource ou aucun ID de rapport reportAbuse n’est renvoyé.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La publication ou le forum parent n’est pas disponible. | [Étapes ordonnées](#error-post-access) |
| 401 | Accès non autorisé | La carte parent n&#39;est pas disponible pour l&#39;appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Objet de données manquant / Type de champ incorrect / Erreur générique. Vérifiez votre saisie. | Corps de rapport incorrect. | [Étapes ordonnées](#error-body) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

Vérifiez la réponse 201 pour la cible sélectionnée. Les cinq groupes d’API ne fournissent pas de GET d’état de rapport pour cette action ; utilisez le workflow de modération d’apprentissage par les réseaux sociaux approprié pour le suivi.

**Notes d&#39;utilisation**

- Contrairement aux rapports de forum, ce rapport de contenu accepte un corps JSON distinct.
- La réponse positive est 201 sans le corps de ressource de rapport affiché dans la déclaration générique 200 de la référence.

<a id="endpoint-29"></a>

### Point de terminaison 29

**POST /posts/{id}/vote**

Soumettez un vote pour ou contre le post actif sélectionné en tant qu’élève authentifié.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

GET de la publication et utilisation de son ID renvoyé. Envoyez le sens explicitement plutôt que de compter sur un libellé d’interface utilisateur ou un marqueur d’état renvoyé.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |
| action | Requête | Non, envoyer explicitement | Chaîne ; valeur par défaut HAUT | Autorisé : HAUT, BAS. Les repères requis, mais l&#39;omission s&#39;applique UP. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse, pas de ressource post.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Type de champ incorrect | Valeur d’action non prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La publication active ou le forum parent n’est pas disponible. | [Étapes ordonnées](#error-post-access) |
| 401 | Accès non autorisé | La carte parent n&#39;est pas disponible pour cet appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

`GET /posts/93101` et inspectez les informations et les compteurs de vote renvoyés. L&#39;activité des autres élèves peut également affecter les compteurs, il ne s&#39;agit donc pas d&#39;un ID de transaction de demande.

**Notes d&#39;utilisation**

- Pas de corps. La rédaction des attributs upVote, downVote ou myVoteStatus n&#39;est pas cette action.
- Un vote de publication HAUT/BAS est différent d’une sélection d’option de sondage.
- Utilisez explicitement action=UP ou action=DOWN.

<a id="endpoint-30"></a>

### Point de terminaison 30

**DELETE /posts/{id}/vote**

Supprimez l’action de vote « HAUT » ou « BAS » sélectionnée par l’appelant sur le post.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez l&#39;ID de publication cible et la direction que l&#39;appelant a l&#39;intention de supprimer. Vérifiez d’abord l’état actuel lors de la réconciliation d’une demande antérieure incertaine.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication de `GET /boards/{id}/posts`, `GET /posts` ou réponse de création de publication `data.id`. |
| action | Requête | Non, envoyer explicitement | Chaîne ; valeur par défaut HAUT | Autorisé : HAUT, BAS. Utilisez la direction prévue pour l&#39;enlèvement. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Échec de la suppression. Vérifier les entrées. | La publication n’est pas encore votée lorsqu’aucun vote enregistré n’est trouvé par la vérification de suppression. | [Étapes ordonnées](#error-no-vote) |
| 400 | Type de champ incorrect | Valeur d’action non prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Publication active ou forum parent non disponible. | [Étapes ordonnées](#error-post-access) |
| 401 | Accès non autorisé | La carte ou la suppression n&#39;est pas disponible pour cet appelant. | [Étapes ordonnées](#error-post-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

`GET /posts/93101` avec le même contexte d&#39;élève et rapprochez les informations de vote renvoyées. Ne supposez pas que l&#39;appelant peut supprimer un vote simplement parce qu&#39;un autre élève a voté.

**Notes d&#39;utilisation**

- Cela supprime une action de vote, pas la publication.
- Aucun corps n&#39;est renvoyé. N&#39;analysez pas la réponse de publication publiée de la référence pour cette action.
- L’action omise s’applique à UP ; envoyez la direction prévue explicitement.

<a id="comment"></a>

## API de commentaire

Lire et créer des commentaires sous une publication, mettre à jour le contenu détenu et utiliser le contexte du propriétaire de la publication de questions pour un marqueur de réponse correcte. Un ID de commentaire provient de la liste des commentaires de la publication, et non de sa liste de réponses.

<a id="endpoint-31"></a>

### Point de terminaison 31

**GET /posts/{id}/comments**

Répertoriez les commentaires sous la publication sélectionnée avec les filtres d’état et de date pris en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez l’ID de publication à partir de `GET /posts` ou `GET /boards/{id}/posts`. Utilisez le contexte d’élève prévu et conservez le lien vers le forum de la publication.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication parent de `GET /posts` ou `GET /boards/{id}/posts`. |
| inclure | Requête | Non | String | Chemins de commentaires associés tels que parent et createdBy. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | String ; default -dateUpdated | Autorisé : dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| id | Requête | Non | ID de commentaire séparés par des virgules ; max. 10 | ID de commentaire renvoyés pour cette publication ; les contraintes de compte et de parent restent. |
| filter.state | Requête | Non | String | Autorisé : ACTIF, SUPPRIMÉ. Envoyer ACTIVE explicitement pour une vue de commentaire actif. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec les ressources de commentaire. Forme abrégée :

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. Au maximum 10 entrées de requête ID. |
| Tri | Quatre tris de dates pris en charge ; default -dateUpdated. |
| Les élèves comprennent | Publié. Commencez par parent ou createBy. Étendez parent.parent pour le forum du post, ou parent.parent.createdBy pour son créateur où renvoyé. userMentions est une liaison utilisateur, pas une instruction de modification. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La publication ou le forum parent n’est pas disponible. | [Étapes ordonnées](#error-comment-access) |
| 401 | Accès non autorisé | L’ID de publication donné n’est pas accessible à l’utilisateur. | [Étapes ordonnées](#error-comment-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Plus de 10 entrées d&#39;ID de requête. | [Étapes ordonnées](#error-ids) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Type de champ incorrect | État ou valeur de tri non pris en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].id` en tant qu&#39;ID de commentaire. Lisez la liaison parent pour la publication et la liaison createdBy pour le propriétaire du commentaire. Suivez les pages décalées selon vos besoins.

**Notes d&#39;utilisation**

- Cette liste renvoie les ressources de commentaire et non les réponses. Utiliser `GET /comments/{id}/replies` pour les réponses.
- Les utilisateurs mentionnés peuvent être ajoutés à inclus même si include est absent.
- Les données de commentaire manquantes ou vides ne sont pas un signal illimité pour supprimer le contenu parent mis en cache.

<a id="endpoint-32"></a>

### Point de terminaison 32

**POST /posts/{id}/comments**

Créer un commentaire sous la publication active sélectionnée.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de publication actif renvoyé dans un forum accessible. Le jeton de l’élève identifie le créateur du commentaire ; remplacez l’exemple d’ID de publication par la cible réelle.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de publication parent de `GET /posts` ou `GET /boards/{id}/posts`. |
| corps | Body | Oui | Objet de données JSON | type=comment avec le texte prévu ou richText. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | commenter. |
| `data.id` | Omettre lors de la création. |
| texte / richText | Envoyez le contenu prévu ; le texte enrichi non vide est prioritaire. |
| otherData / isPinned / commentMarker | Champs tapés facultatifs. isPinned est une chaîne ; commentMarker est un marqueur de position de chaîne spécifique au contexte, et non un ID parent. |
| resource | Objet plat facultatif `attributes.resource`. S&#39;il est fourni lors de la création, resource.data ne doit pas être vide. |
| state, dates, count, createdBy, userMentions | Ces valeurs lisibles ne sont pas transmises en tant que modifications de création de contenu ordinaires. Utilisez l’URI du parent. |

**Réponse**

200 OK avec le commentaire obtenu. Forme abrégée :

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La publication active ou le contexte parent n&#39;est pas disponible. | [Étapes ordonnées](#error-comment-access) |
| 401 | Accès non autorisé | Le panneau parent n’est pas disponible pour l’élève. | [Étapes ordonnées](#error-comment-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Un ID de création a été fourni. | [Étapes ordonnées](#error-content-id) |
| 400 | Type de champ incorrect / Objet de données manquant / Erreur générique. Vérifiez votre saisie. | Forme du corps ou champs tapés incorrects. | [Étapes ordonnées](#error-body) |
| 400 | Champ manquant | le champ de données est vide dans la ressource, lorsqu&#39;une ressource est fournie. | [Étapes ordonnées](#error-resource-data) |
| 403 | MOT_INCORRECT_TROUVÉ | Mot non acceptable fourni dans la demande. | [Étapes ordonnées](#error-profanity) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

La lecture a renvoyé `data.id`, puis `GET /comments/{id}`. Vérifiez le texte, le lien de publication parent, le lien du créateur et la ressource prévue, le cas échéant.

**Notes d&#39;utilisation**

- N’ajoutez pas d’ID de création et ne tentez pas de sélectionner un autre créateur avec createdBy.
- Le champ d’état lisible n’est pas un contrôle de transition d’état publié pour ce corps de commentaire.
- Cette opération ne transforme pas la liaison userMentions en une balise garantie ou une action de notification.

<a id="endpoint-33"></a>

### Point de terminaison 33

**GET /comments/{id}**

Lire un commentaire et les informations de publication ou de créateur prises en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de commentaire de `GET /posts/{id}/comments` ou une réponse de création de commentaire. Utilisez le jeton d’élève de l’appelant prévu.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire de `GET /posts/{id}/comments` ou réponse de création `data.id`. |
| inclure | Requête | Non | String | Commencez par parent ou createdBy et étendez les relations prises en charge. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une ressource de commentaire. Forme abrégée :

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Publié. Commencez par parent ou createBy. Étendez parent.parent pour le forum du post, ou parent.parent.createdBy pour son créateur où renvoyé. userMentions est une liaison utilisateur, pas une instruction de modification. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 401 | Accès non autorisé | L’ID de commentaire donné n’est pas accessible à l’utilisateur. | [Étapes ordonnées](#error-comment-access) |
| 400 | L&#39;objet n&#39;existe pas | Un résultat de commentaire ou le résultat associé demandé n’est pas disponible. | [Étapes ordonnées](#error-object) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data.id`, `attributes.text`/richText, isCorrectAnswer et le lien de publication parent. Lire les champs de ressources incorporées à `attributes.resource`, et non à `relationships.resource`.

**Notes d&#39;utilisation**

- Le propriétaire d’un commentaire est l’utilisateur createdBy lié. Le propriétaire du message de question est une autre vérification de propriété pour le marquage des réponses.
- Les utilisateurs mentionnés peuvent être retournés dans inclus même lors d&#39;un appel détaillé propre.

<a id="endpoint-34"></a>

### Point de terminaison 34

**PATCH /comments/{id}**

Modifiez le contenu du commentaire en tant que propriétaire ou modifiez un marqueur de réponse correcte en tant que propriétaire de la publication de questions.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Pour l’exemple de contenu principal, utilisez le jeton d’élève du propriétaire du commentaire. Lisez le commentaire et utilisez son `data.id` à la fois dans le chemin et dans le corps. Pour le marquage des réponses, utilisez l’exemple de propriétaire de question séparé ci-dessous.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire de `GET /posts/{id}/comments` ou réponse de création `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=comment ; id correspondant ; champs de contenu pris en charge ou modification du marqueur de réponse. |

**Demande**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.id` / `data.type` | ID de commentaire correspondant et type=comment. |
| texte / richText | Les modifications de contenu nécessitent le propriétaire du commentaire. Le texte enrichi non vide est prioritaire. |
| isCorrectAnswer | Booléen. Pour le modifier, le propriétaire d’une publication de QUESTION parente est nécessaire. |
| isPinned / otherData / commentMarker | Champs de contenu tapés facultatifs s’ils sont utilisés ; isPinned est une chaîne. |
| resource | Utilisez uniquement le remplacement de ressource prévu. Lisez d’abord le contenu en cours ; un remplacement vide ne doit pas être envoyé accidentellement. |
| state, count, dates, createdBy, userMentions | Non transmis en tant que modifications ordinaires. Le propriétaire d’une publication qui n’est pas le propriétaire du commentaire n’acquiert pas l’autorisation de modification de contenu via le marquage des réponses. |

**Réponse**

200 OK avec le commentaire obtenu. Forme abrégée de modification de contenu :

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Champ manquant/valeur de champ incorrecte | ID de corps ou incohérence d’ID manquants dans la payload de la demande. | [Étapes ordonnées](#error-content-id) |
| 401 | Accès non autorisé | L&#39;appelant ne possède pas le contenu ou le marqueur de réponse. | [Étapes ordonnées](#error-answer) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | La publication n’est pas de type QUESTION pour une demande de marqueur de réponse. | [Étapes ordonnées](#error-answer) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Le commentaire actif ou le contexte parent n&#39;est pas disponible. | [Étapes ordonnées](#error-comment-access) |
| 400 | Type de champ incorrect | Champ de corps saisi incorrect. | [Étapes ordonnées](#error-body) |
| 403 | MOT_INCORRECT_TROUVÉ | Mot non acceptable fourni dans la demande. | [Étapes ordonnées](#error-profanity) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

`GET /comments/112101` et comparez le contenu demandé ou isCorrectAnswer. Pour les modifications de réponse, GET également la publication parente et l&#39;inspection isAnswered. Confirmez l&#39;attribut qui appartient réellement à l&#39;opération autorisée de cet appelant.

**Notes d&#39;utilisation**

- Un propriétaire de message de question qui n’est pas le propriétaire du commentaire peut modifier le marqueur de réponse, mais les autres attributs de commentaire ne sont pas des modifications de contenu dans ce contexte.
- Passer l&#39;état à SUPPRIMÉ via ce corps n&#39;est pas une suppression ; utilisez `DELETE /comments/{id}`.
- Un remplacement de ressource peut affecter la pièce jointe précédente. Envoyez des valeurs délibérées et lisez le résultat en retour.

#### Marquer une réponse à une question

Ce corps distinct utilise le **jeton d’élève du propriétaire de la publication de questions** avec `learner:read` et `learner:write`. La publication doit avoir postingType=QUESTION et 112101 doit être un commentaire renvoyé par `GET /posts/93101/comments`. Le propriétaire du commentaire peut être un autre élève.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

Utilisez false au lieu de true pour désélectionner la réponse. Si le propriétaire de la publication n’est pas le propriétaire du commentaire, les autres champs de commentaire ne deviennent pas des modifications de contenu. Confirmez que le commentaire renvoyé est correct et que la publication est traitée par leurs GET prises en charge.

<a id="endpoint-35"></a>

### Point de terminaison 35

**DELETE /comments/{id}**

Supprimez le commentaire sélectionné via l’action de suppression prise en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lisez le commentaire et conservez son ID de commentaire renvoyé, son ID de publication parent et le contenu prévu avant une suppression de compte de test autorisée.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire de `GET /posts/{id}/comments` ou réponse de création `data.id`. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

204 Aucun contenu sans commentaire Corps JSON.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | L’ID de commentaire n’est pas disponible dans ce contexte de compte/type. | [Étapes ordonnées](#error-object) |
| 400 | Échec de la suppression. Vérifier les entrées. | commentaire introuvable :: `<commentId>`, y compris une cible déjà supprimée. | [Étapes ordonnées](#error-delete) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Le commentaire, la publication ou le contexte de forum actif n’est pas disponible. | [Étapes ordonnées](#error-comment-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Utilisez un détail de commentaire autorisé séparément ou une lecture de liste de commentaires parente pour rapprocher les états. Par exemple, utilisez `GET /posts/93101/comments?ids=112101&filter.state=DELETED` lorsque cela est autorisé et inspecter a renvoyé `attributes.state`.

**Notes d&#39;utilisation**

- La réponse positive réelle est 204, et non la réponse générique de la référence à 200 commentaires.
- Ne déduisez pas la suppression d’une seule erreur de rôle/accès. La suppression et la suppression du vote sont des actions distinctes.

<a id="endpoint-36"></a>

### Point de terminaison 36

**POST /comments/{id}/reportAbuse**

Signaler le commentaire sélectionné avec une explication.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de commentaire renvoyé par la liste des commentaires du post sélectionné. Confirmez le commentaire prévu et le contexte parent actif avant de créer le rapport.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire de `GET /posts/{id}/comments` ou réponse de création `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=reportAbuse avec une chaîne de motif explicative. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Le motif de rapport prévu sous forme de chaîne. |
| `data.id` | Ne construisez pas d&#39;ID de rapport ; l&#39;URI identifie la cible. |

**Réponse**

201 Créé sans corps de réponse. Aucun ID de ressource de rapport n’est renvoyé.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Le commentaire ou le contexte parent actif n&#39;est pas disponible. | [Étapes ordonnées](#error-comment-access) |
| 400 | Objet de données manquant / Type de champ incorrect / Erreur générique. Vérifiez votre saisie. | Corps de rapport incorrect. | [Étapes ordonnées](#error-body) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

Vérifiez la réponse 201 pour la cible prévue. Utilisez le workflow de modération de l’apprentissage par les réseaux sociaux approprié pour le suivi. Ce groupe ne fournit pas de GET d’état de rapport.

**Notes d&#39;utilisation**

- La réponse positive est 201 sans ressource de rapport JSON, et non le modèle 200 générique indiqué dans la référence API.
- Utilisez l’ID de commentaire, et non l’ID de publication parent ou un ID de réponse.

<a id="endpoint-37"></a>

### Point de terminaison 37

**POST /comments/{id}/vote**

Soumettez le vote pour ou contre de l’élève sur un commentaire actif.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lisez le commentaire cible et confirmez le contexte de publication/conseil actif prévu. Utilisez son ID de commentaire et envoyez le sens du vote de manière explicite.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire de `GET /posts/{id}/comments` ou réponse de création `data.id`. |
| action | Requête | Non, envoyer explicitement | Chaîne ; valeur par défaut HAUT | Valeurs autorisées : UP, DOWN. L&#39;omission s&#39;applique à UP. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse, pas de ressource de commentaire renvoyée.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Type de champ incorrect | Valeur d’action non prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Commentaire actif ou contexte parent non disponible. | [Étapes ordonnées](#error-comment-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

`GET /comments/112101` avec le même contexte d&#39;élève et le même rapprochement ont renvoyé les informations et les compteurs de vote. N’utilisez pas les compteurs comme ID de demande.

**Notes d&#39;utilisation**

- Pas de corps. Les champs de réponse upVote, downVote et myVoteStatus ne sont pas des commandes de vote d’entrée.
- Envoyez l’action prévue explicitement ; ne dépendez pas de la combinaison obligatoire/par défaut de la référence.

<a id="endpoint-38"></a>

### Point de terminaison 38

**DELETE /comments/{id}/vote**

Supprimez l&#39;action de vote HAUSSE ou BAISSE prévue de l&#39;appelant du commentaire.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lisez le commentaire cible et réconciliez la direction que cet élève a l’intention de supprimer. Ne déduisez pas l&#39;action de l&#39;appelant à partir du vote d&#39;un autre élève.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire de `GET /posts/{id}/comments` ou réponse de création `data.id`. |
| action | Requête | Non, envoyer explicitement | Chaîne ; valeur par défaut HAUT | Valeurs autorisées : UP, DOWN. Correspond à la direction de suppression prévue. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Échec de la suppression. Vérifier les entrées. | le commentaire n’est pas encore mis aux voix lorsque le contrôle de suppression ne détecte aucun vote enregistré. | [Étapes ordonnées](#error-no-vote) |
| 400 | Type de champ incorrect | Valeur d’action non prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Commentaire actif ou contexte parent non disponible. | [Étapes ordonnées](#error-comment-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

`GET /comments/112101` avec le même contexte d&#39;élève et la même réconciliation ont renvoyé les informations de vote. Conservez le commentaire ; cette action ne le supprime pas.

**Notes d&#39;utilisation**

- L’action omise s’applique à UP ; envoyez la direction prévue explicitement.
- Ne vous attendez pas à un commentaire dans un corps JSON malgré le modèle de réponse de référence publié.

<a id="reply"></a>

## API de réponse

Continuez un fil de commentaires à l’aide des ID de réponse renvoyés par la liste de réponses de ce commentaire. Les modifications de contenu de réponse nécessitent le propriétaire de la réponse ; un propriétaire de commentaire ou de publication n’est pas automatiquement le propriétaire de la réponse.

<a id="endpoint-39"></a>

### Point de terminaison 39

**GET /commentaires/{id}/réponses**

Répertoriez les réponses sous le commentaire sélectionné avec les filtres d’état et de date pris en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez l&#39;ID de commentaire de `GET /posts/{id}/comments` et utilisez le contexte de l&#39;élève destiné à lire le fil de discussion.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de commentaire parent de `GET /posts/{id}/comments` ; il ne s&#39;agit pas d&#39;un ID de réponse. |
| inclure | Requête | Non | String | Chemins associés tels que parent et createdBy. |
| page[offset] | Requête | Non | Entier ; 0 par défaut | Nombre d&#39;enregistrements à ignorer. Utilisez une valeur non négative. |
| page[limit] | Requête | Non | Entier ; 10 par défaut | Normal maximum 10, avec ou sans inclusion. Utilisez un format de page positif. |
| tri | Requête | Non | String ; default -dateUpdated | Autorisé : dateCreated, dateUpdated, -dateCreated, -dateUpdated. |
| id | Requête | Non | ID de réponse séparés par des virgules ; max. 10 | ID de réponse renvoyés pour ce commentaire ; les contraintes de compte et de parent restent. |
| filter.state | Requête | Non | String | Autorisé : ACTIF, SUPPRIMÉ. Utilisez ACTIVE pour l’affichage de réponse active prévu. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec ressources de réponse. Forme abrégée :

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Décalage ; 0/10 par défaut ; 10 maximum normal. Au maximum 10 entrées de requête ID. |
| Tri | Quatre tris de dates pris en charge ; default -dateUpdated. |
| Les élèves comprennent | Publié. Commencez par parent ou createBy. Prolongez parent.parent pour la publication, puis parent.parent.parent pour le forum. Résolvez chaque relation renvoyée par son type et son ID. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Limite de pages dépassée | Le nombre maximal de pages est de 10. | [Étapes ordonnées](#error-page) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Corrigez les valeurs de page négatives et les valeurs de requête non valides. | [Étapes ordonnées](#error-format) |
| 401 | Accès non autorisé | Le contexte du commentaire/du forum n&#39;est pas accessible à l&#39;appelant. | [Étapes ordonnées](#error-reply-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Plus de 10 entrées d&#39;ID de requête. | [Étapes ordonnées](#error-ids) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Type de champ incorrect | État ou valeur de tri non pris en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lire `data[].id` comme ID de réponse. Lisez `relationships.parent.data` de chaque réponse pour son commentaire parent, puis utilisez le lien parent de ce commentaire pour la publication.

**Notes d&#39;utilisation**

- Cette liste renvoie des réponses, et non les commentaires de niveau supérieur du post sélectionné.
- Les utilisateurs mentionnés peuvent apparaître dans inclus sans requête include explicite.
- Une page vide n’est pas un signal universel de suppression de gabarit.

<a id="endpoint-40"></a>

### Point de terminaison 40

**POST /comments/{id}/réponses**

Créer une réponse au commentaire actif sélectionné.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de commentaire de la liste des commentaires du post sélectionné. Vérifiez le commentaire actif et le contexte de post-publication/forum disponible. Le jeton de l’élève identifie le créateur de la réponse.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID du commentaire parent de `GET /posts/{id}/comments`. |
| corps | Body | Oui | Objet de données JSON | type=reply avec le texte prévu ou richText. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | réponse. |
| `data.id` | Omettre lors de la création. |
| texte / richText | Envoyez le contenu de la réponse prévue ; le texte enrichi non vide est prioritaire. |
| otherData / isPinned | Champs tapés facultatifs. isPinned est une chaîne et non un booléen JSON. |
| resource | Objet plat facultatif `attributes.resource` ; resource.data ne doit pas être vide lorsqu&#39;il est fourni lors de la création. |
| state, count, dates, createdBy, userMentions | Les valeurs lisibles ne sont pas transférées en tant que modifications de création de réponse ordinaires. L’URI sélectionne le commentaire parent. |

**Réponse**

200 OK avec la réponse obtenue. Forme abrégée :

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Le commentaire actif ou le contexte parent n&#39;est pas disponible. | [Étapes ordonnées](#error-reply-access) |
| 401 | Accès non autorisé | La carte parent n&#39;est pas disponible pour l&#39;appelant. | [Étapes ordonnées](#error-reply-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Un ID de création a été fourni. | [Étapes ordonnées](#error-content-id) |
| 400 | Type de champ incorrect / Objet de données manquant / Erreur générique. Vérifiez votre saisie. | Forme du corps ou champs tapés incorrects. | [Étapes ordonnées](#error-body) |
| 400 | Champ manquant | le champ de données est vide dans la ressource, lorsqu&#39;une ressource est fournie. | [Étapes ordonnées](#error-resource-data) |
| 403 | MOT_INCORRECT_TROUVÉ | Mot non acceptable fourni dans la demande. | [Étapes ordonnées](#error-profanity) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

La lecture a renvoyé `data.id`, puis `GET /replies/{id}`. Vérifiez le texte, le créateur, le lien du commentaire parent et toute ressource prévue.

**Notes d&#39;utilisation**

- Ne fournissez pas d’ID de réponse lors de la création ou utilisez createdBy pour choisir un autre créateur.
- Utilisez la forme de requête type public=reply. L’état lisible, les compteurs et les userMentions ne sont pas des commandes de création.

<a id="endpoint-41"></a>

### Point de terminaison 41

**GET /réponses/{id}**

Lire une réponse et son commentaire associé ou son contexte de créateur pris en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de réponse de `GET /comments/{id}/replies` ou sa réponse de création, et non un ID de commentaire de niveau supérieur.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de réponse de `GET /comments/{id}/replies` ou réponse de création de réponse `data.id`. |
| inclure | Requête | Non | String | Commencez par parent ou createdBy, puis étendez les relations prises en charge. |

**Demande**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK avec une ressource de réponse. Forme abrégée :

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Publié. Commencez par parent ou createBy. Prolongez parent.parent pour la publication, puis parent.parent.parent pour le forum. Résolvez chaque relation renvoyée par son type et son ID. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 401 | Accès non autorisé | L&#39;ID de commentaire indiqué n&#39;est pas accessible à l&#39;utilisateur peut être retourné pour ce contexte de réponse. | [Étapes ordonnées](#error-reply-access) |
| 400 | L&#39;objet n&#39;existe pas | Un résultat de réponse ou un résultat associé n’est pas disponible. | [Étapes ordonnées](#error-object) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes | Chemin d&#39;inclusion non valide. | [Étapes ordonnées](#error-include) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Lisez `data.id` comme ID de réponse et `relationships.parent.data` comme commentaire parent. Lire `attributes.resource` directement s&#39;il est présent ; il s&#39;agit d&#39;un objet incorporé et non d&#39;un identifiant de relation.

**Notes d&#39;utilisation**

- Le propriétaire de la réponse est l’utilisateur createdBy lié, pas nécessairement le propriétaire de la publication ou du commentaire.
- Les utilisateurs mentionnés peuvent apparaître dans inclus sur une lecture propre.

<a id="endpoint-42"></a>

### Point de terminaison 42

**PATCH /réponses/{id}**

Modifiez le contenu de la réponse en tant que propriétaire de la réponse authentifiée.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

GET de la réponse actuelle et utilisation du jeton d’élève du propriétaire de la réponse. Copiez son `data.id` à la fois dans le chemin d&#39;accès et dans le corps, puis envoyez les modifications de contenu prévues.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de réponse de `GET /comments/{id}/replies` ou réponse de création de réponse `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=reply avec id correspondant et champs de contenu pris en charge. |

**Demande**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.id` / `data.type` | ID de réponse correspondant et type public = réponse. |
| texte / richText | Les modifications de contenu nécessitent le propriétaire de la réponse. Le texte enrichi non vide est prioritaire. |
| otherData / isPinned | Champs de contenu tapés facultatifs ; isPinned est une chaîne. |
| resource | Seulement un remplacement délibéré des ressources. Lire la pièce jointe/le contenu actuel avant de le modifier. |
| state, count, dates, createdBy, userMentions | Non transmis en tant que modifications ordinaires. N’utilisez pas ce corps pour une transition de cycle de vie ou une action de mention garantie. |

**Réponse**

200 OK avec la réponse obtenue. Forme abrégée :

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Champ manquant/valeur de champ incorrecte | ID de corps ou incohérence d’ID manquants dans la payload de la demande. | [Étapes ordonnées](#error-content-id) |
| 401 | Accès non autorisé | L&#39;appelant n&#39;est pas le propriétaire de la réponse. | [Étapes ordonnées](#error-reply-access) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La réponse active ou le contexte parent n&#39;est pas disponible. | [Étapes ordonnées](#error-reply-access) |
| 400 | Type de champ incorrect | Champ saisi incorrect. | [Étapes ordonnées](#error-body) |
| 403 | MOT_INCORRECT_TROUVÉ | Mot non acceptable fourni dans la demande. | [Étapes ordonnées](#error-profanity) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

`GET /replies/121101` avec le contexte d&#39;élève prévu et comparez les champs de contenu, d&#39;épingle et de ressources réels demandés. Lisez à nouveau les valeurs au lieu de supposer que chaque champ accepté a été modifié.

**Notes d&#39;utilisation**

- Le propriétaire d’une publication, d’un commentaire, d’un modérateur de forum ou d’un administrateur ne peut pas remplacer le propriétaire de la réponse dans ce PATCH de contenu.
- Utiliser `DELETE /replies/{id}` pour la suppression ; l&#39;état dans ce corps de contenu n&#39;est pas transféré en tant que modification du cycle de vie.
- Un remplacement de ressource vide peut affecter la pièce jointe précédente. Envoyez des valeurs délibérées et vérifiez le résultat.

<a id="endpoint-43"></a>

### Point de terminaison 43

**DELETE /réponses/{id}**

Supprimer la réponse sélectionnée via son action de suppression prise en charge.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Lisez et confirmez la réponse et conservez l’ID de commentaire parent réel de son lien avant une suppression de compte de test autorisée.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de réponse de `GET /comments/{id}/replies` ou réponse de création de réponse `data.id`. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

204 Aucun contenu sans réponse Corps JSON.

```http
HTTP/1.1 204 No Content
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | L&#39;objet n&#39;existe pas | L&#39;ID de réponse n&#39;est pas disponible dans ce contexte de compte/type. | [Étapes ordonnées](#error-object) |
| 400 | Échec de la suppression. Vérifier les entrées. | réponse introuvable :: `<replyId>`, y compris une cible déjà supprimée. | [Étapes ordonnées](#error-delete) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La réponse active ou le contexte parent n&#39;est pas disponible. | [Étapes ordonnées](#error-reply-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

Utiliser un détail de réponse autorisé séparément ou une lecture de liste de réponses parente pour l&#39;état de rapprochement. Par exemple, utilisez `GET /comments/112101/replies?ids=121101&filter.state=DELETED` lorsque cela est autorisé et inspecter a renvoyé `attributes.state`.

**Notes d&#39;utilisation**

- La réponse réelle est 204, et non le modèle de réponse générique 200 de la référence.
- Ne remplacez pas l’ID de commentaire parent et ne déduisez pas la suppression d’une seule erreur d’accès.

<a id="endpoint-44"></a>

### Point de terminaison 44

**POST /réponses/{id}/reportAbuse**

Signaler la réponse sélectionnée avec un motif explicatif.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez un ID de réponse renvoyé par la liste des réponses du commentaire sélectionné. Confirmez le contexte parent cible et actif avant de le signaler.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de réponse de `GET /comments/{id}/replies` ou réponse de création de réponse `data.id`. |
| corps | Body | Oui | Objet de données JSON | type=reportAbuse avec une chaîne de motif explicative. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**Corps de la demande**

Remplacez les valeurs de l&#39;exemple par les valeurs de compte de test. Collez ce fichier JSON en tant que corps de requête distinct :

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| Champ Courant | Exigence |
| --- | --- |
| `data.type` | reportAbuse. |
| `data.attributes.reason` | Le motif prévu sous forme de chaîne. |
| `data.id` | Ne construisez pas d’identifiant de rapport ; le chemin sélectionne la réponse cible. |

**Réponse**

201 Créé sans corps de réponse. Aucun ID de ressource de rapport n’est renvoyé.

```http
HTTP/1.1 201 Created
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | La réponse ou le contexte parent actif n&#39;est pas disponible. | [Étapes ordonnées](#error-reply-access) |
| 400 | Objet de données manquant / Type de champ incorrect / Erreur générique. Vérifiez votre saisie. | Corps de rapport incorrect. | [Étapes ordonnées](#error-body) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |
| 400 | Format non valide fourni pour les attributs/le corps. Vérifiez la payload d’entrée. | Corps de requête JSON incorrect ou illisible. | [Étapes ordonnées](#error-json-format) |

**Confirmer le résultat**

Vérifiez le résultat 201 pour la cible prévue. Utilisez le workflow de modération de l’apprentissage par les réseaux sociaux pour le suivi. Ces groupes n’exposent pas de GET d’état de rapport pour cette action.

**Notes d&#39;utilisation**

- Cette opération JSON-body signale une réponse, pas le commentaire parent.
- Ne vous attendez pas à ce que le corps de la ressource de rapport soit publié par la réponse 200 générique de la référence.

<a id="endpoint-45"></a>

### Point de terminaison 45

**POST /réponses/{id}/vote**

Soumettez l’action de vote vers le haut ou vers le bas de l’élève sur la réponse active sélectionnée.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Obtenez l’ID de réponse à partir de la liste des réponses du commentaire parent et vérifiez le contexte actif prévu. Envoyez la direction explicitement.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de réponse de `GET /comments/{id}/replies` ou réponse de création de réponse `data.id`. |
| action | Requête | Non, envoyer explicitement | Chaîne ; valeur par défaut HAUT | Valeurs autorisées : UP, DOWN. L&#39;omission s&#39;applique à UP. |

**Demande**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse, pas de ressource de réponse.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Type de champ incorrect | Valeur d’action non prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Réponse active non disponible ou contexte parent. | [Étapes ordonnées](#error-reply-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

`GET /replies/121101` avec le même contexte d&#39;élève et le même rapprochement ont renvoyé les informations et les compteurs de vote. Les compteurs renvoyés ne sont pas un ID de transaction de demande.

**Notes d&#39;utilisation**

- Pas de corps. Ne soumettez pas les attributs upVote, downVote ou myVoteStatus en tant que vote.
- Envoyez l’action explicitement plutôt que de compter sur la combinaison requise/par défaut de la référence.

<a id="endpoint-46"></a>

### Point de terminaison 46

**DELETE /réponses/{id}/vote**

Supprimez l&#39;action de vote HAUSSE ou BAISSE prévue de l&#39;appelant de la réponse.

**Accès et évaluation**

| Élément | Exigence |
| --- | --- |
| Contexte de l’élève | Disponible avec `learner:read`, `learner:write` |
| Contexte d’administration | Non disponible. Les autorisations OAuth d’administrateur n’autorisent pas cette opération. |
| Taux publié | 15 demandes par minute |

**Avant D&#39;Appeler**

Utilisez l’ID de réponse et le sens que l’élève souhaite supprimer. Vérifier l’état actuel lors de la réconciliation d’une demande incertaine précédente.

**Paramètres**

| Nom | Lieu | Obligatoire | Type/Par défaut | Utiliser et source d’ID |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | String | ID de réponse de `GET /comments/{id}/replies` ou réponse de création de réponse `data.id`. |
| action | Requête | Non, envoyer explicitement | Chaîne ; valeur par défaut HAUT | Valeurs autorisées : UP, DOWN. Utilisez la direction de suppression prévue. |

**Demande**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**Corps de la demande**

**Aucun corps.** Utilisez les paramètres de chemin et de requête affichés.

**Réponse**

200 OK sans corps de réponse.

```http
HTTP/1.1 200 OK
```

**Pagination, tri et inclusion**

| Fonctionnalité | Assistance |
| --- | --- |
| Pagination | Sans objet. |
| Tri | Sans objet. |
| Les élèves comprennent | Non publié ou consommé pour cette opération. |
| Les administrateurs comprennent | Non disponible ; l&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. |

**Erreurs et étapes suivantes**

| HTTP | Titre de la réponse | Condition/Détail | Dépannage |
| --- | --- | --- | --- |
| 401 | Accès non autorisé | Vérifiez l’autorisation de l’élève et l’accès autorisé. | [Étapes ordonnées](#error-auth) |
| 400 | Échec de la suppression. Vérifier les entrées. | la réponse n’est pas encore mise aux voix lorsque le contrôle de suppression ne détecte aucun vote enregistré. | [Étapes ordonnées](#error-no-vote) |
| 400 | Type de champ incorrect | Valeur d’action non prise en charge. | [Étapes ordonnées](#error-query-values) |
| 400 | Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes / L’objet n’existe pas | Réponse active non disponible ou contexte parent. | [Étapes ordonnées](#error-reply-access) |
| 400 | Types de médias non pris en charge | Correct Accepter et, pour les écritures JSON, Content-Type. | [Étapes ordonnées](#error-media) |

**Confirmer le résultat**

`GET /replies/121101` avec le même contexte d&#39;élève et la même réconciliation ont renvoyé les informations de vote. La réponse reste ; il ne s’agit pas de son opération de suppression.

**Notes d&#39;utilisation**

- L’action omise s’applique à UP. Utilisez la direction réellement prévue pour l&#39;enlèvement.
- Ne vous attendez pas à recevoir de commentaire ou de réponse de la ressource JSON malgré le modèle publié de la référence.

<a id="errors"></a>

## Résolution des erreurs

Lire le statut HTTP, le titre et `source.info` s&#39;il est présent. Les échecs de requête traités peuvent utiliser un objet d’erreur plat plutôt que la forme de méta-erreur compacte affichée dans la référence API. N’utilisez le code ou le errorId que lorsqu’il est renvoyé ; toutes les erreurs ne les fournissent pas. Les réponses réussies peuvent également contenir `meta.errors` ou omettre des données associées qui n&#39;ont pas pu être résolues. Suivez la procédure numérotée liée à partir du tableau d&#39;erreurs de l&#39;opération.

<a id="error-auth"></a>

### 401 : Accès non autorisé

**Informations renvoyées :** le contexte de l&#39;élève ou l&#39;accès autorisé ne sont pas suffisants, ou l&#39;apprentissage par les réseaux sociaux n&#39;est pas activé pour le compte ou l&#39;appelant. Tous ces éléments renvoient le titre `Unauthorized Access` sans `source.info`. Suivez les étapes ci-dessous pour les distinguer.

1. Administrateur d’intégration : vérifiez les autorisations OAuth des élèves de l’application et la région/le compte utilisé pour l’autorisation. Obtenir un jeton de contexte d’élève plutôt qu’un jeton de contexte d’administrateur.
2. Développeur : vérifiez que l’en-tête d’autorisation est présent et utilise le jeton d’élève prévu. N’enregistrez pas le jeton.
3. Administrateur ou participant au forum : en cas d’échec de l’accès aux objets, cochez la case Activation de l’apprentissage par les réseaux sociaux, l’audience du forum, l’appartenance au forum privé et le propriétaire réel du contenu dans l’interface utilisateur.
4. Si l’échec est un problème de format de jeton ou de jeton expiré, corrigez l’autorisation dans l’intégration. Un auteur ou un modérateur de forum ne peut pas réparer un jeton ou remplacer la propriété du contenu.

<a id="error-page"></a>

### 400 : limite de pages dépassée

**Informations renvoyées :** `source.info` peut contenir 10.

1. Développeur : définissez page[limit] sur une valeur positive inférieure ou égale à 10 et redémarrez la séquence de pages prévue.
2. Conservez les mêmes filtres, tris et inclusions tout en suivant la séquence. Ne changez pas une liste de décalage en pagination du curseur.
3. Aucun paramètre de l’interface utilisateur Administrateur ou Auteur ne modifie une valeur de page incorrecte. Cette correction appartient à l’intégration.

<a id="error-format"></a>

### 400 : Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes

**Informations renvoyées :** la demande peut avoir une valeur de page, une valeur de requête, un format d&#39;ID ou une combinaison non valide.

1. Développeur : vérifiez la méthode exacte, le chemin /primeapi/v2, l’orthographe du paramètre et les valeurs autorisées dans la table des opérations. Utilisez des ID de chaîne renvoyés par le point de terminaison de découverte approprié.
2. Supprimez les paramètres de requête non pris en charge et corrigez les valeurs de page négatives. Conservez le gabarit de tracé et les filtres requis inchangés.
3. En cas de problème d’enregistrement cible, demandez à l’administrateur ou au participant au forum de vérifier le forum/contenu dans Apprentissage par les réseaux sociaux. Pour un problème de formatage, il n’existe aucun correctif pour l’interface utilisateur de l’administrateur ou de l’auteur ; l’intégration doit corriger la demande.

<a id="error-self"></a>

### 400 : incompatibilité d’utilisateur

**Informations renvoyées :** l&#39;utilisateur dans la variable de chemin ne correspond pas à l&#39;utilisateur actuel

1. Développeur : appelez `GET /user` à l’aide du même jeton d’élève et copiez `data.id`.
2. Utiliser cet ID dans `GET /socialProfiles/{id}/followed`. N’utilisez pas l’ID d’une autre personne ou un ID obtenu à partir d’un autre compte/jeton.
3. Administrateur d’intégration : corrigez le contexte d’autorisation si l’application agit comme le mauvais élève. Un rôle d’interface utilisateur d’administrateur ou d’auteur ne remplace pas la règle d’autonomie uniquement.

<a id="error-object"></a>

### 400 : l&#39;objet n&#39;existe pas

**Informations renvoyées :** le code peut être OBJECT_DOESNT_EXIST ; `source.info` identifie l&#39;objet ou la valeur non disponible.

1. Développeur : récupérez à nouveau l’ID à partir du point de terminaison de découverte pour ce type de ressource, dans le même compte et la même région.
2. Administrateur ou participant au forum : vérifiez que le forum, le contenu, la compétence ou l’utilisateur prévu est présent et accessible dans l’interface utilisateur applicable. Pour les compétences, l&#39;administrateur vérifie la définition de compétence active.
3. Pour un profil de réseau social, distinguez l’utilisateur du compte d’un utilisateur disposant de statistiques sur les réseaux sociaux. Vérifiez le profil d’apprentissage par les réseaux sociaux de l’élève au lieu de supposer que chaque enregistrement `GET /users` garantit une réponse de profil social.
4. Ne créez pas ou ne supprimez pas un utilisateur pour corriger un ID incorrect et ne traitez pas chaque 400 ou 401 comme une preuve qu’un objet a été supprimé.

<a id="error-body"></a>

### 400 : objet de données manquant / champ manquant / type de champ incorrect

**Informations renvoyées :** le titre de la réponse identifie un wrapper de données manquant, un champ ou un type incorrect. Certains corps mal formés produisent une erreur générique. Vérifiez votre saisie.

1. Développeur : commencez par l’exemple JSON distinct de l’opération. Les écritures de ressources utilisent un objet de données ; les écritures d&#39;appartenance utilisent un ensemble de données d&#39;identifiants utilisateur.
2. Utilisez des chaînes JSON pour les ID et le type spécifié. Conservez les attributs requis et faites correspondre le chemin d’accès d’un ID de corps de PATCH. Utilisez des valeurs booléennes JSON uniquement pour les champs booléens ; isPinned est une chaîne.
3. Ne collez pas un objet de réponse contenant des compteurs et des dates en tant que corps d&#39;écriture. Corrigez la syntaxe JSON et le type de contenu.
4. Aucune action de l’interface utilisateur de l’administrateur ou de l’auteur ne répare les fichiers JSON incorrects ou une incompatibilité de type ; l’intégration détient la correction.

<a id="error-query-values"></a>

### 400 : type de champ incorrect

**Informations renvoyées :** `source.info` peut nommer un paramètre de requête et ses valeurs autorisées.

1. Développeur : utilisez l’une des valeurs autorisées exactes dans la table des paramètres, y compris la casse.
2. Pour les votes, envoyez action=UP ou action=DOWN explicitement. Pour les statistiques sociales, utilisez allTime, 7, 14 ou 30 pour filter.window.
3. Aucun paramètre d’interface utilisateur d’administrateur ou d’auteur ne modifie une erreur de format de requête ; corrigez-la dans l’intégration.

<a id="error-ids"></a>

### 400 : Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes

**Informations renvoyées :** le nombre maximal d&#39;identifiants pouvant être transmis à la fois est de 10

1. Développeur : divisez la requête d’ID en listes d’au plus 10 ID séparés par des virgules. Utilisez la liste des ressources prises en charge sous le parent approprié.
2. Conservez les ID en tant que chaînes renvoyées et conservez le compte, la zone géographique, les filtres et les autorisations. Ne supposez pas qu’une page sans inclusion plus grande augmente le plafond d’ID.
3. Aucune action de l’interface utilisateur Administrateur ou Auteur ne modifie une requête surdimensionnée. L’intégration doit réduire le lot.

<a id="error-board-body"></a>

### 400 : champs de demande de forum

**Informations renvoyées :** les titres incluent une demande incorrecte. Vérifiez l’URL, les paramètres et les en-têtes, la valeur de champ incorrecte et le champ manquant. Exemples de `source.info` : type de visibilité non reconnu ; le nom ne peut pas rester vide ; l&#39;ID du tableau ne correspond pas.

1. Développeur : incluez un nom non vide et une visibilité reconnue (PUBLIC, PRIVATE ou RESTRICTED). Dans le PATCH, incluez `data.id` correspondant au chemin.
2. Pour la création, omettez `data.id` et fournissez une liste de liaison de compétences non vide à l&#39;aide des ID de compétence numérique actifs de `GET /skills`.
3. Administrateur : vérifiez les compétences sélectionnées et les autorisations de création de forums dans les paramètres d’apprentissage par les réseaux sociaux. Un corps valide n&#39;accorde pas d&#39;autorisation de gestion du forum.
4. Ne soumettez pas state=DELETED ou state=RETIRED en tant que modification de tableau. Utilisez l’opération de DELETE documentée pour la suppression ; un auteur ne peut pas remplacer une propriété ou un échec d’accès.

<a id="error-board-create"></a>

### 400 : Création de conseils d&#39;administration et association de compétences

**Informations renvoyées :** exemples : la compétence doit être associée au forum, les ID de compétence non valides et une réponse « Objet de compétence non disponible » n&#39;existe pas.

1. Développeur : lisez `GET /boards` avec filter.createdBy défini sur l&#39;ID de l&#39;appelant de `GET /user` et sort=-dateCreated. Recherchez un forum correspondant à la création prévue avant de réessayer.
2. Administrateur ou participant au forum : vérifiez les forums récents dans l’Apprentissage par les réseaux sociaux et confirmez si un forum a été créé sans l’association de compétences prévue.
3. Développeur et administrateur : récupérez les ID de définition de compétence actifs à partir de `GET /skills` et corrigez la liaison de compétence. N’utilisez pas d’ID composés de niveau compétence.
4. Si le forum prévu existe, utilisez son ID renvoyé dans un PATCH autorisé avec le nom, la visibilité et la liste de compétences valides prévues. N’envoyez pas un autre POST à l’aveugle.

<a id="error-board-missing"></a>

### 400 / 401 : Tableau non disponible

**Informations renvoyées :** une action de tableau actif peut renvoyer le tableau est introuvable :<id>; une vérification détaillée/d’accès peut renvoyer Accès non autorisé.

1. Développeur : récupérez à nouveau l&#39;ID du forum à partir de `GET /boards` dans le même compte et le même contexte d&#39;élève. N’utilisez pas d’identifiant de raccourci ou d’identifiant de publication.
2. Administrateur ou participant au forum : vérifiez l’état et le public actuels du forum dans Apprentissage par les réseaux sociaux. Pour un forum privé, vérifiez l&#39;abonnement réel de l&#39;appelant.
3. Utilisez l’opération appropriée à cet état et à cette autorisation. Une entrée de liste manquante ou une erreur d’autorisation seule ne constitue pas une preuve de suppression.
4. Un jeton de rôle d’auteur ou de contexte d’administration ne contourne pas ces opérations de contexte d’élève.

<a id="error-members"></a>

### 400 : corps de l&#39;identifiant utilisateur de la carte

**Informations renvoyées :** Exemples : objet de données manquant, liste de données attendue et soit type soit id manquant. Vérifiez votre saisie.

1. Développeur : fournissez un tableau de données dont les entrées contiennent chacune type=user et un id de chaîne. Ne collez pas d’identifiants de ressource de tableau ou de groupe d’utilisateurs.
2. Obtenez les ID utilisateur de `GET /users` ou `GET /users/{id}` dans le compte prévu et corrigez les types d&#39;identifiants manquants ou incorrects.
3. Administrateur ou participant au forum : vérifiez le forum et les personnes sélectionnés dans Apprentissage par les réseaux sociaux. Pour les ajouts d’utilisateurs, choisissez le forum PRIVÉ prévu, et non un forum public ou restreint.
4. L’intégration possède le formatage JSON. Les modifications apportées à l’interface utilisateur de l’administrateur/auteur ne peuvent pas réparer un tableau de données incorrect.

<a id="error-member-visibility"></a>

### 400 : Impossible d&#39;ajouter des utilisateurs à ce type de forum

**Informations renvoyées :** utilisateurs ne peuvent pas être ajoutés car la visibilité du forum est publique ; ou utilisateurs ne peuvent pas être ajoutés car la visibilité du forum est restreinte

1. Développeur : lisez `GET /boards/{id}` et vérifiez `data.attributes.visibility`. `POST /boards/{id}/users` est destiné à un abonnement d&#39;utilisateur au forum privé.
2. Administrateur ou participant au forum : confirmez qu’un forum privé est la limite d’audience prévue. Ne modifiez pas la visibilité simplement pour éviter une erreur sans approbation.
3. Utilisez `POST /boards/{id}/moderators` pour un ajout de modérateur autorisé ou le workflow de l’interface utilisateur administrative pour les groupes d’utilisateurs des forums privés. N’inventez pas un corps d’appartenance à un groupe pour cette API.

<a id="error-delete"></a>

### 400 : échec de la suppression. Vérifier les entrées.

**Informations renvoyées :** une cible déjà supprimée ou un état de suppression non valide peut produire un détail introuvable spécifique à l&#39;objet.

1. Développeur : lisez l&#39;objet ou sa liste parente prise en charge avant une autre tentative de suppression. Utilisez l&#39;ID renvoyé pour ce type de ressource exact.
2. Administrateur ou participant au contenu : vérifiez la cible dans Apprentissage par les réseaux sociaux et confirmez son état et sa propriété actuels.
3. Si l’action prévue est déjà terminée, rapprochez l’état de l’application au lieu de supprimer à plusieurs reprises. Si l’autorisation a échoué, utilisez le propriétaire de contenu autorisé ou le workflow du forum ; un auteur ne peut pas le remplacer.

<a id="error-include"></a>

### 400 : chemin d&#39;inclusion non valide

**Informations renvoyées :** titre de lecture natif : requête incorrecte. Vérifier l&#39;URL, les paramètres et les en-têtes ; `source.info` : chemin de modèle non valide ::`<path>`. Titres de recherche pour les utilisateurs du forum : le chemin du modèle n’existe pas ou le chemin du modèle est trop long. Les listes du forum `moderators` et `users` sont une exception : un `include` non valide sur ces deux opérations renvoie 200 avec un tableau `data` vide au lieu de cette erreur.

1. Développeur : revenez à la demande de nettoyage de l&#39;opération, puis ajoutez une relation répertoriée telle que createdBy, skills, parent ou model. Ne placez pas de données, de relations, d’attributs inclus ou d’ID dans un chemin d’accès include.
2. Pour une recherche d’utilisateur de forum, utilisez un chemin d’accès séparé par des points par demande et pas plus de sept segments. Ne combinez pas ses extensions avec des virgules.
3. Conservez la valeur 10 ou inférieure pour la [limite] de pages et conservez les mêmes filtres, le même tri et le même contexte de compte lors de la lecture des pages.
4. Administrateur ou participant au contenu : si une relation valide est résolue sans objet complet, vérifiez l’accès et l’objet sous-jacent dans l’interface utilisateur. Les autorisations ne permettent pas de valider un chemin non valide et il n’existe aucun correctif d’interface utilisateur Administrateur ou Auteur pour une inclusion mal orthographiée.

<a id="error-post-access"></a>

### 400 / 401 : Publication ou panneau parent non disponible

**Informations renvoyées :** Exemples : publication introuvable pour la ressource spécifiée, forum introuvable pour la ressource spécifiée et accès non autorisé.

1. Développeur : obtenez l’ID de publication de `GET /boards/{id}/posts` ou `GET /posts` dans le même contexte élève/compte. Conserver l&#39;ID du forum de `relationships.parent.data` plutôt que de diviser l&#39;ID de publication.
2. Administrateur ou participant au contenu : vérifiez le forum de publication et le forum parent dans Apprentissage par les réseaux sociaux. Vérifiez leur état actuel et le public du forum de l&#39;appelant ou son abonnement privé.
3. Utilisez une publication active pour les workflows de vote, de rapport, de création de commentaires et de PATCH de contenu. Une seule lecture post-détaillée peut renvoyer du contenu actif, brouillon ou retiré lorsqu’il est accessible, mais il ne s’agit pas de l’opération de listage après suppression.
4. Si le problème concerne l’accès ou la propriété du contenu, utilisez le workflow du participant autorisé. Un jeton de contexte d’auteur ou d’administrateur ne peut pas remplacer la propriété du contenu du contexte d’élève.

<a id="error-content-id"></a>

### 400 : ID d’écriture de contenu

**Informations renvoyées :** Titre de la création : demande incorrecte. Vérifiez l&#39;URL, les paramètres et les en-têtes, avec l&#39;ID, ne doivent pas être renseignés lors de la création de la ressource. Titres de mot de PATCH : valeur de champ manquante ou incorrecte, avec l’ID introuvable dans la payload de la demande ou une incompatibilité d’ID dans la payload de la demande.

1. Développeur : omettez `data.id` lors de la création d’une publication, d’un commentaire ou d’une réponse. Utilisez l’ID parent dans l’URI.
2. Pour PATCH, copiez le `data.id` renvoyé par la cible à la fois dans le chemin d&#39;accès et dans le corps, en conservant type=post, comment ou reply selon le cas.
3. Ne remplacez pas un ID parent, un autre type de ressource ou un ID d’un autre compte. Un parent de corps ne remplace pas le parent de tracé.
4. Aucune action de l’interface utilisateur Administrateur ou Auteur ne corrige une incompatibilité entre le chemin d’accès et l’ID du corps ; corrigez la demande d’intégration.

<a id="error-post-state"></a>

### 400 : Etat ou type de validation

**Informations renvoyées :** Titre : demande incorrecte. Vérifiez l’URL, les paramètres et les en-têtes. Les exemples de `source.info` : Allowed States sont::ACTIVE ou le détail allowed-postTypes.

1. Développeur : utilisez ACTIVE lorsque vous fournissez l’état pour une post-écriture. Utilisez la fonction POSTType DEFAULT, QUESTION ou POLL.
2. N&#39;utilisez pas PATCH state=DELETED comme demande de suppression ; utilisez `DELETE /posts/{id}`.
3. Pour un sondage, incluez la chaîne otherData JSON requise avec des options. Pour du texte ordinaire ou une question, utilisez le PostType prévu explicitement.
4. Administrateur ou participant au contenu : vérifiez les paramètres du forum et de curation pour les problèmes de publication. L’intégration doit toujours corriger les valeurs d’état/type non valides ; un rôle d’auteur ne peut pas remplacer une erreur de validation de corps.

<a id="error-poll-body"></a>

### 400 : corps des options de sondage

**Informations renvoyées :** otherData est requis lorsque le type de post est POLL

1. Développeur : fournissez otherData sous la forme d’une chaîne JSON contenant le tableau d’options de sondage, et non sous la forme d’un tableau JSON sans guillemets dans les attributs.
2. Utilisez l’exemple de création de sondage et conservez les identifiants d’options numériques dans cette représentation d’options. Après avoir créé la publication, lisez-la à nouveau et utilisez les options renvoyées pour le vote.
3. Le propriétaire du contenu vérifie la question et les options prévues dans l’interface utilisateur Apprentissage par les réseaux sociaux. Aucune modification de l’interface utilisateur Administrateur ou Auteur ne répare une payload JSON saisie de manière incorrecte.

<a id="error-poll-option"></a>

### 400 : l&#39;objet n&#39;existe pas

**Informations renvoyées :** option sélectionnée introuvable

1. Développeur : `GET /posts/{id}` et cochez la case posterType=POLL et les options codées dans `attributes.otherData`.
2. Utilisez l’ID d’une option renvoyée pour ce sondage exact dans la requête OptionId. N’utilisez pas d’ID de publication, d’ID de vote ou d’option d’un autre sondage.
3. Propriétaire du contenu ou participant au forum : vérifiez que le sondage prévu est présent et accessible dans Apprentissage par les réseaux sociaux. La même erreur peut se produire lorsque la cible n&#39;est pas un sondage utilisable, alors revérifiez la publication plutôt que de supposer que seule l&#39;option est incorrecte.
4. N&#39;essayez pas de voter par l&#39;intermédiaire d&#39;un PATCH myPoll body. Utilisez l’opération pollvote sans corps.

<a id="error-no-vote"></a>

### 400 : échec de la suppression. Vérifier les entrées.

**Informations renvoyées :** Exemples : la publication n&#39;est pas encore votée, le commentaire n&#39;est pas encore voté, la réponse n&#39;est pas encore votée.

1. Développeur : lisez la cible prévue avec le même jeton d’élève et rapprochez l’action de vote enregistrée par cet élève.
2. Envoyer action=UP ou action=DOWN explicitement pour le vote que vous avez l&#39;intention de supprimer. Ne copiez pas aveuglément un marqueur d’état de vote renvoyé dans la requête d’action.
3. Élève ou participant au contenu : vérifiez la cible sélectionnée et le sens du vote dans l’interface utilisateur Apprentissage par les réseaux sociaux. Le vote d’un autre utilisateur n’établit pas que cet élève peut supprimer un vote.
4. Si aucune suppression n’est nécessaire, mettez à jour l’état de l’application au lieu de réessayer le DELETE. Les privilèges de l’interface utilisateur Administrateur/Auteur ne remplacent pas l’action de vote de l’appelant.

<a id="error-profanity"></a>

### 403 : BAD_WORD_FOUND

**Informations renvoyées :** mot incorrect fourni dans la demande

1. Propriétaire du contenu : vérifiez le texte envoyé ou le texte enrichi et remplacez le libellé inacceptable. Gardez le contexte de discussion prévu.
2. Développeur : envoyez le corps du contenu corrigé avec l’ID et le type cibles corrects. N’essayez pas à nouveau de sélectionner le corps inchangé ou d’éviter la vérification avec un rôle différent.
3. Administrateur ou participant au contenu : vérifiez la politique de contenu d’apprentissage par les réseaux sociaux applicable dans le workflow de l’interface utilisateur. Un auteur ne peut pas ignorer ce rejet ni modifier le contenu d’une autre personne via un PATCH d’élève.

<a id="error-comment-access"></a>

### 400/401 : commentaire ou contexte parent non disponible

**Informations renvoyées :** exemples : le CommentId donné n&#39;est pas accessible à l&#39;utilisateur, le PostId donné n&#39;est pas accessible à l&#39;utilisateur, le commentId non valide et les détails parent-object introuvables.

1. Développeur : récupérez un ID de commentaire à partir de `GET /posts/{id}/comments` et conservez l&#39;ID de publication à partir de son lien parent. N’utilisez pas d’ID de réponse comme ID de commentaire.
2. Administrateur ou participant au contenu : vérifiez la publication, le commentaire et le forum parent dans Apprentissage par les réseaux sociaux. Vérifiez leur état actuel et l’accès au forum de l’élève prévu.
3. Utilisez un commentaire actif dans un contexte de publication/forum actif pour les actions de commentaire et la création de réponses. Pour le PATCH de contenu, utilisez le jeton d’élève du propriétaire du commentaire ; pour un changement de marqueur de réponse, utilisez le jeton d’élève du propriétaire du message de question.
4. Une erreur d’objet manquant/inaccessible n’est pas corrigée en basculant vers un jeton de contexte d’administration. Les auteurs ne peuvent pas remplacer la propriété du contenu d’un autre élève.

<a id="error-answer"></a>

### 400/401 : marqueur de réponse aux questions

**Informations renvoyées :** Titre : demande incorrecte. Vérifiez l&#39;URL, les paramètres et les en-têtes, avec Post n&#39;est pas de type QUESTION (400) ; Accès non autorisé (401) pour une propriété insuffisante.

1. Développeur : mettez en GET la publication parente et confirmez `attributes.postingType`=QUESTION. Obtenez l’ID de commentaire de la liste des commentaires de cette publication.
2. Propriétaire du post : utilisez le jeton d’élève pour le propriétaire réel du post-question, identifié par `relationships.createdBy.data` dans le post lu. Ne remplacez pas le propriétaire par un modérateur ou un administrateur de forum.
3. Envoyez un PATCH de commentaires avec `data.id` correspondant, type=comment, et la valeur booléenne estCorrectAnswer. Si l’appelant n’est pas le propriétaire du commentaire, envoyez uniquement le changement de marqueur de réponse prévu plutôt que les modifications de contenu.
4. Confirmez que le commentaire renvoyé est la bonne réponse et que la publication renvoyée est la bonne réponse. Un rôle d’interface utilisateur Auteur ne peut pas remplacer ces vérifications de propriété/type.

<a id="error-resource-data"></a>

### 400 : champ manquant

**Informations renvoyées :** champ de données vide dans la ressource

1. Développeur : lorsqu&#39;une création de commentaire/réponse inclut `attributes.resource`, fournissez une chaîne resource.data non vide et les champs de ressources tapées prévus. N’envoyez pas d’objet vide en pièce jointe.
2. Utilisez une valeur de ressource valide pour le compte de test et le workflow de chargement/contenu pris en charge. Conservez les URL fictives en dehors d’une écriture en direct.
3. Propriétaire du contenu ou participant au forum : vérifiez que la pièce jointe/le contenu prévu est disponible dans l’interface utilisateur Apprentissage par les réseaux sociaux.
4. L’intégration doit corriger la valeur de données manquantes. Une modification de l’interface utilisateur de l’administrateur ou de l’auteur ne corrige pas le corps JSON.

<a id="error-json-format"></a>

### 400 : format non valide fourni pour les attributs/le corps, veuillez vérifier votre payload d’entrée

**Informations renvoyées :** format JSON incorrect, corps illisible ou formatage de champ incorrect.

1. Développeur : commencez à partir de l’exemple JSON distinct de l’opération et vérifiez les guillemets, les virgules, les accolades et les types de champs.
2. Envoyez le type de média JSON documenté. Conservez les ID sous forme de chaînes, les booléens sous forme de booléens uniquement à l’endroit spécifié et isPinned sous forme de chaîne.
3. Vérifiez qu&#39;un PATCH `data.id` correspond au chemin d&#39;accès et que le type de ressource est correct.
4. Aucune opération de l’interface utilisateur Administrateur ou Auteur ne corrige un fichier JSON incorrect ; l’intégration est propriétaire de cette correction.

<a id="error-reply-access"></a>

### 400/401 : réponse ou contexte parent non disponible

**Informations renvoyées :** exemples : le CommentId donné n&#39;est pas accessible à l&#39;utilisateur, le commentId non valide et les détails parent-object introuvables dans un contexte de réponse.

1. Développeur : obtenir l&#39;ID de réponse de `GET /comments/{id}/replies`. Obtenez l&#39;ID de commentaire parent à partir du lien parent de la réponse ou de la liste des commentaires de la publication sélectionnée. N’utilisez pas d’ID de commentaire comme ID de réponse.
2. Administrateur ou participant au contenu : vérifiez la réponse, le commentaire parent, la publication et le forum dans Apprentissage par les réseaux sociaux. Confirmez l’accès de l’élève prévu et le contexte parent actuel.
3. Pour le PATCH de contenu de réponse, utilisez le jeton d’élève du propriétaire de la réponse. Pour la création, utilisez un commentaire parent actif dans un contexte de publication/forum disponible.
4. Un message d’erreur peut mentionner CommentId pour un chemin de réponse ; revérifiez le type de ressource exact et les ID parents. Les auteurs et les jetons de contexte d’administration ne remplacent pas la vérification du propriétaire de la réponse.

<a id="error-media"></a>

### 400 : types de médias non pris en charge

**Informations renvoyées :** le type de média de requête/réponse pris en charge ne correspond pas aux en-têtes de requête.

1. Développeur : send Accept : application/vnd.api+json;charset=UTF-8 pour ces opérations.
2. Pour une écriture de corps JSON, envoyez également Content-Type : application/vnd.api+json;charset=UTF-8 et un fichier JSON valide. N’ajoutez pas un corps non documenté à une action sans corps.
3. Confirmez la méthode et le point d’entrée /primeapi/v2 régional. Inspect affiche la réponse réelle au lieu de supposer que chaque problème de type média a un statut 406.
4. Aucun paramètre d’interface utilisateur Administrateur ou Auteur ne corrige une erreur d’en-tête de demande. Cette correction appartient à l’intégration.

<a id="workflows"></a>

## Workflows et FAQ

### Création d’un fil social de connexion

1. Obtenez le jeton de contexte d&#39;élève prévu et appelez `GET /user` pour confirmer l&#39;ID de l&#39;appelant.
2. Lisez le profil social de l’élève ou la liste de suivi lorsque l’application a besoin de ces affichages. Ces lectures ne sont pas une condition préalable obligatoire à chaque action du conseil.
3. Découvrez les tableaux actifs avec `GET /boards` en utilisant un état et un tri explicites. Vérifiez la visibilité et la publication du forum sélectionné avant de présenter les actions d&#39;écriture.
4. Lire `GET /boards/{id}/posts` avec sort=-dateCreated explicite et filter.state=ACTIVE. Utilisez les ID de publication renvoyés.
5. Lire `GET /posts/{id}/comments`, puis `GET /comments/{id}/replies` à l&#39;aide des ID de commentaire renvoyés. Utilisez la liaison parent pour conserver l&#39;intégralité du lien.
6. Créez du contenu avec le corps de POST minimal pour le niveau choisi. Lisez l’objet obtenu avec son ID renvoyé.
7. Faites de l’édition de contenu, du marquage des questions et réponses, du vote, de la sélection dans les sondages, des favoris et des rapports leurs opérations distinctes avec leurs propres subventions et propriétaires.

### Création et récupération d’une carte

1. Administrateur : confirmez l’apprentissage par les réseaux sociaux, les autorisations de création de forums, les paramètres d’audience et les compétences actives.
2. Développeur : obtenez l&#39;ID de l&#39;appelant de `GET /user` et les ID de définition de compétence de `GET /skills`. Utiliser le nom, la visibilité et une liaison de compétence valide non vide dans `POST /boards` ; omettre `data.id`.
3. En cas de réussite, conservez l’ID de tableau retourné et lisez-le pour vérifier les attributs et les compétences.
4. Après une erreur ou un dépassement de délai, vérifiez les tableaux récents créés par l’appelant avant de répéter le POST. Un forum peut exister sans l’association de compétences prévue.
5. Si le forum prévu existe, utilisez un PATCH autorisé avec l’ID, le nom, la visibilité et la liste des compétences correspondants. Lisez-le à nouveau et confirmez l’ensemble d’associations.
6. Ne modifiez pas l’audience et ne supprimez pas un forum partiellement créé sans le workflow approuvé de propriétaire/administrateur du forum.

### Maintien d’une audience privée

1. Sélectionnez un forum PRIVATE et confirmez que l’élève est autorisé à gérer l’abonnement prévu.
2. Obtenez des ID utilisateur individuels de `GET /users` ou `GET /users/{id}` ; ne passez pas les identifiants userGroup.
3. Envoyez le tableau de données à `POST /boards/{id}/users` et attendez-vous à un bodyless 204.
4. Avec `learner:read`, confirmez l’abonnement UTILISATEUR via `GET /boards/{id}/users`. Vérifiez la liste des modérateurs séparément.
5. Utilisez le workflow de l’interface utilisateur d’administration pour le partage de groupes d’utilisateurs privés. Un tableau de données d&#39;appartenance vide n&#39;est pas un test d&#39;existence ou d&#39;autorisation.

### Marquer et supprimer une réponse à une question

1. Lisez une publication QUESTION et conservez l’ID utilisateur post-propriétaire de la liaison createdBy.
2. Lisez les commentaires de ce post et sélectionnez l’ID du commentaire renvoyé.
3. Utilisez le contexte `learner:read` et `learner:write` du propriétaire du post-question pour un PATCH de commentaires avec isCorrectAnswer=true ou false.
4. Si le propriétaire de la publication n’est pas le propriétaire du commentaire, conservez la demande de modification du marqueur de réponses ; les autres champs de contenu ne sont pas des modifications dans ce contexte.
5. Lisez à nouveau le commentaire estCorrectAnswer et la publication estAnswered. Ne remplacez pas le statut de modérateur ou d’administrateur par celui de propriétaire de publication.

### Soumettre une sélection de sondage

1. Créez la publication POLL avec un tableau d&#39;options otherData à valeur de chaîne, ou lisez un sondage accessible existant.
2. `GET /posts/{id}` et utilisez une option renvoyée pour ce sondage.
3. Envoyer `POST /posts/{id}/pollvote?optionId=<actual-option-id>` sans corps et `learner:write`.
4. Avec `learner:read`, relisez myPoll.optionId si elle a été renvoyée. Les votes HAUT/BAS sont distincts des sélections de sondage ; le PATCH myPoll n’est pas l’opération de sélection.

### Résolution des problèmes d’affichage vide ou partiel

1. Administrateur d’intégration : confirmez l’autorisation de l’élève, les autorisations, la région du compte et l’ID de l’appelant réel.
2. Développeur : vérifiez le type de ressource exact et le point d’entrée de découverte d’ID ; ne mélangez pas les ID de forum, de publication, de commentaire et de réponse.
3. Administrateur ou participant au forum : cochez Activation de l’apprentissage par les réseaux sociaux, Portée/Public, État du forum et abonnement privé dans l’interface utilisateur.
4. Développeur : utilisez une catégorie explicite d’état, de tri et de flux. MyBoards/FavoriteBoards sont des vues de tableau actif ; omettre /posts board.category sélectionne la branche MyBoards.
5. Liaison Inspect et incluse séparément. Une relation manquante ou une expansion partielle ne prouve pas qu&#39;un objet a été supprimé.
6. Utilisez la procédure d’erreur ordonnée liée. Formats de demande corrects dans l’intégration ; n’essayez pas de corriger les erreurs de jeton ou JSON via un rôle d’interface utilisateur d’auteur.

### FAQ

**Un jeton d’administration peut-il appeler ces opérations d’apprentissage par les réseaux sociaux ?**
Non. Les 46 sont des opérations en contexte élève. Les subventions d’administrateur ne sont pas un sur-ensemble de subventions d’élève. Les pouvoirs administratifs de l’interface utilisateur et le contexte OAuth de l’application sont des commandes différentes.

**Les abonnés et les abonnés sont-ils interchangeables ?**
Non. /follow répertorie les personnes que l’utilisateur authentifié suit et est indépendant uniquement. /followers répertorie les personnes qui suivent l&#39;utilisateur du chemin. Utilisez ces instructions même si une brève description de référence est lue différemment.

**Puis-je utiliser un format de page de 100 sans inclure ?**
Non. Le nombre maximal de pages pour ces opérations est de 10, avec ou sans inclusion. Ne transférez pas les limites de pages d’une autre famille d’API.

**Chaque POST emporte-t-il un corps ?**
Non. Le suivi, les favoris du forum, les rapports du forum, les vues du forum, la sélection dans les sondages et les votes HAUT/BAS sont des actions de POST hors groupe. Les opérations de création de ressources, de rapport de contenu, d’appartenance et de PATCH ont des corps distincts affichés dans leurs sections.

**Chaque écriture réussie renvoie-t-elle un fichier JSON ?**
Non. La suppression et les ajouts d’abonnement/de modérateur peuvent renvoyer 204 sans corps. Les votes reviennent sans corps 200. Rapports de contenu et retour suivant 201 sans corps. La suppression des favoris utilise également 201. Vérifiez l’état spécifique à l’opération.

**Puis-je mettre en PATCH un forum sans son nom et sa visibilité ?**
Non. Envoyez un nom non vide, une visibilité reconnue et un ID de corps correspondant au chemin d’accès. L’omission d’une relation de compétence préserve les associations de compétences actuelles ; une liste valide fournie remplace l’ensemble.

**Pourquoi un PATCH de publication a-t-il supprimé son texte ?**
Le texte de la publication omis peut devenir une chaîne vide. Lisez la publication actuelle et envoyez le texte prévu ou le texte enrichi avant de modifier un autre attribut pris en charge.

**Puis-je supprimer un commentaire ou une réponse en définissant l’état dans le PATCH ?**
Non. Leurs mappages d’écriture de contenu n’appliquent pas l’état en tant que modification du cycle de vie. Utilisez le fonctionnement du DELETE documenté avec l’ID de ressource correct et le contexte autorisé.

**Pourquoi un utilisateur mentionné est-il inclus dans une réponse propre ?**
Les utilisateurs de la mention peuvent être ajoutés automatiquement. Traiter les inclusions comme des ressources associées et les faire correspondre par type et par id ; ne pas supposer qu&#39;une demande propre manque toujours de données incluses. La liaison Request userMentions seule n&#39;établit pas une mention/écriture de notification garantie.

**Une liste d’utilisateurs ou de modérateurs vide valide-t-elle le forum ?**
Non. Ces lectures de listes peuvent renvoyer une valeur vide de 200 lorsqu’aucune ligne d’appartenance correspondante n’est trouvée, y compris un tableau inexistant. Lisez et vérifiez le tableau séparément.

**Un résultat de profil social est-il un remplacement pour`GET /users?`**
Non. Un utilisateur peut ne pas avoir d’enregistrement de statistiques sociales et le chemin de classement des réseaux sociaux diffère du tableau des scores étendu de l’interface utilisateur. Utilisez les API utilisateur pour la découverte des utilisateurs et le profil social pour la vue de statistiques sociales appropriée.

**Puis-je stocker un curseur en tant que point de contrôle de synchronisation permanent ?**
Non. Utilisez-le uniquement en tant que suite pour le même contexte de demande. Il ne s&#39;agit pas d&#39;un point de contrôle durable ou d&#39;un flux unique.

**Pourquoi une erreur ne contient-elle pas le nom symbolique attendu ?**
Les erreurs gérées peuvent fournir un titre lisible par l&#39;homme et `source.info` ; le code et l&#39;errorId ne sont pas renvoyés de manière uniforme. Utilisez l’état HTTP et les champs disponibles. Les erreurs d’objet introuvable peuvent être au nombre de 400 et les échecs d’accès au nombre de 401 ; ne supposez pas que tous les cas d’objet manquant sont au nombre de 404.

**Qui résout un problème de jeton, de corps mal formé ou de propriété ?**
L’administrateur d’intégration gère les autorisations et les autorisations des applications, et le développeur corrige les en-têtes/JSON/ID. Le propriétaire réel du contenu effectue une modification de type propriétaire uniquement. Un rôle d’auteur ne répare pas un jeton ou ne remplace pas la propriété.

<a id="resources"></a>

## Ressources supplémentaires

- [Manuel du développeur](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Paramètres et modération de l’apprentissage par les réseaux sociaux de l’administrateur](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [Expérience d’apprentissage par les réseaux sociaux](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/social-learning-web-user)
- [Choisissez la référence API compte-région](#api-reference)
