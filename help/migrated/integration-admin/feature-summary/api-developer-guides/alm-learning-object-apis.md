---
title: API d’objets d’apprentissage Adobe Learning Manager - Guide du développeur
description: Connectez la découverte d’apprentissage, les inscriptions, les commentaires et l’apprentissage adaptatif à vos applications.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# API d’objets d’apprentissage Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

**Noms d&#39;erreur utilisés dans ce guide.** Si ce guide utilise un nom d&#39;erreur en majuscules, recherchez le `title` correspondant dans la réponse. Quelques erreurs n&#39;ont pas de texte en anglais et renvoient le nom en majuscules lui-même comme titre (par exemple `FORBIDDEN`).

| Nom utilisé dans ce guide | `title` dans la réponse |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (également renvoyé en tant que `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Intégrez la découverte de l’apprentissage, l’inscription et les actions des élèves dans vos applications. Les API d’objets d’apprentissage Adobe Learning Manager vous aident à présenter des cours, des parcours d’apprentissage, des certifications et des assistances à la tâche, à travailler avec leurs instances et à connecter les workflows d’élève et d’administrateur pris en charge.

Ce guide couvre 31 opérations de la famille d’API des objets d’apprentissage. Utilisez les tables de rôle pour choisir l’octroi OAuth requis, la référence d’identifiant pour obtenir des ID de compte réels et les exemples de demande pour créer chaque workflow.

**Avant de commencer :** enregistrez votre application et obtenez les autorisations requises. Utilisez un compte de test pour les modifications d’inscription, le changement d’instance, l’envoi de fichiers, les commentaires, les évaluations, les signets et l’actualisation de l’achèvement. Remplacez tous les exemples d’ID et d’URL avant d’envoyer une demande.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Auteur administrateur et configuration de l’intégration](#admin-author-and-integration-setup)
4. [Zones d’authentification et sécurité en écriture](#authentication-regions-and-write-safety)
5. [Demande la pagination des réponses et inclut](#requests-responses-pagination-and-includes)
6. [Identifiant les champs de ressources et les relations](#identifiers-resource-fields-and-relationships)
7. [Point de terminaison 1 : GET /learningObjects](#endpoint-1)
8. [Point de terminaison 2 : GET /learningObjects/{id}](#endpoint-2)
9. [Point de terminaison 3 : POST /learningObjects/query](#endpoint-3)
10. [Point de terminaison 4 : GET /learningObjects/isMemberOfVisibleCatalogues](#endpoint-4)
11. [Point de terminaison 5 : GET /learningObjects/{id}/relatedLO](#endpoint-5)
12. [Point de terminaison 6 : GET /learningObjects/{loId}/applicableCertification](#endpoint-6)
13. [Point de terminaison 7 : GET /learningObjects/{loId}/instances/{loInstanceId}](#endpoint-7)
14. [Point de terminaison 8 : GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions](#endpoint-8)
15. [Point de terminaison 9 : GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback](#endpoint-9)
16. [Point de terminaison 10 : POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [Point de terminaison 11 : GET /learningObjects/{loId}/instances/{loInstanceId}/summary](#endpoint-11)
18. [Point de terminaison 12 : GET /preview/learningObjects](#endpoint-12)
19. [Point de terminaison 13 : GET /preview/learningObjects/{id}](#endpoint-13)
20. [Point de terminaison 14 : GET/recommandations](#endpoint-14)
21. [Point de terminaison 15 : POST /learningObjects/{id}/signet](#endpoint-15)
22. [Point de terminaison 16 : DELETE /learningObjects/{id}/signet](#endpoint-16)
23. [Point de terminaison 17 : PATCH /learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [Point de terminaison 18 : GET /enrollments](#endpoint-18)
25. [Point de terminaison 19 : POST /enrollments](#endpoint-19)
26. [Point de terminaison 20 : PATCH /enrollments](#endpoint-20)
27. [Point de terminaison 21 : GET /enrollments/{id}](#endpoint-21)
28. [Point de terminaison 22 : PATCH /enrollments/{id}](#endpoint-22)
29. [Point de terminaison 23 : DELETE /enrollments/{id}](#endpoint-23)
30. [Point de terminaison 24 : POST /enrollments/{id}/l1Feedback](#endpoint-24)
31. [Point de terminaison 25 : PATCH /enrollments/{id}/rate](#endpoint-25)
32. [Point de terminaison 26 : GET /enrollments/{id}/waitlistPosition](#endpoint-26)
33. [Point de terminaison 27 : GET /users/{id}/enrollments](#endpoint-27)
34. [Point de terminaison 28 : POST /users/{id}/enrollments](#endpoint-28)
35. [Point de terminaison 29 : GET /users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [Point de terminaison 30 : PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [Point de terminaison 31 : DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [Inscription multiple](#multi-enrollment)
39. [Résolution des erreurs](#troubleshoot-errors)
40. [Notes d’utilisation importantes](#important-usage-notes)
41. [Création de workflows communs](#build-common-workflows)
42. [Préparation pour le lancement](#prepare-for-launch)
43. [FAQ](#faq)
44. [Ressources supplémentaires](#additional-resources)

## Portée et mappage des ressources

Utilisez ces API pour découvrir l&#39;apprentissage, inspecter le contenu et les instances, travailler avec les inscriptions et prendre en charge les actions des élèves décrites dans la référence du point de terminaison. Cette famille ne fournit pas d’interface générale de création ou de suppression d’objets d’apprentissage.

| Zone | Ce que font les opérations | Conserver séparément |
| --- | --- | --- |
| Découverte de l’apprentissage | Répertoriez et interrogez les objets d’apprentissage, récupérez les détails, résolvez les versions d’apprentissage et de certification applicables | La découverte n’est pas éligible à l’inscription ou à l’accès payant |
| Instances et sessions | Lire une instance, des conflits, un formulaire de retour d’informations et un résumé | Une instance n&#39;est pas une inscription |
| Personnalisation | Signets Recommendations et LO | Un signet n’est pas une inscription ou un signet de rubrique de lecteur |
| Inscriptions | Inscription automatique de l’élève et affectation/lecture/mise à jour/suppression d’administrateur prise en charge | Les chemins d’accès des élèves et des administrateurs sont des API différentes |
| Soumissions d’élèves | Lier les envois d’activité et la preuve de certification externe | Une URL soumise n&#39;est pas chargée en octets de fichier ou en approbation |
| Commentaires et évaluation | Soumettre un retour d’informations L1 configuré et une évaluation de 1 à 5 | L’évaluation est distincte du retour d’informations L1 et du score du quiz |
| Actualisation adaptative de l’achèvement | Actualiser les cours adaptatifs ou les programmes d’apprentissage terminés éligibles | Cela modifie l’achèvement/la progression ; il ne s’agit pas d’une actualisation du cache |

### Terminologie

- **Objet d&#39;apprentissage (LO) :** un cours, un programme d&#39;apprentissage, une certification ou une assistance à la tâche. Les parcours d’apprentissage conservent le nom d’API `learningProgram`. Le type de ressource JSON est `learningObject` ; le type spécifique est `attributes.loType`.
- **Instance :** une planification ou une configuration particulière d&#39;un objet d&#39;apprentissage, représentée par `learningObjectInstance`.
- **Inscription :** affectation d&#39;un élève à une instance, représentée par `learningObjectInstanceEnrollment`. Conservez chaque ID d’inscription renvoyé, y compris après un changement d’instance. Lorsqu&#39;un cours permet des inscriptions multiples, un élève peut organiser une **inscription principale** et des **inscriptions supplémentaires** dans d&#39;autres instances du même cours ; voir [Inscription multiple](#multi-enrollment).
- La ressource **Module/objet d&#39;apprentissage :** `learningObjectResource` décrit un module de cours. Sa relation `resources` renvoie vers des ressources de contenu ou de livraison représentées par `resource`. Les identifications ne sont pas interchangeables.
- **Niveau de ressource :** `learningObjectResourceGrade` décrit la progression ou les résultats de l&#39;élève pour un contexte de module/ressource. Ce n&#39;est pas la définition du module.
- **Badge configuré/badge acquis :** `badge` est une définition ; `userBadge` est une récompense. Un badge d’instance ne prouve pas que l’élève l’a mérité.
- **Rôle/portée :** l&#39;élève et l&#39;administrateur sont des contextes d&#39;API efficaces. `learner:read`, `learner:write`, `admin:read` et `admin:write` sont des octrois OAuth et pas seulement les rôles d’interface utilisateur de l’utilisateur.

### Choix du workflow approprié

1. Découvrez l’objet d’apprentissage à l’aide d’un jeton pour le compte et le rôle prévus.
2. Récupérez ses instances et la configuration pertinente avant de sélectionner une planification.
3. Pour les actions d’élève, utilisez le contexte autorisé de cet élève. Pour les actions d’administrateur prises en charge, utilisez le chemin d’accès administrateur distinct.
4. Après une modification, lisez à nouveau l’inscription ou l’objet d’apprentissage spécifique et confirmez le résultat souhaité. Une réponse positive n’est pas une promesse d’inscription, d’achèvement, d’approbation ou une nouvelle affectation, sauf si l’état renvoyé l’établit.

## Référence rapide et matrice des rôles

Tous les chemins sont relatifs à l’hôte régional du compte, suivis de `/primeapi/v2`. Les chemins, les noms de paramètres et les clés JSON sont sensibles à la casse. Non prise en charge signifie que l’opération n’est pas disponible dans la référence API de ce rôle ; un jeton d’administrateur ne remplace pas un jeton d’élève.

| # | Opération | Subvention de l’élève | Octroi d’administration | Objectif |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | Liste des objets d’apprentissage |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | Récupération d’un objet d’apprentissage |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | Non pris en charge | Interrogation des objets d’apprentissage |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | Non pris en charge | Vérifier l’appartenance au catalogue visible |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | Non pris en charge | Récupérer l’apprentissage associé |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | Non pris en charge | Résolution d’une certification applicable |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | Récupération d’une instance |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | Non pris en charge | Récupération des sessions en conflit |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | Non pris en charge | Récupérer le formulaire de retour d&#39;informations L1 |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | Non pris en charge | Actualiser la fin adaptative |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | Récupération d&#39;un résumé d&#39;instance |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | Non pris en charge | Récupération des métadonnées d’aperçu par lots |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | Récupération des métadonnées d’aperçu |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | Non pris en charge | Récupérer les recommandations de l’élève |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | Non pris en charge | Ajout d’un signet LO |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | Non pris en charge | Suppression d’un signet d’objet d’apprentissage |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | Non pris en charge | Lier une URL d&#39;envoi d&#39;activité |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | Non pris en charge | Répertorier les inscriptions des élèves |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | Non pris en charge | Inscrire l’élève actuel |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | Non pris en charge | Changer d’instance de cours ou mettre à jour un programme d’apprentissage flexible |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | Non pris en charge | Récupérer une inscription d&#39;élève |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | Non pris en charge | Soumettre une preuve de certification externe |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | Non pris en charge | Désinscrire l’élève actuel |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | Non pris en charge | Envoyer un retour d&#39;informations L1 |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | Non pris en charge | Soumettre une évaluation par étoiles |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | Non pris en charge | Récupération d’une position sur liste d’attente |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | Non pris en charge | `admin:read` | Lister les inscriptions pour un élève sélectionné par l&#39;administrateur |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | Non pris en charge | `admin:write` | Inscrire un élève en tant qu’administrateur |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | Non pris en charge | `admin:read` | Récupérer une inscription sélectionnée par un administrateur |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | Non pris en charge | `admin:write` | Mettre à jour la date de fin d&#39;accès au contenu du cours |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | Non pris en charge | `admin:write` | Désinscription d’un élève en tant qu’administrateur |

### Distinctions importantes concernant les autorisations

- Les deux opérations de signet modifient les données mais publient `learner:read`. Conservez-les pour les actions utilisateur délibérées même si l’octroi contient des opérations de lecture.
- `POST /learningObjects/query` est une requête en lecture seule sous `learner:read`, et non une création d&#39;objet d&#39;apprentissage.
- Les actions de l’élève `/enrollments` fonctionnent dans le contexte de l’élève connecté. Les opérations de l&#39;administrateur `/users/{id}/enrollments` sont des chemins distincts avec des autorisations et un comportement distincts.
- La création d&#39;une inscription supplémentaire dans une autre instance d&#39;un cours (`POST /enrollments` ou `POST /users/{id}/enrollments`) n&#39;est pas un changement d&#39;instance (`PATCH /enrollments`). Voir [Inscription multiple](#multi-enrollment).
- L&#39;actualisation de l&#39;achèvement est réservée aux élèves, nécessite `learner:write` et modifie l&#39;achèvement/la progression d&#39;une inscription adaptative éligible.
- Les modèles objet d&#39;apprentissage d&#39;administration n&#39;exposent pas la relation `enrollment` personnelle de l&#39;élève. L’accès en lecture administrative n’ajoute pas de champs ou d’actions réservés aux élèves.

Les taux sont répertoriés par point de terminaison. **tr/min** désigne les demandes par minute ; **tr/min** désigne les demandes par heure. Les valeurs répertoriées sont des étiquettes d’information de la référence de l’API, pas les limites appliquées (voir la note sur les limites sur demande en haut de ce guide). Un nombre publié manquant n’est pas une utilisation illimitée. Respecter les réponses de limitation et `Retry-After` lorsqu&#39;elles sont fournies.

## Auteur administrateur et configuration de l’intégration

### Administrateur d’intégration

1. Ouvrez **Applications** dans l&#39;application Administrateur d&#39;intégration et enregistrez l&#39;intégration.
2. Sélectionnez les autorisations de lecture/écriture d’élève ou d’administrateur les moins privilégiées requises par le point de terminaison. Conservez les informations d’identification d’administration sur un serveur principal approuvé.
3. Confirmez la zone géographique du compte et le contexte utilisateur autorisé. La sélection d’Admin dans la référence de l’API ne modifie pas les attributions d’un jeton existant.
4. Conservez les informations d’identification et personnelles des tests en dehors des demandes et des captures d’écran partagées.

### Dépendances d’auteur et d’administrateur

| Propriétaire | Zone ou configuration de l’interface utilisateur | Impact de l’API |
| --- | --- | --- |
| Auteur | Cours et autres contenus d’apprentissage ; Enregistrer, Publish, Republier | La découverte de l’élève n’est pas un aperçu de contenu de brouillon. La publication et le cycle de vie affectent l’accès |
| Administrateur | Catalogues : contenu, état activé, partage interne et groupes d’utilisateurs | Un ID d’objet d’apprentissage ou de catalogue connu n’accorde pas l’accès à l’élève |
| Administrateur | Utilisateurs et appartenance à un groupe d’utilisateurs | Détermine l’élève et le public cibles ; utilise le contexte de l’élève prévu |
| Auteur/Administrateur | Instances de cours ou de programme d&#39;apprentissage | Vérifiez l’état de l’instance, la date de début, les échéances d’inscription/d’achèvement/de désinscription, les limites de places et les sessions |
| Auteur/Administrateur | Type d’inscription | Les workflows d’auto-inscription, d’approbation et de nomination produisent des résultats différents |
| Auteur | Paramètres du cours : conditions préalables, commande et modules obligatoires | La détection ne renonce pas aux exigences d’achèvement ou de lancement |
| Auteur/Administrateur | Changement d’instance et paramètres d’inscription multiple | Le changement d&#39;instance est différent de l&#39;ajout d&#39;une autre inscription. Le paramètre de cours (`multienrollmentEnabled` sur les lectures objet d&#39;apprentissage de l&#39;élève) et le paramètre de compte décident si une inscription supplémentaire peut être créée. Voir [Inscription multiple](#multi-enrollment) |
| Administrateur | Élèves du cours et liste d’attente | Vérifier l&#39;affectation, l&#39;état d&#39;approbation/d&#39;attente, l&#39;instance sélectionnée et la capacité |
| Auteur | Module d’activité et configuration de session | L’envoi de fichier nécessite l’autorisation de module/session et d’envoi prévue |
| Administrateur | Certifications : émetteur externe et configuration de la date d’achèvement | La soumission de la preuve concerne les certifications externes et n’est pas une approbation |
| Administrateur | Formulaires de retour d’informations et retour d’informations de l’élève du cours/de l’instance ; ou Paramètres > Retour d’informations dans l’interface utilisateur existante | Utilisez le formulaire d’instance et les questions. Les paramètres par défaut du compte ne remplacent pas tous les paramètres d’instance existants |
| Administrateur | Paramètre d’évaluation par étoiles | La présentation de la note dépend de la configuration du compte ; la note est distincte du retour d’informations L1 |
| Auteur/Administrateur | Contenu adaptatif et audience de l’élève | Détermine les modules accessibles et l&#39;éligibilité pour l&#39;actualisation de l&#39;achèvement adaptative |
| Auteur/Administrateur | Compétences, balises, étiquettes de catalogue, traductions et critères de recommandation | Les filtres doivent utiliser des valeurs configurées réelles ; la demande d’un paramètre régional ne crée pas de traductions |

### Préparer un enregistrement de test

1. **Auteur :** publiez un cours de test avec un module connu et enregistrez sa configuration d&#39;instance prévue.
2. **Administrateur :** placez-le dans un catalogue activé partagé avec le groupe de l&#39;élève test ; confirmez l&#39;adhésion de l&#39;élève et la politique d&#39;inscription.
3. **Développeur :** découvrez les ID de cours et d&#39;instance à l&#39;aide des points d&#39;entrée de la section 6. Ne copiez pas les identifiants d’un autre compte.
4. **Administrateur :** inspectez **Cours > le cours sélectionné > Élèves** et l&#39;instance sélectionnée pendant le test des modifications d&#39;inscription.
5. Pour obtenir des commentaires, **l&#39;administrateur** confirme le formulaire attribué à cette instance spécifique et son état activé. Pour une soumission, **Auteur** confirme le type de module et les paramètres de début/soumission de session.
6. Utiliser un contenu adaptatif approuvé distinct pour les tests d&#39;achèvement-actualisation. Ne testez pas cette action sur un cours ordinaire terminé ou sur une transcription de production.

### Limites de l’interface utilisateur et de l’API

Au-delà de ces opérations, l’interface utilisateur peut offrir des fonctionnalités de création, d’inscription en masse, de présence, d’évaluation, de création de rapports, de nomination, d’administration des commentaires et d’aperçu du contenu. Ne transformez pas une fonctionnalité d’interface utilisateur en demande d’API non documentée. Les métadonnées constituent une ressource d’aperçu légère dans ce guide, et non le contenu de l’aperçu du lecteur.

## Zones d’authentification et sécurité en écriture

Utilisez un jeton de porteur OAuth valide émis pour la région de compte et l’octroi du point de terminaison. L’attribution OAuth d’une application, le rôle d’API effectif de l’appelant et les rôles d’interface utilisateur de la personne sont distincts. Accordez uniquement l’accès requis par votre workflow.

<a id="test-in-the-swagger-api-reference"></a>

### Test dans la référence API Swagger

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Utilisez la référence et l’hôte attribués à votre compte. Les liens ci-dessus sélectionnent une référence régionale ; ils ne déplacent pas un compte ni n’autorisent les demandes entre régions.

1. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** pour l&#39;opération. Sélectionnez **Autoriser** et autorisez le compte/l&#39;utilisateur correspondant. Le sélecteur modifie les points d’entrée affichés, et non les privilèges d’un jeton existant.
2. Développez **l&#39;objet d&#39;apprentissage**, ouvrez la méthode et le chemin d&#39;accès, puis entrez les ID et les valeurs de requête requis. Obtenez des ID via les points de terminaison de découverte à la section 6.
3. Pour une opération avec un corps JSON, collez uniquement son échantillon JSON distinct dans le champ corps après avoir remplacé les valeurs d’échantillon. Pour une requête uniquement ou sans corps, laissez le corps vide.
4. Sélectionnez **Tester !**. Cela envoie une vraie demande. Utiliser un compte de test et tester l’élève pour les modifications.
5. Inspect **URL de demande**, valeur **Curl** générée, état de la réponse et corps de la réponse. Confirmez l’hôte régional et la méthode/le chemin/la requête exacts.
6. Biffez les jetons d’accès, les URL signées, les données personnelles et les informations sensibles au compte avant de partager Demander l’URL, le curl, les captures d’écran ou les réponses. Une valeur de rouleau est une sortie de diagnostic et non un extrait de code requis par ce guide.

### En-têtes

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

L’exemple ci-dessus est une lecture. Pour un POST ou un PATCH JSON-body, définissez également `Content-Type: application/vnd.api+json;charset=UTF-8` comme indiqué dans l’exemple de point de terminaison. Les processus GET, DELETE, signet, actualisation de l’achèvement et création d’inscription d’administrateur n’ont pas besoin d’un corps JSON.

### Confidentialité et privilèges minimaux

- Utilisez les API des élèves inscrits et connectés. Ne partagez pas un jeton d’élève entre des visiteurs indépendants et ne traitez pas un guide du développeur comme un accès anonyme à l’API.
- Conservez les identifiants d’administrateur hors des offres groupées de navigateurs, des packs mobiles, des URL, des analyses et des journaux visibles par le client. Appliquez l’autorisation avant de transférer un utilisateur cible arbitraire ou un ID d’objet d’apprentissage sous un jeton d’administration.
- L’inscription, la progression, les notes, les commentaires, les envois, les badges et les dossiers d’utilisateur inclus peuvent être des informations personnelles. Retournez uniquement les données approuvées et réduisez le stockage et la journalisation.
- Traitez le contenu, le téléchargement, l’envoi, la vérification et le lancement des URL comme sensibles. Ne les publiez pas et ne les réutilisez pas en tant que liens anonymes permanents.
- `include` modifie l&#39;extension de la réponse. Il n&#39;accorde pas l&#39;accès ou le consentement pour partager les données utilisateur associées.

### Apporter des modifications délibérément

1. Lisez l’objet d’apprentissage, l’instance et l’inscription existante avant toute modification. Enregistrez la cible et l’action prévues dans votre application.
2. Utilisez uniquement les champs accessibles en écriture documentés pour ce point de terminaison. Ne renvoyez pas une réponse de GET entière en tant que PATCH.
3. Envoyez la modification une fois. Après une expiration de délai, lisez la cible avant de décider de la répéter ; ne réessayez pas aveuglément les modifications d&#39;inscription, de soumission, de retour d&#39;informations, d&#39;évaluation ou d&#39;achèvement.
4. Gérer les corps vides réussis sans essayer d’analyser le fichier JSON. Confirmez le changement d’état via la lecture de suivi prise en charge décrite pour le point d’entrée.
5. Après avoir changé d&#39;instance de cours, conservez l&#39;ID d&#39;inscription retourné et utilisez-le pour les actions ultérieures. Conservez l’ID précédent uniquement en tant que contexte historique.
6. Réservez l&#39;actualisation adaptative de l&#39;achèvement pour un workflow d&#39;élève intentionnel. Il peut supprimer l’état Terminé et mettre à jour la progression ; il ne s’agit pas d’un GET de rapport de progression.

## Demande la pagination des réponses et inclut

### Demander des formes

| Workflow | Demander une forme | Règle essentielle |
| --- | --- | --- |
| Requête LO en lecture seule | Touches et tableaux de filtres JSON plats | Aucun wrapper `data.attributes` ; les contrôles d&#39;URL incluent, curseur, taille de page et tri |
| Inscription au cours/à la certification/à l’assistance à la tâche de l’élève | `loId` et `loInstanceId` dans la requête ; **aucun corps** | Un corps JSON non nul n’est pas applicable. Pour un cours, `allowMultiEnrollment` est facultatif et prend par défaut la valeur `true` |
| Inscription/mise à jour du programme d’apprentissage flexible | Mappage plat `enroll` | Les ID de cours correspondent aux ID d&#39;instance de cours sélectionnés ; utilisez le workflow flexible du programme |
| Commutateur d’instance de cours | Mappage plat `enroll` sur `PATCH /enrollments?enrollmentId=...` | Une seule instance cible différente pour le même cours |
| Preuve de certification externe | JSON:API-style `data.id`, `type`, `attributes.url` | Utiliser `learningObjectInstanceEnrollment` ; il ne s&#39;agit pas d&#39;un PATCH de progression de cours |
| Soumission d’activité | ID/type de module JSON:API-style et `attributes.submissionUrl` | Utiliser `learningObjectResource`, et non un ID de contenu `resource` |
| Retour d&#39;informations L1 | JSON:API-style `feedback` avec `questions` et `score` attributs | Utiliser le formulaire d&#39;instance actuel et une inscription éligible terminée |
| Évaluation par étoiles | Entier plat `rating` | 1 à 5, et non une payload d’inscription ou de retour d’informations L1 complète |
| Création d’une inscription d’administrateur | Paramètres de requête ; **aucun corps** | Choisissez explicitement `allowMultiEnrollment` ; false par défaut |
| PATCH d’inscription administrateur | Inscription JSON:API-style avec `attributes.lastAccessDate` | Date de fin d’accès au contenu du cours uniquement |
| Signet, désinscription, actualisation de l’achèvement | **Aucun corps** | Utiliser la méthode/le chemin exact et la lecture de suivi |

### Formes de réponse

La plupart des lectures de ressources utilisent `data`, `attributes` et `relationships`. Une liste comporte `data[]` ; un détail comporte une ressource sous `data`. Les ressources étendues se trouvent dans le `included[]` de niveau supérieur, et non dans les objets complets imbriqués à l&#39;intérieur de la liaison. Par exemple, les illustrations sont raccourcies, les champs ne sont pas complets et les garanties d’État ne le sont pas.

| Opération | Interprétation de la réponse |
| --- | --- |
| LO/catalog-membership-check | ID de cours public de mappage d&#39;objet direct en booléen ; pas d&#39;enveloppe `data` |
| Position sur la liste d’attente | Texte de numéro brut ; `-1` ne suffit pas pour établir un résultat de liste d&#39;attente valide |
| Évaluation | Petit objet, éventuellement avec `awardedPoints` ; pas d&#39;inscription |
| Signets | HTTP 201 avec un corps vide |
| Envoi d’un retour d’informations L1 | HTTP 204 avec un corps vide |
| Soumission d’activité et actualisation de l’achèvement | HTTP 200 avec un corps vide |
| Désinscription | Corps vide réussi ; aucune ressource JSON n’est requise |

### Pagination et tri

| Opération | Pagination | Continuer correctement |
| --- | --- | --- |
| GET /learningObjects | Curseur | Omettre d&#39;abord `page[cursor]` ; conserver le rôle, les filtres, trier et inclure lors de la poursuite |
| POST /learningObjects/query | Curseur | Répétez l’opération en POST avec le même corps de filtre et les mêmes contrôles, en ajoutant le curseur renvoyé. Le lien suivant seul ne porte pas le corps |
| Listes d’inscription des élèves/administrateurs | Curseur | Utiliser la suite renvoyée avec le même utilisateur cible et `filter.loTypes` |
| GET /recommandations | Curseur | Conserver les types `filter.recType`, LO et `strip` inchangés |
| GET conflictingSessions | Décalage | Commencez à `page[offset]=0`, utilisez `page[limit]=10` et suivez le lien suivant, le cas échéant |
| GET relatedLO | Top-N `limit` | Valeur par défaut : 5 ; les modes recommandations/programmes associés limitent les résultats à 10 ; il ne s’agit pas d’une pagination de curseur |
| Opérations d’aperçu, d’appartenance et de détail | Aucune | N’ajoutez pas de schéma de pagination à partir d’un autre point de terminaison |

Lancer une nouvelle analyse pour une nouvelle exécution de synchronisation. **Un curseur n&#39;est pas un point de contrôle de synchronisation durable, un instantané stable, un flux de données à accès unique ou un flux de suppression.** Ne modifiez pas/ne décodez pas les curseurs et ne les reprenez pas après avoir modifié le contexte de la demande. Vérifiez la continuation et les diagnostics renvoyés, dédupliquez-les par type de ressource et ID, et arrêtez les boucles de curseur répétées.

`GET /learningObjects` est défini par défaut sur `filter.loTypes=course` et `sort=name`. L&#39;échéance de l&#39;élève ou le tri par date d&#39;inscription nécessite un sous-ensemble explicite `filter.learnerState=enrolled,started,completed`. L&#39;ensemble implicite inclut également `notenrolled`. L&#39;administrateur `dueDate` n&#39;est pas un ordre utilisable même s&#39;il apparaît dans la liste des valeurs autorisées. Suivez les règles de point de terminaison plutôt que d’ajouter un signe moins à chaque jeton de tri.

### Limites

| Entrée | Règle |
| --- | --- |
| Format de page de début normal | 10 |
| Listes d’objet d’apprentissage/d’inscription/de recommandation annotées sans inclure | Jusqu’à 100 ; utilisez 10 pour les exemples portables |
| Les mêmes listes avec des inclusions non vides | Maximum 10 |
| conflictingSessions | Format de page maximal 10, avec ou sans inclusion ; le décalage ne doit pas être négatif |
| Lot standard d&#39;ID explicites | Maximum de 10 valeurs soumises ; les doublons n’augmentent pas le plafond |
| Prévisualiser le lot | Maximum de 100 identifiants d’objet d’apprentissage soumis |
| Lot d&#39;appartenances au catalogue visible | 10 ID de cours maximum soumis |
| Chaque tracé d’inclusion en pointillé | Au maximum 7 segments |
| triLangue dans la recherche d’objet d’apprentissage de l’élève | Au maximum 4 valeurs |
| Expressions avancées de balises/libellés | Au maximum 10 lignes ET et 20 alternatives OU par ligne |

Une page sans inclusion plus grande ne lève pas de limite `ids`. L’ajout de l’option inclure à une demande de 100 enregistrements peut rendre la demande non valide. Réduisez d’abord la page à 10. Utilisez des formats de page positifs. Les lectures ID explicites sélectionnent une recherche directe plutôt qu’une intersection arbitraire avec chaque filtre de recherche.

<a id="use-include-to-retrieve-related-information"></a>

### Inclure le support par opération et rôle

L’option Inclure n’est utilisée que lorsqu’elle est publiée. Une réponse contenant des relations n&#39;inclut pas la prise en charge d&#39;une écriture. Non publié signifie ne pas s&#39;appuyer sur ce paramètre ; il n&#39;affirme pas que chaque paramètre non pris en charge est rejeté de la même manière.

| # | Opération | Gestion | Administrateur | Première Et Plus Profonde Extension | Liaison Avec Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | Pris en charge | Pris en charge | `instances` puis `instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | Pris en charge | Pris en charge | `instances` puis `instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | Pris en charge | Rôle non pris en charge | `instances` puis `instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 5 | `GET /learningObjects/{id}/relatedLOs` | Pris en charge | Rôle non pris en charge | `instances` puis `instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | Pris en charge | Rôle non pris en charge | `instances` puis `subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | Pris en charge | Pris en charge | `loResources` puis `loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | Pris en charge | Rôle non pris en charge | `learningObjectResource` puis `learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | Non publié | Non publié | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 12 | `GET /preview/learningObjects` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 13 | `GET /preview/learningObjects/{id}` | Non publié | Non publié | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 14 | `GET /recommendations` | Pris en charge | Rôle non pris en charge | `learningObject` puis `learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 16 | `DELETE /learningObjects/{id}/bookmark` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 18 | `GET /enrollments` | Pris en charge | Rôle non pris en charge | `learningObject` puis `loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 20 | `PATCH /enrollments` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 21 | `GET /enrollments/{id}` | Pris en charge | Rôle non pris en charge | `loInstance` puis `loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 23 | `DELETE /enrollments/{id}` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 24 | `POST /enrollments/{id}/l1Feedback` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 25 | `PATCH /enrollments/{id}/rate` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 26 | `GET /enrollments/{id}/waitlistPosition` | Non publié | Rôle non pris en charge | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 27 | `GET /users/{id}/enrollments` | Rôle non pris en charge | Pris en charge | `learningObject` puis `loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | Rôle non pris en charge | Non publié | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | Rôle non pris en charge | Pris en charge | `loInstance` puis `loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Rôle non pris en charge | Non publié | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Rôle non pris en charge | Non publié | Pas d&#39;inclusion dans cette opération ; utilisez sa lecture de suivi documentée. | Lire la réponse principale ou le corps vide réussi comme spécifié. |

Les chemins de liste/module de requête LO contenant `loResources` sont limités. Utilisez LO **detail** ou le détail de l&#39;instance pour l&#39;extension du module/contenu, comme indiqué ci-dessous. Les réponses objet d&#39;apprentissage/instance de l&#39;administrateur n&#39;obtiennent pas la relation `enrollment` de l&#39;élève simplement en la demandant.

### Lire la liaison JSON avec précision

| Question | Emplacement JSON |
| --- | --- |
| Type et ID principaux | `data.type` et `data.id` ; utilisez chaque `data[index]` pour une liste |
| Champs scalaires/localisés | `data.attributes` ou la ressource incluse correspondante `attributes` |
| Une relation | `data.relationships.<name>.data` en tant qu&#39;objet `{type,id}` ou null |
| Relation trop-multiple | `data.relationships.<name>.data[]` ; objets associés incomplets |
| Objet développé | Correspondance de `included[]` de niveau supérieur avec **type et id** |
| Contenu du module | Instance `relationships.loResources.data[]`, puis module `relationships.resources.data[]` |
| Résultat du module Élève | Inscription `relationships.loResourceGrades.data[]`, puis note `relationships.loResource.data` |
| Ressource de revenu du badge gagné | `userBadge.relationships.model.data` et `attributes.modelType` |

### Commencer par un appel détaillé et clair

Cette demande d’élève n’inclut pas et nécessite `learner:read`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lire `data.id` et `data.attributes.localizedMetadata[].name`. L&#39;exemple abrégé omet la liaison. Cette omission n&#39;est pas la preuve qu&#39;il n&#39;existe aucune instance ou compétence. Inspect utilise le même modèle de rôle et demande la relation prise en charge souhaitée.

### Ajouter une relation

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Lire `data.relationships.instances.data[0]` : sa paire est `(learningObjectInstance, course:77341_88001)`. Recherchez cette paire n&#39;importe où dans `included`. Ne comptez pas sur `included[0]` et ne recherchez pas d&#39;instance dans `data.attributes`. La liaison de compétence supplémentaire dans cet exemple raccourci n’est pas un enregistrement de compétence inclus.

### Développer le contenu et les compétences des modules

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. Faire correspondre la liaison `instances` de l&#39;objet d&#39;apprentissage à `learningObjectInstance` inclus.
2. De cette instance, résolvez `relationships.loResources.data[]` en `learningObjectResource`. Il s&#39;agit de l&#39;ID de module à utiliser pour l&#39;envoi d&#39;activités.
3. À partir du module, résolvez `relationships.resources.data[]` en `resource`. Lisez le nom, les paramètres régionaux et les champs de contenu/livraison applicables de cette ressource.
4. Séparément, résolvez la liaison `skills` de l’objet d’apprentissage en `learningObjectSkill`, puis en `skillLevel`, puis en `skill`. Lire la compétence correspondante `attributes.name`.
5. Maintenez les baies principale et incluse séparées. Même une réponse profonde a une collection plate de niveau supérieur incluse.

L&#39;appel des détails de l&#39;administrateur peut utiliser ces chemins de contenu/compétence avec `admin:read`. Ses champs publiés diffèrent du contexte de l&#39;élève ; ils ne fournissent pas la relation d&#39;inscription réservée à l&#39;élève ni chaque champ de tentative d&#39;élève.

### Développer la progression de l’inscription

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Commencez par un appel propre, inspectez `data.relationships.loResourceGrades.data[]`, puis résolvez chaque note de `(learningObjectResourceGrade,id)`. Lisez ses champs `attributes.progressPercent`, `completed`, `hasPassed` et score le cas échéant. Suivez sa relation `loResource` pour identifier le module. Ne déduisez jamais l&#39;achèvement à partir du badge configuré d&#39;une instance, d&#39;un nom de module ou d&#39;un seul abonnement.

### Manipuler les modèles de badges polymorphes

Une inscription peut être liée à `learnerBadge`. Pour inspecter la ressource de rémunération d&#39;une prime, commencez par demander `include=learnerBadge`, puis `include=learnerBadge.model`.

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Faites correspondre d&#39;abord la liaison de badge, puis son `relationships.model.data`. Un modèle `learningObject` peut suivre des relations LO telles que `instances` ou `skills`. Un modèle `skillLevel` suit `skill` ou `badge` à la place. `modelType` est une indication d&#39;attribut, et non un segment include, ni un substitut du type exact de la liaison. N’appliquez pas une branche de niveau de compétence à chaque badge gagné.

### Liaison manquante et chemins non valides

- Aucune clé `included` sur un appel propre n&#39;est normale. Une liaison manquante ne prouve pas en soi que l&#39;objet associé n&#39;existe pas.
- Si la liaison existe mais que l’objet associé n’est pas disponible, conservez-le non résolu au lieu d’inventer des attributs.
- Utiliser des noms de relation, et non des conteneurs JSON : `instances.loResources` est un chemin d&#39;accès ; `data.relationships.instances` et `included.instances` ne le sont pas.
- `localizedMetadata`, `catalogs`, `questions` et les champs scalaires ordinaires sont des attributs et non des relations à ajouter.
- Un chemin valide ne remplace pas les autorisations du compte, le cycle de vie, la visibilité du module adaptatif ou la configuration manquante. Une collection associée n’est pas la promesse d’une exportation complète illimitée.
- Modifiez les chemins d’accès d’inclusion sur une nouvelle demande de première page, puis conservez-les inchangés pour continuer. Conservez le corps correct lors de la pagination d’une requête de POST.
- Suivez les étapes appropriées pour `MODEL_PATH_DOESNT_EXIST`, `TOO_LONG_MODEL_PATH`, `BAD_REQUEST` et `PAGE_LIMIT_OVER_MAX` dans la section 39.

## Identifiant les champs de ressources et les relations

### Obtenir des ID avant d’appeler un autre point de terminaison

Tous les exemples d’identifiants sont fictifs. Utilisez les ID renvoyés dans le compte dont le jeton effectue la demande. Traitez-les comme des chaînes, conservez-les exactement et codez les valeurs de chemin/requête. Ne divisez pas, ne concaténez pas et ne modifiez pas un préfixe pour fabriquer l’ID d’une autre ressource.

| Identifiant Ou Entrée | Point de terminaison de découverte | Comment L’Utiliser |
| --- | --- | --- |
| ID LO public | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | Lire les données [].id ; sélectionner les attributs prévus.loType. Les ID parent/enfant peuvent également provenir de sous-objets d’apprentissage ou de la liaison des objets d’apprentissage prérequis. |
| ID de certification racine | `Learner GET /learningObjects/{certificationId}` | Lisez data.attributes.rootCertificationId et transmettez l’ID public exact à applicableCertification. Ne déduisez pas la racine du numéro de la dernière version. |
| ID d’instance | `GET /learningObjects/{id}?include=instances` | Résolvez data.relations.instances.data[] par rapport au type learningObjectInstance inclus. Vérifiez le calendrier et l’état prévus. |
| ID d’inscription | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | Lire les données[].id. Définissez filter.loTypes délibérément ; la valeur par défaut est course. Une relation d’inscription principale d’objet d’apprentissage n’est pas toutes les inscriptions multiples. Pour les inscriptions supplémentaires d&#39;un élève, envoyez `includeMultiInstanceEnrollments=true` dans la liste des élèves ou conservez l&#39;ID renvoyé lors de la création de l&#39;inscription. |
| ID utilisateur cible | `GET /user for self; authorized Admin GET /users for another learner` | Utilisez les ID utilisateur renvoyés, et non les e-mails ou les noms d’affichage. Un chemin sélectionné par l’administrateur ne modifie pas le propriétaire du jeton. |
| ID de module/ressource LO | `LO detail with include=instances.loResources` | Suivez la liaison loResources de l&#39;instance sélectionnée ; utilisez l&#39;ID learningObjectResource, et non l&#39;ID de ressource. |
| ID de ressource de contenu | `LO detail with include=instances.loResources.resources` | Résolvez la relation entre les ressources du module et la ressource. Une ressource localisée ou de diffusion est différente de son module. |
| ID de niveau ressource | `Learner GET /enrollments/{id}?include=loResourceGrades` | Lire la liaison learningObjectResourceGrade. Suivez loResource pour identifier son module plutôt que de fractionner l&#39;ID de niveau. |
| ID de badge configuré | `LO detail with include=instances.badge; or skills.skillLevel.badge` | Résoudre le badge de type. C&#39;est une définition, pas une récompense méritée. |
| ID du badge gagné | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | Résolvez le type userBadge. Sa relation de modèle peut cibler learningObject ou skillLevel. |
| Compétences et ID de niveau de compétence | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | Utilisez des ID de compétence pour les API de compétence. Pour filter.skillName, utilisez le nom ; pour filter.skill.level, utilisez la valeur de niveau configurée, pas un ID composé de niveau de compétence. |
| ID du catalogue | `GET /catalogs in the matching authorized role` | Utiliser les ID de catalogue renvoyés dans filter.catalogIds ; la liste d&#39;un ID n&#39;ajoute pas le partage de catalogue. |
| Identifiant de l’auteur interne/externe | `Learner LO detail authorDetails and the authors relationship` | Utilisez authorId avec son authorType pour un filtre d&#39;auteur de requête. Un identifiant d’auteur externe n’est pas automatiquement un ID utilisateur. |
| ID du groupe d&#39;annonces | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | Utilisez un groupe disponible pour l’élève pour le filtrage d’annonce, et non un groupe d’administrateurs arbitraire. |
| Identifiant de la valeur du libellé de catalogue | `Learner GET /data/filters?type=catalogLabel` | Utilisez les identifiants de valeur d&#39;étiquette renvoyés dans les filtres d&#39;étiquette avancés ; l&#39;étiquette n&#39;est pas un ID de catalogue. |
| Valeur du filtre d’emplacement structuré | `Learner GET /data/filters?type=structuredLocations` | Utilisez la valeur de hiérarchie de pays, d’état ou de pays renvoyée ; il ne s’agit pas d’un nom de salle de classe ou d’un numéro de fantaisie. |
| Ville, balise et valeur du filtre de nom de compétence | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | Utilisez des chaînes configurées avec exactitude. Ces filtres utilisent des noms et non des ID d’objet. |
| Critères de recommandation | `Learner GET /recommendationProducts and GET /recommendationRoles` | Utilisez des noms/niveaux de critères configurés pour les objets de requête. |
| ID de la question de retour d’informations | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | Lisez data.attributes.questions[].questionId et les paramètres de type correspondant, obligatoire et de plage/texte. |
| ID de salle | `LO detail with include=instances.loResources.resources.room` | Lisez la liaison de salle de ressources là où elle est renvoyée ; ne construisez pas de point de terminaison de salle en pluralisant le type de ressource. |

### Types d’objet d’apprentissage public

| attributes.loType | Terme du produit | Exemple d’ID LO |
| --- | --- | --- |
| cours | Cours | `course:77341` |
| learningProgram | Programme d’apprentissage/parcours d’apprentissage | `learningProgram:9102` |
| certification | Certification | `certification:2201` |
| de l’assistance à la tâche | Assistance à la tâche | `jobAid:8801` |

Chaque ligne ci-dessus utilise le type de ressource JSON `learningObject`. Une instance, une inscription, une ressource objet d’apprentissage et une ressource de contenu conservent leurs propres ID et types renvoyés. Les exemples ci-dessous n’établissent pas de format de génération d’ID.

### Lire les champs en contexte

- Un attribut de réponse n’est pas un champ de requête accessible en écriture. Utilisez l’échantillon de corps et les règles d’écriture distincts du point de terminaison.
- `duration` et `creditDuration` sont des champs distincts ; les unités de durée de crédit suivent la terminologie configurée du compte. Ne modifiez pas l&#39;étiquette de chaque durée car une session en direct s&#39;est écoulée.
- `enrollment` sur un objet d&#39;apprentissage est un contexte d&#39;élève, pas une liste d&#39;administrateurs. Utilisez les points de terminaison d’inscription pour l’élève et l’instance prévus.
- `products` et `roles` sont des attributs de recommandation plus anciens ; utilisez les relations `recommendationProducts` et `recommendationRoles` pour les nouvelles extensions.
- Une relation omise, vide ou nulle nécessite une gestion différente d&#39;une liaison dont l&#39;objet inclus n&#39;est pas disponible. Suivez la procédure pas à pas décrite à la section 5.
- Les URL de lancement/téléchargement/vérification peuvent comporter une autorisation ou expirer. Ne les publiez pas et n’estimez pas qu’ils restent valides de manière permanente.

### Référence du champ de réponse

### `learningObject`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

**Lecture des balises et des préfixes dans la colonne Signification.** `[enforced]` marque un champ que l&#39;API laisse en dehors de la réponse, sauf si vous le demandez avec le paramètre de requête `enforcedFields`, par exemple `enforcedFields[learningObject]=catalogLabels` (une liste de noms de champs séparés par des virgules pour un type de ressource). Si un champ balisé est renvoyé sans être demandé, traitez-le comme facultatif. `[DEPRECATED]` marque un champ conservé pour la compatibilité ; utilisez le remplacement nommé dans les notes. Un `name::` de début nomme le type de ressource ou d&#39;objet d&#39;une valeur associée ou imbriquée ; par exemple, `user::` désigne une ressource `user`.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `adaptiveConfigs` | Tableau d’objets | Administrateur | [appliqué] adaptiveConfig : liste plate de règles adaptatives par (module, groupe d&#39;utilisateurs) pour le cours. Chaque entrée lie un loResource à un groupe d&#39;utilisateurs avec un indicateur obligatoire. Administrateur uniquement. |
| `analysisLaunchUrl` | chaîne | Gestion | Assistance à la tâche uniquement, et uniquement lorsque loSubType a la valeur AI_COACH : URL de redémarrage LTI permettant d&#39;afficher une analyse AI Coach générée précédemment, ou chaîne vide si aucune n&#39;existe encore |
| `authorDetails` | Tableau d’objets | Gestion | auteur : détails des auteurs de l’objet d’apprentissage |
| `authorNames` | Tableau de chaînes | Élève/Administrateur | Noms des auteurs de l’objet d’apprentissage. Inclut également les auteurs hérités |
| `bannerUrl` | chaîne | Élève/Administrateur | URL de bannière pour l’objet d’apprentissage |
| `catalogLabels` | Tableau d’objets | Élève/Administrateur | [applied] catalogLabel :: Étiquettes de catalogue associées à l&#39;objet d&#39;apprentissage donné |
| `catalogs` | Tableau de chaînes | Élève/Administrateur | Attribut d’appartenance au catalogue. Il ne s’agit pas d’une relation nommée catalogues ni d’un chemin d’inclusion. |
| `completionDateSameAsApprovalDate` | booléen | Élève/Administrateur | Date d’achèvement de l’objet d’apprentissage |
| `creditDuration` | BigDecimal | Gestion | Durée de crédit de l’objet d’apprentissage. Valeur numérique brute dont l&#39;unité est définie par la nomenclature de compte. |
| `dateCreated` | chaîne | Élève/Administrateur | Date de création de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `datePublished` | chaîne | Élève/Administrateur | Date de publication de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateUpdated` | chaîne | Élève/Administrateur | Date de modification de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `downloadable` | booléen | Élève/Administrateur | Indique si l’objet d’apprentissage est téléchargeable. |
| `duration` | entier | Gestion | Durée de l’objet d’apprentissage en secondes. Actuellement, ce champ représente la durée totale de tous les modules en auto-apprentissage du cours. |
| `effectiveModifiedDate` | chaîne | Élève/Administrateur | Date de la dernière modification de l’objet d’apprentissage. |
| `effectivenessData` | chaîne | Élève/Administrateur | Données d&#39;efficacité [appliquées] de l&#39;objet d&#39;apprentissage |
| `effectivenessIndex` | entier | Élève/Administrateur | Index d’efficacité d’un objet d’apprentissage |
| `enrollmentType` | chaîne | Élève/Administrateur | Type d’inscription d’un objet d’apprentissage. Auto-inscription, Nomination du responsable, Approbation du responsable et Inscription automatique |
| `extensionOverrides` | Tableau d’objets | Élève/Administrateur | [applied] nativeExtension : remplacements d&#39;extension dans LO |
| `externalSkillNames` | Tableau de chaînes | Élève/Administrateur | Noms de compétences externes associés à un objet d’apprentissage |
| `gracePeriod` | entier | Élève/Administrateur | Délai de grâce d&#39;une certification |
| `gradebookAllModules` | booléen | Élève/Administrateur | Indique si l&#39;annuaire de notes s&#39;applique à tous les modules du cours |
| `gradebookEnabled` | booléen | Élève/Administrateur | Indique si l&#39;annuaire de notes est activé pour le cours |
| `gradebookPassingScore` | entier | Élève/Administrateur | Score de réussite configuré pour le cahier de notes du cours |
| `gradebookVisibleLearner` | booléen | Élève/Administrateur | Indique si l’annuaire de notes est visible par les élèves pour le cours |
| `hasOptionalLoResources` | booléen | Élève/Administrateur | Indique si loResource de l&#39;objet d&#39;apprentissage donné comporte des modules facultatifs |
| `hasPreview` | booléen | Élève/Administrateur | Indique si l&#39;objet d&#39;apprentissage contient un module d&#39;aperçu |
| `imageUrl` | chaîne | Élève/Administrateur | URL miniature de l’objet d’apprentissage |
| `instanceSwitchEnabled` | booléen | Élève (cours uniquement) | Indique si le cours permet à l’élève de passer à une autre instance. La référence API répertorie le champ pour les deux rôles, mais les réponses de l’administrateur ne l’incluent pas |
| `isAdaptive` | booléen | Élève/Administrateur | Indique si l’objet d’apprentissage est adaptatif |
| `isAlternateComplete` | booléen | Gestion | Si l’objet d’apprentissage a été remplacé par un autre objet d’apprentissage |
| `isBookmarked` | booléen | Élève/Administrateur | Indique si l’objet d’apprentissage est marqué d’un signet. |
| `isEnhancedLP` | booléen | Élève/Administrateur | Si le plan d’apprentissage est un objet d’apprentissage amélioré |
| `isExternal` | booléen | Élève/Administrateur | Indique si l’objet d’apprentissage est interne ou externe |
| `isMqaEnabled` | booléen | Élève/Administrateur | Si plusieurs tentatives de quiz sont activées |
| `isPrerequisiteEnforced` | booléen | Élève/Administrateur | Si l’ordre des objets d’apprentissage requis est appliqué dans un objet d’apprentissage ou non ? |
| `isSubLoOrderEnforced` | booléen | Élève/Administrateur | Si l’ordre des objets d’apprentissage secondaires est appliqué dans un objet d’apprentissage ou non ? |
| `loFormat` | chaîne | Élève/Administrateur | Type de livraison de l’objet d’apprentissage, par exemple ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | entier | Élève/Administrateur | Nombre minimum de loResources à utiliser pour terminer le cours |
| `loSubType` | chaîne | Élève/Administrateur | Type de l’objet d’apprentissage tel que ONLINE, F2F, BLENDED, VC ou ACTIVITY based |
| `loType` | chaîne | Élève/Administrateur | Type de l’objet d’apprentissage tel que cours, programme d’apprentissage, certification, assistance à la tâche |
| `localizedMetadata` | Tableau d’objets | Élève/Administrateur | Objets de métadonnées localisés. Lisez les paramètres régionaux souhaités ainsi que leur nom/description ; ne supposez pas que l&#39;index de tableau zéro soit la langue souhaitée. |
| `moduleResetEnabled` | booléen | Élève/Administrateur | Activer la réinitialisation de la progression du module pour ce compte |
| `modulesMandatory` | booléen | Élève/Administrateur | modules obligatoires pour une certification |
| `multienrollmentEnabled` | booléen | Élève (cours uniquement) | Indique si le cours autorise plusieurs instances d’inscription pour l’élève. La référence API répertorie le champ pour les deux rôles, mais les réponses de l’administrateur ne l’incluent pas |
| `prequisiteConstraints` | Tableau d’objets | Élève/Administrateur | Contraintes préalables requises. Les contraintes préalables d’orthographe sont la clé JSON publique. |
| `price` | Nombre | Élève/Administrateur | Prix des objets d’apprentissage |
| `products` | Tableau d’objets | Élève/Administrateur | [OBSOLÈTE] [mise en application] recommendationProduct : produits de recommandation pour l’objet d’apprentissage |
| `rating` | objet | Élève/Administrateur | évaluation : évaluation d’un objet d’apprentissage |
| `recurVersion` | entier | Élève/Administrateur | Version récurrente d’une certification |
| `recurred` | booléen | Élève/Administrateur | Si une certification a été récurrente |
| `recurringMonths` | entier | Élève/Administrateur | Mois récurrents d’une certification |
| `retireOn` | chaîne | Élève/Administrateur | Date de retrait de l&#39;objet d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `roles` | Tableau d’objets | Élève/Administrateur | [OBSOLÈTE] [mise en œuvre] recommendationRole : rôles de recommandation pour l’objet d’apprentissage |
| `rootCertificationId` | chaîne | Élève/Administrateur | ID de certification racine publique pour une chaîne de certification ; utilisez le résultat détaillé de l’élève pour la certification applicable. |
| `sections` | Tableau d’objets | Élève/Administrateur | Sections [appliquées] : sections dans LP |
| `showAggregatedResources` | booléen | Élève/Administrateur | Afficher les ressources de cours constitutives regroupées au niveau du parcours d’apprentissage |
| `state` | chaîne | Élève/Administrateur | État actuel de l’objet d’apprentissage. Les valeurs possibles sont Publié et Expiré |
| `tags` | Tableau de chaînes | Élève/Administrateur | Balises associées à un objet d’apprentissage |
| `unenrollmentAllowed` | booléen | Élève/Administrateur | Si l’élève est autorisé à se désinscrire |
| `uniqueId` | chaîne | Élève/Administrateur | ID unique attribué à un objet d’apprentissage par l’auteur/l’administrateur |
| `whoShouldTake` | Tableau de chaînes | Élève/Administrateur | Description indiquant à qui l’objet d’apprentissage s’applique. Cette action est actuellement limitée aux cours uniquement |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `alternateCompletions` | Gestion | learningObject : objets d’apprentissage par lesquels cette variante d’objet d’apprentissage a été terminée. Renvoie uniquement la dernière occurrence de l’objet de ligne de commande. |
| `authors` | Élève/Administrateur | utilisateur : auteurs de l’objet d’apprentissage |
| `enrollment` | Gestion | learningObjectInstanceEnenrollment : ID d’inscription principale de cet objet d’apprentissage pour l’utilisateur. |
| `instances` | Élève/Administrateur | [applied] learningObjectInstance :: instances associées à un objet d&#39;apprentissage |
| `prerequisiteLOs` | Élève/Administrateur | [appliqué] learningObject : conditions préalables d’un objet d’apprentissage |
| `recommendationProducts` | Élève/Administrateur | recommendation Product : produits de recommandation pour l’objet d’apprentissage |
| `recommendationRoles` | Élève/Administrateur | recommendation Role : produits de recommandation pour l’objet d’apprentissage |
| `skills` | Élève/Administrateur | learningObjectSkill : compétences associées à un objet d’apprentissage. Pour le programme d&#39;apprentissage et la certification, il donnera toutes les compétences subLo. |
| `subLOs` | Élève/Administrateur | [applied] learningObject :: objets d&#39;apprentissage secondaires contenus dans cet objet d&#39;apprentissage. |
| `supplementaryLOs` | Élève/Administrateur | [appliqué] learningObject : contenu d&#39;assistance à la tâche supplémentaire pour l&#39;un des objets d&#39;apprentissage |
| `supplementaryResources` | Élève/Administrateur | Ressource [appliquée] : contenu supplémentaire pour un objet d&#39;apprentissage |

### `learningObjectInstance`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `completionDeadline` | chaîne | Élève/Administrateur | Date d’échéance de l’instance de l’objet d’apprentissage. La date est au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ. Pour les instances de certification, il faudra compter le nombre de jours à partir de la date d&#39;inscription. |
| `dateCreated` | chaîne | Élève/Administrateur | Date de création de l&#39;instance de l&#39;objet d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `enabledL1FeedbackForEachCourse` | booléen | Élève/Administrateur | Si le retour d’informations L1Feedback est activé pour chaque cours du programme d’apprentissage, en fonction des paramètres appliqués au niveau du cours |
| `enrollmentDeadline` | chaîne | Élève/Administrateur | Date d&#39;échéance d&#39;inscription de l&#39;instance d&#39;objet d&#39;apprentissage. La date est au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ. |
| `gamificationEnabled` | booléen | Élève/Administrateur | Indique si la ludification est activée sur l’instance de l’objet d’apprentissage |
| `isAET` | booléen | Gestion | Est-ce une instance AET ? |
| `isDefault` | booléen | Élève/Administrateur | Est-ce l’instance de l’objet d’apprentissage par défaut ? |
| `isFlexible` | booléen | Élève/Administrateur | Indique si l’élève peut choisir entre les instances de sous-journal disponibles |
| `locale` | chaîne | Élève/Administrateur | Paramètres régionaux associés à l’instance |
| `localizedMetadata` | Tableau d’objets | Élève/Administrateur | Objets de métadonnées localisés. Lisez les paramètres régionaux souhaités ainsi que leur nom/description ; ne supposez pas que l&#39;index de tableau zéro soit la langue souhaitée. |
| `seatLimit` | entier | Élève/Administrateur | Nombre maximal de places allouées pour le learningObject donné. |
| `startDate` | chaîne | Élève/Administrateur | Date de début de l&#39;instance de l&#39;objet d&#39;apprentissage. La date est au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ. |
| `state` | chaîne | Élève/Administrateur | État actuel de l’instance de l’objet d’apprentissage. Les valeurs possibles sont Actif et Retiré |
| `timeZoneCode` | chaîne | Gestion | Code de fuseau horaire pour l&#39;instance de l&#39;objet d&#39;apprentissage |
| `type` | chaîne | Élève/Administrateur | type |
| `unenrollmentDeadline` | chaîne | Élève/Administrateur | Date d&#39;échéance de désinscription de l&#39;instance d&#39;objet d&#39;apprentissage. La date est au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ. |
| `validity` | chaîne | Élève/Administrateur | Période de validité de l’objet d’apprentissage. S&#39;il n&#39;y en a pas, alors la validité est éternelle. Il sera au format suivant : nombre suivi de durée. Pour Ex :- 8d (moyenne 8 jours) ou 12m (moyenne 12 mois) ou 1y (moyenne 1 an) etc |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `badge` | Élève/Administrateur | badge : badge associé à l’instance de l’objet d’apprentissage |
| `enrollment` | Gestion | [appliqué] learningObjectInstanceEnenrollment : ID d’inscription de cette instance d’objet d’apprentissage pour l’utilisateur. Actuellement, ce champ n’est disponible que pour les cours. |
| `l1FeedbackInfo` | Élève/Administrateur | feedbackInfo : informations de retour L1 |
| `learningObject` | Élève/Administrateur | learningObject : objet d’apprentissage associé à l’instance d’objet d’apprentissage |
| `loResources` | Élève/Administrateur | learningObjectResource : ressources d&#39;objet d&#39;apprentissage associées à l&#39;instance d&#39;objet d&#39;apprentissage |
| `subLoInstances` | Élève/Administrateur | learningObjectInstance : instances d&#39;objet d&#39;apprentissage secondaire associées à cette instance d&#39;objet d&#39;apprentissage |

### `learningObjectInstanceEnrollment`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `completionDeadline` | chaîne | Élève/Administrateur | Date d’échéance de l’inscription à l’objet d’apprentissage |
| `dateCompleted` | chaîne | Élève/Administrateur | Date à laquelle l&#39;inscription aux objets d&#39;apprentissage est terminée. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateEnrolled` | chaîne | Élève/Administrateur | Date d’inscription de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateStarted` | chaîne | Élève/Administrateur | Date de début de l&#39;inscription aux objets d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `enrollmentSource` | chaîne | Élève/Administrateur | Source de l’inscription de l’objet d’apprentissage. Les valeurs possibles sont SELF_ENROLL, ADMIN_ENROLL, MGR_ENROLL, MGR_APPROVAL, AUTO_ENROLL et LMS_MIGRATION |
| `hasPassed` | booléen | Élève/Administrateur | [appliqué] si l&#39;inscription aux objets d&#39;apprentissage est réussie |
| `lastAccessDate` | chaîne | Élève/Administrateur | Date de fin de l’accès au contenu. Heure à laquelle l’élève a visité le contenu pour la dernière fois ; le PATCH de cours administrateur met à jour ce champ. |
| `previousExpiryDate` | chaîne | Élève/Administrateur | [appliqué] la date d&#39;expiration précédente de la certification |
| `previousState` | chaîne | Élève/Administrateur | [état de certification appliqué] précédent |
| `progressPercent` | entier | Élève/Administrateur | Pourcentage de progression de l&#39;inscription aux objets d&#39;apprentissage [appliquée] |
| `purchasedPrice` | Nombre | Élève/Administrateur | Prix d’achat de l’objet d’apprentissage |
| `rating` | Nombre | Élève/Administrateur | Évaluation [appliquée] d’un objet d’apprentissage fourni par l’élève |
| `score` | Nombre | Élève/Administrateur | Score [appliqué] atteint lors de cette inscription à l&#39;objet d&#39;apprentissage |
| `state` | chaîne | Élève/Administrateur | État actuel de l’inscription des objets d’apprentissage. Les valeurs possibles sont STARTED, ENROLLED, WAITING, PENDING_APPROVAL, PENDING_ACCEPTANCE, COMPLETED, EXPIRED, REJECTED, EXPIRING |
| `url` | chaîne | Élève/Administrateur | URL de preuve de certification externe. La soumission de l’épreuve de l’élève utilise cette clé publique. |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `learner` | Élève/Administrateur | utilisateur : ID de l&#39;élève pour l&#39;inscription aux objets d&#39;apprentissage |
| `learnerBadge` | Élève/Administrateur | userBadge : badge associé à l’inscription à l’objet d’apprentissage |
| `learningObject` | Élève/Administrateur | learningObject : ID de l’objet d’apprentissage de l’inscription à l’objet d’apprentissage |
| `loInstance` | Élève/Administrateur | learningObjectInstance : instance d&#39;objet d&#39;apprentissage pour l&#39;inscription d&#39;objet d&#39;apprentissage |
| `loResourceGrades` | Élève/Administrateur | [appliqué] learningObjectResourceGrade : ID de niveau de ressource d&#39;objet d&#39;apprentissage valides pour cet objet d&#39;apprentissage. Sera disponible uniquement pour les cours. |

### `learningObjectResource`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | chaîne | Gestion | Assistance à la tâche uniquement, et uniquement lorsque loSubType a la valeur AI_COACH : URL de redémarrage LTI permettant d&#39;afficher une analyse AI Coach générée précédemment, ou chaîne vide si aucune n&#39;existe encore |
| `checklistComment` | chaîne | Gestion | Commentaire de l&#39;examinateur sur l&#39;évaluation de la liste de contrôle |
| `checklistEvaluationStatus` | chaîne | Élève/Administrateur | État de l&#39;évaluation de la liste de contrôle via. EN ATTENTE, RÉUSSI, ÉCHEC |
| `creditDuration` | BigDecimal | Élève/Administrateur | Durée de crédit du module ou de la session. Valeur numérique brute dont l&#39;unité est définie par la nomenclature de compte. |
| `externalReporting` | booléen | Élève/Administrateur | Si la valeur est true, le module ne doit pas envoyer d’informations de rapport lors de la lecture dans Prime |
| `hasContentDrivenAttemptTracking` | booléen | Élève/Administrateur | Indique si le suivi des tentatives piloté par le contenu est activé pour la ressource |
| `isChecklistMandatory` | booléen | Élève/Administrateur | Si le type de ressource est ACTIVITÉ et le sous-type de ressource est LISTE DE CONTRÔLE, le type de liste de contrôle peut être obligatoire ou non obligatoire |
| `isExpiredSubmission` | booléen | Gestion | Si l&#39;envoi a expiré |
| `launchMode` | chaîne | Élève/Administrateur | Mode de lancement du module : EMBED se lance dans le lecteur ; POPUP se lance dans une nouvelle fenêtre |
| `learnerAttemptInfo` | objet | Gestion | learnerAttemptInfo : informations sur la tentative de l’élève dans la loResource donnée |
| `loResourceType` | chaîne | Élève/Administrateur | Type de ressource objet d’apprentissage. Les valeurs possibles sont Contenu, Pré-travail, Pré-test, Test out |
| `localizedMetadata` | Tableau d’objets | Élève/Administrateur | Objets de métadonnées localisés. Lisez les paramètres régionaux souhaités ainsi que leur nom/description ; ne supposez pas que l&#39;index de tableau zéro soit la langue souhaitée. |
| `mandatory` | booléen | Gestion | Indique si LOResource est obligatoire ou non |
| `multipleAttempt` | objet | Élève/Administrateur | multipleAttempt : informations sur les tentatives multiples du module |
| `multipleAttemptEnabled` | booléen | Élève/Administrateur | Indique si plusieurs tentatives sont activées au niveau du module. |
| `previewEnabled` | booléen | Élève/Administrateur | S’il s’agit d’un module de prévisualisation |
| `resourceSessionState` | chaîne | Gestion | Présent uniquement lorsque l’élève est en liste d’ATTENTE pour la session de ressources |
| `resourceSubType` | chaîne | Élève/Administrateur | Type d’activité. Les valeurs possibles sont Aucun, Envoi |
| `resourceType` | chaîne | Élève/Administrateur | Type de ressource. Les valeurs possibles sont ELEARNING, ACTIVITY, F2F, VC |
| `sessionRecordingInfo` | Tableau d’objets | Élève/Administrateur | sessionRecordingInfo : détails de l’enregistrement de session. |
| `showChecklistComment` | booléen | Gestion | Indique si le commentaire du réviseur est visible pour l’élève |
| `showReviewerNameToLearner` | booléen | Gestion | Indique si le nom du réviseur est visible pour l’élève |
| `submissionDate` | chaîne | Élève/Administrateur | Date de soumission |
| `submissionEnabled` | booléen | Élève/Administrateur | Indique si l&#39;envoi de fichiers pour l&#39;activité est activé ou non |
| `submissionState` | chaîne | Élève/Administrateur | État de la soumission via. PENDING_SUBMISSION, PENDING_APPROVAL, APPROVED |
| `submissionUrl` | chaîne | Élève/Administrateur | URL d&#39;envoi de fichier pour l&#39;activité loResource de resourceSubType SUBMISSION |
| `timeSlot` | objet | Élève/Administrateur | timeSlot : intervalle de temps en conflit |
| `vcHostingSystem` | chaîne | Élève/Administrateur | Système d&#39;hébergement VC - Adobe Connect, BJ, Connecteur, etc. |
| `version` | entier | Élève/Administrateur | Version de la ressource d’objet d’apprentissage |
| `weight` | Nombre | Élève/Administrateur | Poids de la ressource objet d’apprentissage en pourcentage (0-100) |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `checklistReviewedBy` | Gestion | utilisateur : utilisateur qui a évalué la liste de contrôle |
| `learningObject` | Élève/Administrateur | learningObject : ID de l’objet d’apprentissage (cours/assistance à la tâche) de la ressource d’objet d’apprentissage |
| `loInstance` | Élève/Administrateur | learningObjectInstance : Instance d&#39;objet d&#39;apprentissage de la ressource d&#39;objet d&#39;apprentissage |
| `resources` | Élève/Administrateur | ressource : ressources basées sur les paramètres régionaux pour ce module |

### `resource`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `CCCriteria` | chaîne | Élève/Administrateur | URL du contenu de la ressource. Besoin d&#39;utiliser un lecteur intégrable pour lire ceci. Pour F2F, ce sera l&#39;emplacement de la salle de classe |
| `authorDesiredDuration` | entier | Élève/Administrateur | Durée de l’objet d’apprentissage définie par l’auteur |
| `avatarUrls` | Tableau de chaînes | Administrateur | URL de l’avatar des instructeurs |
| `captionData` | Tableau de chaînes | Élève/Administrateur | Données de sous-titrage pour les ressources VIDEO, notamment la langue, les URL et les métadonnées |
| `captionSourceUrl` | chaîne | Élève/Administrateur | Url Source De La Légende |
| `clearStateOnCmiExitNormal` | booléen | Élève/Administrateur | [appliqué] Effacer les données d&#39;état sur cmi.exit=normal |
| `completionDeadline` | chaîne | Élève/Administrateur | Échéance pour les ressources de type VC, F2F |
| `contentStructureInfoUrl` | chaîne | Élève/Administrateur | URL d’informations sur la structure de contenu pour les ressources CAPI |
| `contentType` | chaîne | Élève/Administrateur | Type de contenu associé à la ressource. Les valeurs possibles sont AICC, CP, DOC, OFFLINE, PDF, PPT, PR, SCORM12, SCORM2004, TINCAN, VIDEO, Virtual Classroom, Activity, Classroom, Adobe Connect |
| `contentZipSize` | entier | Élève/Administrateur | Taille du fichier ZIP pour le contenu de la ressource, si disponible |
| `contentZipUrl` | chaîne | Élève/Administrateur | URL de compression du contenu de la ressource, si disponible |
| `dateCreated` | chaîne | Élève/Administrateur | Date de création de la ressource. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateStart` | chaîne | Élève/Administrateur | Heure de début pour les ressources de type VC, F2F |
| `desiredDuration` | entier | Élève/Administrateur | Durée souhaitée de la ressource |
| `downloadUrl` | chaîne | Élève/Administrateur | Télécharger l’URL du contenu de la ressource, si disponible |
| `extraData` | chaîne | Élève/Administrateur | Toute autre donnée supplémentaire pour lire la ressource. |
| `hasQuiz` | booléen | Élève/Administrateur | Si la ressource contient du contenu de quiz ou non ? |
| `hasToc` | booléen | Élève/Administrateur | Si la ressource contient ou non une table des matières ? |
| `inferPassOnComplete` | booléen | Élève/Administrateur | [appliqué] Supposer que l&#39;évaluation est réussie pour les ressources scorm autres que le quiz en fonction de l&#39;état d&#39;achèvement |
| `instructorNames` | Tableau de chaînes | Élève/Administrateur | Noms des instructeurs pour les ressources VC et F2F |
| `isDefault` | booléen | Élève/Administrateur | Indique si la ressource est la ressource par défaut |
| `isExternalUrl` | booléen | Élève/Administrateur | Si la pièce jointe est une URL externe |
| `launchUrl` | chaîne | Élève/Administrateur | URL de lancement associée au module de l’objet d’apprentissage |
| `locale` | chaîne | Élève/Administrateur | Paramètres régionaux de la ressource |
| `location` | chaîne | Élève/Administrateur | URL du contenu de la ressource. Besoin d&#39;utiliser un lecteur intégrable pour lire ceci. Pour F2F, ce sera l&#39;emplacement de la salle de classe |
| `name` | chaîne | Élève/Administrateur | Nom de la ressource |
| `onlyQuiz` | booléen | Élève/Administrateur | Si la ressource contient uniquement du contenu de quiz ou non ? |
| `reportingInfo` | chaîne | Élève/Administrateur | Informations de rapport pour cette ressource |
| `reportingType` | chaîne | Élève/Administrateur | Type de rapport. Les valeurs possibles sont NONE, AICC, CAPI, SCORM12, SCORM2004, TINCAN |
| `roomLocation` | chaîne | Élève/Administrateur | Informations sur le lieu de la salle de classe virtuelle |
| `seatLimit` | entier | Élève/Administrateur | Pour F2f, ce sera le nombre de places dans la salle de classe |
| `timeZoneCode` | chaîne | Élève/Administrateur | Code de fuseau horaire de la session pour les ressources de type VC, F2F |
| `type` | chaîne | Élève/Administrateur | type |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `room` | Élève/Administrateur | salle : salle associée à la ressource |

### `learningObjectResourceGrade`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `completed` | booléen | Élève/Administrateur | Niveau de qualité terminé pour loResource |
| `dateCompleted` | chaîne | Élève/Administrateur | Date à laquelle l&#39;inscription des ressources d&#39;objet d&#39;apprentissage est terminée. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateStarted` | chaîne | Élève/Administrateur | Date de début de l&#39;inscription des ressources d&#39;objet d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateSuccess` | chaîne | Élève/Administrateur | Date de réussite de l&#39;inscription de la ressource d&#39;objet d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `duration` | Nombre | Élève/Administrateur | Temps en secondes passé sur cette ressource d&#39;objet d&#39;apprentissage |
| `hasPassed` | booléen | Élève/Administrateur | Indique si l&#39;inscription des ressources d&#39;objet d&#39;apprentissage est réussie |
| `highestScore` | Nombre | Élève/Administrateur | Score le plus élevé atteint lors de l’inscription de la ressource d’objet d’apprentissage |
| `maxScore` | Nombre | Élève/Administrateur | Score maximal pouvant être atteint lors de l’inscription de la ressource d’objet d’apprentissage |
| `progressPercent` | entier | Élève/Administrateur | Pourcentage de progression de l&#39;inscription des ressources d&#39;objet d&#39;apprentissage |
| `score` | Nombre | Élève/Administrateur | Score atteint lors de cette inscription de ressource d’objet d’apprentissage |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `loResource` | Élève/Administrateur | learningObjectResource : ID de ressource d’objet d’apprentissage de l’inscription de ressource d’objet d’apprentissage |

### `feedbackInfo`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `questions` | Tableau d’objets | Élève/Administrateur | feedbackQuestion : questions de retour d’informations |
| `score` | entier | Élève/Administrateur | Score du retour d’informations |
| `showAutomatically` | booléen | Élève/Administrateur | Indique si les commentaires doivent s’afficher automatiquement une fois l’opération terminée |

Aucune extension de relation n&#39;est définie sur ce modèle de réponse.

### `feedbackQuestion`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `answer` | chaîne | Élève/Administrateur | Réponse à la question de retour d’informations |
| `localizedMetadata` | Tableau d’objets | Élève/Administrateur | Objets de métadonnées localisés. Lisez les paramètres régionaux souhaités ainsi que leur nom/description ; ne supposez pas que l&#39;index de tableau zéro soit la langue souhaitée. |
| `mandatory` | booléen | Élève/Administrateur | Cette question est-elle obligatoire ? |
| `order` | entier | Élève/Administrateur | L’ordre de la question dans la liste complète des questions de retour d’informations |
| `questionId` | chaîne | Élève/Administrateur | ID de la question de retour d’informations |
| `questionType` | chaîne | Élève/Administrateur | Type de question de retour d’informations. Les valeurs possibles sont l1Qualitative, likeability, scaleTen |
| `rangeEnd` | entier | Élève/Administrateur | Fin de la plage pour les questions de type NPS (applicable uniquement aux nouveaux workflows de formulaire de retour d’informations) |
| `rangeStart` | entier | Élève/Administrateur | Début de la plage pour la question de type NPS (applicable uniquement aux nouveaux workflows de formulaire de retour d’informations) |
| `textMaxLength` | entier | Élève/Administrateur | Longueur maximale de réponse autorisée pour les questions qualitatives/de type texte (applicable uniquement aux nouveaux workflows de formulaire de retour d’informations) |

Aucune extension de relation n&#39;est définie sur ce modèle de réponse.

### `sessionConflict`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

Ce modèle ne possède aucun attribut métier dans sa forme publiée ; utilisez ses relations.

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `course` | Élève/Administrateur | learningObject : cours de session conflictuelle |
| `courseInstance` | Élève/Administrateur | learningObjectInstance : instance de cours de session en conflit |
| `learningObjectResource` | Élève/Administrateur | learningObjectResource : ressource objet d’apprentissage de la session en conflit |
| `rootLearningObject` | Élève/Administrateur | learningObject : objet d’apprentissage racine d’un cours en conflit |
| `rootLearningObjectInstance` | Élève/Administrateur | learningObjectInstance : Instance d&#39;objet d&#39;apprentissage de la ressource d&#39;objet d&#39;apprentissage |

### `recommendation`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `externalSkills` | objet | Élève/Administrateur | Détails de la compétence externe en raison de laquelle l’objet d’apprentissage a été recommandé |
| `internalSkills` | objet | Élève/Administrateur | Détails de la compétence interne en raison de laquelle l’objet d’apprentissage a été recommandé |
| `reason` | Tableau de chaînes | Élève/Administrateur | Motif de la recommandation |
| `reasonModel` | Tableau d’objets | Élève/Administrateur | recommendationReasonModel : motif de la recommandation |

| Relation | Contexte de modèle publié | Objectif Et Signification |
| --- | --- | --- |
| `learningObject` | Élève/Administrateur | learningObject : ID d’objet d’apprentissage recommandé |

### `learningObjectPreview`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `catalogLabels` | Tableau d’objets | Élève/Administrateur | [applied] catalogLabel :: Étiquettes de catalogue associées à l&#39;objet d&#39;apprentissage donné |
| `imageUrl` | chaîne | Élève/Administrateur | URL miniature de l’objet d’apprentissage |
| `localizedMetadata` | Tableau d’objets | Élève/Administrateur | Objets de métadonnées localisés. Lisez les paramètres régionaux souhaités ainsi que leur nom/description ; ne supposez pas que l&#39;index de tableau zéro soit la langue souhaitée. |

Aucune extension de relation n&#39;est définie sur ce modèle de réponse.

### `loInstanceSummary`

Les champs ci-dessous décrivent les modèles de réponse, et non l’autorisation de les écrire. Un type de ressource, un état d&#39;inscription, un paramètre de compte ou une relation disponible peuvent déterminer les valeurs renvoyées. La présence d&#39;un modèle dans la référence ne rend pas toutes les opérations disponibles pour ce rôle.

| Attribut | Type JSON | Contexte de modèle publié | Signification |
| --- | --- | --- | --- |
| `asOf` | chaîne | Élève/Administrateur | Horodatage de la dernière réponse |
| `completionCount` | entier | Élève/Administrateur | Nombre d’élèves qui ont déjà terminé l’instance learningObject donnée |
| `enrollmentCount` | entier | Élève/Administrateur | Nombre d’inscriptions dans l’instance learningObject donnée |
| `seatLimit` | entier | Élève/Administrateur | Nombre maximal de places autorisées dans l’instance learningObject donnée |
| `waitlistCount` | entier | Élève/Administrateur | Nombre d&#39;élèves dans la file d&#39;attente d&#39;inscription |
| `waitlistLimit` | entier | Élève/Administrateur | Nombre maximal de listes d&#39;attente configurées sur une instance d&#39;objet d&#39;apprentissage |

Aucune extension de relation n&#39;est définie sur ce modèle de réponse.

## Point de terminaison 1

**GET /learningObjects**

**Objectif :** répertorier les objets d&#39;apprentissage.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 70 tr/min |
| Administrateur | `admin:read` | 500 rph |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Facultatif | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `page[cursor]` | Requête | chaîne | Facultatif | Facultatif | Suite renvoyée par la demande précédente. Ignorer sur la première demande ; conserver le rôle, les filtres, le tri et l’inclusion inchangés. |
| `page[limit]` | Requête | entier | Facultatif ; valeur par défaut `10` | Facultatif ; valeur par défaut `10` | Format de page : 10 par défaut ; 10 maximum avec une inclusion non vide et 100 sans inclusion. Utilisez 10 dans les exemples. |
| `filter.loTypes` | Requête | Chaînes séparées par des virgules | Facultatif ; `"course"` par défaut ; autorisé : `course`, `learningProgram`, `jobAid`, `certification` | Facultatif ; `"course"` par défaut ; autorisé : `course`, `learningProgram`, `jobAid`, `certification` | Choisissez le filtre en fonction du type d’objet d’apprentissage. |
| `filter.catalogIds` | Requête | Chaînes séparées par des virgules | Facultatif | Facultatif | Mentionnez les ID de catalogue à partir desquels filtrer le résultat |
| `filter.learnerState` | Requête | Chaînes séparées par des virgules | Facultatif ; autorisé : `enrolled`, `completed`, `started`, `notenrolled` | Non publié | Choisissez le filtre en fonction de l’état de l’élève dans les options disponibles. |
| `filter.bookmarks` | Requête | booléen | Facultatif | Facultatif | Choisissez si vous souhaitez filtrer en fonction des signets. Aucun autre filtre ou champ ne s’applique si vous choisissez cette option, à l’exception de page_limit, page_offset et include. |
| `sort` | Requête | chaîne | Facultatif ; `"name"` par défaut ; autorisé : `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Facultatif ; `"name"` par défaut ; autorisé : `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` | Choisissez le type de tri à appliquer aux résultats. Le tri basé sur le score de recommandation ne s’applique qu’aux objets d’apprentissage compatibles PRL |
| `filter.cityName` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Indiquez le nom exact de la ville pour filtrer les résultats. |
| `filter.lo.locationId` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Filtrez les objets d’apprentissage par ID d’emplacement (paramètres régionaux par défaut du compte). Accepte une ou plusieurs valeurs de chemin hiérarchique : pays uniquement, pays\|état ou pays\|état\|ville. Les ID sont renvoyés par /data/filters?type=structuredLocations. |
| `filter.announcedGroups` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Mentionnez les ID de groupe d&#39;annonces pour filtrer les résultats. |
| `filter.skillName` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Indiquez le nom exact de la compétence pour filtrer les résultats. |
| `filter.skill.level` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Indiquez les niveaux de compétence exacts pour filtrer les résultats. |
| `filter.tagName` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Indiquez le nom exact de la balise pour filtrer les résultats. |
| `language` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Langues à prendre en compte. Ex. : en, fr, ja etc. |
| `ids` | Requête | Chaînes séparées par des virgules | Facultatif | Facultatif | Au maximum 10 ID publics pour cette ressource. Recherche directe ; ne la combinez pas avec un exemple de recherche filtrée et ne dépendez pas de la pagination ordinaire. |
| `filter.duration.range` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Mentionnez des plages de durée séparées par une virgule, par exemple « filter.duration.range=0-200,300-1200 ». |
| `filter.priceRange` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Mentionnez les fourchettes de prix séparées par une virgule, par exemple « filter.priceRange=0-200,300-1200 ». |
| `filter.price` | Requête | chaîne | Facultatif ; autorisé : `free`, `paid` | Non publié | Définissez filter.price=paid pour obtenir uniquement des objets d’apprentissage payants. filter.price=free pour obtenir des objets d’apprentissage gratuits |
| `filter.loFormat` | Requête | Chaînes séparées par des virgules | Facultatif ; autorisé : `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` | Non publié | Mentionner un ou plusieurs types de livraison à appliquer comme filtre |
| `filter.jobAidType` | Requête | chaîne | Facultatif ; autorisé : `AI_COACH` | Non publié | Filtrage des objets d’apprentissage par type d’assistance à la tâche (applicable uniquement avec les assistances à la tâche filtrage) |
| `filter.ignoreHigherOrderLOEnrollment` | Requête | booléen | Facultatif | Non publié | Définissez filter.ignoreHigherOrderLOEnenrollment=true pour répertorier les cours qui font partie d’un objet d’apprentissage d’ordre supérieur et auxquels l’élève est inscrit. La valeur par défaut est false, ce qui indique que les cours font partie d’un objet d’apprentissage de niveau supérieur et que l’élève n’est pas inscrit ne sera pas répertorié |
| `filter.ignoreEnhancedLP` | Requête | booléen | Facultatif ; valeur par défaut `true` | Facultatif ; valeur par défaut `true` | Définissez filter.ignoreEnhancedLP=false pour répertorier les programmes d’apprentissage amélioré, la valeur par défaut est true. |
| `sortLanguage` | Requête | Chaînes séparées par des virgules | Facultatif | Facultatif | Ordre dans lequel les résultats de la recherche doivent être triés par langue. Utilisé avec des paramètres de tri tels que le nom. Un maximum de 4 valeurs peut être passé |
| `filter.creationDate.range` | Requête | Chaînes séparées par des virgules | Facultatif | Facultatif | Filtre de plage horaire CreationDate. Une seule plage horaire peut être passée, Array [startTime, endTime], les heures de début et de fin doivent être au format ISO 8601 |
| `filter.excludeAdaptiveLps` | Requête | booléen | Facultatif | Facultatif | Exclure les programmes d&#39;apprentissage adaptatifs des résultats de recherche |
| `filter.alternateCompleteLo.mode` | Requête | chaîne | Facultatif ; autorisé : `union`, `intersection` | Facultatif ; autorisé : `union`, `intersection` | Filtrez les objets d’apprentissage en fonction de leur autre état d’achèvement. Valeurs autorisées : union (inclure les autres objets d’apprentissage complets aux côtés des résultats normaux), intersection (retourner uniquement les autres objets d’apprentissage complets) |
| `filter.alternateCompleteLo.exclude` | Requête | chaîne | Facultatif ; autorisé : `completed` | Facultatif ; autorisé : `completed` | Exclure les états d’élève des autres résultats d’achèvement. Applicable uniquement lorsque filter.alternateCompleteLo.mode est défini. Valeurs autorisées : terminé |

### Commencer par une liste propre

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

Chaque enregistrement `data[]` est un enregistrement `learningObject`. Lire `attributes.localizedMetadata[].name` plutôt que `attributes.name`. Une page vide réussie peut signifier qu’aucun contenu accessible correspondant n’est recherché ; vérifiez si la page continue avant de déclarer une numérisation terminée.

### Filtres et tri des élèves

- Le type d&#39;objet d&#39;apprentissage par défaut est `course`, pas les quatre types. Pour inclure les parcours d’apprentissage, utilisez `learningProgram` ; les programmes améliorés ont également besoin de `filter.ignoreEnhancedLP=false`.
- Obtenir les ID de catalogue de `GET /catalogs` ; les noms de compétence/balise/ville de l&#39;élève `GET /data` ; les valeurs d&#39;emplacement et d&#39;étiquette structurées de l&#39;élève `GET /data/filters`. La référence d’identifiant dans la section 6 distingue les noms, les valeurs de hiérarchie et les ID.
- `filter.bookmarks=true` sélectionne les signets personnels de l&#39;appelant. Conserver uniquement la pagination et inclure les contrôles ; ne pas la combiner avec d’autres filtres.
- `ids` est une recherche directe d&#39;au plus 10 identifiants d&#39;objet d&#39;apprentissage connus, et non une intersection avec chaque filtre de recherche. Conservez les identifiants renvoyés et ne prenez pas en compte l’ordre de saisie.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`, `dateEnrolled` et `-dateEnrolled` nécessitent un sous-ensemble d&#39;état d&#39;élève explicite de `enrolled`, `started` et `completed`. `dateCreated` et `-dateCreated` sont rejetés lorsque `jobAid` est demandé. Utilisez uniquement des jetons de tri dans la table de paramètres du rôle ; `-dueDate` n&#39;est pas répertorié.

### Demandes de l’administrateur

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilisez uniquement des filtres d&#39;administrateur efficaces pour une liste d&#39;administrateurs. Ne vous fiez pas aux options `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` ou `filter.alternateCompleteLo` pour limiter les résultats de l&#39;administrateur, même si elles apparaissent dans la référence. `dueDate` ne fournit pas d&#39;ordre d&#39;échéance administrateur et peut renvoyer un avertissement de métadonnées avec HTTP 200. Préférez `name`, `-name`, `date`, `-date` ou une autre commande compatible.

Une liste d’administrateurs n’est pas la vue de l’élève sélectionné. La relation d’inscription réservée à l’élève n’est pas ajoutée. Utilisez le jeton d&#39;élève correspondant pour la découverte de l&#39;élève ou les chemins d&#39;inscription administrateur pour les affectations d&#39;un élève particulier.

### Ajouter une extension prise en charge

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Résolvez la liaison `instances` et `skills` à l&#39;aide de la section 5. Utilisez les détails de l&#39;objet d&#39;apprentissage, et non cette liste, pour développer les modules via `instances.loResources.resources`.

### Erreurs et mises en garde

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Filtres de signets incompatibles | 400 ; INCORRECT_FIELD_VALUE | &#x200B;1. Développeur : supprimez le catalogue, l’état de l’élève, la compétence, la balise, la langue, les ID, le prix, la durée, la livraison et d’autres filtres de l’appel de signet. 2. Développeur : commencez une nouvelle demande de signet avec uniquement les commandes de pagination/inclusion. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne corrige les combinaisons de paramètres incompatibles. |
| Tri de la date d&#39;échéance/d&#39;inscription sans les états d&#39;élève requis | 400 ; INCORRECT_FIELD_VALUE | &#x200B;1. Développeur : add filter.learnerState=enrolled, started, completed ou choisissez un autre tri autorisé. 2. Développeur : redémarrez la pagination après avoir modifié la requête. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur n’est nécessaire pour cette règle de formatage. |
| Ville inconnue ou groupe d&#39;annonces indisponible | 400 ; BAD_REQUEST | &#x200B;1. Développeur : obtenez les valeurs de la ville via /data et les groupes d’annonces via la demande userGroups de l’élève. 2. Administrateur : vérifiez le groupe de l’élève et le public de l’annonce lorsqu’un groupe est manquant. 3. Auteur : vérifiez le contenu prévu uniquement après que la valeur de filtre et l’audience sont correctes. |
| Page ou lot d’ID trop volumineux ; inclusion non valide | 400 ; PAGE_LIMIT_OVER_MAX, BAD_REQUEST ou diagnostic de chemin de modèle | &#x200B;1. Développeur : utilisez un format de page de 10, au maximum 10 ID et une extension prise en charge. 2. Développeur : déplacez l’extension du module vers les détails LO. 3. Administrateur de l’intégration : vérifiez les autorisations uniquement si la réponse indique séparément l’échec de l’autorisation. |

Un résultat d’abonnement, de recommandation ou de visibilité positif n’est pas une preuve d’auto-inscription, d’un droit payant, de places disponibles, de conditions préalables remplies ou d’autorisation de lancement. Les paramètres de publication, de partage et d’instance s’appliquent toujours.

### Tri de la pagination et inclusion

- **Pagination :** curseur ; omettre la page[curseur] à la première demande. Avec les ID, ne dépendez pas de la pagination de liste ordinaire. Utilisez les règles de Section 5 distinctes pour le chemin du signet.
- **Tri :** les valeurs par défaut et les valeurs spécifiques au rôle se trouvent dans la table des paramètres. Les restrictions de date/état d’inscription ci-dessus s’appliquent.
- **Inclure :** les relations objet d&#39;apprentissage de l&#39;élève et de l&#39;administrateur de support. Commencez par les instances, puis skills.skillLevel.skill. Les chemins de module contenant loResources appartiennent aux demandes détaillées.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 2

**GET /learningObjects/{id}**

**Objectif :** récupérer un objet d&#39;apprentissage.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | `admin:read` | 500 rph |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Facultatif | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `id` | Chemin | chaîne | Obligatoire | Obligatoire | Mentionnez l’ID de l’objet d’apprentissage pour lequel les données sont demandées, qui est soumis aux autorisations nécessaires |

### Nettoyer les appels des élèves et des administrateurs

Obtenez l&#39;ID d&#39;objet d&#39;apprentissage à partir du résultat `GET /learningObjects` du rôle correspondant.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

Cette réponse abrégée montre la liaison, et non des instances ou des compétences entièrement développées. Une demande d’élève est soumise à la visibilité de l’élève. Le contexte administratif n’est pas l’affichage personnel d’un autre élève.

### Développer une page de détails

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilisez la traversée de liaison exacte dans la section 5. La relation `enrollment` réservée à l&#39;élève est une inscription principale, et non l&#39;historique complet des inscriptions à plusieurs instances. L’appel administrateur l’omet intentionnellement.

Pour les noms et les descriptions, sélectionnez l&#39;entrée souhaitée dans `attributes.localizedMetadata`. Un chemin d’accès de langue ou d’inclusion valide ne crée pas de traductions manquantes ou ne lève pas les autorisations. Les éléments `instances.badge` et `skills.skillLevel.badge` configurés sont des définitions de badge et non la preuve d&#39;une récompense.

### Erreurs et mises en garde

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Identifiant d’objet d’apprentissage nu, mal formé ou de mauvaise nature | 400 ; BAD_REQUEST | &#x200B;1. Développeur : utilisez l’ID public exact de GET /learningObjects, y compris son préfixe de type. 2. Développeur : codez l’ID en tant que valeur de chemin et conservez la casse. 3. Administrateur/Auteur : aucun paramètre d’interface utilisateur ne corrige un identifiant incorrect. |
| objet d’apprentissage inconnu ou invisible dans le contexte de l’élève | 400 ; OBJECT_DOESNT_EXIST | &#x200B;1. Développeur : redécouvrez l’élément à l’aide du jeton d’élève prévu et de l’hôte régional. 2. Administrateur : vérifiez le contenu du catalogue, l’état activé, le partage et l’appartenance au groupe d’élèves. 3. Auteur : confirmez la publication/le cycle de vie et les instances prévues. |
| Nom d’inclusion incorrect ou profondeur excessive | 400 ; MODEL_PATH_DOESNT_EXIST ou TOO_LONG_MODEL_PATH | &#x200B;1. Développeur : commencez par include=instances, puis étendez une relation à la fois. 2. Développeur : supprimez les attributs/noms de conteneur et conservez chaque chemin en pointillé dans sept segments. 3. Administrateur/Auteur : vérifiez la configuration du contenu uniquement lorsqu’une relation valide ne contient pas de données pertinentes. |

N&#39;ajoutez pas `userId` pour transformer cette demande en vue d&#39;un autre élève. Traitez toute URL de lancement/téléchargement renvoyée comme sensible et utilisez-la uniquement dans son contexte autorisé.

### Tri de la pagination et inclusion

- **Pagination :** aucune ; il s&#39;agit d&#39;une lecture à ressource unique.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** les deux rôles prennent en charge le graphe d&#39;objet d&#39;apprentissage publié ; l&#39;inscription des élèves et d&#39;autres champs limités par des rôles restent spécifiques aux rôles. Clean call, instances, puis instances.loResources.resources sont affichés ci-dessus.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 3

**POST /learningObjects/query**

**Objectif :** interroger les objets d&#39;apprentissage.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 70 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** filtre plat facultatif JSON. Les exemples distincts ci-dessus montrent la forme prise en charge ; le corps n’est pas une inscription ou une ressource objet d’apprentissage.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `page[cursor]` | Requête | chaîne | Facultatif | Non publié | Suite renvoyée par la demande précédente. Ignorer sur la première demande ; conserver le rôle, les filtres, le tri et l’inclusion inchangés. |
| `page[limit]` | Requête | entier | Facultatif ; valeur par défaut `10` | Non publié | Format de page : 10 par défaut ; 10 maximum avec une inclusion non vide et 100 sans inclusion. Utilisez 10 dans les exemples. |
| `sort` | Requête | chaîne | Facultatif ; `"name"` par défaut ; autorisé : `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` | Non publié | Choisissez le type de tri à appliquer aux résultats. Le tri basé sur le score de recommandation ne s’applique qu’aux objets d’apprentissage compatibles PRL |
| `body` | Body | Objet JSON | Facultatif | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Champs du corps

Ce POST lit les données ; il ne crée pas d’objet d’apprentissage. Le corps est un **objet JSON plat** avec des touches pointillées littérales. Placez `include`, `page[cursor]`, `page[limit]` et `sort` dans l’URL. N&#39;utilisez pas d&#39;enveloppe JSON:API ou de champ de corps `pageLimit` pour contrôler la demande.

| Incrustation Corps | Type JSON | Signification Et Source D’Entrée |
| --- | --- | --- |
| `filter.loTypes` | Tableau de chaînes | course, learningProgram, certification, jobAid ; cours par défaut. |
| `filter.catalogIds` | Tableau de chaînes | ID de catalogue du GET /catalogues dans le contexte de l&#39;élève. |
| `filter.learnerState` | Tableau de chaînes | inscrit, démarré, terminé, non inscrit. |
| `filter.bookmarks` | Booléen | true sélectionne les signets personnels ; ne les combine pas avec d’autres filtres. |
| `filter.cityName` | Tableau de chaînes | Valeurs de ville exactes du GET/des données de l’élève. |
| `filter.lo.locationId` | Tableau de chaînes | Valeurs de hiérarchie de /data/filters?type=structuredLocations. |
| `filter.announcedGroups` | Tableau de chaînes | ID de groupe d&#39;annonces d&#39;élèves disponibles. |
| `filter.skillName` | Tableau de chaînes | Noms de compétence configurés, et non ID de compétence. |
| `filter.skill.level` | Tableau de chaînes | Les valeurs de niveau configurées, telles que 2, ne sont pas des ID composés de niveau de compétence. |
| `filter.tagName` | Tableau de chaînes | Noms de balises configurés exacts. |
| `language` | Tableau de chaînes | La recherche dans des langues telles que en et fr ne translate pas de contenu. |
| `ids` | Tableau de chaînes | Au maximum 10 identifiants d’objet d’apprentissage publics ; recherche directe plutôt qu’intersection de recherche. |
| `filter.duration.range` | Tableau de chaînes | Plages numériques telles que 0-200 et 300-1 200. |
| `filter.priceRange` | Tableau de chaînes | Fourchettes de prix numériques. Gardez cette orthographe exacte. |
| `filter.price` | String | gratuit ou payant. |
| `filter.loFormat` | Tableau de chaînes | Activité, Fusionné, Salle de classe, Auto-apprentissage, Salle de classe virtuelle. |
| `filter.jobAidType` | String | AI_COACH, pour les requêtes d’assistance à la tâche. |
| `filter.ignoreHigherOrderLOEnrollment` | Booléen | Contrôle l&#39;inclusion des cours constitutifs dans la recherche d&#39;élèves ; pas une autorisation d&#39;accès. |
| `filter.ignoreEnhancedLP` | Booléen | True par défaut ; false pour inclure les programmes d’apprentissage améliorés. |
| `filter.excludeAdaptiveLps` | Booléen | Exclure les programmes d’apprentissage adaptatifs de la recherche d’élèves. |
| `filter.excludeIgnoredRecommendations` | Booléen | Exclure les objets d’apprentissage recommandés ignorés par l’élève. |
| `filter.creationDate.range` | Tableau de deux chaînes d’horodatage | Une plage de début/fin ISO-8601 pour le temps de création. |
| `sortLanguage` | Tableau de chaînes | Au maximum quatre valeurs de classement linguistique. |
| `filter.alternateCompleteLo.mode` | String | union ou intersection. |
| `filter.alternateCompleteLo.exclude` | String | terminé ; mode requis. |
| `filter.authors` | Tableau d’objets | authorId et authorType ; Interne ou Externe, pas mélangés dans une seule demande. |
| `filter.recommendationProducts` | Tableau d’objets | Nom et niveaux du produit configurés. |
| `filter.recommendationRoles` | Tableau d’objets | Nom et niveaux du rôle configurés. |
| `filter.advanced.catalogLabel` | Tableau de tableaux | Identifiants de valeur d’étiquette ; OU dans chaque ligne et ET entre les lignes. |
| `filter.advanced.tagName` | Tableau de tableaux | Chaînes de balises exactes ; OU dans chaque ligne et ET entre les lignes. |
| `filter.availability` | Tableau de chaînes | seatAvailable et/ou waitlistAvailable ; au plus deux valeurs. |
| `filter.session.range` | Tableau de chaînes | Plages d&#39;horodatage dans le formulaire startTime_endTime ; fin après le début, début antérieur, durée maximale de 365 jours. |

Les restrictions de tri/filtrage de la liste de GET d’élèves s’appliquent. Les expressions de balise/libellé avancées permettent au maximum 10 lignes ET externes et 20 alternatives OU par ligne. Par exemple, deux lignes signifient que les deux conditions doivent correspondre ; les valeurs d&#39;une ligne sont des alternatives. Utilisez des chaînes de balises réelles ou des ID de valeur de libellé de catalogue du compte cible.

### Préparer une requête en lecture seule

**Autorisation :** `learner:read`. **Conditions préalables :** un élève inscrit, un accès au catalogue approprié et du contenu publié. Le premier corps ci-dessous n’a besoin d’aucun exemple d’ID de compte ; toutes les données renvoyées dépendent toujours de l’accès de cet élève.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

**Réponse illustrative**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**Confirmer :** lisez les types d&#39;objet d&#39;apprentissage et les ID renvoyés, inspectez la suite et ouvrez un enregistrement sélectionné à l&#39;aide de `GET /learningObjects/{id}`. Un résultat vide est un résultat valide pour aucun contenu accessible correspondant.

### Ajouter un filtre de catalogue et comprend

Remplacez `123` par un ID de catalogue renvoyé par l&#39;élève `GET /catalogs`. Gardez le même contexte d’élève.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

Résolvez `data[].relationships.instances` et `skills` à l&#39;aide de la section 5. N&#39;ajoutez pas `ids` à un exemple destiné à illustrer des filtres de recherche combinés, car les ID sélectionnent un chemin de recherche différent. Pour obtenir des détails sur le module/contenu, suivez un ID LO renvoyé avec `GET /learningObjects/{id}`.

### Notes de saisie

- Les contrôles d’URL sont prioritaires sur les contrôles du corps ; utilisez l’URL de manière cohérente même si vous poursuivez une requête de POST.
- Les filtres d’auteur acceptent les objets, pas une liste de chaînes. Obtenir les ID/types d’auteurs à partir des métadonnées d’auteur d’objet d’apprentissage des élèves. Ne mélangez pas les types d’auteurs internes et externes dans un seul filtre.
- Les valeurs de ville/emplacement/libellé sont des valeurs configurées à la section 6. `filter.cityName=["true"]` n&#39;est pas un exemple de ville significatif.
- La disponibilité décrit les résultats disponibles ; elle ne réserve pas de siège. Les filtres de session ne remplacent pas la visibilité ou la stratégie d’inscription.
- Il ne s’agit pas d’un point d’entrée de recherche de texte libre. N&#39;inventez pas un objet de requête imbriqué ou `q`.

### Erreurs et mises en garde

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Type d’enveloppe de corps ou de champ incorrect | 400 ou un filtre non appliqué ; ne dépend pas du rejet | &#x200B;1. Développeur : envoyez un objet plat avec des touches pointillées littérales et de vrais tableaux/booléens JSON. 2. Développeur : placez les commandes paging/include/sort dans l’URL et confirmez les types d’objet d’apprentissage renvoyés et le contexte du catalogue. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne répare un corps de forme incorrecte. |
| Types d’auteurs mixtes | 400 ; INCORRECT_FILTER | &#x200B;1. Développeur : envoyez uniquement des objets d’auteur internes ou externes dans une requête. 2. Développeur : utilisez les identifiants et les types renvoyés pour les métadonnées de l’auteur de l’objet d’apprentissage. 3. Auteur/Administrateur : confirmez le contenu créé prévu si aucun filtre d’auteur valide ne correspond. |
| Expression de libellé/balise avancée non valide | 400 ; entrée/filtre de diagnostic | &#x200B;1. Développeur : conservez au maximum 10 lignes AND et 20 valeurs OR par ligne et utilisez des chaînes/ID valides. 2. Administrateur : vérifiez les étiquettes de catalogue configurées et leur utilisation. 3. Auteur : confirmez les balises/étiquettes appliquées au contenu publié. |
| Ville, disponibilité ou plage non valide | 400 ; BAD_REQUEST ou INCORRECT_FIELD_VALUE | &#x200B;1. Développeur : obtenez des valeurs de ville/emplacement configurées ; utilisez uniquement les valeurs de disponibilité autorisées et les limites de plage valides. 2. Administrateur/Auteur : confirmez la configuration de l’instance/session et de l’emplacement pertinents. 3. Développeur : démarrez une nouvelle requête après avoir corrigé le filtre. |

### Tri de la pagination et inclusion

- **Pagination :** curseur. Omettez-le d’abord ; répétez l’opération avec le même POST et d’autres commandes tout en continuant. L’URL suivante ne remplace pas le corps du POST.
- **Tri :** valeurs de tri LO de l&#39;élève à partir du point de terminaison 1 ; tri réussi dans l&#39;URL. Pour les tris échéance/date d’inscription, définissez le sous-ensemble d’états d’élève requis dans le corps.
- **Inclure :** élève uniquement. Commencez sans inclure, ajoutez des instances, puis skills.skillLevel.skill. N&#39;utilisez pas de chemins loResources sur cette requête.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 4

**GET /learningObjects/isMemberOfVisibleCatalogues**

**Objectif :** vérifiez l&#39;appartenance au catalogue visible.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `ids` | Requête | Chaînes séparées par des virgules | Obligatoire | Non publié | ID de cours requis séparés par des virgules non vides ; 10 valeurs maximum envoyées, y compris les doublons. |

### Requête

Obtenir les ID de cours à partir de `GET /learningObjects?filter.loTypes=course`. Envoyez une liste séparée par des virgules, et non un tableau JSON dans l’URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Chaque ID de cours unique et correctement formé demandé est une clé. `true` indique l’appartenance à un catalogue visible par l’élève, y compris l’itinéraire de catalogue par défaut du compte. `false` ne couvre pas l&#39;abonnement, un cours manquant ou un cours en dehors du compte ; ce n&#39;est pas la preuve qu&#39;un cours n&#39;existe pas globalement. Les doublons sont réduits dans la sortie, mais la limite de l’ID soumis compte toujours les valeurs soumises.

Il ne s’agit pas d’une autorisation LO complète ou d’une vérification d’éligibilité à l’inscription. Un résultat positif n’établit pas de publication, de places disponibles, de délai ouvert, de conditions préalables, d’auto-inscription ou de droit rémunéré.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| ID manquants/vides ou syntaxe de requête incorrecte | 400 ; Paramètre manquant ou BAD_REQUEST | &#x200B;1. Développeur : fournissez des ID non vides sous forme d’ID publics séparés par des virgules, sans crochets, guillemets ni virgules doubles. 2. Développeur : utilisez les ID renvoyés par la liste des cours de l’élève. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne corrige une entrée manquante ou incorrecte. |
| Type d’objet d’apprentissage hors cours | 400 ; BAD_REQUEST | &#x200B;1. Développeur : supprimez les ID de programme d’apprentissage, de certification et d’assistance à la tâche de cet appel uniquement pour le cours. 2. Développeur : utilisez plutôt leurs workflows détaillés LO pris en charge. 3. Administrateur : vérifiez le partage de catalogue uniquement pour obtenir une identité de cours valide. |
| Plus de 10 identifiants soumis | 400 ; BAD_REQUEST | &#x200B;1. Développeur : divisez les demandes en lots d’au plus 10 valeurs soumises, y compris les doublons. 2. Développeur : conservez chaque demande ayant échoué en tant qu’erreur ; ne créez pas de fausse carte réussie. 3. Administrateur de l’intégration : aucune subvention supplémentaire n’augmente ce plafond de lot. |

Pour obtenir un faux résultat valide que vous devez examiner, **Administrateur** consulte Catalogues > Contenu, l&#39;état activé, le partage et le groupe de l&#39;élève test. L&#39;**auteur** vérifie la publication et les instances séparément ; l&#39;abonnement seul ne répond pas à ces questions.

### Tri de la pagination et inclusion

- **Pagination :** aucune ; limite de lot 10.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié pour l&#39;un ou l&#39;autre rôle ; la réponse est un mappage booléen direct. Rôle d’administrateur non pris en charge.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 5

**GET /learningObjects/{id}/relatedLO**

**Objectif :** récupérer l&#39;apprentissage associé.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `limit` | Requête | entier | Facultatif ; valeur par défaut `5` | Non publié | Il s’agit de la limite supérieure du nombre d’objets d’apprentissage associés renvoyés. |
| `id` | Chemin | chaîne | Obligatoire | Non publié | Mentionnez l’ID de l’objet d’apprentissage pour lequel les données sont demandées, qui est soumis aux autorisations nécessaires |
| `type` | Requête | chaîne | Facultatif ; `"recommendations"` par défaut ; autorisé : `recommendations`, `learningPrograms`, `sourceAlternateLOs` | Non publié | Type des objets d’apprentissage associés à récupérer. La recommandation renvoie les LO recommandés, tandis que les programmes d’apprentissage renvoient les programmes d’apprentissage associés |

### Récupérer l’apprentissage associé

Utilisez un ID d’objet d’apprentissage de la liste/des détails de l’objet d’apprentissage. Pour `sourceAlternateLOs`, la cible doit être un cours ou un programme d&#39;apprentissage.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### Modes de relation

| type | Signification | Distinction importante |
| --- | --- | --- |
| recommandations | Apprentissage associé recommandé ; par défaut | Les données de recommandation et la visibilité des élèves déterminent les candidats |
| les programmes d’apprentissage | Programmes d’apprentissage associés | Ce n’est pas un synonyme de classement par recommandation |
| sourceAlternateLO | Variantes visibles pouvant compléter l’objet d’apprentissage cible | Cibles du cours/programme d’apprentissage uniquement ; configuration, et non historique complet de l’élève |

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ajoutez `instances.badge` pour les définitions de badge configurées si nécessaire. Suivez l’objet d’apprentissage et les ID d’instance renvoyés ; un élément associé ne devient pas une inscription. `meta.count` peut dépasser le nombre renvoyé après l&#39;application de la limite, et aucun candidat visible ne peut renvoyer une liste de succès vide.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| ID source non valide ou valeur de type non prise en charge | 400 ; BAD_REQUEST ou FIELD_TYPE_INCORRECT | &#x200B;1. Développeur : redécouvrez l’objet d’apprentissage source et choisissez l’une des valeurs de type publiées. 2. Administrateur : confirmez l’accès au catalogue d’élèves/au public. 3. Auteur : confirmer la publication et la configuration parent/enfant ou apprentissage alternatif prévue. |
| Cible de certification ou d’assistance à la tâche pour les substituts sources | 400 ; BAD_REQUEST | &#x200B;1. Développeur : utilisez une cible de cours ou de programme d’apprentissage pour les objets d’apprentissage de remplacement source. 2. Auteur/Administrateur : confirmez qu’une autre relation d’achèvement a été configurée pour cette cible. 3. Développeur : ne déduisez pas l’achèvement alternatif à partir d’une liste de recommandations vide ou non liée. |
| Aucun résultat | 200 ; liste de données vide | &#x200B;1. Développeur : confirmez l’élève et le mode demandé, et distinguez une liste vide d’une erreur. 2. Administrateur : confirmez les recommandations pertinentes et le partage de catalogue. 3. Auteur : confirmez le contenu associé ou alternatif publié ; n’élargissez pas l’accès pour remplir une liste facultative. |

Utiliser un `limit` positif. Les modes Recommendations et programmes associés limitent les résultats à 10. Les variantes sources prennent en compte au maximum 50 candidats visibles ; aucun des deux modes ne fournit d’exportation de curseur.

### Tri de la pagination et inclusion

- **Pagination :** limite supérieure N, 5 par défaut. Aucune suite de curseur/décalage n’est publiée ; meta.count ne constitue pas la preuve d’une séquence de pages.
- **Tri :** aucun paramètre de tri ; utilisez l&#39;ordre renvoyé spécifique au mode.
- **Inclure :** élève uniquement. Commencez par les instances, puis les instances.badge ; utilisez les détails de l’objet d’apprentissage pour des besoins de contenu plus profonds.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 6

**GET /learningObjects/{loId}/applicableCertification**

**Objectif :** résoudre une certification applicable.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 70 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `loId` | Chemin | chaîne | Obligatoire | Non publié | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |

### Choisir l’ID racine

1. Récupérez la certification à l’aide du point de terminaison détaillé LO de l’élève.
2. Lire `data.attributes.rootCertificationId`. Utilisez cet ID de certification public renvoyé sans modification.
3. Appelez le point de terminaison de résolution avec le même contexte d’élève. Ne remplacez pas un ID d’instance/d’inscription et ne supposez pas que la dernière version est la racine.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

L’exemple montre la racine d’entrée et une version résolue différente. L’inscription non récurrente de l’élève dans la chaîne est considérée en premier, dans l’ordre de récurrence-version. Sinon, la dernière version de certification non récurrente et non supprimée est sélectionnée. L’objet d’apprentissage sélectionné doit toujours transmettre la visibilité de l’élève ; il ne s’agit pas d’une promesse inconditionnelle de renvoyer la dernière version publiée ou une ancienne version visible.

### Développer la certification résolue

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Le `data.id` principal de la réponse est l&#39;ID de certification résolu. Utilisez sa liaison `instances` pour une opération d&#39;instance ultérieure et `subLOs` pour identifier les cours constitutifs. N’utilisez pas l’ID racine comme s’il identifiait l’instance de la version renvoyée.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| ID incorrect, type incorrect ou certification non racine | 400 ; BAD_REQUEST ou diagnostic en entrée | &#x200B;1. Développeur : obtenez le rootCertificationId à partir des détails de la certification de l’élève et conservez le préfixe de certification. 2. Développeur : ne passez pas d’ID de cours, d’instance ou d’inscription. 3. Administrateur : confirmez la chaîne de certification prévue si la racine/version renvoyée n’est pas celle attendue. |
| Aucune certification applicable ou visible | 400 ; OBJECT_DOESNT_EXIST | &#x200B;1. Développeur : vérifiez l’élève et le compte connectés, puis redécouvrez la certification à l’aide de cet élève. 2. Administrateur : confirmez le partage de catalogue et la configuration de certification/version. 3. Auteur/Administrateur : confirmez le cycle de vie et le contenu disponible ; n’utilisez pas l’identité de l’administrateur comme paramètre personnalisé de l’élève. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; un objet d&#39;apprentissage applicable est résolu.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** élève uniquement. Commencez par les instances ; les sousLOs.instances peuvent identifier l’apprentissage constitutif. Lisez data.id comme version résolue, et non comme racine d’entrée.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 7

**GET /learningObjects/{loId}/instances/{loInstanceId}**

**Objectif :** récupérer une instance.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | `admin:read` | Aucun taux par opération publié |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Facultatif | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `loId` | Chemin | chaîne | Obligatoire | Obligatoire | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Chemin | chaîne | Obligatoire | Obligatoire | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |

### Sélectionner une instance de l’objet d’apprentissage

Obtenez `loId` et `loInstanceId` via `GET /learningObjects/{id}?include=instances`. Utilisez l&#39;ID d&#39;instance renvoyé complet plutôt qu&#39;un ID d&#39;inscription ou un numéro de planning approximatif.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

Cette réponse d&#39;instance raccourcie renvoie à ses modules, mais ne les développe pas. Dates/échéances écrites par Inspect, configuration des places et relations disponibles avant d’offrir un choix d’inscription. Une définition d&#39;instance n&#39;est pas une inscription d&#39;élève ou une réservation de place active.

### Développer les modules

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Résolvez `data.relationships.loResources.data[]` en `learningObjectResource`, puis la relation `resources` de chaque module avec `resource`. Pour récupérer un badge configuré, utilisez `include=badge`. Pour l&#39;inscription de l&#39;élève, le cas échéant, utilisez la relation `enrollment` du modèle d&#39;élève ; il ne s&#39;agit pas d&#39;une relation d&#39;administrateur. Le modèle d’instance décrit la liaison d’inscription pour les cours ; ne supposez pas que chaque type d’objet d’apprentissage possède la même liaison.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Paire objet d’apprentissage/instance mal formée ou non concordante | 400 ; BAD_REQUEST | &#x200B;1. Développeur : prenez les deux ID de la même réponse détaillée d’objet d’apprentissage et codez-les sans les modifier. 2. Développeur : ne remplacez pas un ID d’inscription utilisateur par loInstanceId. 3. Administrateur/Auteur : confirmez l’instance sélectionnée sous l’objet d’apprentissage prévu lorsqu’un ancien ID a été conservé. |
| L’élève ne peut pas voir l’objet d’apprentissage | 400 ; OBJECT_DOESNT_EXIST | &#x200B;1. Développeur : testez la découverte à l’aide de l’élève et du compte prévus. 2. Administrateur : confirmez le contenu/le partage du catalogue et l’appartenance au groupe. 3. Auteur : confirmez l’état publié/le cycle de vie et les instances prévues. |
| Données détaillées vides ou partielles | Une réponse réussie peut ne pas disposer d’une ressource d’instance utilisable | &#x200B;1. Développeur : inspectez les données et les diagnostics, et redécouvrez les instances actuelles. 2. Administrateur/Auteur : vérifiez si l’instance a été retirée, remplacée ou supprimée et sélectionnez l’instance disponible prévue. 3. Développeur : ne traitez pas HTTP 200 seul comme preuve qu’une instance peut être inscrite ou lancée. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; instance unique.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** les deux rôles prennent en charge les relations d&#39;instance applicables. Clean call, loResources, puis loResources.resources sont affichés. L’inscription des élèves reste réservée aux élèves.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 8

**GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions**

**Objectif :** récupérer les sessions en conflit.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `page[offset]` | Requête | entier | Facultatif ; valeur par défaut `0` | Non publié | Position de départ non négative ; 0 par défaut. Cette opération utilise la pagination décalée et non un curseur. |
| `page[limit]` | Requête | entier | Facultatif ; valeur par défaut `10` | Non publié | Format de page : utilisez 1 à 10, y compris lorsque include est absent. |
| `loId` | Chemin | chaîne | Obligatoire | Non publié | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Chemin | chaîne | Obligatoire | Non publié | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |

### Rechercher les sessions qui se chevauchent

Utilisez l’objet d’apprentissage et les ID d’instance sélectionnés dans les détails de l’objet d’apprentissage. Il s’agit d’une vérification contextuelle de l’élève ; elle ne réserve pas de place et n’inscrit pas l’élève.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Lisez les relations du conflit plutôt que d&#39;attendre le titre du cours ou l&#39;heure de la session comme attributs racine. `course` identifie le cours en conflit ; `rootLearningObject` peut identifier son programme d&#39;apprentissage ou un autre objet d&#39;apprentissage racine. Conservez la liaison d&#39;instance et de module spécifique lors de l&#39;affichage du conflit.

### Développer les détails du conflit

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Résolvez les ressources de contenu/livraison du module pour les informations de session applicables. Une liste vide réussie signifie qu’aucun conflit n’est renvoyé pour ce contexte de demande. Il ne s’agit pas d’une preuve de places disponibles, d’un droit payé ou d’éligibilité à l’inscription. Les données de conflit peuvent changer à mesure que les planifications et les inscriptions changent.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Paire LO/instance incorrecte ou cible d’assistance à la tâche | 400 ; BAD_REQUEST | &#x200B;1. Développeur : utilisez une instance du même objet d’apprentissage et n’envoyez pas de cible d’assistance à la tâche. 2. Administrateur/Auteur : inspectez l’instance de cours/programme prévue et son mappage de session. 3. Développeur : répétez la lecture avec les ID renvoyés corrigés. |
| Décalage négatif, limite ou inclusion non valide | 400 ; BAD_REQUEST, PAGE_LIMIT_OVER_MAX ou diagnostic de chemin de modèle | &#x200B;1. Développeur : commencez le décalage à 0, maintenez la limite de pages de 1 à 10 et utilisez les relations publiées. 2. Développeur : utilisez les mêmes commandes de rôle/instance et de pagination normales pour les demandes ultérieures. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne corrige une pagination négative ou un nom de relation non valide. |
| Échec de la récupération du conflit | Diagnostic d&#39;entrée/service ; liste de conflits non vide | &#x200B;1. Développeur : conservez l’état et les détails de la réponse nettoyée ; ne remplacez pas l’erreur sans conflit. 2. Administrateur/Auteur : vérifiez les sessions d’instance pertinentes si l’échec est spécifique à une instance configurée. 3. Développeur : fournissez des identifiants désinfectés et la réponse à la prise en charge si une lecture valide continue d’échouer. |

### Tri de la pagination et inclusion

- **Pagination :** décalage, 0 par défaut ; format de page par défaut/maximum 10. Suivez la ligne suivante lorsqu’elle est fournie, sinon avancez en fonction du format de page demandé et arrêtez-vous sur une page de terminal vide.
- **Tri :** aucun tri configurable n&#39;est publié ; ne dépend pas d&#39;un ordre personnalisé.
- **Inclure :** élève uniquement. Commencez par learningObjectResource, puis learningObjectResource.resources. course et courseInstance peuvent fournir le contexte correspondant.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 9

**GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback**

**Objectif :** récupérer le formulaire de retour d&#39;informations L1.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `loId` | Chemin | chaîne | Obligatoire | Non publié | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Chemin | chaîne | Obligatoire | Non publié | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |

### Récupérer le formulaire avant de soumettre des réponses

Utilisez le cours ou le programme d’apprentissage et ses ID d’instance sélectionnés dans les détails de l’objet d’apprentissage. Les commentaires doivent être activés pour l’instance. Un formulaire disponible n’est pas en soi autorisé à envoyer avant d’avoir terminé l’apprentissage requis.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

Lire `data.attributes.questions[]` directement. Il s&#39;agit d&#39;objets de question incorporés, et non d&#39;une relation nommée `questions`. Conserver chaque `questionId` et `questionType` renvoyés. Respectez `mandatory`, `rangeStart`, `rangeEnd` et `textMaxLength` lorsque ces champs sont renvoyés. L’exemple est un formulaire avec une question à échelle unique ; ne réutilisez pas cette question pour une instance avec un formulaire différent.

`showAutomatically` décrit le paramètre de présentation du retour d&#39;informations. L&#39;ID du formulaire ne remplace pas l&#39;ID d&#39;inscription de l&#39;élève utilisé par `POST /enrollments/{id}/l1Feedback`. Obtenez cet ID d&#39;inscription à partir de la liste/des détails d&#39;inscription des élèves.

### Configuration des commentaires dans l’interface utilisateur

1. **Administrateur :** inspectez le formulaire attribué à l&#39;instance de cours/programme d&#39;apprentissage spécifique.
2. Dans les comptes utilisant des formulaires réutilisables, vérifiez les **formulaires de retour d&#39;informations** et les paramètres de **retour d&#39;informations de l&#39;élève** du cours. Les instances existantes peuvent conserver le formulaire qui leur est attribué.
3. Dans l&#39;interface utilisateur de retour d&#39;informations existante, cochez **Paramètres > Retour d&#39;informations** et le paramètre Retour d&#39;informations L1 de l&#39;instance.
4. Pour un cours au sein d’un programme d’apprentissage, vérifiez la configuration de retour d’informations par cours du programme et le paramètre de retour d’informations par instance de cours ; l’un des boutons ne remplace pas l’autre.
5. **Développeur :** récupérez à nouveau le formulaire après les modifications de configuration avant de construire les réponses.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Les commentaires sont désactivés ou aucun formulaire utilisable n’est disponible | 400 ; OBJECT_DOESNT_EXIST ; Le retour d’informations n’est pas activé pour le learningObject demandé | &#x200B;1. Développeur : confirmez les ID de cours/programme et d’instance exacts. 2. Administrateur : activez/vérifiez les commentaires sur cette instance et vérifiez le formulaire attribué dans l’interface utilisateur de commentaires applicable. 3. Développeur : répétez ce GET avant de soumettre votre demande ; n’inventez pas de questions manquantes. |
| Type d’objet d’apprentissage non pris en charge ou paire non valide | 400 ; INCORRECT_FIELD_VALUE ou BAD_REQUEST | &#x200B;1. Développeur : utilisez un cours ou un programme d’apprentissage et une instance qui lui appartient. 2. Administrateur : vérifiez la formation et la sélection d’instances prévues. 3. Développeur : ne déduisez pas la prise en charge de l’API de certification à partir d’une fonctionnalité de commentaires proposée ailleurs dans l’interface utilisateur. |
| L’élève ne peut pas récupérer l’objet d’apprentissage | 400 ; OBJECT_DOESNT_EXIST | &#x200B;1. Développeur : utilisez l’élève prévu et corrigez la région/le compte. 2. Administrateur : cochez partage de catalogue/audience. 3. Auteur : confirmer la publication et les instances prévues. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; un formulaire.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié pour l&#39;un ou l&#39;autre rôle. Lisez les questions en tant qu’attributs et utilisez le point d’entrée de soumission de retour distinct pour les réponses.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 10

**POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**Objectif :** actualiser la fin adaptative.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 10 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `loId` | Chemin | chaîne | Obligatoire | Non publié | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Chemin | chaîne | Obligatoire | Non publié | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |

### Utiliser uniquement pour l’apprentissage adaptatif éligible

Cette action annule l’accomplissement de l’élève connecté dans un **cours adaptatif ou programme d’apprentissage adaptatif**. Cela efface le résultat d’achèvement et de réussite pour cette instance. Pour un cours, il renvoie également les inscriptions de module inactives de l’élève à un état actif ou en attente, envoie une notification de progression et déclenche l’annulation de toute autre achèvement qui en dépendait. Il ne s’agit pas d’une commande de lecture, de marquage complet générique, de réinitialisation de module ou d’actualisation du cache.

**Autorisation :** `learner:write`. **Corps :** aucun. **Types d&#39;objet d&#39;apprentissage pris en charge :** `course` et `learningProgram` avec le prérequis de contenu adaptatif.

### Conditions préalables

1. **Administrateur/Auteur :** confirmez que la cible est l&#39;apprentissage adaptatif configuré pour l&#39;élève du test ; ne modifiez pas la configuration de cours sans rapport simplement pour rendre cet appel disponible.
2. **Développeur :** obtenez les ID d’objet d’apprentissage/d’instance à partir des détails de l’objet d’apprentissage de l’élève et confirmez l’inscription actuelle via `GET /enrollments` ou ses détails.
3. L’élève doit être inscrit et terminé dans l’instance concernée. Pour un cours, les modules obligatoires applicables doivent exister pour cet élève.
4. L’éligibilité à l’actualisation de l’achèvement est vérifiée avant la modification. Un enregistrement terminé ne rend pas automatiquement chaque demande d’actualisation éligible.
5. Utilisez un compte de test et une confirmation délibérée de l&#39;élève, car l&#39;action modifie la progression de l&#39;apprentissage.

### Demande et réponse

Remplacez les deux ID par le cours adaptatif prévu et son instance. Laissez le corps vide.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Pour un programme d’apprentissage, utilisez ses propres objets d’apprentissage et ID d’instance :

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Confirmer le résultat

1. Lisez à nouveau la même inscription d&#39;élève, en utilisant l&#39;ID d&#39;inscription obtenu avant la modification, sauf si la réponse/découverte identifie une autre inscription actuelle.
2. Inspect `state`, `dateCompleted`, `progressPercent` et les niveaux de module applicables, pas seulement le statut HTTP.
3. Lisez à nouveau les détails de l’objet d’apprentissage/de l’instance pour le contenu applicable de l’élève. Actualisez toute vue d’application affichant l’apprentissage terminé.
4. Ne promettez pas que les badges ou tous les rapports en aval restent inchangés. L’action envoie une notification de progression et annule toute autre fin qui dépendait de cette fin. Passez en revue le workflow de l’élève prévu avec l’administrateur avant utilisation.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Non inscrit | 400 ; errorId ERROR_NOT_ENROLLED lors du renvoi | &#x200B;1. Développeur : récupérez l’inscription actuelle de l’élève et vérifiez à la fois l’objet d’apprentissage et les ID d’instance. 2. Administrateur : inspectez l’élève sous le cours/programme cible et l’instance sélectionnée. 3. Développeur : utilisez le contexte d’inscription réel ; n’ajoutez pas un autre ID utilisateur à cette opération en auto-seule. |
| Non terminé | 400 ; errorId ERROR_NOT_COMPLETED lors du renvoi | &#x200B;1. Développeur : lisez l’état/la date d’inscription Terminé avant d’appeler refresh. 2. Administrateur : inspectez l’enregistrement d’achèvement de l’élève et l’instance sélectionnée. 3. Développeur : n’utilisez pas refreshCompletion pour marquer l’apprentissage incomplet comme terminé. |
| Non éligible pour l’actualisation de l’achèvement | 400 ; errorId ERROR_NOT_ELIGIBLE_FOR_ROLLBACK renvoyé | &#x200B;1. Développeur : arrêtez les tentatives automatiques et relisez l’inscription/le contenu de l’élève. 2. Administrateur/Auteur : inspectez la configuration adaptative et les exigences d’achèvement applicables. 3. Développeur : demandez une actualisation uniquement via le workflow éligible prévu. Cela ne remplace pas les règles d’apprentissage. |
| Cible non adaptative ou non valide | 400 ; un cours ou un programme d&#39;apprentissage qui n&#39;est pas adaptatif renvoie le titre `An internal error occurred` | &#x200B;1. Développeur : confirmez le type d’ID public et que l’instance lui appartient. 2. Administrateur/Auteur : vérifiez que le contenu prévu est adaptatif. 3. Développeur : ne remplacez pas un cours, une certification ou une assistance à la tâche ordinaire. |

L&#39;état est 400 pour ces catégories d&#39;échec public, mais un nom en amont peut apparaître dans `errorId` plutôt que dans `code`. Une demande rejetée peut également porter le titre `An internal error occurred`. Il faut donc la faire correspondre à l&#39;état HTTP, `title` et `source.info`, et non au nom en majuscules. Utilisez la réponse complète, comme expliqué à la section 39.

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. La réponse réussie est vide ; utilisez ensuite les GET d’inscription/de détail.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 11

**GET /learningObjects/{loId}/instances/{loInstanceId}/summary**

**Objectif :** récupérer un résumé d&#39;instance.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 80 tr/min |
| Administrateur | `admin:read` | Aucun taux par opération publié |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `loId` | Chemin | chaîne | Obligatoire | Obligatoire | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Chemin | chaîne | Obligatoire | Obligatoire | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |
| `excludeCompletionCount` | Requête | booléen | Facultatif | Non publié | Exclure ou non le décompte d&#39;achèvement dans le résumé de l&#39;instance de niveau de participation peut améliorer les performances |

### Récupérer les nombres d&#39;une instance

Utilisez un ID d’instance renvoyé par les détails de l’objet d’apprentissage, et non un ID d’inscription.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

Le résumé fournit des informations au niveau de l&#39;instance. L’applicabilité des champs varie selon le type d’objet d’apprentissage et la configuration disponible. Une limite/un nombre de places n’est pas une réservation ou une garantie qu’une inscription ultérieure réussit. Conservez l’ID d’instance réel dans les détails de l’objet d’apprentissage pour les autres opérations d’instance ; un ID d’enregistrement de résumé n’est pas une inscription ou un identifiant d’instance à construire vous-même.

### Option Nombre d’achèvements de l’élève

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount` est un paramètre d&#39;élève. Le nombre d&#39;omissions d&#39;achèvement est différent de zéro achèvement. Il n’est pas publié en tant que contrôle de requête d’administrateur.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Identifiants LO/instance incorrects | Résultat détaillé de 400 ou inutilisable | &#x200B;1. Développeur : redécouvrez l’instance sous l’objet d’apprentissage prévu ; conservez les deux ID complets. 2. Administrateur/Auteur : inspectez l’instance et le cycle de vie sélectionnés si un identifiant plus ancien ne se résout plus. 3. Développeur : inspectez les données et les diagnostics au lieu de remplacer une erreur par zéro. |
| Accès de l’élève ou contenu non disponible | Diagnostic manquant/accessible ou aucun résumé utilisable | &#x200B;1. Développeur : vérifiez le contexte de l’élève et l’hôte régional. 2. Administrateur : vérifiez le catalogue/l’audience et l’instance sélectionnée. 3. Auteur : confirmez le cycle de vie du contenu le cas échéant ; ne traitez pas un résumé non disponible comme une capacité active. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; un résumé.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Les nombres sont des attributs, pas des relations à développer. Utilisez les détails d’objet d’apprentissage/d’instance pour les ressources liées.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 12

**GET /preview/learningObjects**

**Objectif :** récupérer les métadonnées d&#39;aperçu par lots.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `ids` | Requête | Chaînes séparées par des virgules | Obligatoire | Non publié | ID d’objet d’apprentissage public séparés par des virgules obligatoires ; 100 ID maximum soumis. Aucune pagination ni inclusion. |

### Récupérer des métadonnées légères pour les objets d’apprentissage connus

Obtenez des ID d’objet d’apprentissage publics via l’élève `GET /learningObjects`. Cette opération n’est pas un aperçu du lecteur de contenu, un aperçu de création ou une exportation de brouillon sans restriction.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

Le modèle d&#39;aperçu contient des attributs légers `imageUrl`, `catalogLabels` et `localizedMetadata`. Conservez l’ID LO d’entrée pour les opérations de détail, d’instance ou d’inscription d’objet d’apprentissage. Ne remplacez pas un ID de ressource d’aperçu.

Le lot accepte au maximum **100 identifiants LO envoyés**. La description des ID génériques de la référence API indique 10 ; cette opération d’aperçu a sa propre limite de 100 ID. L&#39;exemple montre comment conserver un lot de petite taille. Les enregistrements invisibles ou indisponibles peuvent être omis d&#39;un résultat de lot, il est donc préférable de comparer les enregistrements retournés avec le jeu demandé plutôt que d&#39;utiliser la position de la baie.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| ID manquants, ID mal formés ou lot excessif | 400 ; paramètre obligatoire ou diagnostic BAD_REQUEST | &#x200B;1. Développeur : fournissez des ID LO publics valides séparés par des virgules, jusqu’à 100 valeurs soumises. 2. Développeur : supprimez les crochets, les guillemets, les jetons vides et les identifiants JSON d’une autre famille de ressources. 3. Administrateur/Auteur : aucun paramètre d’interface utilisateur ne corrige un lot mal formé ou trop volumineux. |
| Moins d’enregistrements d’aperçu que demandé | 200 ; liste de données raccourcie | &#x200B;1. Développeur : conservez les identifiants LO d’origine et vérifiez l’accès via la découverte/les détails de l’élève. 2. Administrateur : vérifiez le partage de catalogue et le public d’élèves. 3. Auteur : vérifiez la publication/le cycle de vie le cas échéant ; ne supposez pas qu’un aperçu manquant prouve la suppression globale. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; lots d&#39;ID uniquement, maximum 100. N’ajoutez pas de contrôles de curseur/décalage/page.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Les métadonnées de prévisualisation n’ont pas d’extension de relation dans ce workflow.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 13

**GET /preview/learningObjects/{id}**

**Objectif :** récupérer les métadonnées d&#39;aperçu.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | `admin:read` | Aucun taux par opération publié |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Obligatoire | Mentionnez l’ID de l’objet d’apprentissage pour lequel les données sont demandées, qui est soumis aux autorisations nécessaires |

### Requête

Utilisez un ID d’objet d’apprentissage à partir de la découverte d’objet d’apprentissage autorisée. Le chemin accepte l’ID d’objet d’apprentissage, pas un identifiant de ressource d’aperçu.

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

Lire les métadonnées de présentation allégées. Pour les paramètres d’inscription, les instances, les modules, les relations de compétence ou la progression des élèves, utilisez l’objet d’apprentissage, l’instance et les opérations d’inscription correspondants. La disponibilité de l’aperçu ne prouve pas qu’un élève peut inscrire ou lancer l’élément.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| ID LO incorrect | 400 ; BAD_REQUEST | &#x200B;1. Développeur : utilisez un ID d’objet d’apprentissage public renvoyé par la liste des objets d’apprentissage autorisés correspondante. 2. Développeur : n’utilisez pas d’ID d’instance, d’inscription ou de ressource d’aperçu. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne répare le format d’entrée. |
| Cible d&#39;élève inconnue ou invisible | 400 ; OBJECT_DOESNT_EXIST, ou données de réponse indisponibles | &#x200B;1. Développeur : redécouvrez l’objet d’apprentissage avec le jeton d’élève prévu et inspectez les données de réponse. 2. Administrateur : cochez audience/partage du catalogue. 3. Auteur : vérifiez la publication/le cycle de vie ; le point de terminaison des métadonnées n’est pas une solution de contournement de l’aperçu du brouillon. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; un enregistrement de métadonnées d&#39;aperçu.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Utilisez les détails de l’objet d’apprentissage pour récupérer les relations prises en charge.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 14

**GET /recommandations**

**Objectif :** récupérer les recommandations des élèves.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 25 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `page[cursor]` | Requête | chaîne | Facultatif | Non publié | Suite renvoyée par la demande précédente. Ignorer sur la première demande ; conserver le rôle, les filtres, le tri et l’inclusion inchangés. |
| `page[limit]` | Requête | entier | Facultatif ; valeur par défaut `10` | Non publié | Format de page : 10 par défaut ; 10 maximum avec une inclusion non vide et 100 sans inclusion. Utilisez 10 dans les exemples. |
| `filter.recType` | Requête | chaîne | Facultatif ; `"standard"` par défaut ; autorisé : `standard`, `announcement`, `skill_interest`, `peer_group`, `multi_skill_interest` | Non publié | Filtre qui autorise différents types de recommandations |
| `filter.loTypes` | Requête | Chaînes séparées par des virgules | Facultatif ; `"course"` par défaut ; autorisé : `course`, `learningProgram`, `certification`, `jobAid` | Non publié | Choisissez le filtre en fonction du type d’objet d’apprentissage. |
| `strip` | Requête | entier | Facultatif ; valeur par défaut `1` | Non publié | Mentionnez la valeur de la bande entre 1 et 5 pour obtenir la recommandation de la bande correspondante |

### Récupérer les recommandations de l’élève

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

Lisez `data[].attributes.reason` pour le texte du motif fourni et `relationships.learningObject.data` pour l’ID d’objet d’apprentissage recommandé. Un ID de recommandation n’est pas un ID d’objet d’apprentissage ou une inscription. La liste renvoyée est un contexte d&#39;élève et non un inventaire administratif.

### Modes de recommandation

| filter.recType | Utilisation |
| --- | --- |
| standard | Recommandations standard ; par défaut |
| annonce | Recommandations relatives aux annonces |
| skill_interest | Recommandations basées sur les compétences et les intérêts |
| peer_group | Recommandations basées sur des groupes de pairs |
| multi_skill_interest | Recommandations d’intérêt pour les compétences par bande ; choisissez la bande 1 à 5 |

Le type d&#39;objet d&#39;apprentissage par défaut est `course`. Utilisez les types autorisés dans la table de paramètres. `strip` est défini par défaut sur 1 ; ne le modifiez pas pour continuer dans une bande. Les intérêts pertinents, les annonces, les données de recommandation et la visibilité des élèves déterminent les résultats disponibles. Une liste vide réussie n’est pas une instruction pour exposer au contenu d’un autre élève.

### Développer l’objet d’apprentissage recommandé

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Faites correspondre chaque liaison LO par `(learningObject,id)` dans inclus, puis inspectez ses instances. La recommandation n’établit pas d’auto-inscription, de siège disponible, de conditions préalables remplies ni d’accès payant.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Type de recommandation/objet d&#39;apprentissage inconnu ou bande non valide | 400 ; FIELD_TYPE_INCORRECT ou BAD_REQUEST | &#x200B;1. Développeur : utilisez uniquement les valeurs de mode et d’objet d’apprentissage publiées ; pour multi_skill_interest, sélectionnez les bandes 1 à 5. 2. Développeur : redémarrez la demande lors du changement de mode ou de bande au lieu de réutiliser un ancien curseur. 3. Administrateur : inspectez les paramètres de recommandation/d’intérêt pertinents uniquement après que les valeurs de demande sont correctes. |
| Page trop grande ou expansion non valide | 400 ; PAGE_LIMIT_OVER_MAX ou diagnostic de chemin de modèle | &#x200B;1. Développeur : réduisez le format de page à 10 lors de l’utilisation de l’option inclure. 2. Développeur : commencez par learningObject, puis learningObject.instances. 3. Auteur/Administrateur : vérifiez le contenu publié configuré si un objet d’apprentissage lié valide n’est pas disponible. |
| Liste de recommandations vide | 200 ; liste de données vide | &#x200B;1. Développeur : confirmez l’élève connecté, le mode, les types d’objet d’apprentissage et la suite. 2. Administrateur : vérifiez la configuration de l’annonce/des intérêts/des recommandations concernée. 3. Auteur : confirmez le contenu publié et les métadonnées applicables ; une liste de recommandations facultatives vide n’est pas une raison de contourner la visibilité. |

### Tri de la pagination et inclusion

- **Pagination :** curseur. Omettez d’abord le curseur ; conservez les types recType, LO, strip, include et le format de page inchangé. Les curseurs ne sont pas des points de contrôle de synchronisation.
- **Tri :** aucun paramètre de tri n&#39;est publié ; utilisez l&#39;ordre de recommandation.
- **Inclure :** élève uniquement. Commencez par learningObject, puis learningObject.instances ; analysez les ID racine de recommandation séparément des ID objet d’apprentissage.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 15

**POST /learningObjects/{id}/signet**

**Objectif :** ajoutez un signet d&#39;objet d&#39;apprentissage.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | Mentionnez l’ID de l’objet d’apprentissage pour lequel les données sont demandées, qui est soumis aux autorisations nécessaires |

### Ajouter un signet LO personnel

**Autorisation :** `learner:read`, bien qu&#39;il s&#39;agisse d&#39;un POST de modification des données. **Corps :** aucun. Obtenez l’ID d’objet d’apprentissage auprès de la découverte/des détails de l’objet d’apprentissage de l’élève. Ce signet concerne l’objet d’apprentissage, et non une rubrique dans le lecteur de contenu.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### Confirmer le signet

1. Récupérez le même objet d&#39;apprentissage à l&#39;aide du même jeton d&#39;élève et inspectez `attributes.isBookmarked` une fois renvoyé.
2. Vous pouvez également répertorier les signets de l’appelant et rechercher l’ID d’objet d’apprentissage exact :

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. Suivre la suite si nécessaire. Ne combinez pas le filtre de signet avec les filtres de catalogue, d’état de l’élève, de compétence, de balise, de prix, de langue, d’ID ou d’autres filtres de recherche.
4. Si la lecture omet un attribut de signet, n’interprétez pas cette omission comme fausse ; utilisez la liste de signets prise en charge.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Identité incorrecte ou attribution manquante | 401 ou diagnostic d’autorisation | &#x200B;1. Développeur : utilisez le jeton d’élève prévu, pas un jeton d’administrateur ou un jeton d’utilisateur partagé. 2. Administrateur de l’intégration : vérifiez l’autorisation Lecture pour les élèves dans Applications et la région Compte. 3. Administrateur/Auteur : les paramètres du catalogue ou du cours ne réparent pas un jeton non valide. |
| Identifiant LO mal formé ou inutilisable | 400 ; diagnostic d&#39;entrée/service | &#x200B;1. Développeur : sélectionnez un ID d’objet d’apprentissage public renvoyé par la découverte de l’élève et conservez son préfixe. 2. Administrateur : cochez la case partage/audience si l’élève ne peut pas découvrir l’élément. 3. Auteur : vérifiez la publication/le cycle de vie, le cas échéant ; ne créez pas d’ID. |

La liste des succès générés par la référence API affiche 200, mais cette opération renvoie 201 sans corps de ressource. Ne nécessite pas de fichier JSON ou de résultat d’inscription. Après un délai d’expiration, lisez l’état du signet avant de décider de répéter l’action.

### Tri de la pagination et inclusion

- **Pagination :** aucune dans le POST ; la liste de signets distincte utilise la suite du curseur.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié en écriture. Utilisez ensuite les détails LO ou la liste de signets prise en charge.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 16

**DELETE /learningObjects/{id}/signet**

**Objectif :** supprimer un signet d&#39;objet d&#39;apprentissage.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | Mentionnez l’ID de l’objet d’apprentissage pour lequel les données sont demandées, qui est soumis aux autorisations nécessaires |

### Suppression d’un signet LO personnel

**Autorisation :** `learner:read`. **Corps :** aucun. Utilisez un ID d’objet d’apprentissage découvert pour le même élève, par exemple à partir de la liste de signets de l’appelant.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

L’état Réussite est 201 même pour la suppression du signet ; cela ne signifie pas qu’un objet d’apprentissage a été créé. Aucun corps de ressource JSON n’est requis. La liste 200 générée par la référence API ne décrit pas cette réponse 201 vide.

### Confirmer la suppression

1. Lisez l’objet d’apprentissage dans le même contexte d’élève et inspectez `isBookmarked` s’il est présent.
2. Lisez `GET /learningObjects?filter.bookmarks=true&page[limit]=10` et suivez la suite pour confirmer que l&#39;ID prévu n&#39;est plus répertorié.
3. Ne traitez pas une demande de liste de signets qui a échoué comme une liste vide réussie. Gardez l’erreur distincte.
4. La suppression d’un signet ne désinscrit pas l’élève, ne supprime pas l’objet d’apprentissage ni ne réinitialise la progression.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Contexte incorrect ou identifiant non valide | Autorisation ou diagnostic 400 entrées | &#x200B;1. Développeur : conservez le contexte de l’élève et l’ID d’objet d’apprentissage exact, et non un identifiant d’inscription ou de rubrique du lecteur. 2. Administrateur de l’intégration : vérifiez que l’autorisation Lecture de l’élève échoue uniquement. 3. Administrateur/Auteur : vérifiez l’audience/la publication si l’objet d’apprentissage ne peut pas être découvert ; aucune modification de l’interface utilisateur ne corrige une entrée incorrecte. |
| Délai d’expiration ou résultat d’écriture ambigu | Pas de réponse finale fiable | &#x200B;1. Développeur : lisez l’état actuel du signet avant de répéter le DELETE. 2. Développeur : vérifiez le même élève et l’ID d’objet d’apprentissage exact dans la liste des signets. 3. Administrateur : ne désinscrivez pas et ne supprimez pas le contenu pour remplacer la suppression des signets. |

### Tri de la pagination et inclusion

- **Pagination :** aucune dans le DELETE.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Utilisez les lectures LO des élèves prises en charge pour confirmer l’état du signet.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 17

**PATCH /learningObjects/{id}/loResources/{loResourceId}**

**Objectif :** lier une URL d&#39;envoi d&#39;activité.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Objet de module JSON:API-style requis avec les données correspondantes data.id, type=learningObjectResource et attributes.submissionUrl.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | Mentionnez l’ID learningObject pour lequel l’envoi de fichier est requis |
| `loResourceId` | Chemin | chaîne | Obligatoire | Non publié | ID de ressource de module/objet d’apprentissage à partir des détails de l’objet d’apprentissage avec include=instances.loResources. Il ne s’agit pas d’un ID de ressource de contenu. |
| `body` | Body | Objet JSON | Obligatoire | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Préparer la soumission d&#39;activité

**Autorisation :** `learner:write`. Ce PATCH lie une URL d&#39;envoi à un module d&#39;activité de cours. Il ne télécharge pas les octets et n’approuve pas l’envoi.

1. **Développeur :** obtenez l’ID de cours à partir de la découverte de l’objet d’apprentissage de l’élève et l’ID de module exact à partir des détails de l’objet d’apprentissage avec `include=instances.loResources`. Sélectionnez le module dans l’instance de cours auquel l’élève est inscrit.
2. **Auteur :** confirmez que le module/la session d&#39;activité autorise l&#39;envoi de fichiers. La session doit avoir démarré lorsqu&#39;une heure de début s&#39;applique.
3. **Développeur :** terminez le processus de chargement de fichiers pris en charge et conservez l&#39;URL obtenue. Les points de terminaison de téléchargement tels que `/uploadInfo` et `/uploadSignature` sont documentés séparément dans la [référence API régionale](#test-in-the-swagger-api-reference).
4. Remplacez `course:77341`, l’ID de ressource LO complet et l’exemple d’URL ci-dessous. L’exemple d’hôte est un espace réservé, pas une promesse qu’une URL externe arbitraire sera acceptée.

### Requête

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id` doit être égal à `loResourceId` du chemin. Utilisez `type=learningObjectResource` et uniquement `attributes.submissionUrl` pour cette action. Ne copiez pas les indicateurs, l&#39;achèvement, l&#39;approbation, les informations sur les tentatives ou la réponse complète du module dans le corps.

### Réponse et confirmation

```http
HTTP/1.1 200 OK
```

Le corps de succès est vide, bien que la référence répertorie un modèle de réponse objet d’apprentissage-ressource.

1. Lisez à nouveau les détails de l’objet d’apprentissage/de l’instance avec l’extension de module sélectionnée, par exemple `include=instances.loResources`.
2. Résoudre le même ID de module et inspecter les champs URL/état/date de soumission renvoyés, le cas échéant.
3. Ne mettez pas la soumission sur le même pied que l’approbation, le statut réussi ou la fin du cours. Vérifiez séparément la progression du module/de l’inscription de l’élève.
4. Après un délai d&#39;expiration, inspectez l&#39;état de soumission avant de répéter l&#39;écriture.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Incohérence d’identité entre le chemin d’accès, le corps et le module | 400 ; BAD_REQUEST ; loResourceIds ne correspond pas ou loResource n&#39;appartient pas à lo | &#x200B;1. Développeur : utilisez l’ID learningObjectResource de l’instance sélectionnée et définissez data.id sur la valeur du chemin. 2. Développeur : ne remplacez pas un ID de niveau ou de ressource de contenu. 3. Auteur/Administrateur : confirmez que le module appartient toujours au cours/à l’instance prévu si le contenu a été remplacé. |
| Non inscrit au cours/à l’instance | 400 ; BAD_REQUEST ; Inscription introuvable | &#x200B;1. Développeur : récupérez l&#39;inscription actuelle de l&#39;élève et vérifiez l&#39;instance de module. 2. Administrateur : inspectez Cours > cours sélectionné > Élèves et l’instance sélectionnée. 3. Développeur : utilisez le contexte du module inscrit ; la visibilité seule n’est pas l’inscription. |
| Envoi non autorisé ou session non démarrée | 400 ; BAD_REQUEST | &#x200B;1. Développeur : inspectez la durée et les paramètres d’envoi du module/de la session retournés. 2. Auteur : vérifiez le type de module d&#39;activité et la configuration de soumission. 3. Administrateur/Auteur : confirmez l’heure de début de l’instance/de la session sélectionnée ; ne contournez pas la règle de synchronisation. |

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié sur ce PATCH. Récupérez ensuite l’état du module via les détails LO/instance pris en charge.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 18

**GET /enrollments**

**Objectif :** répertorier les inscriptions des élèves.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 38 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `page[cursor]` | Requête | chaîne | Facultatif | Non publié | Suite renvoyée par la demande précédente. Ignorer sur la première demande ; conserver le rôle, les filtres, le tri et l’inclusion inchangés. |
| `page[limit]` | Requête | entier | Facultatif ; valeur par défaut `10` | Non publié | Format de page : 10 par défaut ; 10 maximum avec une inclusion non vide et 100 sans inclusion. Utilisez 10 dans les exemples. |
| `filter.loTypes` | Requête | Chaînes séparées par des virgules | Facultatif ; `"course"` par défaut ; autorisé : `course`, `learningProgram`, `jobAid`, `certification` | Non publié | Choisissez le filtre en fonction du type d’objet d’apprentissage. |
| `filter.states` | Requête | chaîne | Facultatif ; autorisé : `active` | Non publié | Sélectionnez Actif pour obtenir uniquement les inscriptions actives |
| `filter.hasDeadline` | Requête | booléen | Facultatif | Non publié | Sélectionnez uniquement les inscriptions avec des échéances. Non applicable aux assistances à la tâche |
| `filter.completed` | Requête | booléen | Facultatif | Non publié | Filtrez les inscriptions en fonction de l’état d’achèvement. Non applicable aux assistances à la tâche |
| `includeHierarchicalEnrollments` | Requête | booléen | Facultatif ; valeur par défaut `false` | Non publié | Inclut les inscriptions de sous-objets d’apprentissage en réponse uniquement si les sous-objets d’apprentissage sont inscrits en premier. |
| `includeMultiInstanceEnrollments` | Requête | booléen | Facultatif ; valeur par défaut `false` | Non publié | Lorsque `true`, la liste renvoie également les inscriptions supplémentaires de l&#39;élève dans d&#39;autres instances d&#39;un cours (inscription à plusieurs instances). Cela s&#39;applique aux inscriptions au cours, donc `filter.loTypes` doit inclure `course`. Cela n&#39;a aucun effet lorsque `ids` est fourni. |
| `ids` | Requête | Chaînes séparées par des virgules | Facultatif | Non publié | Au maximum 10 ID publics pour cette ressource. Recherche directe ; ne la combinez pas avec un exemple de recherche filtrée et ne dépendez pas de la pagination ordinaire. |
| `sort` | Requête | chaîne | Facultatif ; `"dateEnrolled"` par défaut ; autorisé : `dateEnrolled`, `-dateEnrolled`, `dueDate` | Non publié | Choisissez le type de tri à appliquer aux résultats. Le tri basé sur le score de recommandation ne s’applique qu’aux objets d’apprentissage compatibles PRL |

### Répertorier les inscriptions de l’élève connecté

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Le point d’entrée résout l’élève actuel ; il n’accepte pas d’utilisateur cible. `filter.loTypes` étant défini par défaut sur `course`, définissez les types LO souhaités plutôt que d&#39;assumer une transcription complète en nature croisée.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtres et ID

- `filter.states=active` sélectionne les inscriptions actives au cours ; ne le traitez pas comme un filtre de nom d&#39;état générique pour chaque type d&#39;objet d&#39;apprentissage.
- `filter.hasDeadline` et `filter.completed` s&#39;appliquent aux inscriptions pertinentes et non à l&#39;historique des assistances à la tâche.
- `includeHierarchicalEnrollments` est défini par défaut sur false. La liste par défaut omet les cours liés au programme d’apprentissage ou aux inscriptions à la certification de l’élève. Si vous la définissez sur true, seules les inscriptions à des cours qui existent pour une autre raison, telle qu&#39;une inscription indépendante, sont affichées. Cela exclut toujours les inscriptions qui ont été créées uniquement via le programme ou la certification parent. Elle ne crée pas d’inscriptions et ne renvoie pas une sous-arborescence d’objet d’apprentissage complète.
- `includeMultiInstanceEnrollments` est défini par défaut sur false. Sans cela, une liste de cours retourne uniquement l&#39;inscription principale pour chaque cours. Envoyez `includeMultiInstanceEnrollments=true` avec `filter.loTypes` qui inclut `course` pour recevoir également les inscriptions d’instance supplémentaire de l’élève. Ce paramètre est disponible uniquement dans la liste des élèves.
- `ids` accepte au maximum 10 ID d&#39;inscription et utilise la recherche directe. Utilisez les ID réels renvoyés pour l’appelant ; cela n’autorise pas les enregistrements d’un autre élève.

### Ajouter des relations

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lire `data[].id` comme ID d&#39;inscription. Résolvez `learningObject` dans l’objet d’apprentissage, `loInstance` dans l’instance réelle et `loResourceGrades` dans les résultats de l’élève. La liste de cours par défaut renvoie uniquement les inscriptions principales. Pour inclure des inscriptions d&#39;instance supplémentaire dans la liste des élèves, envoyez `includeMultiInstanceEnrollments=true` avec `filter.loTypes` qui inclut `course`. Vous pouvez également conserver les ID d’inscription renvoyés par les actions d’inscription individuelles et récupérer ces enregistrements par ID.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Format d’ID d’inscription non valide ou ID excessifs | 400 ; BAD_REQUEST | &#x200B;1. Développeur : utilisez au maximum 10 ID d’inscription exacts obtenus à partir de cette liste d’élèves. 2. Développeur : ne transmettez pas d’ID d’objet d’apprentissage ou d’instance aux ID. 3. Administrateur : aucun changement d’audience ou de cours ne répare une forme d’identifiant non valide. |
| Filtre, page ou inclusion non valide | 400 ; FIELD_TYPE_INCORRECT, BAD_REQUEST, PAGE_LIMIT_OVER_MAX ou diagnostic de chemin de modèle | &#x200B;1. Développeur : utilisez uniquement les valeurs de filtre publiées et la taille de page 10 lors du développement des relations. 2. Développeur : commencez sans inclure, puis ajoutez learningObject ou loInstance. 3. Administrateur de l’intégration : vérifiez les autorisations uniquement si la réponse indique séparément l’échec de l’autorisation. |
| Inscription attendue manquante | 200 ; aucun enregistrement renvoyé correspondant ou liste vide | &#x200B;1. Développeur : confirmez le jeton d’élève, les types d’objet d’apprentissage demandés et continuez. 2. Administrateur : inspectez l’élève dans le cadre du cours/programme/certification et de l’instance réels. 3. Auteur/Administrateur : consultez le contexte de retrait/cycle de vie et d’inscription hiérarchique ; ne déduisez pas une suppression globale ou une fin d’omission. |

### Tri de la pagination et inclusion

- **Pagination :** curseur, première requête sans curseur ; conservation des types d&#39;objet d&#39;apprentissage, des filtres, du tri et de l&#39;inclusion. La recherche d’ID n’utilise pas la pagination normale.
- **Tri :** dateEnrolled par défaut ; -dateEnrolled et dueDate sont les alternatives publiées.
- **Inclure :** élève uniquement. Commencez par learningObject ou loInstance ; utilisez loResourceGrades.loResource pour les résultats de module et learnerBadge.model pour un badge Earned applicable.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 19

**POST /enrollments**

**Objectif :** inscrire l’élève actuel.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun corps pour l&#39;inscription au cours/à la certification/à l&#39;assistance à la tâche ou au programme non flexible ordinaire. Un mappage d’inscription plat facultatif est pris en charge pour un programme d’apprentissage flexible.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `loId` | Requête | chaîne | Obligatoire | Non publié | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Requête | chaîne | Obligatoire | Non publié | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |
| `allowMultiEnrollment` | Requête | booléen | Facultatif ; valeur par défaut `true` | Non publié | Cours uniquement. Contrôle si la demande peut créer une inscription supplémentaire lorsque l&#39;élève a déjà une inscription principale dans une autre instance du cours. Le `true` par défaut l&#39;autorise lorsque le cours autorise une inscription multiple ; envoyez `false` pour qu&#39;une telle demande soit rejetée à la place. Ignoré pour les programmes d&#39;apprentissage, les certifications et les assistances à la tâche. Ce paramètre n’est pas répertorié dans la référence API Swagger pour le rôle d’élève. Voir [Inscription multiple](#multi-enrollment). |
| `body` | Body | Objet JSON | Facultatif | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Certification de cours ou inscription à une assistance à la tâche : aucun corps

**Autorisation :** `learner:write`. **Cible :** l&#39;élève connecté. Obtenez `loId` et `loInstanceId` à partir des détails de l’objet d’apprentissage de l’élève et de ses instances avant de faire la demande.

1. **Auteur/Administrateur :** confirmez la publication du contenu, l&#39;état de l&#39;instance, le type d&#39;inscription, les échéances, la capacité et les conditions préalables applicables.
2. **Développeur :** confirmez l&#39;élève prévu et l&#39;inscription existante pour éviter d&#39;attribuer la mauvaise instance ou de répéter une action terminée.
3. Pour un apprentissage payant, utilisez le flux d’achat/d’inscription pris en charge ; la visibilité n’est pas une autorisation de paiement. Pour le contenu adaptatif, l’accès du public d’élèves est également important.
4. Remplacez les deux exemples d&#39;ID et laissez le corps vide pour un cours, une certification ou une assistance à la tâche.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse illustrative**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Cet exemple est un résultat inscrit. Les états Approbation, En attente et autres états éligibles doivent être lus à partir de la réponse effective ; le succès ne signifie pas toujours une inscription immédiate ou une nouvelle affectation. Une inscription de cours existante valide peut être renvoyée. Conservez l’ID d’inscription renvoyé pour les lectures/actions de suivi.

### S&#39;inscrire à une autre instance d&#39;un cours

Utilisez la même demande avec un `loInstanceId` différent lorsque l’élève dispose déjà d’une inscription principale dans une autre instance du cours et que le cours autorise les inscriptions multiples. La demande crée une inscription supplémentaire. Cela ne change pas l’instance de l’élève.

**Conditions préalables :** l&#39;élève dispose d&#39;une inscription principale active dans une autre instance, la valeur `multienrollmentEnabled` du cours est `true` et l&#39;élève n&#39;a pas encore d&#39;inscription dans l&#39;instance demandée. `allowMultiEnrollment=true` est le paramètre par défaut pour cette opération d&#39;élève. Le paramètre est donc facultatif. Envoyez `allowMultiEnrollment=false` lorsque votre application ne doit jamais créer d&#39;inscription supplémentaire.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La réponse est une ressource d&#39;inscription pour l&#39;instance demandée, par exemple `course:77341_88002_48213`. Une demande pour une instance dans laquelle l’élève a déjà une inscription renvoie cette inscription existante au lieu d’une erreur. Voir [Inscription multiple](#multi-enrollment) pour les règles complètes, le résultat pour chaque situation et le tableau des erreurs.

### Programme d’apprentissage flexible : corps de sélection facultatif

Utilisez ce corps de texte uniquement pour un programme d’apprentissage flexible. **L&#39;administrateur/l&#39;auteur** confirme que l&#39;instance de programme est flexible et que les instances de cours sélectionnées appartiennent à son curriculum. Obtenez les ID de programme/instance et les ID de cours/instances via les détails de l’objet d’apprentissage/instance, y compris `subLOs` et les mappages d’instance applicables.

Remplacez `learningProgram:9102` et son instance, plus chaque paire cours/instance dans le mappage.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll` est un mappage plat d&#39;ID de cours public vers des ID d&#39;instance de cours public sélectionnés. Ne l’incluez pas dans `data` ou ne l’envoyez pas à une inscription de cours/certification/assistance à la tâche ordinaire. Les programmes non flexibles n&#39;acceptent pas cet organisme de sélection.

### Confirmer le résultat

1. Récupérez l&#39;inscription retournée à l&#39;aide de `GET /enrollments/{id}` et inspectez la liaison `state`, `learningObject` et `loInstance`.
2. Pour un programme flexible, lisez le programme sélectionné et les inscriptions aux cours ; inspectez les informations sur les résultats/erreurs par cours avant de réessayer.
3. **Administrateur :** confirmez l&#39;élève et l&#39;instance sélectionnée sur la page Élèves de la formation lorsqu&#39;une décision d&#39;approbation ou de capacité nécessite une enquête.
4. Pour un cours, `allowMultiEnrollment` est défini par défaut sur `true` sur cette opération d&#39;élève. L&#39;opération administrateur est définie par défaut sur `false`. Les paramètres multi-inscription de cours et de compte décident toujours si une inscription supplémentaire peut être créée.
5. **Instances multiples d’un cours.** Lorsque l&#39;élève dispose déjà d&#39;une inscription principale dans une instance d&#39;un cours et que le cours autorise les inscriptions multiples, un `POST` pour une autre instance crée une inscription supplémentaire dans cette instance. Il ne change pas d&#39;instance de l&#39;élève ; utilisez `PATCH /enrollments` pour changer (voir [Point de terminaison 20](#endpoint-20)). L’inscription supplémentaire ne s’affiche pas dans la liste d’inscription par défaut. Récupérez-le par son ID d&#39;inscription ou envoyez `includeMultiInstanceEnrollments=true` dans la liste d&#39;inscription des élèves. Si le cours n&#39;autorise pas les inscriptions multiples ou si vous envoyez `allowMultiEnrollment=false`, la demande est rejetée avec une erreur d&#39;inscription ; inspectez l&#39;état de la réponse, `title`, `errorId` et `source.info`. Une demande pour une instance dans laquelle l’élève dispose déjà d’une inscription renvoie cette inscription existante au lieu d’en créer une autre. Voir [Inscription multiple](#multi-enrollment) pour les règles complètes et le tableau des erreurs.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| JSON fourni lorsqu’il n’est pas applicable | 400 ; PAYLOAD_NOT_APPLICABLE | &#x200B;1. Développeur : supprimez l’organisme pour le cours, la certification, l’assistance à la tâche ou un programme non flexible. 2. Développeur : conservez loId et loInstanceId dans la requête URL. 3. Administrateur/Auteur : confirmez la flexibilité uniquement lorsqu’une sélection de programme flexible est réellement prévue. |
| Sélection flexible non valide | 400 ; INVALID_PAYLOAD ou diagnostic en entrée | &#x200B;1. Développeur : fournissez des paires cours-instance non vides à l’aide d’ID découverts. 2. Administrateur/Auteur : confirmez que chaque instance sélectionnée correspond au cours dans le programme flexible et n’est pas retirée. 3. Développeur : corrigez les paires, puis lisez l’état d’inscription existant avant un autre POST. |
| Échec de l’inscription dépendante du programme flexible | 424 ; CREATION_FAILED avec des informations d&#39;erreur par cours | &#x200B;1. Développeur : inspectez chaque résultat de cours renvoyé et lisez les inscriptions au programme/cours. 2. Administrateur : recherchez l’instance, l’élève, les échéances ou la capacité concernés ; l’auteur vérifie le mappage du curriculum/de l’instance. 3. Développeur : rapprochez les résultats avant de réessayer ; ne supposez pas une transaction en tout ou rien. |
| La stratégie ou le contenu d’inscription empêche l’inscription | 400 ; inscription/diagnostic en entrée | &#x200B;1. Développeur : vérifiez l’élève, l’objet d’apprentissage et l’instance exacts et conservez la réponse spécifique. 2. Administrateur : vérifiez le type d’inscription, l’approbation, les places, les dates limites et l’audience. 3. Auteur : vérifiez la publication, les conditions préalables et la configuration du module adaptatif, le cas échéant. |
| Aucune inscription supplémentaire n’est créée | 400 ; CREATION_FAILED with `errorId` ERROR_CRS_DOESNT_SUPPORT_ME, ERROR_LEARNER_DÉJÀ_ENROLLED ou ERROR_LEARNER_ENROLLED_IN_OTHER_INSTANCE | &#x200B;1. Développeur : lisez `errorId` et `source.info`, puis listez les inscriptions de l’élève avec `includeMultiInstanceEnrollments=true`. 2. Développeur : envoyez `allowMultiEnrollment=false` uniquement lorsqu&#39;une inscription supplémentaire doit être refusée. 3. Administrateur/Auteur : vérifiez les paramètres d’inscription multiple de cours et de compte, ainsi que l’état de l’inscription principale. Voir [Erreurs d&#39;inscription multiple](#multi-enrollment-errors). |

### Tri de la pagination et inclusion

- **Pagination :** aucune dans le POST. Confirmez une affectation supplémentaire à l&#39;aide de son ID d&#39;inscription retourné ou lisez la liste d&#39;inscription des élèves avec `includeMultiInstanceEnrollments=true`.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié sur cette écriture. Récupérez l’inscription retournée avec les options d’inclusion prises en charge par la suite.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 20

**PATCH /enrollments**

**Objectif :** changez d&#39;instance de cours ou mettez à jour un programme d&#39;apprentissage flexible.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Mappage d&#39;inscription plat requis. L&#39;ID d&#39;inscription de requête identifie l&#39;inscription source ; il ne s&#39;agit pas d&#39;un PATCH d&#39;inscription JSON:API.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | Requête | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé. Pour les chemins d’accès administrateur, il doit identifier l’élève cible dans l’URL. |
| `body` | Body | Objet JSON | Obligatoire | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Commutateur d’instance de cours

**Autorisation :** `learner:write`. Cette opération utilise l&#39;ID d&#39;inscription dans un **paramètre de requête**, et non dans `/enrollments/{id}`. Ce dernier PATCH est une soumission de preuve de certification externe.

1. Obtenez l&#39;ID d&#39;inscription au cours actuel à partir de `GET /enrollments` ou de ses détails.
2. Obtenez des instances de candidats de `GET /learningObjects/{id}?include=instances` et sélectionnez une autre instance non retirée du même cours.
3. **Auteur/Administrateur :** confirmez que la configuration du changement d&#39;instance du cours permet le workflow de l&#39;élève prévu. Le basculement n’est pas un moyen de contourner la stratégie d’inscription.
4. Remplacez l&#39;ID d&#39;inscription source et l&#39;ID d&#39;instance de cours cible. Le mappage de cours doit contenir exactement une entrée pour un changement de cours.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**Réponse illustrative**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

L’ID d’inscription cible peut différer de la source. Conservez l’ID renvoyé. Le basculement d’instance de cours conserve la progression via son workflow pris en charge. Ne l’implémentez pas en tant que suppression suivie d’une nouvelle inscription.

**Élèves avec inscriptions supplémentaires.** Le changement déplace l&#39;inscription **principale** de l&#39;élève dans le cours. L&#39;instance de `enrollmentId` est utilisée pour rejeter une cible qui est la même instance, mais elle ne choisit pas l&#39;inscription qui sera déplacée : l&#39;envoi d&#39;un ID d&#39;inscription supplémentaire change l&#39;inscription principale à la place. Utilisez l’ID de l’inscription principale comme source et conservez tous les ID stockés à jour à partir de l’ID cible renvoyé. Voir [Inscription multiple](#multi-enrollment).

### Mise à jour du programme d’apprentissage flexible

La description de référence de l’API met l’accent sur les programmes flexibles. Cette opération prend également en charge le changement de cours ci-dessus. Pour mettre à jour un programme flexible, utilisez l&#39;ID d&#39;inscription de ce programme et une carte plate de ses sélections de cours.

**Conditions préalables :** **l&#39;administrateur/l&#39;auteur** confirme une instance flexible et des mappages d&#39;instance de cours valides. **Le développeur** obtient l’inscription au programme auprès de `GET /enrollments?filter.loTypes=learningProgram` et chaque cours/instance auprès des détails du programme/de l’objet d’apprentissage. Examinez les effets sur l’apprentissage associé avant de modifier les sélections.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### Confirmer le résultat

1. Pour un changement de cours, GET l&#39;**ID d&#39;inscription cible renvoyé** et confirmez sa liaison LO/instance et sa progression.
2. Pour obtenir une mise à jour du programme flexible, lisez le programme et les inscriptions de cours affectées et inspectez tous les résultats d’erreur par cours.
3. **Administrateur :** inspecter l’élève dans le cadre de la formation et de l’instance prévues lorsque l’assistance est nécessaire. **L&#39;auteur** vérifie les mappages d&#39;instance et de curriculum flexibles.
4. Après un dépassement de délai ou un échec partiel, réconciliez l’inscription en cours avant de répéter le PATCH.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| L’inscription appartient à un autre élève | 401 ; UNAUTHORIZED_ACCESS | &#x200B;1. Développeur : obtenez l’inscription via le jeton d’élève actuel et comparez l’identité prévue. 2. Administrateur de l’intégration : confirmez le contexte de l’élève autorisé si un jeton a été émis pour un autre utilisateur. 3. Administrateur/Auteur : ne modifiez pas le partage pour ignorer la propriété de l’inscription. |
| Corps de changement de cap vide, à entrées multiples ou non concordant | 400 ; INVALID_PAYLOAD ou UNEXPECTED_PARAM | &#x200B;1. Développeur : utilisez une inscription source valide et exactement une inscription pour ce cours. 2. Développeur : sélectionnez une autre instance cible ; maintenez l’ID de cours et l’instance cible mappés correctement. 3. Administrateur/Auteur : confirmez que l’instance cible est active/non retirée et appartient au cours. |
| Mise à jour de certification/assistance à la tâche non prise en charge | 400 ; UNSUPPORTED_PUT_CERTIFICATE ou UNSUPPORTED_PUT_JOBAID | &#x200B;1. Développeur : utilisez cette action uniquement pour le changement de cours pris en charge ou pour une mise à jour de programme flexible. 2. Développeur : utilisez le PATCH /enrollments/{id} uniquement pour la preuve de certification externe, pas pour le basculement. 3. Administrateur : sélectionnez plutôt le workflow de gestion des inscriptions pris en charge approprié. |
| Défaillance dépendante du programme flexible | 424 ; CREATION_FAILED avec les résultats du cours | &#x200B;1. Développeur : lisez les résultats rapportés et les inscriptions au programme/cours concernées. 2. Administrateur/Auteur : inspectez les conditions préalables de mappage d’instance et d’inscription concernées. 3. Développeur : réconciliez avant de réessayer plutôt que de répéter toute la sélection à l’aveugle. |

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié sur le PATCH. Utiliser les lectures de liste/détails d&#39;inscription d&#39;élève prises en charge après la mise à jour.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 21

**GET /enrollments/{id}**

**Objectif :** récupérer une inscription d&#39;élève.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 10 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Facultatif | Non publié | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `id` | Chemin | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé par le GET /enrollments pour l’élève actuel. |

### Récupérer une inscription spécifique

Utilisez un ID d’inscription renvoyé par `GET /enrollments` à l’élève connecté. Un ID de cours ou d’instance n’est pas un ID d’inscription.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

L’élève doit correspondre au propriétaire de l’inscription et la visibilité de l’objet d’apprentissage de l’élève s’applique toujours. Lire `state`, les dates et les champs de progression/score applicables à partir de la réponse réelle. Ne traitez pas 100 % sur un objet d’apprentissage configuré, un signet ou un badge d’instance comme l’achèvement de cette inscription.

Pour lire une inscription supplémentaire, envoyez son propre ID d’inscription. La liste d&#39;inscription par défaut omet les inscriptions supplémentaires ; récupérez-les avec `includeMultiInstanceEnrollments=true` sur `GET /enrollments` ou conservez l&#39;ID renvoyé lors de la création de l&#39;inscription. Voir [Inscription multiple](#multi-enrollment).

### Développer les résultats de l&#39;instance et du module

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Utilisez `loInstance` pour l&#39;instance assignée, et non l&#39;instance par défaut de l&#39;objet d&#39;apprentissage. `loResourceGrades` s&#39;applique aux résultats du cours ; chaque niveau est lié à son module via `loResource`. Interprétez `completed`, `hasPassed` et le score séparément et conservez le contexte de module/version renvoyé par le service.

Pour obtenir un badge gagné, commencez par `learnerBadge`, puis `learnerBadge.model`. Son modèle d&#39;apprentissage peut être `learningObject` ou `skillLevel` ; choisissez des chemins plus profonds en fonction du type renvoyé, comme décrit à la section 5.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| L’inscription cible un autre élève | 400 ; USER_MISMATCH | &#x200B;1. Développeur : obtenez l’ID à l’aide du jeton d’élève actuel, et non d’un autre compte d’élève ou d’une réponse d’administrateur copiée dans un auto-appel. 2. Administrateur de l’intégration : vérifiez le contexte utilisateur autorisé si le jeton d’élève émis était incorrect. 3. Administrateur/Auteur : ne modifiez pas le partage pour ignorer la propriété. |
| objet d’apprentissage inconnu ou invisible | 400 ; OBJECT_DOESNT_EXIST | &#x200B;1. Développeur : vérifiez que l’objet d’apprentissage/l’inscription a été détecté dans la même région/le même compte/le même contexte d’élève. 2. Administrateur : inspectez le devoir de l’élève et le public du catalogue. 3. Auteur : vérifiez la publication/le cycle de vie et le contenu prévu. |
| ID incorrect, inclusion non valide ou aucune inscription utilisable | 400 données de diagnostic d’entrée/de chemin de modèle ou de ressources vides/partielles | &#x200B;1. Développeur : utilisez un ID d’inscription renvoyé exact et commencez sans inclure. 2. Développeur : inspecter les données de réponse et les diagnostics ; ne pas exiger un universel 404 ou remplacer une note vide. 3. Administrateur : confirmez l’affectation d’élève/d’instance sélectionnée si l’enregistrement n’est plus disponible. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; inscription unique.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** élève uniquement. Commencez par loInstance ou learningObject, puis loResourceGrades.loResource.resources pour les résultats du module de cours ou la branche learnerBadge.model applicable.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 22

**PATCH /enrollments/{id}**

**Objectif :** envoyer une preuve de certification externe.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Corps de l&#39;inscription JSON:API-style requis avec les données correspondantes data.id, type=learningObjectInstanceEnenrollment et les attributs.url prévus.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé par le GET /enrollments pour l’élève actuel. |
| `body` | Body | Objet JSON | Obligatoire | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Préparer une preuve de certification externe

**Autorisation :** `learner:write`. Ce PATCH lie la preuve à l&#39;inscription **à la certification externe** de l&#39;élève. Il ne peut pas modifier la progression d’un cours, le score ou l’instance d’inscription.

1. Obtenez l’ID d’objet d’apprentissage de certification externe de la découverte/des détails de l’objet d’apprentissage de l’élève. Pour une chaîne de certification, résolvez d’abord la version applicable si nécessaire.
2. Obtenez l&#39;ID d&#39;inscription réel à partir de `GET /enrollments?filter.loTypes=certification`. Utilisez cet ID renvoyé, et pas seulement l’ID de certification.
3. **Administrateur :** confirmez que l&#39;émetteur de la certification est externe et inspectez l&#39;état d&#39;envoi/d&#39;approbation de l&#39;élève. Une preuve précédemment soumise peut être remplacée par ce workflow lorsqu’elle a été rejetée, et pas seulement parce que l’élève fournit une autre URL.
4. **Développeur :** terminez le workflow de téléchargement pris en charge et conservez son URL de référence de fichier. Remplacez l’exemple d’ID d’inscription et l’URL ci-dessous. L’exemple d’URL est une marque de réservation, pas une promesse d’acceptation d’un hôte externe arbitraire.

### Requête

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

Utiliser `attributes.url` pour la preuve de certification ; `submissionUrl` appartient au point de terminaison de l&#39;activité. `data.id` doit correspondre à l&#39;ID d&#39;inscription du chemin d&#39;accès et `type` est `learningObjectInstanceEnrollment`.

### Champs d’épreuve acceptés

| Champ | Type JSON | Utilisation |
| --- | --- | --- |
| data.id | String | Le même ID d&#39;inscription de certification externe renvoyé que le chemin d&#39;accès |
| data.type | String | learningObjectInstanceEnrollment |
| data.attributes.url | String | URL de référence de fichier du workflow de téléchargement pris en charge |
| data.attributes.dateCompleted | Chaîne d’horodatage, facultatif | Suivez la politique de date d’achèvement autorisée de la certification ; utilisez la norme ISO-8601 si une date d’achèvement de l’élève est fournie |

Les extensions de nom de fichier prises en charge pour ce workflow d’épreuve sont `pdf`, `doc`, `docx`, `png`, `jpeg`, `jpg`, `gif`, `mp4` et `mov`. Conservez l’extension en minuscules prise en charge et la référence attendue du workflow de téléchargement. N’ajoutez pas de texte de suivi et ne modifiez pas les informations de signature. L’URL n’est pas le nombre d’octets du fichier.

### Réponse et confirmation

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

La réponse abrégée affiche le champ d’URL de preuve, et non l’approbation de preuve. Une URL renvoyée peut être sécurisée ou avoir une présentation différente de celle de la référence envoyée.

1. GET à nouveau la même inscription et inspecte son URL d’épreuve et l’état renvoyé.
2. **Administrateur :** inspectez l&#39;enregistrement de l&#39;élève/de la soumission de certification et le workflow d&#39;approbation applicable.
3. Ne signalez pas la certification comme approuvée ou terminée simplement parce que le PATCH a renvoyé 200 ou a renvoyé une URL.
4. Si vous omettez ou laissez `url` vide, l&#39;épreuve peut rester inchangée. Toujours envoyer la référence non vide prévue et la vérifier par une nouvelle lecture.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Incompatibilité de chemin/corps ou d’élève | 400 ; BAD_REQUEST ou USER_MISMATCH | &#x200B;1. Développeur : utilisez l’inscription d’élève actuelle et définissez data.id sur l’ID de chemin. 2. Développeur : n’utilisez pas de certification racine, d’objet d’apprentissage ou d’ID d’instance comme inscription. 3. Administrateur de l’intégration : vérifiez le contexte utilisateur du jeton si l’élève prévu diffère. |
| Certification non externe ou inscription absente | 400 ; BAD_REQUEST | &#x200B;1. Développeur : utilisez une inscription de certification existante à partir de la liste des élèves. 2. Administrateur : confirmez l’émetteur externe et l’affectation des élèves dans Certifications. 3. Développeur : n’envoyez pas de cours, de programme ou d’assistance à la tâche cible à ce point d’entrée de preuve. |
| Preuve déjà soumise | 400 ; BAD_REQUEST ; La preuve de certification est déjà soumise | &#x200B;1. Développeur : effectuez un GET de l’inscription et inspectez sa preuve/son état avant de répéter l’écriture. 2. Administrateur : inspectez le résultat de la révision réelle ; utilisez le workflow de soumission rejetée autorisé, le cas échéant. 3. Développeur : n’écrasez pas et ne dupliquez pas une preuve en attente/approuvée avec des tentatives à l’aveugle. |
| Référence de fichier non prise en charge ou date d’achèvement non valide | 400 ; BAD_REQUEST ou INCORRECT_FIELD_VALUE | &#x200B;1. Développeur : utilisez une référence de fichier chargé prise en charge et une date ISO-8601 valide lorsqu’elle est fournie. 2. Administrateur : confirmez la politique de date d’achèvement de la certification si une date fournie par l’élève est prévue. 3. Développeur : aucune modification de l’auteur/de l’interface utilisateur ne répare les données URL/date incorrectes ; corrigez-les avant de réessayer. |

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié sur le PATCH. Utilisez les détails de l&#39;inscription des élèves et les relations prises en charge après la modification.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 23

**DELETE /enrollments/{id}**

**Objectif :** désinscrire l’élève actuel.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 10 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé par le GET /enrollments pour l’élève actuel. |

### Désinscrire l’élève connecté

**Autorisation :** `learner:write`. **Corps :** aucun. Obtenez l&#39;ID d&#39;inscription exact à partir de la liste/des détails d&#39;inscription de l&#39;élève actuel et confirmez l&#39;instance prévue avant la suppression.

1. **Développeur :** lisez l&#39;inscription actuelle et sa liaison LO/instance.
2. **Administrateur/Auteur :** vérifiez le paramètre de désinscription de l&#39;élève de la formation et l&#39;échéance de désinscription de toute instance. Un cours visible n&#39;est pas automatiquement amovible.
3. Passer en revue l’état actuel. Les inscriptions à la formation terminées, expirées, rejetées et qui expirent ne sont pas des candidats ordinaires à la désinscription d&#39;un élève dans ce workflow.
4. Demandez à l’élève de confirmer la suppression prévue, puis envoyez le DELETE une fois.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Un corps vide réussi est normal. Ne pas exiger 204 ou tenter d’analyser JSON lorsque le corps est vide. Cette action ne supprime pas l’objet d’apprentissage ni le compte de l’utilisateur.

**Plusieurs inscriptions au cours.** L’instance dans l’ID d’inscription sélectionne ce qui est supprimé. La suppression d’une inscription supplémentaire laisse l’inscription principale et les autres inscriptions supplémentaires en place. La suppression de l&#39;inscription principale alors que des inscriptions supplémentaires existent promeut l&#39;une d&#39;entre elles en inscription principale. Répertoriez à nouveau les inscriptions de l’élève avec `includeMultiInstanceEnrollments=true` et remplacez les ID que vous stockez. Voir [Inscription multiple](#multi-enrollment).

### Confirmer le résultat

1. Lisez la liste d’inscription de l’élève pour le type d’objet d’apprentissage concerné et inspectez l’enregistrement/l’état cible et les diagnostics.
2. Si une lecture de détails ne renvoie plus d&#39;enregistrement utilisable, ne demandez pas un seul état d&#39;enregistrement manquant universel ; utilisez la liste et la vue de l&#39;élève de l&#39;instance sélectionnée par l&#39;administrateur si nécessaire.
3. Ne présumez pas que le cours, le programme, la certification et l&#39;historique de l&#39;aide à la tâche ont la même sémantique de retrait. En particulier, la suppression de l’assistance à la tâche de l’élève n’est pas le workflow de suppression de l’assistance à la tâche de l’administrateur.
4. Après un délai d’expiration, confirmez l’état actuel avant de répéter le DELETE.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Identifiant d’inscription incorrect ou incorrect | 400 ; USER_MISMATCH ou diagnostic en entrée | &#x200B;1. Développeur : utilisez un ID d’inscription complet renvoyé pour l’élève connecté. 2. Administrateur de l’intégration : vérifiez le contexte de jeton si le mauvais élève a été autorisé. 3. Administrateur/Auteur : ne modifiez pas le partage d’audience pour ignorer la propriété. |
| La désinscription de l’élève n’est pas autorisée ou l’état l’empêche | 400 ; BAD_REQUEST ; La désinscription dans l&#39;objet d&#39;apprentissage donné n&#39;est pas autorisée | &#x200B;1. Développeur : lisez l’état d’inscription réel avant de tenter la suppression. 2. Administrateur/Auteur : inspectez le paramètre de désinscription de la formation et la politique pertinente. 3. Administrateur : utilisez un workflow d’administration autorisé approprié lorsque la suppression de l’élève n’est pas autorisée ; ne contournez pas la règle de l’API de l’élève. |
| Délai de désinscription dépassé | 400 ; BAD_REQUEST ; Délai dépassé pour la désinscription | &#x200B;1. Développeur : confirmez l’instance sélectionnée et le contexte d’inscription actuel. 2. Administrateur/Auteur : inspectez l’échéance de désinscription de cette instance et la politique de formation approuvée. 3. Développeur : ne modifiez pas les dates et ne réessayez pas automatiquement la même demande refusée. |
| objet d’apprentissage, instance ou inscription non disponible | 400 ; OBJECT_DOESNT_EXIST, BAD_REQUEST ou DELETION_FAILED | &#x200B;1. Développeur : redécouvrez l’enregistrement de l’élève actuel et inspectez la réponse spécifique. 2. Administrateur : confirmez l’affectation de l’élève et l’instance sélectionnée. 3. Auteur/Administrateur : vérifiez le cycle de vie ou le remplacement de la formation/de l’instance. |

### Tri de la pagination et inclusion

- **Pagination :** aucune dans le DELETE.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Utilisez les lectures d’inscription/objet d’apprentissage prises en charge pour confirmation ; aucun graphe inclus n’est requis en cas de réussite.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 24

**POST /enrollments/{id}/l1Feedback**

**Objectif :** envoyer un retour d&#39;informations L1.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Objet de retour d&#39;informations JSON:API-style requis avec les questions de formulaire et le score actuels. N&#39;envoyez pas d&#39;objet de progression d&#39;inscription ou d&#39;évaluation à plat.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé par le GET /enrollments pour l’élève actuel. |
| `body` | Body | Objet JSON | Obligatoire | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Préparer les réponses de l&#39;instance actuelle

**Autorisation :** `learner:write`. **Types d&#39;objet d&#39;apprentissage pris en charge :** cours et programme d&#39;apprentissage. **Cible :** inscription éligible terminée de l&#39;élève actuel.

1. Obtenez l&#39;ID d&#39;inscription et la liaison LO/instance à partir de `GET /enrollments` ou des détails d&#39;inscription.
2. Récupérez `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` pour cette instance exacte.
3. **Administrateur :** confirmez que les commentaires sont activés et que le formulaire prévu est attribué. Pour un cours dans un programme d’apprentissage, vérifiez les paramètres de retour d’informations applicables au programme et à l’instance de cours.
4. L’élève doit répondre aux vérifications d’achèvement/de réussite pour l’inscription. Ne soumettez pas un formulaire simplement parce qu’un élève peut voir le cours.
5. Remplacez l&#39;exemple d&#39;ID d&#39;inscription, l&#39;ID/type de question, la réponse et le score par les valeurs prises en charge du formulaire actuel. L’exemple de question unique ci-dessous s’applique uniquement à un formulaire d’échelle de correspondance ; il ne s’agit pas d’un questionnaire universel ou d’une formule de notation.

### Requête

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

Gardez `data.id` aligné sur l&#39;inscription du chemin. Utilisez `type=feedback` et les `attributes.questions` et `attributes.score` requis. Les réponses sont des chaînes de cette forme. Utilisez le type renvoyé pour chaque question, les paramètres obligatoires et de plage/texte ; n’inventez pas d’ID de question et ne supposez pas que chaque formulaire utilise une question à dix points.

`score` correspond à des informations de retour d&#39;informations et non à un score de quiz, une évaluation par étoiles ou une instruction pour marquer le cours comme terminé. Ne placez pas d&#39;organisme de notation ici.

### Réponse et confirmation

```http
HTTP/1.1 204 No Content
```

L&#39;opération renvoie 204 sans corps, malgré la liste 200 générée dans la référence. Vous n’avez pas besoin de ressource de retour d’informations ni de réponse JSON d’inscription.

1. Considérez 204 comme une réponse d’envoi acceptée et non comme l’autorisation d’envoyer les mêmes réponses à plusieurs reprises.
2. **Administrateur :** utilisez la vue/le rapport de retour d&#39;informations L1 de la formation et sélectionnez l&#39;instance prévue pour confirmer la réponse stockée si nécessaire.
3. Le formulaire récupère les informations du GET ; il ne s’agit pas d’un accusé de réception séparé ou d’une promesse de renvoyer les réponses enregistrées de l’élève.
4. Après un délai d’expiration ambigu, confirmez le résultat stocké via le workflow approuvé de l’élève/de l’administrateur avant de répéter le POST.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| L’inscription appartient à un autre élève | 401 ; UNAUTHORIZED_ACCESS | &#x200B;1. Développeur : utilisez l’inscription découverte sous le jeton d’élève actuel. 2. Administrateur de l’intégration : confirmez le contexte utilisateur du jeton si l’élève prévu diffère. 3. Administrateur/Auteur : aucun paramètre de catalogue ne remplace la propriété d’une soumission de retour d’informations. |
| Non inscrit, pas terminé ou retour d’informations non applicable | 400 ; BAD_REQUEST | &#x200B;1. Développeur : lire l’état d’inscription, l’achèvement/le succès et la liaison des instances. 2. Administrateur : inspectez l’élève dans le cadre de ce cours/programme et de l’instance sélectionnée. 3. Administrateur : vérifiez les règles de retour d’informations sur le programme/cours lorsque le cours appartient à un programme d’apprentissage. |
| Retour d’informations désactivé ou formulaire non disponible | 400 ; BAD_REQUEST ou OBJECT_DOESNT_EXIST | &#x200B;1. Développeur : GET à nouveau le formulaire actif pour la même instance. 2. Administrateur : activez/vérifiez le formulaire de retour d’informations de l’instance affectée dans l’interface utilisateur de retour d’informations applicable. 3. Développeur : reconstruisez le corps de la réponse à partir de ce formulaire ; ne créez pas de questions. |
| Réponses non valides ou retour d’informations déjà fourni | 400 ; diagnostic des entrées/commentaires | &#x200B;1. Développeur : conservez la réponse exacte et comparez les ID/types de questions, les réponses requises et le score fourni avec le formulaire actuel. 2. Administrateur : inspectez la réponse/le formulaire stocké pour l’instance avant de réessayer. 3. Développeur : ne modifiez pas un indicateur obligatoire dans le corps pour éviter le questionnaire configuré. |

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié lors de l&#39;envoi. Le formulaire actif est récupéré séparément ; le corps du POST est vide.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 25

**PATCH /enrollments/{id}/rate**

**Objectif :** soumettre une évaluation par étoiles.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:write` | 10 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** objet JSON plat requis avec une évaluation entier de 1 à 5.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé par le GET /enrollments pour l’élève actuel. |
| `body` | Body | Objet JSON | Obligatoire | Non publié | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Évaluer un cours ou un programme d’apprentissage

**Autorisation :** `learner:write`. L’élève doit posséder une inscription valide à un cours ou à un programme d’apprentissage. Il ne suffit pas de soumettre une évaluation par étoiles. **L&#39;administrateur** confirme que le paramètre d&#39;évaluation pertinent est activé pour l&#39;expérience de l&#39;élève.

Obtenez l&#39;ID d&#39;inscription à partir de la liste/des détails d&#39;inscription des élèves. Remplacez-le ci-dessous et choisissez un entier de 1 à 5.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "rating": 4
}
```

Utilisez un objet plat : pas d&#39;enveloppe `data`, `attributes` ou `type`. Une valeur fractionnaire, une chaîne ou une valeur comprise entre 1 et 5 n’est pas une note prise en charge. La certification et l’évaluation de l’assistance à la tâche ne sont pas prises en charge par cette opération.

### Réponse et confirmation

```json
{}
```

Un objet vide peut être un résultat réussi. Si `awardedPoints` est renvoyé, il décrit les points de cette action. Ne supposez pas que chaque évaluation attribue des points ou renvoie une ressource d&#39;inscription.

1. Récupérez l&#39;inscription de l&#39;élève et inspectez `attributes.rating` lorsqu&#39;elle est renvoyée sous le paramètre d&#39;évaluation.
2. Lisez séparément l’évaluation globale renvoyée par l’objet d’apprentissage si l’application affiche des moyennes/nombres ; une évaluation d’élève et une moyenne d’objet d’apprentissage sont des valeurs différentes.
3. L’élève peut soumettre une évaluation mise à jour via le workflow pris en charge. Ne publiez pas plusieurs modifications comme stratégie de temporisation ou de nouvelle tentative sans lire le résultat actuel.
4. **Administrateur :** inspectez le paramètre d&#39;évaluation du compte si l&#39;interface utilisateur de l&#39;élève n&#39;affiche pas d&#39;évaluations. Ne modifiez pas les paramètres de retour d&#39;informations L1 pour réparer une demande d&#39;évaluation par étoiles.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Type d’objet d’apprentissage incorrect, propriétaire ou inscription non valide | 400 ; INCORRECT_FIELD_VALUE ou USER_MISMATCH | &#x200B;1. Développeur : utilisez l’ID d’inscription au cours/programme de l’élève actuel, et non un ID d’objet d’apprentissage ou un autre enregistrement d’élève. 2. Administrateur : inspectez l’affectation d’élève/d’instance prévue si l’inscription est manquante. 3. Administrateur de l’intégration : vérifiez le contexte utilisateur du jeton lorsque le mauvais élève est autorisé. |
| Évaluation manquante, non entier ou hors limites | 400 ; INCORRECT_FIELD_VALUE ou diagnostic en entrée | &#x200B;1. Développeur : envoyez un objet JSON plat contenant une évaluation entier de 1 à 5. 2. Développeur : n’envoyez pas de valeur nulle, de nombre entre guillemets, de fraction ou de corps de score L1. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne corrige la forme ou la plage numérique JSON. |
| Évaluation non affichée après une demande réussie | Problème de présentation ou de champ de réponse, pas d’échec de demande automatique | &#x200B;1. Développeur : lisez l’inscription et distinguez l’évaluation individuelle des valeurs agrégées LO. 2. Administrateur : vérifiez le paramètre d’évaluation par étoiles du compte. 3. Développeur : ne réclamez pas de points attribués et n’affichez pas d’agrégat fabriqué. |

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Utilisez les GET d’inscription et d’objet d’apprentissage pour inspecter les données d’évaluation individuelles et globales.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 26

**GET /enrollments/{id}/waitlistPosition**

**Objectif :** récupérer une position de liste d&#39;attente.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | `learner:read` | 15 tr/min |
| Administrateur | Non pris en charge pour cette opération | Non applicable |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Obligatoire | Non publié | ID d’inscription renvoyé par le GET /enrollments pour l’élève actuel. |

### Demander le poste de l&#39;inscription au cours

Obtenez l’ID d’inscription au cours de l’élève actuel auprès de `GET /enrollments` ou des détails. Inspect affiche la liste d’attente d’un cours ; ne remplacez pas l’ID de cours ou d’instance.

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

Le corps est du texte numérique brut, et non pas `data`, une inscription ou un objet JSON:API. La valeur de l’exemple est illustrative ; ne déduisez pas le mouvement de file d’attente ou un temps d’inscription garanti d’un poste.

### Traiter -1 comme une recherche non concluante

Les échecs de validation, de propriété et de recherche dans ce workflow peuvent renvoyer `-1` avec HTTP 200. Ne pas étiqueter tous les `-1` comme n&#39;étant pas sur liste d&#39;attente, zéro utilisateur en attente ou une inscription valide confirmée. Conservez-le en tant que poste non disponible/non concluant jusqu’à ce que le contexte d’inscription correct soit confirmé.

1. **Développeur :** récupérez à nouveau l&#39;inscription de l&#39;élève, confirmez l&#39;appelant et comparez la liaison objet d&#39;apprentissage/instance.
2. **Administrateur :** inspectez **Cours > cours sélectionné > Liste d&#39;attente** et l&#39;instance/l&#39;élève sélectionné(e) lorsqu&#39;un résultat de liste d&#39;attente nécessite une enquête.
3. **Administrateur :** vérifiez le statut actuel d&#39;inscription/d&#39;attente et la configuration du siège d&#39;instance/de la liste d&#39;attente.
4. **Développeur :** conservez une position non concluante par rapport à une position de file d&#39;attente numérique confirmée. Ne remplacez jamais zéro par un disque fabriqué avec succès.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| -1 brut ou un corps vide/non numérique inattendu | 200 peut encore ne pas être concluant ; la recherche/validation peut échouer | &#x200B;1. Développeur : utilisez l&#39;ID d&#39;inscription d&#39;élève actuel exact et analysez le corps comme résultat numérique documenté. 2. Administrateur : inspectez l’élève et l’instance de cours sélectionnée dans Liste d’attente/Élèves. 3. Développeur : affichez une position indisponible lorsqu’elle ne peut pas être confirmée ; ne déduisez pas de liste d’attente. |
| Échec de l’authentification | 401 ou diagnostic d’autorisation | &#x200B;1. Développeur : confirmez le jeton et l’hôte régional. 2. Administrateur de l’intégration : vérifiez l’autorisation de lecture de l’élève et l’utilisateur autorisé. 3. Administrateur/Auteur : aucun paramètre de formation ne corrige un jeton non valide ou expiré. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; recherche d&#39;une position.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Utilisez les détails de l&#39;inscription des élèves séparément pour l&#39;état d&#39;inscription et les relations.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 27

**GET /users/{id}/enrollments**

**Objectif :** répertorier les inscriptions pour un élève sélectionné par l&#39;administrateur.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | Non pris en charge pour cette opération | Non applicable |
| Administrateur | `admin:read` | 500 rph |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Non publié | Facultatif | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `id` | Chemin | chaîne | Non publié | Obligatoire | Ciblez l&#39;ID utilisateur de l&#39;élève à partir d&#39;un résultat GET/utilisateurs autorisé, et non un ID d&#39;inscription. |
| `page[cursor]` | Requête | chaîne | Non publié | Facultatif | Suite renvoyée par la demande précédente. Ignorer sur la première demande ; conserver le rôle, les filtres, le tri et l’inclusion inchangés. |
| `page[limit]` | Requête | entier | Non publié | Facultatif ; valeur par défaut `10` | Format de page : 10 par défaut ; 10 maximum avec une inclusion non vide et 100 sans inclusion. Utilisez 10 dans les exemples. |
| `filter.loTypes` | Requête | Chaînes séparées par des virgules | Non publié | Facultatif ; `"course"` par défaut ; autorisé : `course`, `learningProgram`, `jobAid`, `certification` | Choisissez le filtre en fonction du type d’objet d’apprentissage. |
| `filter.states` | Requête | chaîne | Non publié | Facultatif ; autorisé : `active` | Sélectionnez Actif pour obtenir uniquement les inscriptions actives |
| `sort` | Requête | chaîne | Non publié | Facultatif ; `"dateEnrolled"` par défaut ; autorisé : `dateEnrolled`, `-dateEnrolled` | Choisissez le type de tri à appliquer aux résultats. Le tri basé sur le score de recommandation ne s’applique qu’aux objets d’apprentissage compatibles PRL |

### Sélectionner l’élève cible

Utilisez `admin:read` et un ID utilisateur renvoyé par une demande `GET /users` autorisée. L’ID utilisateur cible n’est pas un cours, une adresse e-mail ou un ID d’inscription. Les jetons d’élève n’ont pas accès à ce chemin en remplaçant leur propre ID utilisateur.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

Le type d&#39;objet d&#39;apprentissage par défaut est `course`. Pour demander d’autres types pris en charge, définissez délibérément le filtre :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La liste des administrateurs publie moins de filtres de requête que la liste des élèves. Ne copiez pas les contrôles d’échéance/d’achèvement/de hiérarchie des élèves dans celui-ci. `filter.states=active` concerne les inscriptions actives au cours ; ne le traitez pas comme un filtre d&#39;état générique de forme libre pour tous les types d&#39;objet d&#39;apprentissage.

Pour les cours avec plusieurs inscriptions, la liste de l&#39;administrateur ordinaire renvoie les inscriptions principales. Il ne s’agit pas d’une exportation multi-inscription complète. Conservez les ID d’inscription des actions d’affectation et utilisez le point de terminaison inscription-détail de l’administrateur pour inspecter une inscription supplémentaire spécifique.

### Développer l’apprentissage associé

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Résolvez la liaison `learningObject` et `loInstance` de l&#39;inscription cible par type et ID. Un badge d&#39;instance configuré ne prouve pas que l&#39;élève cible l&#39;a mérité ; inspectez un enregistrement `learnerBadge` réel lorsqu&#39;une récompense est nécessaire.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Échec de l’authentification ou du rôle | 401 ou diagnostic d’autorisation | &#x200B;1. Développeur : utilisez un jeton de contexte d’administration pour ce chemin. 2. Administrateur de l’intégration : vérifiez la région Autorisation de lecture et compte de l’administrateur dans Applications. 3. Administrateur : confirmez que l’intégration est autorisée pour le compte cible ; l’auteur ne peut pas modifier les autorisations OAuth. |
| Filtre, taille de page, curseur ou inclusion non valide | 400 ; input, PAGE_LIMIT_OVER_MAX ou model-path diagnostic | &#x200B;1. Développeur : utilisez uniquement le jeu de paramètres administrateur et la taille de page 10 pour les inclusions. 2. Développeur : démarrez une nouvelle première page après avoir modifié l’élève cible, les filtres ou l’inclusion. 3. Administrateur/Auteur : aucun paramètre de formation ne corrige un nom de requête ou de relation non valide. |
| Aucune inscription attendue dans le résultat | 200 ; aucune inscription renvoyée correspondante | &#x200B;1. Développeur : vérifiez l’utilisateur, le compte et les types d’objet d’apprentissage cibles exacts, puis renvoyez la suite. 2. Administrateur : inspectez l’élève cible et la formation/l’instance sélectionnée sous Élèves. 3. Auteur/Administrateur : vérifiez le cycle de vie et le contexte d’affectation réel ; ne concluez pas que l’élève n’a pas d’historique d’apprentissage à partir d’une première page réservée au cours. |

### Tri de la pagination et inclusion

- **Pagination :** curseur. Omettez d&#39;abord la page[curseur] et conservez le même élève cible, les mêmes types d&#39;objet d&#39;apprentissage, les mêmes filtres, les mêmes trier et inclure lors de la poursuite.
- **Tri :** dateEnrolled par défaut ou -dateEnrolled. La date d&#39;échéance de l&#39;élève n&#39;est pas un tri publié ici.
- **Inclure :** administrateur uniquement. Commencez par learningObject, puis loInstance.badge. Utilisez la liaison d’inscription exacte plutôt qu’une instance LO par défaut.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 28

**POST /users/{id}/enrollments**

**Objectif :** inscrire un élève en tant qu&#39;administrateur.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | Non pris en charge pour cette opération | Non applicable |
| Administrateur | `admin:write` | Aucun taux par opération publié |

**Corps de la demande :** **Aucun corps.** Indiquez l’utilisateur cible dans le chemin d’accès et le loId, le loInstanceId et le choix d’inscription multiple délibérée au cours dans les paramètres de requête.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Non publié | Obligatoire | Ciblez l&#39;ID utilisateur de l&#39;élève à partir d&#39;un résultat GET/utilisateurs autorisé, et non un ID d&#39;inscription. |
| `loId` | Requête | chaîne | Non publié | Obligatoire | ID d’objet d’apprentissage public de GET /learningObjects. Consultez les types d’objet d’apprentissage pris en charge et les conditions préalables ci-dessous. |
| `loInstanceId` | Requête | chaîne | Non publié | Obligatoire | ID d’instance du détail LO avec include=instances. Sélectionnez une instance du même objet d’apprentissage. |
| `allowMultiEnrollment` | Requête | booléen | Non publié | Facultatif ; valeur par défaut `false` | Choix de plusieurs inscriptions au cours ; false par défaut lorsqu’il est omis. Incluez-le explicitement. Il ne remplace pas la politique de cours ou de compte. |

### Préparer une affectation d’administrateur

**Autorisation :** `admin:write`. **Corps :** aucun. Ceci est uniquement une requête, y compris lorsqu&#39;un programme d&#39;apprentissage est flexible. N&#39;envoyez pas le mappage de sélection `enroll` de l&#39;élève ici.

1. Obtenez l’ID utilisateur cible à partir de la découverte d’utilisateurs administrateur autorisés.
2. Obtenez l’ID d’objet d’apprentissage et ses ID d’instance à l’aide des demandes d’objet d’apprentissage/détail administrateur. Sélectionnez la formation et l’instance prévues, et non un ID d’inscription ou une valeur par défaut approximative.
3. **Administrateur :** vérifiez l’élève cible, la politique d’affectation, l’instance prévue, les échéances et la capacité. **L&#39;auteur** confirme le contenu publié et les conditions préalables/la configuration du module pertinentes.
4. Recherchez une inscription existante avant une nouvelle affectation.
5. Choisissez explicitement `allowMultiEnrollment` pour un cours. Sa valeur par défaut est false lorsqu’elle est omise, bien que la référence marque le champ requis. Il ne remplace pas la politique de compte/cours et n’est pas une règle générale pour chaque type d’objet d’apprentissage. Pour ajouter une inscription dans une deuxième instance pour un élève qui a déjà une inscription principale dans une autre instance, envoyez `allowMultiEnrollment=true` ; avec la valeur par défaut `false`, cette demande est rejetée. Voir [Inscription multiple](#multi-enrollment).

### Demande : aucun corps

Remplacez les trois ID. Gardez le corps vide.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse illustrative

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

Une inscription de cours existante valide peut être renvoyée. HTTP 200 seul ne prouve pas qu&#39;une nouvelle affectation a été créée, qu&#39;une nouvelle inscription multiple a eu lieu ou que la progression de l&#39;élève a été réinitialisée. Conservez l’ID d’inscription renvoyé.

### Confirmer le résultat

1. Lisez `GET /users/{id}/enrollments/{enrollmentId}` à l&#39;aide de l&#39;utilisateur cible et renvoyez l&#39;ID d&#39;inscription.
2. Inspect `state`, `learningObject` et `loInstance`. La liste de l&#39;administrateur ordinaire renvoie les inscriptions au cours principal ; comparez les affectations supplémentaires à l&#39;aide de leurs ID d&#39;inscription conservés et du point de terminaison détaillé.
3. **Administrateur :** vérifiez l&#39;élève et l&#39;instance sélectionnée dans la page Élèves de la formation.
4. Après un délai d’expiration, lisez avant de répéter le POST. Conservez le journal des actions séparément, en partant du principe que 200 signifie que vous venez de le créer.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Valeurs d’utilisateur, d’objet d’apprentissage ou d’instance cible incorrectes | 400 ; diagnostic des entrées/inscriptions | &#x200B;1. Développeur : redécouvrez tous les ID du compte administrateur et utilisez une instance du même objet d’apprentissage. 2. Administrateur : inspectez l’élève et la formation/l’affectation d’instance prévus. 3. Auteur : confirmez le contenu/cycle de vie lorsque la formation sélectionnée n’est pas disponible. |
| Stratégie d&#39;inscription, état de l&#39;instance ou affectation de blocs de capacité | 400 ; diagnostic d’inscription spécifique | &#x200B;1. Développeur : conservez et lisez la réponse nettoyée complète. 2. Administrateur : inspectez l’instance, l’élève, les paramètres de siège/échéance et la politique d’affectation. 3. Auteur/Administrateur : confirmez le contenu publié et les conditions préalables applicables avant une demande corrigée. |
| Aucune inscription supplémentaire n’est créée | 400 ; CREATION_FAILED with `errorId` ERROR_LEARNER_DÉJÀ_ENROLLED, ERROR_CRS_DOESNT_SUPPORT_ME or ERROR_LEARNER_ENROLLED_IN_OTHER_INSTANCE | &#x200B;1. Développeur : lisez `errorId` et `source.info`, puis listez les inscriptions de l’utilisateur cible. 2. Développeur : envoyez `allowMultiEnrollment=true` uniquement lorsqu&#39;une inscription supplémentaire est prévue ; la valeur par défaut est `false`. 3. Administrateur/Auteur : vérifiez les paramètres d’inscription multiple de cours et de compte, ainsi que l’état de l’inscription principale. Voir [Erreurs d&#39;inscription multiple](#multi-enrollment-errors). |
| Résultat ambigu ou attribution répétée | L’inscription renvoyée existe peut-être déjà | &#x200B;1. Développeur : effectuez un GET/une liste des inscriptions d’utilisateurs cibles avant un autre POST. 2. Administrateur : confirmez l’instance prévue et si plusieurs inscriptions sont configurées pour le cours. 3. Développeur : ne déduisez pas une nouvelle affectation ou une réinitialisation de la progression uniquement à partir d’un statut réussi. |

### Tri de la pagination et inclusion

- **Pagination :** aucune dans le POST. Confirmez une affectation supplémentaire à l&#39;aide de son ID d&#39;inscription renvoyé ; la liste des administrateurs ordinaires n&#39;est pas un inventaire complet des inscriptions multiples.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié lors de la création. Lisez ensuite l’inscription renvoyée via le point de terminaison détaillé de l’administrateur.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 29

**GET /users/{id}/enrollments/{enrollmentId}**

**Objectif :** récupérer une inscription sélectionnée par l&#39;administrateur.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | Non pris en charge pour cette opération | Non applicable |
| Administrateur | `admin:read` | 500 rph |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `include` | Requête | chaîne | Non publié | Facultatif | Chemins des ressources associées. Utilisez les chemins spécifiques au rôle dans ce point de terminaison et la Section 5. |
| `id` | Chemin | chaîne | Non publié | Obligatoire | Ciblez l&#39;ID utilisateur de l&#39;élève à partir d&#39;un résultat GET/utilisateurs autorisé, et non un ID d&#39;inscription. |
| `enrollmentId` | Chemin | chaîne | Non publié | Obligatoire | ID d’inscription renvoyé. Pour les chemins d’accès administrateur, il doit identifier l’élève cible dans l’URL. |

### Récupérer l&#39;inscription de l&#39;élève cible

Utilisez l’ID utilisateur de la découverte d’utilisateur administrateur autorisé et un ID d’inscription renvoyé par la liste d’inscription de cet utilisateur. Assurez la cohérence entre l’utilisateur et le propriétaire de l’inscription. Un ID de ressource n’est pas autorisé à lire entre les comptes.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

La réponse est `learningObjectInstanceEnrollment`, et non une objet d&#39;apprentissage ou une définition d&#39;instance. Lisez la liaison, l&#39;état, les dates et les champs applicables de l&#39;affectation réelle `learningObject` et `loInstance`. Ne remplacez pas l’inscription du propriétaire du jeton d’administration ou l’instance par défaut de l’objet d’apprentissage.

### Développer l&#39;instance assignée

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Résolvez `data.relationships.loInstance.data` pour son enregistrement `learningObjectInstance` inclus. Suivez `badge` pour la configuration, et non pour obtenir un identifiant acquis. Les champs associés publiés du modèle décrivent les formes de ressources disponibles ; la disponibilité des données suit toujours les autorisations d&#39;inscription et de compte particulières.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| DIAGNOSTIC USER_MISMATCH | 400 ; USER_MISMATCH lorsqu’il est renvoyé | &#x200B;1. Développeur : utilisez l’ID utilisateur dont la liste d’inscription a renvoyé l’ID d’inscription. 2. Administrateur : inspectez cet élève et la formation/l’instance sélectionnée plutôt que le propriétaire du jeton. 3. Développeur : assurez la cohérence du chemin d’accès et du propriétaire ; n’utilisez pas d’incompatibilité comme mécanisme de découverte. |
| Identifiants erronés, données absentes ou inutilisables | 400 entrées de diagnostic, ou aucune donnée de ressource utilisable | &#x200B;1. Développeur : commencez à partir de la liste d’inscription de l’utilisateur cible et conservez l’ID renvoyé. 2. Administrateur : confirmez l’affectation et l’instance/le cycle de vie actuels. 3. Développeur : inspectez l’état, les données et les diagnostics au lieu d’exiger un 404 universel ou de fabriquer une inscription vide. |
| Profondeur d’inclusion non valide ou excessive | 400 ; diagnostic du chemin du modèle | &#x200B;1. Développeur : commencez par loInstance, puis étendez-la à loInstance.badge si nécessaire. 2. Développeur : utilisez des noms de relation et au maximum sept segments par chemin. 3. Administrateur/Auteur : vérifiez la configuration de badge/d’instance pertinente uniquement après que le chemin d’accès est valide. |

### Tri de la pagination et inclusion

- **Pagination :** aucune ; inscription unique.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** administrateur uniquement. Clean read, loInstance, puis loInstance.badge sont affichés. Utilisez les relations d&#39;inscription cibles, et non une inscription principale d&#39;élève générique.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 30

**PATCH /users/{id}/enrollments/{enrollmentId}**

**Objectif :** mettre à jour la date de fin d&#39;accès au contenu du cours.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | Non pris en charge pour cette opération | Non applicable |
| Administrateur | `admin:write` | Aucun taux par opération publié |

**Corps de la demande :** Objet d&#39;inscription de cours JSON:API-style requis avec les données.id et attributs.lastAccessDate correspondants.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Non publié | Obligatoire | Ciblez l&#39;ID utilisateur de l&#39;élève à partir d&#39;un résultat GET/utilisateurs autorisé, et non un ID d&#39;inscription. |
| `enrollmentId` | Chemin | chaîne | Non publié | Obligatoire | ID d’inscription renvoyé. Pour les chemins d’accès administrateur, il doit identifier l’élève cible dans l’URL. |
| `body` | Body | Objet JSON | Non publié | Obligatoire | Corps JSON décrit séparément ci-dessous. Une liste de champs de réponse n’est pas une liste autorisée en écriture. |

### Mettre à jour uniquement la date de fin d&#39;accès au contenu du cours

**Autorisation :** `admin:write`. **Cours de type LO pris en charge :**. Le champ public `lastAccessDate` est la **date de fin de l&#39;accès au contenu**, et non l&#39;heure de la dernière activité de l&#39;élève. Cette action n&#39;est pas un PATCH général de progression, score, état, échéance ou changement d&#39;instance.

1. Obtenez l&#39;ID utilisateur cible à partir de la découverte de l&#39;utilisateur administrateur et l&#39;ID d&#39;inscription au cours à partir de la liste/des détails d&#39;inscription de cet utilisateur.
2. Lisez l’inscription actuelle et vérifiez son cours et son instance.
3. **Administrateur :** confirmez la période d’accès au contenu approuvée pour cet élève/cette instance de cours. L&#39;**auteur** ne modifie pas les autorisations d&#39;application et n&#39;utilise pas cette API pour contourner la stratégie.
4. Remplacez les ID utilisateur/d’inscription et l’exemple d’horodatage. Conserver `data.id` exactement égal à l&#39;ID d&#39;inscription du chemin.
5. Utilisez un horodatage ISO-8601 valide au plus tard le `2038-01-19T03:14:07.000Z`. Validez la date localement avant de l’envoyer.

### Requête

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

N&#39;ajoutez pas `progressPercent`, `score`, `hasPassed`, `state`, `completionDeadline` ou d&#39;autres champs en attente d&#39;une mise à jour de progression. D’autres champs analysés ne deviennent pas accessibles en écriture simplement parce qu’ils apparaissent dans un GET ou dans un échantillon de modèle large.

### Réponse et confirmation

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. GET de la même inscription sélectionnée par l’administrateur après le PATCH.
2. Comparez le `attributes.lastAccessDate` renvoyé avec la date de fin d&#39;accès prévue.
3. Confirmez que le lien utilisateur/cours/instance cible est toujours l’affectation prévue. N&#39;interprétez pas l&#39;écriture comme une fin, un étalonnage ou un commutateur d&#39;instance.
4. **Administrateur :** inspectez la politique d&#39;affectation d&#39;élève/d&#39;accès au contenu si le comportement d&#39;accès résultant nécessite une enquête.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Le corps/l’ID/la date sont manquants ou mal formés | 400 ; diagnostic de champ/entrée ; lastAccessDate ne peut pas être laissé vide le cas échéant | &#x200B;1. Développeur : envoyez data.id, le type d’inscription correct et une valeur non vide ISO-8601 lastAccessDate. 2. Développeur : égalisez les ID de corps et de chemin d’accès et conservez l’utilisateur cible. 3. Administrateur/Auteur : aucune modification de l’interface utilisateur ne corrige un fichier JSON mal formé ou une date manquante. |
| La date d’accès dépasse la limite prise en charge | 400 ; BAD_REQUEST ; Check lastAccessDate. | &#x200B;1. Développeur : utilisez un horodatage valide au plus tard le 2038-01-19T03:14:07.000Z. 2. Administrateur : acceptez la période d’accès autorisée prévue plutôt que de remplacer une valeur arbitraire dans un avenir lointain. 3. Développeur : lisez le champ après une demande corrigée. |
| Inscription hors cours | 400 ; BAD_REQUEST ; les mises à jour du programme d’apprentissage, de la certification et de l’inscription à jobAid ne sont pas autorisées ici | &#x200B;1. Développeur : confirmez le type d’objet d’apprentissage à partir de l’inscription cible. 2. Administrateur : utilisez le workflow de produit pris en charge approprié pour ce type de formation. 3. Développeur : ne modifiez pas le préfixe et ne réutilisez pas un exemple de cours pour un autre type d’objet d’apprentissage. |
| L’utilisateur cible ne correspond pas au propriétaire de l’inscription | 400 ; USER_MISMATCH | &#x200B;1. Développeur : récupérez l’inscription via la liste/les détails des utilisateurs prévus. 2. Administrateur : confirmez l’affectation de l’élève. 3. Développeur : conservez l’alignement de l’utilisateur de l’URL, de l’ID d’inscription et de l’ID du corps avant de réessayer. |

### Tri de la pagination et inclusion

- **Pagination :** Aucune.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié sur le PATCH. Utilisez le GET d’inscription administrateur pour vérifier la date de fin de l’accès.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Point de terminaison 31

**DELETE /users/{id}/enrollments/{enrollmentId}**

**Objectif :** désinscrire un élève en tant qu&#39;administrateur.

### Disponibilité et tarif

| Contexte | Disponibilité Et Octroi OAuth | Taux publié |
| --- | --- | --- |
| Gestion | Non pris en charge pour cette opération | Non applicable |
| Administrateur | `admin:write` | Aucun taux par opération publié |

**Corps de la demande :** Aucun. Cette opération ne comporte aucun corps de requête JSON.

### Paramètres

| Paramètre | Lieu | Type | Gestion | Administrateur | Signification |
| --- | --- | --- | --- | --- | --- |
| `id` | Chemin | chaîne | Non publié | Obligatoire | Ciblez l&#39;ID utilisateur de l&#39;élève à partir d&#39;un résultat GET/utilisateurs autorisé, et non un ID d&#39;inscription. |
| `enrollmentId` | Chemin | chaîne | Non publié | Obligatoire | ID d’inscription renvoyé. Pour les chemins d’accès administrateur, il doit identifier l’élève cible dans l’URL. |

### Supprimer une inscription sélectionnée par un administrateur

**Autorisation :** `admin:write`. **Corps :** aucun. Obtenez les ID utilisateur et d’inscription à partir de la découverte de l’administrateur autorisé ; confirmez leur relation avant la suppression.

1. Lire l’inscription cible et son cours/programme/certification, l’instance sélectionnée et l’état actuel.
2. **Administrateur :** confirmez la demande de suppression approuvée et l’élève prévu dans la page Élèves de la formation.
3. Envoyez ce DELETE uniquement pour une inscription à la formation prise en charge. La désinscription de l&#39;assistance à la tâche de l&#39;administrateur est rejetée par cette opération.
4. Conservez un enregistrement de l’utilisateur/de l’inscription prévu et lisez le résultat avant de décider de répéter une demande expirée.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

Aucun corps JSON n’est nécessaire à la demande ou en cas de réponse positive. Ne supposez pas 204 simplement parce qu&#39;un autre DELETE ALM l&#39;utilise. Cette action ne supprime pas le compte d’élève ni la définition de formation.

### Confirmer le résultat

1. Lire/répertorier les inscriptions de cet utilisateur pour le type d’objet d’apprentissage concerné et inspecter l’état/les données et les diagnostics renvoyés.
2. **Administrateur :** inspectez la page des élèves de la formation sélectionnée et l&#39;instance prévue.
3. Traitez différemment les détails manquants, les données historiques et une lecture échouée ; ne demandez pas un statut d’enregistrement manquant universel pour chaque type de formation.
4. Une action de suppression d’assistance à la tâche de l’élève ailleurs n’est pas une preuve qu’un jeton d’administration peut supprimer une assistance à la tâche ici.

### Erreurs et vérifications

| Condition | HTTP et diagnostic | Dépannage ordonné |
| --- | --- | --- |
| Utilisateur/inscription cible non concordant | 400 ; USER_MISMATCH | &#x200B;1. Développeur : obtenez l’inscription via cette liste d’utilisateurs cibles et assurez la cohérence de l’utilisateur du chemin d’accès. 2. Administrateur : inspectez l’affectation de l’élève prévue, pas le propriétaire du jeton d’intégration. 3. Développeur : corrigez les identifiants avant un autre DELETE. |
| Objectif d’assistance à la tâche | 400 ; BAD_REQUEST ; la désinscription de l&#39;assistance à la tâche de l&#39;administrateur est rejetée | &#x200B;1. Développeur : ne pas envoyer d&#39;inscription jobAid à cette opération d&#39;administrateur. 2. Administrateur : utilisez le workflow de produit d’assistance à la tâche pris en charge approprié. Ne supprimez pas le contenu pour simuler la désinscription. 3. Développeur : ne copiez pas la sémantique d’assistance à la tâche de l’élève vers l’administrateur. |
| Inscription ou stratégie empêchant la suppression | 400 ; diagnostic de désinscription/saisie spécifique | &#x200B;1. Développeur : conservez la réponse nettoyée complète et lisez l’affectation cible actuelle. 2. Administrateur : inspectez l’élève, l’instance de formation et la politique de suppression approuvée. 3. Auteur/Administrateur : confirmez le cycle de vie lorsque la formation/l’instance a été remplacée ou retirée ; ne réessayez pas aveuglément. |

### Tri de la pagination et inclusion

- **Pagination :** aucune dans le DELETE.
- **Tri :** aucun paramètre de tri n&#39;est publié ; n&#39;en ajoutez pas.
- **Inclure :** non publié. Utilisez les lectures d’inscription d’administrateur prises en charge pour confirmation ; aucun graphe de réponse inclus n’est requis.

### Vérifications des demandes courantes

Pour les erreurs d&#39;authentification ou d&#39;autorisation, utilisez [Jetons d&#39;accès et de connexion](#error-access). Pour les ID, paramètres ou JSON incorrects, utilisez le [format de demande](#error-format). Pour une erreur d&#39;inclusion ou de pagination, utilisez [Inclure et paginer](#error-include). Ces sections de dépannage identifient le développeur et les vérifications applicables de l’administrateur d’intégration, de l’administrateur ou de l’auteur. Ne réessayez pas une demande inchangée.

## Inscription multiple

Un cours peut permettre à un élève de suspendre des inscriptions à plusieurs de ses instances en même temps. Cette section décrit comment ces inscriptions se comportent dans les opérations de ce guide. Cela s’applique uniquement aux cours. Les programmes d&#39;apprentissage, les certifications et les assistances à la tâche ne créent pas d&#39;inscriptions supplémentaires.

### Conditions et paramètres

| Terme | Signification |
| --- | --- |
| Inscription principale | Première inscription de l’élève à un cours. Un élève dispose d’au plus une inscription principale par cours. Les listes d&#39;inscription par défaut des élèves et des administrateurs la renvoient et la relation `enrollment` réservée à l&#39;élève sur un objet d&#39;apprentissage pointe vers elle. |
| Inscription supplémentaire | Inscription dans une autre instance du même cours, créée alors que l&#39;inscription principale existe. Il possède son propre ID d’inscription. |
| `multienrollmentEnabled` | Booléen d’un cours en lecture d’objet d’apprentissage de l’élève (cours uniquement). Elle indique si le cours autorise plusieurs inscriptions pour un élève. La ressource compte a un champ du même nom pour le paramètre au niveau du compte. |
| `allowMultiEnrollment` | Paramètre de requête sur `POST /enrollments` (élève) et `POST /users/{id}/enrollments` (administrateur). Il demande au service de créer une inscription supplémentaire lorsque l&#39;élève dispose déjà d&#39;une inscription principale dans une autre instance. |
| `includeMultiInstanceEnrollments` | Paramètre de requête sur la liste de l&#39;élève `GET /enrollments`. Cela ajoute les inscriptions supplémentaires de l’élève à la réponse. |

Chaque inscription possède son propre ID. Pour un élève et un cours, l&#39;inscription principale peut être `course:77341_88001_48213` et une inscription supplémentaire `course:77341_88002_48213`. Traiter les ID d&#39;inscription comme opaques : stockez l&#39;ID que l&#39;API renvoie avec son instance, et n&#39;en créez pas un à partir d&#39;un cours, d&#39;une instance et d&#39;un utilisateur.

Les inscriptions multiples ont un paramètre au niveau du compte et un paramètre d&#39;**inscriptions multiples** par cours qu&#39;un auteur ou un administrateur configure. La création d&#39;une inscription supplémentaire vérifie le paramètre du cours. La lecture et la désinscription des inscriptions supplémentaires dépendent également des paramètres du compte. Il est donc recommandé de conserver les deux paramètres activés pendant que les élèves conservent des inscriptions supplémentaires.

### Créer une inscription supplémentaire

Une inscription supplémentaire est créée uniquement lorsque toutes ces conditions sont réunies :

1. L&#39;élève dispose déjà d&#39;une inscription principale, qui se trouve dans une instance différente de celle demandée.
2. L’inscription principale est active. S&#39;il est en attente d&#39;approbation ou d&#39;une place, ou s&#39;il n&#39;est pas actif, la demande échoue avec `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`.
3. Le cours autorise les inscriptions multiples (`multienrollmentEnabled` est `true`).
4. La demande en fait la demande. L&#39;opération de l&#39;élève le fait par défaut, car `allowMultiEnrollment` est défini par défaut sur `true`. L&#39;opération d&#39;administrateur ne le fait pas, car son `allowMultiEnrollment` est défini par défaut sur `false`.
5. L&#39;élève n&#39;a pas encore d&#39;inscription dans l&#39;instance demandée.
6. La nouvelle inscription serait active immédiatement. Une demande qui placerait l&#39;élève sur une liste d&#39;attente ou dans un état d&#39;approbation est rejetée au lieu de créer une inscription supplémentaire. Les règles d&#39;instance telles que les échéances, la fenêtre d&#39;inscription et la capacité peuvent également rejeter la demande.

`allowMultiEnrollment` s&#39;applique uniquement aux cours et est ignoré pour les autres types d&#39;objet d&#39;apprentissage. Le paramètre d&#39;élève n&#39;est pas répertorié dans la référence API Swagger pour le rôle d&#39;élève, mais `POST /enrollments` l&#39;accepte. Envoyer `allowMultiEnrollment=false` sur l&#39;opération d&#39;élève lorsque votre application ne doit jamais créer d&#39;inscription supplémentaire : la demande est alors rejetée pour un élève qui a déjà une inscription principale dans une autre instance.

### Résultat par situation

Ce tableau décrit une demande d&#39;inscription à un cours pour une instance (`loInstanceId`). Les opérations d&#39;élève et d&#39;administrateur suivent les mêmes règles ; elles diffèrent uniquement par la valeur par défaut `allowMultiEnrollment`.

| Les inscriptions de l’élève au cours | `allowMultiEnrollment` | Résultat |
| --- | --- | --- |
| Aucune | Tout | L’inscription est créée en tant qu’inscription principale, soumise aux règles d’instance habituelles. |
| Une inscription (principale ou supplémentaire, dans n&#39;importe quel état) dans l&#39;instance demandée | Tout | Réponse positive avec cette inscription existante. Rien n’est créé, commuté ou réinitialisé. Lire `state` et `loInstance`. |
| Inscription principale active dans une autre instance, et le cours permet les inscriptions multiples | `true` | Une inscription supplémentaire est créée dans l&#39;instance demandée, si elle doit être active immédiatement. |
| Inscription principale dans une autre instance, et le cours permet les inscriptions multiples | `false` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED`. |
| Inscription principale dans une autre instance et le cours n’autorise pas les inscriptions multiples | Tout | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`. |
| Inscription principale dans une autre instance qui n’est pas active et le cours permet les inscriptions multiples | `true` | HTTP 400, `Creation failed. Check inputs.`, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. |

**Exemple d’élève.** L&#39;élève détient déjà l&#39;inscription principale `course:77341_88001_48213`. Remplacez les deux ID par les valeurs de votre compte.

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

La réponse a la même forme que toute inscription. Un nouvel ID pour une autre instance confirme qu’une inscription supplémentaire a été créée. Un ID que vous détenez déjà signifie que la demande a retourné l’inscription existante pour cette instance.

**Exemple d’administrateur.** La réponse a la même forme. L&#39;opération d&#39;administrateur a besoin de `allowMultiEnrollment=true` pour créer l&#39;inscription supplémentaire.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Erreurs d’inscription multiple

Ces échecs de création utilisent HTTP 400 et le titre `Creation failed. Check inputs.`. Correspond à `errorId` et `source.info`, car le titre est le même pour chaque échec de création.

| Condition | `errorId` | `source.info` | La cause et les actions à entreprendre |
| --- | --- | --- | --- |
| Le cours n’autorise pas les inscriptions multiples | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | L’élève dispose d’une inscription principale dans une autre instance et le cours ne permet qu’une seule inscription. Cette vérification s&#39;exécute avant la lecture de `allowMultiEnrollment`. Par conséquent, `true` n&#39;est pas utile. Utilisez `PATCH /enrollments` pour changer d&#39;instance ou demandez à l&#39;auteur ou à l&#39;administrateur si le cours doit autoriser les inscriptions multiples. |
| La demande a refusé une inscription supplémentaire | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | Le cours autorise les inscriptions multiples, mais `allowMultiEnrollment` était `false`. L&#39;opération administrateur utilise `false` lorsque le paramètre est omis. Envoyer `allowMultiEnrollment=true` si une inscription supplémentaire est prévue. Utilisez `errorId` pour reconnaître ce cas : le message nomme « this instance » alors que l&#39;inscription existante se trouve dans une autre instance. |
| L’inscription principale n’est pas active | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | Le cours autorise les inscriptions multiples et la demande les concernant, mais l&#39;inscription principale est en attente, en attente d&#39;approbation ou inactive. Un administrateur vérifie l’état de l’inscription principale. |
| L’inscription supplémentaire ne serait pas active immédiatement ou une autre règle d’inscription aurait échoué | Non renvoyé | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | Par exemple, l&#39;instance demandée a besoin d&#39;une approbation ou d&#39;une liste d&#39;attente. Un administrateur ou un auteur vérifie le type d’inscription, la capacité et les échéances de l’instance. |

D&#39;autres règles d&#39;inscription, telles qu&#39;une fenêtre d&#39;inscription fermée ou une échéance dépassée, utilisent le même titre avec leurs propres `errorId` et `source.info`.

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### Lire les inscriptions supplémentaires

| Opération | Inscription principale | Inscription supplémentaire |
| --- | --- | --- |
| Élève `GET /enrollments` | Renvoyé | Retourné uniquement lorsque `includeMultiInstanceEnrollments=true` et `filter.loTypes` incluent `course`. Le paramètre n&#39;a aucun effet lorsque `ids` est fourni. |
| Élève `GET /enrollments/{id}` | Renvoyé par son ID | Renvoyé par son propre ID |
| Relation `enrollment` sur un objet d&#39;apprentissage (élève) | Pointe vers elle | Non inclus |
| Administrateur `GET /users/{id}/enrollments` | Renvoyé | Non renvoyé |
| Administrateur `GET /users/{id}/enrollments/{enrollmentId}` | Renvoyé par son ID | Renvoyé par son propre ID |

### Basculement, désinscription et autres opérations

**Changer l&#39;instance (`PATCH /enrollments`).** Un changement déplace l&#39;inscription **principale** de l&#39;élève. L’API utilise l’instance dans `enrollmentId` uniquement pour rejeter une demande dont la cible est la même instance, puis demande à Learning Manager de changer l’inscription principale de l’élève dans ce cours. L&#39;instance dans `enrollmentId` ne choisit pas l&#39;inscription qui sera déplacée. L&#39;envoi d&#39;un ID d&#39;inscription supplémentaire change donc l&#39;inscription principale, et non l&#39;inscription supplémentaire. Utiliser l&#39;ID de l&#39;inscription principale comme source. La référence API n&#39;a aucune opération qui déplace une inscription supplémentaire vers une autre instance.

**Se désinscrire (`DELETE /enrollments/{id}` et `DELETE /users/{id}/enrollments/{enrollmentId}`).** L’instance figurant dans l’ID d’inscription sélectionne l’inscription à supprimer.

- La suppression d’une inscription supplémentaire supprime uniquement cette inscription. L’inscription principale et toutes les autres inscriptions supplémentaires sont conservées.
- La suppression de l&#39;inscription principale lorsque l&#39;élève détient des inscriptions supplémentaires ne quitte pas le cours sans inscription principale : une inscription supplémentaire prend sa place. Après avoir supprimé une inscription principale, dressez la liste des inscriptions de l’élève avec `includeMultiInstanceEnrollments=true` et remplacez les ID principal et supplémentaires que vous stockez.
- Les règles de désinscription normales s&#39;appliquent à l&#39;inscription que vous supprimez, telles que le paramètre de désinscription de l&#39;élève et l&#39;échéance de désinscription de l&#39;instance.

**xAPI.** Lorsqu&#39;un élève a plusieurs inscriptions à un cours, envoyez l&#39;extension `courseInstanceId` avec chaque instruction xAPI afin que Learning Manager puisse appliquer le résultat du module à l&#39;instance prévue. Le guide du développeur xAPI décrit comment l’instance est choisie.

### Approche recommandée

1. Lisez le cours avec `GET /learningObjects/{id}?include=instances`. Confirmez que `multienrollmentEnabled` est `true` et choisissez une instance dans laquelle l’élève n’a pas d’inscription.
2. Répertoriez les inscriptions de l’élève avec `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Confirmez que l&#39;inscription principale est active et qu&#39;aucun `loInstance` renvoyé n&#39;est l&#39;instance choisie.
3. Envoyez la demande d’inscription. Ne vous fiez pas à une valeur par défaut : définissez `allowMultiEnrollment` explicitement sur les deux opérations.
4. Stockez l’ID d’inscription retourné avec son instance. Comparez-le avec les identifiants que vous possédez déjà avant de le traiter comme nouveau.
5. Lisez chaque inscription avec son propre ID et confirmez `state` et `loInstance`.
6. Après un changement ou une désinscription de l’inscription principale, listez à nouveau les inscriptions et actualisez chaque ID stocké.

