---
title: API du groupe d’utilisateurs Adobe Learning Manager - Guide du développeur
description: Organiser les audiences des élèves et gérer les workflows d’appartenance aux groupes d’utilisateurs pris en charge.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user group
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '15326'
ht-degree: 3%
---

# API du groupe d’utilisateurs Adobe Learning Manager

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
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |

Organisez les audiences des élèves et conservez les appartenances aux groupes pris en charge alignées sur vos applications à l’aide des API de groupe d’utilisateurs Adobe Learning Manager. Récupérez des groupes, créez des groupes personnalisés avec un ensemble initial d’utilisateurs, mettez à jour les détails du groupe et ajoutez ou supprimez des membres directs via des demandes synchrones ou asynchrones.

Ce guide couvre les 12 opérations sous **groupe d&#39;utilisateurs** dans la référence API. Il explique l’accès des élèves et des administrateurs séparément, les formats de demande, les limites des informations associées, la configuration du compte et le dépannage.

**Avant de commencer :** enregistrez votre application avec les autorisations OAuth requises. Utilisez un compte de test et des groupes de test pour la création, les mises à jour, les modifications d’appartenance et la suppression. Tous les exemples d’ID et d’UUID sont des valeurs fictives ; remplacez-les par les valeurs autorisées de votre compte. Les exemples illustrent les formes de demande et de réponse, et non une promesse qu’une demande aboutira avec les valeurs d’exemple.

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Configuration de l’administrateur et de l’intégration](#administrator-and-integration-setup)
4. [Authentification, zones géographiques et sécurité en écriture](#authentication-regions-and-write-safety)
5. [Demandes, pagination, tri et inclut](#requests-pagination-sorting-and-includes)
6. [Référence du champ de ressource](#resource-field-reference)
7. [Point de terminaison 1 : GET /userGroups](#endpoint-1)
8. [Point de terminaison 2 : POST /userGroups](#endpoint-2)
9. [Point de terminaison 3 : GET /userGroups/search](#endpoint-3)
10. [Point de terminaison 4 : GET /userGroups/{id}](#endpoint-4)
11. [Point de terminaison 5 : PUT /userGroups/{id}](#endpoint-5)
12. [Point de terminaison 6 : DELETE /userGroups/{id}](#endpoint-6)
13. [Point de terminaison 7 : POST /userGroups/{id}/users](#endpoint-7)
14. [Point de terminaison 8 : DELETE /userGroups/{id}/users](#endpoint-8)
15. [Point de terminaison 9 : POST /async/userGroups/{id}/users](#endpoint-9)
16. [Point de terminaison 10 : DELETE /async/userGroups/{id}/users](#endpoint-10)
17. [Point de terminaison 11 : GET /userGroups/{userGroupId}/userGroups](#endpoint-11)
18. [Point de terminaison 12 : GET /users/{userId}/userGroups](#endpoint-12)
19. [Suivi de l’achèvement asynchrone](#track-asynchronous-completion)
20. [Résolution des erreurs](#troubleshoot-errors)
21. [Notes d’utilisation importantes](#important-usage-notes)
22. [Création de workflows communs](#build-common-workflows)
23. [Préparation pour le lancement](#prepare-for-launch)
24. [FAQ](#faq)
25. [Ressources supplémentaires](#additional-resources)

## Portée et mappage des ressources

Un groupe d’utilisateurs organise les utilisateurs en un public. Un groupe peut être utilisé par d&#39;autres flux de travail ALM, tels que le partage de catalogue, les recommandations, les rapports ou les affectations d&#39;apprentissage. La création ou la participation à un groupe n’établit pas, en soi, qu’un élève peut accéder à un catalogue ou est inscrit à une formation particulière.

| Ressource ou concept | Signification | Distinction importante |
| --- | --- | --- |
| `userGroup` | Un groupe identifié par son ID de groupe spécifique au compte | Un groupe n’est pas un profil utilisateur ou une inscription |
| Groupe généré automatiquement | Groupe conservé à partir des rôles système ou des attributs utilisateur | Ces API ne permettent pas de réécrire ses règles ou de les rendre modifiables |
| Groupe personnalisé | Un groupe créé par un administrateur | Les mises à jour de métadonnées prises en charge et la suppression de groupes nécessitent un groupe personnalisé modifiable |
| Membre direct | Un utilisateur explicitement inclus dans la liste des utilisateurs directs du groupe | L’appartenance directe diffère de l’appartenance héritée via les groupes inclus |
| Groupe inclus | Groupe utilisé dans le cadre des critères d&#39;appartenance d&#39;un autre groupe | Le point de terminaison du groupe d&#39;enfants renvoie les enfants immédiats, et non une hiérarchie récursive complète |
| Utilisateur ou groupe exclu | Exception configurée dans les critères du groupe | La suppression d’un utilisateur direct via ces API ne crée pas d’exclusion |
| `userGroupSearchResult` | Un résultat de recherche de groupe léger | Lire les détails du groupe pour récupérer les attributs du groupe complet |
| Demande asynchrone | Un lot de modifications d’appartenance envoyé | Un `event_id` immédiat accuse réception de l&#39;envoi ; l&#39;achèvement est signalé séparément |

L’interface utilisateur d’administration prend en charge les jeux d’inclusion, les jeux d’exclusion et les règles de combinaison de groupes au-delà des corps d’écriture de ce guide. N’envoyez pas de critères non documentés, d’ID de groupe à la place des ID utilisateur ou d’adresses e-mail dans un champ d’identifiant utilisateur.

**L&#39;API associée en dehors de cette balise :** `GET /userGroups/{userGroupId}/users` appartient à la famille d&#39;API **utilisateur**. Il s’agit d’un abonnement administrateur lu et utile pour confirmer l’abonnement effectif. Il ne s’agit pas d’une opération supplémentaire dans ce guide de 12 opérations. Ses autorisations et sa pagination doivent être vérifiées dans la référence API utilisateur.

## Référence rapide et matrice des rôles

Les chemins ci-dessous sont relatifs à l’hôte régional du compte, suivis de `/primeapi/v2`. Les noms de paramètres et de clés JSON respectent la casse. Non pris en charge signifie que l’opération n’est pas publiée pour ce rôle ; la substitution de l’ID propre à l’élève ne rend pas une opération d’administrateur disponible.

| # | Opération | Contexte de l’élève | Contexte d’administration | Succès |
| --- | --- | --- | --- | --- |
| 1 | `GET /userGroups` | Non pris en charge | `admin:read` | 200, liste des groupes |
| 2 | `POST /userGroups` | Non pris en charge | `admin:write` | 201, groupe créé |
| 3 | `GET /userGroups/search` | Non pris en charge | `admin:read` | 200, liste des résultats de recherche |
| 4 | `GET /userGroups/{id}` | Non pris en charge | `admin:read` | 200, groupe |
| 5 | `PUT /userGroups/{id}` | Non pris en charge | `admin:write` | 200, groupe mis à jour |
| 6 | `DELETE /userGroups/{id}` | Non pris en charge | `admin:write` | 204, pas d&#39;organisme de réponse |
| 7 | `POST /userGroups/{id}/users` | Non pris en charge | `admin:write` | 204, pas d&#39;organisme de réponse |
| 8 | `DELETE /userGroups/{id}/users` | Non pris en charge | `admin:write` | 204, pas d&#39;organisme de réponse |
| 9 | `POST /async/userGroups/{id}/users` | Non pris en charge | `admin:write` | 200, identifiant de la soumission |
| 10 | `DELETE /async/userGroups/{id}/users` | Non pris en charge | `admin:write` | 200, identifiant de la soumission |
| 11 | `GET /userGroups/{userGroupId}/userGroups` | Non pris en charge | `admin:read` | 200, groupes d&#39;enfants immédiats |
| 12 | `GET /users/{userId}/userGroups` | `learner:read`, autonome uniquement | `admin:read`, cible étendue au compte | 200, liste des groupes |

### Taux et autorisations

| Fonctionnement et rôle | Taux spécifique à l&#39;opération publiée |
| --- | --- |
| Ajout asynchrone, administrateur | 500 demandes par heure |
| Suppression asynchrone, administrateur | 500 demandes par heure |
| Groupes de l’utilisateur, élève | 15 demandes par minute |
| Toutes les autres combinaisons opération/rôle dans ce guide | Non publié ; cela ne signifie pas une utilisation illimitée |

Les portées OAuth sont des attributions d’applications, pas des rôles de compte. Un administrateur d’intégration enregistre l’application et sélectionne ses portées. Les vérifications spécifiques à l’utilisateur, au compte, au rôle et à l’opération effectifs du jeton s’appliquent toujours. L’accès administrateur n’est pas un sur-ensemble universel du comportement de l’élève. En particulier, `filter.announcedGroupsOnly` est publié uniquement pour la lecture de l&#39;abonnement de l&#39;élève.

## Configuration de l’administrateur et de l’intégration

### Préparer des groupes et des utilisateurs

1. En tant qu&#39;**administrateur**, sélectionnez **Utilisateurs > Groupes d&#39;utilisateurs**. Identifiez le groupe prévu et s’il est généré automatiquement ou personnalisé.
2. Pour un nouveau groupe dans l&#39;interface utilisateur, sélectionnez **Ajouter**, saisissez le nom et la description, puis configurez les critères **Inclure des élèves** et **Exclure des élèves**. Utilisez l’interface utilisateur lorsque vous avez besoin de règles d’inclusion, d’exclusion ou AND/OR basées sur des groupes et non représentées par ces organismes d’écriture publics.
3. Confirmez les utilisateurs cibles dans **Utilisateurs** et le remplissage interne ou externe approprié. Les demandes d’API utilisent des ID utilisateur numériques représentés sous forme de chaînes, pas des adresses e-mail ou des UUID définis par le client.
4. Pour la création d’API, choisissez 1 à 100 utilisateurs ACTIFS distincts dans le même compte. Les groupes existants peuvent avoir plus de membres ; 100 est la limite d’utilisateur initiale pour cette demande de création, et non une taille de groupe maximale.
5. Avant de modifier un groupe existant, vérifiez son état actuel, son caractère modifiable, ses inclusions directes et son appartenance héritée. Il n&#39;est pas nécessaire d&#39;inclure directement un utilisateur figurant dans la liste des membres en vigueur.
6. Si un répertoire, une intégration de RH, une importation CSV ou tout autre processus administrateur contrôle les attributs utilisateur, coordonnez les modifications avec ce propriétaire. Les modifications apportées aux attributs peuvent affecter les groupes générés automatiquement et les groupes qui en dépendent.

Lisez [Groupes d&#39;utilisateurs dans Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/user-group) pour connaître les workflows d&#39;inclusion et d&#39;exclusion pris en charge par l&#39;interface utilisateur.

### Enregistrement de l’application

1. En tant qu&#39;**administrateur d&#39;intégration**, ouvrez **Applications > S&#39;inscrire**.
2. Enregistrez l’application avec les domaines de redirection et les autorisations nécessaires pour les opérations planifiées. Sélectionnez l’accès administrateur en lecture/écriture uniquement pour les workflows d’administration approuvés.
3. Enregistrez l’application et terminez le flux d’autorisation OAuth pour le compte et le rôle effectifs prévus.
4. Conservez les jetons d’administration sur un serveur principal approuvé. N’exposez pas un service de transfert qui permet à un appelant non approuvé de soumettre des ID de groupe ou d’utilisateur arbitraires sous votre jeton d’administrateur.

Un auteur n’obtient pas l’autorisation de modifier un groupe en possédant une formation qui utilise le groupe. Impliquez un auteur uniquement pour vérifier la publication de la formation, le contenu du catalogue ou d’autres conditions préalables du contenu pour le workflow d’apprentissage en aval.

### Dépendances de configuration

| Vérification du propriétaire et de l’interface utilisateur | Pourquoi c’est important | Ce que ces API ne remplacent pas |
| --- | --- | --- |
| Administrateur : Utilisateurs > Groupes d’utilisateurs | État du groupe, statut personnalisé par rapport à généré automatiquement, utilisateurs directs, règles d’inclusion et d’exclusion | L’éditeur de règles de groupe complet |
| Administrateur : utilisateurs | Compte, identité de l’utilisateur et état ACTIF corrects pour les utilisateurs de la création initiale | Inscription des utilisateurs, activation ou gestion des identités |
| Administrateur : catalogues > catalogue sélectionné > Partager en interne | Public avec lequel un catalogue est partagé | Création, activation ou publication de contenu d’un catalogue |
| Administrateur : Annonces > Recommandation | Recommandations publiées ou planifiées ciblant le groupe | Publication de tous les types d’annonces |
| Administrateur d’intégration : applications | Portée de l’application OAuth et autorisation de compte | Octroi de rôles de compte simplement en modifiant une demande |
| Administrateur d’intégration : Webhooks | URL cible, authentification, événements de déclenchement, activation et tests pour les résultats asynchrones | Traitement de la soumission comme un abonnement terminé |
| Auteur ou administrateur propriétaire du contenu : détails de la formation | Prérequis de contenu et d’instance pour une affectation ou une recommandation ultérieure | Autorisations du groupe d’utilisateurs ou gestion directe des abonnements |

### Préparer la gestion de l&#39;achèvement asynchrone

En tant qu&#39;**administrateur d&#39;intégration**, sélectionnez **Webhooks > Ajouter un webhook**. Configurez l&#39;URL cible, la méthode d&#39;authentification prise en charge, les événements de déclenchement pertinents et l&#39;**état d&#39;activation**. Utilisez **Tester les webhooks** pour tester la connectivité du processus d’écoute, puis effectuez une demande d’abonnement à un compte de test réel et vérifiez son rappel.

Les événements d’achèvement sont les suivants :

- `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`
- `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`

Un test de connectivité de webhook réussi ne prouve pas qu’un lot d’abonnements particulier est terminé. Voir [Suivi de l&#39;achèvement asynchrone](#track-asynchronous-completion).

## Authentification, zones géographiques et sécurité en écriture

### Test dans la référence API Swagger

Utilisez la région affectée à votre compte pour les demandes d’autorisation et d’API. Les liens ci-dessous fournissent des points d’entrée régionaux ; ne supposez pas que la sélection d’une autre région déplace votre compte ou que chaque région a un comportement identique.

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Ouvrez la référence de la région Compte. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** pour l&#39;opération que vous avez l&#39;intention d&#39;utiliser.
2. Sélectionnez **Autoriser** et autorisez le compte correspondant. Le sélecteur de rôle modifie la référence affichée ; il ne modifie pas les autorisations d’un jeton existant.
3. Développez **groupe d&#39;utilisateurs**, ouvrez l&#39;opération et entrez les valeurs requises. Pour une demande portant le corps, utilisez son exemple JSON autonome après avoir remplacé les pseudo-ID et le texte.
4. Sélectionnez **Tester !**. Il envoie une demande réelle et peut modifier ou supprimer un groupe ou modifier son appartenance.
5. Inspect **URL de demande**, valeur **Curl** générée, état HTTP et réponse. Confirmez l’hôte régional et la méthode/le chemin exact. Ne partagez jamais la valeur ou la réponse Curl générée sans supprimer les jetons, les informations personnelles et les données de groupe sensibles.

Utiliser un compte de test pour les modifications. Les exemples de demande US présentés dans ce guide illustrent le chemin et la forme ; remplacez l’hôte lorsque votre compte utilise une autre zone géographique et vérifiez les références de cette zone géographique avant de l’utiliser.

### En-têtes

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour les demandes avec un corps JSON, envoyez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

La référence API publie ce type de média pour les opérations de ce guide. Utilisez les en-têtes et la forme du corps de l’opération plutôt que de supposer qu’un exemple JSON général d’une autre famille d’API s’applique.

### Confidentialité et modifications sécurisées

Les noms de groupe et les membres peuvent révéler la structure organisationnelle ou des informations personnelles. Limitez les exportations et les journaux à des fins approuvées. N’exposez pas aux jetons d’administration, aux profils de membres complets, aux informations d’identification du webhook ou aux détails de la demande de diagnostic.

Avant une opération d’écriture, enregistrez le groupe, les utilisateurs et l’action prévus dans votre application. Après un délai d’expiration ambigu, vérifiez le résultat de l’envoi ou de l’abonnement avant de réessayer. Un ID de corrélation n&#39;est pas une promesse de prévention des demandes en double. Évitez d’apporter des modifications simultanées au même groupe lorsque vous avez besoin de résultats prévisibles et de relire l’état final.

La suppression d’un groupe est différente de la suppression d’utilisateurs. La modification de l’appartenance au groupe est différente de l’inscription ou de la désinscription. Vérifiez les dépendances de catalogue, de recommandation, d’affectation et de rapport en aval avant de modifier un public de production.

## Demandes, pagination, tri et inclut

### Formats de corps

| Opération | Format de la demande | Règle de clé |
| --- | --- | --- |
| Créer un groupe | JSON plat : `name`, `description` facultatif, tableau `data` requis | Chaque identifiant est `{"type":"user","id":"48213"}` ; aucun wrapper `attributes` |
| Mettre à jour le groupe | JSON plat : `name` et/ou `description` | N&#39;incluez pas `data`, même sous forme de tableau vide |
| Ajouter/supprimer des membres directs | Objet JSON avec un tableau `data` | Cela inclut les demandes d’adhésion à un DELETE |
| Ajouter/supprimer des membres asynchrones | Objet JSON avec `data` obligatoire et `metadata` facultatif | L&#39;envoi renvoie `event_id` ; l&#39;état final est séparé |
| GET et groupe de DELETE | Aucun corps | Utilisation du chemin d’accès publié et des paramètres de requête |

Il n&#39;y a pas d&#39;opérations d&#39;écriture de requête uniquement ni d&#39;opérations de PATCH dans cette balise. Les opérations des PUT et des DELETE membres méritent les mêmes étapes de préparation et de confirmation du corps que celles des POST.

**Remarque de référence de l&#39;API :** le modèle de corps généré peut afficher des champs de style de ressource `id/type/attributes` même si son exemple utilise un corps plat. Utilisez les organes spécifiques aux opérations de ce guide. Une réponse `userGroup` n&#39;est pas une payload de création ou de mise à jour.

### Pagination et tri

| Liste | Pagination | Par défaut | Tri des valeurs |
| --- | --- | --- | --- |
| Groupes de comptes | Décalage | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Recherche de groupe | Curseur | Aucun curseur initial ; `page[limit]=10` | `name`, `-name` |
| Groupes enfants immédiats | Décalage | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| Groupes d’utilisateurs, deux rôles pris en charge | Décalage | `page[offset]=0`, `page[limit]=10` | `name`, `-name` |

Le tri par défaut est `name`. Ordre décroissant des demandes de signe moins. Ne remplacez pas les tris d’ID API utilisateur par des tris de score de recommandation non pris en charge.

Commencez par un appel propre et une taille de page de 10. Suivez `links.next` une fois renvoyé, en conservant le compte, l’utilisateur, le rôle, le tri et les filtres. Les listes décalées peuvent renvoyer une dernière page complète suivie d’une page vide. Vérifiez les métadonnées de réponse et protégez-vous contre les liens répétés. Les modifications apportées au cours d&#39;une analyse peuvent déplacer les résultats ; effectuez un rapprochement par type de ressource et par ID au lieu de supposer un instantané stable.

Pour la recherche, passez le curseur renvoyé dans la même séquence de requête. **Un curseur n&#39;est pas un point de contrôle de synchronisation durable, un flux de suppression ou un flux de modification unique.** Démarrez une nouvelle séquence pour une numérisation ultérieure. Ne construisez pas et ne décodez pas un curseur de recherche.

Le chemin d&#39;accès `filter.announcedGroupsOnly=true` de l&#39;élève ignore `page[offset]` et `page[limit]` : il renvoie chaque groupe qualifié dans une réponse et les valeurs de pagination apparaissent uniquement dans les liens de réponse. N’utilisez pas cette réponse filtrée comme exportation paginable à l’échelle du compte.

### Limites et valeurs autorisées

| Élément | Limite ou comportement | Recommandations relatives à l’intégration |
| --- | --- | --- |
| Format de page par défaut | 10 | Les exemples conservent cette taille de départ portable |
| Format de page sans `include` | Jusqu’à 100 pour ces opérations de liste | Les descriptions de référence peuvent toujours indiquer 10 ; gérer une demande plus importante rejetée et réduire à 10 |
| Valeur de requête `include` non vide | Limite de page générique de 10 ; aucune extension prise en charge dans cette famille | Omettre entièrement `include` |
| `ids` dans la liste des groupes de comptes | Au maximum 10 identifiants séparés par des virgules | La pagination est ignorée ; ne combinez pas les identifiants avec des filtres pour un comportement nomade |
| Utilisateurs initiaux lors de la création | 1 à 100 utilisateurs ACTIFS distincts du même compte | Nombre maximal de membres pouvant être inclus dans un groupe |
| Lot utilisateur asynchrone | Jusqu’à 20 identifiants par défaut | Conserver les lots dans la taille documentée de 20 utilisateurs |
| Métadonnées asynchrones | Jusqu’à 50 entrées et 1 000 caractères clé/valeur combinés par défaut | Utiliser des clés de chaîne et des valeurs de chaîne non nulles, avec suffisamment de place pour les données de corrélation |
| Groupes personnalisés actifs dans un compte | La création vérifie une limite de 15 000 | Demandez à l’administrateur de vérifier les groupes personnalisés inutilisés avant d’en demander un autre |
| `filter.readOnly` | `true` ou `false` | Publié sur les listes de comptes et de groupes enfants |
| `filter.states` | `Active` ou `Deleted` | Une valeur de filtre d’état publiée ; sensible à la casse |
| `filter.announcedGroupsOnly` | Booléen, `false` par défaut | Publié uniquement sur les demandes de groupes d’utilisateurs de l’élève |

Les valeurs de décalage et de limite ne doivent pas être négatives ; utilisez une limite positive dans les demandes normales. Aucun décalage maximal à l’échelle de la famille n’est publié ici. Ne copiez pas le plafond de décalage de l’API utilisateur et ne traitez pas l’absence de plafond publié comme une capacité d’exportation illimitée. Une grande page non incluse ne lève pas de limite de lot d&#39;ID explicite ou de corps d&#39;écriture.

Les ID numériques manquants peuvent être omis dans les résultats de la liste. Les identifiants incorrects, les requêtes non valides, les échecs d’autorisation et les enregistrements indisponibles ne sont pas interchangeables. Une réponse 200 vide ne prouve pas qu’un catalogue, un utilisateur ou chaque ID de groupe demandé fourni était valide.

### Inclure le support par opération et rôle

Aucune opération de cette balise ne publie `include`. Les deux modèles de réponse n’ont pas de relations extensibles. Le tableau distingue une opération non prise en charge d&#39;une opération prise en charge sans prise en charge de l&#39;inclusion.

| Opération | Prise en charge de l’inclusion des élèves | Prise en charge de l’inclusion par l’administrateur |
| --- | --- | --- |
| `GET /userGroups` | Opération non prise en charge | Non prise en charge |
| `POST /userGroups` | Opération non prise en charge | Non prise en charge |
| `GET /userGroups/search` | Opération non prise en charge | Non prise en charge |
| `GET /userGroups/{id}` | Opération non prise en charge | Non prise en charge |
| `PUT /userGroups/{id}` | Opération non prise en charge | Non prise en charge |
| `DELETE /userGroups/{id}` | Opération non prise en charge | Non prise en charge |
| `POST /userGroups/{id}/users` | Opération non prise en charge | Non prise en charge |
| `DELETE /userGroups/{id}/users` | Opération non prise en charge | Non prise en charge |
| `POST /async/userGroups/{id}/users` | Opération non prise en charge | Non prise en charge |
| `DELETE /async/userGroups/{id}/users` | Opération non prise en charge | Non prise en charge |
| `GET /userGroups/{userGroupId}/userGroups` | Opération non prise en charge | Non prise en charge |
| `GET /users/{userId}/userGroups` | Non pris en charge, autonome uniquement | Non prise en charge |

Une valeur `include` inconnue peut être inefficace au lieu d&#39;être systématiquement rejetée. Ne vous y fiez pas, attendez-vous à un tableau `included` ou essayez de récupérer les membres du groupe à l&#39;aide d&#39;un chemin d&#39;inclusion inventé. La limite d’inclusion générale de l’API ne profondeur aucun chemin valide pour ces ressources.

### Lire les touches de réponse exactes

| Informations | Groupe unique | Liste de groupes ou liste de recherche |
| --- | --- | --- |
| Ressource principale | Objet `data` | Chaque entrée du tableau `data` |
| Identité de la ressource | `data.type` et `data.id` | `data[index].type` et `data[index].id` |
| Valeurs ordinaires | `data.attributes` | `data[index].attributes` |
| Suite | Pas une demande détaillée de pagination | `links.next` lorsqu&#39;il est présent |
| Liaison de ressources associées | Aucune relation publiée sur ces modèles | Aucune relation publiée sur ces modèles |
| Objets associés développés | Extension `included` non prise en charge | Extension `included` non prise en charge |

`userCount` est un attribut et non une liste d&#39;utilisateurs. Le tableau `data` d&#39;un corps créé est une entrée, et non une relation de réponse. L&#39;asynchronisation `metadata` appartient au lot envoyé, et non à la ressource de groupe.

Faire correspondre les ressources par **(type, id)** lors de la gestion d&#39;un magasin de ressources. Un résultat de recherche et un groupe complet peuvent avoir le même ID mais avoir des types différents : `userGroupSearchResult` contre `userGroup`. Ne remplacez pas le groupe complet par le plus petit enregistrement de recherche simplement parce que les ID correspondent.

### Commencez par nettoyer, puis récupérez délibérément d&#39;autres informations

1. Récupérez l&#39;opération de liste ou de détail prise en charge sans `include`. Confirmez l&#39;appelant et lisez les éléments principaux `type`, `id` et `attributes`.
2. Pour une recherche réussie, utilisez l’ID de groupe renvoyé dans l’opération détaillée de groupe de l’administrateur. Il s’agit d’une demande autorisée distincte, et non d’une extension include.
3. Pour les enfants immédiats, utilisez le point de terminaison du groupe enfant. Ne pensez pas qu’il renvoie tous les descendants ou crée une relation de groupe au format JSON.
4. Pour les membres effectifs, utilisez l&#39;API utilisateur administrateur `GET /userGroups/{userGroupId}/users` documentée séparément. Un élève ne peut pas utiliser une inclusion pour acquérir cet accès réservé à l’administrateur.
5. En l’absence d’attribut, ne créez pas de valeur par défaut et ne concluez pas que l’objet sous-jacent n’existe pas. Gérer les valeurs facultatives et non disponibles et lire la ressource autorisée appropriée.

Il n&#39;y a pas de tracés d&#39;inclusion imbriqués ou de modèles de relations polymorphes dans cette famille. La progression correcte est une réponse propre suivie de la demande prise en charge appropriée, et non une inclusion plus profonde et séparée par des points.

Nettoyer l&#39;appel administrateur :

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse abrégée illustrative :

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

Lire le nom du groupe de `data.attributes.name`. Rien dans cette réponse n&#39;est un lien `relationships.users` à développer. Une clé `relationships` absente ne signifie pas que le groupe n&#39;a aucun membre ou aucune dépendance configurée.

## Référence du champ de ressource

### Groupe d’utilisateurs

| Emplacement JSON | Type | Signification et mise en garde |
| --- | --- | --- |
| `id` | String | ID de groupe renvoyé ; ne le remplacez pas par un nom, une adresse e-mail ou un UUID |
| `type` | String | `userGroup` |
| `attributes.name` | String | Nom du groupe |
| `attributes.description` | String | Description du groupe ; peut être absent ; le secours de création stocké peut utiliser le nom |
| `attributes.dateCreated` | String | Horodatage de création au format ISO 8601 lorsqu’il est renvoyé |
| `attributes.readOnly` | Booléen | Indique si le groupe est en lecture seule ; `false` seul ne permet pas d&#39;établir que chaque écriture est autorisée |
| `attributes.state` | String | Valeurs publiées `Active` et `Deleted` |
| `attributes.userCount` | Entier | Nombre de membres du groupe lorsqu’il est fourni, et non la liste d’utilisateurs directs, un signal d’achèvement ou un total de pagination |

Les deux références de rôle prises en charge publient les mêmes champs de groupe, mais l’accès de l’appelant, la sélection et la disponibilité des valeurs restent importants. Ne supposez pas que chaque réponse en écriture inclut l&#39;état, la date de création et le nombre d&#39;utilisateurs. Les étiquettes de référence d&#39;API `userCount` sont appliquées. Les clients doivent toujours gérer son absence et ne doivent pas l&#39;utiliser pour prouver qu&#39;une demande asynchrone est terminée.

Seuls les champs de création/mise à jour et les opérations d’appartenance documentés sont accessibles en écriture. Les champs de réponse tels que `state`, `readOnly`, `dateCreated` et `userCount` ne sont pas une interface de mise à jour générale. La suppression utilise sa propre opération.

### Résultat de la recherche de groupe d’utilisateurs

| Emplacement JSON | Type | Signification et mise en garde |
| --- | --- | --- |
| `id` | String | ID de groupe renvoyé par la recherche ; à utiliser pour une demande détaillée autorisée |
| `type` | String | `userGroupSearchResult` et non `userGroup` |
| `attributes.name` | String | Nom du résultat de la recherche |
| `attributes.type` | String | Répertorié dans la référence, mais jamais renseigné dans un résultat de recherche. Ne pas l’exiger ni en déduire des autorisations |

La recherche ne renvoie pas la description, l&#39;état, le caractère modifiable, le nombre de membres ou les relations du groupe complet en tant qu&#39;enregistrement garanti. Lisez les détails du groupe avant de proposer une écriture.

### Identifiants asynchrones

La réponse asynchrone immédiate est un objet plat avec `event_id`. Il n&#39;a pas d&#39;enveloppe de groupe `data`. Le webhook utilise `events[index].eventId` pour la corrélation des événements et `events[index].data.status` pour le résultat signalé. Voir [Suivi de l&#39;achèvement asynchrone](#track-asynchronous-completion) pour l&#39;exemple de navigation complet.

## Point de terminaison 1

**GET /userGroups**

`GET /userGroups` récupère les groupes pour le compte. Utilisez-le pour sélectionner un public, inspecter l’état et le caractère modifiable ou récupérer un petit ensemble d’ID de groupe connus. Il ne s’agit pas d’un point d’entrée de découverte de l’élève.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:read` | Non publié | Lecture de groupe étendue au compte |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Signification et valeurs autorisées |
| --- | --- | --- | --- |
| `page[offset]` | Requête/entier | Facultatif / 0 | Décalage de départ ; non négatif |
| `page[limit]` | Requête/entier | Facultatif / 10 | Format de page ; utiliser initialement 10 ; voir la note de limite de non-inclusion |
| `ids` | Requête/ID séparés par des virgules | Facultatif | Au maximum 10 ID de groupe ; la pagination ordinaire n’est pas respectée lorsqu’elle est fournie |
| `sort` | Requête/chaîne | Facultatif / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Requête/chaîne | Facultatif | `true` pour les groupes en lecture seule ; `false` pour les groupes modifiables |
| `filter.states` | Requête/chaîne | Facultatif | `Active` ou `Deleted` |
| `catalogId` | Requête/chaîne | Facultatif | Limiter la sélection aux groupes associés au catalogue |
| Corps de la demande | Aucune | Non applicable | Ne pas envoyer de fichier JSON pour ce GET |

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse illustrative raccourcie 200 :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/userGroups?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "description": "Learners included in the safety onboarding cohort",
        "dateCreated": "2026-01-15T09:00:00.000Z",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Appel filtré pour les groupes modifiables actifs :

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?filter.readOnly=false&filter.states=Active&sort=name&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Appel avec ID connu, séparé du filtrage et de la pagination :

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?ids=73120,73121
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Pagination, tri et inclusions

Utilisez la pagination décalée pour une liste ordinaire et suivez `links.next` le cas échéant. Le tri par défaut est par nom croissant ; les tris par date de création sont également pris en charge. Les demandes avec `ids` ignorent la pagination ordinaire. Aucune extension `include` prise en charge.

**Remarque sur la combinaison de paramètres :** les filtres peuvent être ignorés lorsque `ids` est fourni. Ne dépendez pas de `ids` combiné à `catalogId`, `filter.readOnly` ou `filter.states` pour appliquer votre sélection. Utilisez une recherche portant uniquement sur les ID et inspectez les attributs renvoyés, ou effectuez une demande filtrée distincte. Les filtres ne sont pas une limite d’autorisation.

### Erreurs, mises en garde et confirmation

- Trop d’ID, un format de page non valide, des valeurs de pagination négatives et des valeurs de tri/filtrage non prises en charge sont des erreurs de requête. Voir [Erreurs de requête et de pagination](#query-and-pagination-errors).
- Un ID numérique valide sans groupe de comptes correspondant peut être omis d’un résultat ID. Comparez les identifiants demandés aux identifiants renvoyés ; ne considérez pas une liste partielle comme une preuve que tous les éléments ont été trouvés.
- Une liste vide filtrée par catalogue n’est pas la preuve que l’ID de catalogue était valide. Confirmez le catalogue séparément.
- Sans `filter.states`, la liste inclut des groupes à l&#39;état Supprimé. Spécifiez `filter.states=Active` lorsque votre workflow nécessite des groupes actifs.
- Un nombre de groupes n’est pas une liste de membres directs. Utilisez l’API utilisateur associée lorsque vous avez besoin de membres effectifs.

1. **Développeur :** confirmez les paramètres, valeurs, taille de page et rôle exacts ; réessayez uniquement après avoir corrigé une demande non valide.
2. **Administrateur :** cochez **Utilisateurs > Groupes d&#39;utilisateurs** et vérifiez la configuration **Partager en interne** du catalogue sélectionné si `catalogId` est utilisé.
3. **Administrateur d&#39;intégration :** vérifiez les autorisations de l&#39;application lorsque la demande n&#39;est pas autorisée. Un auteur ne peut pas accorder d’accès en lecture de groupe.

## Point de terminaison 2

**POST /userGroups**

`POST /userGroups` crée un groupe personnalisé modifiable avec une liste initiale d&#39;utilisateurs directs. Il ne crée pas de groupe généré automatiquement et n’accepte pas les critères de règle complets de l’interface utilisateur.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | Non publié | Création d’un groupe personnalisé de comptes |

### Paramètres et champs de corps

| Paramètre ou champ | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| Corps de la demande | Objet JSON | Obligatoire | Objet plat ; pas d&#39;enveloppe `attributes` |
| `name` | Corps/chaîne | Obligatoire | Nom de groupe non vide |
| `description` | Corps/chaîne | Facultatif | Description ; la description stockée omise/vide peut revenir au nom |
| `data` | Corps/tableau | Obligatoire | 1 à 100 identifiants utilisateurs distincts |
| `data[index].type` | Corps/chaîne | Obligatoire | Exactement `user` |
| `data[index].id` | Corps/chaîne | Obligatoire | ID numérique d’un utilisateur ACTIF dans le même compte |
| Paramètres de chemin d’accès ou de requête | Aucune publiée | Non applicable | N’ajoutez pas d’ID de groupe, d’état ou de définition de règle |

### Conditions préalables et valeurs à remplacer

1. **Administrateur d&#39;intégration :** vérifiez que l&#39;application dispose d&#39;une autorisation d&#39;écriture administrateur et d&#39;un jeton autorisé pour le compte prévu.
2. **Administrateur :** confirmez que les utilisateurs sont ACTIFS dans le même compte. Choisissez des ID distincts et confirmez que le compte a de la place pour un autre groupe personnalisé actif.
3. Remplacez `48213` et `48214` par ces ID utilisateur. Remplacez le nom et la description de l’exemple par les détails du groupe prévu.
4. Vérifiez le public avant d’envoyer la demande. Cette opération crée un nouveau groupe ; un nom n’est pas une clé de requête en double vérifiée.

Méthode et chemin d’accès :

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON autonome :

```json
{
  "name": "Safety cohort",
  "description": "Learners included in the safety onboarding cohort",
  "data": [
    {
      "type": "user",
      "id": "48213"
    },
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

### Réponse et confirmation

La tâche **201 créée** a réussi, avec une ressource `userGroup`. L’ID de groupe créé est renvoyé par ALM. Ne le choisissez pas et ne réutilisez pas l’ID de groupe d’exemple ci-dessous.

Réponse abrégée illustrative :

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "readOnly": false
    }
  }
}
```

1. Enregistrez le `data.id` renvoyé et confirmez `data.type=userGroup`.
2. Lisez `GET /userGroups/{id}` à l&#39;aide de cet ID renvoyé et d&#39;un jeton de lecture administrateur autorisé. Confirmez le nom, la description, l’état et le caractère modifiable stockés.
3. Confirmez les membres effectifs via l&#39;API utilisateur associée ou via **Administrateur > Utilisateurs > Groupes d&#39;utilisateurs** et le **Non du groupe. de l&#39;entrée People**. Si une vue d’abonnement distincte n’a pas été mise à jour, revérifiez-la avant d’envoyer des demandes de création en double.

La limite initiale d’utilisateurs n’est pas une limite permanente de taille de groupe. Le groupe est créé comme modifiable et personnalisé ; `state`, `readOnly`, `dateCreated`, `userCount`, les critères de groupe et les groupes enfants ne sont pas des champs de création contrôlés par l&#39;appelant. Une réponse en écriture ne doit pas nécessairement contenir tous les champs renvoyés par une lecture détaillée ultérieure.

### Pagination, tri et inclusions

Non applicable à la création. Il n&#39;y a pas de paramètre `include` ou de variante de requête uniquement pour cette demande.

### Erreurs et mises en garde

La présence du nom et la liste initiale sont vérifiées avant l’éligibilité de l’utilisateur à l’adhésion. Les identifiants doivent contenir un type et un ID, utiliser `type=user`, rester dans les 100 entrées, utiliser des ID de chaîne numériques et résoudre le nombre demandé d&#39;utilisateurs du même compte ACTIVE. Les ID en double peuvent donc échouer à la vérification du nombre d’utilisateurs.

Voir [Erreurs de création](#creation-errors) et [Erreurs de corps et d&#39;identifiant](#body-and-identifier-errors). Les longueurs maximales de nom/description et une règle de nom dupliqué ne sont pas spécifiées ici. Ne créez pas de garantie d’unicité ou de déduplication autour d’elles.

**Remarque de référence de l&#39;API :** la référence peut répertorier HTTP 200 et omettre la restriction d&#39;utilisateur initial requise. Préparez-vous à la réponse 201 et utilisez le corps plat ci-dessus, y compris les utilisateurs requis.

## Point de terminaison 3

**GET /userGroups/search**

`GET /userGroups/search` récupère les résultats de recherche de noms de groupe légers. Utilisez-le pour un flux de sélection d&#39;administrateur, puis lisez les détails du groupe sélectionné avant de prendre des mesures.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:read` | Non publié | Recherche de groupe de comptes |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Signification et valeurs autorisées |
| --- | --- | --- | --- |
| `page[cursor]` | Requête/chaîne | Facultatif | Curseur de continuation renvoyé ; omettre sur la première demande |
| `page[limit]` | Requête/entier | Facultatif / 10 | Format de page ; utiliser 10 au départ |
| `nameStartsWith` | Requête/chaîne | Facultatif | Texte à rechercher dans les noms de groupe |
| `sort` | Requête/chaîne | Facultatif / `name` | `name` ou `-name` |
| Corps de la demande | Aucune | Non applicable | Aucun corps JSON |

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/search?nameStartsWith=Safety&page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse illustrative raccourcie 200 :

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroupSearchResult",
      "attributes": {
        "name": "Safety cohort"
      }
    }
  ]
}
```

Une demande détaillée ultérieure utilise l’ID de groupe renvoyé :

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Pagination, tri et inclusions

La recherche utilise la **pagination du curseur**, et non `page[offset]`. Suivez `links.next` lorsqu&#39;il est présent ou copiez son curseur renvoyé exactement dans la même demande de recherche. Ne modifiez pas la requête, le rôle, le compte, la taille de la page ni le tri pendant la poursuite. Aucune extension include n&#39;est prise en charge.

Le paramètre est nommé `nameStartsWith`, tandis que la référence décrit le confinement du nom. Le préfixe, la casse, la création de jetons et la correspondance de sous-chaînes exacts ne doivent pas être supposés. Inspect a renvoyé des noms et testé les termes de recherche dont votre application a besoin dans le compte cible. Cette recherche ne permet pas de vérifier l’unicité des noms exacts.

### Erreurs, mises en garde et confirmation

- Gérez les limites et les valeurs de tri non valides comme décrit dans [Erreurs de requête et de pagination](#query-and-pagination-errors).
- Conservez le curseur renvoyé intact. Aucun texte d’erreur de curseur incorrect/expiré exact n’est spécifié ici ; relancez la recherche si la poursuite n’est plus utilisable.
- Ne pas exiger `attributes.type` ou des métadonnées de groupe complètes sur un résultat de recherche. Lire plutôt le groupe sélectionné.
- Un résultat de recherche ne prouve pas que le groupe est actif, modifiable, renseigné ou autorisé pour l’écriture proposée.
- Les résultats de recherche et de groupe-détail ne doivent pas être traités comme un instantané atomique.

1. **Développeur :** vérifiez la requête et renvoyez les noms, conservez le curseur correct et lisez l&#39;ID de groupe sélectionné séparément.
2. **Administrateur :** confirmez le groupe dans **Utilisateurs > Groupes d&#39;utilisateurs** si un résultat est absent, obsolète, supprimé ou inadapté au workflow prévu.
3. **Administrateur d&#39;intégration :** vérifiez que l&#39;administrateur de l&#39;application lit l&#39;autorisation pour les demandes non autorisées. Ne modifiez pas les règles de groupe pour réparer un curseur mal formé.

## Point de terminaison 4

**GET /userGroups/{id}**

`GET /userGroups/{id}` récupère un groupe dans le contexte du compte de l&#39;administrateur. Utilisez-le pour confirmer les métadonnées de groupe avant ou après une écriture.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge, y compris les propres groupes d’un élève |
| Administrateur | `admin:read` | Non publié | Détails du groupe de comptes |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | ID de groupe renvoyé par ALM pour le compte |
| Corps de la demande | Aucune | Non applicable | Aucun corps JSON |
| Paramètres de requête | Aucune publiée pour cette opération | Non applicable | Pas de pagination, de tri ou d’extension d’inclusion |

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse illustrative raccourcie 200 :

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "dateCreated": "2026-01-15T09:00:00.000Z",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

### Pagination, tri et inclusions

Non applicable à cette lecture à ressource unique. Un nombre n&#39;est pas une liste de membres incorporée. Utilisez le point de terminaison de groupe d’enfants pour les enfants immédiats et l’API utilisateur associée pour les membres effectifs ; il n’y a pas de chemin d’inclusion pour aucun de ces éléments ici.

### Erreurs, mises en garde et confirmation

Un ID de groupe numérique manquant ou d&#39;un autre compte produit une erreur d&#39;objet introuvable, généralement HTTP **400** avec `code=OBJECT_DOESNT_EXIST` et le titre `Object doesn't exist`. Ne supposez pas HTTP 404. Voir [Erreurs d&#39;existence et d&#39;état de groupe](#group-existence-and-state-errors).

Un groupe lisible peut toujours être supprimé ou en lecture seule. La lisibilité n’autorise pas les modifications de métadonnées, la suppression de groupes ou les modifications directes d’appartenance. Confirmez la cible exacte avant d’écrire et revérifiez après une réponse ambiguë.

1. **Développeur :** utilisez l&#39;ID de groupe retourné inchangé et le compte régional correct. Distinguer un objet manquant d’un texte d’identifiant mal formé.
2. **Administrateur :** localisez le groupe dans **Utilisateurs > Groupes d&#39;utilisateurs** et confirmez son état et son adéquation pour l&#39;opération.
3. **Administrateur d&#39;intégration :** corrigez l&#39;autorisation de compte ou l&#39;autorisation de lecture de l&#39;application si nécessaire. Un auteur ne peut pas remplacer l’accès au groupe.

## Point de terminaison 5

**PUT /userGroups/{id}**

`PUT /userGroups/{id}` modifie le nom et/ou la description d&#39;un groupe personnalisé modifiable. Il ne remplace pas l’appartenance et ne constitue pas une mise à jour générale de chaque champ renvoyé par une lecture de groupe.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | Non publié | Groupes personnalisés modifiables qui ne sont pas supprimés |

### Paramètres et champs de corps

| Paramètre ou champ | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | ID du groupe cible |
| Corps de la demande | Objet JSON | Obligatoire | Objet plat contenant les champs pris en charge à modifier |
| `name` | Corps/chaîne | Facultatif | Nouveau nom non vide, le cas échéant |
| `description` | Corps/chaîne | Facultatif | Nouvelle description ; ne vous fiez pas à du texte nul ou vide pour l’effacer |
| `data` | Body | Non autorisé lorsque la valeur n’est pas Null | L’abonnement doit utiliser les opérations d’ajout/de suppression dédiées |
| Paramètres de requête | Aucune publiée | Non applicable | Pas de pagination, de tri ou d’extension include |

### Conditions préalables et valeurs à remplacer

1. **Administrateur :** lisez le groupe et confirmez qu&#39;il s&#39;agit d&#39;un groupe personnalisé modifiable dans le compte correct, et non Supprimé. Vérifiez **Utilisateurs > Groupes d&#39;utilisateurs** en cas de doute.
2. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation d&#39;écriture de l&#39;administrateur de l&#39;application. Une autorisation de lecture est insuffisante pour cette demande.
3. Remplacez `73120` par l&#39;ID de groupe prévu. Remplacez le nom/la description de l’exemple par les valeurs approuvées. Envoyez au moins une valeur prise en charge que vous avez l’intention de modifier.
4. N&#39;incluez pas d&#39;enveloppe `id` ou `type`, de données d&#39;appartenance, de critères, d&#39;état ou de nombres dans le corps.

Méthode et chemin d’accès :

```http
PUT https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON autonome :

```json
{
  "name": "Safety cohort - West",
  "description": "Learners included in the western region safety cohort"
}
```

### Réponse et confirmation

La réussite est de **200 OK**, avec une ressource de groupe. Réponse abrégée illustrative :

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort - West",
      "description": "Learners included in the western region safety cohort",
      "readOnly": false
    }
  }
}
```

1. Confirmez que la réponse `data.id` est égale à l&#39;ID du groupe de chemins d&#39;accès.
2. Lisez `GET /userGroups/73120` avec l&#39;autorisation de lecture de l&#39;administrateur et confirmez les valeurs stockées.
3. Demandez à l&#39;administrateur de vérifier le nom et la description du groupe dans **Utilisateurs > Groupes d&#39;utilisateurs** si le résultat affiché est différent.

Les champs omis restent inchangés. La description nulle ou vide n&#39;est pas une opération d&#39;effacement fiable. Un objet vide n’est pas une demande de modification utile et peut laisser le groupe inchangé. N&#39;utilisez pas une réponse 200 seule comme preuve qu&#39;un champ non pris en charge a été appliqué.

### Pagination, tri et inclusions

Sans objet. Cette opération ne publie pas `include`. Effectuez un suivi à l&#39;aide d&#39;un GET détaillé autorisé pour confirmer le résultat.

### Erreurs et mises en garde

Un champ `data` non nul est rejeté avant que l&#39;état du groupe existant ne soit vérifié, même si `data` est `[]`. Un nom vide fourni est rejeté. Les vérifications de groupe nécessitent alors un groupe existant, un état non supprimé, un caractère modifiable et un type de groupe personnalisé.

Voir [Erreurs de corps et d&#39;identifiant](#body-and-identifier-errors) et [Erreurs d&#39;existence et d&#39;état de groupe](#group-existence-and-state-errors). Si une réponse mentionne le type de groupe `HIGHER`, choisissez un groupe personnalisé pris en charge. Il ne s&#39;agit pas d&#39;un champ à envoyer ou d&#39;un rôle que vous pouvez accorder.

L’interface utilisateur d’administration peut prendre en charge la modification des règles au-delà de cette opération. Utilisez cette interface utilisateur lorsque vous avez besoin de modifier les critères d’inclusion/exclusion. N’inventez pas d’itinéraire de PATCH et ne convertissez pas ce corps de PUT en charge de style API utilisateur.

## Point de terminaison 6

**DELETE /userGroups/{id}**

`DELETE /userGroups/{id}` supprime un groupe personnalisé modifiable en changeant son état en Supprimé. Il s’agit de la gestion du cycle de vie du groupe, et non de la suppression de ses utilisateurs ou d’une purge des données utilisateur.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | Non publié | Groupes personnalisés modifiables qui ne sont pas déjà supprimés |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | Groupe à supprimer |
| Corps de la demande | Aucune | Non applicable | **Aucun corps** |
| Paramètres de requête | Aucune publiée | Non applicable | Pas de pagination, de tri ou d’inclusion |

### Conditions préalables et valeurs à remplacer

1. **Administrateur :** confirmez l&#39;objectif, l&#39;état actuel et le caractère modifiable du groupe dans **Utilisateurs > Groupes d&#39;utilisateurs**. Passez en revue le partage de catalogue dépendant, les recommandations, les affectations et les rapports avant de supprimer le public.
2. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation d&#39;écriture de l&#39;administrateur et l&#39;autorisation de compte correcte.
3. Remplacez `73120` par l&#39;ID de groupe et obtenez l&#39;approbation de l&#39;opérateur approprié. N&#39;utilisez pas cette demande pour supprimer les membres sélectionnés.

Demande, avec **aucun corps** :

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse positive :

```http
HTTP/1.1 204 No Content
```

### Confirmation

1. Traitez 204 sans corps comme une réussite ; n’essayez pas d’analyser un objet JSON de groupe à partir de celui-ci.
2. Lisez les détails du groupe ou récupérez les groupes supprimés avec une demande de lecture de l’administrateur autorisé pour confirmer son état.
3. Demandez à l&#39;administrateur de confirmer le résultat souhaité dans **Utilisateurs > Groupes d&#39;utilisateurs** et examinez la configuration en aval affectée. Ne supposez pas que la suppression a annulé chaque inscription ou affectation précédente.

### Pagination, tri et inclusions

Sans objet. Il n&#39;y a pas de ressource de réponse à développer et aucune prise en charge de `include`.

### Erreurs et mises en garde

Le groupe doit exister dans le compte, ne pas déjà être supprimé, être modifiable et être un groupe personnalisé pris en charge. La répétition de la suppression peut renvoyer une erreur de groupe Supprimé plutôt que 204. Vérifiez l’état après une réponse incertaine avant de réessayer.

Voir [Erreurs d&#39;existence et d&#39;état de groupe](#group-existence-and-state-errors). La référence API peut répertorier HTTP 200 ; gérer la réponse no-content 204 affichée ici. Aucune opération de restauration n&#39;est publiée dans cette famille. Par conséquent, ne concevez pas de restauration qui écrive simplement `state=Active`.

## Point de terminaison 7

**POST /userGroups/{id}/users**

`POST /userGroups/{id}/users` ajoute des utilisateurs existants aux inclusions directes du groupe. Utilisez-le pour de petites modifications interactives des adhésions administratives. Elle n’ajoute pas un autre groupe en tant qu’enfant et ne remplace pas les règles d’inclusion/exclusion.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | Non publié | Groupes existants modifiables et non supprimés |

### Paramètres et champs de corps

| Paramètre ou champ | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | ID du groupe cible |
| Corps de la demande | Objet JSON | Obligatoire | Contient un tableau `data` non vide |
| `data` | Corps/tableau | Obligatoire | Identifiants des ressources utilisateur ; utilisation d’ID distincts |
| `data[index].type` | Corps/chaîne | Obligatoire | Exactement `user` |
| `data[index].id` | Corps/chaîne | Obligatoire | ID numérique d’un utilisateur valide dans le compte |
| Paramètres de requête | Aucune publiée | Non applicable | Pas de pagination, de tri ou d’inclusion |

### Conditions préalables et valeurs à remplacer

1. **Administrateur :** inspectez les inclusions et exclusions directes du groupe cible dans **Utilisateurs > Groupes d&#39;utilisateurs**. Le groupe doit être modifiable et non supprimé.
2. Vérifiez que les enregistrements utilisateur sont valides et disponibles dans le compte. L’ajout rejette les utilisateurs supprimés. N’utilisez pas d’adresses e-mail ou d’UUID comme ID.
3. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation d&#39;écriture de l&#39;administrateur.
4. Remplacez `73120` par l&#39;ID de groupe et `48215` par l&#39;utilisateur à ajouter. N’envoyez pas un utilisateur déjà explicitement inclus comme membre direct via cette opération synchrone.

Méthode et chemin d’accès :

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON autonome :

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

Réponse positive :

```http
HTTP/1.1 204 No Content
```

### Confirmation

1. Acceptez une réponse 204 sans tenter une analyse JSON.
2. Lisez les membres effectifs via l&#39;API utilisateur associée `GET /userGroups/{userGroupId}/users` ou ouvrez **Utilisateurs > Groupes d&#39;utilisateurs** et sélectionnez le **Non du groupe. de l&#39;entrée People**.
3. Si l’utilisateur n’apparaît pas, demandez à l’administrateur d’inspecter les règles d’inclusion et d’exclusion du groupe. Une inclusion directe ne doit pas être utilisée pour promettre qu&#39;une exclusion configurée a été remplacée.
4. Après un délai d’expiration, inspectez l’abonnement avant de répéter le POST. L’API synchrone peut rejeter un utilisateur déjà directement inclus.

### Pagination, tri et inclusions

Non applicable à l’écriture. Aucun `include` n&#39;est pris en charge. Une lecture utilisée pour la confirmation possède sa propre pagination, qui doit être suivie pour localiser l’utilisateur.

### Erreurs et mises en garde

Les vérifications de structure du corps et de type d’identifiant peuvent échouer avant les vérifications d’existence/d’état du groupe. Le groupe et les utilisateurs doivent alors être valides, la liste non vide et tous les enregistrements d’utilisateur fournis doivent pouvoir être résolus. L&#39;ajout synchrone rejette les ID déjà inclus directement avec `INVALID_EXISTENT_USERIDS` et les utilisateurs supprimés avec `INVALID_UNPORCESSABLE_USER`. Conservez ces identifiants exacts lors de la gestion d’une erreur.

Voir [Erreurs de corps et d&#39;identifiant](#body-and-identifier-errors), [Erreurs d&#39;existence et d&#39;état de groupe](#group-existence-and-state-errors) et [Erreurs d&#39;appartenance](#membership-errors).

Aucun plafond de lot d&#39;appartenance synchrone n&#39;est spécifié ici. Ne copiez pas la limite de création de 100 ou la limite asynchrone de 20 comme allocation synchrone garantie. Utilisez de petites demandes testées pour le workflow par lots asynchrone documenté. La référence peut répertorier HTTP 200 ; une addition synchrone réussie renvoie no-content 204.

## Point de terminaison 8

**DELETE /userGroups/{id}/users**

`DELETE /userGroups/{id}/users` supprime les utilisateurs des inclusions directes du groupe. Il ne s’agit pas d’une opération de suppression d’utilisateur et ne crée pas de règle d’exclusion pour les utilisateurs hérités par le biais de groupes inclus.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | Non publié | Groupes existants modifiables et non supprimés avec les utilisateurs directs spécifiés |

### Paramètres et champs de corps

| Paramètre ou champ | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | ID du groupe cible |
| Corps de la demande | Objet JSON | Obligatoire | Le DELETE **nécessite un corps** pour cette opération d&#39;abonnement |
| `data` | Corps/tableau | Obligatoire | Liste non vide d’identifiants d’utilisateur direct à supprimer |
| `data[index].type` | Corps/chaîne | Obligatoire | Exactement `user` |
| `data[index].id` | Corps/chaîne | Obligatoire | ID utilisateur numérique ; doit être résolu et inclus directement |
| Paramètres de requête | Aucune publiée | Non applicable | Pas de pagination, de tri ou d’inclusion |

### Conditions préalables et valeurs à remplacer

1. **Administrateur :** vérifiez le groupe dans **Utilisateurs > Groupes d&#39;utilisateurs**. Confirmez que chaque utilisateur demandé est directement inclus, et pas seulement un membre effectif par le biais d’un enfant ou d’un autre groupe inclus.
2. Assurez-vous que la suppression ne laissera pas un groupe sans utilisateurs directs ni groupes inclus. Si l’ensemble du public n’est plus nécessaire, passez en revue le workflow de suppression de groupe distinct au lieu de supprimer son dernier utilisateur direct.
3. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation d&#39;écriture de l&#39;administrateur et assurez-vous que tout proxy/client conserve les corps des demandes du DELETE.
4. Remplacez `73120` par l&#39;ID de groupe et `48215` par un utilisateur directement inclus à supprimer. Les utilisateurs/groupes restants doivent répondre à l’exigence non vide du groupe.

Méthode et chemin d’accès :

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON autonome :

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

Réponse positive :

```http
HTTP/1.1 204 No Content
```

### Confirmation

1. Traiter 204 sans corps de réponse comme une mise à jour d&#39;inclusion directe réussie.
2. Demandez à l’administrateur d’inspecter les utilisateurs directs et les membres effectifs du groupe, ou utilisez l’API utilisateur associée pour lire les membres effectifs.
3. Si l’utilisateur reste un membre effectif, vérifiez les groupes inclus et les autres critères applicables. Ne supprimez pas à plusieurs reprises le même ID direct pour tenter de remplacer l’appartenance héritée.
4. Pour une exception obligatoire, l’administrateur doit utiliser l’interface utilisateur de règle de groupe prise en charge et examiner les exclusions. Ne créez pas de charge d’exclusion pour cette API.

### Pagination, tri et inclusions

Non applicable à l’écriture. Aucune extension `include` prise en charge. Suivez la pagination de la lecture de confirmation.

### Erreurs et mises en garde

Les erreurs courantes incluent une baie `data` vide ou mal formée, des ID non valides/indisponibles, un groupe manquant/supprimé/en lecture seule, des utilisateurs qui ne figurent pas dans la liste directe et une suppression qui rendrait un groupe en lecture seule vide. Voir [Erreurs d&#39;abonnement](#membership-errors).

L&#39;opération synchrone peut rejeter les ID absents des inclusions directes même s&#39;ils apparaissent dans l&#39;appartenance effective. Il peut également rejeter une suppression répétée ; ne supposez pas que chaque demande de DELETE est un no-op idempotent. La règle d&#39;utilisateur initial ACTIVE uniquement de la création n&#39;est pas une instruction générale de chaque vérification de suppression.

Aucun plafond de lot synchrone n&#39;est spécifié ici. Utilisez de petites demandes qui ont été testées pour votre compte, et utilisez l’opération asynchrone lorsque son modèle de lot/résultat convient à l’intégration. La référence API peut répertorier HTTP 200 ; une suppression synchrone réussie renvoie 204 sans corps.

## Point de terminaison 9

**POST /async/userGroups/{id}/users**

`POST /async/userGroups/{id}/users` soumet un lot qui ajoute des utilisateurs aux inclusions directes de manière asynchrone. Utilisez-le lorsque votre intégration peut suivre la soumission et attendre un résultat d’achèvement distinct.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | 500 demandes par heure | Soumettre les ajouts d’abonnement à un groupe modifiable et non supprimé |

### Paramètres et champs de corps

| Paramètre ou champ | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | ID du groupe cible |
| Corps de la demande | Objet JSON | Obligatoire | `data` obligatoire et `metadata` facultatif |
| `data` | Corps/tableau | Obligatoire | 1 à 20 identifiants utilisateur ; utiliser des identifiants distincts |
| `data[index].type` | Corps/chaîne | Obligatoire | Exactement `user` |
| `data[index].id` | Corps/chaîne | Obligatoire | ID numérique d’un utilisateur de compte valide ; l’ajout rejette les utilisateurs supprimés |
| `metadata` | Corps/objet | Facultatif | Informations de corrélation ; jusqu’à 50 entrées et 1 000 caractères clé/valeur combinés par défaut |
| `metadata.event_id` | Corps / chaîne non vide | UUID facultatif/généré | Identifiant de corrélation de l&#39;appelant lorsqu&#39;il est fourni sous forme de chaîne non vide |
| Paramètres de requête | Aucune publiée | Non applicable | Pas de pagination, de tri ou d’inclusion |

Utilisez des valeurs de métadonnées de chaîne non nulles. Les valeurs non-chaîne peuvent être converties en chaînes et les métadonnées mal formées/non-objet ne sont pas prises en charge pour préserver l’état de votre application. Les valeurs par défaut des lots d’utilisateurs et des métadonnées peuvent être soumises aux paramètres du service de compte ; ne concevez pas au-delà de la taille de 20 utilisateurs documentée.

### Conditions préalables et valeurs à remplacer

1. **Administrateur :** vérifiez que le groupe cible est modifiable et non supprimé, inspectez ses critères et confirmez les ID utilisateur dans le compte.
2. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation d&#39;écriture de l&#39;administrateur et configurez le webhook d&#39;achèvement d&#39;ajout avant de vous fier aux résultats asynchrones.
3. **Développeur :** conservez le groupe, l&#39;action, les utilisateurs et l&#39;ID de corrélation prévus avant d&#39;envoyer la demande.
4. Remplacez `73120` et `48215` par les ID prévus. Remplacez le pseudo-UUID et la valeur `sourceSystem` par vos propres informations de corrélation non sensibles, ou omettez `metadata` pour permettre à ALM de générer l&#39;identifiant.

Méthode et chemin d’accès :

```http
POST https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON autonome :

```json
{
  "metadata": {
    "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Réponse immédiate et confirmation

Exemple de réponse d&#39;envoi **200 OK** :

```json
{
  "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20"
}
```

1. Enregistrez le `event_id` renvoyé. Il ne s&#39;agit pas d&#39;une ressource `userGroup`, d&#39;un ID d&#39;API de travaux ou d&#39;une preuve d&#39;adhésion terminée.
2. Attendez `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED` et corrélez son `eventId` avec cet envoi.
3. Inspect affiche l’état signalé. Gérer un échec sans marquer le lot comme terminé.
4. Confirmez l’abonnement effectif final via l’API utilisateur ou l’interface utilisateur d’administration associée lorsque le workflow l’exige. Suivez le [workflow d&#39;achèvement asynchrone](#track-asynchronous-completion).

### Pagination, tri et inclusions

Sans objet. Divisez les modifications prévues plus importantes en lots distincts de 20 utilisateurs maximum et suivez chaque lot individuellement. Il n&#39;y a pas d&#39;extension `include` ni d&#39;ordre de traitement par lots garanti décrit ici.

### Erreurs et mises en garde

La structure du corps non valide, les utilisateurs non valides et les échecs d’état/de caractère modifiable du groupe peuvent rejeter une demande avant l’envoi. Les vérifications de taille de lot et de métadonnées peuvent renvoyer HTTP 400 avec `Model size exceeded`, `Metadata counts exceeded` ou `Metadata size exceeded`. Voir [Erreurs de validation de demande asynchrone](#async-request-validation-errors).

Contrairement à l&#39;ajout synchrone, l&#39;ajout asynchrone ne rejette pas la demande simplement parce qu&#39;un ID se trouve déjà dans des inclusions directes. Il ne s’agit pas d’une garantie générale de demande en double. La réutilisation de `event_id` n&#39;est pas un mécanisme d&#39;idempotence documenté et l&#39;envoi de modifications d&#39;ajout/suppression qui se chevauchent peut rendre les résultats plus difficiles à interpréter.

Après acceptation, le groupe peut être modifié avant le traitement. Un résultat supprimé/en lecture seule/de groupe manquant ultérieur correspond à un échec d’achèvement et non à une contradiction d’envoi réussi. Ne réessayez pas une soumission incertaine à l’aveugle.

## Point de terminaison 10

**DELETE /async/userGroups/{id}/users**

`DELETE /async/userGroups/{id}/users` soumet la suppression d&#39;utilisateurs des inclusions directes. La forme du corps correspond à un ajout asynchrone, mais l’événement d’action et d’achèvement diffèrent.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:write` | 500 demandes par heure | Soumettre les suppressions par inclusion directe pour un groupe modifiable et non supprimé |

### Paramètres et champs de corps

| Paramètre ou champ | Emplacement / type | Obligatoire/par défaut | Signification |
| --- | --- | --- | --- |
| `id` | Chemin d’accès/chaîne | Obligatoire | ID du groupe cible |
| Corps de la demande | Objet JSON | Obligatoire | Le DELETE **nécessite un corps** |
| `data` | Corps/tableau | Obligatoire | 1 à 20 identifiants utilisateur ; utiliser des identifiants distincts |
| `data[index].type` | Corps/chaîne | Obligatoire | Exactement `user` |
| `data[index].id` | Corps/chaîne | Obligatoire | ID utilisateur numérique qui se résout dans le compte |
| `metadata` | Corps/objet | Facultatif | Jusqu’à 50 entrées et 1 000 caractères clé/valeur combinés par défaut ; utiliser des chaînes non nulles |
| `metadata.event_id` | Corps / chaîne non vide | UUID facultatif/généré | Identifiant de corrélation de l&#39;appelant |
| Paramètres de requête | Aucune publiée | Non applicable | Pas de pagination, de tri ou d’inclusion |

### Conditions préalables et valeurs à remplacer

1. **Administrateur :** confirmez les suppressions directes prévues et vérifiez si les utilisateurs resteront membres via les groupes inclus. Assurez-vous que le groupe final prévu n’est pas un groupe en accès direct vide.
2. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation d&#39;écriture de l&#39;administrateur, l&#39;événement d&#39;achèvement de la suppression, l&#39;authentification de l&#39;écouteur et que votre client/proxy HTTP préserve les corps du DELETE.
3. **Développeur :** enregistrez cette suppression comme son propre lot avec un ID de corrélation distinct. Ne réutilisez pas l’exemple d’ID d’ajout pour une autre action dans votre système de suivi.
4. Remplacez `73120`, `48215`, l&#39;UUID factice et l&#39;étiquette du système source. Les exemples de requête n’établissent pas que l’utilisateur de l’exemple est un membre amovible d’un groupe réel.

Méthode et chemin d’accès :

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Corps JSON autonome :

```json
{
  "metadata": {
    "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### Réponse immédiate et confirmation

Réponse d&#39;envoi illustrative **200 OK** :

```json
{
  "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439"
}
```

1. Enregistrement `event_id` envoyé, non terminé.
2. Attendez `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED` et vérifiez son ID de corrélation et son statut correspondants.
3. Confirmez les résultats d’abonnement directs et effectifs, le cas échéant. Un utilisateur peut rester un membre effectif via d&#39;autres groupes ou critères inclus.
4. Si la suppression laisse vide un groupe en accès direct uniquement, gérez l’échec d’achèvement. Ne supposez pas qu&#39;un lot accepté ait levé les restrictions d&#39;état final du groupe.

### Pagination, tri et inclusions

Sans objet. Chaque lot a son propre identifiant et résultat. Aucune extension `include` prise en charge.

### Erreurs et mises en garde

Les vérifications des demandes partagées et les limites de lot/métadonnées asynchrones s’appliquent toujours. Le comportement actuel d&#39;appartenance directe et de groupe final vide diffère de la suppression synchrone : une suppression peut être acceptée sans la vérification synchrone `USERS_NOT_EXIST_IN_GROUP` et un problème de groupe final vide peut être signalé pendant le traitement.

Utilisez les [erreurs de validation de requête asynchrone](#async-request-validation-errors) pour les échecs HTTP immédiats et les [échecs d&#39;achèvement asynchrones](#async-completion-failures) pour les résultats ultérieurs. Ne créez pas de faux succès en l’absence d’erreur d’appartenance synchrone immédiate. Cette API ne supprime pas l’utilisateur et ne crée pas de règle d’exclusion.

## Point de terminaison 11

**GET /userGroups/{userGroupId}/userGroups**

`GET /userGroups/{userGroupId}/userGroups` récupère les groupes enfants immédiats d&#39;un groupe. Utilisez-le pour inspecter un niveau de composition de groupe. Elle ne renvoie pas de manière récursive tous les descendants et n’ajoute ni ne supprime un groupe enfant.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | Aucun pour cette opération | Non applicable | Non pris en charge |
| Administrateur | `admin:read` | Non publié | Lecture de groupe parent et enfant étendue au compte |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Signification et valeurs autorisées |
| --- | --- | --- | --- |
| `userGroupId` | Chemin d’accès/chaîne | Obligatoire | ID du groupe parent |
| `page[offset]` | Requête/entier | Facultatif / 0 | Décalage de départ ; non négatif |
| `page[limit]` | Requête/entier | Facultatif / 10 | Format de page ; utiliser 10 au départ |
| `sort` | Requête/chaîne | Facultatif / `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | Requête/chaîne | Facultatif | `true` ou `false` |
| `filter.states` | Requête/chaîne | Facultatif | `Active` ou `Deleted` |
| `catalogId` | Requête/chaîne | Facultatif | Limiter la sélection du groupe d’enfants à l’association de catalogue spécifiée |
| Corps de la demande | Aucune | Non applicable | Aucun corps JSON |

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73130/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse illustrative raccourcie 200 :

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active"
      }
    }
  ]
}
```

Ici, `73130` est le parent et `73120` est un enfant renvoyé. La liste n’est pas une enveloppe de réponse contenant le parent suivi de tous les descendants.

### Pagination, tri et inclusions

Utilisez la pagination décalée et les quatre valeurs de tri publiées. Aucun paramètre `ids` ou extension `include` n&#39;est publié ici. Filtrez un niveau à la fois ; suivez chaque enfant pertinent séparément uniquement lorsque votre workflow nécessite un autre niveau. Suivez les ID visités et évitez de traiter plusieurs références comme des groupes distincts.

### Erreurs, mises en garde et confirmation

Un parent numérique non valide/manquant produit HTTP 400 avec `Bad request. Check url, params and headers` et les informations source `Invalid userGroupId`. Un parent existant sans enfant correspondant peut produire une liste vide de 200. Ces résultats ont des significations différentes.

Voir [Erreurs de requête et de pagination](#query-and-pagination-errors) et [Erreurs d&#39;existence et d&#39;état de groupe](#group-existence-and-state-errors). Un résultat vide filtré par catalogue ne valide pas indépendamment le catalogue. Il n&#39;existe aucune garantie implicite pour les enfants actifs uniquement ; fournissez le filtre d&#39;état à cet effet.

1. **Développeur :** vérifiez l&#39;ID parent, les filtres et la pagination, et distinguez un niveau du parcours récursif.
2. **Administrateur :** inspectez le parent et ses groupes inclus dans **Utilisateurs > Groupes d&#39;utilisateurs**. Sélectionnez le partage de catalogue séparément lors du filtrage par catalogue.
3. **Administrateur d&#39;intégration :** vérifiez l&#39;autorisation de lecture de l&#39;administrateur pour les demandes non autorisées. N&#39;essayez pas de réparer un parent non valide en fournissant un ID d&#39;élève.

## Point de terminaison 12

**GET /users/{userId}/userGroups**

`GET /users/{userId}/userGroups` récupère les groupes pour l&#39;utilisateur du chemin. Il s&#39;agit de la seule opération d&#39;élève dans cette balise. Il dresse la liste des ressources de groupe, et non des autres personnes qui font partie de ces groupes.

| Contexte | Autorisation | Taux publié | Disponibilité |
| --- | --- | --- | --- |
| Gestion | `learner:read` | 15 demandes par minute | ID utilisateur de l’élève authentifié uniquement |
| Administrateur | `admin:read` | Non publié | Utilisateur cible dans le contexte du compte |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification et valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | Chemin d’accès/chaîne | Obligatoire | Élève/Administrateur | L’élève doit utiliser l’ID de l’utilisateur authentifié ; l’administrateur sélectionne la cible |
| `page[offset]` | Requête/entier | Facultatif / 0 | Élève/Administrateur | Décalage de départ pour la liste des membres ordinaires |
| `page[limit]` | Requête/entier | Facultatif / 10 | Élève/Administrateur | Format de page pour la liste des membres ordinaires |
| `sort` | Requête/chaîne | Facultatif / `name` | Élève/Administrateur | `name` ou `-name` |
| `filter.announcedGroupsOnly` | Requête/booléen | Facultatif / `false` | Élève uniquement | Sélectionner les groupes de recommandations et d&#39;annonces éligibles |
| Corps de la demande | Aucune | Non applicable | Élève/Administrateur | Aucun corps JSON |

### Nettoyer la demande et la réponse de l’élève

Utilisez `48213` uniquement s&#39;il a été remplacé par le propre ID de l&#39;élève authentifié.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Réponse illustrative raccourcie 200 :

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

Demande de l’administrateur pour un utilisateur cible autorisé :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Filtre Recommandation de l’élève-annonce

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?filter.announcedGroupsOnly=true&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Ce filtre est plus étroit que toutes les audiences de l’annonce. Elle sélectionne les groupes associés aux annonces **Recommandation** éligibles pour l&#39;élève, avec l&#39;affichage du nom du groupe activé et une fenêtre de temps en direct/programmé applicable. Une audience de notification, d’en-tête ou d’e-mail ne suffit pas en elle-même.

L&#39;administrateur doit inspecter les **annonces**, les groupes cibles de la recommandation, la publication/planification et le paramètre de visibilité des noms de groupe disponibles dans le compte. Les libellés d’interface utilisateur exacts pour ce paramètre de visibilité peuvent varier. N’interprétez pas ce paramètre comme une façon d’annoncer un groupe.

### Pagination, tri et inclusions

Les listes d&#39;abonnements ordinaires utilisent la pagination offset avec `name` ou `-name`. Le chemin d&#39;accès réservé à l&#39;annonce de l&#39;élève (`filter.announcedGroupsOnly=true`) ignore le décalage et la limite même si les paramètres de pagination sont répertoriés sur l&#39;opération. Ne paginez pas ce résultat spécial en augmentant de manière répétée le décalage ou en l’utilisant comme exportation complète.

Aucune extension d&#39;inclusion n&#39;est prise en charge pour les deux rôles. `filter.announcedGroupsOnly` n&#39;est pas un paramètre d&#39;administrateur. Ne supposez pas qu&#39;un jeton d&#39;administration fournit la vue filtrée par l&#39;élève. Le chemin d’accès administrateur doit l’omettre.

### Erreurs, mises en garde et confirmation

Un élève qui cible un autre utilisateur reçoit HTTP 400 `User mismatch`. Utilisez l’identité authentifiée réelle, et non un jeton d’administrateur, pour imiter le filtre d’élève. Voir [Erreurs d&#39;authentification et de contexte](#authentication-and-context-errors).

Une cible d’administration numérique inexistante peut produire une liste vide plutôt qu’une erreur « objet introuvable ». Confirmez l’identité des utilisateurs séparément avant de conclure qu’un utilisateur réel n’a pas de groupes. L’état du groupe et la disponibilité des attributs doivent également être inspectés ; cette liste n’est pas un mappage d’édition d’appartenance directe.

1. **Développeur :** confirmez l’utilisateur, le compte et le rôle effectifs du jeton ; utilisez l’ID de l’élève pour les demandes de l’élève et la pagination prise en charge pour les lectures ordinaires.
2. **Administrateur :** confirmez l’utilisateur et l’appartenance au groupe dans **Utilisateurs** et **Utilisateurs > Groupes d’utilisateurs**. Pour le filtre Élève, vérifiez la configuration, la planification et le public des recommandations qualifiantes.
3. **Administrateur d&#39;intégration :** confirmez l&#39;autorisation de lecture correcte. Un auteur ne peut pas accorder l’accès aux groupes d’un autre élève.

## Suivi de l’achèvement asynchrone

### La soumission et l’achèvement sont deux tâches distinctes

Veillez à ce que chaque état de votre application soit distinct : préparé, envoyé, terminé avec succès, échec et résultat inconnu. Un délai d&#39;expiration est différent d&#39;une opération ayant échoué et une réponse immédiate de 200 `event_id` n&#39;est pas un changement d&#39;appartenance terminé.

1. **Développeur :** enregistrez l&#39;ID de groupe prévu, l&#39;action d&#39;ajout/de suppression, les ID utilisateur exacts, l&#39;ID de corrélation et la référence de lot du système source avant l&#39;envoi.
2. Envoyez le POST ou le corps de DELETE pris en charge et enregistrez le `event_id` renvoyé. Une chaîne non vide `metadata.event_id` est réutilisée ; sinon, ALM génère un UUID.
3. Recevez le webhook d’achèvement approprié via le processus d’écoute configuré de l’administrateur d’intégration. Authentifiez et validez le rappel à l’aide de la méthode de webhook configurée.
4. Faites correspondre le rappel au lot envoyé à l&#39;aide de `events[index].eventId` ou des métadonnées de demande retransmises ; vérifiez également le nom et le compte de l&#39;événement d&#39;opération attendu.
5. Inspect affiche indépendamment l’état signalé de chaque événement. Conservez le résultat et les détails de l’erreur avec la demande soumise.
6. Confirmez l’abonnement effectif avec une lecture autorisée paginée ou l’interface utilisateur d’administration si nécessaire. Un comptage seul n’établit pas que l’utilisateur spécifique a été ajouté ou supprimé.
7. Recherchez un résultat inconnu ou ayant échoué avant de soumettre des modifications qui se chevauchent ou qui sont en double. Il n’existe aucune opération d’interrogation de l’API Jobs documentée pour ces ID d’événement.

### Exemple de rappel réussi

L’exemple est illustratif et abrégé. Ne traitez pas l’exemple d’UUID ou d’ID de compte comme une soumission réelle. Un webhook peut transporter plusieurs événements.

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:05:00.000Z",
      "eventInfo": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "data": {
        "status": "SUCCESS",
        "request": {
          "metadata": {
            "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        }
      }
    }
  ]
}
```

Un échec d’achèvement utilise la même enveloppe. `data.status` est `FAILURE` et l&#39;événement ajoute `data.message` et un objet `data.error` avec un `errorCode` et un `description` :

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:07:00.000Z",
      "eventInfo": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "data": {
        "status": "FAILURE",
        "message": "User group is read only",
        "request": {
          "metadata": {
            "event_id": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        },
        "error": {
          "errorCode": "USER_GROUP_READ_ONLY",
          "description": "User group is read only"
        }
      }
    }
  ]
}
```

### Touches de rappel exactes

| Chemin JSON | Signification |
| --- | --- |
| `accountId` | Compte associé au rappel |
| `events` | Tableau ; gérer tous les événements, pas seulement le premier |
| `events[index].eventId` | Corrélation avec `event_id` du lot envoyé |
| `events[index].eventName` | Événement d’achèvement d’ajout ou de suppression |
| `events[index].timestamp` | Heure de l’événement signalée ; délai de traitement non promis |
| `events[index].eventInfo` | Informations de corrélation lorsqu’elles sont renvoyées |
| `events[index].data.status` | Résultat signalé : `SUCCESS` ou `FAILURE` |
| `events[index].data.message` | Message d&#39;échec ; présent uniquement lorsque l&#39;état est `FAILURE` |
| `events[index].data.error.errorCode` | Code d’échec, présent uniquement en cas d’échec : `USER_GROUP_NOT_FOUND`, `USER_GROUP_DELETED`, `USER_GROUP_READ_ONLY`, `GROUP_CANNOT_BE_EMPTY`, `UPDATE_FAILED` ou `INTERNAL_ERROR` |
| `events[index].data.error.description` | Texte d’échec, présent uniquement en cas d’échec. Pour `INTERNAL_ERROR`, il peut contenir un message technique |
| `events[index].data.request.metadata.event_id` | Valeur de corrélation de l&#39;écho |
| `events[index].data.request.data` | Tableau d&#39;identifiants utilisateur soumis |

Le cas de serpent `event_id` de la réponse immédiate diffère du cas de chameau `eventId` de l&#39;enveloppe de l&#39;événement. L’ID de groupe ne remplace ni l’un ni l’autre. Conservez votre propre association de groupe/d’action avec le lot envoyé, car l’organisme d’appartenance repris n’a pas besoin d’identifier le groupe de chemins d’accès.

Utilisez des métadonnées de chaîne lorsque des valeurs de aller-retour exactes sont importantes. Les valeurs des métadonnées peuvent être normalisées en chaînes et un ID de corrélation généré peut être ajouté. Ne promettez pas de métadonnées JSON arbitraires inchangées octet par octet.

### Échecs, tentatives et appartenance finale

Un groupe peut devenir manquant, supprimé ou en lecture seule après l’envoi. Une suppression peut également échouer, car le groupe final en accès direct uniquement serait vide. Traiter un échec d&#39;achèvement signalé séparément des échecs de validation HTTP immédiats. Si ALM ne peut pas appliquer l&#39;ensemble du lot, il réessaie chaque utilisateur individuellement et signale ces résultats individuels, de sorte qu&#39;il gère chaque événement et chaque `data.status` séparément.

Un événement répété ne doit pas amener le consommateur à appliquer le même effet secondaire externe deux fois. Tenir à jour vos propres enregistrements de traitement d’événements. Ce traitement des doublons côté consommateur est distinct de la nouvelle soumission d&#39;une demande API : l&#39;appelant `event_id` n&#39;établit pas l&#39;idempotence côté serveur.

Ne déduisez pas une garantie de temps d’achèvement à partir de la limite de taux ou des échantillons d’horodatage. Si aucun résultat n’est obtenu, l’**administrateur d’intégration** vérifie l’activation du webhook, la sélection du déclencheur, l’authentification et la connectivité du processus d’écoute. L&#39;**administrateur** vérifie l&#39;état actuel et l&#39;appartenance effective du groupe. Le **développeur** met en corrélation la demande stockée et la réponse avant de décider si une autre demande est appropriée.

## Résolution des erreurs

Utilisez ensemble l’état HTTP, le titre renvoyé, l’identifiant d’erreur facultatif et les informations sur la source disponible. Ne supposez pas que chaque demande ayant échoué renvoie HTTP 404, que chaque titre d’erreur interne est HTTP 500 ou que chaque réponse utilise la même enveloppe JSON.

Le modèle d&#39;erreur de la référence API peut afficher `meta.error` et `meta.detail`. Les erreurs d’API peuvent retourner `status`, `title`, `errorId`, `code` et `source.info` de niveau supérieur. Tous les champs ne sont pas présents. Les réponses de la passerelle et les défaillances en aval peuvent différer davantage. Traitez un succès 204 comme aucun corps, pas comme JSON non valide.

Les noms de validation dans les tableaux permettent d&#39;identifier les conditions. Il ne s&#39;agit pas d&#39;une promesse que tous les noms apparaissent dans `code`**.** Certaines conditions renvoient un `errorId`, d&#39;autres seulement un titre et des informations sur la source. Conserver l&#39;orthographe exacte dans les messages, y compris `INVALID_UNPORCESSABLE_USER`.

Erreur illustrative d’objet manquant raccourci :

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "73199"
  }
}
```

Erreur illustrative de groupe en lecture seule à partir d’une écriture :

```json
{
  "status": "BAD_REQUEST",
  "errorId": "READ_ONLY_USERGROUP",
  "title": "Error",
  "source": {
    "info": "UserGroup is read only"
  }
}
```

Une réponse peut contenir des détails de diagnostic supplémentaires. Supprimez les secrets, les informations personnelles et le contexte de la demande de diagnostic avant de les partager. Ne publiez pas de réponses d’erreur complètes qui exposent des URL de requête ou des données de compte sensibles.

Les chèques de demande ne sont pas la promesse d&#39;un ordre d&#39;échec universel. Les vérifications génériques permettent d’inspecter les ID et la pagination avant les valeurs de rôle ou autorisées ; la liaison au corps peut échouer plus tôt. L’analyse de l’identifiant d’appartenance peut échouer avant que l’erreur d’existence/d’état du groupe ne soit signalée. Corrigez l’erreur renvoyée, puis réévaluez le résultat suivant. Ne déduisez jamais l’autorisation de laquelle l’erreur apparaît en premier.

### Erreurs d’authentification et de contexte

| Condition | HTTP et identifiant | Titre ou message | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| Jeton de support manquant, expiré, mal formé ou dans une zone incorrecte | Généralement 401 ; le corps/l’état de la passerelle peut varier | Échec de l’authentification ; l’enveloppe de passerelle exacte n’est pas corrigée ici | &#x200B;1. **Développeur :** vérifiez l&#39;hôte régional et que l&#39;en-tête d&#39;autorisation contient le jeton de support prévu, sans le consigner. 2. **Administrateur d’intégration :** vérifiez l’application enregistrée et son autorisation pour le compte prévu ; renouvelez l’autorisation via le flux OAuth pris en charge si nécessaire. 3. **Développeur :** réessayez une lecture autorisée avant une écriture. Aucune modification de l’interface utilisateur de groupe ou d’auteur ne corrige un jeton incorrect ou expiré. |
| Le rôle effectif ne prend pas en charge l&#39;opération | 401; `UNAUTHORIZED_ACCESS` | `Unauthorized Access` | &#x200B;1. **Développeur :** comparez l&#39;opération avec la matrice de rôle ; un jeton d&#39;élève n&#39;active pas les opérations de l&#39;administrateur. 2. **Administrateur d&#39;intégration :** vérifiez **Applications**, les portées demandées et le rôle/compte autorisé. 3. **Développeur :** obtenez le jeton autorisé approprié ou sélectionnez une opération d’élève prise en charge ; la modification du sélecteur de rôle Swagger seul n’accorde pas l’accès. |
| L’autorisation d’application requise est absente | Échec de l’autorisation ; généralement 401 ou spécifique à la passerelle | Inspect affiche la réponse réelle ; chaque calque ne renvoie pas un code unique à portée manquante | &#x200B;1. **Développeur :** confirmez que l&#39;opération nécessite `admin:read`, `admin:write` ou `learner:read`. 2. **Administrateur d&#39;intégration :** inspectez **les applications** et corrigez l&#39;octroi/l&#39;autorisation via le processus approuvé. 3. **Développeur :** retestez avec les nouvelles autorisations effectives. Une modification par auteur ou appartenance à un groupe ne peut pas ignorer l&#39;octroi. |
| L’élève cible les groupes d’un autre utilisateur | 400; `USER_MISMATCH` | `User mismatch` | &#x200B;1. **Développeur :** comparez l’ID de chemin d’accès à l’ID de l’élève authentifié. 2. **Administrateur d’intégration :** confirmez le compte et le contexte utilisateur du jeton si l’identité n’est pas attendue. 3. **Développeur :** utilisez l&#39;accès automatique ou un workflow d&#39;administrateur approuvé ; ne demandez pas à un administrateur ou à un auteur de modifier les règles de groupe pour ignorer l&#39;accès en libre-service uniquement. |

### Erreurs de requête et de pagination

| Condition | HTTP et identifiant | Informations sur le titre ou la source | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| Plus de 10 `ids` dans la liste des groupes de comptes | 400; `BAD_REQUEST` | Titre `Bad request. Check url, params and headers` ; informations `Max number of ids that can be passed at a time is 10` | &#x200B;1. **Développeur :** comptez toutes les entrées séparées par des virgules, y compris les répétitions, et divisez-les en lots d&#39;au plus 10. 2. **Développeur :** supprimez la pagination et les filtres de la recherche d&#39;ID connus et rapprochez les ID renvoyés. 3. Aucun paramètre d’interface utilisateur d’administrateur, d’auteur ou d’administrateur d’intégration n’est un moyen documenté d’augmenter cette tolérance de lot. |
| La limite de pages dépasse le maximum applicable | 400; `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` ; les informations source peuvent contenir le maximum applicable, tel que `100` ou `10` | &#x200B;1. **Développeur :** omettre `include` non pris en charge et réduire `page[limit]` à 10. 2. **Développeur :** vérifiez qu&#39;une taille sans inclusion plus grande est appropriée pour cette liste et conservez la même taille pendant la poursuite. 3. Aucune modification de l’interface utilisateur de groupe ou d’auteur ne corrige la demande. Demandez à l’**administrateur d’intégration** de coordonner l’assistance uniquement si la petite demande documentée échoue toujours. |
| Décalage ou limite négatif | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers` | &#x200B;1. **Développeur :** utilisez un décalage de 0 ou plus et un format de page positif. 2. **Développeur :** réinitialisez la pagination pour une requête modifiée au lieu de la soustraire d&#39;un curseur ou d&#39;un identifiant. 3. Aucune modification de l’interface utilisateur de l’administrateur, de l’auteur ou de l’administrateur d’intégration n’est requise pour une correction de format numérique. |
| Valeur de requête non entier ou incorrecte | 400 ; la réponse exacte de liaison/validation peut varier | Peut renvoyer `Generic Error. Check your input.` ou un titre au format de requête | &#x200B;1. **Développeur :** envoyez des valeurs de pagination entiers et des formulaires de paramètres de chaîne/Booléen valides. 2. **Développeur :** comparez l&#39;orthographe et le codage avec la table de l&#39;opération et réessayez avec une demande de nettoyage. 3. Il n’existe aucun correctif d’interface utilisateur pour la gestion de groupe ; impliquez l’**administrateur d’intégration** uniquement pour un problème de compte/autorisation identifié séparément. |
| Valeur de tri, d’état ou de lecture seule non prise en charge | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`; les informations identifient le paramètre et ses valeurs autorisées | &#x200B;1. **Développeur :** utilisez uniquement les valeurs et la casse exactes autorisées pour l&#39;opération. 2. **Administrateur :** vérifiez l&#39;état/le caractère modifiable du groupe prévu dans **Utilisateurs > Groupes d&#39;utilisateurs** si vous choisissez un filtre, sans modifier le groupe simplement pour respecter une syntaxe incorrecte. 3. **Développeur :** envoyez une seule valeur prise en charge et retestez ; ne copiez pas les options de tri à partir de l&#39;API utilisateur. |
| Le curseur de recherche ne peut pas continuer | La réponse à l’erreur peut varier ; le mappage exact de curseur incorrect/expiré n’est pas spécifié ici | Inspect affiche le statut et le message réels | &#x200B;1. **Développeur :** utilisez exactement le curseur renvoyé avec le même compte, rôle, requête, tri et format de page. 2. **Développeur :** redémarrez à la première page lorsque cette séquence n&#39;est plus utilisable. Ne décodez pas et n&#39;inventez pas un curseur. 3. Aucune modification de l’interface utilisateur de l’administrateur ou de l’auteur ne répare un curseur mal formé. L’**administrateur d’intégration** peut coordonner la prise en charge d’un échec reproductible avec les détails de la demande biffés. |
| `include` non pris en charge ou tout autre paramètre de requête supplémentaire n&#39;a aucun effet utile | Mai en retourne encore 200 ; aucun rejet constant n’est promis | Aucune extension de ressource associée n’est prise en charge ici | &#x200B;1. **Développeur :** supprimez `include` et d&#39;autres paramètres non publiés. 2. **Développeur :** utilisez le détail du groupe autorisé, la lecture du groupe enfant ou l’API utilisateur associée pour obtenir les informations nécessaires. 3. **Administrateur :** inspectez la composition du groupe uniquement si la lecture prise en charge donne toujours des données inattendues ; ne recherchez pas de bouton d&#39;interface utilisateur qui ajoute un chemin d&#39;inclusion d&#39;API. |

### Erreurs de corps et d’identifiant

| Condition | HTTP et identifiant | Informations sur le titre ou la source | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| Format JSON non valide, corps illisible ou corps incompatible | 400 ; échec du format du corps de la requête | `Invalid format supplied for attributes/body, please check your input payload` | &#x200B;1. **Développeur :** validez la syntaxe JSON et utilisez le corps autonome exact de la méthode. 2. **Développeur :** assurez-vous que le corps a été envoyé, y compris pour le DELETE d&#39;abonnement, et évitez un wrapper de style de ressource `attributes` sur les demandes de création/PUT plates. 3. Aucune modification apportée à l’interface utilisateur Administrateur, Auteur ou Intégration ne corrige la syntaxe JSON. Corrigez le client ou le proxy. |
| Abonnement manquant/nul `data` | 400; `DATA_OBJECT_MISSING` | `Data object missing` | &#x200B;1. **Développeur :** ajoutez la baie `data` de niveau supérieur requise à la demande d&#39;abonnement. 2. **Développeur :** inspectez tout intermédiaire qui dépose un corps de DELETE. 3. L&#39;**administrateur d&#39;intégration** vérifie la propriété de l&#39;infrastructure uniquement si nécessaire ; les paramètres de groupe ou d&#39;auteur ne fournissent pas de corps manquant. |
| L&#39;appartenance `data` n&#39;est pas un tableau | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect` ; informations `Expecting data list` | &#x200B;1. **Développeur :** faites de `data` un tableau d&#39;objets identifiants, même pour un utilisateur. 2. **Développeur :** comparez l&#39;exemple de l&#39;opération et conservez les ID de chaîne. 3. Aucune action de l’administrateur, de l’auteur ou de l’interface utilisateur d’administration d’intégration ne modifie le type JSON requis. |
| L&#39;Identifiant manque de `type` ou de `id` | 400; `INCORRECT_RESOURCE_IDENTIFIER` | `Either type or id is missing. Check your input` | &#x200B;1. **Développeur :** inspectez chaque entrée de baie et fournissez aux deux clés des valeurs de chaîne. 2. **Administrateur :** utilisez **Utilisateurs** pour confirmer l&#39;enregistrement d&#39;utilisateur réel prévu si la source n&#39;a pas d&#39;ID. 3. **Développeur :** remplacez les ID d&#39;espace réservé avant de réessayer ; les adresses électroniques ne sont pas des substituts. |
| Le type d&#39;Identifiant n&#39;est pas `user` | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect` ; les informations source peuvent afficher le type fourni | &#x200B;1. **Développeur :** utilisez `type=user` pour chaque abonnement/identifiant d&#39;utilisateur initial. 2. **Administrateur :** utilisez l&#39;interface utilisateur de règle de groupe prise en charge si l&#39;intention était d&#39;inclure un autre groupe. 3. **Développeur :** n&#39;attribuez pas à nouveau l&#39;étiquette d&#39;un ID de groupe en tant qu&#39;utilisateur pour ignorer la vérification de type. |
| L’ID utilisateur est vide, non numérique, inconnu, provient d’un autre compte ou n’est pas entièrement résoluble | 400; `INVALID_USER_IDS` | `Invalid User IDs.` ; les informations source peuvent être `Invalid userIds`, `Invalid User Ids` ou une liste d&#39;ID | &#x200B;1. **Développeur :** utilisez des chaînes numériques, supprimez les entrées en double et comparez les ID avec le compte correct. 2. **Administrateur :** confirmez chaque utilisateur dans **Utilisateurs** et la population interne/externe prévue ; la création nécessite en outre des utilisateurs ACTIFS. 3. **Administrateur d&#39;intégration :** vérifiez le compte autorisé si tous les ID apparaissent incorrects ; ne créez pas ou ne réactivez pas les utilisateurs sans le processus de cycle de vie approuvé par l&#39;administrateur. |
| ID de groupe incorrect ou identifiant numérique hors plage | Généralement 400 ou une recherche vide/en échec ; la réponse exacte n&#39;est pas uniforme d&#39;une opération à l&#39;autre | Inspect affiche le titre réel et les informations sur la source | &#x200B;1. **Développeur :** utilisez un ID renvoyé par ALM, pas un nom, un type de recherche préfixé, une adresse e-mail ou un UUID. 2. **Administrateur :** localisez le groupe prévu dans **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Développeur :** réessayez la lecture prise en charge correcte. Ne traitez pas un ID incorrect en tant que test d&#39;existence fiable. |
| URL ou méthode HTTP incorrecte | 400 au gestionnaire de requêtes d’API ou une réponse spécifique à la passerelle | Peut renvoyer `Method Not Supported` ou `Invalid Url` | &#x200B;1. **Développeur :** vérifiez l&#39;hôte régional, le préfixe `/primeapi/v2`, le chemin sensible à la casse et la méthode exacte ; la mise à jour du groupe est PUT, pas PATCH. 2. **Développeur :** comparez-les avec la référence du rôle correspondant. 3. Aucune modification de l&#39;interface utilisateur de l&#39;administrateur ou de l&#39;auteur ne crée d&#39;itinéraire non publié ; l&#39;**administrateur d&#39;intégration** vérifie l&#39;infrastructure de routage uniquement pour un problème de proxy configuré distinct. |
| Type d’acceptation ou de contenu non pris en charge | 400 au niveau du gestionnaire de requêtes d’API ; la réponse de la passerelle peut différer | `Unsupported Media Types` | &#x200B;1. **Développeur :** utilisez les en-têtes JSON du fournisseur publié de l&#39;opération. 2. **Développeur :** assurez-vous que Content-Type est inclus pour un DELETE portant le corps ainsi que pour le POST/PUT. 3. Aucune modification de contenu de l’interface utilisateur de l’administrateur ou de l’auteur ne répare un en-tête de type média. N’impliquez l’**administrateur d’intégration** que si une passerelle le réécrit. |

### Erreurs de création

| Condition | HTTP et identifiant | Titre ou informations source exactes | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| Nom manquant ou vide lors de la création | 400; `MISSING_PARAM` | `Missing Param`; `name is required to create a user group` | &#x200B;1. **Développeur :** fournissez un `name` de niveau supérieur non vide. 2. **Administrateur :** approuvez le nom du groupe et l’audience dans **Utilisateurs > Groupes d’utilisateurs**. 3. **Développeur :** renvoie le corps corrigé ; un changement de rôle ne fournit pas de valeur manquante. |
| Utilisateurs initiaux manquants ou vides | 400; `MISSING_PARAM` | `Missing Param`; `At least one user must be provided to create a user group` | &#x200B;1. **Développeur :** fournissez une liste `data` de niveau supérieur non vide. 2. **Administrateur :** choisissez au moins un utilisateur de même compte ACTIF approuvé dans **Utilisateurs**. 3. **Développeur :** envoyez l&#39;ID numérique réel et conservez les autres conditions préalables à la création. |
| Plus de 100 utilisateurs initiaux | 400; `USERGROUP_USERS_MAX_LIMIT_EXCEEDED` | `Maximum 100 users can be added while creating a user group` | &#x200B;1. **Développeur :** créez avec 1 à 100 utilisateurs initiaux éligibles distincts. 2. **Administrateur :** passez en revue l&#39;audience complète prévue et les règles dépendantes. 3. **Développeur :** ajoutez d&#39;autres utilisateurs via des demandes d&#39;abonnement prises en charge confirmées séparément ; ne supposez pas une transaction atomique entre les lots de création et suivants. |
| Les utilisateurs initiaux ne sont pas tous ACTIFS, avec le même compte et distincts | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; `One or more user IDs do not belong to this account or not in an active state` | &#x200B;1. **Développeur :** supprimez les doublons et confirmez le compte associé à chaque ID. 2. **Administrateur :** vérifiez l’état et l’identité des utilisateurs dans **Utilisateurs** ; résolvez les problèmes de cycle de vie légitimes via le processus approuvé. 3. **Développeur :** renvoyez uniquement les ID éligibles. Ne déduisez pas que la même règle ACTIVE uniquement s&#39;applique à chaque opération de suppression. |
| Le compte a atteint la limite active de création de groupes personnalisés | Erreur renvoyée par la création ; l’enveloppe/le message public exact peut varier | Limite vérifiée : 15 000 groupes personnalisés actifs | &#x200B;1. **Administrateur :** passez en revue les groupes personnalisés dans **Utilisateurs > Groupes d&#39;utilisateurs** et déterminez si un public existant peut être réutilisé. 2. **Administrateur :** examinez les dépendances avant de supprimer un groupe inutilisé ; ne supprimez pas les groupes simplement pour réessayer sans approbation. 3. **Administrateur d&#39;intégration :** coordonne la prise en charge si le compte nécessite une capacité supplémentaire ou si le nombre affiché n&#39;est pas clair. |
| Le groupe créé ne peut pas être renvoyé | 400 ; `ERROR_GENERIC` pour l&#39;échec spécifique | `Error`; `Failed to create user group` | &#x200B;1. **Développeur :** conservez la réponse et vérifiez si la création s&#39;est déjà produite avant de réessayer. 2. **Administrateur :** vérifiez **Utilisateurs > Groupes d’utilisateurs** et les utilisateurs initiaux prévus. 3. **Administrateur d&#39;intégration :** coordonne l&#39;assistance avec les détails de la demande biffés si le résultat reste inconnu. Ne supposez pas que cette erreur prouve que rien n&#39;a été créé. |

### Erreurs d’existence et d’état du groupe

| Condition | HTTP et identifiant | Titre ou informations source exactes | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| Groupe manquant lors de la lecture détaillée | 400; `OBJECT_DOESNT_EXIST` | `Object doesn't exist` ; les informations source peuvent contenir l&#39;ID demandé | &#x200B;1. **Développeur :** vérifiez l&#39;ID exact, l&#39;hôte régional et le compte. 2. **Administrateur :** localisez le groupe et son état dans **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Administrateur d&#39;intégration :** vérifiez l&#39;autorisation du compte si le groupe existe ailleurs ; ne réinterprétez pas l&#39;ID d&#39;un autre compte comme accessible. |
| Groupe manquant dans le PUT ou le DELETE de groupe | 400 ; `OBJECT_DOESNT_EXIST`, également utilisable comme ID d&#39;erreur | `Object doesn't exist`; `UserGroup Id provided is invalid` | &#x200B;1. **Développeur :** vérifiez l&#39;ID de groupe de chemins avec une lecture autorisée. 2. **Administrateur :** confirmez le groupe dans **Utilisateurs > Groupes d&#39;utilisateurs** et s&#39;il a été supprimé ou remplacé. 3. **Développeur :** utilisez la cible existante correcte ; ne réessayez pas les mutations avec un ID non confirmé. |
| Groupe manquant sur une écriture d&#39;abonnement | 400 ; `OBJECT_DOESNT_EXIST`, également utilisable comme ID d&#39;erreur | `Object doesn't exist`; `UserGroup id incorrect` | &#x200B;1. **Développeur :** confirmez l&#39;ID de groupe séparément et maintenez les identifiants de l&#39;utilisateur distincts. 2. **Administrateur :** inspectez **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Administrateur d&#39;intégration :** confirmez le compte prévu si l&#39;ID est valide dans un autre contexte ; un jeton d&#39;élève ne peut pas accorder l&#39;accès à l&#39;abonnement administrateur. |
| Parent manquant/non valide pour la liste de groupes enfants | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers`; `Invalid userGroupId` | &#x200B;1. **Développeur :** fournissez l&#39;ID du groupe parent, pas un ID utilisateur. 2. **Administrateur :** confirmez la composition parente et prévue dans **Utilisateurs > Groupes d’utilisateurs**. 3. **Développeur :** réessayez une lecture propre de groupe d&#39;enfants ; un parent existant sans enfant peut légitimement renvoyer une liste vide. |
| Le groupe est supprimé | 400 ; `ERROR_GENERIC` avec `errorId=DELETED_USERGROUP` | `Error`; `UserGroup is in Deleted state` | &#x200B;1. **Développeur :** arrêtez la mutation et lisez l&#39;état actuel du groupe. 2. **Administrateur :** vérifiez si le groupe a été supprimé intentionnellement et choisissez un public actif approuvé si nécessaire. 3. **Développeur :** ne répétez pas le DELETE de groupe et n&#39;inventez pas un corps de restauration `state=Active`. Aucune API de restauration n&#39;est publiée ici. |
| Groupe en lecture seule | 400 ; `ERROR_GENERIC` avec `errorId=READ_ONLY_USERGROUP` | `Error`; `UserGroup is read only` | &#x200B;1. **Développeur :** confirmez `readOnly` et arrêtez la mutation. 2. **Administrateur :** inspectez **Utilisateurs > Groupes d&#39;utilisateurs** et utilisez un groupe personnalisé modifiable ou le workflow d&#39;attributs en amont pris en charge. 3. **Développeur :** n&#39;envoyez pas `readOnly=false` et ne demandez pas à un auteur de remplacer la propriété du groupe. |
| Le type de groupe n’est pas pris en charge pour la mise à jour ou la suppression des métadonnées | 400; `BAD_REQUEST` | `Only user groups of type HIGHER can be updated or deleted` | &#x200B;1. **Développeur :** traitez ceci comme la restriction de groupe personnalisé pris en charge et non comme un champ accessible en écriture. 2. **Administrateur :** choisissez le groupe personnalisé modifiable approprié dans **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Développeur :** n&#39;envoyez pas de modification de type/critère non documentée pour convertir le groupe. |
| Le mot de PUT contient une valeur non nulle `data`, y compris un tableau vide | 400; `BAD_REQUEST` | `User addition or removal is not allowed in update. Use the dedicated add/remove users endpoints.` | &#x200B;1. **Développeur :** supprimez `data` du corps du PUT et conservez uniquement les champs de métadonnées pris en charge. 2. **Administrateur :** confirmez si l&#39;intention réelle est un changement de nom/description ou un changement d&#39;appartenance direct. 3. **Développeur :** utilisez la demande d’abonnement dédiée correspondante avec ses propres vérifications et confirmation. |
| Le mot de PUT fournit un champ vide `name` | 400; `BAD_REQUEST` | `name cannot be blank when provided` | &#x200B;1. **Développeur :** fournissez un nom non vide ou omettez-le lors de la modification de la description uniquement. 2. **Administrateur :** confirmez le nom du groupe approuvé dans **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Développeur :** lisez le résultat stocké après la demande corrigée. |
| Impossible de renvoyer le groupe mis à jour | 400 ; `ERROR_GENERIC` pour l&#39;échec spécifique | `Error`; `Failed to update user group` | &#x200B;1. **Développeur :** lisez les détails du groupe actuel avant de réessayer. 2. **Administrateur :** inspectez le nom actuel du groupe, sa description, son état et toute modification en cours. 3. **Administrateur d&#39;intégration :** coordonne la prise en charge d&#39;une divergence non résolue avec une demande biffée ; ne supposez pas qu&#39;une erreur renvoyée ait annulé chaque modification. |

### Erreurs d’abonnement

| Condition | HTTP et identifiant | Titre ou informations source exactes | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| La liste d&#39;appartenance `data` est vide | 400 ; `MISSING_PARAM` avec `errorId=EMPTY_USER_IDS` | `Missing Param`; `UserIds empty` | &#x200B;1. **Développeur :** fournissez au moins un identifiant utilisateur valide. 2. **Administrateur :** confirmez les utilisateurs prévus et l’action d’abonnement direct dans **Utilisateurs > Groupes d’utilisateurs**. 3. **Développeur :** n&#39;utilisez pas un tableau vide comme demande pour effacer le groupe. |
| L’ajout synchrone inclut un utilisateur déjà inclus directement | 400; `INVALID_EXISTENT_USERIDS` | `User Id already Exists` ; les informations source peuvent répertorier les ID | &#x200B;1. **Développeur :** recherchez une demande antérieure terminée, un lot en double ou un délai d&#39;expiration ambigu. 2. **Administrateur :** inspectez les inclusions directes dans **Utilisateurs > Groupes d&#39;utilisateurs**, pas seulement le nombre effectif. 3. **Développeur :** réconciliez le résultat souhaité et envoyez uniquement les nouveaux ajouts nécessaires. |
| L’ajout inclut un utilisateur supprimé | 400; `INVALID_UNPORCESSABLE_USER` | `Deleted Users can not be processed.` ; les informations source peuvent répertorier les ID | &#x200B;1. **Développeur :** supprimez les ID rejetés de l&#39;ajout prévu. 2. **Administrateur :** vérifiez l&#39;état de chaque utilisateur dans **Utilisateurs** et suivez le processus de cycle de vie approuvé si une réactivation légitime est nécessaire. 3. **Développeur :** réessayez uniquement après confirmation de l’éligibilité ; un auteur ne peut pas remplacer une vérification des utilisateurs supprimés. |
| La suppression synchrone cible un utilisateur absent des inclusions directes | 400; `USERS_NOT_EXIST_IN_GROUP` | `Users do not belong to the Usergroup` ; les informations source peuvent répertorier les ID | &#x200B;1. **Développeur :** comparez les ID demandés avec les suppressions directes prévues et toute demande réussie antérieure. 2. **Administrateur :** inspectez les groupes inclus et les exclusions dans **Utilisateurs > Groupes d&#39;utilisateurs** ; un membre effectif peut être hérité. 3. **Administrateur/Développeur :** utilisez la modification de règle prise en charge appropriée ou la demande de suppression directe corrigée ; ne supprimez pas l&#39;appartenance héritée de manière répétée. |
| La suppression synchrone laisserait un groupe en accès direct vide | 400 ; `PARAM_NOT_AS_EXPECTED` avec `errorId=USERGROUP_CANNOT_BE_EMPTY` | `Param not as expected`; `Group should have atleast one user` | &#x200B;1. **Développeur :** arrêtez-vous et inspectez les utilisateurs finaux directs/groupes inclus prévus. 2. **Administrateur :** conservez une audience non vide approuvée ou passez en revue le workflow distinct de suppression de groupe si le groupe n&#39;est plus nécessaire. 3. **Développeur :** n&#39;ajoutez pas de membre de production factice ou ne supposez pas que l&#39;itinéraire asynchrone lève la restriction d&#39;état final. |
| L’adhésion effective diffère d’un changement réussi par inclusion directe | Peut correspondre à un succès 204/200, pas nécessairement une erreur d’API | Les règles du groupe inclus, les exclusions ou un résultat ultérieur non confirmé peuvent expliquer la différence | &#x200B;1. **Développeur :** vérifiez l&#39;utilisateur exact via une lecture d&#39;abonnement complète prise en charge, et pas seulement `userCount`. 2. **Administrateur :** inspectez les inclusions directes, les groupes inclus et les exclusions dans **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Développeur :** réconciliez l&#39;audience prévue basée sur des règles ; ne remplacez pas des critères non liés et ne répétez pas les écritures à l&#39;aveugle. |

### Erreurs de validation de la demande asynchrone

Les échecs de validation immédiats sont différents des résultats de webhook ultérieurs. En cas d’échec ambigu du transport ou de l’envoi, ne supposez pas que rien n’a été mis en file d’attente.

| Condition | HTTP et identifiant | Titre ou informations source exactes | Dépannage et propriétaire ordonnés |
| --- | --- | --- | --- |
| Le tableau d&#39;identifiants asynchrone est trop grand | 400 ; `BAD_REQUEST`, potentiellement avec `errorId=BAD_REQUEST` | `Bad request. Check url, params and headers`; `Model size exceeded` | &#x200B;1. **Développeur :** divisé en lots d&#39;au plus 20 ID utilisateur distincts. 2. **Développeur :** donnez à chaque lot planifié son propre enregistrement de corrélation et conservez le contexte du groupe/de l&#39;action. 3. Aucun paramètre de groupe Administrateur ou Auteur n&#39;augmente la taille de la demande documentée. L&#39;**Administrateur d&#39;intégration** coordonne les questions de limite de service. |
| Trop d’entrées de métadonnées | 400 ; `BAD_REQUEST`, potentiellement avec `errorId=BAD_REQUEST` | `Metadata counts exceeded` | &#x200B;1. **Développeur :** réduisez les métadonnées à 50 entrées au maximum, y compris votre clé de corrélation. 2. **Développeur :** conservez uniquement les chaînes non sensibles concises nécessaires pour correspondre au rappel. 3. Aucune modification de l&#39;interface utilisateur du groupe ou de l&#39;auteur n&#39;est requise ; l&#39;**administrateur d&#39;intégration** vérifie les questions de service spécifiques au compte uniquement si une petite demande valide échoue. |
| La longueur de clé/valeur combinée des métadonnées est trop grande | 400 ; `BAD_REQUEST`, potentiellement avec `errorId=BAD_REQUEST` | `Metadata size exceeded` | &#x200B;1. **Développeur :** réduisez la somme de toutes les longueurs de clé et de valeur à au plus 1 000 caractères, avec une marge. 2. **Développeur :** stockez les enregistrements sources volumineux dans votre propre système et envoyez une référence courte. 3. Ne placez pas d’informations d’identification dans les métadonnées ; aucune modification de l’interface utilisateur de l’administrateur ou de l’auteur ne répare une payload surdimensionnée. |
| Les métadonnées ont des valeurs nulles/non prises en charge ou ne conservent pas les types prévus | Peut renvoyer 400, être ignoré dans des formes non prises en charge ou être normalisé | Aucun identifiant d’erreur unique n’est promis pour chaque problème de forme de métadonnées | &#x200B;1. **Développeur :** envoyez un objet avec des valeurs de chaîne non nulles et une chaîne non vide `event_id` si vous la fournissez. 2. **Développeur :** comparez l’ID immédiatement renvoyé et la demande reprise au lieu d’assumer la conservation JSON octet pour octet. 3. Aucune modification de l&#39;interface utilisateur de groupe ne corrige la forme de données ; l&#39;**administrateur d&#39;intégration** vérifie la configuration de rappel uniquement pour un problème de remise distinct. |
| Échec de l’envoi ou expiration du délai | La défaillance spécifique de l&#39;API peut être 400 ; `ERROR_INTERNAL` | `An internal error occurred`; `Failed to call API` | &#x200B;1. **Développeur :** conservez l&#39;ID de corrélation prévu et vérifiez si un résultat ou une modification d&#39;appartenance existe déjà. 2. **Administrateur d&#39;intégration :** vérifiez la connectivité écouteur/service et coordonnez la prise en charge à l&#39;aide des détails biffés. 3. **Développeur :** décidez de réessayer uniquement après avoir réconcilié le résultat incertain. Le mot interne ne signifie pas en soi HTTP 500 ou répétition sécurisée. |

Les erreurs de corps partagé, d’ID utilisateur et d’état de groupe s’appliquent également aux deux méthodes asynchrones. Les noms de validation et les erreurs peuvent apparaître avant la vérification de la taille, de sorte qu’un lot volumineux et mal formé n’a pas besoin d’échouer en premier avec un message de taille.

### Échecs d’achèvement asynchrones

Voici les problèmes d’achèvement signalés après l’acceptation. Il ne s&#39;agit pas de l&#39;état HTTP de la demande d&#39;origine. Un échec d&#39;achèvement signale `data.status` comme `FAILURE`, avec l&#39;identifiant dans `data.error.errorCode` et le texte dans `data.error.description` (voir [Clés de rappel exactes](#exact-callback-keys)). Traiter le statut réel et les détails renvoyés.

| Problème d’achèvement | Identifiant/message possible | Dépannage et propriétaire ordonnés |
| --- | --- | --- |
| Le groupe n’est pas disponible pendant le traitement | `USER_GROUP_NOT_FOUND` / `User group not found` | &#x200B;1. **Développeur :** faire correspondre l&#39;achèvement au groupe/lot d&#39;actions stocké. 2. **Administrateur :** vérifiez si le groupe a été supprimé ou si la cible était incorrecte dans **Utilisateurs > Groupes d&#39;utilisateurs**. 3. **Développeur :** choisissez une cible existante approuvée avant de soumettre à nouveau ; ne remplacez pas un autre groupe automatiquement. |
| Le groupe a été supprimé | `USER_GROUP_DELETED` / `User group is deleted` | &#x200B;1. **Développeur :** arrêtez les actions dépendantes pour le lot en échec. 2. **Administrateur :** confirmez le cycle de vie prévu du groupe et choisissez un public actif approuvé si nécessaire. 3. **Développeur :** ne réessayez pas d&#39;écrire dans le groupe Supprimé ni d&#39;inventer un corps de restauration. |
| Le groupe est en lecture seule pendant le traitement | `USER_GROUP_READ_ONLY` / `User group is read only` | &#x200B;1. **Développeur :** enregistre l&#39;échec sans considérer l&#39;envoi comme une réussite. 2. **Administrateur :** inspectez le groupe dans **Utilisateurs > Groupes d&#39;utilisateurs** et sélectionnez une audience modifiable prise en charge. 3. **Développeur :** renvoyez-le uniquement après que la cible est appropriée. Un auteur ne peut pas accorder le caractère modifiable. |
| La suppression laisserait un groupe vide en lecture seule | `GROUP_CANNOT_BE_EMPTY` / `Group cannot be empty` | &#x200B;1. **Développeur :** réconciliez les utilisateurs finaux prévus et les groupes inclus. 2. **Administrateur :** approuvez une audience non vide ou une décision de suppression de groupe distincte. 3. **Développeur :** modifiez l&#39;opération planifiée ; ne comptez pas sur l&#39;acceptation pour contourner la vérification de l&#39;état final. |
| La mise à jour ne s&#39;est pas terminée | `UPDATE_FAILED` / `Update failed` | &#x200B;1. **Développeur :** conservez la demande et le résultat réel et vérifiez l&#39;abonnement actuel. 2. **Administrateur :** vérifiez le groupe et les modifications simultanées. 3. **Administrateur d&#39;intégration :** coordonne la prise en charge si le résultat n&#39;est pas clair ; réessayez uniquement après la réconciliation. |
| Erreur de traitement | `INTERNAL_ERROR` ; les détails annexes peuvent varier | &#x200B;1. **Développeur :** enregistrez le statut/les détails réels et inspectez l&#39;abonnement actuel avant de répéter la demande. 2. **Administrateur d&#39;intégration :** vérifiez le problème de rappel et de service avec l&#39;assistance à l&#39;aide des données biffées. 3. **Administrateur :** confirmez l&#39;état du groupe et le public visé ; ne modifiez pas les règles de groupe non liées simplement pour supprimer une défaillance technique. |
| Aucun rappel d&#39;achèvement ou corrélation introuvable | Aucun résultat terminé établi | &#x200B;1. **Développeur :** vérifiez les enregistrements `event_id` immédiats enregistrés, le nom de l&#39;événement, le compte et le rappel pour chaque événement. 2. **Administrateur d’intégration :** vérifiez les **webhooks**, la sélection des déclencheurs, l’état d’activation, l’authentification, l’URL cible et les **webhooks de test**. 3. **Administrateur/Développeur :** confirmez l&#39;appartenance et réconciliez le résultat inconnu avant de réessayer ; un test de connectivité n&#39;est pas un résultat de lot. |

### Erreurs de service, d’aval et de passerelle

| Condition | HTTP et gestion des messages | Dépannage et propriétaire ordonnés |
| --- | --- | --- |
| Autre erreur de requête interne ou en aval | Certaines échecs de couche API `ERROR_INTERNAL` / `ERROR_OTHER` sont au nombre de 400 avec `An internal error occurred` ; la traduction en aval exacte peut varier | &#x200B;1. **Développeur :** inspectez le statut/titre réel, conservez l&#39;opération prévue et l&#39;état de lecture avant de répéter une écriture. 2. **Administrateur :** vérifiez l&#39;état du groupe/utilisateur concerné et si un autre processus de compte approuvé est en cours d&#39;exécution. 3. **Administrateur d’intégration :** coordonnez la prise en charge si une demande minimale valide continue d’échouer ; fournissez des détails biffés, pas des jetons ou des diagnostics contenant des informations personnelles. |
| Limitation | Une passerelle peut renvoyer 429 ; l&#39;enveloppe d&#39;erreur spécifique à cette famille n&#39;est pas promise | &#x200B;1. **Développeur :** respectez la fonctionnalité Réessayer après lorsqu&#39;elle est fournie, réduisez la simultanéité et utilisez une limitation d&#39;arrière-plan pour les tentatives appropriées. 2. **Administrateur d&#39;intégration :** passez en revue le trafic d&#39;applications agrégé et les taux publiés par opération. 3. **Développeur :** réconciliez une écriture incertaine avant de la retenter ; aucun paramètre d&#39;interface utilisateur de groupe ou d&#39;auteur ne supprime les limites de débit. |
| État de la passerelle, de la méthode, du type de support ou du service en amont en dehors des erreurs d’API répertoriées | Les passerelles peuvent renvoyer 403, 404, 405, 406, 415, 5xx ou un corps différent | &#x200B;1. **Développeur :** vérifiez l&#39;hôte, la méthode, le chemin d&#39;accès, les en-têtes et les identifiants de requête sans consigner les secrets. 2. **Administrateur d&#39;intégration :** recherchez les autorisations, la stratégie de passerelle ou la disponibilité du service comme indiqué par la réponse réelle. 3. **Administrateur/Auteur :** vérifiez la configuration du groupe ou du contenu uniquement lorsque l&#39;erreur identifie cette ressource. N&#39;utilisez pas les modifications de l&#39;interface utilisateur comme réparation universelle. |
| HTTP 200 avec résultats ou avertissements partiels/vides | Inspect `data`, ID demandés ou renvoyés, suite et `meta.errors` le cas échéant | &#x200B;1. **Développeur :** ne supposez pas que chaque ID ou champ demandé a été renvoyé ; rapprochez la réponse complète. 2. **Administrateur :** confirmez le groupe/utilisateur/catalogue prévu indépendamment dans l&#39;interface utilisateur correspondante. 3. **Développeur :** ne répétez que la lecture autorisée nécessaire ou répartissez une divergence reproductible ; une liste vide n&#39;est pas une preuve d&#39;entrée valide ou aucune donnée de compte. |

## Notes d’utilisation importantes

- **Choisissez délibérément le rôle effectif.** Un élève ne peut répertorier que ses propres groupes via l’opération d’élève prise en charge. L&#39;accès administrateur ne fait pas du filtre d&#39;annonce réservé aux élèves un paramètre d&#39;administration.
- **Traitez l’abonnement direct et effectif séparément.** Un utilisateur peut apparaître dans un groupe inclus et une exclusion peut affecter le public final. L’ajout/suppression direct de corps n’est pas un éditeur de critères complet.
- **N&#39;utilisez pas de modèles de réponse comme corps d&#39;écriture.** La création et le PUT utilisent des champs de nom/description plats ; l’appartenance utilise un wrapper de tableau d’identifiant utilisateur. Un ID de groupe n’est pas un ID utilisateur.
- **Ne déduisez pas une taille de groupe maximale à partir d&#39;une limite de demande.** La limite de création de 100 utilisateurs, la taille de lot asynchrone de 20 utilisateurs, la limite de recherche de 10 ID et les formats de page de lecture ont des objectifs différents.
- **Séparer les recherches d’ID connus des filtres.** Les filtres peuvent être contournés avec `ids` ; une combinaison de requêtes n&#39;est pas une règle fiable de sélection de données ou d&#39;autorisation.
- **Vérifiez la réponse qui est réellement arrivée.** Un groupe créé utilise 201 ; les trois opérations sans contenu synchrones utilisent 204 ; une soumission asynchrone utilise 200 avec `event_id`. N’avez pas besoin d’une ressource JSON dans une réponse sans contenu.
- **Un titre d&#39;erreur n&#39;est pas une classe HTTP.** HTTP 400 représente plusieurs échecs de couche API avec un titre d’erreur interne. Certains objets manquants renvoient également 400, et non 404.
- **Aucun graphe d&#39;inclusion n&#39;existe ici.** Les relations manquantes ne prouvent pas l&#39;absence de membres. Utilisez les lectures séparées prises en charge, pas les chemins d’inclusion inventés ou la pluralisation de ressources génériques.
- **Ne transformez pas la recherche en garantie d&#39;unicité.** Lisez les détails du groupe sélectionné et confirmez qu’il convient. La sémantique exacte de correspondance de noms et la stratégie de nom dupliqué ne sont pas garanties par ce guide.
- **Un curseur est un contexte de continuation temporaire.** Ne le conservez pas comme point de contrôle de synchronisation durable. Les listes de groupes ne sont pas un flux de suppression/modification ou un instantané atomique.
- **Utilisez la corrélation asynchrone avec précaution.** Conserver `event_id` et corréler chaque événement de rappel. Ne supposez pas que la réutilisation d&#39;une valeur d&#39;appelant empêche la soumission en double ou qu&#39;un horodatage indique une échéance de traitement.
- **Coordonner les modifications apportées au même groupe.** Évitez les écritures superposées non suivies ou un mélange de modifications de l’interface utilisateur et de l’API que votre application ne peut pas rapprocher. Ces opérations ne documentent pas un jeton de simultanéité client ou une transaction à plusieurs demandes.
- **Vérifiez séparément l’accès à l’apprentissage en aval.** L’appartenance à un groupe, le partage de catalogues, l’activation de catalogues, les recommandations, la publication de formations et l’inscription sont des configurations distinctes.
- **Conservez les limites de sécurité dans votre intégration.** ID de groupe Protect, données de membre, jetons, authentification de rappel et journaux. Un champ de réponse ou un filtre sélectionné n’est pas une limite d’autorisation.

## Création de workflows communs

### Créer une audience personnalisée et la confirmer

1. **Administrateur :** approuvez le public et choisissez les utilisateurs initiaux éligibles dans le compte. Vérifiez qu’il n’existe pas déjà un groupe personnalisé approprié.
2. **Développeur :** soumettez le corps de création plat avec 1 à 100 ID utilisateur ACTIFS distincts, à l’aide d’un jeton `admin:write` autorisé.
3. Enregistrer l&#39;ID de groupe de la réponse 201 et lire les détails du groupe avec `admin:read`.
4. Confirmez les métadonnées stockées et les membres effectifs. Si la description a été omise/vide, inspectez le système de secours stocké plutôt que de supposer qu&#39;il est resté absent.
5. Ajoutez d’autres utilisateurs directs via le workflow d’abonnement pris en charge, en confirmant chaque demande ou lot. Ne partez pas du principe que le groupe initial et les écritures suivantes constituent une seule transaction.
6. **Administrateur :** configurez séparément le partage de catalogue, la recommandation, l&#39;affectation ou tout autre workflow dépendant requis.

### Réconcilier un public externe

1. **Développeur :** définissez le système propriétaire de la liste d&#39;utilisateurs directs prévue. Ne présumez pas que chaque membre effectif est un membre direct que votre intégration doit supprimer.
2. **Administrateur :** inspectez les inclusions et exclusions basées sur des groupes et convenez de la façon dont elles interagissent avec le public du système externe.
3. Lisez les données de compte/utilisateur/groupe nécessaires avec l’autorisation appropriée, en suivant toutes les pages. Mappez les identités externes aux ID utilisateur numériques ALM réels.
4. Séparer les ajouts directs prévus des retraits directs. Vérifiez l’éligibilité des utilisateurs, le caractère modifiable des groupes et la dernière condition non vide avant de modifier quoi que ce soit.
5. Utilisez de petites demandes synchrones pour un flux interactif approuvé, ou soumettez des lots asynchrones d’au plus 20 utilisateurs avec des enregistrements de corrélation distincts.
6. Suivez indépendamment les pannes. Confirmez l’abonnement effectif final après le traitement au lieu de le déduire d’un nombre soumis.
7. Recherchez l’appartenance inattendue héritée ou exclue avec l’administrateur. Ne remplacez pas les critères sans rapport et n&#39;utilisez pas un curseur de recherche enregistré comme point de départ de la synchronisation suivante.

### Modification d’un nom de groupe sans modification de l’appartenance

1. **Administrateur :** confirmez le groupe personnalisé modifiable exact et le nouveau nom/la nouvelle description approuvés.
2. **Développeur :** lisez le groupe actif, puis envoyez un PUT avec uniquement les champs plats pris en charge prévus. Omettre `data` entièrement.
3. Vérifiez l’ID de groupe renvoyé et lisez à nouveau les détails. Confirmez les valeurs stockées plutôt que de vous fier uniquement à un statut 200.
4. Ne modifiez pas l’abonnement direct, les groupes inclus, les exclusions et le cycle de vie du groupe. Une description vide n’est pas une opération claire documentée.

### Rechercher le catalogue ou la recommandation manquant d’un élève

1. **Développeur :** confirmez le jeton de l’élève et utilisez son propre ID pour la lecture de l’abonnement. N’utilisez pas de jeton d’élève partagé pour une autre personne.
2. **Administrateur :** vérifiez l&#39;élève et l&#39;abonnement effectif dans **Utilisateurs > Groupes d&#39;utilisateurs**, y compris les inclusions et les exclusions.
3. Pour accéder au catalogue, cochez **Catalogues > Catalogue sélectionné > Partager en interne**, les groupes cibles et l’activation du catalogue. Un résultat de groupe seul n’accorde pas l’accès au catalogue.
4. Pour obtenir des recommandations, consultez **Annonces**, le paramètre Audience de la recommandation, publication/planning et affichage du nom de groupe. Le filtre réservé à l&#39;annonce de l&#39;élève n&#39;est pas une liste de tous les publics d&#39;annonces.
5. **Auteur ou administrateur propriétaire du contenu :** vérifiez la publication/disponibilité de la formation uniquement lorsque le problème en aval identifie le contenu. La propriété du contenu n’accorde pas d’autorisations de modification de groupe.
6. Testez à nouveau la vue de l’élève appropriée. Ne modifiez pas l’appartenance à un groupe simplement pour contourner un jeton non valide, un ID utilisateur incorrect ou une requête non prise en charge.

### Retrait d’un public géré par l’intégration

1. **Développeur :** arrêtez les nouvelles écritures automatisées vers le groupe prévu et réconciliez les lots asynchrones en attente avant un changement de cycle de vie.
2. **Administrateur :** passez en revue les dépendances de catalogue, de recommandation, d&#39;affectation et de rapport et décidez si le groupe doit être supprimé.
3. Lisez les détails du groupe pour confirmer que la cible est un groupe personnalisé modifiable et qu’elle n’est pas déjà supprimée.
4. Soumettez le DELETE de groupe pris en charge sans corps et traitez un 204 comme un succès sans analyse JSON.
5. Confirmez l’état du groupe via une lecture autorisée et mettez à jour vos propres enregistrements. Ne tenez pas pour acquis que les enregistrements d’utilisateur ont été supprimés, que les inscriptions précédentes ont été annulées ou qu’un point de terminaison de restauration existe.
6. Si le résultat était incertain, inspectez l’état avant de réessayer. Une suppression répétée peut renvoyer une erreur de groupe Supprimé.

## Préparation pour le lancement

Utiliser un compte rendu de test et un petit ensemble de dossiers de test approuvés. Les exemples d&#39;ID de ce guide ne sont pas de véritables installations de test.

| Vérifier | Propriétaire | Critère d’achèvement |
| --- | --- | --- |
| Région et autorisation correctes | Administrateur/Développeur d’intégration | Les hôtes d’autorisation et d’API correspondent au compte ; les jetons sont protégés |
| Séparation élève/administrateur | Développeur | La lecture automatique par l’élève fonctionne pour l’utilisateur connecté ; les opérations d’élève non prises en charge ne sont pas proposées |
| Demandes de lecture | Développeur/Administrateur | Les listes de comptes, les détails, la recherche, les groupes enfants et les groupes d’utilisateurs sont interprétés comme leurs propres formes de ressources |
| Pagination et filtres | Développeur | Les flux de curseur de décalage et de recherche ordinaires sont traités séparément ; les recherches d&#39;ID ne reposent pas sur des filtres ; l&#39;exception d&#39;annonce de l&#39;élève est traitée séparément |
| Corps de création plat | Développeur/Administrateur | Un groupe personnalisé de test est créé avec les utilisateurs initiaux éligibles, l’ID renvoyé est enregistré et les valeurs stockées sont confirmées |
| comportement du PUT | Développeur/Administrateur | Le nom/la description sont lus ; les données d’abonnement ne sont pas envoyées ; les valeurs nulles/vides ne sont pas utilisées comme garantie de compensation |
| abonnement synchrone | Développeur/Administrateur | Les résultats d’ajout/de suppression sont confirmés, y compris les cas déjà directs, hérités, exclus et de dernier utilisateur. |
| Envoi asynchrone | Développeur | Chaque lot reste dans les limites utilisateur/métadonnées et est stocké avec son propre enregistrement de groupe/action/corrélation |
| Achèvement asynchrone | Administrateur/Développeur d’intégration | Les rappels d’ajout et de suppression réels sont mis en correspondance, les statuts traités et l’abonnement prévu confirmé |
| Résultats inconnus et répétitions | Développeur | Les dépassements de délai, les rappels répétés, les résultats manquants et les écritures ambiguës ne produisent pas de nouvelle soumission en aveugle |
| Erreur de présentation | Développeur | L’application accepte différentes enveloppes d’erreur, conserve les titres/identifiants utiles et n’expose pas aux données de diagnostic ou personnelles |
| Suppression de groupe | Administrateur/Développeur | La suppression de test approuvée ne renvoie aucun contenu et est confirmée séparément du cycle de vie de l’utilisateur ou de l’inscription |
| Workflows dépendants | Administrateur/Auteur, le cas échéant | Le partage de catalogue, les annonces et les prérequis de contenu sont vérifiés indépendamment |
| Contrôle de la circulation | Administrateur/Développeur d’intégration | Les taux d’opération publiés et les réponses de service observées sont respectés sans supposer des points d’entrée non répertoriés illimités |

Avant de modifier la production, documentez qui est propriétaire des règles de groupe, quel système est propriétaire de l’appartenance directe, qui peut approuver la suppression et comment l’équipe résoudra un lot soumis avec un résultat inconnu. Ces opérations ne permettent pas d&#39;établir l&#39;atomicité de plusieurs demandes, la livraison en une seule fois, la garantie du temps d&#39;exécution ou la capacité illimitée de traitement par lots/exportation.

## FAQ

**Un élève peut-il créer ou modifier son propre groupe ?**
Aucune opération de cette balise ne fournit cette fonctionnalité. L&#39;opération de l&#39;élève est `GET /users/{userId}/userGroups` pour l&#39;ID de l&#39;élève authentifié. La création, les mises à jour de métadonnées, les modifications d’appartenance, la suppression de groupes, la liste de comptes, les détails, la recherche et les lectures de groupes enfants sont des opérations d’administrateur ici.

**L’accès administrateur inclut-il le filtre d’annonce de l’élève ?**
Pas en tant que paramètre d’administration publié. `filter.announcedGroupsOnly` est réservé aux élèves et sa signification est spécifique aux annonces de recommandation éligibles. Ne l’ajoutez pas à une demande d’administration en attente de la vue de l’élève.

**Puis-je créer un groupe vide ou en créer un à l’aide d’un seul nom ?**
Pas par cette opération de création. Envoyez un nom non vide et 1 à 100 utilisateurs de même compte ACTIFS distincts. Le workflow complet de création basé sur des règles de l’interface utilisateur d’administration est différent de l’organisme public limité illustré ici.

**Un groupe est-il limité à 100 membres ?**
La limite de 100 utilisateurs s’applique à la demande de création initiale. Elle n’établit pas de taille de groupe maximale permanente. La limite de demande asynchrone est fixée séparément à 20 utilisateurs par lot, et aucun plafond d’abonnement synchrone n’est spécifié ici.

**Pourquoi la création renvoie-t-elle 201 lorsque la référence indique 200 ?**
La création utilise 201 Créé. Gérer sa ressource de groupe renvoyée et enregistrer l’ID de groupe réel. La suppression de groupe synchrone et l&#39;ajout/suppression de membre direct utilisent 204 sans corps même lorsque l&#39;entrée de succès générique de la référence affiche 200.

**Dois-je placer un corps de création ou de PUT dans data.attributes ?**
Non. Utilisez le tableau d&#39;identifiants `name`, `description` et, pour la création, le tableau d&#39;états `data` initial indiqué dans la section correspondante. Le PUT rejette la valeur `data` non null. Un modèle de ressource de réponse n&#39;est pas un modèle de demande.

**DELETE signifie-t-il toujours « pas de corps » ?**
Non. La suppression de groupe n&#39;a pas de corps, mais les opérations de DELETE d&#39;appartenance synchrone et asynchrone nécessitent leur corps de tableau `data`. Vérifiez que votre client HTTP et les proxys le conservent.

**Puis-je utiliser l’option Inclure pour récupérer les membres du groupe ou les groupes enfants ?**
Aucun chemin d&#39;inclusion pris en charge n&#39;existe dans cette famille. Utilisez la lecture distincte du groupe d&#39;enfants immédiats ou l&#39;API utilisateur de l&#39;administrateur associée pour les membres effectifs. Une inclusion ignorée ne permet pas une extension réussie et peut toujours affecter la validation au format de page générique.

**Pourquoi la suppression d’un utilisateur le laisse-t-elle dans le groupe effectif ?**
L’API supprime une inclusion directe, et non un chemin basé sur des règles via un autre groupe inclus, et elle ne crée pas d’exclusion. L’administrateur doit inspecter les règles d’inclusion et d’exclusion. La suppression directe répétée ne remplace pas ce changement de règle.

**Pourquoi la suppression du dernier utilisateur est-elle rejetée ?**
L&#39;opération ne peut pas quitter un groupe en accès direct uniquement sans utilisateurs. Une suppression asynchrone peut être acceptée en premier et échouer à cette condition d’état final ultérieurement. Demandez à l’administrateur d’approuver une audience non vide appropriée ou une décision de suppression de groupe distincte.

**Un event_id asynchrone prouve-t-il que les utilisateurs ont été modifiés ?**
Non. Il accuse réception de la soumission. Attendez l’événement d’achèvement d’ajout/de suppression correspondant, vérifiez son statut et confirmez l’abonnement prévu si nécessaire. Il ne s’agit pas d’un ID d’API Jobs ou d’une clé d’identité documentée.

**Les métadonnées fournies reviendront-elles inchangées ?**
Utilisez des valeurs de chaîne non NULL concises. D&#39;autres valeurs peuvent être normalisées en chaînes et ALM peut ajouter ou générer l&#39;ID de corrélation. Comparez l’identifiant retourné et la demande écho réelle plutôt que de supposer une équivalence aller-retour JSON arbitraire.

**Puis-je enregistrer un curseur de recherche et l’utiliser pour la prochaine synchronisation quotidienne ?**
Ne traitez pas un curseur comme un point de contrôle de synchronisation durable. Il appartient à sa séquence de demande et n’établit pas de flux de modification ou de suppression complet. Lancer une nouvelle analyse et rapprocher les résultats par identité de ressource pour une synchronisation ultérieure.

**Une liste vide de 200 personnes prouve-t-elle que les ID d’utilisateur, de catalogue ou de groupe étaient valides ?**
Non. Le comportement de liste vide ou partielle diffère du comportement de ressource unique manquante. Confirmez la ressource cible séparément. Un détail de groupe manquant peut renvoyer 400 `OBJECT_DOESNT_EXIST`, tandis qu&#39;une demande de groupe d&#39;un utilisateur administrateur pour un utilisateur numérique inconnu peut renvoyer une liste vide.

**NameStartsWith est-il garanti d’effectuer une correspondance exacte du préfixe ?**
Le nom du paramètre et le libellé du conteneur de nom de la référence n&#39;établissent pas une sémantique correspondante exacte. Testez le comportement de recherche dont votre application a besoin, inspectez les noms renvoyés et utilisez l’ID du groupe sélectionné pour plus de détails. N’utilisez pas la recherche comme vérification d’unicité exacte.

**Un auteur peut-il réparer une erreur de groupe en lecture seule ou OAuth ?**
Un auteur ne remplace pas les autorisations de groupe ni les autorisations OAuth. L’administrateur possède la configuration de groupe/utilisateur, et l’administrateur d’intégration possède l’autorisation d’application et la configuration de webhook. Impliquez un auteur pour les conditions préalables spécifiques au contenu uniquement lorsque celles-ci sont pertinentes.

## Ressources supplémentaires

| Ressource | Utilisez-le pour |
| --- | --- |
| [Référence API Swagger américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) | Sélectionner le rôle et inspecter l’opération pour un compte américain |
| [Référence de l’API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Point d&#39;entrée régional de référence pour un compte de l&#39;UE |
| [Référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Point d’entrée de référence régional pour un compte APAC |
| [Référence de l’API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Point d&#39;entrée régional de référence pour un compte France |
| [Manuel du développeur Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual) | Enregistrement d’applications OAuth et concepts généraux d’API v2 |
| [Groupes d’utilisateurs dans Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/user-group) | Configuration du groupe d’administrateurs, règles d’inclusion/exclusion, modification, membres et suppression |
| [Catalogues](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs) | Configuration, activation et partage de catalogue |
| [Annonces](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/announcements) | Audiences des recommandations et publication/programmation |
| [API publiques asynchrones pour l’appartenance à un groupe d’utilisateurs](https://experienceleague.adobe.com/en/docs/learning-manager/using/api-changes/api-changes-alm#asynchronous-public-apis-for-user-group-membership) | Recommandations relatives aux requêtes asynchrones publiques et aux corrélations |
| [Webhooks pour l’ajout et la suppression d’appartenances à un groupe d’utilisateurs](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/webhooks/webhooks#webhooks-for-adding-and-removing-user-group-membership) | Événements d’achèvement, exemples de rappel et configuration de l’administrateur d’intégration |

Utilisez l’hôte régional attribué au compte pour les demandes d’autorisation et d’API. Biffez les jetons et les informations personnelles avant de partager les enregistrements Demander une URL, Courber, Réponses ou webhook. Tester les modifications avec des enregistrements d&#39;essais approuvés avant utilisation en production.
