---
title: API de profil d’inscription Adobe Learning Manager - Guide du développeur
description: Créez des profils d'inscription externes, intégrez des élèves externes et déplacez des élèves entre les profils.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: enrollment profile
guide_version: v3
endpoint_count: 7
http_methods:
  - GET
  - POST
  - PATCH
source-git-commit: 3c82d70e8e5056291636b22f0f03fc926236caca
workflow-type: tm+mt
source-wordcount: '12353'
ht-degree: 4%
---

# API de profil d’inscription Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Connectez des clients, des partenaires, des fournisseurs et d’autres élèves externes à Adobe Learning Manager. Les API de profil d’inscription vous aident à créer des profils d’inscription externes, à gérer leurs paramètres, à ajouter des élèves et à déplacer des élèves entre les profils.

Ce guide couvre sept opérations de la famille d&#39;API **profil d&#39;inscription**. Tous les sept nécessitent un jeton OAuth de contexte administrateur. Ils gèrent les inscriptions externes, et non les inscriptions aux cours ou aux parcours d’apprentissage.

**Avant de commencer :** utilisez un compte de test et des identités de test approuvées pour les modifications. Les paramètres de profil peuvent affecter l&#39;inscription, l&#39;état de l&#39;élève, les affectations du responsable et les notifications. Lisez les paramètres actuels avant le PATCH et lisez le résultat après chaque modification.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration et d’intégration](#admin-and-integration-setup-dependencies)
4. [Authentification, zones géographiques, confidentialité et sécurité en écriture](#authentication-regions-privacy-and-write-safety)
5. [Demandes, pagination, tri et limites](#requests-pagination-sorting-and-limits)
6. [Champs de ressources et référence d’identifiant](#resource-fields-and-identifier-reference)
7. [Point de terminaison 1 : GET /externalProfiles](#endpoint-1)
8. [Point de terminaison 2 : POST /externalProfiles](#endpoint-2)
9. [Point de terminaison 3 : GET /externalProfiles/{id}](#endpoint-3)
10. [Point de terminaison 4 : PATCH /externalProfiles/{id}](#endpoint-4)
11. [Point de terminaison 5 : GET /externalProfiles/{id}/users](#endpoint-5)
12. [Point de terminaison 6 : POST /externalProfiles/{id}/users](#endpoint-6)
13. [Point de terminaison 7 : POST /externalProfiles/{id}/users/{userId}](#endpoint-7)
14. [Ressources connexes et présentation](#related-resources-and-include-walkthrough)
15. [Résolution des erreurs](#troubleshoot-errors)
16. [Notes d’utilisation importantes](#important-usage-notes)
17. [Création de workflows communs](#build-common-workflows)
18. [Préparation pour le lancement](#prepare-for-launch)
19. [FAQ](#faq)
20. [Ressources supplémentaires](#additional-resources)

## Portée et mappage des ressources

Un profil d’inscription externe rassemble un lien d’inscription, un gestionnaire de profils, l’attribution de places, l’expiration et les paramètres d’inscription pour une audience externe. Un profil peut servir de nombreux élèves. La création d’un profil ne crée pas, en soi, un élève ni n’attribue de contenu d’apprentissage.

| Ressource ou concept | Signification | Distinction importante |
| --- | --- | --- |
| Profil d’inscription externe | La ressource `externalProfile` renvoyée par cette famille | Pas l&#39;attribut de fonction `profile` sur un `user` |
| Élève externe | Un ALM `user` associé à un profil d&#39;inscription externe | Pas un visiteur anonyme ni une ressource d’inscription à un cours |
| Gestionnaire de profils | L’élève identifié par l’e-mail du gestionnaire de profil lorsque l’utilisateur correspondant existe | Ne pas envoyer de remplacement de responsable lors de la création d’un utilisateur de profil |
| URL d’inscription | `url` généré pour un profil | Matériau d’enregistrement sensible ; pas un jeton d’accès OAuth |
| Clé d’accès | `accessKey` généré utilisé avec l&#39;URL d&#39;inscription | Non, l’ID de profil ne peut pas être pivoté via le PATCH de profil |
| Limite de places | Attribution de profil définie par `seatLimit` | Pas de limite de places pour une instance de cours |
| Nombre d’inscriptions | Nombre d’utilisateurs actifs associés au profil | Pas un nombre d&#39;inscriptions aux cours ou de chaque état utilisateur |
| Activé | Contrôle la disponibilité du profil et participe à l’activation/la suspension de l’élève | Différent de la suspension d’une nouvelle inscription |
| Suspendu | Arrête la nouvelle inscription via ce profil | N&#39;effectue pas l&#39;action d&#39;activation/de suspension à l&#39;échelle du profil de `enabled` |
| Expiration | Date d’expiration du profil | Le traitement des profils expirés peut désactiver le profil et suspendre ses utilisateurs |

### Limites de cette famille

Ces sept opérations ne permettent pas la suppression d’un profil, la création d’un GET à un seul membre sous le chemin d’accès du profil, les déplacements massifs d’utilisateurs, la gestion des mots de passe, une API de connexion, l’achèvement de la vérification par e-mail ou la gestion de l’inscription aux cours. Utilisez l’interface utilisateur d’administration prise en charge ou la famille d’API documentée séparément pour ces tâches. Ne déduisez pas les points de terminaison publics des actions de l’interface utilisateur.

## Référence rapide et matrice des rôles

Les chemins dans ce guide sont relatifs à votre hôte régional suivi de `/primeapi/v2`. Les noms et les valeurs sont sensibles à la casse. Les portées OAuth sont des attributions d’applications, pas simplement les rôles qu’une personne peut sélectionner dans l’interface ALM.

| # | Opération | Contexte de l’élève | Octroi OAuth administrateur | Réponse positive |
| --- | --- | --- | --- | --- |
| 1 | `GET /externalProfiles` | Non pris en charge | `admin:read` | `200` ; tableau `data` de `externalProfile` |
| 2 | `POST /externalProfiles` | Non pris en charge | `admin:write` | `200` ; un `externalProfile` |
| 3 | `GET /externalProfiles/{id}` | Non pris en charge | `admin:read` | `200` ; un `externalProfile` |
| 4 | `PATCH /externalProfiles/{id}` | Non pris en charge | `admin:write` | `200` ; un `externalProfile` |
| 5 | `GET /externalProfiles/{id}/users` | Non pris en charge | `admin:read` | `200` ; tableau `data` de `user` |
| 6 | `POST /externalProfiles/{id}/users` | Non pris en charge | `admin:write` | `200` ; un `user` |
| 7 | `POST /externalProfiles/{id}/users/{userId}` | Non pris en charge | `admin:write` | `201` ; aucun corps de réponse |

La référence API de l&#39;élève peut afficher le modèle `externalProfile` sans exposer ces opérations. Une définition de modèle n&#39;est pas autorisée à appeler un point de terminaison. L’accès à l’interface utilisateur d’auteur, de responsable ou d’administrateur d’intégration seul ne remplace pas le jeton de contexte administrateur requis et l’octroi OAuth. L’accès administrateur n’est pas un sur-ensemble universel d’API d’élève ; suivez les règles d’autorisation de chaque famille d’API.

Aucun taux de demandes d’administration spécifique au point de terminaison numérique n’est répertorié pour ces sept opérations. N’appliquez pas un taux de la famille d’API utilisateur ou des points de terminaison d’élève. Limitez la simultanéité des demandes et suivez les instructions de gestion des réponses de la section [Demandes, pagination, tri et limites](#requests-pagination-sorting-and-limits).

## Dépendances de configuration d’administration et d’intégration

### Préparation de l’intégration

1. L&#39;administrateur d&#39;intégration enregistre l&#39;application dans **Applications** et sélectionne les autorisations de lecture/écriture requises de l&#39;administrateur. Obtenez un jeton de contexte administrateur pour le compte prévu.
2. L’administrateur confirme la région du compte, l’audience externe et l’adresse e-mail prévue du gestionnaire de profil. Utilisez des adresses e-mail de test approuvées avant d’envoyer des notifications aux élèves.
3. Dans **Administrateur > Utilisateurs > Externes**, inspectez les profils existants, leur statut, leur expiration, les paramètres d&#39;inscription et les **places utilisées**. Réutilisez un profil approprié existant au lieu de créer des noms en double.
4. Confirmez si le compte nécessite un identifiant unique pour l’utilisateur. Déterminez quel système d’identité fournit cette valeur et quels champs actifs d’élève externe sont activés.
5. Décidez séparément si le profil doit être activé, si l’enregistrement doit être suspendu, si la vérification par e-mail est requise et quels domaines de messagerie peuvent s’enregistrer.
6. Enregistrez l’URL de l’image active et le paramètre d’inactivité avant tout PATCH de profil. L’omission de ces paramètres peut les effacer.

### Création ou inspection d’un profil dans l’interface utilisateur d’administration

L&#39;administrateur peut ouvrir **Utilisateurs > Externe > Ajouter** pour créer un profil d&#39;inscription externe. Les paramètres du profil incluent **Nom du profil**, **E-mail du responsable**, **Limite de places** et **Expiration**. L&#39;option d&#39;image et les **paramètres avancés** fournissent l&#39;image de profil, les conditions de connexion, les domaines autorisés et le paramètre de vérification par e-mail.

La page Utilisateurs externes fournit également le contrôle d&#39;état, l&#39;URL d&#39;inscription et **Actions > Pause / Reprendre**. Sélectionnez **Places utilisées** pour inspecter les élèves. Pour déplacer un élève sélectionné dans l&#39;interface utilisateur, utilisez **Actions > Modifier le profil**.

### Mappage de dépendance de configuration à API

| Propriétaire et paramètre | Impact de l’API | Recommandations relatives à l’intégration |
| --- | --- | --- |
| Administrateur d’intégration : autorisations d’application et jeton | Contrôle l’accès à l’API autorisé | Sélectionnez l’attribution OAuth requise ; la modification d’un sélecteur de rôle de référence ne modifie pas un jeton |
| Administrateur : état profil activé | La création d’utilisateurs rejette les profils désactivés ; la modification de l’état peut activer ou suspendre les utilisateurs du profil | Vérifier l&#39;impact sur l&#39;élève avant de modifier `enabled` |
| Administrateur : pause/reprise | La création d’utilisateurs rejette les profils en pause | Utiliser `paused` pour gérer les nouvelles inscriptions, et non comme substitut d&#39;une décision d&#39;état activé |
| Administrateur : attribution de places | Affecte les nouveaux utilisateurs et se déplace dans le profil | Inspect **Places utilisées** et familiarisez-vous avec les différentes règles de comptage décrites à la section 5 |
| Administrateur : expiration du profil | Affecte l&#39;enregistrement et le traitement du cycle de vie du profil expiré | Le seul report de la date ne réactive pas les utilisateurs suspendus |
| Administrateur : adresse e-mail du responsable et abonnement | Affecte les relations hiérarchiques ; les changements de responsable nécessitent un membre de profil existant éligible | Vérifier la liste des membres avant de modifier `managerEmail` |
| Administrateur : domaines autorisés | Restreint les domaines de messagerie des nouveaux utilisateurs | Utiliser des valeurs de domaine approuvées exactes telles que `@example.com` |
| Administrateur : vérification par e-mail | Affecte les jetons de vérification et les notifications des élèves | La création d’un utilisateur n’est pas une preuve que l’élève a vérifié l’adresse électronique |
| Administrateur : paramètre d’inactivité | Contrôle la suppression automatique des élèves externes inactifs ; voir l’avertissement à la section 6 | Conserver la valeur `loginRequired` actuelle lors de la mise à jour d&#39;un autre paramètre. Ne définissez pas de valeur à moins que la suppression des élèves inactifs ne soit approuvée |
| Administrateur : image de profil | Une valeur d’image de PATCH omise peut supprimer l’image existante | Conserver le `imageUrl` actuel lorsque l&#39;image doit rester |
| Administrateur : UUID du compte et configuration des champs actifs | Affecte les identifiants uniques requis et les champs utilisateur externe acceptés | Ne supposez pas que les paramètres d’identité d’un compte s’appliquent à un autre |
| Administrateur : paramètres de ludification | La participation au profil dépend également de la configuration du compte | `gamificationEnabled` sur cette ressource est un paramètre de profil, pas un moyen de contourner la configuration du compte |

Un auteur ne possède pas de paramètres de profil externe et ne peut pas corriger une erreur d’octroi, de jeton ou de format JSON OAuth à l’aide des commandes de création. L’administration des profils et la création de contenu sont des tâches distinctes.

## Authentification, zones géographiques, confidentialité et sécurité en écriture

Utilisez l’hôte affecté à votre compte ALM pour les demandes d’autorisation et d’API. Ne sélectionnez pas une autre zone géographique pour contourner un problème d’autorisation ou de visibilité des données.

### Test dans la référence API Swagger

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Ouvrez la référence pour la région de votre compte. Dans **Sélectionner un rôle**, choisissez **Administrateur** pour les sept opérations de ce guide. La sélection de **Élève** ne met pas les opérations à la disposition d&#39;un jeton d&#39;élève.
2. Sélectionnez **Autoriser** et utilisez le compte correspondant et les autorisations d&#39;application approuvées. Conserver les jetons et les secrets d’application privés.
3. Développez le **profil d&#39;inscription**, ouvrez l&#39;opération, puis entrez le chemin d&#39;accès et les valeurs de requête. Pour une opération JSON-body, utilisez l’exemple de corps de requête distinct dans sa section de point de terminaison après avoir remplacé les valeurs factices.
4. Sélectionnez **Tester !** pour envoyer la demande. Inspect **URL de demande**, valeur **Curl** générée, état HTTP et corps de la réponse. La valeur Courbure est affichée par référence ; il n’est pas nécessaire de copier ou d’exécuter ce repère.
5. Confirmez l’hôte régional et le compte prévu. Biffez les jetons d’accès, les informations personnelles, les clés d’accès et les URL d’enregistrement avant de partager la demande ou la réponse.

**Essayez-le ! envoie une demande réelle.** Utilisez un compte de test pour la création, les modifications de profil, la création d’utilisateurs et les déplacements. Les exemples ci-dessous utilisent des pseudo-identifiants, des adresses e-mail et des identifiants uniques. Remplacez-les par les valeurs approuvées de votre compte ; les exemples de valeurs n’établissent pas qu’une demande aboutira. Les exemples de réponse sont des illustrations raccourcies, et non des exportations de compte ou une garantie que chaque attribut facultatif s’affiche.

### En-têtes

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour les trois écritures JSON-body, utilisez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Le POST de déplacement utilisateur n&#39;a **aucun corps**. Ne remplacez pas son paramètre de requête `targetEPId` requis par un attribut JSON.

### Confidentialité et privilèges minimaux

- Conservez les jetons d’administration sur un serveur principal approuvé. N’exposez pas un point de terminaison de transfert qui permet à un navigateur de soumettre un profil ou des ID utilisateur arbitraires sous vos identifiants d’administrateur.
- Les e-mails du gestionnaire de profil, les listes de membres, les champs actifs, les métadonnées et les relations de reporting peuvent contenir des informations personnelles ou organisationnelles. Récupérez et conservez uniquement ce dont votre application a besoin.
- Considérez `accessKey` et le `url` généré comme des matériaux d&#39;inscription. Partagez une URL d’inscription valide uniquement avec le public visé ; ne la mettez pas dans des journaux ou des analyses publics.
- Une URL d&#39;inscription n&#39;est pas autorisée à appeler des API d&#39;administration. Ne joignez pas de jetons de support lors du partage d’un lien d’enregistrement.
- Utiliser le profil et les ID utilisateur renvoyés pour le compte prévu. N’essayez pas de déplacer des utilisateurs entre des comptes avec ce workflow.

### Traitement sûr des écritures

Lisez la cible avant de la mettre à jour ou de la déplacer. Conservez les modifications et les paramètres d’origine dans l’enregistrement des opérations de l’intégration. Ces demandes ne fournissent pas de clé de prévention des doublons documentée.

Une modification du gestionnaire de profils peut être effectuée avant qu&#39;un autre champ de PATCH fourni soit rejeté. La création d’utilisateurs externes inclut également les mises à jour de suivi. Après une erreur, un dépassement de délai ou une réponse interrompue, lisez le profil ou l’état de l’utilisateur avant de décider de réessayer. Ne pas supposer qu’une réponse manquée signifie qu’aucun changement n’est survenu.

Pour une réponse de déplacement `201` sans corps, ne tentez pas d&#39;analyser une chaîne vide au format JSON. Confirmez le résultat avec des lectures séparées.

## Demandes, pagination, tri et limites

### Formats de demande

| Opération | Format de la demande | Règle importante |
| --- | --- | --- |
| `POST /externalProfiles` | `data.type` et `data.attributes` | Type `externalProfile` ; quatre attributs requis |
| `PATCH /externalProfiles/{id}` | `data.id`, `data.type` et `data.attributes` | L’ID du corps doit identifier le même profil que le chemin d’accès ; il conserve les paramètres qui ne doivent pas être effacés |
| `POST /externalProfiles/{id}/users` | `data.type` et `data.attributes` | Type `user` ; nom et adresse e-mail requis ; pas de remplacement par `data.id` ou par le responsable |
| `POST /externalProfiles/{id}/users/{userId}` | Paramètres de chemin d’accès et de requête | `targetEPId` requis ; **aucun corps** |
| Toutes les opérations de GET ici | Parcours et paramètres de requête pris en charge | Aucun corps de requête |

Utilisez l&#39;objet `data` externe exactement comme indiqué dans les exemples d&#39;écriture. Un inventaire de champs de réponse n’est pas une liste de champs accessibles en écriture. Ne copiez pas une réponse de GET complète, une URL d’inscription générée, une clé d’accès, un nombre ou des relations dans une demande de création.

### Pagination et tri

Seules la liste des profils et la liste des utilisateurs de profil sont paginées dans cette famille.

| Paramètre ou comportement | Liste des profils | Liste Profil-utilisateur |
| --- | --- | --- |
| `page[offset]` | Entier non négatif ; valeur par défaut `0` | Entier non négatif ; valeur par défaut `0` |
| `page[limit]` | `10` par défaut ; jusqu&#39;à `100` sans `include` | `10` par défaut ; jusqu&#39;à `100` sans `include` |
| `page[cursor]` | Non prise en charge | Non prise en charge |
| Filtre de lot `ids` | Non prise en charge | Non prise en charge |
| `sort` contrôlé par demande | Non pris en charge ; les profils sont répertoriés par nom croissant | Non pris en charge ; ne dépend pas d&#39;un ordre de membres stable |
| `include` | Pas d’extension des ressources associées | Pas d’extension des ressources associées |

Commencez par `page[limit]=10`. Utilisez un format de page positif pour la numérisation. Une valeur `include` non vide réduit la validation de la limite de pages à `10` mais n&#39;active pas l&#39;extension sur ces points de terminaison ; laissez `include` désactivé.

Pour une page sans inclusion plus grande :

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=100
```

Pour la page de décalage suivante, conservez le compte, le rôle, les filtres et le format de page. Préférez un `links.next` renvoyé lorsqu&#39;il est présent. Si l’application avance, elle se décale d’elle-même, avance en fonction du format de page demandé, se prémunit contre la répétition de pages et rapproche les résultats par type de ressource et ID.

Les listes ne sont pas un flux de modifications durable ni un instantané stable. Les enregistrements, les déplacements, les changements d&#39;état ou les exclusions simultanés peuvent modifier une analyse. Ne stockez pas de décalage comme point de contrôle de synchronisation durable. Les curseurs d’autres points de terminaison ALM ne sont pas non plus des points de contrôle de synchronisation durables et ne sont pas des entrées pour ces listes.

### États utilisateur et nombre de places

| Valeur ou action | Utilisateurs comptés ou renvoyés |
| --- | --- |
| Profil `enrollmentCount` | Utilisateurs de profil actifs |
| Liste de membres sans `filter.userStates` | `ACTIVE`, `DELETED` et `SUSPENDED` |
| Liste de membres avec `filter.userStates=ACTIVE` | Utilisateurs actifs uniquement |
| Vérification de la capacité d’un nouveau profil utilisateur | Nombre actif par rapport à la limite de sièges |
| Passer à un profil cible | Les utilisateurs actifs et suspendus cibles consomment la capacité vérifiée par le déplacement |

La longueur de liste de membres par défaut n&#39;est donc pas interchangeable avec `enrollmentCount` ou la capacité de déplacement disponible. Les utilisateurs purgés sont exclus des résultats de membre, et les exclusions peuvent raccourcir une page. Une liste vide n’est pas la preuve que le profil fourni existe.

### Limites et gestion des réponses

| Saisie ou comportement | Règle |
| --- | --- |
| Nom du profil | `25` caractères maximum ; utilisez une valeur raccordée significative |
| `seatLimit` | Numéro JSON intégral de `1` à `99998` |
| Expiration du profil fourni | Date future strictement avant le `2032-12-31T18:29:59.999Z` |
| Identifiants de profil et de cible de déplacement | Chaînes numériques obtenues à partir de lectures ou de la création de profils |
| Déplacement de membre | Un utilisateur de chemin d’accès par demande, et non une baie ou un lot |
| Format de page sans `include` | Jusqu&#39;à `100` ; `10` par défaut |
| Inclusions imbriquées dans cette famille | Non pris en charge ; aucune profondeur d’inclusion ne s’applique |
| Taux d’administration spécifique au point de terminaison | Aucun taux numérique n&#39;est répertorié |

Envoyez les dates sous forme d&#39;horodatage de style UTC, par exemple `2028-12-31T18:29:59.000Z`. Choisissez une valeur future dans la limite autorisée plutôt que de réutiliser une ancienne date d’exemple. Envoyez des nombres et des valeurs booléennes au format JSON et Booléens, et non des chaînes entre guillemets.

Ne considérez pas l’absence de taux de critère d’évaluation numérique comme une utilisation illimitée. Pour une réponse HTTP `429`, respectez `Retry-After` lorsqu&#39;elle est fournie et réduisez la simultanéité. Rapprochez les résultats d&#39;écriture avant de réessayer ; utilisez les tentatives limitées uniquement lorsque l&#39;opération et l&#39;échec le rendent approprié. Corrigez les erreurs d’entrée avant de les soumettre à nouveau.

## Champs de ressources et référence d’identifiant

### attributs externalProfile

Une réponse de profil place son identifiant et son type de ressource dans `data.id` et `data.type`. Les champs ci-dessous sont situés sous `data.attributes`. Les valeurs facultatives peuvent être absentes ; les réponses de création ne remplacent pas un GET de suivi lors de la confirmation des valeurs par défaut stockées.

| Attribut | Type JSON | Signification et consignes de rédaction |
| --- | --- | --- |
| `name` | String | Obligatoire lors de la création ; 25 caractères maximum ; peut être mis à jour |
| `managerEmail` | String | Obligatoire lors de la création ; sa modification ultérieure nécessite un membre actif existant éligible du profil activé |
| `seatLimit` | Entier | Obligatoire lors de la création ; les valeurs autorisées `1` à `99998` peuvent être mises à jour |
| `expiry` | Horodatage de chaîne | Obligatoire lors de la création ; une nouvelle valeur fournie doit être datée du futur et inférieure à la limite supérieure |
| `enabled` | Booléen | Par défaut, un nouveau profil est omis lorsqu&#39;il est défini sur `true`. Sa modification peut affecter l&#39;état membre |
| `paused` | Booléen | Les nouveaux profils commencent sans pause ; modifiez-les via un PATCH après leur création et non en vous basant sur une valeur de création |
| `allowedDomains` | Tableau de chaînes | Suffixes d&#39;e-mail approuvés tels que `@example.com`. Une adresse e-mail est acceptée lorsqu’elle se termine par une valeur répertoriée ; la comparaison respecte la casse. Toujours inclure le `@` de début : une valeur telle que `example.com` accepte également `user@notexample.com` et `@example.com` n&#39;accepte pas les sous-domaines tels que `user@mail.example.com`. Un tableau vide supprime la restriction de domaine |
| `verifyEmail` | Booléen | La valeur par défaut est `false` pour un nouveau profil ; active le workflow de vérification par e-mail lorsque la valeur est True |
| `gamificationEnabled` | Booléen | La valeur par défaut est `false` pour un nouveau profil ; la participation au profil fonctionne avec la configuration du compte |
| `loginRequired` | Entier | Période de suppression automatique en jours ; la plage stockée est comprise entre 0 et 65535. Elle s’applique uniquement lorsque la valeur est supérieure à 0 et si vous omettez une valeur, aucune limite n’est spécifiée. Voir l’avertissement ci-dessous. L’omettre du PATCH efface le paramètre actif |
| `imageUrl` | URL de chaîne | Référence de l’image de profil ; l’omettre du PATCH peut supprimer l’image active |
| `enrollmentCount` | Entier | Nombre d’utilisateurs actifs ; les valeurs fournies sont ignorées lors de la création du profil et du PATCH |
| `accessKey` | String | Clé d&#39;accès à l&#39;inscription générée ; ne peut pas être modifiée par PATCH |
| `url` | URL de chaîne | URL d&#39;inscription générée ; utilisez la valeur renvoyée plutôt que d&#39;en créer une |

>[!WARNING]
>
>`loginRequired` contrôle la suppression automatique.** Alors qu&#39;un profil est activé et que `loginRequired` est supérieur à 0, un processus planifié supprime les élèves externes actifs du profil qui n&#39;ont aucun rôle supplémentaire et dont la dernière connexion enregistrée est antérieure à ce nombre de jours. Définissez `loginRequired` uniquement lorsque l&#39;administrateur a approuvé la suppression d&#39;élèves inactifs. Omettez-le lorsque vous ne souhaitez pas que la suppression soit automatique et que vous ne copiez pas une valeur d’un exemple ou d’un autre profil.

La ressource de profil n&#39;a pas de relations à développer. Utilisez `data.type = externalProfile` ; n&#39;ajoutez pas `attributes.type` comme paramètre d&#39;inscription ou comme autre discriminateur de ressources.

### Règles de conservation du PATCH de profil

| Champ | Lorsque cette option est omise du PATCH | Changement délibéré |
| --- | --- | --- |
| `name`, `managerEmail`, `expiry` | Valeur actuelle conservée ; les chaînes vides la conservent également | Indiquez la nouvelle valeur et respectez ses règles de validation |
| `seatLimit` | Valeur actuelle conservée | Fournir un entier autorisé |
| `accessKey` | Valeur actuelle conservée ; une chaîne vide la conserve également | La rotation n&#39;est pas prise en charge ; une autre clé fournie non vide est rejetée |
| `allowedDomains` | Liste actuelle conservée | Fournissez la liste de remplacement ; `[]` supprime la restriction |
| `enabled`, `paused`, `verifyEmail`, `gamificationEnabled` | Valeur actuelle conservée | Fournir `true` ou `false` délibérément |
| `imageUrl` | L’image actuelle peut être supprimée | Copiez l’URL actuelle si l’image doit rester |
| `loginRequired` | Le paramètre d’inactivité actuel est effacé | Copiez la valeur du jour en cours si elle doit rester |
| `enrollmentCount` | Paramètre non accessible en écriture | Ne l’envoyez pas |

>[!IMPORTANT]
>
>Lisez d’abord le profil. Conservez l’URL de l’image et la période d’inactivité actuelles lors de la mise à jour d’un champ indépendant. Conserver les mêmes noms de champ ne signifie pas que chaque champ omis se comporte comme une mise à jour partielle ordinaire.

### Champs de réponse utilisateur

Les listes de membres et les réponses de création renvoient `user`, et non `externalProfile`, et non une ressource composite profil-utilisateur. `data` est un tableau pour une liste de membres et un objet pour la création d&#39;utilisateurs.

| Attribut ou relation | Type JSON | Signification |
| --- | --- | --- |
| `attributes.name`, `attributes.email` | Chaînes | Identité de l’élève et nom d’affichage |
| `attributes.userUniqueId` | String | Valeur d&#39;identité unique définie par le compte ; non `data.id` |
| `attributes.userType`, `attributes.state` | Chaînes | Population d’utilisateurs et état d’utilisateur actuel ; les entrées créées utilisent `EXTERNAL` et `ACTIVE` |
| `attributes.profile` | String | La valeur du profil utilisateur/de la fonction n’est pas un ID de profil externe |
| `attributes.avatarUrl`, `attributes.bio` | Chaînes | Référence et biographie de l’avatar |
| `attributes.uiLocale`, `attributes.contentLocale`, `attributes.timeZoneCode` | Chaînes | Préférences d’affichage utilisateur, de langue du contenu et de fuseau horaire |
| `attributes.fields`, `attributes.metadata` | Objets | Champs actifs et métadonnées utilisateur configurés |
| `attributes.roles` | Tableau de chaînes | Étiquettes de rôle d’utilisateur, et non autorisations OAuth |
| `attributes.lastLoginDate` | Chaîne d’horodatage | Date de connexion enregistrée lors du retour |
| `attributes.pointsEarned`, `attributes.pointsRedeemed` | Entiers | Valeurs de point de ludification lorsqu’elles sont renvoyées |
| `attributes.gamificationEnabled` | Booléen | Valeur de ludification de l’utilisateur lorsqu’elle est renvoyée |
| `attributes.enrollOnClick` | Booléen | Préférence d’inscription de l’utilisateur |
| `attributes.preferredResolution` | String | Préférence de résolution utilisateur |
| `attributes.binUserId` | String | Identifiant utilisateur binaire lors du renvoi ; pas l’ID utilisateur du chemin numérique |
| `relationships.account.data` | Objet d&#39;identifiant de ressource | Liaison de compte avec `type=account` et son `id` |
| `relationships.manager.data` | Objet d&#39;identifiant de ressource | Liaison du responsable avec `type=user` et son `id`, lorsqu&#39;elle est renvoyée |

Il s’agit d’un inventaire des champs de réponse, et non de l’autorisation d’envoyer toutes ces valeurs lors de la création de l’utilisateur. Utilisez les entrées de création documentées dans [Point de terminaison 6](#endpoint-6) et utilisez les API utilisateur documentées séparément pour d&#39;autres tâches de gestion des utilisateurs.

### Où obtenir chaque identifiant

| Valeur utilisée dans ce guide | Où l’obtenir | Comment utiliser le médicament |
| --- | --- | --- |
| ID de profil source, tel que `22001` | `GET /externalProfiles` -> chaque `data[].id` ou `POST /externalProfiles` -> `data.id` | Chemin d’accès au PATCH/détail du profil et profil source pour les appels de membres |
| ID de profil cible, tel que `22002` | Même liste de profils ou réponse de création du profil cible ; confirmez avec `GET /externalProfiles/{id}` | Valeur de requête `targetEPId` pour un déplacement |
| ID utilisateur membre, tel que `74002` | `GET /externalProfiles/{id}/users` -> chaque `data[].id`, ou création de membre -> `data.id` | Chemin de déplacement `{userId}` et recherche `GET /users/{id}` |
| ID utilisateur du gestionnaire de profils, tel que `74001` | Liste des utilisateurs du profil ou réponse d&#39;un utilisateur autorisé `relationships.manager.data.id` | Recherche d’utilisateur distincte ; identification de l’adresse e-mail correcte du responsable et non d’une création personnalisée |
| ID de compte, tel que `1001` | Réponse de l&#39;utilisateur autorisé -> `relationships.account.data.id` | Faire correspondre une ressource de compte incluse ; il ne s’agit pas d’un paramètre d&#39;entrée vers ces sept points de terminaison |
| Existant `userUniqueId` | Autorisé `GET /users/{id}` -> `data.attributes.userUniqueId` | Réconciliation des identités ; ne la remplacez jamais par la valeur numérique `data.id` |
| `userUniqueId` du nouvel élève | Système d’identité responsable de la valeur unique approuvée du nouvel élève | Indiquez quand le compte cible l’exige ; un nouvel utilisateur n’a pas d’ID utilisateur ALM existant à rechercher |
| Adresse e-mail du responsable pour une modification | Le membre actif existant a renvoyé `attributes.email` ; utilisez un `GET /users/{id}` autorisé si nécessaire | Fournissez `managerEmail` uniquement après avoir vérifié l&#39;appartenance et l&#39;état du profil |

Stockez les ID tels qu’ils sont renvoyés, sous forme de chaînes. Il est déconseillé de dériver un ID utilisateur d’une URL d’inscription, de créer un ID à partir d’un e-mail, de fractionner des ID de ressources non liés ou de confondre une clé d’accès avec un ID de profil. Ces opérations n’utilisent pas d’ID de cours, de parcours d’apprentissage, de certification, de module ou d’inscription à un cours.

## Point de terminaison 1

**GET /externalProfiles**

Répertoriez les profils d&#39;inscription externes du compte de l&#39;administrateur authentifié. Utilisez cette opération pour découvrir les ID de profil et inspecter les paramètres d’enregistrement avant d’effectuer une modification.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge |
| Octroi OAuth administrateur | `admin:read` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | Aucune |
| Succès | `200` ; tableau `data` de ressources `externalProfile` |
| Pagination | Décalage ; décalage par défaut `0`, limite `10` |
| Tri | Nom de profil croissant ; aucun paramètre de requête `sort` pris en charge |
| Inclure | Pas d’extension des ressources associées |

### Paramètres

| Paramètre | Lieu | Obligatoire | Saisie par défaut et acceptée |
| --- | --- | --- | --- |
| `page[offset]` | Requête | Non | `0`; entier non négatif |
| `page[limit]` | Requête | Non | `10` ; utilisez une valeur positive jusqu&#39;à `100` sans `include` |

Aucun paramètre d’ID de compte n’est requis : le contexte authentifié détermine le compte. Il n&#39;y a pas d&#39;entrée de tri contrôlée par demande ou de recherche par nom `ids`, `page[cursor]` prise en charge pour cette opération.

### Demander sans inclure

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse abrégée

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "22001",
      "type": "externalProfile",
      "attributes": {
        "name": "Partner Academy",
        "managerEmail": "casey.chen@example.com",
        "seatLimit": 50,
        "enrollmentCount": 0,
        "expiry": "2028-12-31T18:29:59.000Z",
        "enabled": false,
        "paused": false,
        "allowedDomains": ["@example.com"],
        "verifyEmail": true,
        "gamificationEnabled": false
      }
    }
  ]
}
```

Copiez `data[].id` pour une lecture de profil, un PATCH, une liste de membres ou un déplacement source/cible ultérieur. Lire `enrollmentCount` en tant que nombre d&#39;utilisateurs actifs, et non pas en tant que taille d&#39;une exportation de membres tous états. Traitez toutes les clés d’accès et URL d’inscription retournées comme sensibles, même si elles sont omises de cet exemple.

### Pagination, erreurs et mises en garde

Suivez `links.next` lorsqu&#39;il est retourné, en conservant le même contexte de demande. Une liste de profils de compte vide est un résultat valide. N’utilisez pas d’ordre des pages ou de décalage comme point de contrôle de synchronisation.

Des décalages négatifs, des formats de nombre non valides et des limites de pages excessives génèrent des erreurs d&#39;entrée ; une page au-dessus du plafond accepté produit `400` avec le titre `Page limit exceeded`. Un rôle non autorisé produit `401` avec le titre `Unauthorized Access`. Utilisez la section [Dépannage des erreurs](#troubleshoot-errors) pour connaître les étapes de résolution ordonnées.

Si les profils attendus sont absents, confirmez d&#39;abord le contexte du compte et du jeton, puis demandez à l&#39;administrateur d&#39;inspecter **Utilisateurs > Externe**. Le fait de passer à un jeton d&#39;élève ou d&#39;ajouter `include=users` ne fera pas de la liste de profils une API d&#39;élève ou de liste de membres.

## Point de terminaison 2

**POST /externalProfiles**

Créez un profil d&#39;inscription externe et obtenez son ID de profil et l&#39;URL d&#39;inscription générée. Cela ne crée pas son responsable en tant qu’utilisateur et n’inscrit personne dans le contenu d’apprentissage.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge |
| Octroi OAuth administrateur | `admin:write` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | Objet JSON requis avec `data` externe |
| Succès | `200` ; une ressource `externalProfile` |
| Pagination, tri, inclure | Sans objet ; aucune extension des ressources associées |

### Conditions préalables et valeurs à remplacer

1. L&#39;administrateur d&#39;intégration fournit un jeton de contexte administrateur approuvé avec `admin:write`.
2. L&#39;administrateur vérifie **Utilisateurs > Externe** pour un profil existant portant le nom prévu et examine l&#39;attribution de places demandée. Les noms de profil doivent être distincts au sein du compte.
3. Choisissez une adresse e-mail de responsable et des paramètres de domaine approuvés. L’adresse e-mail du responsable n’a pas à identifier un élève déjà créé au moment de la création du profil ; la création de ce profil ne crée pas cet élève.
4. Remplacez le nom d’exemple, l’adresse e-mail, le domaine, l’expiration, le nombre de sièges et les paramètres facultatifs par les valeurs de test prévues. Le nom doit tenir dans les 25 caractères et l’expiration doit être datée dans la limite prise en charge.
5. Cet exemple montre comment créer explicitement un profil **désactivé** afin que ses paramètres puissent être vérifiés avant de l&#39;activer. Si `enabled` est omis, un nouveau profil prend par défaut la valeur `true`.

### Champs de demande

| Champ | Obligatoire | Règle de saisie |
| --- | --- | --- |
| `data.type` | Oui | Littéral `externalProfile` |
| `data.attributes.name` | Oui | Chaîne non vide, 25 caractères maximum |
| `data.attributes.managerEmail` | Oui | Chaîne d’e-mail valide |
| `data.attributes.expiry` | Oui | Horodatage futur strictement avant `2032-12-31T18:29:59.999Z` |
| `data.attributes.seatLimit` | Oui | Numéro JSON intégral de `1` à `99998` |
| `data.attributes.enabled` | Non | Booléen ; `true` par défaut |
| `data.attributes.allowedDomains` | Non | Tableau de chaînes de suffixes de domaine approuvées ; absent/vide signifie aucune restriction de domaine |
| `data.attributes.verifyEmail` | Non | Booléen ; `false` par défaut |
| `data.attributes.gamificationEnabled` | Non | Booléen ; `false` par défaut |
| `data.attributes.loginRequired` | Non | Délai de suppression automatique en jours ; voir l’avertissement à la section 6. Omettez-le, sauf si vous prévoyez de le supprimer automatiquement |
| `data.attributes.imageUrl` | Non | Référence existante approuvée à l’image de profil, lorsqu’elle est utilisée ; pas de téléchargement d’image |

Ne pas envoyer `data.id`, `enrollmentCount`, `accessKey` ou `url` en tant que paramètres de création. Le profil démarre sans pause ; si nécessaire, marquez une pause dans le PATCH après sa création.

### Procédé et chemin

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### corps de la requête JSON

```json
{
  "data": {
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Réponse abrégée

La clé et l’URL ci-dessous sont des exemples de valeurs délibérément inutilisables. Utilisez les valeurs renvoyées réelles uniquement dans votre processus d&#39;inscription approuvé.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "accessKey": "example-access-key-not-valid",
      "url": "https://learningmanager.adobe.com/eplogin?groupid=22001&accesskey=example-access-key-not-valid"
    }
  }
}
```

### Confirmer le résultat

1. Enregistrez le `data.id` renvoyé ; ne le calculez pas à partir du nom ou de l&#39;URL d&#39;inscription.
2. Appelez `GET /externalProfiles/{id}` avec cet ID et un jeton `admin:read`. Confirmez le nom, l’adresse électronique du responsable, l’expiration, les places, l’état activé, la liste de domaines, les paramètres de vérification et la période d’inactivité.
3. Dans **Administrateur > Utilisateurs > Externe**, inspectez le nouveau profil et ses paramètres. L’exemple reste désactivé jusqu’à ce qu’un changement d’état activé intentionnel soit effectué.
4. Activez-le via le PATCH pris en charge ou l’interface utilisateur d’administration uniquement lorsqu’il est prêt pour l’enregistrement. Vérifiez l’URL renvoyée/actuelle avant de la partager avec le public approuvé.

### Erreurs et mises en garde

Les attributs obligatoires manquants produisent `400` avec le titre `Field Missing` ; les détails identifient un champ manquant. Les types d&#39;attributs non valides produisent `Field Type incorrect`. La validation du nom/de l’adresse e-mail/de la date, les noms de profil en double et les vérifications d’attribution de licences de compte peuvent rejeter la demande. La plage de sièges de l&#39;entier est plus étroite que le simple fait d&#39;accepter un nombre positif.

La validation des quatre valeurs fournies se poursuit par le biais du nom, de l’adresse e-mail du responsable, de l’expiration et de la limite de places après l’analyse des champs de demande. Corrigez toutes les valeurs requises ; ne faites pas dépendre une application de l’ordre de plusieurs erreurs de champs manquants. Voir la section [Résolution des erreurs](#troubleshoot-errors).

L’activation d’un profil peut déclencher des notifications au gestionnaire de profils. Si une réponse est interrompue, lisez la liste des profils et établissez une correspondance avec l’enregistrement prévu avant d’en créer un autre. Ne relisez pas automatiquement la création du profil après un délai d’expiration.

## Point de terminaison 3

**GET /externalProfiles/{id}**

Récupérez les paramètres d&#39;un profil d&#39;inscription externe. Utilisez cet appel avant le PATCH, avant de partager une URL d&#39;inscription et avant de sélectionner une cible de déplacement.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge |
| Octroi OAuth administrateur | `admin:read` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | Aucune |
| Succès | `200` ; une ressource `externalProfile` |
| Pagination, tri, inclure | Sans objet ; aucune extension des ressources associées |

### Paramètres

| Paramètre | Lieu | Obligatoire | Entrée et source |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | ID de profil numérique de `GET /externalProfiles` -> `data[].id`, ou création de profil -> `data.id` |

### Demander sans inclure

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse abrégée

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "enrollmentCount": 0,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": false,
      "paused": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### Comment utiliser le résultat

Lire `data.attributes`, et non `data.relationships.manager` ou une clé générique `model`. Le gestionnaire de profil est représenté par l’attribut d’adresse e-mail ; la liste des membres est un point de terminaison distinct.

Conservez l&#39;URL de l&#39;image active, si elle est présente, et la valeur `loginRequired` active avant le PATCH. Inspect `enabled`, `paused` et `expiry` séparément : une valeur activée n’annule pas une pause ou une date d’enregistrement expirée.

### Erreurs et mises en garde

Un ID de profil non numérique produit `400` avec le titre `Incorrect field value`. Un ID numérique qui n&#39;existe pas (par exemple sur `GET /externalProfiles/{id}`) produit HTTP `404` avec le titre générique `An internal error occurred` ; il n&#39;y a pas de titre dédié introuvable. Un rôle non autorisé produit `401` avec le titre `Unauthorized Access`. Si un ID fourni ne peut pas être récupéré, redécouvrez le profil avec la liste des profils du compte et demandez à l&#39;administrateur de vérifier **Utilisateurs > Externe**.

Une réponse vide de `GET /externalProfiles/{id}/users` ne remplace pas cette vérification de l&#39;existence/des paramètres. Les attributs et les liens facultatifs peuvent être omis dans les réponses raccourcies ; ne déduisez pas un ID utilisateur de responsable de `managerEmail` ou un paramètre d&#39;image d&#39;un avatar d&#39;utilisateur non associé.

## Point de terminaison 4

**PATCH /externalProfiles/{id}**

Mettez à jour les paramètres d’inscription d’un profil, notamment son état activé/suspendu, ses places, son expiration, ses domaines autorisés, sa vérification, son paramètre d’inactivité, sa référence d’image ou le gestionnaire de profils éligible.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge |
| Octroi OAuth administrateur | `admin:write` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | Objet JSON requis avec `data.id`, `data.type` et les attributs prévus |
| Succès | `200` ; une ressource `externalProfile` |
| Pagination, tri, inclure | Sans objet ; aucune extension des ressources associées |

**Lire avant le PATCH :** omettre `imageUrl` permet de supprimer l&#39;image existante, y compris sa ressource d&#39;image stockée. L&#39;omission de `loginRequired` efface le paramètre d&#39;inactivité. Copiez leurs valeurs actuelles dans la demande lorsqu’elles doivent rester. D&#39;autres champs ont des règles de conservation distinctes dans la section [Règles de conservation du PATCH de profils](#profile-patch-preservation-rules).

### Paramètres et identifiants du corps

| Paramètre ou champ | Lieu | Obligatoire | Entrée et source |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | ID de profil numérique de la liste des profils ou de la réponse de création |
| `data.id` | Corps du fichier JSON | Oui | Le même ID de profil que le chemin, sous la forme d’une chaîne |
| `data.type` | Corps du fichier JSON | Oui | Littéral `externalProfile` |
| `data.attributes` | Corps du fichier JSON | Oui pour une modification des paramètres | Paramètres prévus, avec les valeurs d’image/inactivité conservées si nécessaire |

Il n’y a pas de remplacement de requête uniquement pour ce corps JSON. Utilisez les attributs autorisés et les règles spécifiques aux champs de la section 6, plutôt que de copier la réponse entière du GET.

### Conditions préalables et valeurs à remplacer

1. Obtenez `admin:write` pour la modification et `admin:read` pour les vérifications avant/après.
2. Lisez `GET /externalProfiles/22001`, en remplaçant `22001` par l&#39;ID retourné du profil de test prévu. Conservez les paramètres actuels et examinez l’impact avec l’administrateur.
3. Ce premier corps cible le profil de test **sans image créé dans le point de terminaison 2**, qui n&#39;a pas de période d&#39;inactivité. Il renomme et active ce profil. Le corps omet `loginRequired`. La suppression automatique reste donc désactivée pour ce profil.
4. Pour tout autre profil, remplacez délibérément le nom et les paramètres. S&#39;il contient une image, ajoutez `imageUrl` avec son URL renvoyée actuelle exacte pour la conserver. S&#39;il a une période d&#39;inactivité, ajoutez `loginRequired` avec sa valeur actuelle exacte pour la conserver ; l&#39;omettre efface la période.
5. L’activation ou la désactivation d’un profil renseigné existant peut modifier les états des élèves. Demandez à l&#39;administrateur de vérifier **Utilisateurs > Externes > Places utilisées** avant de modifier `enabled`.

### Procédé et chemin

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### corps de la requête JSON

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "enabled": true
    }
  }
}
```

### Réponse abrégée

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": true
    }
  }
}
```

Une réponse de mise à jour peut omettre des attributs qui n’ont pas été fournis même si le paramètre stocké reste inchangé. Relisez le profil pour confirmer tous les paramètres, notamment l’image, la restriction de domaine, la vérification, l’état de pause et le nombre actuel d’utilisateurs actifs.

### Modification du gestionnaire de profil

Une modification de l’adresse e-mail du responsable est prise en charge lorsque le profil est activé et que le responsable proposé est un membre actif existant de ce même profil. Un nouvel e-mail arbitraire ne suffit pas.

1. Utilisez `GET /externalProfiles/22001/users?filter.userStates=ACTIVE` pour identifier le responsable proposé. Si nécessaire, obtenez l’e-mail d’un `GET /users/{id}` autorisé à l’aide d’un ID utilisateur renvoyé.
2. Confirmez le profil souhaité et l’élève éligible auprès de l’administrateur dans **Utilisateurs > Externes > Places utilisées**. Utilisez une modification approuvée par le compte qui n’introduit pas de cycle de création de rapports.
3. Le corps suivant suppose à nouveau que le profil de test n&#39;a pas d&#39;image et pas de période d&#39;inactivité. Remplacez l’adresse e-mail factice par l’adresse e-mail réelle du membre actif existant. Si le profil comporte une période d&#39;inactivité, ajoutez `loginRequired` avec sa valeur actuelle exacte ; l&#39;omettre efface la période.

Méthode et chemin : `PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001`. Attribution OAuth requise : `admin:write` ; conservez les en-têtes JSON indiqués ci-dessus.

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "managerEmail": "morgan.patel@example.com"
    }
  }
}
```

Ensuite, GET le profil pour confirmer `managerEmail`. Lisez les utilisateurs concernés par le biais des recherches d’API utilisateur autorisées pour confirmer les relations de rapport et demandez à l’administrateur d’inspecter les détails des membres.

**Important :** un changement de responsable peut prendre effet avant qu&#39;une validation ultérieure de clé d&#39;accès, de nom, d&#39;expiration ou de siège n&#39;échoue. Gardez les modifications du responsable distinctes des modifications indépendantes, si possible. Après l’échec ou l’interruption de la mise à jour du responsable, lisez à nouveau le profil avant de réessayer.

### Confirmer le résultat

1. GET du même ID de profil avec `admin:read` et comparaison de chaque paramètre prévu avec l&#39;état avant.
2. Vérifiez que les paramètres que vous souhaitez conserver sont toujours présents, en particulier `imageUrl` et `loginRequired`.
3. Pour les modifications d’état activé, demandez à l’administrateur d’inspecter les états des élèves dans le profil. Pour un changement de responsable, inspectez l’adresse e-mail du responsable et les relations hiérarchiques affectées.
4. Vérifiez l’URL d’inscription actuelle et les notifications, le cas échéant, avant d’ouvrir l’inscription au public.

### Erreurs, ordre de validation et avertissements

Le chemin d’accès doit être numérique, l’ID de corps doit identifier ce même profil et tout nom, adresse e-mail du responsable, expiration ou valeur de siège fourni doit respecter ses règles de validation. Un `accessKey` fourni non vide doit être égal à la clé existante ; une valeur omise ou vide la conserve. Cette opération ne peut pas faire pivoter la clé. `enrollmentCount` est ignoré comme paramètre d&#39;écriture.

Après l’analyse et la correspondance du profil, la validation/modification du responsable se produit avant la validation de la clé d’accès, du nom, de l’expiration et de la limite de places. C’est pourquoi une erreur de saisie ultérieure ne doit pas être traitée comme une restauration du changement de responsable.

Les détails courants de `400` incluent `Incorrect id supplied in the body`, `accessKey can not be updated` et `Given Email does not belong to a valid user for the given external profile`. Un profil désactivé, une appartenance au responsable non valide ou une condition de cycle de rapport peuvent refuser un changement de responsable. Utilisez la section [Résoudre les erreurs](#troubleshoot-errors) pour connaître les étapes et la propriété spécifiques à l&#39;erreur.

Utilisez `paused` pour le paramètre de pause/reprise de l&#39;inscription. Le prolongement d’une expiration ne réactive pas en lui-même les élèves suspendus ; révisez séparément l’état activé et les résultats des membres. Le fait de renommer un profil renseigné a également une incidence sur les informations de profil/groupe qui lui sont liées. Vous devez donc coordonner la modification avec l’administrateur.

## Point de terminaison 5

**GET /externalProfiles/{id}/users**

Répertoriez les utilisateurs associés à un profil d&#39;inscription externe. Utilisez les ID utilisateur renvoyés pour les lectures des détails de l’utilisateur autorisé ou pour un déplacement vers un autre profil. Ce point de terminaison répertorie les utilisateurs de la plateforme, pas leurs inscriptions aux cours.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge, y compris un élève externe demandant son propre profil |
| Octroi OAuth administrateur | `admin:read` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | Aucune |
| Succès | `200` ; tableau `data` de ressources `user` |
| Pagination | Décalage ; décalage par défaut `0`, limite `10` |
| Tri | Aucun paramètre de requête `sort` pris en charge ; ne dépend pas de l&#39;ordre des membres stables |
| Inclure | Pas d’extension des ressources associées |

### Paramètres

| Paramètre | Lieu | Obligatoire | Valeur par défaut et saisie |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | ID de profil dans la liste des profils ou la réponse de création |
| `page[offset]` | Requête | Non | `0`; entier non négatif |
| `page[limit]` | Requête | Non | `10` ; utilisez une valeur positive jusqu&#39;à `100` sans `include` |
| `filter.userStates` | Requête | Non | `ACTIVE`, `DELETED`, `SUSPENDED` séparés par des virgules ; les trois sont sélectionnés lorsqu&#39;ils sont omis |

Utilisez les valeurs d’état exactes en majuscules. Ne prenez pas pour acquis que la valeur par défaut est Utilisateurs actifs uniquement. Aucun filtre ou curseur `ids` n&#39;est pris en charge.

### Nettoyer la demande sans inclure ni filtre d’état

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Cet appel peut renvoyer des utilisateurs actifs, supprimés et suspendus.

### Requête active uniquement

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Utilisateurs actifs et suspendus

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE,SUSPENDED&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### Réponse abrégée

Dans cet exemple, la liaison du gestionnaire suppose que l’utilisateur gestionnaire de profil correspondant existe déjà.

```json
{
  "data": [
    {
      "id": "74002",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "userType": "External",
        "state": "ACTIVE"
      },
      "relationships": {
        "account": {
          "data": {"id": "1001", "type": "account"}
        },
        "manager": {
          "data": {"id": "74001", "type": "user"}
        }
      }
    }
  ]
}
```

Lisez chaque `data[].id` en tant qu’ID utilisateur ALM. `relationships.manager.data` n&#39;est qu&#39;une liaison et non l&#39;enregistrement complet du responsable. Pour récupérer les informations associées, utilisez une recherche d&#39;API utilisateur autorisée comme indiqué dans la section [Ressources associées](#related-resources-and-include-walkthrough) ; l&#39;ajout de `include=manager` à ce point d&#39;entrée membre de profil ne le développe pas.

### Pagination, erreurs et mises en garde

Conservez `filter.userStates` et le format de la page tout au long d’une numérisation. Suivez les liens de continuation s&#39;ils sont présents et protégez-vous des pages répétées. Les exclusions d’utilisateurs purgés peuvent raccourcir une page et les modifications simultanées d’appartenance peuvent modifier les résultats. Réconciliez les vérifications d’appartenance importantes avec les nouvelles lectures de profil/utilisateur plutôt que de traiter un balayage offset comme un instantané immuable.

Un ID de profil numérique sans appartenance correspondante peut renvoyer :

```json
{
  "data": []
}
```

Cela ne prouve pas que l’ID de profil est valide. Confirmez le profil séparément avec `GET /externalProfiles/{id}`.

Des valeurs d&#39;état incorrectes produisent `400` avec le titre `Field Type incorrect`. Les décalages négatifs, les nombres mal formés et les limites de pages excessives sont également des erreurs de saisie. Un ID de profil non numérique produit `Incorrect field value` ; un rôle non autorisé produit `401` avec le titre `Unauthorized Access`. Voir la section [Résolution des erreurs](#troubleshoot-errors).

Si un élève s’absente de manière inattendue, vérifiez les états sélectionnés, chaque page pertinente et le profil souhaité. L&#39;administrateur doit inspecter **Utilisateurs > Externes > Places utilisées**. Ne traitez pas le profil `enrollmentCount` en mode actif uniquement comme la taille attendue d&#39;une liste à états multiples.

## Point de terminaison 6

**POST /externalProfiles/{id}/users**

Créer un nouvel élève externe dans un profil d&#39;inscription externe existant. Il ne s’agit pas d’un point de terminaison pour joindre un utilisateur existant par ID ou convertir un utilisateur interne. Un élève externe existant peut être déplacé vers le point de terminaison 7 lorsqu’il est éligible.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge |
| Octroi OAuth administrateur | `admin:write` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | Objet JSON requis avec `data` externe et type `user` |
| Succès | `200` ; une ressource `user` avec son ID |
| Pagination, tri, inclure | Sans objet ; aucune extension des ressources associées |

### Conditions préalables et valeurs à remplacer

1. Obtenez `admin:write` pour la création et `admin:read` pour les lectures de confirmation.
2. Obtenez l&#39;ID de profil à partir de `GET /externalProfiles` ou de la création du profil, puis effectuez le GET de ce profil. Elle doit être activée, sans pause, non expirée et avoir la capacité d’un nouvel élève actif.
3. L&#39;administrateur vérifie les **utilisateurs > externes**, les **places utilisées**, les domaines autorisés et les paramètres de vérification. Confirmez que le compte est disponible pour la création d’utilisateurs.
4. Utilisez une nouvelle adresse e-mail approuvée qui n’est pas déjà enregistrée dans le compte. Vérifiez les enregistrements d’utilisateurs internes, externes et supprimés existants avant de traiter un conflit d’e-mails comme un problème de nouvel enregistrement.
5. Confirmez l’exigence d’identifiant unique du compte. Utilisez le corps minimal uniquement lorsque le compte ne nécessite pas `userUniqueId`. Sinon, utilisez la variante d&#39;identifiant unique ci-dessous.
6. Remplacez `22001`, le nom d&#39;exemple, l&#39;adresse e-mail et tout identifiant unique fourni par des valeurs de test approuvées. Le nom est coupé et ne peut pas être vide ou contenir uniquement des espaces.

Le profil détermine le workflow du responsable. La création d’un profil avec une adresse e-mail de responsable ne crée pas l’enregistrement d’utilisateur de ce responsable. Dans le cas d&#39;une relation de responsable renseignée, assurez-vous d&#39;abord que l&#39;utilisateur du responsable prévu existe dans ce profil.

### Paramètres et champs de corps

| Paramètre ou champ | Lieu | Obligatoire | Règle de saisie |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | ID de profil numérique existant à partir des lectures ou de la création de profil |
| `data.type` | Corps du fichier JSON | Oui | Littéral `user` |
| `data.attributes.name` | Corps du fichier JSON | Oui | Nom d’élève non vide |
| `data.attributes.email` | Corps du fichier JSON | Oui | Adresse e-mail valide, inutilisée et approuvée |
| `data.attributes.userType` | Corps du fichier JSON | Non | Le cas échéant, `EXTERNAL` exact ; valeur par défaut : `EXTERNAL` lorsqu&#39;il est omis |
| `data.attributes.state` | Corps du fichier JSON | Non | Le cas échéant, `ACTIVE` exact ; valeur par défaut : `ACTIVE` lorsqu&#39;il est omis |
| `data.attributes.userUniqueId` | Corps du fichier JSON | Conditionnel | Obligatoire lorsque le compte l’exige ; utilisez une valeur d’identité unique approuvée |

N&#39;envoyez pas `data.id`, `attributes.manager` ou de remplacement de relation de responsable. Ne copiez pas les champs de rôle, de progression, de points ou d’autres champs de réponse dans la demande en tant que jeu supposé accessible en écriture. Ces exemples utilisent intentionnellement les entrées d’enregistrement documentées.

### Procédé et chemin

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corps JSON minimal

Utilisez ce formulaire lorsque le compte ne nécessite pas un identifiant utilisateur unique distinct.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE"
    }
  }
}
```

### Corps JSON lorsqu’un identifiant unique de l’utilisateur est requis

La méthode et le chemin restent `POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users`, avec `admin:write` et les mêmes en-têtes JSON. Remplacez l’identifiant fictif par la valeur unique détenue par le système d’identité de l’élève. Il s’agit d’un autre corps pour la même création, et non d’une deuxième demande à envoyer après le corps minimal.

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE",
      "userUniqueId": "11111111-2222-4333-8444-555555555555"
    }
  }
}
```

Si la fonction d&#39;identifiant unique du compte est désactivée, un `userUniqueId` fourni est ignoré comme entrée de création. Ne dépendez pas de son envoi pour activer cette fonctionnalité de compte. Lorsque la fonctionnalité est activée, une valeur manquante, vide ou dupliquée doit être corrigée pour que la création réussisse.

### Réponse abrégée

Cet exemple suppose que l&#39;utilisateur `74001` du responsable existe déjà dans le profil. Lisez les identifiants renvoyés ; ne réutilisez pas ces pseudo-identifiants.

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "External",
      "state": "ACTIVE"
    },
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

La demande utilise la majuscule `EXTERNAL` ; une valeur d&#39;affichage renvoyée peut être `External`. Utilisez la valeur de requête requise plutôt que de copier à nouveau la valeur d’affichage dans un corps de création.

### Confirmer le résultat

1. Stockez le `data.id` renvoyé en tant que nouvel ID utilisateur ALM. Ne remplacez pas `userUniqueId`.
2. Lisez la liste des membres du profil, sélectionnez `filter.userStates=ACTIVE` lors de la vérification du nouvel abonnement actif et recherchez l’ID renvoyé.
3. Utilisez un `GET /users/{id}` autorisé pour l&#39;ID retourné afin d&#39;inspecter l&#39;identité, l&#39;état et la liaison du responsable. Si un identifiant unique requis par le compte a été fourni, confirmez sa valeur renvoyée.
4. L&#39;administrateur vérifie **Utilisateurs > Externes > Places utilisées**. Passez en revue le workflow de vérification/notification configuré ; la création ne prouve pas la vérification par e-mail, la connexion ou une interaction d’inscription terminée par l’élève.

### Ordre de validation et erreurs

La demande est vérifiée pour ses champs obligatoires, son entrée ID utilisateur/responsable interdite, son remplissage/état autorisé, son nom non vide et son adresse e-mail valide. Les vérifications d’enregistrement couvrent ensuite l’existence du profil, la disponibilité du compte, l’état activé, l’état de pause, la capacité, l’expiration, la validité/l’unicité des e-mails, l’unicité de l’identifiant unique, les domaines autorisés et l’identifiant unique requis du compte.

Les exemples d&#39;informations d&#39;erreur renvoyées sont `UserID should not be populated while creating the object.`, `UserType should be EXTERNAL only.`, `UserState should be ACTIVE only.`, `UUID is missing` et `User with this email-id is already registered`. La même formulation `email-id provided is invalid` peut identifier un domaine non autorisé ainsi qu&#39;un problème de format d&#39;e-mail. Utilisez les vérifications ordonnées dans la section [Résoudre les erreurs](#troubleshoot-errors).

La création inclut le suivi des mises à jour utilisateur. Un échec lors de ces mises à jour peut laisser l’élève créé. Après un dépassement de délai ou une erreur, inspectez la liste des membres et l’utilisateur correspondant avant de réessayer. Ne créez pas une deuxième identité et ne modifiez pas l’adresse e-mail d’une personne existante simplement pour supprimer une réponse e-mail en double.

## Point de terminaison 7

**POST /externalProfiles/{id}/users/{userId}**

Déplacez un élève externe existant d&#39;un profil d&#39;inscription externe source vers un autre profil dans le compte prévu. Il ne s’agit pas d’une demande de création d’un utilisateur, de transfert d’identité entre des comptes ALM ou de déplacement d’enregistrements d’inscription à un cours.

| Accès ou comportement | Valeur |
| --- | --- |
| Contexte de l’élève | Non pris en charge |
| Octroi OAuth administrateur | `admin:write` |
| Taux spécifique au point de terminaison | Aucun taux d’administration numérique n’est répertorié |
| Corps de la demande | **Aucun corps** |
| Succès | `201 Created` ; aucun corps de réponse |
| Pagination, tri, inclure | Sans objet ; aucune extension des ressources associées |

### Conditions préalables et valeurs à remplacer

1. Obtenir les ID de profil source et cible à partir de `GET /externalProfiles`. Confirmez chacun via `GET /externalProfiles/{id}` dans le compte prévu.
2. Obtenez l’ID utilisateur de l’élève à partir de la liste des membres du profil source, et non à partir d’un ID, d’un e-mail ou d’une valeur de fonction/profil utilisateur approximative.
3. Confirmez que l’élève appartient au profil source et n’est pas son gestionnaire de profil. Les ID de profil source et cible doivent être différents.
4. L&#39;administrateur examine l&#39;attribution des places du profil cible et les utilisateurs actifs/suspendus dans **Utilisateurs > Externes > Places utilisées**. Les utilisateurs cibles actifs et suspendus sont comptabilisés pour la capacité vérifiée par un déplacement.
5. Vérifiez l’état activé cible et les modifications de responsable/profil attendues. Un déplacement vers un profil désactivé définit l’élève déplacé sur `SUSPENDED` ; une cible activée définit l’élève sur `ACTIVE`.
6. Remplacez la source `22001`, l&#39;utilisateur `74002` et la cible `22002` par les ID renvoyés. Utilisez un élève par demande.

### Paramètres

| Paramètre | Lieu | Obligatoire | Entrée et source |
| --- | --- | --- | --- |
| `id` | Chemin | Oui | ID de profil source de la liste des profils ou de la réponse de création |
| `userId` | Chemin | Oui | ID utilisateur ALM numérique de la liste des membres de ce profil source ou de la réponse de création de l’utilisateur |
| `targetEPId` | Requête | Oui | ID de profil cible différent de la liste des profils ou de la réponse de création de la cible |

### Demande : aucun corps

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users/74002?targetEPId=22002
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

N’envoyez pas de corps JSON, de tableau `userIds` ou d’attribut `targetEPId` de remplacement. La cible appartient à la chaîne de requête.

### Réponse positive

```http
HTTP/1.1 201 Created
```

Il n&#39;y a pas de ressource de réponse pour l&#39;analyse. Un client doit gérer ce succès vide sans erreur d’analyse JSON.

### Confirmer le résultat

1. Lisez les listes de membres source et cible en utilisant les états utilisateur prévus et toutes les pages pertinentes. Confirmez que l’ID utilisateur renvoyé n’est plus membre de la source et qu’il est présent dans la cible.
2. Utilisez un `GET /users/74002` autorisé, en remplaçant l’ID fictif, pour inspecter l’état de l’élève et la liaison du responsable.
3. Demandez à l&#39;administrateur de confirmer le déplacement via **Utilisateurs > Externes > Places utilisées** pour le profil cible.
4. Examiner les notifications et toute modification de rapport/profil/groupe. L&#39;attribut `profile` de l&#39;utilisateur n&#39;est pas un ID d&#39;appartenance et peut conserver une valeur de titre de poste modifiée indépendamment. N&#39;utilisez pas cette chaîne seule comme preuve du déplacement.

### Erreurs et mises en garde

L&#39;absence de `targetEPId` produit `400` avec le titre `Missing Parameter`. Des valeurs source/cible égales produisent `400` avec le titre `Incorrect field value` et le détail `External profile ids can't be same.`. Les valeurs source/cible non numériques produisent une erreur d’entrée ; les ID utilisateur mal formés peuvent produire la réponse générique d’erreur d’entrée.

Un utilisateur extérieur au profil source, un profil manquant, le gestionnaire de profil source ou une capacité cible insuffisante peuvent rejeter le déplacement. Consultez la section [Résoudre les erreurs](#troubleshoot-errors) pour connaître les vérifications et les propriétaires correspondants.

Le déplacement n’est pas une mise à jour inoffensive de l’étiquette de répertoire : l’état de l’élève, les relations de rapport, les valeurs de profil/groupe par défaut et les notifications peuvent changer. Si la réponse est interrompue, vérifiez à la fois les appartenances et l’utilisateur avant de renvoyer le déplacement.

## Ressources connexes et présentation

### Inclure le support par opération et rôle

Les sept opérations de profil d&#39;inscription ne développent pas `include`. Un profil externe n’a aucune relation à développer. Une réponse de membre ayant une liaison utilisateur n&#39;ajoute pas la prise en charge du point de terminaison de membre ou de son opération de création.

| Opération | Contexte de l’élève | Prise en charge de l’inclusion par l’administrateur | Méthode prise en charge pour obtenir des informations connexes |
| --- | --- | --- | --- |
| `GET /externalProfiles` | Non pris en charge | Pas d’extension | Lire les attributs de profil ; utiliser le point de terminaison de membre distinct pour les utilisateurs |
| `POST /externalProfiles` | Non pris en charge | Pas d’extension | Lire à nouveau l’ID de profil renvoyé |
| `GET /externalProfiles/{id}` | Non pris en charge | Pas d’extension | Lire les paramètres de profil et utiliser des lectures d’API membre/utilisateur distinctes |
| `PATCH /externalProfiles/{id}` | Non pris en charge | Pas d’extension | GET séparé du profil mis à jour et des utilisateurs concernés |
| `GET /externalProfiles/{id}/users` | Non pris en charge | Pas d’extension | Utiliser chaque ID utilisateur renvoyé dans une demande détaillée de l’utilisateur autorisé |
| `POST /externalProfiles/{id}/users` | Non pris en charge | Pas d’extension | L&#39;utilisateur a renvoyé `data.id` dans une demande de détails de l&#39;utilisateur autorisé |
| `POST /externalProfiles/{id}/users/{userId}` | Non pris en charge | Pas d’extension ; échec | Lire séparément les appartenances et l’utilisateur déplacé |

N&#39;ajoutez pas `include=users`, `include=manager` ou un chemin de profil imbriqué à ces opérations comme moyen de récupérer une réponse composée. La présence générique d’un modèle dans la référence API ne modifie pas la prise en charge des points de terminaison.

### Touches JSON exactes

| Informations | Clé à inspecter |
| --- | --- |
| Profil principal sur une réponse détaillée/créer/mettre à jour | `data`, avec `data.type = externalProfile` |
| Profils dans une liste | Chaque objet dans `data[]` |
| Paramètres du profil | `data.attributes` ou `data[index].attributes` |
| Adresse e-mail du gestionnaire de profil | `data.attributes.managerEmail` ; il ne s&#39;agit pas d&#39;une relation d&#39;identifiant utilisateur |
| Utilisateurs figurant dans une liste de membres de profil | Chaque objet dans `data[]`, avec `type = user` |
| Nouvel élève | `data`, avec `data.type = user` |
| Identifiant du responsable de l’élève | `data.relationships.manager.data` ou le chemin équivalent sur chaque élément de liste |
| Identifiant du compte de l’élève | `data.relationships.account.data` ou le chemin équivalent sur chaque élément de liste |
| Ressources étendues à partir d’une API utilisateur compatible : | Niveau supérieur `included[]`, correspondant à la fois à `type` et à `id` |

Un objet de liaison tel que `{"type":"user","id":"74001"}` n&#39;est pas un enregistrement de gestionnaire complet. Une liaison manquante n&#39;est pas autorisée à en inventer une, et un tableau `included` absent est normal sur ces points de terminaison de famille.

### Commencer par l&#39;appel du membre du profil

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[limit]=10
Authorization: Bearer <admin-read-token>
```

Lisez le `id` de chaque membre. Lorsqu&#39;il est présent, un lien de responsable se trouve à `data[index].relationships.manager.data`, pas à `attributes.manager` et pas dans un champ générique `model`.

Les exemples d&#39;extension suivants utilisent **une API utilisateur distincte**, et non un point de terminaison de profil d&#39;inscription. Ils utilisent un contexte `admin:read` autorisé. Les détails de l’utilisateur comportent également une opération de lecture de l’élève autorisée séparément, mais ses règles de visibilité ne rendent pas les points d’entrée des membres du profil accessibles à l’élève.

### Lire l’utilisateur sans inclure

Utiliser l&#39;ID utilisateur renvoyé par la liste ou la création de membres :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

Cette réponse propre fournit la liaison, et non les attributs du responsable complet. Utilisez le même contexte utilisateur/compte pour l’étape suivante.

### Ajouter une relation API utilisateur prise en charge

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  },
  "included": [
    {
      "id": "74001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "email": "casey.chen@example.com"
      }
    }
  ]
}
```

1. Lire `data.relationships.manager.data.type` et `.id`.
2. Recherchez l&#39;objet dans `included[]` avec **à la fois** `type = user` et `id = 74001`. La position du tableau n&#39;est pas la relation.
3. Lire l&#39;objet correspondant `attributes.name` et autorisé `attributes.email`. Ne recherchez pas les attributs du responsable dans l&#39;objet de liaison.
4. Si l’objet associé complet n’est pas disponible, traitez la liaison comme non résolue. Ne créez pas son nom, son adresse e-mail ou son appartenance à un compte.

### Ajout d’une autre relation ou d’un chemin d’accès d’API utilisateur imbriqué

Pour demander également le compte de l’utilisateur via ce point de terminaison de prise en charge :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,account
Authorization: Bearer <admin-read-token>
```

Résolvez le lien de compte séparément : faites correspondre `relationships.account.data.type = account` et son ID renvoyé, tel que `1001`, à un objet `included[]` de type `account` avec cet ID. Ne faites pas correspondre uniquement par ID ou attendez-vous à ce que l’objet compte se trouve dans l’objet gestionnaire.

Si le responsable renvoyé a lui-même une relation de responsable autorisé, le chemin d’accès de l’API utilisateur peut être étendu :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

Le deuxième ID de responsable provient du `relationships.manager.data` du premier responsable ; il n&#39;est pas calculé à partir de `74001`. Toutes les ressources étendues restent dans le tableau plat de niveau supérieur `included[]`. Arrêtez-vous lorsqu’aucun responsable parent n’est renvoyé ; un chemin d’inclusion valide ne crée pas de relation hiérarchique et ne remplace pas les autorisations.

Utiliser des noms de relation dans les chemins : la virgule signifie un autre chemin demandé ; le point signifie suivre la relation suivante. `data.relationships.manager`, `manager.attributes.name` et `included.manager` sont des expressions de navigation JSON et n’incluent pas de chemins d’accès.

### Types de ressources fixes et données manquantes

Ces racines profil/membre n&#39;ont pas de relation polymorphe `model`. `externalProfile` est le type de profil ; un membre est `user` ; la liaison du responsable d&#39;un utilisateur est `user` ; sa liaison de compte est `account`. Ne copiez pas `include=model`, `modelType` ou une chaîne d’inclusion d’objet d’apprentissage à partir d’une autre famille d’API.

Les cas d&#39;absence, de valeur nulle, de liaison vide, de ressource associée non résolue et d&#39;objet principal inexistant sont différents. Les autorisations de l’API utilisateur et la visibilité des champs s’appliquent toujours. La demande de données connexes n’est pas l’autorisation d’exposer publiquement aux données personnelles ou une preuve de vérification par e-mail, de connexion d’élève, de fin de cours ou d’accomplissement gagné.

## Résolution des erreurs

### Lire ensemble les informations d’état et d’erreur HTTP

Une réponse de validation d&#39;entrée peut utiliser les éléments de niveau supérieur `status`, `title` et `source.info`, par exemple :

```json
{
  "status": "BAD_REQUEST",
  "title": "Incorrect field value",
  "source": {
    "info": "seatLimit must be greater than 0"
  }
}
```

L&#39;état HTTP de cet exemple est `400`. Une valeur JSON `status` ne peut pas se substituer à la vérification de l&#39;état HTTP. Toutes les erreurs n&#39;ont pas un détail renseigné, `code` ou `errorId`. Vous n&#39;avez pas besoin d&#39;une enveloppe `meta.error` fixe ou d&#39;utiliser des noms d&#39;erreur de style interne comme codes de réponse universels. Conservez les jetons, les données personnelles, les liens d’enregistrement et les détails de diagnostic hors des journaux partagés.

Les tables distinguent les erreurs d&#39;entrée locales, les erreurs d&#39;enregistrement et autres échecs de profil/déplacement. Un rejet de règle métier peut utiliser `500` ou `412`, pas seulement `400`. Ne réexécutez pas automatiquement une écriture, car l’état ressemble à une erreur de serveur.

Pour tout échec d’écriture, commencez par déterminer si la modification prévue s’est déjà produite. Cela est particulièrement important pour la création d’utilisateurs, les modifications du gestionnaire de profils et les déplacements.

### Erreurs de demande et d’autorisation

| HTTP et titre | Détail ou condition | S’applique à | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| `401` / `Unauthorized Access` | L&#39;appelant ne dispose pas du contexte d&#39;administrateur requis | Les sept opérations | &#x200B;1. Développeur : confirmez la région du compte et le contexte du jeton. 2. Administrateur d’intégration : inspectez **Applications** et l’octroi OAuth d’administration requis ; obtenez le jeton approprié. 3. N&#39;essayez pas de résoudre ce problème avec un rôle d&#39;auteur ou en modifiant **Sélectionner un rôle** uniquement. |
| `400` / `Missing Parameter` | Le paramètre de requête requis `targetEPId` est absent | Déplacer | &#x200B;1. Développeur : placez `targetEPId` dans la chaîne de requête à l&#39;aide d&#39;un ID cible de la liste des profils. 2. Supprimez une tentative de substitution de corps JSON. 3. Aucune modification de l’interface utilisateur de l’administrateur/auteur ne corrige un paramètre de requête manquant. |
| `400` / `Data object missing` | L&#39;objet `data` externe est absent | JSON-body écrit | &#x200B;1. Développeur : utilisez l&#39;enveloppe `data` complète du point de terminaison. 2. Conservez le `data.type` correct et les attributs requis. 3. Aucune modification de l’interface utilisateur de l’administrateur/auteur n’est nécessaire pour cette erreur de format. |
| `400` / `Field Missing` | Les détails identifient un champ obligatoire manquant, tel que `name`, `email`, `expiry`, `seatLimit` ou le PATCH `id` | JSON-body écrit | &#x200B;1. Développeur : utilisez le tableau des champs obligatoires pour cette opération spécifique. 2. Ajoutez chaque champ requis avec le type JSON approprié. 3. Aucune modification de l’interface utilisateur Administrateur/Auteur ne remplace un champ de demande manquant. |
| `400` / `Field Type incorrect` | Un attribut a un type JSON incorrect | JSON-body écrit | &#x200B;1. Développeur : utilisez des nombres pour les champs entier et des valeurs True/False pour les booléens. 2. Utilisez des tableaux/objets uniquement lorsque la table des champs les spécifie. 3. Aucune modification de l’interface utilisateur de l’administrateur/auteur ne corrige un numéro entre guillemets ou un type de champ incorrect. |
| `400` / `Field Type incorrect` | Le détail identifie `filter.userStates` et ses valeurs autorisées | Liste des membres | &#x200B;1. Développeur : envoyez uniquement les majuscules `ACTIVE`, `DELETED` ou `SUSPENDED`, séparées par des virgules si nécessaire. 2. Omettez le filtre pour demander les trois états. 3. Administrateur : utilisez **Utilisateurs > Externe > Places utilisées** uniquement pour confirmer l’état prévu de l’élève, et non pour modifier la syntaxe de la requête. |
| `400` / `Bad request. Check url, params and headers` | Pagination négative | Les deux listes | &#x200B;1. Développeur : définissez `page[offset]` sur zéro ou sur un entier positif et utilisez un format de page de numérisation positif. 2. Conservez les mêmes filtres/format de page lors de la numérisation. 3. Aucun paramètre de l’interface utilisateur Administrateur/Auteur ne remplace la validation des entrées de pagination. |
| `400` / `Page limit exceeded` | Détail est la limite applicable, `100` sans `include`, ou `10` avec `include` non vide | Les deux listes | &#x200B;1. Développeur : commencez par `page[limit]=10`. 2. Supprimez `include`, qui ne développe pas ces points de terminaison. 3. Utilisez au maximum `100` pour une demande de liste non incluse ; aucun remplacement d’interface utilisateur administrateur/auteur n’est nécessaire. |
| `400` / `Incorrect field value` | La vérification de l’ID numérique d’un profil/source/cible fourni échoue | Détails du profil/PATCH/appels de membre et déplacement | &#x200B;1. Développeur : remplacez la valeur par le profil renvoyé exact `data.id`. 2. Administrateur : confirmez le profil prévu dans **Utilisateurs > Externe** si un ID n&#39;a pas été sélectionné correctement. 3. Ne le dériver pas d’un nom, d’une clé d’accès ou d’un ID utilisateur. |
| `400` / `Invalid format supplied for attributes/body, please check your input payload` | Impossible de lire le corps JSON | JSON-body écrit | &#x200B;1. Développeur : vérifiez la syntaxe JSON valide, la structure de l’objet et le type de contenu requis. 2. Utilisez un exemple de corps complet plutôt que de concaténer des alternatives. 3. Aucune modification de l’interface utilisateur Administrateur/Auteur ne corrige un fichier JSON non valide. |
| `400` / `Unsupported Media Types` | Échec de la négociation du type de contenu de demande/réponse | Demandes avec des en-têtes incompatibles | &#x200B;1. Développeur : utilisez l’en-tête Accepter dans la section 4. 2. Pour les écritures corps de fichier JSON, utilisez également l’exemple Content-Type. 3. Ne modifiez pas les paramètres du compte ou de l’auteur pour corriger les en-têtes. |
| `400` / `Method Not Supported` | La méthode n&#39;est pas prise en charge pour le chemin demandé | Combinaison méthode/chemin incorrecte | &#x200B;1. Développeur : utilisez l’une des sept combinaisons exactes méthode/chemin. 2. Ne déduisez pas un mot de DELETE public ou un GET de détails d’utilisateur de profil. 3. Administrateur : utilisez la tâche d’interface utilisateur prise en charge lorsque cette tâche se trouve en dehors de cette famille d’API. |
| `400` / `Generic Error. Check your input.` | Conversion de nombre non valide, forme de corps incorrecte ou autre échec de demande générique | Demandes avec une entrée incorrecte | &#x200B;1. Développeur : réduisez la demande à la forme documentée chemin/requête/corps et remplacez les ID par les valeurs renvoyées. 2. Validez les types de nombre et `data.type` ; lisez la cible avant de retenter une écriture. 3. Il n’existe pas de commutateur général de l’interface utilisateur Administrateur/Auteur qui répare les entrées incorrectes. |

Pour un jeton manquant ou expiré, l’administrateur d’intégration doit utiliser l’application/le workflow de jeton pris en charge. Ne supposez pas que chaque échec d’authentification a le même corps JSON que l’exemple de vérification de rôle ci-dessus.

### Validation de la valeur du profil

Ces lignes couvrent la création et les valeurs de profil vérifiées pendant le PATCH de profil. Dans PATCH, les chaînes omises ou vides pour `name`, `managerEmail` et `expiry` conservent la valeur actuelle. Les lignes de chaîne vide ci-dessous décrivent la création, et non un moyen d&#39;effacer ces champs de PATCH. Le libellé exact du message renvoyé est conservé, y compris l’orthographe du message numérique.

| HTTP et titre | Détails ou condition exacts | Dépannage et propriétaire ordonnés |
| --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `profile name can not be left empty` | &#x200B;1. Développeur : fournissez un nom rogné significatif. 2. Administrateur : confirmez le nom de profil souhaité dans **Utilisateurs > Externe**. |
| `400` / `Bad request. Check url, params and headers` | `Maximum number of characters allowed in the profile name is 25` | &#x200B;1. Développeur : raccourcissez le nom fourni à 25 caractères maximum. 2. Administrateur : approuvez le nom et recherchez un doublon dans **Utilisateurs > Externe** avant de le soumettre à nouveau. |
| `400` / `Bad request. Check url, params and headers` | `manager email id can not be left empty` | &#x200B;1. Développeur : fournissez l’e-mail non vide prévu. 2. Administrateur : vérifiez l’adresse e-mail du gestionnaire de profil dans **Utilisateurs > Externe** ; pour modifier ce paramètre, sélectionnez un membre actif existant éligible. |
| `400` / `Bad request. Check url, params and headers` | `Email id provided is not correct` | &#x200B;1. Développeur : corrigez la syntaxe de l’e-mail et supprimez les espaces blancs inattendus. 2. Administrateur : confirmez l’adresse e-mail du responsable prévu dans les paramètres du profil ; un auteur ne peut pas remplacer la syntaxe de l’adresse e-mail. |
| `400` / `Incorrect field value` | `Only ISO-8601 date format is allowed e.g. (2032-12-31T18:29:59.999Z)` | &#x200B;1. Développeur : envoyez une date réelle dans le formulaire d&#39;horodatage démontré, tel que `2028-12-31T18:29:59.000Z`. 2. Administrateur : approuvez l’expiration prévue dans les paramètres du profil externe. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date must be greater than the present date.` | &#x200B;1. Développeur : remplacez l’expiration fournie par une valeur future. 2. Administrateur : consultez la fenêtre d’inscription du profil dans **Utilisateurs > Externe**. |
| `400` / `Bad request. Check url, params and headers` | `Selected Date can not be greater than 2032-12-31T18:29:59.999Z` | &#x200B;1. Développeur : choisissez une valeur strictement avant cet horodatage ; l’égalité est également rejetée. 2. Administrateur : approuvez une expiration dans la fenêtre prise en charge dans les paramètres du profil. |
| `400` / `Incorrect field value` | `seatLimit must be a valid numeber` | &#x200B;1. Développeur : utilisez un nombre JSON intégral dans la plage autorisée ; les valeurs négatives ne permettent pas non plus cette vérification. 2. Administrateur : confirmez l&#39;attribution prévue dans **Utilisateurs > Externe**. |
| `400` / `Incorrect field value` | `seatLimit must be greater than 0` | &#x200B;1. Développeur : remplacez zéro par une valeur approuvée comprise entre `1` et `99998`. 2. Administrateur : vérifiez les places du profil et les **places utilisées**. |
| `400` / `Incorrect field value` | `seatLimit must be less than 99999` | &#x200B;1. Développeur : utiliser au maximum `99998`. 2. Administrateur : examinez l’allocation et les contraintes de capacité au niveau du compte avant d’approuver la modification. |
| `400` / `Bad request. Check url, params and headers` | `id can not be left empty` | &#x200B;1. Développeur : utilisez l’ID de profil exact non vide renvoyé par list/create. 2. Administrateur : confirmez l&#39;enregistrement prévu dans **Utilisateurs > Externe** ; ne remplacez pas un nom de profil. |
| `400` / `Creation failed. Check inputs.` | La création du profil n’a pas renvoyé la ressource créée attendue | &#x200B;1. Développeur : reliez la liste des profils du compte pour trouver le nom souhaité avant de relancer la lecture. 2. Administrateur : inspectez **Utilisateurs > Externe** et les paramètres de création. 3. Faites remonter un échec répété avec les informations de demande/statut biffées. |

Une valeur JSON numérique mal formée peut être rejetée comme `Field Type incorrect` avant les vérifications numériques spécifiques au siège. Une valeur de création obligatoire manquante peut être rejetée comme `Field Missing` avant que la valeur ne soit vérifiée. Ne dépendez pas d&#39;un seul message pour chaque entrée non valide.

### Erreurs de création d’utilisateur externe

Les messages d&#39;inscription ci-dessous s&#39;appliquent à `POST /externalProfiles/{id}/users`. N’appliquez pas leur mappage de statut/message de manière indiscriminée au PATCH de profil ou aux déplacements.

| HTTP et titre | Détails ou condition exacts | Dépannage et propriétaire ordonnés |
| --- | --- | --- |
| `400` / `Field Unexpected` | `UserID should not be populated while creating the object.` | &#x200B;1. Développeur : supprimez `data.id` ; cet appel crée un nouvel utilisateur. 2. Pour un utilisateur externe existant, obtenez son ID à partir de la liste des membres source et utilisez le workflow de déplacement le cas échéant. 3. Administrateur : confirmez l’abonnement source dans **Utilisateurs > Externe > Places utilisées**. |
| `400` / `Field Unexpected` | `Manager details should not be populated while creating the object.` | &#x200B;1. Développeur : supprimez `attributes.manager` et n&#39;envoyez pas de remplacement de relation de responsable. 2. Administrateur : inspectez l’adresse e-mail et l’abonnement du responsable du profil externe ; utilisez le workflow de changement de responsable de profil éligible si nécessaire. |
| `400` / `Incorrect field value` | `UserType should be EXTERNAL only.` | &#x200B;1. Développeur : utilisez exactement `EXTERNAL` ou omettez le champ pour utiliser sa valeur par défaut. 2. Administrateur : confirmez qu&#39;il s&#39;agit d&#39;une tâche d&#39;inscription externe sous **Utilisateurs > Externe**, et non de la création d&#39;utilisateurs internes. |
| `400` / `Incorrect field value` | `UserState should be ACTIVE only.` | &#x200B;1. Développeur : utilisez `ACTIVE` ou omettez l&#39;état. 2. Administrateur : utilisez les contrôles de cycle de vie utilisateur pris en charge pour les autres états ; ce champ de création n’est pas un contournement de la gestion des états. |
| `400` / `Incorrect field value` | `User name cannot be set to empty or only spaces.` | &#x200B;1. Développeur : indiquez le nom d’élève non vide approuvé. 2. Aucune modification d’autorisation de l’interface utilisateur Administrateur/Auteur ne corrige une valeur de demande vide. |
| `400` / `Incorrect field value` | `Email of the user is invalid.` | &#x200B;1. Développeur : corrigez la syntaxe de l’e-mail et l’espace blanc involontaire. 2. Administrateur : confirmez l’identité prévue ; un paramètre Auteur ne peut pas remplacer la validation par e-mail. |
| `400` / `Incorrect field value` | `User uuid cannot be set to empty or only spaces.` | &#x200B;1. Développeur et propriétaire de l’identité : utilisez la valeur unique non vide prévue. 2. Administrateur : confirmez les exigences d’identité du compte et l’élève/le profil souhaité avant de réessayer. |
| `400` / `Bad request. Check url, params and headers` | `UUID is missing` | &#x200B;1. Développeur : utilisez la variante de corps à identifiant unique et la valeur approuvée du système d’identité. 2. Administrateur : confirmez les exigences d’identifiant unique du compte cible et le profil externe prévu. 3. N’inventez pas un ID utilisateur ALM numérique et ne désactivez pas les exigences d’identité pour réutiliser un exemple de corps. |
| `400` / `Bad request. Check url, params and headers` | `User with this email-id is already registered` | &#x200B;1. Développeur : recherchez l’identité existante dans les résultats de membre/utilisateur autorisé pertinents. 2. Administrateur : inspectez **Utilisateurs > Externe**, **Utilisateurs > Interne** et **Utilisateurs > Nettoyage de l&#39;utilisateur**, le cas échéant. 3. Utilisez le processus approuvé d’utilisateur existant, de déplacement ou de restauration ; ne renommez pas automatiquement l’adresse e-mail d’une personne réelle. |
| `400` / `Bad request. Check url, params and headers` | `User is already registered` | &#x200B;1. Développeur et propriétaire de l’identité : vérifiez si l’identifiant unique fourni appartient déjà à un utilisateur. 2. Administrateur : inspectez l’élève et le compte prévus plutôt que de créer une deuxième identité. 3. Réconciliez une création précédemment interrompue avant de réessayer. |
| `400` / `Bad request. Check url, params and headers` | `email-id provided is invalid` | &#x200B;1. Développeur : vérifier le format des e-mails. 2. Administrateur : inspectez **Utilisateurs > Externe > paramètres de profil > Paramètres avancés** et la liste des domaines autorisés. 3. Utilisez un domaine approuvé ou corrigez intentionnellement la restriction de profil ; le libellé peut représenter une syntaxe incorrecte ou un domaine non autorisé. |
| `400` / `Bad request. Check url, params and headers` | `External profile id is invalid` | &#x200B;1. Développeur : redécouvrez le profil avec `GET /externalProfiles` et GET l’ID renvoyé. 2. Administrateur : confirmez ce profil sous **Utilisateurs > Externe** dans le compte prévu. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is disabled` | &#x200B;1. Développeur : lisez `enabled` avant de soumettre à nouveau votre projet. 2. Administrateur : inspectez l’état du profil dans **Utilisateurs > Externe** et activez-le uniquement lorsqu’il est approuvé. 3. Ne remplacez pas le profil désactivé par `state=ACTIVE` dans le corps de l&#39;utilisateur. |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is paused` | &#x200B;1. Développeur : lisez l’état de pause du profil. 2. Administrateur : inspectez **Utilisateurs > Externes > Actions > Reprendre** et reprenez l&#39;inscription uniquement si cela est prévu. 3. Conservez l’état activé et l’état de pause sous forme de vérifications distinctes. |
| `400` / `Bad request. Check url, params and headers` | `External profile is expired` | &#x200B;1. Développeur : GET du profil et inspection de l’expiration et de l’état actuel. 2. Administrateur : approuvez toute extension dans **Utilisateurs > Externe**. 3. Passez en revue séparément les résultats désactivés/suspendus ; le simple fait d’étendre la date ne réactive pas les utilisateurs. |
| `400` / `Bad request. Check url, params and headers` | `Seat limit for the given external profile is exceeded` | &#x200B;1. Développeur : comparez le nombre actif avec la limite de sièges du profil. 2. Administrateur : inspectez **Utilisateurs > Externes > Places utilisées** et approuvez la capacité ou un autre profil prévu. 3. N’essayez pas à nouveau de créer à plusieurs reprises pour concourir pour un siège. |
| `400` / `Bad request. Check url, params and headers` | `Account is locked` | &#x200B;1. Développeur : confirmez le compte prévu et arrêtez de répéter la création d’utilisateurs. 2. Administrateur : confirmez la disponibilité du compte et coordonnez la coordination avec le support de l’Adobe lorsque l’accès au compte nécessite une assistance. 3. Aucun paramètre d’auteur ou champ JSON ne déverrouille le compte. |

La vérification par e-mail est un workflow distinct, pas une erreur à contourner en soumettant à nouveau la création d’utilisateur. Lorsque la vérification est requise, l’administrateur doit inspecter le paramètre configuré et l’élève doit suivre la notification de vérification approuvée.

### Échec du PATCH de profil et du déplacement

| HTTP et titre | Détail ou condition | S’applique à | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `Incorrect id supplied in the body` | PATCH | &#x200B;1. Développeur : définissez `data.id` sur l&#39;ID de profil de chemin d&#39;accès, en utilisant le résultat de GET actuel. 2. Administrateur : confirmez le profil prévu dans **Utilisateurs > Externe** avant une nouvelle écriture. |
| `400` / `Bad request. Check url, params and headers` | `accessKey can not be updated` | PATCH | &#x200B;1. Développeur : supprimez la clé d’accès de la modification ou conservez la clé actuelle exacte si elle est incluse. 2. Administrateur : inspectez l’URL d’inscription existante ; cette opération ne fournit pas la rotation des clés. |
| `400` / `Bad request. Check url, params and headers` | `Given Email does not belong to a valid user for the given external profile` | Changement de responsable | &#x200B;1. Développeur : obtenez des membres actifs de ce même profil et utilisez l’adresse e-mail du membre prévu. 2. Administrateur : confirmez l’abonnement et le statut du profil via **Utilisateurs > Externe > Places utilisées**. 3. N’utilisez pas un nouvel e-mail arbitraire en tant que changement de responsable. |
| `400` / `Bad request. Check url, params and headers` | Un détail signalé peut indiquer `User with email id morgan.patel@example.com has a cyclic dependency and hence managerEmail can not be updated` ; l&#39;e-mail est indicatif | Changement de responsable | &#x200B;1. Développeur : relisez le profil pour établir le responsable actuel après l’échec de la demande. 2. Administrateur : inspecter le gestionnaire et les relations hiérarchiques proposés ; sélectionner un arrangement valide sans cycle. 3. Conservez les paramètres d’image/inactivité sur la demande corrigée. |
| `400` / `An internal error occurred` | Changement de responsable rejeté lors du traitement du responsable associé | Changement de responsable | &#x200B;1. Développeur : effectuez un nouveau GET du profil avant de réessayer. 2. Administrateur : confirmez qu’il est activé et que le responsable proposé est un membre actif ; inspectez les relations hiérarchiques dans les détails de l’élève. 3. Répétez un échec répété avec les informations d’opération biffées. |
| `400` / `Bad request. Check url, params and headers` | `Updation failed` | PATCH | &#x200B;1. Développeur : lisez les paramètres de profil actuels et comparez-les avec la modification prévue. 2. Administrateur : inspectez le même profil et les membres affectés dans **Utilisateurs > Externe**. 3. Ne supposez pas que le travail lié au responsable a été annulé. |
| `400` / `Incorrect field value` | `External profile ids can't be same.` | Déplacer | &#x200B;1. Développeur : utilisez des ID source et cible différents dans la liste des profils. 2. Administrateur : confirmez le profil de destination prévu dans **Utilisateurs > Externe**. |
| `400` / `Bad request. Check url, params and headers` | L’utilisateur n’appartient pas au profil source fourni | Déplacer | &#x200B;1. Développeur : inspectez les listes de membres source et cible actuelles à l’aide de l’ID utilisateur renvoyé. 2. Administrateur : confirmez le profil actuel de l’élève via **Utilisateurs > Externe > Places utilisées**. 3. Si un déplacement précédent est terminé, ne le réexécutez pas sur l’ancienne source. |
| `412` / `An internal error occurred` | L’élève sélectionné est le gestionnaire de profil source | Déplacer | &#x200B;1. Développeur : arrêtez le déplacement et identifiez le responsable actuel à partir des données de profil/membre. 2. Administrateur : utilisez d’abord un workflow de réaffectation de responsable approuvé si un déménagement ultérieur est nécessaire. 3. Vérifiez à nouveau l’appartenance et la capacité avant de procéder à un déménagement distinct. |
| `500` / `An internal error occurred` | Nom de profil en double lors de la création ou de la mise à jour du profil | Création du profil/PATCH | &#x200B;1. Développeur : lisez à nouveau la liste des profils pour réconcilier les tentatives précédentes. 2. Administrateur : inspectez les noms dans **Utilisateurs > Externe** et sélectionnez un nom distinct approuvé. 3. Ne relisez pas la même écriture de manière répétée qu’une nouvelle tentative avec erreur temporaire. |
| `500` / `An internal error occurred` | La création du profil dépasse la vérification de l’attribution de places du compte | Création du profil | &#x200B;1. Développeur : conservez l’attribution prévue et arrêtez les tentatives automatiques. 2. Administrateur : révisez les allocations de profils existantes et la capacité du compte. 3. Ajustez uniquement avec l’approbation ou recherchez l’assistance du compte ; ne vous attendez pas à un plafond de compte pris en charge plus élevé. |
| `500` / `An internal error occurred` | La mise à jour de l’état du profil activé est bloquée pendant qu’une autre mise à jour du profil est en cours | PATCH | &#x200B;1. Développeur : effectuez un GET du profil actuel et réconciliez l’état demandé. 2. Administrateur : inspectez le profil et l’activité en cours dans **Utilisateurs > Externe**. 3. Réessayez uniquement après avoir résolu la modification en cours et confirmé l’état prévu. |
| `500` / `An internal error occurred` | La capacité du profil cible est insuffisante pour le déplacement | Déplacer | &#x200B;1. Développeur : GET la cible et comptez ses utilisateurs actifs et suspendus dans la liste des membres. 2. Administrateur : inspectez les **places utilisées** cibles et l’attribution des places. 3. Approuvez la capacité ou une destination différente, puis revérifiez l’appartenance à la source avant de soumettre à nouveau le document. |
| `500` / `An internal error occurred` | Le profil cible est introuvable lors du déplacement | Déplacer | &#x200B;1. Développeur : redécouvrez et GET les deux ID de profil dans le compte prévu. 2. Administrateur : confirmez la destination sous **Utilisateurs > Externe**. 3. Ne remplacez pas l’ID de profil d’un autre compte et ne réessayez pas aveuglément l’ancienne cible. |

Un titre générique n’identifie pas une cause unique. Les lignes ci-dessus donnent des conditions pour vérifier l&#39;opération applicable, pas un moyen de diagnostiquer chaque `500` à partir de son titre seul. Conservez le statut HTTP réel et les informations sur les demandes approuvées lorsque vous contactez le support. Un auteur ne peut pas remplacer l’appartenance à un profil, les restrictions du responsable, la capacité du compte ou l’accès OAuth.

### Vérifier le résultat après un échec

| Échec ou interruption de l’opération | Récupération ordonnée |
| --- | --- |
| Création de profil | &#x200B;1. Développeur : lisez la liste des profils pour l’enregistrement prévu. 2. Administrateur : confirmez le nom/les paramètres dans **Utilisateurs > Externe**. 3. Créez à nouveau uniquement après avoir établi que le profil prévu n’a pas déjà été créé. |
| PATCH de profil | &#x200B;1. Développeur : effectuez un GET du profil et comparez les paramètres prévus et conservés. 2. Administrateur : inspectez les effets du responsable et de l’état de l’élève. 3. Soumettez uniquement la modification approuvée en attente, en conservant les valeurs d’image/inactivité. |
| Création d’utilisateurs | &#x200B;1. Développeur : inspectez les membres du profil et tout utilisateur existant correspondant. 2. Administrateur : vérifiez les enregistrements d’utilisateur externe/interne/supprimé, le cas échéant. 3. Continuez le processus approuvé de l’utilisateur existant plutôt que de créer automatiquement une autre identité. |
| Déplacement de l’utilisateur | &#x200B;1. Développeur : lisez à la fois les abonnements et l’utilisateur. 2. Administrateur : confirmez le profil actuel et l’état de l’élève. 3. Réessayez uniquement lorsque l’utilisateur reste dans la source et que toutes les conditions de déplacement sont toujours remplies. |

## Notes d’utilisation importantes

- **Un profil n’est pas un élève.** La création d&#39;un gestionnaire prépare les paramètres d&#39;inscription et une URL ; elle ne crée pas son gestionnaire en tant qu&#39;utilisateur ni n&#39;attribue de contenu d&#39;apprentissage.
- **Activé et suspendu sont distincts.** Un nouveau profil est activé par défaut lorsque `enabled` est omis, mais démarre sans pause. Si nécessaire, mettez le PATCH en pause après sa création.
- **L’expiration peut affecter les utilisateurs existants.** Le traitement des profils expirés peut désactiver les profils et suspendre leurs utilisateurs. N&#39;utilisez pas l&#39;expiration comme une promesse d&#39;impact uniquement sur l&#39;enregistrement.
- L&#39;extension **Expiration n&#39;est pas réactivée.** Inspect a activé l’état et affecté les états utilisateur après avoir prolongé une date.
- **Le PATCH ne conserve pas tous les champs omis.** Conservez `imageUrl` et `loginRequired` lorsqu&#39;ils doivent rester.
- **Les modifications du responsable peuvent précéder une erreur ultérieure.** Lecture en arrière après l’échec d’un PATCH ; un rejet de validation ultérieur n’établit pas de restauration.
- **Les décomptes ont des objectifs différents.** `enrollmentCount` est un utilisateur actif ; l’abonnement par défaut comprend trois états ; le nombre de capacités de déplacement comprend les utilisateurs actifs et suspendus.
- **Une liste de membres vide n&#39;est pas une vérification d&#39;existence.** Confirmez le profil via son point de terminaison de détail.
- **Utiliser les identifiants renvoyés.** La chaîne de fonction/profil, l’UUID, la clé d’enregistrement et l’ID utilisateur numérique ALM d’un utilisateur ne sont pas interchangeables.
- **Aucune extension d&#39;inclusion n&#39;est fournie ici.** Les informations utilisateur associées appartiennent à des lectures d’API utilisateur autorisées séparément.
- **Les autorisations de lecture/écriture sont des autorisations distinctes.** Demandez à l’administrateur d’intégration de fournir les autorisations de lecture nécessaires pour la confirmation, et pas seulement l’autorisation d’écriture utilisée pour soumettre une modification.
- **La réussite ne prouve pas l&#39;activité de l&#39;élève.** La création d’utilisateurs n’établit pas l’adresse e-mail vérifiée, la connexion réussie, l’inscription au cours, la progression de l’apprentissage ou l’achèvement.

## Création de workflows communs

### Préparer un nouveau profil d&#39;inscription de partenaire

1. L’administrateur approuve l’audience, l’adresse e-mail du responsable, l’attribution des places, la fenêtre d’enregistrement, les domaines autorisés et les paramètres de vérification.
2. L’intégration répertorie les profils existants et vérifie le nom prévu.
3. Créez le profil à l’aide de l’option Point de terminaison 2. Utilisez `enabled=false` explicite lorsque le workflow approuvé appelle une étape d&#39;installation désactivée.
4. Stockez `data.id` et effectuez le GET du nouveau profil. Confirmez les valeurs par défaut/paramètres réels ; ne dépendez pas d’une valeur de pause de création uniquement.
5. Conservez les paramètres d’image/inactivité actuels dans le PATCH approuvé qui active ou met à jour le profil.
6. L&#39;administrateur confirme les paramètres **Utilisateurs > Externes** et partage uniquement l&#39;URL d&#39;inscription retournée actuelle avec le public visé.

### Créer le gestionnaire de profil et d&#39;autres élèves externes

1. Lisez le profil activé, sans pause, non expiré et sa capacité.
2. Si l’adresse e-mail du responsable ne comporte pas encore d’utilisateur dans ce profil, terminez le workflow d’inscription/création d’utilisateur approuvé pour cette identité. La seule création d’un profil n’a pas permis de créer le responsable.
3. Pour chaque nouvel élève, obtenez les valeurs d’identité approuvées et l’identifiant unique requis par le compte.
4. Soumettez une demande de création de membre avec le type `user`, aucun ID utilisateur et aucun remplacement de responsable.
5. Stockez l&#39;ALM `data.id` retourné, confirmez l&#39;appartenance et l&#39;état de l&#39;utilisateur, et inspectez la liaison du gestionnaire via des lectures API utilisateur autorisées.
6. Suivez le processus de vérification et de notification configuré. Ne soumettez pas à nouveau la création pour contourner une interaction de vérification incomplète.

### Déplacer un élève vers un autre profil de partenaire

1. Découvrez les ID source et cible de la liste des profils du compte. GET des deux profils.
2. Découvrez l’ID de l’élève dans la liste des membres source. Confirmez que l’élève n’est pas son responsable.
3. Passez en revue l’abonnement actif et suspendu de la cible par rapport à la capacité cible, ainsi que l’effet attendu de l’état activé.
4. Envoyer le POST de déplacement en mode requête uniquement avec `targetEPId`, pas de corps.
5. Acceptez la réponse vide `201` et vérifiez à la fois les appartenances et l&#39;état actuel/les détails de rapport de l&#39;utilisateur.
6. Après une réponse interrompue, effectuez ces lectures avant toute nouvelle tentative. L&#39;administrateur confirme le profil final via **Places utilisées**.

### Suspendre l’enregistrement sans modifier l’état activé à l’échelle du profil

1. GET le profil et conserve son URL d’image et sa période d’inactivité.
2. L’administrateur approuve une pause ou un retour dans le processus d’enregistrement externe.
3. Effectuez un PATCH entre la valeur `paused` prévue et les paramètres conservés. Ne modifiez pas `enabled`, sauf si un changement d&#39;état distinct est prévu.
4. GET du profil pour confirmer `paused`, `enabled`, l&#39;image et les paramètres d&#39;inactivité.

Suspendre l&#39;inscription est différent de désactiver un profil renseigné, qui peut suspendre les élèves.

### Renouvellement d’un profil arrivant à expiration ou expiré

1. GET du profil et inspectez l’expiration, l’état activé, l’image, le paramètre d’inactivité et les membres actifs/suspendus.
2. L’administrateur approuve une expiration future strictement dans les limites autorisées.
3. PATCH de la date d’approbation tout en conservant les paramètres qui doivent rester.
4. GET du profil. Vérifiez séparément l’état activé et les états des élèves ; l’extension de date elle-même ne réactive pas les utilisateurs suspendus.
5. Effectuez délibérément toute modification distincte approuvée à l’état activé, puis inspectez les résultats et les notifications des membres.

### Modification du gestionnaire de profil

1. Confirmez que le profil est activé et découvrez les membres actifs via sa liste de membres.
2. Obtenez l’adresse e-mail du responsable proposé à partir de l’enregistrement d’utilisateur renvoyé approprié.
3. L’administrateur examine l’appartenance et les relations hiérarchiques.
4. Envoyez un PATCH de messagerie centré sur le responsable avec des paramètres d’image/inactivité conservés.
5. GET le profil et les utilisateurs concernés pour confirmer la modification. Effectuez les mêmes lectures après une erreur, car le travail du responsable peut se terminer avant un autre échec de validation.

### Réconcilier l’appartenance à un profil externe

1. Lancez une nouvelle analyse de la liste des profils pour le compte prévu. Ne reprenez pas un décalage enregistré comme point de contrôle durable.
2. Pour chaque ID de profil, analysez les membres avec une sélection d’état explicite correspondant à l’objectif de rapport.
3. Conservez chaque ID de profil séparément de l’ID utilisateur de chaque membre. Faire correspondre les enregistrements par type de ressource et ID, et non par ordre de tableau.
4. Conserver les comptes actifs uniquement séparés des calculs d&#39;appartenance à tous les états et de capacité de déplacement.
5. Vérifiez à nouveau les enregistrements modifiés ou exceptionnels avec de nouvelles lectures et la vue **Places utilisées** de l&#39;administrateur. N’interprétez pas une page courte ou vide comme une preuve universelle de suppression.

## Préparation pour le lancement

Utilisez cette liste de contrôle avec l’administrateur et l’administrateur d’intégration avant d’activer les écritures de production.

- [ ] La région affectée est utilisée pour les autorisations, les tests de référence et les demandes d&#39;API.
- [ Les autorisations OAuth de lecture et d&#39;écriture du contexte administrateur ] correspondent aux opérations prévues.
- [ ] jetons d’élève ne sont pas utilisés pour ces sept points de terminaison administratifs.
- [ ] Chaque profil/ID utilisateur provient d&#39;une réponse prise en charge pour le compte prévu.
- [ ] Les exemples d&#39;e-mails, d&#39;identifiants uniques, d&#39;ID, de dates et de paramètres ont été remplacés par des valeurs approuvées.
- [ La création de profil ] a des paramètres activés/de vérification/de domaine explicites appropriés au workflow.
- [ ] Les noms de profil respectent la limite de 25 caractères et évitent les noms en double.
- [ ] Le nombre maximal de places est l&#39;entier entre `1` et `99998`, avec les vérifications de capacité appropriées.
- [ L&#39;expiration de ] est datée du futur et strictement avant la limite supérieure prise en charge.
- [ Le PATCH ] conserve les paramètres d&#39;image et d&#39;inactivité lorsqu&#39;ils doivent être conservés.
- [ ] Les modifications du responsable utilisent un membre de profil actif éligible et ont des relations hiérarchiques approuvées.
- [ ] La création d&#39;utilisateurs utilise les valeurs d&#39;identité requises par le compte, sans ID utilisateur ALM ni remplacement de responsable fourni.
- [ ] déplace l&#39;appartenance à la source de révision, les restrictions du responsable, la capacité active/suspendue cible et les effets d&#39;état de l&#39;élève.
- [ Les clients ] gèrent à la fois les réponses de ressources `200` et la réponse vide `201` du déplacement.
- [ La pagination ] conserve le contexte et comporte des garanties de page répétée/terminaison.
- [ ] écritures ayant échoué sont rapprochées avec des lectures avant de nouvelles tentatives.
- [ Les jetons d&#39;administrateur ], les données de responsable/membre, les clés d&#39;accès, les URL d&#39;inscription et les détails de diagnostic sont protégés.
- [ ] Un workflow de compte de test a exercé les paramètres prévus et les étapes de confirmation avant l&#39;utilisation en production.

## FAQ

**Un élève externe peut-il appeler ces API pour son propre profil ?**
Non. Les sept opérations nécessitent l’octroi OAuth approprié au contexte administrateur. La liste de modèles de l’élève n’accorde pas l’accès au point de terminaison.

**La création d’un profil crée-t-elle un élève ou inscrit-elle quelqu’un à un cours ?**
Non. Cela crée des paramètres d’enregistrement et une URL générée. Créer/inscrire des élèves séparément. L’inscription au contenu d’apprentissage est un workflow d’API différent.

**UserType doit-il être fourni pour la création d&#39;utilisateurs externes ?**
S&#39;il est omis sur ce point de terminaison, il prend par défaut la valeur `EXTERNAL`. Le cas échéant, utilisez exactement `EXTERNAL`. Le guide le montre de façon explicite pour que la population visée soit claire. `ACTIVE` est le seul état de création fourni pris en charge.

**Puis-je créer un utilisateur avec un ID utilisateur ou une adresse e-mail existant ?**
Ne fournissez pas d’ID utilisateur ALM pour cette opération de création. Une adresse e-mail/identité unique existante doit être rapprochée du workflow approuvé pour les utilisateurs existants. Pour un utilisateur externe éligible dans un autre profil, utilisez l’opération de déplacement plutôt que de créer une identité en double.

**ManagerEmail peut-il être modifié ?**
Oui, pour un profil activé et un membre actif existant éligible de ce même profil, sous réserve de relations hiérarchiques valides. Effectuez une relecture après un échec, car les modifications liées au responsable peuvent précéder une erreur de validation ultérieure.

**Pourquoi un petit PATCH a-t-il supprimé une image ou une condition d’inactivité ?**
Ces paramètres ne sont pas automatiquement conservés lorsqu’ils sont omis. Lisez d&#39;abord le profil et indiquez les valeurs `imageUrl` et `loginRequired` actuelles lorsqu&#39;elles doivent rester.

**L’extension de l’expiration réactive-t-elle les élèves ?**
Pas par lui-même. Passez en revue séparément l&#39;état activé et l&#39;état de l&#39;élève, et apportez délibérément toute modification approuvée liée à la réactivation.

**Pourquoi enrollmentCount diffère-t-il de la liste des membres ou de la capacité de déplacement ?**
Le nombre de profils correspond aux utilisateurs actifs. La liste des membres affiche par défaut les utilisateurs actifs, supprimés et suspendus. La vérification de la capacité cible pour un déplacement compte les utilisateurs actifs plus les utilisateurs suspendus.

**Puis-je utiliser include=users ou include=manager sur un point de terminaison de profil ?**
Aucune expansion des ressources connexes n&#39;est prévue pour ces sept opérations. Répertoriez les membres séparément, puis utilisez une demande détaillée de l’utilisateur autorisé pour l’extension du gestionnaire/compte prise en charge.

**Puis-je utiliser un userUniqueId en tant qu’userId dans le chemin de déplacement ?**
Non. Utilisez la chaîne numérique ALM `data.id` renvoyée pour cet utilisateur. La valeur d’identité unique définie par le compte est un champ différent.

**Une réponse de déplacement 201 vide est-elle un problème d’analyse ?**
Non. Il s’agit de la forme de réussite attendue pour cette opération de déplacement. Ne l’analysez pas au format JSON ; confirmez le résultat par des lectures de membres source/cible et une recherche d’utilisateur.

**Est-il possible de faire pivoter une clé d&#39;accès d&#39;inscription via le PATCH ?**
Non. Un autre `accessKey` fourni est rejeté. Utilisez l&#39;URL d&#39;inscription générée actuelle et le workflow d&#39;inscription administrative pris en charge ; ne traitez pas une clé d&#39;entrée comme une nouvelle valeur générée.

**Une liste de membres vide prouve-t-elle que le profil est valide et vide ?**
Non. Un ID de profil numérique sans appartenance correspondante peut produire une liste vide. Confirmez l’existence et les paramètres via le point de terminaison des détails du profil.

## Ressources supplémentaires

- [Manuel du développeur Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/integration/developer-manual)
- [Ajouter et gérer des utilisateurs, y compris des profils d’inscription externes](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/user-management/add-users-user-groups)
- [Résoudre les conflits d&#39;inscription d&#39;utilisateurs externes](https://experienceleague.adobe.com/fr/docs/learning-manager/using/knowledge-base/register-issue-external-user)
- [Choisissez votre référence API Swagger régionale et testez une opération](#test-in-the-swagger-api-reference)

Utilisez les paramètres utilisateur externe de l’administrateur pour les tâches de profil et d’abonnement, ainsi que les paramètres d’application de l’administrateur d’intégration pour les octrois et les jetons OAuth. Utilisez la référence API utilisateur distincte pour les opérations de gestion des utilisateurs supplémentaires ; ne supposez pas que ces points de terminaison de profil héritent de leurs paramètres ou autorisations.