## Résolution des erreurs

Utilisez le statut HTTP avec les champs de réponse réels. Ne supposez pas une enveloppe d&#39;erreur et ne traitez pas chaque HTTP 200 comme une ressource complète réussie. Les noms de diagnostic de ce guide identifient les catégories d&#39;erreurs ; ils ne promettent pas que chaque nom apparaîtra dans une propriété `code`.

### Lire la réponse

Les erreurs peuvent contenir `title` et `source.info` de niveau supérieur avec `code`, `errorId` ou `errors` en option. Certaines réponses de ressources contiennent plutôt des avertissements/erreurs de métadonnées. Les réponses de la passerelle ou du transport peuvent être vides ou non JSON. Conservez le statut et une réponse nettoyée pour le diagnostic, sans supposer que les champs manquants signifient qu’il n’y a aucune erreur.

**Exemple d&#39;objet manquant raccourci ; état HTTP 400:**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**Exemple de limite de pages raccourcie ; état HTTP 400:**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

Ces exemples omettent intentionnellement les diagnostics spécifiques à la demande. Ne partagez jamais des jetons d’accès, des URL signées, des enregistrements personnels ou des détails de diagnostic internes à partir d’une erreur.

<a id="error-access"></a>

### Accès et jetons

**S&#39;applique à :** HTTP 401, `UNAUTHORIZED_ACCESS` et aux échecs d&#39;autorisation ; pour un 403 renvoyé, suivez la même procédure d&#39;enquête d&#39;autorisation.

