---
title: API Adobe Learning Manager Managed Office - Guide du développeur
description: Configurez un champ boutique, découvrez les bureaux gérés et gérez les affectations de responsable à bureau.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# API Adobe Learning Manager Managed Office

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Connectez la gestion des bureaux et des magasins à vos workflows Adobe Learning Manager. Utilisez les API Managed Office pour configurer le champ boutique du compte, répertorier les bureaux et leurs utilisateurs, et ajouter ou supprimer les affectations de gestion de bureau d&#39;un utilisateur.

Ce guide couvre six opérations, leurs autorisations d’administrateur, les formats de demande, les réponses, la pagination et le dépannage. Ces opérations ne sont pas disponibles dans le contexte de l&#39;élève. Les lectures d’API utilisateur prises en charge sont identifiées séparément lorsqu’elles vous aident à découvrir des ID ou à confirmer une modification.

**Avant de commencer :** enregistrez votre application avec les autorisations OAuth requises. Utilisez un compte de test pour les modifications de configuration et d’affectation. Une affectation de bureau peut modifier le rôle de responsable de l&#39;utilisateur cible ; confirmez les bureaux et les rôles résultants après chaque modification.

[Ouvrez la référence API pour la zone géographique de votre compte](#authentication-and-regions).

## Table des matières

1. [Portée et ressources](#scope-and-resources)
2. [Références rapides et autorisations](#quick-reference-and-permissions)
3. [Configuration de l’administrateur et de l’intégration](#administrator-and-integration-setup)
4. [Authentification et zones géographiques](#authentication-and-regions)
5. [Conventions de demande et de pagination](#request-and-pagination-conventions)
6. [Champs de ressources et identifiants](#resource-fields-and-identifiers)
7. [Inclure et informations associées](#include-and-related-information)
8. [Point de terminaison 1 : GET /managedOffices](#endpoint-1)
9. [Point de terminaison 2 : POST /managedOffices/configuration](#endpoint-2)
10. [Point de terminaison 3 : GET /managedOffices/{id}/users](#endpoint-3)
11. [Point de terminaison 4 : GET /users/{id}/managedOffices](#endpoint-4)
12. [Point de terminaison 5 : POST /users/{id}/managedOffices](#endpoint-5)
13. [Point de terminaison 6 : DELETE /users/{id}/managedOffices](#endpoint-6)
14. [Résolution des erreurs](#troubleshoot-errors)
15. [Création de workflows communs](#build-common-workflows)
16. [Foire aux questions](#frequently-asked-questions)
17. [Ressources supplémentaires](#additional-resources)

## Portée et ressources

Les opérations des groupes de balises `managed office` pour les bureaux ou magasins gérés par les utilisateurs du compte. Il ne s’agit pas d’une API d’inscription, de contenu ou de gestion générale des utilisateurs.

| Terme | Signification | Distinction importante |
| --- | --- | --- |
| Bureau géré | Bureau ou magasin associé au champ de magasin configuré du compte | Son type de ressource publique est `managedOffice`. Conserver l’ID renvoyé complet. |
| Champ Stocker | Champ actif sélectionné pour la gestion des bureaux/magasins | Le nom du champ est une chaîne et non un ID bureau. La configuration du champ ne crée pas chaque bureau nommé. |
| Utilisateur Office | Utilisateur associé à un bureau | La liste de ces utilisateurs n’affecte pas de responsable et ne déplace pas les utilisateurs entre les bureaux. |
| Responsable Office | Utilisateur interne affecté à la gestion d&#39;un bureau | L’affectation est distincte de la relation de responsable direct sur le profil d’un utilisateur. |
| Responsable direct | L&#39;utilisateur identifié par `relationships.manager.data` dans une réponse de l&#39;API utilisateur | Cette relation ne répertorie pas tous les responsables de bureau. |
| Octroi OAuth | Autorisation d&#39;application telle que `admin:read` ou `admin:write` | Les autorisations ne sont pas des rôles de compte. La sélection d’un rôle dans la référence n’accorde pas d’autorisations à un jeton. |

### Limites des opérations publiques

Cette famille prend en charge la découverte de bureaux, la découverte d&#39;utilisateurs de bureau, la configuration de champs de magasin et les modifications individuelles d&#39;affectation de responsable à bureau. Il ne publie pas un changement de nom d&#39;office, une création ou suppression d&#39;office individuel, une opération de détail d&#39;office unique, une opération de PATCH ou une opération d&#39;affectation en bloc.

Le DELETE d&#39;affectation supprime la relation entre un utilisateur et un bureau. Elle ne supprime pas l&#39;utilisateur, ni le bureau, ni les membres du bureau, ni la configuration de champ de magasin.

## Références rapides et autorisations

Tous les chemins sont relatifs à votre hôte régional suivi de `/primeapi/v2`. Les noms de chemin et de requête sont sensibles à la casse. Choisissez le rôle effectif du jeton et les autorisations OAuth pour l’opération spécifique. L’accès administrateur n’est pas un sur-ensemble général de l’accès des élèves dans la famille d’API ALM.

| # | Procédé et chemin | Objectif | Contexte de l’élève | Contexte d’administration | Réponse positive |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | Répertorier les bureaux gérés du compte | Non pris en charge | `admin:read` | 200 ; `data` tableau de bureaux gérés |
| 2 | `POST /managedOffices/configuration` | Configurer le champ de magasin du compte | Non pris en charge | `admin:write` | 204 ; pas d’organisme de réponse |
| 3 | `GET /managedOffices/{id}/users` | Liste des utilisateurs associés à un bureau | Non pris en charge | `admin:read` | Tableau d&#39;utilisateurs 200; `data` |
| 4 | `GET /users/{id}/managedOffices` | Répertorier les affectations de gestion de bureau d&#39;un utilisateur | Non pris en charge | `admin:read` | 200 ; `data` tableau de bureaux gérés |
| 5 | `POST /users/{id}/managedOffices` | Attribution d’un bureau existant à un utilisateur | Non pris en charge | `admin:write` | 201 ; pas d’organisme de réponse |
| 6 | `DELETE /users/{id}/managedOffices` | Supprimer une affectation de gestion de bureau | Non pris en charge | `admin:write` | 204 ; pas d’organisme de réponse |

Un jeton d’élève ne peut pas utiliser ces chemins en substituant son propre ID. Le fait de détenir le rôle de responsable ne fournit pas en soi l’attribution d’API administrative requise.

**Taux :** la référence de l&#39;API ne répertorie pas de taux d&#39;administration numérique spécifique à l&#39;opération pour l&#39;une de ces six opérations. Ne l’interprétez pas comme un accès illimité. Vérifiez les en-têtes de réponse liés au taux, respectez `Retry-After` lorsqu&#39;ils sont fournis et utilisez des tentatives limitées pour une limitation appropriée ou des échecs transitoires. Voir [Limitation du taux et défaillances transitoires](#rate-limiting-and-transient-failures).

## Configuration de l’administrateur et de l’intégration

### Attribuer une propriété claire

| Propriétaire | Configuration ou vérification | Impact de l’API |
| --- | --- | --- |
| Administrateur d’intégration | Enregistrez l’application OAuth sous **Applications** et accordez les autorisations administratives de lecture/écriture nécessaires | L’application ne peut appeler que des opérations autorisées pour son jeton et son compte. |
| L’administrateur | Sélectionnez **Utilisateurs > Champs actifs**, le nom du champ de magasin et son paramètre à valeur unique ou à valeurs multiples | La configuration doit utiliser un mode de champ et de valeur compatible. |
| L’administrateur | Vérifier les valeurs de champ de magasin et les utilisateurs associés à ces valeurs | Les bureaux doivent exister pour que vous puissiez récupérer leurs identifiants et affecter des responsables. |
| L’administrateur | Vérifiez la cible sous **Utilisateurs > Interne**, notamment le compte, l&#39;état et les rôles | L’affectation nécessite un utilisateur interne non supprimé dans le même compte. |
| Administrateur et propriétaire de l’intégration | Déterminez l’interface utilisateur, l’importation CSV ou le connecteur qui possède les valeurs stockées et les données utilisateur | Une importation ultérieure peut affecter les données lues par votre application. Coordonnez les modifications avec ce propriétaire. |
| Auteur | Aucune configuration de bureau géré ni aucun remplacement d&#39;autorisation | Les autorisations de création de contenu n’autorisent pas ces opérations. |

Pour les étapes documentées de l&#39;interface utilisateur, voir [Champs actifs](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/user-management/active-fields) et [Ajouter des utilisateurs dans Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/user-management/add-users-user-groups).

### Planification du champ de magasin avant d’activer la gestion

1. Demandez à l’administrateur de confirmer le nom de champ actif prévu et si un utilisateur doit contenir une ou plusieurs valeurs de magasin.
2. Dans **Utilisateurs > Champs actifs**, inspectez le champ existant et ses paramètres **Regroupables** et **À valeurs multiples**. Utilisez **Afficher les valeurs** pour inspecter ou conserver les valeurs approuvées via le workflow de l&#39;interface utilisateur prise en charge.
3. Vérifiez si le compte utilise déjà un autre champ de magasin. L’opération de configuration active un champ sélectionné ; elle ne remplace pas un champ configuré existant par un nom différent.
4. Si le champ existe déjà, utilisez le même mode à valeur unique ou à plusieurs valeurs. N’utilisez pas cette opération comme conversion de type champ.
5. Coordonnez les valeurs et l’appartenance des bureaux avec l’administrateur et l’importation ou le connecteur propriétaire. Une fois les valeurs établies, découvrez les bureaux réels avec `GET /managedOffices`.

La configuration utilise un champ actif d’utilisateur interne. Cela ne rend pas les utilisateurs externes éligibles à l&#39;affectation de responsable de bureau. Utilisez un utilisateur de test interne actif pour le test initial, tout en maintenant la règle d’éligibilité de l’API distincte : la cible doit être interne et non pas supprimée.

### Comprendre les changements de rôle

L&#39;affectation d&#39;un bureau accorde à l&#39;utilisateur cible le rôle de responsable s&#39;il ne l&#39;a pas déjà, et ALM met en file d&#39;attente une notification de nouveau responsable qui est envoyée une fois la modification validée. La suppression d&#39;une affectation ne supprime ce rôle que lorsque l&#39;utilisateur ne gère aucun autre bureau et n&#39;a aucun groupe de création de rapports actif. Vérifiez les rôles séparément via `GET /users/{id}` après la lecture des attributions de bureau.

Aucune action ne modifie `relationships.manager` sur un profil d&#39;élève. La gestion de bureau et la création de rapports directs sont des relations différentes.

## Authentification et zones géographiques

Utilisez l’hôte régional affecté à votre compte pour les demandes d’autorisation et d’API. En cas de doute, demandez à l’administrateur de confirmer la région. Les liens régionaux ci-dessous sont des points d’entrée vers la référence API et non une raison d’envoyer le jeton d’un compte à une autre région.

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Les définitions de rôle américaines sont également disponibles en tant que [JSON Admin Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN) et [JSON Learner Swagger](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER).

### Test dans la référence API Swagger

1. Ouvrez la référence pour la région de votre compte. Dans **Sélectionner un rôle**, sélectionnez **Administrateur** pour une opération Office géré. La sélection de **Élève** n&#39;active pas ces opérations.
2. Sélectionnez **Autoriser** et utilisez l&#39;autorisation pour le compte de test prévu. Le sélecteur de rôle modifie la référence affichée, et non les privilèges d’un jeton existant.
3. Développez **Managed Office** et choisissez l&#39;opération. Remplacez les exemples d’ID de chemin d’accès, d’ID de bureau et de noms de champ par les valeurs de votre compte de test.
4. Pour la configuration, remplissez les paramètres de requête et envoyez **aucun corps**. Pour POST d’affectation ou DELETE, entrez le corps JSON plat distinct affiché dans la section de point d’entrée.
5. Sélectionnez **Tester !**. Inspect **Demander l&#39;URL** pour confirmer l&#39;hôte régional, le chemin d&#39;accès et les valeurs de requête codées. La valeur **Curl** générée est une représentation de la demande ; inspectez-la à la recherche de paramètres inattendus sans partager le matériau d&#39;authentification.
6. Inspect affiche l’état et le corps de la réponse. Une réponse par écriture 201 ou 204 réussie dans cette famille n&#39;a pas de corps de ressource. Suivez les étapes de lecture en amont du point de terminaison pour confirmer le résultat souhaité.

**Important :** testez-le ! envoie une demande réelle. Utilisez un compte de test pour la configuration, l’affectation et la suppression. Biffez les jetons, les données personnelles et les champs de réponse sensibles avant de partager les demandes ou les réponses.

### En-têtes de demande

Pour lecture :

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

Pour le POST d’affectation et le DELETE, envoyez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Conservez les jetons sur un serveur principal approuvé et accordez uniquement les autorisations nécessaires pour le workflow. Les résultats des membres Office peuvent contenir des données personnelles, notamment les adresses e-mail, les champs de profil et les relations avec le responsable. Limitez la rétention, le partage des réponses et la journalisation aux utilisations approuvées.

## Conventions de demande et de pagination

### Corps de la demande et formes de réponse

| Opération | Corps de la demande | Forme de réponse |
| --- | --- | --- |
| Les trois GET | Aucun corps | JSON avec un tableau `data` |
| `POST /managedOffices/configuration` | Aucun corps ; paramètres de requête uniquement | 204 sans corps |
| `POST /users/{id}/managedOffices` | JSON plat avec `id` et `type` au niveau supérieur | 201 sans corps |
| `DELETE /users/{id}/managedOffices` | Même forme plate JSON | 204 sans corps |

N&#39;appliquez pas d&#39;enveloppe `data` aux deux corps d&#39;affectation. Ne collez pas un objet de réponse de bureau géré entier, y compris `attributes`, dans la demande d&#39;affectation. L&#39;organisme sélectionne un bureau existant ; il ne s&#39;agit pas d&#39;une mise à jour de bureau.

**Notes de référence de l&#39;API :** la référence répertorie 200 pour les trois opérations d&#39;écriture et décrit les réponses des ressources pour l&#39;affectation et la suppression. Utilisez les codes d’état et la gestion des corps vides illustrés dans ce guide. La référence marque également `isMultiValued` comme étant requise ; une valeur omise est appliquée en tant que `true`. Fournissez-le explicitement pour que le mode de configuration soit clair.

### Fichiers par lots d’ID et de format de page

| Paramètre | Utilisation dans cette famille |
| --- | --- |
| `page[offset]` | La valeur par défaut est 0. Utilisez des décalages d’entier non négatifs. |
| `page[limit]` | La valeur par défaut est 10. Utilisez une valeur positive comprise entre 1 et 100 pour une demande de liste propre sans `include`. |
| Format de page nul | Accepté, mais à éviter car il ne fait pas avancer une analyse. |
| `ids` | Publié uniquement sur les deux listes de bureaux. Transmettez au maximum 10 identifiants de bureau séparés par des virgules. Les identifications répétées sont comptabilisées dans la limite. |
| `include` | Non publié sur ces opérations. Une valeur non vide non déclarée réduit la limite de validation du format de page à 10 ; elle n’établit pas l’extension prise en charge. |
| `page[cursor]` | Paramètre de pagination non publié pour cette famille. |

Les descriptions de page de la référence indiquent maximum 10. Les pages blanches plus grandes jusqu’à 100 sont acceptées. Commencez par 10, sauf si votre workflow nécessite une page plus grande. Une page plus grande n’augmente pas la limite de lots de 10 ID.

Utilisez `ids` pour une recherche de petite taille, et non pour une exportation paginée. Laisser `page[offset]` et `page[limit]` désactivés lors de l&#39;utilisation de `ids`. Ne dépendez pas d’un comportement de pagination identique lorsque vous combinez ces paramètres.

### Continuation et commande

Suivez les étapes de pagination spécifiques au point d’entrée ci-dessous. Les listes Office peuvent renvoyer un `links.next` basé sur un décalage sur une page complète non filtrée. Les recherches avec ID explicite ne fournissent pas de liens de continuation normaux.

Pour l&#39;opération office-member, avancez `page[offset]` explicitement : sa première réponse peut omettre `links.next` même lorsque la page est pleine. Un lien suivant manquant sur cette réponse n’est pas un signal d’achèvement.

Ne supposez pas que les identifiants soient triés sous forme de nombres. Gardez `sort=id` pour les numérisations de listes Office répétables et n&#39;utilisez pas de pages Office décroissantes par utilisateur comme numérisation globale descendante fiable. Les lectures de membres Office ne publient pas de paramètre de tri. Supprimez les doublons de la paire `(type, id)` et tenez compte des modifications d&#39;appartenance au cours d&#39;une analyse.

Une valeur de continuation renvoyée par une API de prise en charge n&#39;est pas un point de contrôle de synchronisation durable. Lancez une nouvelle numérisation pour une synchronisation ultérieure, assurez la cohérence des paramètres de compte et de requête lors de chaque numérisation et protégez-vous contre les liens répétés ou les décalages non avancés. Ces opérations de liste ne sont pas un flux de suppression ou un instantané stable.

### Confirmer les modifications avant de réessayer

Le POST d’affectation et le DELETE sont traités de manière asynchrone. Seules les vérifications de validation s&#39;exécutent avant l&#39;envoi de la réponse. Un échec dans le traitement ultérieur n&#39;est pas renvoyé à l&#39;appelant, de sorte qu&#39;un 201 ou 204 ne prouve pas que la modification a été appliquée. Lisez `GET /users/{id}/managedOffices` après la demande, puis lisez `GET /users/{id}` si le rôle de responsable est important pour votre workflow.

Dans une exécution en bloc, confirmez chaque écriture avec `GET /users/{id}/managedOffices` et lisez `GET /users/{id}` uniquement lorsque vous devez vérifier le rôle de responsable. Moins d&#39;appels réduit le risque de réponse HTTP 429.

Après un dépassement de délai ou une réponse inattendue, vérifiez la relation actuelle avant de répéter une écriture. Le POST répété après l&#39;affectation peut renvoyer `User already manages the office`. Le DELETE répétitif après la suppression peut renvoyer `User does not manage the office`. Il n’y a pas non plus de raison de réessayer indéfiniment.

## Champs de ressources et identifiants

Les exemples utilisent des pseudo-identifiants, des noms et des adresses e-mail. Remplacez-les par les valeurs renvoyées pour votre compte. Les exemples de réponse abrégée montrent la structure, pas tous les champs ni un résultat en direct garanti.

### Bureau géré

| Clé JSON | Type | Signification |
| --- | --- | --- |
| `data[index].id` | String | ID Office complet, tel que `managedOffice:41001` |
| `data[index].type` | String | `managedOffice` |
| `data[index].attributes.name` | String | Nom du bureau/magasin |

Une ressource de bureau géré n&#39;a pas de relations publiées. Son nom n’est pas une entrée pour les opérations d’affectation.

### Champs utilisateur renvoyés par l&#39;opération de membre

L&#39;opération membre retourne `user` ressources. Les champs en lecture seule sont réellement présents et gèrent les champs omis ou nuls. Un champ utilisateur lisible n&#39;est pas automatiquement accessible en écriture par le biais d&#39;une opération de bureau géré.

| Clé JSON sous `data[index]` | Type | Signification |
| --- | --- | --- |
| `id` | String | ID utilisateur ALM |
| `type` | String | `user` |
| `attributes.name` | String | Nom d’affichage |
| `attributes.email` | String | Adresse e-mail ; données personnelles |
| `attributes.userUniqueId` | String | Identifiant utilisateur défini par le client ; pas l’ID utilisateur du chemin |
| `attributes.binUserId` | String | Identifiant utilisateur de forme binaire ; ne remplace pas l’ID de chemin |
| `attributes.userType` | String | Classification interne ou externe des utilisateurs |
| `attributes.state` | String | État de l&#39;utilisateur actuel ; ne le déduisez pas de l&#39;abonnement Office |
| `attributes.profile` | String | Profil ou désignation de poste ; ID de profil externe |
| `attributes.roles` | Tableau de chaînes | Rôles de compte de l’utilisateur |
| `attributes.fields` | Objet | Noms et valeurs de champs actifs ; les valeurs peuvent être des chaînes ou des tableaux |
| `attributes.metadata` | Objet | Métadonnées utilisateur supplémentaires |
| `attributes.bio` | String | Biographie de l’utilisateur |
| `attributes.avatarUrl` | String | Emplacement de l’avatar |
| `attributes.uiLocale` | String | Paramètres régionaux d’interface préférés |
| `attributes.contentLocale` | String | Paramètres régionaux de contenu préférés |
| `attributes.timeZoneCode` | String | Code de fuseau horaire enregistré |
| `attributes.lastLoginDate` | String | Date de la dernière connexion lors du renvoi |
| `attributes.enrollOnClick` | Booléen | Préférence de lancement/d’inscription de l’utilisateur |
| `attributes.preferredResolution` | String | Préférence de résolution utilisateur |
| `attributes.gamificationEnabled` | Booléen | Paramètre de ludification de l&#39;utilisateur |
| `attributes.pointsEarned` | Entier | Points gagnés lors du retour |
| `attributes.pointsRedeemed` | Entier | Points récupérés lors du retour |
| `relationships.account.data` | Identifiant des ressources | Liaison de compte avec `type=account` et un ID |
| `relationships.manager.data` | Identifiant des ressources | Liaison du responsable direct avec `type=user` et un ID |

`attributes.fields` est une donnée de champ ordinaire, et non une relation à développer. Les liens entre le compte et le directeur direct ne répertorient pas les affectations de gestion des bureaux.

### Où obtenir chaque ID

| ID ou valeur | Découvrir depuis | Où l’utiliser |
| --- | --- | --- |
| Managed-office ID | `GET /managedOffices` ou `GET /users/{id}/managedOffices`, à `data[index].id` | Chemin d&#39;accès utilisateur Office, filtre liste Office `ids`, corps d&#39;affectation/suppression |
| ID utilisateur du responsable cible | `GET /users`, à `data[index].id` ; confirmez avec `GET /users/{id}` | Chemins de GET, de POST et de DELETE gérés par l’utilisateur |
| ID utilisateur du membre Office | `GET /managedOffices/{id}/users`, à `data[index].id` | Une prise en charge autorisée de `GET /users/{id}` |
| ID utilisateur du responsable direct | `relationships.manager.data.id` dans une réponse d&#39;utilisateur autorisé | Lecture des détails de l’utilisateur annexes, soumise aux autorisations |
| ID utilisateur de l&#39;appelant actuel | `GET /user`, à `data.id` | Identification de l&#39;appelant ; il ne s&#39;agit pas automatiquement de la cible d&#39;affectation prévue |
| ID de compte | `GET /account`, à `data.id`, ou utilisateur `relationships.account.data.id` | Confirmation de compte ; ces six opérations ne prennent pas en compte un paramètre d’ID de compte |
| Nom du champ de magasin | Configuration **Utilisateurs > Champs actifs** de l&#39;administrateur | Paramètre de requête `storeAttributeName`, pas un paramètre ID |

La prise en charge de `GET /users`, `GET /users/{id}`, `GET /user` et `GET /account` utilise `admin:read` dans les workflows d&#39;administration ici. Leurs lectures d&#39;élèves documentées séparément utilisent `learner:read` et conservent leurs propres règles de visibilité.

Les ID de cours, de parcours d’apprentissage, de certification, de module, d’inscription et de profil externe ne sont pas des entrées pour cette famille de bureaux gérés. Ne les remplacez pas par un bureau ou un ID utilisateur.

## Inclure et informations associées

### Soutien par opération et rôle

Aucune opération Managed Office ne publie `include`. N’ajoutez pas d’inclusion basée uniquement sur un modèle apparaissant dans la référence. L&#39;absence d&#39;un paramètre publié ne signifie pas que chaque valeur non déclarée produit le même rejet.

| Opération | Prise en charge de l’inclusion des élèves | Prise en charge de l’inclusion par l’administrateur | Étape suivante prise en charge |
| --- | --- | --- | --- |
| `GET /managedOffices` | Opération non disponible | Non publié | Lisez les attributs office retournés ; utilisez le point de terminaison office-user pour les membres. |
| `POST /managedOffices/configuration` | Opération non disponible | Non publié ; réponse vide | Vérifiez le champ dans l’interface utilisateur d’administration, puis lisez la liste des bureaux. |
| `GET /managedOffices/{id}/users` | Opération non disponible | Non publié | Lire les détails d’un utilisateur sélectionné via l’API utilisateur de support. |
| `GET /users/{id}/managedOffices` | Opération non disponible | Non publié | Lisez les attributs Office ou récupérez les utilisateurs d&#39;un bureau séparément. |
| `POST /users/{id}/managedOffices` | Opération non disponible | Non publié ; réponse vide | Lisez à nouveau les bureaux gérés et les rôles utilisateur de l’utilisateur. |
| `DELETE /users/{id}/managedOffices` | Opération non disponible | Non publié ; réponse vide | Lisez à nouveau les bureaux gérés et les rôles utilisateur de l’utilisateur. |

Il n’existe aucun paramètre de profondeur d’inclusion pris en charge ni aucune relation de bureau polymorphe à documenter pour ces six opérations. N&#39;inventez pas une relation `include=users`, `include=managedOffices` ou `model` générique.

### Commencez par un appel de famille propre

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Lire `data[index].id`, `data[index].type` et `data[index].attributes.name`. Cette ressource n&#39;a pas de relation responsable, utilisateur ou objet d&#39;apprentissage. Pour obtenir des utilisateurs, envoyez un `GET /managedOffices/managedOffice:41001/users` distinct à l&#39;aide de l&#39;Office ID que vous avez découvert.

### Enrichir un utilisateur via un point d’entrée de support

`GET /users/{id}` est une opération d&#39;API utilisateur de prise en charge et non l&#39;une des six opérations de bureau géré. Il publie `include` pour les lectures de l&#39;élève et de l&#39;administrateur. La procédure pas à pas suivante utilise l&#39;accès autorisé à `admin:read`. L’accès des élèves reste soumis aux règles de visibilité de l’API utilisateur et n’autorise pas un appel Managed Office.

Commencez par découvrir un ID utilisateur via `GET /users` ou la réponse du membre Office. Lisez les détails de cet utilisateur sans inclure :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

Le lien identifie les ressources associées ; il ne s&#39;agit pas de leur contenu complet. Commencez par une relation publiée :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

Faites correspondre `data.relationships.manager.data` à l&#39;entrée dans `included` avec `type=user` et `id=48001`. Lisez `attributes.name` de l&#39;objet correspondant ; n&#39;utilisez pas la première entrée incluse par position.

Pour demander une relation frère, ajoutez `account`. Pour continuer le long de la relation de responsable, ajoutez `manager.manager` :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

Une réponse abrégée à la demande imbriquée peut se présenter comme suit lorsque les relations sont disponibles :

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

Les deux objets du gestionnaire complet restent dans le tableau `included` plat et de niveau supérieur. L’entrée de compte est ici raccourcie en fonction de son identité. L&#39;ID du deuxième responsable provient de l&#39;ID `relationships.manager.data.id` du premier responsable correspondant, et non d&#39;un ID Office géré.

### Lire les touches et les types de relation exacts

| Question | Clé ou règle JSON |
| --- | --- |
| Où se trouve un enregistrement de liste principale ? | `data[index]` |
| Où se trouve un enregistrement principal des détails de l’utilisateur ? | `data` |
| Où sont les valeurs ordinaires ? | `attributes` sur la ressource sélectionnée |
| Où est le lien de parenté ? | `relationships.<name>.data` |
| Où sont les ressources accrues ? | `included[index]` de niveau supérieur |
| Comment résoudre un lien ? | Faire correspondre à la fois `type` et `id`, jamais l&#39;ID seul ou la position du tableau. |
| Que signifie un point dans include ? | Suivez la relation suivante, telle que `manager.manager`. |
| Que signifie une virgule ? | Demander un autre chemin, tel que `manager,account`. |
| Ces relations sont-elles polymorphes ? | Non. L&#39;utilisateur `manager` pointe sur `user` et `account` sur `account`. Ne pas introduire de forme générique `model`. |

Utilisez des noms de relation et non des clés ou des attributs de conteneur de réponse. `data.relationships.manager`, `included.manager` et `manager.attributes.name` ne sont pas des chemins d&#39;accès inclus.

Une relation omise n&#39;est pas une déclaration universelle selon laquelle il n&#39;existe aucun enregistrement associé. Une liaison actuelle sans objet inclus correspondant n’est pas résolue ; ne créez pas ses attributs. Respectez les données nulles, omises ou restreintes. L’extension d’API utilisateur prise en charge n’accorde pas l’autorisation de divulguer la chaîne de responsables d’une personne ou de transformer cette famille en API d’élève.

## Point de terminaison 1

**GET /managedOffices**

### Objectif et accès

`GET /managedOffices` répertorie les bureaux gérés pour le champ de magasin configuré du compte. Utilisez-le pour découvrir les ID Office avant de lire les utilisateurs Office ou d&#39;affecter des responsables.

| Élément | Exigence ou comportement |
| --- | --- |
| Disponibilité des élèves | Non pris en charge |
| Disponibilité pour les administrateurs | Pris en charge avec `admin:read` |
| Fréquence | Aucun taux d&#39;administration numérique spécifique à l&#39;opération n&#39;est répertorié ; respectez la limitation observée et `Retry-After`. |
| Corps de la demande | Aucun corps |
| Succès | 200 avec un tableau `data` de ressources `managedOffice` |
| Inclure | Non publié ; aucune relation bureau géré |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et utilisation autorisées |
| --- | --- | --- | --- | --- |
| `page[offset]` | Requête | Non | 0 | Entier non négatif pour une page non filtrée |
| `page[limit]` | Requête | Non | 10 | Utilisez 1 à 100 sans `include` ; évitez zéro. |
| `sort` | Requête | Non | `id` | `id` ou `-id` ; n&#39;utilisez pas l&#39;ordre des ID numériques. |
| `ids` | Requête | Non | Non défini | Au maximum 10 identifiants de bureau séparés par des virgules dans une réponse précédente à une liste de bureaux |

`include` et `page[cursor]` ne sont pas des paramètres publiés. Utilisez des demandes distinctes pour les informations utilisateur associées.

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

Stocker `data[index].id` exactement tel que renvoyé. Ne pas dériver un ID de `attributes.name`.

Petite recherche utilisant des identifiants déjà découverts :

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

Ne définissez pas les paramètres de pagination pour cette recherche. Les identifiants correctement formés qui ne correspondent pas aux bureaux disponibles peuvent être omis du résultat ; une liste vide de 200 n’est pas une vérification d’existence de style 404.

### Pagination, tri et mises en garde

Commencez par le décalage 0. Pour une liste non filtrée, suivez un `links.next` basé sur un décalage lorsqu&#39;il est renvoyé ; sinon, avancez de la taille de page demandée lorsque la réponse appelle une autre page. Utilisez une protection de terminaison et vérifiez les enregistrements répétés si la liste change au cours de l&#39;analyse.

Conserver `sort=id` tout au long d&#39;une numérisation. Le tri s&#39;effectue par ID, et non par nom de bureau, recommandation ou séquence d&#39;activité. Ne dépendez pas d’un ordre numérique identique pour les lectures de bureau. Les recherches avec ID explicite ne sont pas une séquence de continuation.

Une liste vide peut signifier qu&#39;aucun bureau ne correspond au filtre ou qu&#39;aucune configuration de magasin n&#39;est disponible. Demandez à l&#39;administrateur de vérifier **Utilisateurs > Champs actifs**, les valeurs de magasin approuvées et le workflow de champ de magasin configuré. Ne pas déduire que toutes les données de bureau ont été supprimées.

### Erreurs

| Échec | état HTTP | Dépannage |
| --- | --- | --- |
| Filtre Office-ID incorrect | 400 | [ID Office non valides](#invalid-office-ids) |
| Plus de 10 identifiants fournis | 400 | [Trop d&#39;identifiants](#too-many-ids) |
| Valeurs de page non valides ou surdimensionnées | 400 | [Valeurs de page](#page-values) |
| Valeur de tri non prise en charge | 400 | [Tri et sélection des champs](#sort-and-field-selection) |
| Contexte d&#39;autorisation incorrect | 401 | [Autorisation](#authorization) |

## Point de terminaison 2

**POST /managedOffices/configuration**

### Objectif et accès

`POST /managedOffices/configuration` configure le champ actif du compte pour la gestion des bureaux/magasins. Il s’agit d’une opération de configuration de compte, et non de la création d’un bureau ou de l’affectation d’un responsable.

| Élément | Exigence ou comportement |
| --- | --- |
| Disponibilité des élèves | Non pris en charge |
| Disponibilité pour les administrateurs | Pris en charge avec `admin:write` |
| Fréquence | Aucun taux d&#39;administration numérique spécifique à l&#39;opération n&#39;est répertorié ; respectez la limitation observée et `Retry-After`. |
| Corps de la demande | **Aucun corps** ; paramètres de requête uniquement |
| Succès | 204 sans corps de réponse |
| Pagination et tri | Non applicable |
| Inclure | Non publié ; aucune réponse de ressource à développer |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et utilisation autorisées |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | Requête | Oui | Aucune | Nom de champ actif non vide accepté par l’administrateur |
| `isMultiValued` | Requête | Non, fournir explicitement | `true` | `true` pour plusieurs valeurs de magasin ou `false` pour une seule valeur |

Les repères de référence `isMultiValued` sont requis et répertorient 200 réussites. Utilisez la valeur de requête explicite et la gestion 204 corps vides illustrées ici.

### Autorisations, conditions préalables et valeurs à remplacer

- Utilisez un jeton de contexte d&#39;administration avec `admin:write`.
- Demandez à l&#39;administrateur de vérifier **Utilisateurs > Champs actifs**, le nom de champ prévu et son mode de valeur.
- Remplacez `Store` dans l&#39;exemple par le nom de champ prévu. Il s’agit d’un nom de champ fictif, pas d’un ID de bureau.
- Si le champ existe, faites correspondre son mode à valeur unique ou à valeurs multiples. Si un champ de magasin est déjà configuré, n’essayez pas de le remplacer par un autre nom de champ.
- Vérifiez la capacité du compte pour d’autres champs à plusieurs valeurs avant d’en créer un. Coordonnez les valeurs des champs faisant autorité et la propriété de l’importation.

### Procédé et chemin

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**Corps de la demande : aucun corps.** N&#39;envoyez pas d&#39;objet JSON vide et ne déplacez pas ces valeurs dans `attributes`. Codez la valeur de la requête si le nom du champ contient des espaces ou d’autres caractères réservés.

Pour un champ à valeur unique convenu :

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### Réponse

```http
HTTP/1.1 204 No Content
```

Il n&#39;y a pas d&#39;ID Office, de ressource de champ ou d&#39;objet `data` renvoyé à analyser. La réutilisation du même champ configuré et du mode de valeur compatible ne crée pas une deuxième configuration de magasin.

### Confirmer le résultat

1. Demandez à l&#39;administrateur d&#39;inspecter le champ sous **Utilisateurs > Champs actifs**, y compris son nom, **Regroupable** et le paramètre **À valeurs multiples**.
2. Confirmez les valeurs de magasin approuvées et les utilisateurs qui leur sont associés via l’interface utilisateur propriétaire ou le workflow d’importation.
3. Envoyez `GET /managedOffices` et conservez les identifiants de bureau qu&#39;il renvoie.
4. Si la liste des bureaux est vide, vérifiez si les valeurs de magasin et l&#39;appartenance aux bureaux ont été établies. La configuration des champs ne suffit pas à prouver l’existence de bureaux nommés.

### Erreurs et mises en garde

| Échec | état HTTP | Dépannage |
| --- | --- | --- |
| Paramètre de requête `storeAttributeName` manquant | 400 | [Paramètres manquants](#missing-parameters) |
| Nom de champ ou mode de valeur incompatibles, capacité de champ ou autre échec de configuration | 400 | [Échec de la configuration](#configuration-failure) |
| Valeur de requête ou format de requête incorrect | 400 | [Format de la demande](#request-format) |
| Contexte d&#39;autorisation incorrect | 401 | [Autorisation](#authorization) |

Les échecs de configuration peuvent être signalés comme `Error` avec `Unable to create store configuration`. Ne vous attendez pas à recevoir un message d’erreur public distinct pour chaque paramètre de champ ou de compte incompatible. Un auteur ne peut pas résoudre un problème d’autorisation de champ de magasin ou OAuth.

## Point de terminaison 3

**GET /managedOffices/{id}/users**

### Objectif et accès

`GET /managedOffices/{id}/users` répertorie les utilisateurs associés à un bureau géré. Utilisez l&#39;ID bureau renvoyé par une opération de liste bureau, et non un nom de bureau ou un ID utilisateur.

| Élément | Exigence ou comportement |
| --- | --- |
| Disponibilité des élèves | Non pris en charge |
| Disponibilité pour les administrateurs | Pris en charge avec `admin:read` |
| Fréquence | Aucun taux d&#39;administration numérique spécifique à l&#39;opération n&#39;est répertorié ; respectez la limitation observée et `Retry-After`. |
| Corps de la demande | Aucun corps |
| Succès | 200 avec un tableau `data` de ressources `user` |
| Tri | Aucun paramètre de tri n&#39;est publié. N&#39;assumez pas un ordre de membres stable. |
| Inclure | Non publié ; enrichissez les utilisateurs individuels via l’API utilisateur de support. |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et utilisation autorisées |
| --- | --- | --- | --- | --- |
| `id` | Chemin | Oui | Aucune | Identifiant complet de bureau géré de `GET /managedOffices` ou `GET /users/{id}/managedOffices` |
| `page[offset]` | Requête | Non | 0 | Entier non négatif |
| `page[limit]` | Requête | Non | 10 | Utilisez 1 à 100 sans `include` ; évitez zéro. |

Aucun paramètre `ids`, filtre d&#39;état utilisateur, `sort`, `include` ou `page[cursor]` n&#39;est publié pour cette opération. Ne copiez pas ces paramètres à partir de `GET /users` ou d&#39;une liste Office.

### Demande et réponse abrégée

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

L&#39;ID principal est l&#39;ID utilisateur du membre. Le champ `Store` est indicatif ; utilisez le nom du champ de compte réel. L’exemple utilisateur est abrégé et ne promet pas que chaque réponse contient tous ces champs.

### Pagination et lectures associées

1. Commencez par `page[offset]=0` et un format de page positif fixe, tel que 10.
2. Lisez les utilisateurs renvoyés et leurs états réels. Cette opération ne publie pas de filtre de sélection d’état.
3. Lorsqu’une autre page est nécessaire, avancez le décalage en fonction du format de page demandé, tel que 0, 10 ou 20. N&#39;attendez pas qu&#39;une première page `links.next` soit absente.
4. Comparez les ID utilisateur pour supprimer les doublons et détecter les résultats qui ne progressent pas. Vérifiez à nouveau si l’abonnement Office change pendant la pagination.
5. Si une lecture est partielle ou incohérente, inspectez les métadonnées de réponse et confirmez les utilisateurs concernés via `GET /users/{id}`. Ne traitez pas une numérisation interrompue comme une exportation terminée.

Pour plus d&#39;informations sur un utilisateur sélectionné, commencez par envoyer le `GET /users/{id}` de support sans inclure. Ajoutez uniquement les relations publiées de ce point de terminaison, comme indiqué dans [Inclure et informations associées](#include-and-related-information).

### Erreurs et mises en garde

| Échec | état HTTP | Dépannage |
| --- | --- | --- |
| ID Office incorrect | 400 | [ID Office non valides](#invalid-office-ids) |
| Office est manquant ou indisponible dans les bureaux configurés du compte | 400 | [Office non disponible](#office-not-available) |
| Valeurs de page non valides ou surdimensionnées | 400 | [Valeurs de page](#page-values) |
| Contexte d&#39;autorisation incorrect | 401 | [Autorisation](#authorization) |

Une affectation de chef de bureau et l&#39;appartenance à un bureau ne sont pas la même chose. Cette liste n&#39;identifie pas tous les utilisateurs qui gèrent le bureau, et la récupération d&#39;un membre n&#39;autorise pas l&#39;affectation de ce membre en tant que responsable. Utilisez séparément les conditions préalables à l’affectation.

## Point de terminaison 4

**GET /users/{id}/managedOffices**

### Objectif et accès

`GET /users/{id}/managedOffices` répertorie les affectations de gestion de bureau pour un utilisateur explicitement sélectionné. Il ne s’agit pas de la liste des bureaux auxquels l’utilisateur appartient en tant que membre.

| Élément | Exigence ou comportement |
| --- | --- |
| Disponibilité des élèves | Non pris en charge, y compris les demandes d’auto-assistance |
| Disponibilité pour les administrateurs | Pris en charge avec `admin:read` |
| Fréquence | Aucun taux d&#39;administration numérique spécifique à l&#39;opération n&#39;est répertorié ; respectez la limitation observée et `Retry-After`. |
| Corps de la demande | Aucun corps |
| Succès | 200 avec un tableau `data` de ressources `managedOffice` |
| Inclure | Non publié ; aucune relation bureau géré |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et utilisation autorisées |
| --- | --- | --- | --- | --- |
| `id` | Chemin | Oui | Aucune | ID utilisateur ALM numérique de `GET /users` ; confirmer jusqu’à `GET /users/{id}` |
| `page[offset]` | Requête | Non | 0 | Entier non négatif pour une page non filtrée |
| `page[limit]` | Requête | Non | 10 | Utilisez 1 à 100 sans `include` ; évitez zéro. |
| `sort` | Requête | Non | `id` | `id` ou `-id` ; utilisez `id` pour une analyse. |
| `ids` | Requête | Non | Non défini | Au maximum 10 identifiants de bureau à partir d&#39;une réponse de liste de bureaux, et non des identifiants d&#39;utilisateur |

### Demande et réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

Pour vérifier un petit ensemble de bureaux connus après une modification :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

Pour une confirmation complète des affectations restantes, lisez également la liste des bureaux non filtrés. Ne combinez pas `ids` avec des paramètres de page.

### Pagination, tri et contrôles d’identité

Pour une numérisation non filtrée, conservez `sort=id` et le même format de page. Suivez le lien suivant basé sur le décalage à l’endroit où il est renvoyé et protégez-vous contre la répétition des pages. N&#39;utilisez pas `sort=-id` avec plusieurs pages comme séquence globale descendante fiable ; l&#39;ordre des pages retournées ne garantit pas l&#39;ordre de numérisation global.

Cette liste n’est pas une vérification de l’existence ou de l’état de l’utilisateur. Un ID numérique sans affectation peut renvoyer 200 et un tableau vide. Confirmez la cible indépendamment via `GET /users/{id}` et demandez à l&#39;administrateur de vérifier **Utilisateurs > Interne** avant une écriture. Ne déduisez pas qu’une affectation renvoyée rend un utilisateur supprimé ou inadapté éligible à une nouvelle affectation.

La liste des bureaux de compte est la source pour les bureaux actuellement configurés. Confirmez un bureau là-bas avant de l&#39;affecter ou de le supprimer ; la liste d&#39;affectation d&#39;un utilisateur à elle seule ne peut pas remplacer cette vérification.

### Erreurs

| Échec | état HTTP | Dépannage |
| --- | --- | --- |
| ID utilisateur de chemin non numérique | 400 | [ID utilisateur non valides](#invalid-user-ids) |
| Filtre Office-ID incorrect | 400 | [ID Office non valides](#invalid-office-ids) |
| Plus de 10 identifiants fournis | 400 | [Trop d&#39;identifiants](#too-many-ids) |
| Valeur de page ou de tri non valide | 400 | [Valeurs de page](#page-values) et [Tri et sélection des champs](#sort-and-field-selection) |
| Contexte d&#39;autorisation incorrect | 401 | [Autorisation](#authorization) |

## Point de terminaison 5

**POST /users/{id}/managedOffices**

### Objectif et accès

`POST /users/{id}/managedOffices` ajoute un bureau existant aux affectations de gestion de bureau de l&#39;utilisateur spécifié. Le rôle de responsable est accordé à un utilisateur interne éligible qui ne l’a pas encore.

| Élément | Exigence ou comportement |
| --- | --- |
| Disponibilité des élèves | Non pris en charge |
| Disponibilité pour les administrateurs | Pris en charge avec `admin:write` |
| Fréquence | Aucun taux d&#39;administration numérique spécifique à l&#39;opération n&#39;est répertorié ; respectez la limitation observée et `Retry-After`. |
| Corps de la demande | Obligatoire ; JSON plat, non inclus dans `data` |
| Réponse positive | 201 sans corps ; confirmez l&#39;affectation résultante séparément. |
| Pagination, tri et inclusion | Non applicable ; aucune commande de requête publiée pour ces fonctionnalités |

### Paramètres et champs de corps

| Nom | Lieu | Obligatoire | Valeur et source |
| --- | --- | --- | --- |
| `id` dans le chemin | Chemin | Oui | ID ALM numérique de l&#39;utilisateur cible à partir de `GET /users` |
| `id` dans le corps | JSON, niveau supérieur | Oui | Office ID existant de `GET /managedOffices` |
| `type` | JSON, niveau supérieur | Recommandé comme indiqué | Utilisez `managedOffice`, comme indiqué dans la référence API. |

Les deux identifiants identifient des ressources différentes. Le chemin sélectionne un utilisateur ; le corps sélectionne un bureau. Aucun score, date, champ de profil utilisateur ou attribut de bureau n’est requis. Le fait de fournir un nom ne renomme ni ne crée le bureau.

### Autorisations et conditions préalables

1. Utilisez un jeton de contexte d&#39;administration avec `admin:write`. Utilisez `admin:read` pour les lectures de confirmation correspondantes.
2. Découvrez et confirmez l’utilisateur cible via `GET /users` et `GET /users/{id}`. Demandez à l’administrateur de vérifier que l’utilisateur appartient au même compte, qu’il est interne et qu’il n’est pas supprimé.
3. Découvrir le bureau via `GET /managedOffices`. Le bureau doit être actif et disponible sous le champ de magasin configuré du compte.
4. Lisez `GET /users/{id}/managedOffices` et confirmez que l&#39;utilisateur ne gère pas déjà le bureau.
5. Acceptez l’effet de rôle de responsable avec l’administrateur. Le statut de responsable existant n’est pas un prérequis ; cette affectation peut l’accorder.

### Procédé et chemin

Remplacez `48213` par l&#39;ID utilisateur réel découvert ci-dessus.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corps JSON prêt pour le collage

Remplacez `managedOffice:41001` par un Office ID existant renvoyé pour le même compte. Ces pseudo-identifiants ne promettent pas une demande réussie.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Réponse et confirmation

```http
HTTP/1.1 201 Created
```

Il n&#39;y a pas d&#39;objet managed-office ou d&#39;ID d&#39;opération renvoyé. Ne pas analyser un corps JSON à partir de cette réponse ou le traiter seul comme une confirmation que la relation a persisté.

1. Lire `GET /users/48213/managedOffices?ids=managedOffice:41001` à l&#39;aide des ID réels et de l&#39;accès à `admin:read`.
2. Confirmez que le bureau prévu apparaît dans `data`. S’il n’est pas apparu, utilisez des lectures de suivi limitées ; ne répétez pas immédiatement le POST.
3. Lisez `GET /users/48213` et inspectez `data.attributes.roles` si le rôle de responsable fait partie du résultat prévu. L&#39;administrateur peut également inspecter les rôles de l&#39;utilisateur sous **Utilisateurs > Interne**.
4. Si l’affectation n’apparaît toujours pas, confirmez le compte, la disponibilité du bureau, l’éligibilité de la cible et si une autre intégration a modifié les données. Réaffecter une incohérence persistante avec les détails de la demande et de la réponse biffés.

### Erreurs

| Échec | état HTTP | Dépannage |
| --- | --- | --- |
| Corps manquant, illisible ou enveloppé | 400 | [Corps de l&#39;affectation](#assignment-body) |
| Format Office-ID non valide | 400 | [ID Office non valides](#invalid-office-ids) |
| Office non disponible pour le compte | 400 | [Office non disponible](#office-not-available) |
| Éligibilité d’utilisateur cible non valide ou manquante | 400 | [Éligibilité des utilisateurs](#user-eligibility) |
| L&#39;utilisateur gère déjà le bureau | 400 | [L&#39;affectation existe déjà](#assignment-already-exists) |
| Contexte d&#39;autorisation incorrect | 401 | [Autorisation](#authorization) |

Une demande peut être renvoyée avant la fin du traitement ultérieur. La lecture de confirmation fait partie du workflow, y compris après les délais d’attente. Il ne s’agit pas d’une opération en bloc ou d’une mise à jour de profil de responsable direct.

## Point de terminaison 6

**DELETE /users/{id}/managedOffices**

### Objectif et accès

`DELETE /users/{id}/managedOffices` supprime une affectation de gestion de bureau de l&#39;utilisateur spécifié. Le bureau lui-même et ses membres sont conservés.

| Élément | Exigence ou comportement |
| --- | --- |
| Disponibilité des élèves | Non pris en charge |
| Disponibilité pour les administrateurs | Pris en charge avec `admin:write` |
| Fréquence | Aucun taux d&#39;administration numérique spécifique à l&#39;opération n&#39;est répertorié ; respectez la limitation observée et `Retry-After`. |
| Corps de la demande | Obligatoire ; JSON plat, non inclus dans `data` |
| Réponse positive | 204 sans corps ; confirmez l’affectation résultante séparément. |
| Pagination, tri et inclusion | Non applicable ; aucune commande de requête publiée pour ces fonctionnalités |

### Paramètres et champs de corps

| Nom | Lieu | Obligatoire | Valeur et source |
| --- | --- | --- | --- |
| `id` dans le chemin | Chemin | Oui | ID ALM numérique de l&#39;utilisateur cible à partir de `GET /users` |
| `id` dans le corps | JSON, niveau supérieur | Oui | ID Office de `GET /managedOffices` et liste d&#39;affectations de l&#39;utilisateur |
| `type` | JSON, niveau supérieur | Recommandé comme indiqué | Utilisez `managedOffice`, comme indiqué dans la référence API. |

Le DELETE a besoin de cet organisme. Ne le remplacez pas par un paramètre de requête Office non documenté et ne supposez pas que toutes les affectations sont supprimées si aucun ID Office n&#39;est fourni.

### Autorisations et conditions préalables

1. Utilisez un jeton de contexte d’administration avec un accès `admin:write` et `admin:read` pour les lectures de confirmation.
2. Confirmez l&#39;utilisateur via le `GET /users/{id}` de support. L’utilisateur doit être interne, pas supprimé, et se trouver dans le même compte.
3. Confirmez le bureau via `GET /managedOffices` et vérifiez l’affectation existante via `GET /users/{id}/managedOffices`.
4. Demandez à l’administrateur d’évaluer l’impact sur le rôle. La suppression du bureau géré final peut supprimer le rôle de responsable s&#39;il ne reste aucun groupe de rapports actif.
5. Confirmez que la suppression est prévue. Elle est distincte de la suppression d’un bureau ou du déplacement de ses utilisateurs.

### Procédé et chemin

Remplacez l’ID utilisateur du chemin fictif par l’ID utilisateur découvert ci-dessus.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### Corps JSON prêt pour le collage

Remplacez l&#39;ID bureau par le bureau réel à supprimer de la liste d&#39;affectation de cet utilisateur. L’exemple ne promet pas de réussir avec les valeurs factices.

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### Réponse et confirmation

```http
HTTP/1.1 204 No Content
```

Il n’existe aucun corps de ressource JSON. Une réponse corps vide est normale, mais le changement de relation souhaité doit encore être confirmé.

1. Lisez `GET /users/48213/managedOffices?ids=managedOffice:41001` avec les ID réels et confirmez que le bureau n&#39;apparaît plus.
2. Lisez la liste des affectations non filtrées pour confirmer les bureaux restants. Si le bureau cible apparaît toujours, effectuez des lectures de suivi limitées avant de décider si la suppression a échoué.
3. Lisez `GET /users/48213` et inspectez `data.attributes.roles`. Demandez à l’administrateur de vérifier les bureaux gérés restants et les relations de reporting actives si le rôle de responsable est conservé.
4. Après un délai d’expiration, vérifiez l’affectation avant de répéter le DELETE. S’il est déjà absent, réconciliez le workflow plutôt que d’envoyer la suppression à plusieurs reprises.

### Erreurs et mises en garde

| Échec | état HTTP | Dépannage |
| --- | --- | --- |
| Corps manquant ou illisible, ou ID de corps manquant | 400 | [Corps de l&#39;affectation](#assignment-body) |
| ID bureau non valide ou bureau non disponible | 400 | [ID Office non valides](#invalid-office-ids) et [Office non disponible](#office-not-available) |
| Utilisateur cible non valide ou non éligible | 400 | [Éligibilité des utilisateurs](#user-eligibility) |
| L&#39;utilisateur ne gère pas le bureau | 400 | [L&#39;affectation n&#39;existe pas](#assignment-does-not-exist) |
| Contexte d&#39;autorisation incorrect | 401 | [Autorisation](#authorization) |

La suppression d’un bureau ne supprime pas nécessairement le rôle de responsable. Il ne modifie pas le lien direct-manager sur le profil d’un autre utilisateur et ne supprime pas l’appartenance à un bureau ni le champ de magasin.

## Résolution des erreurs

Lisez le statut HTTP avant d’interpréter le corps. Une demande peut échouer avant que l&#39;opération n&#39;atteigne ses vérifications d&#39;activité, et la correction d&#39;une entrée peut exposer le problème suivant. Ne supposez pas que chaque erreur utilise la même forme JSON ou que tous les échecs de validation sont renvoyés en même temps.

Une réponse 400 abrégée peut utiliser cette forme :

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

Lire `title` et `source.info` lorsqu&#39;ils sont présents. Les autres réponses peuvent omettre `source` ou utiliser un corps différent. L’état HTTP reste la principale indication d’état. Ne publiez pas de jetons, de données personnelles ou de matériau de diagnostic à partir des réponses aux erreurs.

### Référence d’erreur

| état HTTP | Titre | Détail ou condition | Procédure |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | Le contexte administratif ou l’autorisation n’est pas accepté | [Autorisation](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [Paramètres manquants](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | Corps d’affectation manquant ou illisible | [Corps de l&#39;affectation](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [Corps de l&#39;affectation](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [ID Office non valides](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [ID Office non valides](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Office non disponible](#office-not-available) |
| 400 | `Invalid User IDs.` | ID utilisateur non numérique sur le GET utilisateur-bureau | [ID utilisateur non valides](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [Éligibilité des utilisateurs](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [L&#39;affectation existe déjà](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [L&#39;affectation n&#39;existe pas](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [Trop d&#39;identifiants](#too-many-ids) |
| 400 | `Page limit exceeded` | Limite de taille de page applicable, telle que `100` ou `10` | [Valeurs de page](#page-values) |
| 400 | `Bad request. Check url, params and headers` | Valeurs de page négatives | [Valeurs de page](#page-values) |
| 400 | `Field Type incorrect` | Valeur `sort` non prise en charge ; les détails identifient les valeurs autorisées | [Tri et sélection des champs](#sort-and-field-selection) |
| 400 | `Incorrect field key` ou `Incorrect field value` | Entrée de sélection de champ supplémentaire non valide | [Tri et sélection des champs](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [Échec de la configuration](#configuration-failure) |
| 400 | `Unsupported Media Types` | En-têtes de média non pris en charge | [Format de la demande](#request-format) |
| 400 | `Generic Error. Check your input.` | Conversion de requête non valide, conversion d’ID utilisateur d’affectation ou autre échec de requête | [Format de la demande](#request-format) |
| 400 | `Method Not Supported` ou `Invalid Url` | Méthode ou chemin de requête incorrect | [Format de la demande](#request-format) |
| 429 | Le corps peut différer de la forme d’erreur de ressource | Limite de débit atteinte ; inspecter `Retry-After` | [Limitation du taux et défaillances transitoires](#rate-limiting-and-transient-failures) |

Le libellé et la casse d’un message peuvent varier dans une réponse. Utilisez la condition, l’état HTTP et les détails disponibles ensemble ; ne codez pas en dur une enveloppe d’erreur universelle. Les listes 200 vides nécessitent une vérification des résultats distincte, décrite sous [Résultats vides ou incomplets](#empty-or-incomplete-results).

### Autorisation

**Propriétaire :** administrateur d&#39;intégration pour les attributions d&#39;applications et l&#39;émission de jetons ; développeur d&#39;applications pour les en-têtes de demande. Un auteur ne peut pas accorder d’accès d’API d’administration.

1. Confirmez l’hôte régional correct et la présence de l’en-tête d’autorisation. Ne collez pas de jeton dans les journaux, les URL de demande partagées ou les captures d’écran.
2. Demandez à l&#39;administrateur d&#39;intégration d&#39;inspecter l&#39;application sous **Applications**, ses autorisations administratives de lecture/écriture et le rôle effectif du jeton. Le sélecteur de rôle de la référence ne modifie pas le jeton.
3. Confirmez que le jeton appartient au compte prévu et qu’il n’a pas expiré ni été révoqué. Obtenez un jeton valide via le workflow OAuth approuvé si nécessaire.
4. Réessayez la requête correctement autorisée. Ne remplacez pas un jeton de contexte d’élève ou de responsable par un jeton de contexte d’administrateur sur ces six opérations.

Il n’existe aucun champ actif ou correctif d’interface utilisateur de l’auteur pour un jeton incorrect ou expiré. Une autorisation d’application est distincte du rôle de responsable de l’utilisateur cible.

### Paramètres manquants

**Propriétaire :** Développeur d&#39;applications. La confirmation de l&#39;administrateur concerne uniquement le choix du nom du champ de magasin, et non la résolution d&#39;une clé de requête manquante.

1. Pour la configuration, ajoutez `storeAttributeName` à la chaîne de requête avec l&#39;orthographe exacte et une valeur non vide.
2. Demandez à l&#39;administrateur de confirmer cette valeur sous **Utilisateurs > Champs actifs**. Ne le remplacez pas par un ID de bureau ou un nom de profil.
3. Fournissez `isMultiValued=true` ou `isMultiValued=false` explicitement pour correspondre au mode de champ prévu. Omission prend par défaut la valeur true ; il ne s’agit pas d’un cas distinct de paramètre manquant.
4. Renvoyez le POST de requête uniquement sans corps et confirmez le résultat de la configuration.

### Corps de l’affectation

**Propriétaire :** Développeur d&#39;applications. Aucun administrateur ou auteur ne répare un fichier JSON non valide ou un ID de niveau supérieur manquant.

1. Pour le POST d’affectation ou le DELETE, envoyez l’exemple JSON plat séparé de la section de point de terminaison. Les deux méthodes nécessitent un corps.
2. Placez l&#39;ID Office complet dans le `id` de niveau supérieur. Un corps enveloppé dans `data`, ou un ID placé uniquement dans `attributes`, ne fournit pas cette valeur de niveau supérieur.
3. Utilisez `type=managedOffice` comme indiqué, une chaîne JSON pour l’ID et le `Content-Type` documenté. Supprimez les champs de réponse sans lien entre eux du corps.
4. Découvrez l’ID Office réel via `GET /managedOffices`. L’administrateur peut confirmer la disponibilité de bureau après correction du formatage, mais cette vérification de l’interface utilisateur n’est pas une réparation JSON.
5. Réessayez uniquement après avoir vérifié si une demande précédente a déjà créé ou supprimé l’affectation.

### ID Office non valides

**Propriétaire :** Développeur de l&#39;application pour le formatage ; Administrateur pour la confirmation du bureau prévu.

1. Obtenez des ID à partir de `GET /managedOffices` ou de `GET /users/{id}/managedOffices`. Conservez le préfixe `managedOffice:` complet suivi des chiffres renvoyés.
2. N&#39;utilisez pas un ID numérique vide, un nom d&#39;entreprise, un ID utilisateur ou un ID d&#39;une autre ressource. Supprimez les espaces supplémentaires et ne modifiez pas la casse.
3. Pour `ids`, utilisez des identifiants de bureau séparés par des virgules, sans entrées vides ou mal formées et avec au maximum 10 valeurs fournies.
4. Demandez à l&#39;administrateur de confirmer le champ boutique et la valeur prévue sous **Utilisateurs > Champs actifs** si vous ne pouvez pas redécouvrir le bureau.
5. Renvoyez la demande corrigée. Un Office ID valide sur le plan syntaxique nécessite toujours la vérification de la disponibilité du compte ci-dessous.

### Office non disponible

**Propriétaire :** administrateur pour la configuration et les valeurs des champs boutique ; développeur d&#39;applications pour la sélection d&#39;ID de même compte. Les auteurs ne peuvent pas rendre un bureau disponible.

1. Lire `GET /managedOffices` en utilisant le même compte et le même contexte d&#39;autorisation que la demande qui a échoué.
2. Confirmez que le bureau cible est retourné. Ne vous fiez pas uniquement à un ID enregistré ou à la liste d’affectations historiques d’un utilisateur.
3. Demandez à l&#39;administrateur de vérifier **Utilisateurs > Champs actifs**, le nom du champ de magasin configuré, les valeurs approuvées et si le bureau associé est toujours actif et disponible.
4. Coordonnez-vous avec le propriétaire de l’importation ou du connecteur si les valeurs de magasin ou les associations d’utilisateurs sont gérées en amont. Ne créez pas un bureau similaire simplement pour réutiliser une ancienne pièce d’identité.
5. Utilisez un Office ID valide nouvellement redécouvert ou faites remonter l’incompatibilité avec les détails de la demande biffés. Vérifiez le devoir avant de retenter une opération d’écriture.

### ID utilisateur non valides

**Propriétaire :** développeur de l&#39;application pour la sélection d&#39;ID ; administrateur pour la confirmation de l&#39;utilisateur cible prévu.

1. Découvrez la cible via `GET /users` et utilisez sa chaîne `data[index].id` dans le chemin user-office.
2. N&#39;utilisez pas d&#39;adresse e-mail, `userUniqueId`, d&#39;UUID binaire, d&#39;ID de bureau ou d&#39;ID fictif de ce guide.
3. Lisez `GET /users/{id}` pour confirmer la personne et le compte prévus. Une liste utilisateur-bureau renvoyant une baie vide n&#39;est pas une vérification d&#39;identité.
4. Demandez à l&#39;administrateur d&#39;inspecter la cible sous **Utilisateurs > Interne** avant l&#39;affectation ou la suppression. Utilisez la procédure d’éligibilité ci-dessous si l’ID est valide mais que l’écriture est rejetée.
5. Renvoyez avec l’ID ALM numérique correct. Les ID de chemin d&#39;affectation non valides peuvent apparaître comme une erreur de demande générique au lieu de `Invalid User IDs.`.

### Éligibilité des utilisateurs

**Propriétaire :** administrateur pour le type d&#39;utilisateur, l&#39;état et le compte ; administrateur d&#39;intégration pour les autorisations de l&#39;appelant.

1. Confirmez la cible via `GET /users/{id}` et vérifiez que la demande utilise le compte prévu.
2. Demandez à l&#39;administrateur d&#39;inspecter **Utilisateurs > Interne**. L’affectation et la suppression nécessitent un utilisateur interne qui n’est pas supprimé ; ne remplacez pas un utilisateur externe.
3. Demandez à l&#39;administrateur d&#39;intégration de vérifier le contexte d&#39;administration de l&#39;appelant et l&#39;octroi de `admin:write` sous **Applications**. Le rôle de responsable de la cible n’est pas l’autorisation OAuth de l’appelant.
4. N&#39;attribuez pas de rôles supplémentaires comme solution spéculative. Le statut de responsable existant n’est pas requis pour une affectation éligible.
5. Vérifiez le bureau et l&#39;affectation en cours, puis réessayez uniquement avec une cible éligible et une autorisation correcte. Les auteurs n’ont aucun remplacement pour ces vérifications.

### L’affectation existe déjà

**Propriétaire :** développeur d&#39;applications pour la réconciliation ; administrateur pour la confirmation de la relation bureau-gestion prévue.

1. Lisez `GET /users/{id}/managedOffices` et localisez le bureau avec un identifiant complet.
2. Si l’affectation prévue existe, traitez-la comme l’état actuel. Ne répétez pas le POST de façon répétée pour obtenir une réponse différente.
3. Demandez à l&#39;administrateur de confirmer la cible sous **Utilisateurs > Interne** et le bureau prévu. Vérifiez `GET /users/{id}` si le résultat du rôle est important.
4. Si une autre affectation était prévue, corrigez l&#39;ID utilisateur ou l&#39;ID bureau. Ne supprimez pas une affectation valide simplement pour la recréer.
5. Conservez le résultat rapproché avec l’enregistrement des opérations de votre application, en particulier après les dépassements de délai ou les nouvelles tentatives.

### L’affectation n’existe pas

**Propriétaire :** développeur d&#39;applications pour la réconciliation ; administrateur pour la confirmation de la cible de suppression.

1. Lire `GET /users/{id}/managedOffices` avec le même contexte d&#39;utilisateur et de compte.
2. Si le bureau est absent, le retrait peut déjà être reflété. Ne répétez pas le DELETE.
3. Redécouvrez le bureau et confirmez indépendamment l’utilisateur cible. Un bureau manquant et un devoir manquant sont des conditions différentes.
4. Demandez à l&#39;administrateur d&#39;inspecter **Utilisateurs > Interne** et les responsabilités restantes du bureau/de la création de rapports si le rôle de responsable est toujours présent.
5. Réconciliez l’affectation absente ou corrigez les ID cibles. N’ajoutez pas d’affectation uniquement pour qu’une demande de suppression aboutisse.

### Trop d’identifiants

**Propriétaire :** Développeur d&#39;applications. Aucun paramètre d&#39;administrateur ou d&#39;auteur ne modifie l&#39;utilisation par lots publiée de cette demande.

1. Comptez toutes les valeurs séparées par des virgules dans `ids`. Les valeurs répétées sont prises en compte dans la limite de 10 ID.
2. Divide de la recherche par lots de 10 identifiants au maximum. Conservez uniquement les identifiants de bureau complets trouvés dans les listes des bureaux.
3. Ne définissez pas les paramètres de pagination pour ces petites recherches. Une page de 100 enregistrements n’augmente pas le plafond d’ID.
4. Si les bureaux sélectionnés ne sont pas clairs, demandez à l&#39;administrateur de confirmer les valeurs prévues sous **Utilisateurs > Champs actifs** ; ne lui demandez pas d&#39;augmenter la limite de lots.
5. Réessayez la recherche plus petite et rapprochez les ressources retournées par `(type, id)`.

### Valeurs de page

**Propriétaire :** Développeur d&#39;applications. Les erreurs de format de page et de format de page n’ont pas de champ actif ni de correctif d’interface utilisateur Auteur.

1. Envoyez des décalages d’entier non négatifs et un format de page positif. Commencez par `page[offset]=0` et `page[limit]=10`.
2. Pour ces appels de liste propre, utilisez un format de page ne dépassant pas 100. Évitez les zéros, les valeurs négatives, les décimales et les chaînes non numériques.
3. Supprimer les paramètres `include` non déclarés. Une inclusion non vide réduit la validation du format de page à 10 sans prise en charge de l’extension.
4. Ne combinez pas `ids` avec des paramètres de page. Pour les lectures par membre du bureau, le décalage d’avance est explicite et ne dépend pas du lien suivant de la première réponse.
5. Renvoyez la lecture corrigée. Si les résultats semblent toujours incomplets, demandez à l&#39;administrateur de vérifier les données du bureau ou de l&#39;utilisateur ; cette vérification ne corrige pas les valeurs de pagination non valides.

### Tri et sélection des champs

**Propriétaire :** Développeur d&#39;applications. L’implication de l’administrateur se limite à confirmer les données ou les noms de champs actifs, sans activer les valeurs de tri arbitraires.

1. Pour les deux listes Office, utilisez uniquement `id` ou `-id`. Conserver `sort=id` pendant une analyse.
2. Supprimez un paramètre de tri de `GET /managedOffices/{id}/users` ; il n&#39;y est pas publié.
3. Ne demandez pas de tri par nom ou par note de recommandation pour ces opérations. Les pages utilisateur-bureau descendantes ne constituent pas une numérisation descendante globale fiable.
4. Supprimez l’entrée de sélection de champ supplémentaire d’une demande familiale qui a échoué et répétez l’exemple propre. Si une intégration existante ajoute une sélection de champ ailleurs, vérifiez le point de terminaison et le modèle de prise en charge plutôt que de deviner les noms de champ.
5. Demandez à l&#39;administrateur de confirmer les valeurs réelles sous **Utilisateurs > Champs actifs** uniquement si les données ont besoin d&#39;être clarifiées. Les auteurs ne peuvent pas activer un tri non pris en charge ni corriger une clé de champ incorrecte.

### Échec de la configuration

**Propriétaire :** administrateur pour la configuration des champs et de la banque existante ; administrateur d&#39;intégration pour les autorisations de l&#39;appelant ; développeur d&#39;applications pour les valeurs de requête explicites.

1. Cochez `storeAttributeName` et fournissez explicitement la valeur `isMultiValued` prévue. Conservez la requête d&#39;appel uniquement sans corps.
2. Demandez à l&#39;administrateur d&#39;inspecter **Utilisateurs > Champs actifs** et de comparer le mode à valeur unique ou à valeurs multiples du champ existant. Ne tentez pas une conversion de mode par le biais de cette opération.
3. Confirmez si un autre champ de magasin est déjà configuré. Cette demande ne remplace pas un autre nom de champ configuré. La réutilisation d’un champ existant compatible est un cas différent.
4. Vérifier la capacité pour des champs à plusieurs valeurs supplémentaires et coordonner l’opération avec le propriétaire de l’importation ou du connecteur existant. Ne supprimez pas les champs ou la configuration comme action de récupération spéculative.
5. Demandez à l&#39;administrateur d&#39;intégration de confirmer le contexte d&#39;administration et `admin:write` sous **Applications** en cas de doute sur l&#39;autorisation.
6. Revérifiez la configuration actuelle avant une autre écriture. Si l’échec générique persiste avec des paramètres compatibles, contactez le support Adobe Learning Manager en indiquant la demande, le statut et les détails de la réponse biffés.

Une erreur de configuration générique n’établit pas quel paramètre a échoué. Un auteur ne peut pas remplacer la configuration, convertir un champ ou fournir des autorisations OAuth manquantes.

### Format de la demande

**Propriétaire :** Développeur d&#39;applications. L’intervention de l’administrateur d’intégration est appropriée pour les vérifications d’autorisation, et non comme correctif d’interface utilisateur pour la syntaxe.

1. Comparez la méthode et le tracé avec la matrice à six opérations. Incluez le chemin de base `/primeapi/v2` correct et l&#39;hôte régional du compte prévu.
2. Envoyez l&#39;en-tête `Accept` documenté. Pour le POST d’affectation et le DELETE, envoyez le fichier JSON `Content-Type` documenté et un corps JSON plat lisible.
3. Pour la configuration, envoyez les paramètres de requête nommés et aucun corps. Utilisez délibérément le Booléen `true` ou `false` et utilisez des ID utilisateur ALM numériques dans les chemins d&#39;affectation.
4. Supprimez les paramètres de requête non déclarés et les champs JSON non associés. Corrigez les problèmes de format avant de demander à un administrateur de modifier les paramètres du compte.
5. Si la demande de nettoyage échoue toujours, demandez à l’administrateur d’intégration de confirmer le rôle, les autorisations et le compte de l’application. Demandez à l’administrateur de confirmer les données cibles uniquement lorsque l’erreur pointe vers l’éligibilité au bureau ou à l’utilisateur. Conservez les détails biffés pour l’assistance.

### Limitation de débit et pannes transitoires

**Propriétaire :** développeur d&#39;applications pour la stimulation des demandes ; administrateur d&#39;intégration pour la coordination du trafic d&#39;applications. Il n’existe aucun paramètre Auteur ou Champs actifs permettant de réparer une demande limitée individuelle.

1. Sur HTTP 429, inspectez `Retry-After` et interrompez les demandes pour l&#39;intervalle indiqué lorsqu&#39;il est fourni. Les réponses de limite de taux peuvent différer de l&#39;exemple d&#39;erreur de ressource.
2. Inspect `x-rate-limit` et `x-burst` une fois renvoyés. Ne copiez pas un exemple de quota à partir d’une autre API et n’interprétez pas une déclaration numérique absente comme une utilisation illimitée.
3. Réduisez la simultanéité et utilisez des reprises limitées pour les échecs de lecture appropriés. Coordonnez le trafic partagé avec l’administrateur d’intégration et d’autres applications.
4. Avant de retenter une affectation ou une suppression après un échec temporaire ou un dépassement de délai, lisez la relation. La modification prévue peut déjà être présente même si la réponse originale n&#39;a pas été reçue.
5. En cas de pannes de service persistantes, arrêtez les nouvelles tentatives automatiques et contactez le support technique en précisant la méthode, le chemin d’accès, le statut et les détails de la réponse. N’envoyez pas de jetons ou de données personnelles comme matériau de dépannage.

### Résultats vides ou incomplets

**Propriétaire :** Développeur d&#39;applications pour la validation de la numérisation ; Administrateur pour la configuration Office et les données utilisateur ; propriétaire de l&#39;importation ou du connecteur pour les modifications en amont.

1. Répétez la première lecture propre avec le même compte, rôle et format de page positif. Supprimez les filtres et les paramètres non déclarés lors de l&#39;examen d&#39;une liste vide inattendue.
2. Pour obtenir une liste Office, demandez à l&#39;administrateur de vérifier **Utilisateurs > Champs actifs**, le champ de magasin configuré et les valeurs Office approuvées. Un champ peut être configuré avant que les bureaux désignés ne soient disponibles.
3. Pour obtenir une liste d&#39;utilisateurs/bureaux, confirmez l&#39;utilisateur séparément via `GET /users/{id}` et **Utilisateurs > Interne**. Une liste d’affectation vide n’est pas une preuve que l’utilisateur existe ou est éligible.
4. Pour les membres du bureau, n&#39;utilisez pas une première page manquante `links.next` comme signal d&#39;achèvement. Vérifiez la progression explicite du décalage, les états réels de l&#39;utilisateur et les métadonnées indiquant une charge partielle.
5. Coordonnez les modifications d’appartenance avec le propriétaire en amont. Enregistrez les doublons, les numérisations interrompues et les ressources non résolues au lieu de traiter les résultats partiels de manière silencieuse comme une exportation complète.
6. Après une écriture, utilisez des vérifications en lecture limitée avant de répéter l’opération. Faites remonter une incompatibilité persistante une fois que le compte, les ID, la configuration et la relation souhaitée sont confirmés.

## Création de workflows communs

### Configuration, découverte et affectation

1. L’administrateur d’intégration enregistre l’application et organise les autorisations administratives de lecture/écriture requises.
2. L&#39;administrateur sélectionne le nom et le mode de valeur du champ de magasin sous **Utilisateurs > Champs actifs** et confirme la propriété de ses valeurs et de ses associations d&#39;utilisateurs.
3. Envoyez au POST de configuration en mode requête uniquement le nom de champ prévu et la valeur explicite. Gérer la réponse 204 vide.
4. Établissez des valeurs de magasin et des associations d’utilisateurs approuvées via l’interface utilisateur prise en charge ou le workflow d’importation propriétaire. Lisez `GET /managedOffices` pour découvrir de vrais Office ID.
5. Lisez `GET /users` et `GET /users/{id}` pour sélectionner un utilisateur interne éligible. Lisez leurs bureaux gérés actuels avant d&#39;en attribuer un autre.
6. Envoyez au POST d’affectation l’ID utilisateur du chemin d’accès et l’ID de bureau du corps plat. Traitez la réponse 201 vide, puis confirmez l&#39;affectation de bureau et les rôles d&#39;utilisateur.

Ne créez pas un ID bureau en combinant un nom de champ et un nom de bureau. Les réponses de configuration et d’affectation ne fournissent pas de nouvel ID à extraire.

### Création d’un rapport sur les membres du bureau

1. Découvrez les bureaux via `GET /managedOffices` et conservez l’ID et le nom complets de chaque ressource.
2. Lire `GET /managedOffices/{id}/users` pour chaque bureau sélectionné à l&#39;aide de décalages explicites et d&#39;un format de page positif fixe.
3. Conserver les états utilisateur renvoyés réels et appliquer les règles d&#39;éligibilité de votre rapport en dehors de la demande ; cette opération n&#39;a pas de filtre d&#39;état utilisateur publié.
4. Résolvez les détails d&#39;utilisateur supplémentaires via le `GET /users/{id}` de support uniquement si nécessaire. Utilisez ses relations publiées et conservez les données personnelles aux fins de reporting approuvées.
5. Supprimez les enregistrements en double par identité de ressource, tenez compte des modifications d’appartenance et marquez les numérisations interrompues ou partielles dans le workflow de création de rapports de votre application.

Ce workflow ne remplace pas une exportation complète compte-utilisateur et ne prouve pas que chaque utilisateur répertorié est éligible pour l’affectation de responsable de bureau.

### Suppression ou transfert d’une responsabilité de gestion de bureau

1. Lisez les bureaux gérés de l’utilisateur actuel et confirmez le bureau à supprimer.
2. Si une autre personne doit en assumer la responsabilité, découvrez et confirmez séparément l’ID, le compte et l’éligibilité de cet utilisateur.
3. Demandez à l’administrateur de décider de l’ordre d’affectation prévu et d’évaluer les effets du rôle de responsable. L’ajout à un utilisateur et la suppression à un autre sont des demandes distinctes, et non un transfert atomique.
4. Effectuez chaque affectation ou suppression approuvée avec le corps plat JSON approprié. Confirmez le résultat après chaque demande avant de continuer.
5. Lisez les bureaux et les rôles restants des deux utilisateurs. Réconciliez tout délai d’expiration ou résultat partiel avant de réessayer.

L’abonnement Office et les rapports directs ne sont pas déplacés par ce workflow.

## Foire aux questions

**Un élève peut-il répertorier ses propres bureaux gérés ?**
Pas par le biais de ces six opérations. Ils nécessitent un contexte d’administration et l’autorisation OAuth administrative pertinente, même lorsque l’ID de chemin est le propre ID de l’appelant.

**Un jeton d’administration est-il interchangeable avec un jeton d’élève ?**
Non. Les portées sont des autorisations OAuth, pas des rôles de compte, et l’administrateur n’est pas un sur-ensemble universel d’élèves dans les API ALM. Utilisez le rôle effectif et les subventions publiées pour chaque opération.

**La configuration crée-t-elle chaque bureau ?**
Non. Cela configure le champ de magasin du compte. Établissez les valeurs approuvées et les associations d&#39;utilisateurs via le workflow de configuration ou d&#39;importation pris en charge, puis découvrez les bureaux résultants via `GET /managedOffices`.

**Pourquoi un corps d’affectation est-il différent d’un corps d’API utilisateur ?**
Le POST d&#39;affectation et le DELETE utilisent les éléments de niveau supérieur `id` et `type`. Ne les enchaînez pas dans `data` et ne copiez pas un corps de création/mise à jour d&#39;API utilisateur.

**Le DELETE supprime-t-il tous les bureaux gérés ?**
Non. Son corps JSON requis sélectionne une affectation de gestion de bureau. Cela ne supprime pas le bureau et ne supprime pas la configuration du compte.

**La cible a-t-elle besoin du rôle de responsable avant l’affectation ?**
Aucun rôle de responsable existant n’est requis pour une cible interne éligible non supprimée. L’affectation peut accorder le rôle ; vérifiez-le par la suite. L&#39;appelant a toujours besoin du contexte d&#39;administration et de `admin:write`.

**Une réponse 201 ou 204 est-elle suffisante pour marquer la modification comme terminée ?**
Non. Gérez normalement la réponse vide et lisez ensuite les bureaux gérés de l’utilisateur cible. Cochez les rôles d’utilisateur séparément lorsque l’effet de rôle est important.

**Puis-je utiliser un curseur enregistré comme prochain point de contrôle de synchronisation ?**
Cette famille ne publie pas la pagination du curseur. Un curseur renvoyé par une API de prise en charge est une suite pour sa séquence de requête, et non un point de contrôle de synchronisation durable ou un flux de suppression.

**Puis-je élargir la gamme d’utilisateurs ou de responsables Office avec l’option Inclure ?**
Aucun paramètre include n&#39;est publié sur ces six opérations. Utilisez la lecture distincte pour les membres Office-user et la lecture des détails de l&#39;API utilisateur pour l&#39;extension autorisée `manager` et `account`.

**Une liste de 200 pages vide prouve-t-elle que le bureau ou l&#39;utilisateur est valide ?**
Non. Vérifiez le bureau par rapport à `GET /managedOffices`, confirmez l’utilisateur avec `GET /users/{id}` et vérifiez la configuration appropriée de l’interface utilisateur d’administration. Les listes vides filtrées et les contrôles d’identité servent à des fins différentes.

**Que dois-je faire si la référence API affiche un état de réussite différent ?**
Gérer la configuration comme 204, l’affectation comme 201 et la suppression comme 204, avec les corps vides. Ne vous attendez pas à ce que l&#39;objet de réponse du bureau géré affiché pour ces écritures dans la référence. Utilisez les étapes de confirmation du point de terminaison.

## Ressources supplémentaires

- [Manuel du développeur Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/integration/developer-manual)
- [API Office gérées dans la référence américaine](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [Référence de l’API Swagger pour les États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Référence de l’API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Référence de l’API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Configurer les champs actifs](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/user-management/active-fields)
- [Ajout d’utilisateurs et gestion des rôles d’utilisateur](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/user-management/add-users-user-groups)

Utilisez la référence API pour la région de votre compte, testez les modifications avec des données de test approuvées et confirmez les bureaux et les rôles résultants avant d’appliquer le workflow aux utilisateurs de production.