1. **Développeur :** confirmez l&#39;hôte régional et un en-tête `Authorization: Bearer <access-token>` correctement formé. Utilisez un jeton valide pour l’application/le compte/l’utilisateur souhaité. Ne collez jamais le jeton dans un message d’assistance.
2. **Développeur :** comparez la méthode/le chemin exact avec son tableau des élèves/administrateurs. Un jeton d’administration n’est pas accepté par chaque point de terminaison d’élève et le sélecteur de rôle ne modifie pas les autorisations de jeton.
3. **Administrateur de l&#39;intégration :** ouvrez **Applications**, inspectez les autorisations de lecture/écriture de l&#39;élève/de l&#39;administrateur et le contexte du compte autorisé de l&#39;application enregistrée, et utilisez le flux d&#39;autorisations pris en charge pour obtenir l&#39;accès requis.
4. **Administrateur :** confirmez le compte/l&#39;utilisateur cible prévu lorsque le jeton est valide mais que l&#39;application est utilisée dans le mauvais contexte.
5. **Auteur :** aucune modification de contenu ne peut réparer un jeton expiré, un en-tête de porteur manquant, une attribution incorrecte ou une identité de jeton incorrecte. Corrigez d’abord l’autorisation ; enquêtez sur l’accès au contenu uniquement après réussite de l’authentification.

<a id="error-format"></a>

### Format de la demande

**S’applique à :** erreurs d’entrée HTTP 400 ; `BAD_REQUEST`, `MISSING_PARAM`, `UNEXPECTED_PARAM`, `PARAM_NOT_AS_EXPECTED`, `INCORRECT_FIELD_KEY`, `INCORRECT_FIELD_VALUE`, `FIELD_TYPE_INCORRECT`, `DATA_OBJECT_MISSING`, diagnostics inattendus/manquants dans les champs ou titre de corps non valide.

1. **Développeur :** comparez la méthode/le chemin, les valeurs requises et la forme du corps avec l&#39;échantillon de point d&#39;entrée. Les valeurs des tableaux de requête/GET sont séparées par des virgules ; les tableaux JSON-body sont des tableaux réels. Maintenez littéralement les clés du corps de la requête en pointillés à plat.
2. **Développeur :** obtenez des ID à partir de la section 6, conservez leur type/préfixe/casse et codez chaque valeur de chemin/requête. N’échangez pas d’ID d’objet d’apprentissage, d’instance, d’inscription, de module, de ressource de contenu ou de niveau.
3. **Développeur :** pour les corps JSON:API-style, veillez à ce que `data.type` soit correct et définissez l’ID de corps sur l’ID de chemin. Pour une évaluation plate ou des mappages `enroll`, n&#39;ajoutez pas d&#39;enveloppe JSON:API.
4. **Développeur :** utilisez les valeurs autorisées répertoriées et les types JSON appropriés. Évitez les valeurs nulles ou omises lorsque l’action nécessite une valeur explicite, telle qu’une URL d’envoi ou une note.
5. **Administrateur/Auteur :** aucun paramètre d&#39;interface utilisateur ne corrige un fichier JSON mal formé, une syntaxe de requête non prise en charge ou une plage numérique incorrecte. Demandez-leur de vérifier les valeurs configurées uniquement lorsque la demande utilise une valeur correctement formée qui doit exister dans le compte, telle qu’un catalogue, une ville, une balise ou un auteur.
6. Corrigez l’entrée avant de réessayer. Ne soumettez pas plusieurs fois la même demande 400.

<a id="error-include"></a>

### Inclure et paginer

**S&#39;applique à :** `MODEL_PATH_DOESNT_EXIST` (le chemin du modèle n&#39;existe pas), `TOO_LONG_MODEL_PATH` (chemin du modèle trop long), `PAGE_LIMIT_OVER_MAX` (limite de pages dépassée), chemin inaccessible `BAD_REQUEST`, diagnostics de tri/pagination non valides.

1. **Développeur :** confirmez l&#39;opération et le rôle que la publication inclut. Commencez par un appel propre, puis une relation de premier niveau à partir de son modèle.
2. **Développeur :** utilisez uniquement des noms de relation. Supprimez `data`, `included`, `attributes` et les noms d’attributs des chemins d’inclusion ; conservez chaque chemin en pointillé au sein de sept segments.
3. **Développeur :** utilisez la taille de page 10 pour les listes développées et la pagination de session en conflit. Une liste d’exclusion de 100 enregistrements n’autorise pas 100 avec des identifiants include ou 100 avec des identifiants explicites.
4. **Développeur :** demandez des chemins de module/contenu à partir de l&#39;objet d&#39;apprentissage ou des détails de l&#39;instance plutôt que de la liste/requête LO. Conservez le corps de la demande, les filtres, le tri et l’inclusion inchangés tout en continuant une séquence de curseur.
5. **Développeur :** utilisez uniquement les jetons de tri publiés du rôle. Pour le tri par date d&#39;échéance/d&#39;inscription de l&#39;élève, indiquez le sous-ensemble d&#39;états de l&#39;élève requis. N&#39;utilisez pas l&#39;administrateur `dueDate` comme commande réelle.
6. **Administrateur/Auteur :** vérifiez la configuration de l&#39;instance/du module/du badge/de la compétence uniquement lorsqu&#39;un chemin valide ne contient aucune donnée associée. Les modifications de l’interface utilisateur ne corrigent pas un chemin mal orthographié, trop profond ou un format de page excessif.

### Visibilité manquante de la ressource ou incompatibilité d’utilisateur

**S&#39;applique à :** `OBJECT_DOESNT_EXIST`, `USER_MISMATCH`, une ressource manquante/inutilisable ou une liste réussie qui omet un enregistrement attendu.

1. **Développeur :** redécouvrez l&#39;élément dans le même compte/la même région/le même rôle. Pour les opérations autonomes, utilisez les ID renvoyés pour l’élève connecté. Pour les chemins d’accès administrateur, obtenez l’inscription à partir de la liste de l’utilisateur cible sélectionné et assurez la cohérence du propriétaire du chemin d’accès.
2. **Développeur :** inspectez la suite et les filtres. Une première page réservée au cours n&#39;est pas un historique complet de l&#39;élève et la recherche directe d&#39;ID n&#39;est pas une recherche sans restriction entre comptes.
3. **Administrateur :** vérifiez le compte/groupe d&#39;élèves, le catalogue activé, le contenu/partage du catalogue et l&#39;affectation des instances sélectionnées.
4. **Auteur/Administrateur :** vérifiez la publication/le cycle de vie, les instances retirées/remplacées et la relation parent/enfant prévue.
5. Ne déduisez pas une suppression globale de l’invisibilité ou de l’omission de l’élève. Les objets manquants/invisibles utilisent souvent HTTP 400 ; certains workflows retournent des données vides ou partielles. Distinguer un résultat non résolu d’une relation vide confirmée.

### Création ou mise à jour d’inscription

**S&#39;applique à :** `PAYLOAD_NOT_APPLICABLE`, `INVALID_PAYLOAD`, `CREATION_FAILED`, aux diagnostics de mise à jour non pris en charge, aux erreurs de dépendance par cours ou à un échec de stratégie d&#39;inscription spécifique.

1. **Développeur :** choisissez le bon chemin et la bonne famille de corps : inscription par requête de l&#39;élève uniquement, mappage du programme flexible `enroll`, changement de cours, soumission de la preuve ou PATCH de date d&#39;accès de l&#39;administrateur.
2. **Développeur :** inspectez l&#39;inscription actuelle et toutes les inscriptions retournées par cours `errors` avant une autre écriture. Une inscription de cours existante renvoyée n’est pas la preuve d’une nouvelle affectation.
3. **Administrateur :** inspectez le type d&#39;inscription, l&#39;état d&#39;approbation/d&#39;attente, le public de l&#39;élève, les places, les échéances et l&#39;instance sélectionnée.
4. **Auteur/Administrateur :** vérifiez la publication, les conditions préalables, le curriculum/les mappages du programme flexible, les paramètres de changement d&#39;instance de cours et la configuration adaptative, le cas échéant.
5. Pour un échec de programme flexible HTTP 424 signalé, rapprochez chaque cours affecté et l&#39;inscription au programme. N’adoptez pas un comportement de type « tout ou rien » et ne répétez pas chaque tâche à l’aveugle.
6. **Développeur :** après correction, lisez l’ID d’inscription, l’état et la liaison LO/instance qui en résultent. N’utilisez pas une réponse complète comme charge utile inscriptible.

### Inscription multiple

**S&#39;applique à :** `CREATION_FAILED` avec `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`, `ERROR_LEARNER_ALREADY_ENROLLED` ou `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` ; une demande d&#39;inscription qui renvoie une inscription inattendue ; une inscription supplémentaire manquante dans la liste par défaut.

1. **Développeur :** lisez d&#39;abord `errorId` et `source.info`. Le titre est le même pour tous les échecs de création. Les cas sont répertoriés dans [Erreurs d&#39;inscription multiple](#multi-enrollment-errors).
2. **Développeur :** dressez la liste des inscriptions de l’élève au cours avec `includeMultiInstanceEnrollments=true` et comparez chaque `loInstance` renvoyé avec l’instance demandée. Un ID renvoyé que vous détenez déjà signifie que l’élève était déjà inscrit à cette instance et qu’aucune nouvelle inscription n’a été créée.
3. **Administrateur/Auteur :** vérifiez le paramètre **Inscription multiple** du cours, le paramètre de compte et l&#39;état de l&#39;inscription principale de l&#39;élève. Une inscription principale en attente ou en attente d&#39;approbation bloque une inscription supplémentaire.
4. **Développeur :** ne réessayez pas avec une valeur `allowMultiEnrollment` différente, sauf si une inscription supplémentaire est le résultat escompté. Utilisez `PATCH /enrollments` uniquement pour déplacer l&#39;inscription principale.
5. Si une inscription supplémentaire est manquante dans `GET /enrollments`, ajoutez `includeMultiInstanceEnrollments=true` (avec `filter.loTypes` y compris `course`) ou lisez-le avec son propre ID d&#39;inscription. La liste des administrateurs ne renvoie pas d&#39;inscriptions supplémentaires.

### Désinscription

**S&#39;applique à :** `DELETION_FAILED`, aux erreurs de stratégie/d&#39;échéance de désinscription, au mauvais propriétaire ou à la restriction d&#39;assistance à la tâche de l&#39;administrateur.

1. **Développeur :** confirmez l&#39;élève/l&#39;inscription cible et lisez son état réel et l&#39;instance sélectionnée avant le DELETE.
2. **Administrateur/Auteur :** inspectez l&#39;autorisation de désinscription de l&#39;élève et l&#39;échéance de l&#39;instance. Les états de formation terminés/expirés/rejetés/expirant ne sont pas des candidats auto-désinscrits ordinaires.
3. **Administrateur :** utilisez uniquement un workflow de suppression d&#39;administrateur pris en charge approuvé lorsque la suppression de l&#39;élève est refusée. La désinscription de l&#39;assistance à la tâche de l&#39;administrateur est rejetée par cette famille.
4. **Développeur :** après un délai d&#39;expiration, lisez/listez la cible avant de répéter le DELETE. Les corps vides réussis sont normaux ; ne transformez pas un corps vide en erreur JSON échec.

### Commentaires et évaluation

1. **Développeur :** distinguez le retour d&#39;informations L1 d&#39;une évaluation par étoiles. Le retour d&#39;informations utilise les questions et le score du formulaire actif ; l&#39;évaluation utilise un entier plat `rating` de 1 à 5.
2. **Développeur :** confirmez que l&#39;élève est propriétaire de l&#39;inscription. L’envoi L1 nécessite l’état terminé/réussi applicable ; l’évaluation n’est pas limitée à l’apprentissage terminé uniquement par cette API.
3. **Administrateur :** pour les erreurs L1, inspectez le formulaire attribué à l&#39;instance exacte, l&#39;état activé et les paramètres de programme/cours applicables dans les **formulaires de retour d&#39;informations/retours d&#39;informations de l&#39;élève** ou l&#39;interface utilisateur existante **Paramètres > Retour d&#39;informations**.
4. **Administrateur :** pour la présentation de l&#39;évaluation, inspectez le paramètre d&#39;évaluation par étoiles, et non la configuration du retour d&#39;informations L1.
5. **Développeur :** récupérez le formulaire actuel et utilisez de vrais ID/types de questions. Ne modifiez pas un indicateur obligatoire pour éviter le formulaire configuré. Si le retour d’informations est déjà stocké, confirmez l’enregistrement avant de le répéter.
6. Corrigez localement les fichiers JSON/types mal formés. Aucune modification de l’interface utilisateur de l’auteur ne corrige une évaluation partielle, un enveloppeur de corps incorrect ou un jeton de porteur non valide.

### Preuve d’activité ou de certification

1. **Développeur :** confirmez l&#39;action : l&#39;activité utilise le module `submissionUrl` ; la certification externe utilise l&#39;inscription `url`. Liez une référence de fichier au lieu de charger des octets.
2. **Développeur :** obtenez l&#39;ID de module/inscription via la chaîne de découverte prise en charge et utilisez l&#39;URL du workflow de téléchargement pris en charge. Faire correspondre les ID de corps et de chemin.
3. **Auteur :** pour une activité, vérifiez la configuration du module/de la session avec envoi activé et l&#39;heure de début. **L&#39;administrateur** vérifie l&#39;inscription de l&#39;instance sélectionnée de l&#39;élève.
4. **Administrateur :** pour la preuve, vérifiez l&#39;émetteur de certification externe, l&#39;inscription des élèves, l&#39;état actuel de la preuve/révision et la politique de date d&#39;achèvement. Ne remplacez pas une preuve soumise simplement en envoyant une autre URL.
5. **Développeur :** utilisez une extension de preuve prise en charge et une date valide lorsqu&#39;elle est fournie. Une URL de vérification manquante peut laisser les données inchangées et une URL reprise n’est pas une preuve d’approbation. Relisez le compte rendu.

### Actualisation adaptative de l’achèvement

1. **Développeur :** vérifiez le type de cours ou de programme d’apprentissage, la paire objet d’apprentissage/instance renvoyée et l’inscription actuelle de l’élève. Utiliser cette mutation uniquement intentionnellement.
2. **Administrateur/Auteur :** confirmez le contenu adaptatif et la configuration d&#39;apprentissage obligatoire applicable ; le contenu ordinaire n&#39;est pas un substitut.
3. Pour `ERROR_NOT_ENROLLED`, confirmez l&#39;affectation réelle. Pour `ERROR_NOT_COMPLETED`, inspectez l&#39;état terminé actuel. Pour `ERROR_NOT_ELIGIBLE_FOR_ROLLBACK`, arrêtez les nouvelles tentatives et inspectez les exigences d’achèvement applicables avec l’administrateur/auteur.
4. **Développeur :** lisez le `errorId`, le titre et les informations de la réponse publique plutôt que d&#39;attendre le nom en amont dans `code`. Ces catégories d&#39;échec public utilisent HTTP 400.
5. Une fois la réussite obtenue, relisez l’inscription/la progression et actualisez la vue de l’élève. Ne traitez pas 200 vides comme une nouvelle récompense complétée ou une lecture inoffensive.

### Liste d’attente ou résultat de capacité

1. **Développeur :** distinguez une position numérique sur liste d&#39;attente d&#39;un décompte récapitulatif ou d&#39;une réservation. `-1` peut être une recherche non concluante/non réussie, même avec HTTP 200.
2. **Développeur :** confirmez l&#39;inscription actuelle exacte de l&#39;élève et l&#39;instance sélectionnée.
3. **Administrateur :** inspectez les vues **Liste d&#39;attente** et **Élèves** du cours, l&#39;état d&#39;attente de l&#39;élève et les paramètres de siège d&#39;instance/liste d&#39;attente.
4. Les données de position/capacité indisponibles doivent être distinctes de zéro conflit ou de l’absence de conflit. Relire avant une décision d’inscription ; la lecture ne réserve pas de place.

### Limitation et défaillances temporaires

1. **Développeur :** lit l&#39;état HTTP et `Retry-After` lorsqu&#39;il est fourni. Accélération par rapport aux unités publiées du point d’entrée ; 500 tr/h correspond à l’heure et non à la minute.
2. Réduisez la simultanéité, les tentatives de lecture liées et utilisez des retards croissants avec la variation. Ne transformez pas un échec de lecture dans une liste vide réussie.
3. Avant de retenter une modification après un dépassement de délai ou un échec temporaire, vérifiez si la modification a déjà eu lieu.
4. **Administrateur de l&#39;intégration :** confirmez les exigences d&#39;accès à l&#39;application et opérationnel. **L&#39;administrateur** confirme le contexte du compte si le problème est spécifique au compte ; une modification du contenu de l&#39;auteur n&#39;est pas une solution pour la limitation.
5. Contactez l’assistance de l’Adobe avec la méthode/le chemin d’accès assaini(e), le statut, les ID pertinents et les informations sur l’erreur lorsqu’une demande correctement formée continue d’échouer. N’incluez pas de jetons, d’URL signées ou d’enregistrements de réponse personnelle.

## Notes d’utilisation importantes

### Choix d’intégration recommandés

- **Commencer avec un format de page de 10.** Augmentez uniquement la valeur d&#39;une liste non incluse prise en charge si nécessaire ; maintenez les limites de lots d&#39;ID et l&#39;exception distincte de l&#39;aperçu.
- **Découvrir une fois, agrandir délibérément.** Utilisez les données de liste pour les affichages de liste et un détail d’objet d’apprentissage sélectionné pour les modules, le contenu et les relations de compétences. Évitez une demande détaillée par carte de liste lorsqu’une liste/inclusion appropriée fournit les données nécessaires.
- **Conserver un registre d&#39;identifiant typé.** Stocker le compte/la zone géographique, le type de ressource et l’ID renvoyé ensemble. Une instance d&#39;inscription ne doit pas être remplacée par une instance d&#39;objet d&#39;apprentissage par défaut, et un ID de ressource de contenu n&#39;est pas un ID de module.
- **Séparer les workflows des élèves et de l’administrateur.** Ne transférez pas des ID utilisateur arbitraires sous un jeton d’administration et ne traitez pas l’administrateur comme un test de visibilité des élèves.
- **Utiliser des corps d&#39;écriture minimaux.** Copiez l’exemple de demande du point de terminaison, et non le modèle de ressource complet. Les champs inscriptibles diffèrent par action même lorsque le modèle de réponse est identique.
- **Conserver les ID d&#39;inscription mis à jour.** Un changement de cours peut renvoyer un nouvel ID d’inscription cible. Utilisez-le pour des évaluations ultérieures, des commentaires et des demandes détaillées.
- **Séparer les inscriptions principales et supplémentaires.** Stockez chaque ID d’inscription avec son instance. Un changement déplace l’inscription principale et la désinscription de l’inscription principale peut en promouvoir une autre. Répertoriez à nouveau les inscriptions après chaque action. Voir [Inscription multiple](#multi-enrollment).
- **Lire les modifications.** Les réponses 200/201/204 vides sont des formulaires de réussite valides. Vérifiez l’état via le suivi pris en charge plutôt que d’analyser un corps inexistant ou d’assumer une nouvelle affectation.
- **Distinguer les erreurs et les résultats vides.** Une valeur d’appartenance fausse, une liste de recommandations vide, un enregistrement d’aperçu omis, une demande d’inclusion non résolue et une demande ayant échoué ont des significations différentes.
- **Respecter la configuration réelle.** La visibilité, l’éligibilité des inscriptions, les conditions préalables, les places, l’accès payant, la durée des sessions, l’autorisation de soumission et l’achèvement sont des décisions distinctes.
- **Considérer l&#39;actualisation adaptative de l&#39;achèvement comme une mutation.** Cela peut modifier l’achèvement/la progression. Ne l’exécutez jamais sur un programme de sondage simplement pour actualiser un écran.
- **Utilisez de nouvelles analyses pour la synchronisation.** Les curseurs renvoyés ne sont pas des points de contrôle durables. Dédupliquez par type/ID, conservez le contexte de la demande dans une numérisation et démarrez une nouvelle séquence pour la prochaine exécution.
- **Réduire au minimum les données personnelles et les URL.** Les enregistrements d’élève/de badge/de soumission associés peuvent être sensibles, et les URL de lancement/téléchargement peuvent comporter une autorisation. Conservez les jetons et les accès administratifs du côté approuvé approprié de l’application.

### Interpréter les champs courants avec soin

| Champ ou relation | Interprétation correcte |
| --- | --- |
| localizedMetadata[].name | Nom d’objet d’apprentissage localisé ; attribut de nom racine ou correspondance de première langue garantie |
| inscription | Inscription principale d’élève sur un objet d’apprentissage ; pas toutes les inscriptions multiples ni toutes les listes d’administrateurs |
| instances | ID d&#39;instance associés disponibles ; pas de confirmation de l&#39;inscription actuelle de l&#39;élève |
| isBookmark | État du signet d’objet d’apprentissage personnel renvoyé ; pas d’inscription ni de signet de rubrique de lecteur |
| lastAccessDate | Date de fin de l’accès au contenu du cours dans le PATCH administrateur ; pas la dernière activité |
| hasPassed et completed/dateCompleted | Champs de réussite/achèvement distincts ; inspecter la ressource réelle et les critères configurés |
| évaluation | Cote d’inscription individuelle ou structure de notation LO selon le modèle ; pas note L1 |
| url | Référence de preuve de certification externe sur une inscription ; champ de lancement de cours non général |
| submissionUrl | Référence de soumission du module d&#39;activité ; pas d&#39;approbation ou d&#39;octets chargés |
| badge et badge de l’élève | Définition configurée par rapport à un enregistrement Earned userBadge |
| catalogues | Attribut LO ; pas une relation nommée catalogues à inclure |
| prequisiteConstraints | Orthographe publique exacte ; ne renommez pas silencieusement la clé API |

### Conserver la confirmation séparément de la modification

Enregistrez l’action prévue et la cible avant de l’envoyer. Ensuite, utilisez une GET/liste autorisée pour lire l&#39;état réel de la ressource. Cela est particulièrement important lorsque l’écriture renvoie une inscription existante, un corps vide, une valeur de soumission reprise ou des résultats par cours. N’effectuez pas une nouvelle tentative d’écriture aveugle de votre mécanisme de confirmation.

## Création de workflows communs

### Découverte de l’élève et page de détails A

1. Obtenez des ID de catalogue visibles par l&#39;élève via `GET /catalogs` si l&#39;expérience est de portée catalogue.
2. Utilisez `GET /learningObjects` ou la requête de POST en lecture seule avec des types d&#39;objet d&#39;apprentissage, des filtres, une taille de page et un tri délibérés.
3. Lire les champs d&#39;affichage de `data[].attributes.localizedMetadata`. Conservez chaque ID LO public et son `loType`.
4. Ouvrez un objet d’apprentissage sélectionné à l’aide de `GET /learningObjects/{id}` sans inclure au préalable, puis ajoutez `instances`, `skills.skillLevel.skill` et d’autres relations nécessaires.
5. Pour les modules/contenus, utilisez le détail d&#39;objet d&#39;apprentissage `instances.loResources.resources` ou le détail d&#39;instance `loResources.resources`. Résolvez chaque liaison par type et ID.
6. Afficher l’inscription/la capacité/l’accès payant sous forme de décisions distinctes, et non les conséquences d’une découverte.

### Programme d’apprentissage et instances constitutives

1. Découvrez le programme avec `filter.loTypes=learningProgram` ; incluez délibérément des programmes améliorés si nécessaire.
2. Lisez les relations `subLOs` et d&#39;instance du programme. Utilisez les ID de cours retournés réels et les mappages `subLoInstances` applicables plutôt que l&#39;instance par défaut supposée de chaque cours.
3. Lire un cours/une instance sélectionnée avant d’offrir un choix de session.
4. Pour une sélection de programme flexible, utilisez le flux d&#39;inscription/de mise à jour des élèves avec un mappage `enroll` plat et les ID d&#39;instance de cours réellement sélectionnés.
5. Après la rédaction, inspectez le programme et les inscriptions aux cours concernées, ainsi que les résultats par cours. Confirmez le curriculum/les mappages avec l’administrateur/l’auteur lorsqu’une sélection échoue.

### Auto-inscription et progression

1. Découvrez l’objet d’apprentissage et les instances de l’élève actuel ; lisez les inscriptions existantes avec le type d’objet d’apprentissage approprié.
2. Vérifiez le type d’inscription configuré, la durée/capacité de l’instance, les conditions préalables et l’accès payant/adaptatif applicable.
3. Inscription d’élève POST avec `loId` et `loInstanceId` ; absence d’élément pour l’inscription à un cours/une certification/une assistance à la tâche ordinaire.
4. Enregistrez l’ID d’inscription renvoyé et inspectez son état. En attente ou approbation n&#39;est pas une inscription active immédiate.
5. Récupérez l&#39;inscription avec `include=loInstance,loResourceGrades.loResource` lorsque les résultats du module sont nécessaires.
6. Faire correspondre la progression au contexte de module/ressource renvoyé ; ne pas la dériver d’un badge ou d’un signet configuré.

### Changer d&#39;instance de cours

1. Lire l&#39;inscription actuelle au cours d&#39;élève et les instances de cours disponibles.
2. Confirmez la configuration du changement d’instance avec l’auteur/l’administrateur et choisissez une autre instance non retirée du même cours.
3. PATCH `/enrollments?enrollmentId=...` utilisant exactement un mappage d&#39;instance de cours vers cible.
4. Enregistrez l&#39;ID d&#39;inscription cible renvoyé et lisez-le à nouveau pour confirmer la liaison et la progression de son instance.
5. Ne simulez pas le basculement en supprimant et en recréant l’inscription.

### Inscrire un élève à une deuxième instance d&#39;un cours

1. Lisez le cours avec `GET /learningObjects/{id}?include=instances`. Confirmez que `multienrollmentEnabled` est `true` et choisissez une instance dans laquelle l’élève n’a pas d’inscription.
2. Répertoriez les inscriptions de l’élève avec `filter.loTypes=course&includeMultiInstanceEnrollments=true`. Confirmez que l&#39;inscription principale est active et qu&#39;aucun `loInstance` renvoyé n&#39;est l&#39;instance choisie.
3. Envoyez la demande d&#39;inscription avec `allowMultiEnrollment` défini explicitement : élève `POST /enrollments` ou administrateur `POST /users/{id}/enrollments` avec `allowMultiEnrollment=true`.
4. Stockez l’ID d’inscription retourné avec son instance. Un ID renvoyé que vous détenez déjà signifie que l’élève était déjà inscrit à cette instance.
5. Lisez l&#39;inscription principale et l&#39;inscription supplémentaire avec leurs propres ID et confirmez chaque `loInstance`.
6. Utilisez `PATCH /enrollments` uniquement pour déplacer l&#39;inscription principale. Après un changement ou une désinscription de l’inscription principale, listez à nouveau les inscriptions et actualisez les ID stockés.

### Soumettre une activité ou une preuve externe

1. Décidez si l&#39;action cible un module ou une inscription de certification externe.
2. Obtenez des ID de module à partir des détails de l&#39;objet d&#39;apprentissage/de l&#39;instance ou des ID d&#39;inscription de certification externe de la découverte de l&#39;inscription des élèves.
3. Terminez le workflow de téléchargement pris en charge et utilisez sa référence de fichier renvoyée.
4. PATCH de l&#39;activité avec `submissionUrl` ou de l&#39;inscription de vérification avec `url`, en conservant le type de ressource correct et l&#39;ID de corps/chemin correspondant.
5. Relisez la cible. La soumission n&#39;est pas une approbation, un statut de réussite ou l&#39;achèvement de la certification.
6. L’auteur vérifie la configuration de l’activité/de la session ; l’administrateur vérifie la politique d’affectation des élèves ou de certification/révision. Aucune modification de l’interface utilisateur ne répare les fichiers JSON incorrects ou une erreur de jeton.

### Recueillir des commentaires et une évaluation

1. Lisez l&#39;inscription actuelle de l&#39;élève et identifiez l&#39;instance de cours/programme correcte.
2. Récupérez le formulaire L1 de cette instance après avoir confirmé l’état d’achèvement/de réussite et la disponibilité des commentaires applicables.
3. Générez des réponses à partir des ID/types de questions renvoyés et des paramètres pris en charge ; envoyez le retour d’informations JSON au point de terminaison du retour d’informations d’inscription.
4. La poignée 204 est vide sans exiger de ressource. Utilisez la vue/le rapport de retour d’informations de l’administrateur pour confirmer les réponses stockées, si nécessaire.
5. Considérer l&#39;évaluation par étoiles séparément : une inscription valide à un cours/programme peut envoyer une évaluation d&#39;entier plate de 1 à 5. Lire séparément les informations de notation individuelle et d’objet d’apprentissage agrégées.

### Gestion des inscriptions des administrateurs

1. Découvrez l’utilisateur cible autorisé, l’objet d’apprentissage et l’instance prévue par des lectures administrateur.
2. Répertoriez les inscriptions de l’utilisateur avec les types d’objet d’apprentissage délibérés et la suite avant d’en attribuer une autre.
3. POST de l’affectation en mode requête uniquement avec un choix explicite de plusieurs inscriptions de cours et aucun corps de fichier JSON.
4. Lisez l’inscription renvoyée avec le même utilisateur cible et confirmez l’état et l’instance.
5. Une fois la demande approuvée, PATCH uniquement le `lastAccessDate` du cours pour sa date de fin d’accès ; n’incluez pas de champs de progression ou d’état arbitraires.
6. Pour la suppression approuvée, effectuez un DELETE sur l’inscription au cours/programme/certification pris en charge et inspectez les résultats via la vue Lectures/Administrateur des élèves. N’envoyez pas de cible d’assistance à la tâche d’administrateur.

### Actualiser la fin adaptative éligible

1. Utilisez les lectures d’objet d’apprentissage/d’instance et d’inscription pour identifier le contenu adaptatif prévu et l’inscription terminée.
2. Confirmez la configuration applicable avec l’administrateur/l’auteur. L&#39;éligibilité est vérifiée par l&#39;action ; l&#39;achèvement seul n&#39;est pas une garantie de succès.
3. Demandez à l&#39;élève de confirmer l&#39;action de modification de la progression, puis utilisez le POST `refreshCompletion` sans corps.
4. Gérez 200 inscriptions/progrès vides et relus, y compris l’apprentissage associé affecté si nécessaire.
5. N’exécutez pas cette opération en tant que commande d’actualisation de lecture, commande d’achèvement générique ou boucle de nouvelle tentative automatique après un refus d’éligibilité.

### Inventaire autorisé périodique

1. Démarrez une nouvelle séquence de liste d’objets d’apprentissage pour chaque exécution avec le rôle prévu et les types d’objets d’apprentissage explicites.
2. Ne modifiez pas les filtres, le tri, le format de la page et l’inclusion dans cette séquence. Pour une requête de POST, conservez son corps sur chaque page.
3. Suivez la procédure suivante, rejetez les boucles de curseur répétées et rapprochez les enregistrements par compte/type/ID.
4. Distinguez les pages en échec, les pages vides réussies et les ressources omises/invisibles. Ne convertissez pas silencieusement des erreurs en suppressions.
5. N’enregistrez pas de curseur d’extrémité en tant que point de contrôle durable à l’exécution suivante et ne prétendez pas que les filtres de date de création fournissent un flux complet de modifications/suppressions.

## Préparation pour le lancement

Utilisez ces vérifications avec votre propre compte de test et votre configuration avant de connecter les données d&#39;apprentissage de la production. Testez les contextes d&#39;élève et d&#39;administrateur séparément.

| Vérifier | Propriétaire | Préparation ou confirmation attendue |
| --- | --- | --- |
| Région et privilège minimum | Administrateur/Développeur de l’intégration | Application enregistrée, autorisations OAuth correctes et hôte régional attribué ; aucun secret dans les journaux visibles par le client |
| Audience et contenu | Administrateur/Auteur | Contenu publié, catalogue activé/partagé, groupe d’élèves correct et instance prévue |
| traitement des Identifiants | Développeur | Les ID proviennent de la table de découverte ; les ID de corps/chemin correspondent ; les ID d’instance/d’inscription source et cible restent distincts |
| Filtres par défaut | Développeur | Testez explicitement la valeur par défaut du cours uniquement et les types d’objet d’apprentissage/l’option de programme amélioré prévus |
| Pagination | Développeur | Remplir plusieurs pages sans modifier le contexte de la demande ; conserver les corps du POST ; arrêter les curseurs répétés ; lancer chaque numérisation ultérieure |
| Limites et inclusions | Développeur | Page de démarrage10 ; test d’une première inclusion/inclusion approfondie valide ; gestion des lots/chemins surdimensionnés sans substitution silencieuse |
| Différences entre les élèves et les administrateurs | Développeur/Administrateur d’intégration | Les chemins de rôle non pris en charge ne sont pas utilisés ; la réponse de l’administrateur n’implique pas l’accès des élèves ou leur inscription personnelle |
| Résultats d’inscription | Administrateur/Développeur | Les résultats existants, inscrits, en attente/d&#39;approbation et d&#39;instance sélectionnée sont traités par l&#39;état renvoyé réel |
| Commutateur d’instance | Auteur/Administrateur/Développeur | Configuration de cours prise en charge, cible valide différente, ID d’inscription de la cible retournée conservé, progression vérifiée |
| Inscriptions multiples | Auteur/Administrateur/Développeur | Paramètres de multi-inscription de cours et de compte, ID stockés distincts pour les inscriptions principale et supplémentaire, et création testée, changement et désinscription pour un élève qui possède deux inscriptions |
| Soumission d’activité | Auteur/Administrateur/Développeur | Module/session correct(e), propre inscription, autorisation d’envoi, référence de fichier chargé prise en charge et lecture de suivi |
| Épreuve externe | Administrateur/Développeur | Émetteur externe, inscription correcte des élèves, politique d’état/date de révision autorisée, URL de vérification lue sans supposer l’approbation |
| Commentaires et évaluation | Administrateur/Développeur | Formulaire d’instance actuel, achèvement/réussite pour le retour d’informations, forme de réponse correcte et demande d’évaluation par étoiles plate distincte |
| Succès vide | Développeur | Les corps vides Bookmark201, feedback204, activity/refresh200 et de désinscription ne déclenchent pas d’échecs d’analyse JSON |
| Actualisation adaptative de l’achèvement | Administrateur/Auteur/Développeur | Contenu adaptatif et workflow d’éligibilité prévu ; confirmation délibérée ; lecture rétrospective de la progression modifiée |
| Diagnostics et nouvelles tentatives | Développeur | État HTTP plus champs d’erreur réels, avertissements de métadonnées, retards de limitation et aucune nouvelle tentative d’écriture aveugle |
| Confidentialité | Administrateur/Administrateur/Développeur de l’intégration | Collecte/partage de données approuvé et jetons nettoyés, URL signées, dossiers utilisateur, envois et commentaires |

### Avant une modification de production

1. Identifiez l’élève, la formation, l’instance et l’action exacts, y compris la date d’accès au contenu ou l’instance cible sélectionnée.
2. Confirmez l&#39;approbation de l&#39;entreprise et l&#39;enregistrement actif par le biais de la GET/liste du rôle approprié.
3. Envoyez une seule fois les champs de requête/corps pris en charge du point de terminaison.
4. Lisez le résultat et enregistrez l’état/l’ID résultant réel.
5. Arrêtez et enquêtez sur une demande incorrecte, un refus d’éligibilité ou un résultat partiellement dépendant ; n’élargissez pas les autorisations ou ne modifiez pas la configuration du contenu simplement pour qu’une demande échoue réussisse.

## FAQ

**Un jeton d’administration peut-il appeler chaque opération d’élève ?**
Non. L’accès administrateur n’est pas un sur-ensemble. Utilisez le tableau de disponibilité pour la méthode/le chemin exact et l’attribution OAuth correcte. Le sélecteur de rôle de référence API ne modifie pas un jeton.

**Cette famille crée-t-elle ou modifie-t-elle des définitions de cours ?**
Il ne fournit pas d’interface CRUD de création d’objets d’apprentissage générale. `POST /learningObjects/query` est une lecture, et les écritures d&#39;inscription/soumission/retour d&#39;informations ont leurs propres objectifs spécifiques. Utilisez les workflows de création/produit pris en charge pour la configuration du contenu.

**Pourquoi les parcours d’apprentissage sont-ils absents de ma première liste ?**
La liste et la requête LO sont définies par défaut sur `course`. Demandez `learningProgram` explicitement et définissez `filter.ignoreEnhancedLP=false` lorsque vous avez besoin de programmes améliorés. Les règles d’audience/publication restent applicables.

**Où se trouve le nom de l&#39;objet d&#39;apprentissage ?**
Lisez `attributes.localizedMetadata[].name` pour les paramètres régionaux souhaités. Il ne s’agit pas d’un champ objet d’apprentissage `attributes.name` plat, et l’ordre des paramètres régionaux ne garantit pas que la première entrée correspond à la langue de l’élève.

**Comment obtenir un module d&#39;instance de cours ou un ID d&#39;inscription ?**
Utilisez le tableau identifiant de la section 6. Détail de l&#39;objet d&#39;apprentissage avec `include=instances` fournit des instances ; ajoutez `instances.loResources` pour les modules. Les listes d&#39;inscription des élèves ou des administrateurs fournissent des ID d&#39;inscription. Ne divisez pas et ne construisez pas d’ID.

**Pourquoi include ne retourne-t-il pas un objet complet ?**
Vérifiez que les opérations/rôles pris en charge incluent, que le chemin utilise des relations et que chaque liaison est mise en correspondance par type et par ID. Les données incluses manquantes ou non résolues ne prouvent pas automatiquement qu&#39;il n&#39;existe aucun objet. La visibilité et la configuration du compte s’appliquent toujours.

**Puis-je utiliser la liste des objets d’apprentissage pour développer chaque module ?**
Utilisez des demandes de détails/d&#39;instance pour les chemins `loResources`. Commencez à l&#39;objet d&#39;apprentissage choisi et développez `instances.loResources.resources` au lieu de dépendre de chemins de module restreints sur la liste/requête.

**Un véritable résultat d’abonnement ou de recommandation garantit-il l’inscription ?**
Non. L’abonnement au catalogue, la visibilité, l’éligibilité, la capacité, les conditions préalables, l’accès payant et l’inscription réelle sont distincts. Une lecture ne réserve pas de place ni d’apprentissage complet.

**Quel PATCH bascule les instances ?**
Utilisez `PATCH /enrollments?enrollmentId=...` avec un mappage `enroll` plat pour le workflow de cours/programme flexible pris en charge. `PATCH /enrollments/{id}` est une preuve de certification externe. Le PATCH d&#39;inscription administrateur modifie uniquement la date de fin d&#39;accès au contenu du cours.

**Comment inscrire un élève à une deuxième instance du même cours ?**
Envoyez la même demande d&#39;inscription avec l&#39;ID de l&#39;autre instance. Le cours et le compte doivent permettre les inscriptions multiples et l&#39;inscription principale de l&#39;élève doit être active. L&#39;opération d&#39;élève crée l&#39;inscription supplémentaire par défaut ; l&#39;opération d&#39;administrateur nécessite `allowMultiEnrollment=true`. Voir [Inscription multiple](#multi-enrollment).

**Pourquoi la demande d&#39;inscription a-t-elle renvoyé une inscription, mais rien de nouveau n&#39;est apparu ?**
Si l’élève a déjà une inscription dans l’instance demandée (principale ou supplémentaire, quel que soit l’état), l’API renvoie cette inscription au lieu d’une erreur. Comparez l&#39;ID retourné et `state` avec les inscriptions que vous détenez déjà.

**Quelle inscription change lorsque l’élève en a plusieurs ?**
Inscription principale. L&#39;instance dans `enrollmentId` ne choisit pas l&#39;inscription à déplacer, et aucune opération dans ce guide ne déplace une inscription supplémentaire. Voir [Inscription multiple](#multi-enrollment).

**Que signifie lastAccessDate dans le PATCH administrateur ?**
Il s’agit de la date de fin de l’accès au contenu, pas de la dernière activité de l’élève. Utilisez la limite d’horodatage prise en charge et lisez à nouveau le champ. Elle ne met pas à jour l&#39;avancement, le grade ou l&#39;état d&#39;achèvement.

**Les évaluations sont-elles identiques ?**
Non. Le retour d’informations L1 utilise les questions/le score du formulaire actuel et les vérifications d’achèvement/de réussite applicables, renvoyant 204 réponses vides. L’évaluation utilise un entier plat de 1 à 5 pour une inscription valide à un cours/programme et peut renvoyer un objet vide ou des points attribués.

**La liaison d&#39;une URL de fichier approuve-t-elle une soumission ou une certification ?**
Non. Les points de terminaison d’activité/d’épreuve lient des références de fichier prises en charge. La révision/l’approbation et l’achèvement sont des tâches distinctes. Lisez la cible et utilisez le workflow de l’administrateur/auteur applicable ; une URL ou un statut 200 repris n’est pas une preuve d’approbation.

**Pourquoi n’y a-t-il pas de fichier JSON après une modification réussie ?**
Plusieurs opérations renvoient intentionnellement des corps de succès vides. Les signets utilisent 201, les commentaires utilisent 204 et l’activité d’envoi/actualisation utilise 200. Suivez la lecture de confirmation du point de terminaison au lieu de nécessiter une ressource JSON.

**Que signifie la valeur -1 pour la liste d’attente ?**
Considérez-le comme non concluant/non disponible tant que l’inscription de l’élève et la liste d’attente ne sont pas confirmées. Les échecs de validation et de recherche peuvent également produire -1 avec HTTP 200. Il ne s&#39;agit pas d&#39;un résultat universel fiable et non attendu.

**Puis-je actualiser un cours terminé pour recalculer la progression ?**
Non. L’actualisation de l’achèvement est une mutation de l’élève pour les cours adaptatifs/programmes d’apprentissage éligibles. Il vérifie l’inscription, l’achèvement et l’éligibilité, et peut annuler le statut Terminé. Il ne s’agit pas d’une lecture en cache inoffensive.

**Un curseur peut-il être mon point de contrôle de synchronisation incrémentielle ?**
Non. Utilisez-le uniquement pour continuer la même séquence de requête. Démarrer une nouvelle analyse pour une exécution ultérieure ; ne la traitez pas comme un instantané stable, un point de contrôle durable ou un flux de suppression.

**Puis-je réutiliser les exemples d’ID et d’URL ?**
Non. Ils sont fictifs. Découvrez de vrais ID de compte via les points de terminaison répertoriés, exécutez le workflow de chargement pris en charge le cas échéant et testez les modifications avec vos propres enregistrements approuvés.

## Ressources supplémentaires

### Références API

- [Référence de l’API Swagger pour les États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Référence de l’API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Référence de l’API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manuel du développeur d’applications](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)

Utilisez l’hôte régional attribué au compte pour les demandes d’autorisation et d’API. Sélectionnez le rôle requis dans la référence et consultez les valeurs exactes d&#39;opération, de modèle et autorisées avant d&#39;ajouter un nouveau workflow.

### Configuration du produit et expérience de l’élève

- [Création, modification et publication de cours](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses)
- [Créer des instances de cours, inscrire des élèves et configurer les commentaires](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/courses)
- [Création et gestion des certifications](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/certifications)
- [Gestion des catalogues et du partage](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs)
- [Cours des élèves, changement d’instance et évaluations](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/courses)
- [Configuration de formulaires de retour d&#39;informations L1 réutilisables](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/l1-feedback-form)

Ces pages produit décrivent la configuration de l’interface utilisateur et les expériences prises en charge. Ils n’ajoutent pas de méthodes, d’autorisations, de champs inscriptibles ni de paramètres de requête à une opération d’API. Utilisez les règles de requête spécifiques au point de terminaison et au rôle de ce guide lorsque vous connectez ces expériences à votre application.
