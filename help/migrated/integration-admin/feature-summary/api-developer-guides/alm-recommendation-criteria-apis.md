---
title: API de critères de recommandation Adobe Learning Manager - Guide du développeur
description: Connectez les préférences de produit, de rôle et de niveau aux expériences d’apprentissage personnalisées.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# API de critères de recommandation Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Intégrez les préférences de produit, de rôle et de niveau dans votre expérience d’élève. Utilisez les API de critères de recommandation pour charger les critères disponibles, gérer les préférences d’un élève connecté et ajouter ou supprimer une formation de la liste Ignorer la recommandation de cet élève.

Ce guide couvre huit opérations. Tous les huit nécessitent un accès d’élève. Les administrateurs configurent les critères de recommandation dans l’application d’administration ; ces API ne créent ni ne suppriment des définitions de produit ou de rôle à l’échelle du compte.

**Avant de commencer :** enregistrez votre application, obtenez les autorisations d&#39;élève requises et utilisez un compte de test pour les préférences et ignorer les modifications de liste. Le POST remplace les préférences de produit et de rôle existantes ; le PATCH met à jour les choix fournis ; le DELETE supprime les choix sélectionnés.

[Ouvrez la référence API pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration, d’auteur et d’intégration](#admin-author-and-integration-setup-dependencies)
4. [Authentification, zones géographiques, confidentialité et sécurité en écriture](#authentication-regions-privacy-and-write-safety)
5. [Conventions, charges, pagination et informations connexes](#conventions-payloads-pagination-and-related-information)
6. [Champ de ressource et référence de relation](#resource-field-and-relationship-reference)
7. [Point de terminaison 1 : GET /recommendationProducts](#endpoint-1)
8. [Point de terminaison 2 : GET /recommendationRoles](#endpoint-2)
9. [Point de terminaison 3 : GET /users/{userId}/recommendationPreferences](#endpoint-3)
10. [Point de terminaison 4 : POST /users/{userId}/recommendationPreferences](#endpoint-4)
11. [Point de terminaison 5 : PATCH /users/{userId}/recommendationPreferences](#endpoint-5)
12. [Point de terminaison 6 : DELETE /users/{userId}/recommendationPreferences](#endpoint-6)
13. [Point de terminaison 7 : POST /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [Point de terminaison 8 : DELETE /recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [Résolution des erreurs](#troubleshoot-errors)
16. [Notes d’utilisation importantes](#important-usage-notes)
17. [Création de workflows communs](#build-common-workflows)
18. [Préparation pour le lancement](#prepare-for-launch)
19. [FAQ](#faq)
20. [Ressources supplémentaires](#additional-resources)

Pour obtenir des appels sans problème et des clés de réponse exactes, voir [Inclure l&#39;assistance et les informations associées](#include-support-and-related-information).

## Portée et mappage des ressources

| Zone | Opérations | Ce que vous pouvez faire |
| --- | --- | --- |
| Critères du produit | GET /recommendationProducts | Lire les critères de produit ou de rubrique actifs disponibles dans le compte |
| Critères de rôle | GET /recommendationRoles | Lire les critères de rôle professionnel actif ; il ne s&#39;agit pas de rôles d&#39;autorisation de compte |
| Préférences de l’élève | GET, POST, PATCH, DELETE /users/{userId}/recommendationPreferences | Lire, remplacer, mettre à jour ou supprimer les sélections de produits et de rôles de l’élève connecté |
| Liste des recommandations ignorées | POST, DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Ajouter ou supprimer un cours, un parcours d’apprentissage ou une certification pour l’élève connecté |

### Terminologie importante

- **Critère de produit :** un produit ou une rubrique configurés par un administrateur. Le libellé de l&#39;interface utilisateur peut être renommé. L&#39;API continue à utiliser `products` et `recommendationProduct`.
- **Critère de rôle :** rôle professionnel ou autre catégorie d&#39;intérêt configurée. Il n’accorde pas les autorisations Élève, Administrateur, Auteur ou Administrateur de l’intégration.
- **Niveau :** parmi `BEGINNER`, `INTERMEDIATE` ou `ADVANCED`. La configuration du compte associe des niveaux à des produits ou des rôles.
- **Préférences de l&#39;élève :** critères sélectionnés par l&#39;élève connecté et niveaux associés. Cette ressource ne contient pas la liste Ignorer de l’élève.
- **Objet d’apprentissage :** cours, parcours d’apprentissage ou certification utilisé par les opérations ignorer. Les parcours d’apprentissage conservent le nom d’API `learningProgram`. Les assistances à la tâche ne sont pas prises en charge par ces opérations ignorer.
- **Ignorer la liste :** exclusion d&#39;une recommandation spécifique à l&#39;élève. Il ne s’agit pas d’une suppression de formation, d’une action de désinscription ou d’une restriction de contenu à l’échelle du compte.

### Recherche des identifiants nécessaires

Tous les ID des exemples sont fictifs. Remplacez-les par les identifiants renvoyés pour votre compte. Conservez les identifiants sous forme de chaînes et conservez leurs préfixes complets.

| Identificateur | Exemple | Où l’obtenir | Où il est utilisé |
| --- | --- | --- | --- |
| ID utilisateur de l’élève connecté | 89701 | GET /user : data.id, utilisation de l&#39;élève:read | Paramètre de chemin userId sur les quatre opérations de préférence |
| ID de ressource de préférence de l’élève | userRecommendationsPreferences:89701 | GET /users/89701/recommendationPreferences : data.id | data.id dans le POST et les organismes PATCH |
| ID de critère de produit | recommendationProduct:2101 | GET /recommendationProducts : data[].id | ID de recherche de produit, attributs de corps.produits[].id et ID de DELETE de préférences |
| ID de critère de rôle | recommendationRole:3101 | GET /recommendationRoles : data[].id | ID de recherche de rôle, attributs de corps.rôles[].id et ID du DELETE de préférences |
| ID de l’objet d’apprentissage du cours | course:4101 | GET /learningObjects?filter.loTypes=course : data[].id | loId sur les deux opérations ignorer |
| ID de l’objet d’apprentissage du parcours d’apprentissage | learningProgram:4201 | GET /learningObjects?filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false : data[].id | loId sur les deux opérations ignorer |
| ID de l’objet d’apprentissage de certification | certification : 4301 | GET /learningObjects?filter.loTypes=certification : data[].id | loId sur les deux opérations ignorer |
| ID de relation de page facultatif | Utiliser l’identifiant renvoyé | GET /recommendationProducts ou GET /recommendationRoles : data[].relations.pages.data[].id, le cas échéant | Liaison de pages associées dans une réponse de recherche ; pas une préférence ou ignorer l’entrée |

GET /user et les points d&#39;entrée de découverte des objets d&#39;apprentissage ont également des versions admin:read. Cependant, un appel de découverte de contexte d’administration n’autorise pas une opération Critères de recommandation. Pour un workflow d’élève, obtenez l’ID utilisateur et l’ID de préférence de l’appelant avec le jeton de cet élève.

Utilisez GET /learningObjects/{id} pour inspecter un objet d&#39;apprentissage sélectionné dans la liste de découverte. La liste étant définie par défaut sur cours, sélectionnez explicitement les types d&#39;objets d&#39;apprentissage requis :

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

Ne créez pas de points de terminaison de suivi en pluralisant un type de ressource ou en raccourcissant un identifiant à son suffixe numérique. Obtenez l’ID de ressource de préférence à partir de sa réponse au GET, y compris avant la première écriture de préférence.

## Référence rapide et matrice des rôles

Tous les chemins sont relatifs à l’hôte régional de votre compte, suivis de `/primeapi/v2`. Les chemins d’accès, les noms de requête, les types de ressource et les valeurs autorisées respectent la casse.

| # | Opération | Attribution OAuth à l’élève | Contexte d’administration | Réponse réussie | Corps de la demande |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | élève:read | Non pris en charge | 200, tableau de ressources | Aucun corps |
| 2 | GET /recommendationRoles | élève:read | Non pris en charge | 200, tableau de ressources | Aucun corps |
| 3 | GET /users/{userId}/recommendationPreferences | élève:read ; auto-seul | Non pris en charge | 200, une ressource de préférence | Aucun corps |
| 4 | POST /users/{userId}/recommendationPreferences | élève:write ; auto-seul | Non pris en charge | 202 Accepté, pas de corps | JSON |
| 5 | PATCH /users/{userId}/recommendationPreferences | élève:write ; auto-seul | Non pris en charge | 202 Accepté, pas de corps | JSON |
| 6 | DELETE /users/{userId}/recommendationPreferences | élève:write ; auto-seul | Non pris en charge | 204 Aucun contenu | Aucun corps ; requête d’ID requise |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | élève:write ; liste ignorer de l&#39;appelant | Non pris en charge | 202 Accepté, pas de corps | Aucun corps |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | élève:write ; liste ignorer de l&#39;appelant | Non pris en charge | 202 Accepté, pas de corps | Aucun corps |

**L’administrateur n’est pas un sur-ensemble de l’accès des élèves.** Une personne ayant plusieurs rôles de compte doit toujours utiliser le jeton de contexte d’élève approprié pour ces opérations. La modification du sélecteur de rôle dans la référence API ne modifie pas les autorisations d’un jeton.

Chaque opération publie un taux pris en charge de **15 demandes par minute**. Les opérations d&#39;écriture ont besoin de l&#39;élève :write ; la découverte d&#39;ID et la lecture des préférences nécessitent également l&#39;élève :read. Ne traitez pas une étiquette d’autorisation comme une autorisation automatiquement incluse dans une autre autorisation.

## Dépendances de configuration d’administration, d’auteur et d’intégration

### Configuration de l’expérience de recommandation

Suivez [Recommendations dans Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) pour le workflow de configuration du compte.

1. **Administrateur :** ouvrez Recommendations dans l&#39;application d&#39;administration. Le cas échéant, utilisez le workflow Mettre à niveau et poursuivre, puis configurez les critères de produit, de rôle et de niveau requis par le compte.
2. **Administrateur :** ajoutez les valeurs de critères prévues et vérifiez leur statut actif. La configuration de produit documentée commence par au moins deux produits. Ceci est différent de l’exigence du POST de l’élève d’au moins un choix par famille activée ; suivez le workflow de configuration des critères de rôle du compte pour les valeurs de rôle.
3. **Réussite de l&#39;administrateur et du client :** préparez les données de recommandation utilisateur et de formation à l&#39;aide du workflow CSV documenté et coordonnez les téléchargements requis.
4. **Auteur :** mappez les produits, les rôles et le niveau applicable dans les paramètres de la formation. Vérifiez la publication de la formation et les mises en correspondance des recommandations prévues.
5. **Administrateur :** examinez la configuration et les données préparées avant de choisir Passer en direct.
6. **Administrateur de l&#39;intégration :** enregistrez l&#39;application avec les autorisations d&#39;élève nécessaires. Confirmez que l’élève prévu autorise l’application.
7. **Développeur :** commencez par des appels de produit, de rôle et d&#39;auto-préférence propres avant d&#39;envoyer les modifications.

>[!IMPORTANT]
>
>L’opération du DELETE de préférences ne rétablit pas la configuration des recommandations du compte. Utilisez un processus de configuration de compte approuvé et un compte de test pour les modifications d’intégration.

La fonction de recommandation de produit, de rôle et de niveau n&#39;est pas disponible dans les environnements autorisés par FedRAMP.

### Mappage de dépendance de configuration à API

| Vérification du propriétaire et de l’interface utilisateur | Effet API | Éléments à vérifier |
| --- | --- | --- |
| Administrateur : configuration de Recommendations et mise en ligne | Disponibilité des opérations de recommandation protégée | La configuration seule n’est pas identique à la mise en service de la fonctionnalité |
| Administrateur : familles de produits et de rôles activées | Listes et familles de charges applicables | Le mot de POST nécessite une sélection non vide pour chaque famille activée ; n&#39;envoyez pas de famille désactivée |
| Administrateur : association de niveau | Si les niveaux appartiennent aux produits ou aux rôles | Niveaux d’envoi uniquement pour la famille associée, avec au maximum une valeur autorisée par choix |
| Administrateur : valeurs de produit et de rôle actives | Quels critères apparaissent dans les lectures API et peuvent être sélectionnés | Une valeur peut exister dans l’interface utilisateur sans être active ; les nouvelles valeurs ajoutées après la mise en service deviennent inactives |
| Administrateur : accès au catalogue et configuration des critères visibles par l’élève | Résultats de recherche de produit et de rôle par défaut | Vérifier les catalogues disponibles de l’élève et la visibilité prévue des critères |
| Auteur : paramètres de formation et mappages des recommandations | Quels produits, rôles et niveaux décrivent la formation | Confirmez le mappage prévu au lieu de modifier les préférences de l’élève pour compenser les paramètres de formation incorrects |
| Administrateur de l’intégration : applications et autorisations OAuth | Autorisation de lecture et d’écriture | Sélectionnez les autorisations d’élève ; une autorisation d’administrateur n’autorise pas ces points de terminaison |
| Élève : configuration de Recommendations | Produits, rôles et niveaux sélectionnés par l’élève | Les sélections personnelles sont distinctes des définitions de critères du compte. |
| Élève : ne pas recommander | Exclusion de formation spécifique à l’élève | Enregistrer une formation et ignorer une recommandation sont des actions différentes |

### Limites de l’interface utilisateur et de l’API

Les administrateurs gèrent la configuration des recommandations globales et les valeurs des critères. Les auteurs gèrent les mappages de formation. Les élèves choisissent leurs propres préférences et exclusions de recommandations.

Ces huit API ne créent pas de critères globaux, ne renomment pas les critères, ne modifient pas l’association au niveau du compte, ne publient pas la formation, n’accordent pas de rôles de compte ou n’exposent pas à l’interface de modification des préférences en bloc d’un administrateur. La découverte d’objets d’apprentissage d’administration en lecture seule reste une fonctionnalité API distincte.

## Authentification, zones géographiques, confidentialité et sécurité en écriture

### Test dans la référence API Swagger

Ouvrez la référence de la région qui héberge votre compte. Utilisez le même hôte régional pour les demandes d’autorisation et d’API OAuth.

| Région | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Ouvrir la référence API UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Ouvrir la référence API APAC](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| France | [Ouvrir la référence API France](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Dans **Sélectionner un rôle**, choisissez **Élève**. Le groupe de critères de recommandation n’est pas disponible sous Administrateur.
2. Sélectionnez **Autoriser** et autorisez l’application pour l’élève et le compte prévus. Les portées OAuth sont des attributions d’applications, pas simplement les rôles visibles sur le profil d’un utilisateur.
3. Développez **critères de recommandation** et sélectionnez une opération. Entrez le chemin d&#39;accès et les valeurs de requête requis. Pour les préférences de POST ou de PATCH, remplacez les exemples d’ID et collez le corps JSON dans le champ corps.
4. Sélectionnez **Tester !**. Cela envoie une vraie demande. Utiliser un compte de test pour les modifications de préférence et ignorer la liste.
5. Inspect **URL de demande**, valeur **Curl** générée, état HTTP et réponse. Vérifiez l&#39;hôte régional et le chemin complet avant de diagnostiquer un problème de charge.
6. Supprimez les jetons, les données personnelles et les URL renvoyées sensibles de l’URL de demande, du curl et des détails de réponse avant de les partager. Un corps vide est normal pour les écritures réussies répertoriées dans ce guide.

La valeur Curl générée est utile pour vérifier ce que la référence a envoyé. Ce guide utilise des exemples HTTP et JSON plutôt que des exemples de ligne de commande.

### En-têtes

Utilisez un jeton d’accès d’élève valide avec l’autorisation requise. Les valeurs d’en-tête ci-dessous sont des espaces réservés :

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour les demandes de POST de préférences et de PATCH, utilisez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Le POST ignoré et les deux opérations du DELETE n&#39;ont **aucun corps de requête**. Ne transformez pas leurs entrées de chemin d’accès ou de requête en charge utile JSON.

### Confidentialité et privilèges minimaux

- Utilisez un jeton individuel pour un élève entièrement inscrit et connecté. N’utilisez pas de jeton d’élève partagé pour servir des utilisateurs anonymes.
- Conservez les vérifications d’autorisation dans votre application. Un ID utilisateur fourni par l’appelant ne permet pas de modifier les préférences d’un autre élève.
- Récupérez uniquement les informations nécessaires au workflow. Les préférences peuvent révéler les intérêts ou le contexte commercial d’une personne.
- N’exposez pas les jetons de support, les secrets d’application, les profils utilisateur complets ou les diagnostics de réponse sensibles dans les journaux ou les exemples de support.
- Traitez les images renvoyées et les URL de ressources associées conformément à la politique d’origine approuvée de votre application. N’associez pas d’informations d’identification d’élève à des URL renvoyées arbitraires.

### Sécurité en écriture

Enregistrez l’élève prévu, les ID sélectionnés et l’opération avant de soumettre une modification. Lisez les préférences en vigueur avant d’utiliser un POST de remplacement. Conservez les choix que l’élève entend conserver dans le corps de remplacement.

Après l’écriture d’une préférence, utilisez GET /users/{userId}/recommendationPreferences avec l’élève:read pour comparer les ID et les niveaux renvoyés avec le résultat escompté. Une réponse 202 n’est pas un corps de ressource mis à jour. Avant de répéter une écriture après un résultat de réseau incertain, inspectez l&#39;état actuel pertinent et évitez de répéter une action à l&#39;aveugle.

Distinguer la suppression d’une préférence personnelle, la suppression de la liste d’ignorance personnelle et les modifications des critères de compte globaux. Il s’agit de workflows différents avec des propriétaires différents.

## Conventions, charges, pagination et informations connexes

### Enveloppes et identifiants de ressources

Les recherches de produit et de rôle retournent un tableau à `data`. Une lecture de préférence retourne un objet à `data`. Lisez `type` et `id` avant d&#39;interpréter les attributs.

| Ressource | Type de ressource | exemple d’Identifiant | Valeurs ordinaires |
| --- | --- | --- | --- |
| Critère du produit | recommendationProduct | recommendationProduct:2101 | data[index].attributes.name, description, imageUrl |
| Critère de rôle | recommendationRole | recommendationRole:3101 | data[index].attributes.name, description, imageUrl |
| Préférences de l’élève | userRecommendationsPreferences | userRecommendationsPreferences:89701 | data.attributes.products et data.attributes.roles |

Un ID de ressource de préférence est différent de l’ID utilisateur dans son chemin d’accès. Copiez l’ID utilisateur à partir de GET /user et l’ID de préférence à partir des préférences de GET self. Utilisez les ID de critère renvoyés par la liste de produits ou de rôles appropriée.

Les exemples utilisent des identifications fictives et des réponses raccourcies. Remplacez les valeurs par les identifiants et la configuration renvoyés par votre compte avant d’envoyer une demande.

### Remplacement, mise à jour et suppression des préférences

| Action | Opération | Comment conserver d’autres choix |
| --- | --- | --- |
| Remplacer les sélections de produit et de rôle de l’élève | Préférences du POST | Inclure tous les choix que l’élève entend conserver pour chaque famille activée |
| Ajout ou mise à jour de sélections particulières | Préférences du PATCH | Indiquez les options d’ajout ou de mise à jour ; les baies de familles vides ou omises ne modifient pas les autres sélections |
| Supprimer les critères sélectionnés | préférences du DELETE avec id | Spécifiez les ID de produit ou de rôle à supprimer ; les sélections restantes restent en place |
| Exclure une formation pour cet élève (« Ne pas recommander cette formation ») | POST ignorer | Modifiez uniquement l&#39;exclusion de l&#39;appelant pour cet objet d&#39;apprentissage ; appliquée par `POST /learningObjects/query` avec `filter.excludeIgnoredRecommendations=true` |
| Supprimer cette exclusion | DELETE ignorer | Utiliser le même ID d&#39;objet d&#39;apprentissage complet |

Le POST et le PATCH acceptent un corps JSON. Les deux options ignorer les opérations et DELETE de préférences ne le font pas.

Lorsqu&#39;un critère fourni prend en charge des niveaux, incluez délibérément le niveau. Omettre ou vider son tableau `levels` dans le PATCH ne préserve pas un niveau précédent : le niveau stocké est effacé et la préférence lue utilise `ADVANCED` lorsque les niveaux sont activés pour cette famille.

### Pagination et tri

Ces huit opérations ne prennent pas en charge `page[limit]`, `page[offset]`, `page[cursor]` ou `sort`. Les recherches de produit et de rôle renvoient la collection applicable ; utilisez `ids` pour des lots ciblés de critères connus, et non comme curseur de page.

N’ajoutez pas de paramètres de pagination provenant d’une autre famille d’API. Un paramètre de page non pris en charge peut toujours déclencher la validation de la demande sans limiter cette collection. Il n&#39;y a pas de taille de page par défaut, de plafond décalé pris en charge ou de curseur de continuation à implémenter pour cette famille.

Pour la découverte d’ID via une autre API, suivez les instructions de pagination de ce point de terminaison. Un curseur d’une autre API est une valeur de continuation pour sa séquence de lecture, et non un point de contrôle de synchronisation durable.

### Limites et taux des lots

- La recherche de produit, la recherche de rôle et le DELETE de préférences acceptent au maximum **10 ID de requête séparés par des virgules** par appel. Les identifiants répétés sont toujours pris en compte dans la limite de la requête.
- La recherche de produit n’accepte que les ID de produit ; la recherche de rôle n’accepte que les ID de rôle. Le DELETE de préférences peut associer des ID de produit et de rôle dans la même requête.
- La limite de 10 ID n’est pas une demande pour les dix premiers critères de compte et n’est pas un paramètre de page plus grande. N’appliquez pas les limites d’une famille d’API non liée à ces appels.
- Chaque opération publie **15 demandes par minute**. Incluez la découverte d’ID, les lectures de préférences et la confirmation d’écriture délibérée dans votre budget de demande.

### Sélection de champ

Les trois opérations de GET prennent en charge la sélection des champs via `fields[resourceType]`. Ce paramètre n&#39;est pas répertorié dans leurs tables de paramètres d&#39;opération dans la référence API. Les noms de champ correspondent aux noms d’API du modèle, et non aux libellés renommés de l’interface utilisateur.

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

Utilisez les noms de champs de modèle répertoriés, et non les chemins de conteneur JSON tels que data.attributes.name. La sélection de champ n’ajoute pas de champ manquant, ne développe pas de ressource associée et n’accorde pas d’autorisations supplémentaires. Commencez sans elle lorsque vous diagnostiquez des valeurs absentes. Si vous sélectionnez des champs sur un modèle de critère incorporé, conservez son `id` pour une correspondance ultérieure.

### Inclure le support technique et les informations associées

**Aucune de ces huit opérations ne prend en charge l&#39;extension.** Un modèle répertoriant une relation ne rend pas `include` disponible sur son point de terminaison. Les produits et les rôles de préférence sont des attributs incorporés, et non un graphe de relation inclus.

| # | Opération | Les élèves comprennent | Opération d’administration et inclure | Mode pris en charge pour lire les informations associées |
| --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | Non pris en charge | Non pris en charge | Lire les attributs de recherche et toute liaison de page renvoyée ; aucune expansion de page par le biais de cette opération |
| 2 | GET /recommendationRoles | Non pris en charge | Non pris en charge | Lire les attributs de recherche et toute liaison de page renvoyée ; aucune expansion de page par le biais de cette opération |
| 3 | GET /users/{userId}/recommendationPreferences | Non pris en charge | Non pris en charge | Lire les produits/rôles incorporés, puis utiliser leurs ID dans les points de terminaison de recherche distincts |
| 4 | POST /users/{userId}/recommendationPreferences | Non pris en charge | Non pris en charge | Lire avec les préférences de GET, puis effectuer des recherches ciblées sur les produits et les rôles |
| 5 | PATCH /users/{userId}/recommendationPreferences | Non pris en charge | Non pris en charge | Lire avec les préférences de GET, puis effectuer des recherches ciblées sur les produits et les rôles |
| 6 | DELETE /users/{userId}/recommendationPreferences | Non pris en charge | Non pris en charge | Lire les choix restants avec les préférences de GET self |
| 7 | POST /recommendationPreferences/learningObjects/{loId}/ignore | Non pris en charge | Non pris en charge | Inspect la formation avec le GET d’objet d’apprentissage séparé et passer en revue l’expérience de recommandation de l’élève |
| 8 | DELETE /recommendationPreferences/learningObjects/{loId}/ignore | Non pris en charge | Non pris en charge | Utiliser l’ID de l’objet d’apprentissage capturé précédemment ; aucune ressource de liste d’ignorance n’est renvoyée |

N&#39;envoyez pas `include=products`, `include=roles` ou `include=pages` en attente d&#39;extension. Il n’y a aucun chemin d’accès inclus imbriqué pris en charge dans cette famille. L’ajout d’une requête non prise en charge n’est pas un moyen d’autoriser les informations associées.

#### Étape A : commencez par une lecture de préférence propre

Cet exemple suppose que les produits et les rôles sont activés et que les niveaux sont associés aux rôles.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Lisez les touches exactes :

| Informations | Chemin JSON | Signification |
| --- | --- | --- |
| Identité des préférences | data.type et data.id | userrecommendationPreferences et son identifiant renvoyé complet |
| Produits sélectionnés | data.attributes.products | Objets de choix de produit incorporés |
| Identifiant du produit | data.attributes.products[index].id | ID pour une recherche de produit ultérieure |
| Nom d’affichage du produit | data.attributes.products[index].name | Nom associé à ce choix |
| Rôles sélectionnés | data.attributes.roles | Objets de choix de rôle incorporés |
| Identifiant du rôle | data.attributes.roles[index].id | ID pour une recherche de rôle ultérieure |
| Niveau de rôle sélectionné | data.attributes.roles[index].levels[0] | Niveau de préférence effectif unique, lorsque les niveaux de rôle sont activés |

Il n&#39;y a aucun tableau `included` de niveau supérieur dans cet exemple et aucun tableau `data.relationships.products` ou `data.relationships.roles` à parcourir. Ne déplacez pas les objets incorporés dans une liaison de relation dans un corps de demande.

#### Étape B : lisez les produits sélectionnés dans un appel distinct

Copiez les ID de produit à partir de `data.attributes.products` et interrogez le point de terminaison du produit, en utilisant au plus dix ID :

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Pour chaque produit sélectionné, faites correspondre son ID exact à un objet de recherche dont `type` est `recommendationProduct`. Par exemple, le choix avec l&#39;ID `recommendationProduct:2102` correspond à la ressource produit avec le même ID et le même type. Lire l&#39;objet correspondant `attributes.description` ou `attributes.imageUrl` lorsqu&#39;il est présent.

La paire est **(type, id)**. Un choix de produit incorporé n&#39;a pas besoin de sa propre propriété de type : le champ `products` identifie le type de recherche attendu. Ne traitez pas `data[0]` comme tout le monde et n&#39;utilisez pas le suffixe numérique comme identité.

#### Étape C : lisez les rôles sélectionnés séparément

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

Utilisez le type attendu `recommendationRole` et l&#39;ID de choix exact pour trouver la ressource de rôle. Sa description appartient à `data[index].attributes.description`. Le niveau sélectionné par l’élève appartient au choix de préférence incorporé. Ne le remplacez pas par un niveau pris en compte dans la recherche de rôle.

#### Touches imbriquées, liaison de page et valeurs absentes

- `data.attributes.roles[index].levels[0]` est un chemin de réponse JSON à lire, et non une valeur include.
- Si une recherche de produit ou de rôle contient `data[index].relationships.pages.data`, lisez chacun des `type` et `id` renvoyés comme liaison de page. Ces identifiants proviennent de cette recherche. Ils ne sont pas des contenus de page complète et cette famille ne les développe pas avec include.
- L’absence de lien de page dans une réponse ne prouve pas qu’il n’existe aucune page. L’option Aucune URL d’image n’est pas une instruction d’invention.
- Si un critère sélectionné n&#39;apparaît pas dans sa recherche de critères actifs, ne le résolvez pas et passez en revue les critères actifs avec l&#39;administrateur. Ne créez pas d’attributs et ne les joignez pas à un autre ID.
- Un élève qui n’a pas renvoyé de choix peut toujours avoir une ressource de préférence avec des attributs vides. L&#39;absence de `products` ou de `roles` ne signifie pas que la ressource de préférence elle-même est manquante.

#### Types d’objets d’apprentissage

Les réponses de préférence et de critère ont des types de ressources primaires fixes. Pour la découverte d’objets d’apprentissage, le type principal est `learningObject` tandis que `attributes.loType` distingue un cours, un parcours d’apprentissage ou une certification :

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

Pour un appel ignoré, copiez la version complète renvoyée `id`, telle que `learningProgram:4201`. Ne remplacez pas `learningObject` comme préfixe d&#39;ID. Les opérations ignorer acceptent les trois types de formation présentés ici, et non les assistances à la tâche.

## Champ de ressource et référence de relation

### Champs de recherche de produit et de rôle

| Clé ou champ JSON | Type | Description et utilisation |
| --- | --- | --- |
| data[].id | String | ID du critère complet ; à obtenir à partir du produit ou du GET correspondant |
| data[].type | String | recommendationProduct ou recommendationRole ; à utiliser avec id |
| data[].attributes.name | String | Nom d&#39;affichage du critère |
| data[].attributes.description | Chaîne, le cas échéant | Description du critère |
| data[].attributes.imageUrl | Chaîne, le cas échéant | URL de l’image renvoyée ; une URL example.com dans ce guide est illustrative |
| niveaux | Champ de tableau affiché dans la référence API | Les réponses de recherche de produit/rôle n’indiquent pas le niveau sélectionné par l’élève. Lisez la ressource de préférence pour obtenir ces informations |
| data[].relations.pages.data | tableau Identifiant, le cas échéant | Liaison de pages avec le type et l’ID renvoyés ; aucune extension n’est prise en charge pour ces opérations. |
| links.self | String | URL de la demande de ressource actuelle |

Ne créez pas de sélecteur de niveau en supposant que `levels` sera renvoyé par une recherche de produit ou de rôle. Utilisez les noms de niveau autorisés et l’association de niveau du compte. Ces opérations de recherche ne configurent pas cette association.

### Préférences de lecture des champs

| Clé JSON | Type | Description et utilisation |
| --- | --- | --- |
| data.id | String | Remplir l’ID userrecommendationPreferences ; le copier dans le POST de préférences/les organismes du PATCH |
| data.type | String | userRecommendationsPreferences |
| data.attributes.products | Tableau d’objets incorporés, le cas échéant | Sélections de produits actives pour l’élève |
| data.attributes.products[].id | String | ID de produit de GET /recommendationProducts |
| data.attributes.products[].name | Chaîne, le cas échéant | Nom complet du produit sélectionné |
| data.attributes.products[].levels | tableau de chaînes, le cas échéant | Un niveau de préférence effectif si les niveaux de produit sont activés |
| data.attributes.roles | Tableau d’objets incorporés, le cas échéant | Sélections de rôle actives pour l’élève |
| data.attributes.roles[].id | String | ID de rôle de GET /recommendationRoles |
| data.attributes.roles[].name | Chaîne, le cas échéant | Nom complet du rôle sélectionné |
| data.attributes.roles[].levels | tableau de chaînes, le cas échéant | Un niveau de préférence effectif si les niveaux de rôle sont activés |

Seule la famille associée utilise des niveaux. Si cette famille possède une sélection sans niveau stocké, sa lecture de préférence utilise `ADVANCED`. Une sélection ne prouve pas que l’élève peut accéder à toutes les formations associées à ce critère.

### Champs de demande de préférences

| Clé JSON | Type | exigence du POST | Utilisation du PATCH |
| --- | --- | --- | --- |
| data | Objet | Obligatoire | Obligatoire |
| data.id | String | Obligatoire ; utilisez le paramètre data.id de l&#39;auto-préférence GET | Obligatoire ; utiliser le même ID de préférence de l’élève |
| data.type | String | Obligatoire ; userRecommendationsPreferences | Obligatoire ; userRecommendationsPreferences |
| data.attributes | Objet | Fournir les familles de critères activées | Indiquez les choix à ajouter ou à mettre à jour |
| data.attributes.products | Tableau d’objets | Non vide lorsque les critères de produit sont activés | Omis/vides ne modifie pas les choix de produits |
| data.attributes.products[].id | String | Requis sur chaque choix de produit ; copie de la recherche de produit | Requis sur chaque choix de produit fourni |
| data.attributes.products[].levels | Tableau de chaînes | Facultatif uniquement lorsque les niveaux appartiennent aux produits ; au plus une valeur | Le choix fourni sans niveau efface son niveau stocké |
| data.attributes.roles | Tableau d’objets | Non vide lorsque les critères de rôle sont activés | Omis/vides ne modifie pas les choix de rôle |
| data.attributes.roles[].id | String | Obligatoire pour chaque choix de rôle ; copie de la recherche de rôle | Obligatoire pour chaque choix de rôle fourni |
| data.attributes.roles[].levels | Tableau de chaînes | Facultatif uniquement lorsque les niveaux appartiennent à des rôles ; au plus une valeur | Le choix fourni sans niveau efface son niveau stocké |

N’envoyez pas de noms de critères globaux, de descriptions, d’images ou de relations de page pour modifier leurs définitions par le biais d’une écriture de préférence. Utilisez uniquement les champs de sélection affichés ici. Ces écritures ne mettent pas à jour les compétences ou les notes de recommandation.

## Point de terminaison 1

**GET /recommendationProducts**

Chargez les critères de produit ou de rubrique pour la sélection des préférences d’un élève. Utilisez les recherches d’ID focalisées pour lire les métadonnées des critères déjà sélectionnés par l’élève.

**Élève :** élève:read. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** Aucun corps.

### Conditions préalables et paramètres

Pour une liste propre, l&#39;expérience de recommandation doit être en ligne et les critères de produit doivent être activés. L’administrateur est propriétaire de la configuration des recommandations et des valeurs actives ; les résultats par défaut de l’élève dépendent également de la visibilité configurée, de l’accès au catalogue et des mappages de formation.

| Paramètre | Emplacement et type | Obligatoire | Valeurs par défaut ou autorisées | Utilisation |
| --- | --- | --- | --- | --- |
| id | Requête ; ID de chaîne séparés par des virgules | Non | Omis ; maximum 10 | Utiliser des ID de produit de recommandation complets à partir des données [].id de ce point de terminaison ; les ID de rôle ne sont pas acceptés ici |
| filter.showAllRecommendationsCriteria | Requête ; Booléen | Non | false ; true ou false | Sans ID, true lit tous les critères de produit actifs pour le compte au lieu d’appliquer le filtrage du catalogue des élèves |
| fields[recommendationProduct] | Requête ; noms de champs séparés par des virgules | Non | Omis ; id, name, description, imageUrl, pages, levels | Sélection de champ facultative ; elle n&#39;est pas répertoriée dans la table des paramètres de référence API de cette opération |

Lorsque id est présent, il choisit directement les critères demandés ; le paramètre show-all est ignoré. Une recherche d’ID explicite reste limitée aux critères de produit actifs dans le compte, mais n’exécute pas l’étape de découverte d’ID visibles par défaut. Commencez par un appel propre pour vérifier la disponibilité du produit plutôt que d’utiliser des identifiants comme vérification de la configuration des fonctionnalités.

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**, réponse raccourcie :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

Lisez `data[index].id` de chaque objet et confirmez `data[index].type = recommendationProduct`. Utilisez cet ID complet dans une sélection de produits ou une recherche ultérieure. Les valeurs descriptives sont inférieures à `attributes`.

### Recherche ciblée et recherche active

Copier les ID de la liste de produits :

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

Pour récupérer les critères de produit de compte actifs sans filtrage du catalogue des élèves, omettez les ID et utilisez le paramètre de requête publique :

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

La description de référence de l’API mentionne un filtre recommendationCriteria. Cette opération ne nécessite pas un tel paramètre supplémentaire ; utilisez showAllRecommendationsCriteria directement comme indiqué ci-dessus. Il n’inclut pas les valeurs inactives ou obsolètes et n’accorde pas l’accès à la formation.

### Pagination, tri, inclusions et restrictions

- La pagination, le tri et l’extension include ne sont pas pris en charge. La limite de 10 ID est une limite de lots de requêtes, et non la taille maximale de collection non filtrée.
- Les identifiants incorrects sont rejetés. Les ID correctement formés qui sont manquants, inactifs ou d&#39;un autre compte sont omis du résultat ; une recherche peut renvoyer `data: []` avec 200.
- Ne supposez pas que le champ de modèle des niveaux publiés est renseigné par cette recherche. Lisez les niveaux sélectionnés dans les préférences de l’élève et utilisez l’association de niveau du compte.
- Les définitions de produit globales sont gérées dans l’application d’administration. Les préférences écrivent des produits sélectionnés ; ils ne les renomment ni ne les modifient.
- Lire la liaison de page facultative uniquement lorsqu’elle est présente. Une relation de pages n&#39;ajoute pas de paramètre include.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification ou contexte d’administration non valides | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | Critères de produit non disponibles sur une liste propre | [Famille de critères de recherche désactivée](#disabled-lookup-criterion-family) |
| 400 | ID de produit incorrect | [ID de critère de recherche incorrects](#malformed-lookup-criterion-ids) |
| 400 | Plus de 10 ID de requête | [Limite d&#39;ID de requête](#query-id-limit) |
| 400 | Sélecteur de champ non valide | [Clé de sélecteur de champ incorrecte](#incorrect-field-selector-key) et [valeur](#incorrect-field-selector-value) |
| 200 avec des données vides | Aucun critère actif correspondant dans ce résultat | [Recherche de critère vide](#empty-criterion-lookup) |

Pour les erreurs d&#39;en-tête, voir [Types de médias non pris en charge](#unsupported-media-types).

## Point de terminaison 2

**GET /recommendationRoles**

Chargez les critères de rôle d’entreprise pour la sélection des préférences de l’élève. Un rôle de recommandation peut être renommé dans l’interface utilisateur et n’est pas un rôle d’autorisation de compte ALM.

**Élève :** élève:read. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** Aucun corps.

### Conditions préalables et paramètres

Pour une liste propre, l&#39;expérience de recommandation doit être en direct et les critères de rôle doivent être activés. L’administrateur contrôle la famille activée, les valeurs actives et la visibilité des élèves. Les auteurs conservent les mappages de formation pertinents.

| Paramètre | Emplacement et type | Obligatoire | Valeurs par défaut ou autorisées | Utilisation |
| --- | --- | --- | --- | --- |
| id | Requête ; ID de chaîne séparés par des virgules | Non | Omis ; maximum 10 | Utiliser les ID recommendationRole complets des données [].id de ce point de terminaison ; les ID de produit ne sont pas acceptés ici |
| filter.showAllRecommendationsCriteria | Requête ; Booléen | Non | false ; true ou false | Sans ID, true lit tous les critères de rôle actifs pour le compte au lieu d’appliquer le filtrage du catalogue des élèves |
| fields[recommendationRole] | Requête ; noms de champs séparés par des virgules | Non | Omis ; id, name, description, imageUrl, pages, levels | Sélection de champ facultative ; elle n&#39;est pas répertoriée dans la table des paramètres de référence API de cette opération |

Lorsque id est présent, le paramètre show-all est ignoré. Les recherches explicites limitent toujours les résultats aux critères de rôle actif dans le compte, mais ignorent l’étape de découverte des ID visibles par défaut et sa vérification d’activation de rôle. Utilisez un appel de liste propre pour vérifier la configuration.

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**, réponse raccourcie :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

Lire `data[index].id` et `data[index].type = recommendationRole`. Utilisez ces ID dans `attributes.roles` pour les écritures de préférences, et non en tant qu&#39;attributions de rôle de compte d&#39;utilisateur.

### Recherche ciblée et recherche active

Copier les ID de rôle à partir de la liste des rôles :

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

Utilisez-les comme des alternatives distinctes. Le deuxième appel omet les ID et récupère les critères du rôle de compte actif sans filtrage du catalogue de l&#39;élève. Aucun filtre recommendationCriteria supplémentaire n’est nécessaire, même si la description de référence de l’API en mentionne un.

### Pagination, tri, inclusions et restrictions

- La pagination, le tri et l’extension include ne sont pas pris en charge. Une collection non filtrée n’est pas une page à dix enregistrements.
- Les ID de rôle incorrects ne parviennent pas à la validation. Les identifiants manquants, inactifs ou intercomptes correctement formés sont omis, ce qui peut produire un tableau de 200 unités vide.
- Les recherches ne fournissent pas le niveau de rôle sélectionné de l’élève. Les lectures de préférence portent le niveau sélectionné lorsque les niveaux sont associés à des rôles.
- Si les niveaux appartiennent à des produits, n’associez pas de niveaux à des choix de rôle dans POST ou PATCH.
- Un rôle sélectionné n’accorde pas l’accès à la formation ou l’autorisation d’agir en tant qu’administrateur, auteur ou autre utilisateur.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification ou contexte d’administration non valides | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | Critères de rôle non disponibles sur une liste propre | [Famille de critères de recherche désactivée](#disabled-lookup-criterion-family) |
| 400 | ID de rôle incorrects | [ID de critère de recherche incorrects](#malformed-lookup-criterion-ids) |
| 400 | Plus de 10 ID de requête | [Limite d&#39;ID de requête](#query-id-limit) |
| 400 | Sélecteur de champ non valide | [Clé de sélecteur de champ incorrecte](#incorrect-field-selector-key) et [valeur](#incorrect-field-selector-value) |
| 200 avec des données vides | Aucun critère actif correspondant dans ce résultat | [Recherche de critère vide](#empty-criterion-lookup) |

Pour les erreurs d&#39;en-tête, voir [Types de médias non pris en charge](#unsupported-media-types).

## Point de terminaison 3

**GET /users/{userId}/recommendationPreferences**

Lisez les préférences actuelles de produit et de rôle de l’élève connecté. Utilisez cet appel avant un POST de remplacement et pour confirmer les modifications de préférence prises en charge.

**Élève :** élève:read ; auto-apprentissage uniquement. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** Aucun corps.

### Conditions préalables et paramètres

L’expérience de recommandation doit être en direct. Obtenez l’ID utilisateur de l’appelant avec le même jeton d’élève :

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

Réponse d’identité abrégée :

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| Paramètre | Emplacement et type | Obligatoire | Valeurs sources ou autorisées | Utilisation |
| --- | --- | --- | --- | --- |
| userId | Path ; string | Oui | GET /user : data.id | Doit identifier le propre élève du jeton |
| fields[userRecommendationsPreferences] | Requête ; noms de champs séparés par des virgules | Non | identifiant, produits, rôles | Sélection de champ facultative ; omettre pour la réponse de nettoyage |

Il n&#39;y a pas d&#39;autorisation de lecture pour un utilisateur arbitraire sur ce point de terminaison. Un jeton d’administration ne peut pas lire les préférences d’une autre personne par ce chemin.

### Nettoyer la demande et la réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200 OK**, réponse raccourcie pour un compte avec des niveaux associés à des rôles :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Copiez `data.id` pour le même POST ou corps de PATCH de l&#39;élève. Le chemin utilise `89701`, tandis que le corps utilise l&#39;identifiant `userRecommendationPreferences:89701` renvoyé.

Si aucun choix n’est renvoyé, la ressource de préférence peut toujours être présente :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

Utilisez ce GET pour obtenir l’ID de ressource de préférence avant la première écriture de l’élève. Ne traitez pas les attributs vides en tant qu’utilisateur manquant ou en tant que ressource de préférence manquante.

### Pagination, tri, inclusions et restrictions

- Il s’agit d’une lecture à ressource unique, sans pagination ni paramètre de tri.
- L’extension Include n’est pas prise en charge. Les produits et les rôles sont incorporés à `data.attributes.products` et `data.attributes.roles`.
- Pour les descriptions ou les images, utilisez leurs ID complets dans des appels de produit ou de rôle distincts, comme expliqué dans [la procédure pas à pas relative aux informations associées](#include-support-and-related-information).
- Seuls les critères actifs sont renvoyés comme choix de produit et de rôle. N’associez pas une absence de choix à une définition globale manquante.
- Une sélection stockée sans niveau est lue en tant que `ADVANCED` lorsque des niveaux de cette famille sont activés. Les niveaux sont omis pour une famille sans association de niveau.
- Cette réponse ne répertorie pas les formations ignorées et n’est pas un flux de recommandations.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification ou contexte d’administration non valides | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | L’ID utilisateur diffère de l’élève du jeton | [ID d’utilisateur et de préférence en autonomie seule](#self-only-user-and-preference-ids) |
| 400 | L’expérience de recommandation n’est pas en ligne | [Fonctionnalité de recommandation non active](#recommendation-feature-not-live) |
| 400 | Sélection de champ non valide | [Clé de sélecteur de champ incorrecte](#incorrect-field-selector-key) et [valeur](#incorrect-field-selector-value) |
| 400 | En-tête d’acceptation incorrect | [Types de médias non pris en charge](#unsupported-media-types) |

Une ressource d’auto-préférence existante avec des attributs vides est une lecture réussie, pas une erreur à réparer dans l’interface utilisateur de l’administrateur ou de l’auteur.

## Point de terminaison 4

**POST /users/{userId}/recommendationPreferences**

Créez ou recréez les préférences de produit et de rôle de l’élève. **Il s&#39;agit d&#39;une opération de remplacement :** les sélections de produits et de rôles précédentes sont supprimées et remplacées par l&#39;ensemble fourni.

**Élève :** élève:write ; auto-apprentissage uniquement. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** JSON requis. Utilisez également l&#39;élève:read pour la découverte et la lecture d&#39;ID.

### Conditions préalables et ID à remplacer

1. **Développeur :** utilisez GET /user avec le jeton de l’élève pour obtenir l’ID utilisateur. Lisez GET /users/{userId}/recommendationPreferences et copiez son data.id pour le corps.
2. **Administrateur :** vérifiez que l&#39;expérience de recommandation est en ligne et identifiez chaque famille de critères activée.
3. **Administrateur :** dans l&#39;exemple principal ci-dessous, les produits et les rôles doivent être activés, avec des niveaux associés aux rôles.
4. **Développeur :** obtenez des ID de produit actifs auprès de GET /recommendationProducts et des ID de rôle actifs auprès de GET /recommendationRoles. Remplacez tous les exemples d’ID par ces valeurs de compte.
5. **Élève et développeur :** passez en revue les sélections existantes et le remplacement proposé. Incluez chaque choix de produit et de rôle que l’élève entend conserver. Chaque famille activée doit avoir au moins un choix.

| Valeur d’échantillon | Remplacer par |
| --- | --- |
| Chemin d’accès userId 89701 | GET /user : data.id pour l’élève connecté |
| Body userRecommendationsPreferences:89701 | préférences GET self : data.id pour ce même élève |
| recommendationProduct:2101 | ID de produit renvoyé par GET /recommendationProducts |
| recommendationRole:3101 | ID de rôle renvoyé par GET /recommendationRoles |
| INTERMÉDIAIRE | Niveau de rôle autorisé prévu de l’élève, pour un compte où les niveaux de rôle sont activés |

Les écritures de préférence vérifient les ID de produit et de rôle fournis par rapport aux critères de compte actifs. Ils ne créent pas de nouvelles définitions à partir de noms ou d’identifiants et n’accordent pas l’accès à la formation connexe.

### Paramètres

| Paramètre | Emplacement et type | Obligatoire | Utilisation |
| --- | --- | --- | --- |
| userId | Path ; string | Oui | L’ID utilisateur de l’élève dans GET /user |
| corps | Corps ; objet JSON | Oui | wrapper de données avec l’ID de préférence renvoyé, type=userRecommendationsPreferences et les attributs de choix de produit/rôle |

Utilisez la [référence de champ de requête](#preference-request-fields) détaillée. Le modèle de résumé de référence de l’API ne répertorie pas tous les attributs de préférence ; conservez l’enveloppe de données complète et les tableaux d’attributs affichés ci-dessous.

### Méthode, tracé et corps prêt pour le collage

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

Remplacez les exemples d’ID et confirmez les conditions préalables avant de coller ce fichier JSON dans le champ du corps de la demande :

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

Cet exemple remplace les sélections par un produit et un rôle au niveau INTERMEDIAIRE. Il ne s’agit pas d’une instruction pour ajouter ces choix à l’ensemble existant.

### Réponse réussie et confirmation

```http
HTTP/1.1 202 Accepted
```

Il n&#39;y a **aucun corps de réponse**. La liste de référence de l’API est 200 pour cette opération. La réponse est 202 Accepted (Accepté). N’analysez pas une ressource de préférence mise à jour à partir de cette réponse.

1. Appelez GET /users/89701/recommendationPreferences à l&#39;aide de l&#39;élève :read.
2. Comparez les ID de produit et de rôle retournés avec le remplacement prévu. Les choix omis lors du remplacement ne sont pas conservés.
3. Vérifiez le niveau renvoyé sur la famille associée. Utilisez des recherches de produit ou de rôle distinctes pour les descriptions et les images.

Exemple de forme de sélection après le remplacement, raccourcie :

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### Corps pour les autres configurations de compte

Utilisez uniquement la variante qui correspond aux familles activées et à l’association de niveau du compte. Chaque objet JSON ci-dessous est un **corps de remplacement**, et non une mise à jour incrémentielle. La méthode, les autorisations en libre-service uniquement, le chemin d’accès, les étapes de remplacement d’ID et la procédure de lecture ci-dessus s’appliquent à chaque variante.

#### Produits uniquement avec des niveaux de produit

**Conditions préalables :** critères de produit activés, critères de rôle désactivés et niveaux associés aux produits. Obtenez l’ID de produit auprès de GET /recommendationProducts.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### Rôles uniquement avec des niveaux de rôle

**Conditions préalables :** critères de rôle activés, critères de produit désactivés et niveaux associés aux rôles. Obtenez l’ID de rôle auprès de GET /recommendationRoles.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### Produits et rôles sans niveaux

**Conditions préalables :** les deux familles sont activées ; aucune famille n&#39;utilise de niveaux. Obtenez les deux ID à partir de leurs points de terminaison de recherche respectifs.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### Produits et rôles avec des niveaux de produit

**Conditions préalables :** les deux familles sont activées ; niveaux associés aux produits, pas aux rôles. Obtenez les deux ID à partir de leurs points de terminaison de recherche respectifs.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Pour une seule famille activée sans niveaux, omettez le membre de niveaux dans l&#39;objet de choix de cette famille. N&#39;envoyez pas une famille désactivée pour satisfaire un exemple écrit pour une configuration différente.

### Pagination, tri, inclusions et restrictions

- Aucun paramètre de pagination, de tri ou d&#39;inclusion n&#39;est pris en charge sur cette écriture. La lecture et la recherche de métadonnées sont des demandes distinctes.
- Chaque famille activée doit avoir au moins un choix en POST. Un tableau vide n&#39;est pas un moyen d&#39;ignorer une famille activée.
- Utilisez une seule entrée par ID de critère. Au maximum un niveau est accepté, et seulement sur la famille associée.
- Conservez les noms, les descriptions, les URL d’images et les liens de page en dehors du corps de l’écriture. Il ne s’agit pas de mises à jour de définitions globales.
- Le remplacement des préférences n’efface pas la liste Ignorer la recommandation de l’élève ni ne modifie les paramètres de recommandation de compte.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification incorrectes ou rôle effectif | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | L’ID du chemin ou du corps de la préférence n’est pas celui de l’appelant | [ID d’utilisateur et de préférence en autonomie seule](#self-only-user-and-preference-ids) |
| 400 | L’expérience de recommandation n’est pas en ligne | [Fonctionnalité de recommandation non active](#recommendation-feature-not-live) |
| 400 | Une famille activée est manquante dans le POST | [Sélections de POST requises](#required-post-selections) |
| 400 | Une famille fournie est désactivée | [Famille de critères de charge utile désactivée](#disabled-payload-criterion-family) |
| 400 | Niveaux mappés à la mauvaise famille | [Niveaux sur la mauvaise famille](#levels-on-the-wrong-family) |
| 400 | ID sélectionnés non valides | [ID de produit ou de rôle sélectionnés non valides](#invalid-selected-product-or-role-ids) |
| 400 | Valeurs de niveau multiples ou non valides | [Niveaux multiples](#multiple-levels-for-one-choice) et [valeur de niveau non valide](#invalid-level-value) |
| 400 | Entrées en conflit pour un ID | [Choix en double en conflit](#conflicting-duplicate-choices) |
| 400 | Enveloppe de corps, types ou JSON non valides | [Objet de données manquant](#missing-data-object), [type d’attribut](#incorrect-attribute-type) et [corps JSON](#invalid-json-body) |

Pour les erreurs de type de contenu et de type de ressource, consultez [Types de médias non pris en charge](#unsupported-media-types) et [Type de ressource de préférence non reconnu](#unrecognized-preference-resource-type).

## Point de terminaison 5

**PATCH /users/{userId}/recommendationPreferences**

Ajoutez ou mettez à jour les choix de produit ou de rôle sélectionnés sans remplacer les autres sélections de l’élève. Les entrées existantes avec les ID fournis sont mises à jour ; de nouveaux critères actifs peuvent être ajoutés.

**Élève :** élève:write ; auto-apprentissage uniquement. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** JSON requis. Utiliser l&#39;élève:read pour la découverte et la confirmation.

### Conditions préalables et paramètres

1. **Développeur :** obtenez l&#39;ID utilisateur de l&#39;appelant à partir de GET /user et l&#39;ID de préférence de corps à partir des préférences de GET self.
2. **Administrateur :** vérifiez que l&#39;expérience de recommandation est en ligne et que la famille en cours de modification est activée.
3. **Administrateur :** L&#39;exemple principal nécessite des niveaux associés aux rôles.
4. **Développeur:** copiez recommendationRole:3101 depuis GET /recommendationRoles, en le remplaçant par l&#39;ID de rôle de compte actif prévu. Utilisez l’ID d’auto-préférence renvoyé dans le corps.
5. **Élève et développeur :** vérifiez la modification prévue. Incluez un niveau explicite lorsque vous conservez ou modifiez un niveau précédemment sélectionné.

| Paramètre | Emplacement et type | Obligatoire | Utilisation |
| --- | --- | --- | --- |
| userId | Path ; string | Oui | Identité de l’appelant du GET /utilisateur |
| corps | Corps ; objet JSON | Oui | enveloppeur de données avec l’ID de préférence de l’appelant, type=userRecommendationsPreferences, et les choix fournis |

Le PATCH ne nécessite pas la fourniture de toutes les familles activées. Un tableau de produits ou de rôles omis ou vide ne modifie pas les choix existants de cette famille.

### Méthode, tracé et corps prêt pour le collage

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Configuration requise :** rôles activés ; niveaux associés aux rôles. Remplacez l’ID utilisateur, l’ID de préférence et l’ID de rôle à l’aide des points de terminaison de découverte ci-dessus.

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

Le choix de rôle fourni est alors défini sur AVANCÉ. Les autres rôles et produits ne sont pas supprimés par omission.

### Réponse réussie et confirmation

```http
HTTP/1.1 202 Accepted
```

Il n&#39;y a **aucun corps de réponse**. La liste de référence de l’API est 200 ; la réponse correcte est 202 Accepté.

1. Lisez le GET /users/89701/recommendationPreferences avec l&#39;élève :read.
2. Recherchez le rôle mis à jour par son ID complet sous data.attributes.roles.
3. Confirmez que son niveau est AVANCÉ et comparez les autres sélections avec les préférences d’avant modification.

Partie de rôle raccourcie de la réponse de lecture ; les autres sélections ne sont pas affichées :

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### Exemple de mise à jour de produit

**Configuration requise :** produits activés et niveaux associés aux produits. Il s’agit d’une configuration alternative à l’exemple de niveau de rôle principal. Obtenir recommendationProduct:2102 de GET /recommendationProducts ; conserver la même identité d&#39;appelant et d&#39;auto-préférence.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

Confirmez le niveau du produit sélectionné via les préférences de GET. Les autres choix de produits et de rôles sont conservés, sauf s’ils sont explicitement supprimés par le DELETE.

### Définir par défaut le niveau d&#39;un rôle fourni

**Configuration requise :** rôles activés et niveaux associés aux rôles. Utilisez ce corps de texte uniquement lorsque l’élève choisit le niveau par défaut plutôt que la conservation d’un niveau précédent. Obtenez l’ID de rôle à partir de GET /recommendationRoles et l’ID de préférence à partir des préférences de GET self.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

Pour ce choix fourni, l’omission de niveaux efface le niveau stocké ; un GET de préférence utilise ADVANCED alors que les niveaux de rôle sont activés. Cela ne supprime pas le choix du rôle. Pour conserver un niveau précédent, envoyez explicitement cette valeur autorisée.

### Pagination, tri, inclusions et restrictions

- Aucune pagination, aucun tri ou extension d’inclusion n’est pris en charge sur PATCH.
- Les tableaux de familles vides ne suppriment pas les choix. Utiliser le DELETE avec les ID de critère sélectionnés pour la suppression.
- Le niveau d’un choix fourni n’est pas une mise à jour de sous-champ partielle : omettre des niveaux ne conserve pas un niveau stocké.
- Au maximum un niveau autorisé est accepté par critère fourni. Les niveaux doivent correspondre à l’association de famille du compte.
- Utilisez des ID de critère uniques dans le corps et envoyez uniquement les champs de sélection, et non les métadonnées globales.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification incorrectes ou rôle effectif | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | L’ID de préférence de chemin ou de corps n’est pas celui de l’appelant | [ID d’utilisateur et de préférence en autonomie seule](#self-only-user-and-preference-ids) |
| 400 | L’expérience de recommandation n’est pas en ligne | [Fonctionnalité de recommandation non active](#recommendation-feature-not-live) |
| 400 | Une famille fournie est désactivée | [Famille de critères de charge utile désactivée](#disabled-payload-criterion-family) |
| 400 | Niveaux mappés à la mauvaise famille | [Niveaux sur la mauvaise famille](#levels-on-the-wrong-family) |
| 400 | ID sélectionnés non valides | [ID de produit ou de rôle sélectionnés non valides](#invalid-selected-product-or-role-ids) |
| 400 | Niveaux multiples ou non valides | [Niveaux multiples](#multiple-levels-for-one-choice) et [valeur de niveau non valide](#invalid-level-value) |
| 400 | Choix en double en conflit | [Choix en double en conflit](#conflicting-duplicate-choices) |
| 400 | Enveloppe de corps, type d’attribut ou JSON non valide | [Données manquantes](#missing-data-object), [type d’attribut](#incorrect-attribute-type) et [corps JSON](#invalid-json-body) |

La règle de POST de famille activée manquante ne s&#39;applique pas au PATCH. Pour les erreurs de type d&#39;en-tête ou de ressource, consultez [Types de médias non pris en charge](#unsupported-media-types) et [Type de ressource de préférence non reconnu](#unrecognized-preference-resource-type).

## Point de terminaison 6

**DELETE /users/{userId}/recommendationPreferences**

Supprimez les préférences de produit ou de rôle sélectionnées de l’élève connecté. Cette opération supprime les sélections personnelles, et non les définitions de critères globaux du compte.

**Élève :** élève:write ; auto-apprentissage uniquement. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** Aucun corps. La requête d’ID est obligatoire.

### Conditions préalables et paramètres

1. Obtenez l’ID utilisateur de l’élève auprès de GET /user avec le même jeton d’élève.
2. Lisez GET /users/{userId}/recommendationPreferences pour identifier les ID de produit et de rôle sélectionnés à supprimer. Les ID de produit proviennent également de GET /recommendationProducts ; les ID de rôle proviennent de GET /recommendationRoles.
3. Confirmez que la suppression est l’action prévue de l’élève. L’expérience de recommandation doit être en direct.
4. Préparez au plus dix ID de critère complets par demande. Utilisez l&#39;élève:read pour inspecter le résultat par la suite.

| Paramètre | Emplacement et type | Obligatoire | Utilisation |
| --- | --- | --- | --- |
| userId | Path ; string | Oui | ID utilisateur de l&#39;appelant du GET /user |
| id | Requête ; ID de chaîne séparés par des virgules | Oui | ID de produit ou de rôle à partir des choix de préférences ou de la recherche de critère de correspondance ; 10 maximum ; les deux types peuvent être combinés |

Utilisez les chaînes complètes, y compris les préfixes recommendationProduct ou recommendationRole. La saisie de noms, de suffixes numériques ou de l’ID de ressource de préférence ne remplace pas les ID de critère.

### Demande et réponse

Remplacez les exemples d&#39;ID utilisateur et d&#39;ID de critère avant d&#39;utiliser cette demande sans corps :

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

Il n&#39;y a **aucun corps de requête ni aucun corps de réponse**. La référence API répertorie 200 pour cette opération ; la suppression réussie renvoie 204 Aucun contenu.

### Confirmer le résultat

1. Lisez GET /users/89701/recommendationPreferences à l&#39;aide de l&#39;élève :read.
2. Vérifiez que les ID de critère prévus ne font plus partie des sélections renvoyées.
3. Confirmez que d’autres choix que l’élève entend conserver sont toujours présents.

Si aucun choix actif n’est renvoyé, une réponse plus courte peut être :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

La ressource de préférence peut rester présente avec des attributs vides. Ne vous attendez pas à ce que le DELETE supprime l’utilisateur, le produit global ou la ressource de rôle.

### Pagination, tri, inclusions et restrictions

- La pagination, le tri et l’extension include ne sont pas pris en charge.
- La requête d&#39;ID requise est une liste de suppression sélectionnée, et non une page ou un filtre pour une collection renvoyée.
- La suppression d’une préférence de critère supprime également sa sélection de niveau ; il n’y a pas de paramètre de DELETE spécifique au niveau ici.
- La suppression d’un choix déjà supprimé peut toujours réussir avec 204. Ce statut ne prouve pas qu&#39;un critère global a été supprimé.
- N’utilisez pas une valeur d’ID vide pour effacer l’ensemble de la ressource de préférence. Obtenir les ID de critère prévus et envoyer des lots explicites.
- Cet appel n&#39;efface pas la formation ignorée et ne modifie pas la configuration des recommandations globales.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification incorrectes ou rôle effectif | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | userId n’est pas l’élève de l’appelant | [ID d’utilisateur et de préférence en autonomie seule](#self-only-user-and-preference-ids) |
| 400 | L’expérience de recommandation n’est pas en ligne | [Fonctionnalité de recommandation non active](#recommendation-feature-not-live) |
| 400 | requête id omise | [ID de DELETE manquants](#missing-delete-ids) |
| 400 | id ne contient aucune valeur utilisable | [ID de DELETE vierges](#blank-delete-ids) |
| 400 | Format d’ID de produit ou de rôle non valide | [ID de critère de DELETE incorrect](#malformed-delete-criterion-ids) |
| 400 | Plus de 10 ID de requête | [Limite d&#39;ID de requête](#query-id-limit) |

## Point de terminaison 7

**POST /recommendationPreferences/learningObjects/{loId}/ignore**

Ajoutez un objet d’apprentissage à la liste Ignorer de la recommandation de l’élève connecté. Utilisez cette option pour les besoins personnels d’un élève. Ne recommandez pas ce workflow et ne supprimez pas la formation du compte.

**Élève :** élève:write ; liste ignorée de l&#39;appelant. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** Aucun corps.

### Conditions préalables et paramètre

1. Utilisez le jeton de l’élève prévu et un compte sur lequel l’expérience de recommandation est en direct.
2. Choisissez une formation test existante dont l’exclusion que l’élève entend modifier.
3. Obtenez son ID complet à partir de GET /learningObjects avec la valeur filter.loTypes appropriée. Utilisez GET /learningObjects/{id} pour inspecter la formation choisie. La section [Trouver les ID dont vous avez besoin](#find-the-ids-you-need) répertorie l&#39;appel de découverte pour chaque type accepté.
4. Les types acceptés sont cours, Programme d’apprentissage et Certification. Ne soumettez pas d’assistance à la tâche et ne renommez pas le préfixe d’ID d’API d’un parcours d’apprentissage.

| Paramètre | Emplacement et type | Obligatoire | Formulaire source et accepté |
| --- | --- | --- | --- |
| loId | Path ; string | Oui | ID complet de découverte/détail des objets d’apprentissage : cours:4101, learningProgram:4201 ou certification:4301 |

L&#39;opération n&#39;a pas de paramètre userId. Le jeton d’accès détermine la liste à ignorer qui est modifiée.

### Demande et réponse sans corps

Remplacez course:4101 par l&#39;ID renvoyé complet du cours sélectionné :

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

Ne pas envoyer de corps JSON. La référence API répertorie 200 pour cette opération. La réponse réussie est **202 Accepté sans corps**.

La demande vérifie uniquement que l’ID est correctement formé, que le type est un cours, un parcours d’apprentissage ou une certification (pas une assistance à la tâche) et que les critères de recommandation sont activés pour le compte ; sinon, elle renvoie HTTP 400. Il ne vérifie **pas** que la formation existe. Un ID bien formé mais inconnu renvoie également 202. Par conséquent, HTTP 202 confirme que la demande a été acceptée et non que la formation a été trouvée.

Pour un parcours d’apprentissage ou une certification, utilisez son propre identifiant complet dans le même parcours, par exemple learningProgram:4201 ou certification:4301. Obtenez ces ID à partir des appels de découverte d&#39;objets d&#39;apprentissage correspondants, pas en modifiant le préfixe d&#39;un ID de cours.

### Confirmer l’acceptation et passer en revue l’expérience de l’élève

1. Vérifiez la réponse 202 et conservez l’ID complet de l’objet d’apprentissage dans l’enregistrement de l’action de l’application.
2. Pour vérifier l’exclusion, interrogez les mêmes objets d’apprentissage de l’élève avec `POST /learningObjects/query` et `filter.excludeIgnoredRecommendations=true` (voir le guide des API de catalogue). La liste Ignorer est appliquée uniquement par cette requête et uniquement lorsque le filtre est `true`. La valeur par défaut est `false`. Il s&#39;applique aux types d&#39;objets d&#39;apprentissage dans `filter.loTypes` (valeur par défaut `course`) et est ignoré lorsque `ids` est fourni. `GET /learningObjects` n&#39;applique pas la liste ignorer, ne l&#39;utilisez donc pas pour confirmer la modification. Ce guide ne documente aucun effet de la liste ignorer sur `GET /recommendations`.
3. Si l’élève choisit ultérieurement de supprimer l’exclusion, utilisez DELETE sur le même chemin d’accès et ID ignorés.

Il n&#39;y a pas d&#39;opération de GET de liste ignorée dans cette famille de huit opérations. Les préférences de GET self contiennent des choix de produits et de rôles, et non des objets d’apprentissage ignorés.

### Pagination, tri, inclusions et restrictions

- Un objet d’apprentissage est adressé par appel. Il n’y a pas de requête d’ID de lot, de pagination, de tri ou d’extension d’inclusion.
- L&#39;opération modifie uniquement l&#39;exclusion personnelle de l&#39;appelant. Il ne supprime pas un cours, ne supprime pas une inscription ni ne modifie l’accès au catalogue.
- L&#39;ajout d&#39;une entrée ignorée existante ne crée pas une deuxième exclusion pour le même élève et le même objet d&#39;apprentissage.
- Utilisez un ID d&#39;objet d&#39;apprentissage renvoyé pour le compte et le workflow de l&#39;élève prévus. Lisez la formation avant de modifier son exclusion.
- La configuration des critères globaux et les mappages de formation restent la propriété de l’administrateur et de l’auteur.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification incorrectes ou rôle effectif | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | ID d’objet d’apprentissage incorrect | [Format d&#39;ID d&#39;objet d&#39;apprentissage non valide](#invalid-learning-object-id-format) |
| 400 | Type non pris en charge, y compris jobAid | [Type d&#39;objet d&#39;apprentissage non pris en charge](#unsupported-learning-object-type) |
| 400 | L’expérience de recommandation n’est pas en ligne | [Fonctionnalité de recommandation non active](#recommendation-feature-not-live) |

Aucun paramètre Administrateur ou Auteur ne fait de jobAid un type accepté pour ces opérations d&#39;ignorance.

## Point de terminaison 8

**DELETE /recommendationPreferences/learningObjects/{loId}/ignore**

Supprimez un objet d’apprentissage de la liste Ignorer la recommandation de l’élève connecté. Cela supprime l’exclusion personnelle ; il ne s’agit pas d’une publication de formation, d’une inscription ou d’une opération de recommandation forcée.

**Élève :** élève:write ; liste ignorée de l&#39;appelant. **Administrateur :** non pris en charge. **Taux pris en charge :** 15 demandes par minute. **Corps de la demande :** Aucun corps.

### Conditions préalables et paramètre

1. Utilisez le jeton de l’élève prévu dans un compte où l’expérience de recommandation est en direct.
2. Réutilisez l’ID d’objet d’apprentissage complet capturé pour l’action ignorer précédente. Sa source d&#39;origine est GET /learningObjects ou GET /learningObjects/{id} ; la section [Trouver les ID dont vous avez besoin](#find-the-ids-you-need) donne des appels de découverte spécifiques au type.
3. Confirmez que l’élève a l’intention de supprimer l’exclusion. Les types acceptés restent Cours, Programme d’apprentissage et Certification.

| Paramètre | Emplacement et type | Obligatoire | Utilisation |
| --- | --- | --- | --- |
| loId | Path ; string | Oui | ID de cours complet, de parcours d’apprentissage ou de certification obtenu à partir de la découverte/des détails de l’objet d’apprentissage et conservé pour l’action ignorer |

Il n&#39;y a pas de paramètre utilisateur arbitraire ni de corps de requête.

### Demande et réponse sans corps

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

La référence API répertorie 200. La réponse réussie est **202 Accepté sans corps**. Ne confondez pas cette réponse avec le 204 renvoyé par le DELETE de préférences.

### Confirmer l’acceptation et passer en revue l’expérience de l’élève

1. Vérifiez la réponse 202 de la demande à l’aide de l’ID d’objet d’apprentissage complet prévu.
2. Mettez à jour l’enregistrement de l’application de l’action d’exclusion de cet élève.
3. Pour vérifier le résultat, interrogez les mêmes objets d’apprentissage de l’élève avec `POST /learningObjects/query` et `filter.excludeIgnoredRecommendations=true`. D’autres filtres de requête et la visibilité de l’élève s’appliquent toujours ; la suppression d’une exclusion ne force pas la formation à entrer dans les résultats.

Il n&#39;y a pas de ressource de liste d&#39;ignorance retournée à analyser. GET /users/{userId}/recommendationPreferences n&#39;expose pas cet état d&#39;exclusion.

### Pagination, tri, inclusions et restrictions

- Aucun paramètre de pagination, de tri, d’extension d’inclusion ou d’ID de lot n’est pris en charge.
- La suppression d’une entrée ignorée déjà supprimée peut toujours renvoyer 202 Accepté. La suppression d’un ID inexistant renvoie également 202.
- La demande ne modifie pas les choix de produit ou de rôle de l’élève, les critères généraux, la publication de formation ou les inscriptions.
- Utilisez le même identifiant complet qui a identifié la formation ignorée. Ne remplacez pas un titre ni un suffixe numérique.

### Erreurs et dépannage

| résultat HTTP | Condition | Dépannage |
| --- | --- | --- |
| 401 | Informations d’identification incorrectes ou rôle effectif | [Informations d&#39;identification et rôle effectif](#credentials-and-effective-role) |
| 400 | ID d’objet d’apprentissage incorrect | [Format d&#39;ID d&#39;objet d&#39;apprentissage non valide](#invalid-learning-object-id-format) |
| 400 | Type non pris en charge, y compris jobAid | [Type d&#39;objet d&#39;apprentissage non pris en charge](#unsupported-learning-object-type) |
| 400 | L’expérience de recommandation n’est pas en ligne | [Fonctionnalité de recommandation non active](#recommendation-feature-not-live) |

## Résolution des erreurs

Utilisez d&#39;abord l&#39;état HTTP, puis lisez les `title` renvoyés et `source.info` s&#39;ils sont présents. Le modèle d&#39;erreur générique dans la référence API affiche `meta.error` et `meta.detail` ; les réponses de validation pour ces opérations utilisent des champs tels que `status`, `title` et `source`. Vous n&#39;avez pas besoin d&#39;une ressource `data` ou d&#39;un wrapper d&#39;erreur universel pour lire le diagnostic.

Voici un **fragment de réponse**, et non une enveloppe d&#39;erreur complète :

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

Appliquez les étapes ordonnées pour la condition correspondante. Corrigez les problèmes de format de requête dans l’application. L’interface utilisateur d’administration Utiliser l’administrateur, Auteur ou Intégration vérifie uniquement les paramètres appartenant à ce rôle. Un auteur ne peut pas remplacer les autorisations de jeton, l’accès en libre-service uniquement ou un type d’identifiant non pris en charge.

Les messages avec `[...]` indiquent une liste variable de valeurs dans le diagnostic. Conservez le texte réel renvoyé lors du dépannage ; l’orthographe inhabituelle d’un message entre guillemets n’est pas un nom de champ de charge utile.

### Informations d’identification et rôle effectif

**HTTP:** 401. **Titre de l&#39;erreur :** `Unauthorized Access` pour une incompatibilité de rôle.

**S&#39;applique à :** les huit opérations.

1. Développeur : vérifiez que l’autorisation contient un jeton d’accès d’élève valide et que la demande utilise l’hôte régional attribué au compte.
2. Administrateur de l’intégration : dans Applications, vérifiez les autorisations en lecture ou en écriture de l’élève de l’application pour cette opération. Une subvention d’administrateur ne remplace pas l’accès d’élève.
3. Développeur et administrateur d’intégration : autorisez l’élève prévu avec les subventions requises. La sélection de Élève dans la référence API modifie la vue de documentation et non le jeton.

**Propriétaire de l&#39;interface utilisateur et cochez :** Administrateur de l&#39;intégration > Les applications possèdent les autorisations des applications. Les paramètres du compte de l’administrateur ou de l’auteur ne corrigent pas un jeton non valide ni ne remplacent les règles d’autonomie uniquement.

### ID d’utilisateur et de préférence en libre-service uniquement

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `User different from requested user Id`

**S&#39;applique à :** les quatre opérations de préférence ; le POST/PATCH vérifie également l&#39;ID de préférence du corps.

1. Développeur : appelez GET /user avec le même jeton d’élève et utilisez son data.id en tant qu’ID utilisateur dans le chemin.
2. Développeur : appelez les préférences de GET self et copiez son data.id dans un POST/corps de PATCH. N’utilisez pas l’ID d’un autre utilisateur ou l’ID utilisateur brut comme ID de ressource de préférence.
3. Administrateur de l’intégration : confirmez que l’élève prévu a autorisé l’application. Corrigez le contexte de l’appelant au lieu de transférer une cible arbitraire sous un jeton d’administration.

**Propriétaire de l&#39;interface utilisateur et vérification :** l&#39;administrateur d&#39;intégration > Applications est la vérification d&#39;autorisation applicable. L’administrateur/l’auteur ne peut pas autoriser la modification d’un autre élève via ces points de terminaison.

### La fonctionnalité de recommandation n’est pas active

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**S&#39;applique à :** les préférences du GET/DELETE utilisent le premier message ; les préférences du POST/PATCH et les opérations ignorer utilisent le second.

1. Administrateur : dans Recommendations, distinguez la configuration terminée de la mise en ligne. Examinez la configuration du compte et les données avant de prendre une décision d’activation permanente.
2. Réussite pour les administrateurs et les clients : terminez la préparation des données de recommandation documentée et le workflow de configuration du compte si nécessaire. Ne demandez pas à un auteur de modifier l’état d’activation du compte.
3. Développeur : réessayez le GET d’élève propre approprié une fois le compte prêt, puis préparez l’écriture à l’aide des ID actuels et des familles configurées.

**Propriétaire de l’interface utilisateur et cochez :** Administrateur > Recommendations possède Go live. La mise en ligne est permanente ; il n’y a pas de restauration d’API via le DELETE de préférences.

### Famille de critères de recherche désactivée

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**S&#39;applique à :** la recherche de produit ou de rôle sans ID explicites.

1. Administrateur : recherchez dans Recommendations la fonctionnalité en direct et la famille de produits ou de rôles activée correspondant au point d’entrée défaillant.
2. Développeur : utilisez la recherche pour une famille activée. N’ajoutez pas d’ID ou de filtre non documenté simplement pour que la vérification de la configuration propre réussisse.
3. Administrateur : si la famille est destinée à l&#39;expérience de l&#39;élève, vérifiez ses valeurs actives et sa configuration avant de répéter l&#39;appel de nettoyage.

**Propriétaire de l&#39;interface utilisateur et cochez :** l&#39;administrateur > Recommendations contrôle les familles activées et les critères actifs. Les mappages de formation des auteurs n’activent pas une famille de comptes désactivée.

### ID de critère de recherche incorrect

**HTTP:** 400. **Titre de l&#39;erreur :** `Incorrect field value`.

**Texte ou valeur de diagnostic :**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**S&#39;applique à :** GET /recommendationProducts et GET /recommendationRoles avec des ID.

1. Développeur : lire les ID à partir des données [].id du point de terminaison de recherche correspondant. Conservez chaque identifiant recommendationProduct ou recommendationRole complet sous forme de chaîne.
2. Développeur : ne mélangez pas les ID de rôle dans une recherche de produit ou les ID de produit dans une recherche de rôle. Supprimez les noms, les suffixes numériques et les valeurs incorrectes.
3. Administrateur : si une valeur attendue ne peut pas être retrouvée, vérifiez son statut actif dans Recommendations. Cette opération est distincte de la correction du format d’ID.

**Propriétaire et vérification de l&#39;interface utilisateur :** Le développeur corrige les entrées incorrectes. Admin > Recommendations ne concerne que l’activation ou non du critère prévu. Aucun paramètre de l’interface utilisateur ne modifie le format d’identifiant accepté.

### Limite d’ID de requête

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Max number of ids that can be passed at a time is 10`

**S&#39;applique à :** les requêtes de recherche de produit, de rôle et d&#39;ID de DELETE de préférences.

1. Développeur : divisez les ID en lots d’au plus dix valeurs séparées par des virgules.
2. Développeur : supprimez les valeurs vides ou en double avant l’envoi ; les valeurs répétées sont toujours prises en compte dans la limite de la requête envoyée.
3. Développeur : traitez le lot suivant sous la forme d’une demande distincte et respectez le taux de demande publié. N’ajoutez pas de paramètre de page pour augmenter la limite des ID.

**Propriétaire de l&#39;interface utilisateur et vérification :** Aucun paramètre d&#39;interface utilisateur administrateur/auteur ne relève cette limite de requête. Il s’agit d’une correction de demande appartenant au développeur.

### Sélections de mots de POST requises

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**S&#39;applique à :** le POST de préférences uniquement. La formulation ci-dessus est le texte de diagnostic.

1. Administrateur : confirmez les familles de critères activées dans Recommendations.
2. Développeur et élève : incluez au moins un choix actif prévu pour chaque famille activée dans le POST de remplacement. Obtenez les ID de produit à partir de GET /recommendationProducts et les ID de rôle à partir de GET /recommendationRoles.
3. Développeur : utilisez plutôt le PATCH lorsque l’action prévue consiste à mettre à jour les choix sélectionnés sans remplacer l’ensemble complet. Ne traitez pas une baie de disques vide de la famille activée en POST comme facultative.

**Propriétaire de l&#39;interface utilisateur et cochez :** l&#39;administrateur > Recommendations établit les familles activées. Le développeur corrige le corps de remplacement ; le minimum de configuration globale du produit du compte n’est pas une exigence pour deux choix d’élèves.

### Famille de critères de charge utile désactivée

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**S&#39;applique à :** le POST ou le PATCH de préférences lorsque cette famille désactivée est fournie.

1. Administrateur : identifiez la configuration de produit/rôle activée dans Recommendations.
2. Développeur : supprimez la famille désactivée du corps et utilisez l’exemple spécifique à la configuration correspondante. Conservez les sélections requises par POST pour les familles activées.
3. Administrateur : si une configuration différente est prévue, consultez d’abord la configuration du compte prise en charge. Ne demandez pas à l’auteur d’activer une famille via un mappage de formation.

**Propriétaire de l’interface utilisateur et vérifiez :** administrateur > Recommendations possède la configuration de la famille. Le développeur ne doit pas envoyer une famille désactivée simplement parce qu&#39;elle apparaît dans un exemple pour une autre configuration.

### Niveaux sur la mauvaise famille

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**S&#39;applique à :** le POST/PATCH de préférences lorsque des niveaux sont fournis sur une famille qui n&#39;a pas d&#39;association de niveaux.

1. Administrateur : vérifiez si les niveaux sont associés aux produits, aux rôles ou à aucun de ces éléments dans Recommendations.
2. Développeur : supprimez les niveaux de la famille non associée. Lorsque les niveaux sont activés, envoyez au maximum un message de type BEGINNER, INTERMEDIATE ou ADVANCED pour chaque choix fourni.
3. Auteur : examinez les mappages de recommandations de la formation pour la configuration prévue une fois que l’administrateur a confirmé l’association. Cela n&#39;autorise pas une association de charge utile différente.

**Propriétaire de l’interface utilisateur et vérifiez :** l’administrateur > Recommendations possède une association de niveau ; les paramètres de formation de l’auteur possèdent leurs mappages de formation. N&#39;envoyez pas de niveaux sur les deux familles.

### ID de produit ou de rôle sélectionnés non valides

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**S&#39;applique à :** le POST/PATCH de préférences lorsque les sélections fournies ne font pas partie des critères de compte actifs.

1. Développeur : redécouvrez les ID via le produit ou le GET de rôle correspondant avec le contexte de compte de l’élève. Lorsque vous utilisez l&#39;option all-active, omettez les ID et utilisez filter.showAllRecommendationsCriteria=true.
2. Administrateur : dans Recommendations, vérifiez que chaque critère prévu est actif et non pas simplement présent en tant que valeur inactive ou retirée. Les nouvelles valeurs ajoutées après la mise en service sont désactivées.
3. Développeur : remplacez les ID de compte obsolètes ou incorrects, conservez l’ID d’auto-préférence dans son GET et envoyez uniquement les sélections actives prévues. Ne créez pas d’ID à partir d’un nom de critère.

**Propriétaire de l’interface utilisateur et vérifiez :** l’administrateur > Recommendations possède des valeurs globales actives. Les mappages de formation d&#39;auteur ne rendent pas un critère global inactif sélectionnable par cette écriture.

### Plusieurs niveaux pour un seul choix

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `More than one levels supplied : [...]`

**S&#39;applique à :** le POST/PATCH de préférences lorsqu&#39;un choix fourni comporte plusieurs niveaux.

1. Développeur et élève : choisissez un niveau prévu pour le critère et envoyez un tableau de niveaux à un élément.
2. Administrateur : confirmez que les niveaux sont associés à la famille en cours de modification. Ce paramètre n’augmente pas le nombre de niveaux par choix de préférence.
3. Développeur : lisez à nouveau la préférence après l’écriture corrigée pour vérifier l’ID de critère et le niveau sélectionnés.

**Propriétaire et vérification de l’interface utilisateur :** Administrateur > Recommendations est la vérification de l’association de niveau. Aucun paramètre de l’interface utilisateur Administrateur/Auteur ne permet de valider un tableau de préférences à plusieurs niveaux ici.

### Valeur de niveau non valide

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Invalid level supplied : [...]`

**S&#39;applique à :** le POST/PATCH de préférences lorsqu&#39;une valeur de niveau fournie n&#39;est pas valide.

1. Développeur : utilisez la valeur exacte sensible à la casse BEGINNER, INTERMEDIATE ou ADVANCED dans un tableau de niveaux, et non une étiquette d’affichage translatée ou une étiquette personnalisée.
2. Administrateur : vérifiez que la famille possède une association de niveaux ; supprimez les niveaux lorsqu’ils ne sont pas configurés pour cette famille.
3. Développeur : envoyez le corps corrigé et confirmez le niveau effectif via les préférences de GET self.

**Propriétaire de l’interface utilisateur et cochez :** Administrateur > Recommendations possède l’association. Ni l’administrateur ni l’auteur ne peuvent ajouter un littéral arbitraire de nouveau niveau d’API via une étiquette d’interface utilisateur renommée.

### Choix en double en conflit

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**S&#39;applique à :** POST/PATCH de préférences avec des entrées en conflit pour le même critère.

1. Développeur : comparez tous les ID de critère fournis et conservez un objet de choix par ID.
2. Développeur et élève : résolvez différents niveaux pour le même ID avant l’envoi. Supprimez les métadonnées descriptives de l’écriture ; envoyez uniquement l’ID de sélection et le niveau applicable.
3. Développeur : reconstruisez le corps de remplacement ou de mise à jour prévu, puis utilisez un GET de préférences pour confirmer le résultat.

**Propriétaire et vérification de l&#39;interface utilisateur :** aucune modification de l&#39;interface utilisateur de l&#39;administrateur/auteur n&#39;est nécessaire pour les entrées de demande en double. Le développeur et l’élève résolvent la sélection prévue.

### Objet de données manquant

**HTTP:** 400. **Titre de l&#39;erreur :** `Data object missing`.

**S&#39;applique à :** le POST/PATCH de préférences lorsque l&#39;enveloppe de données requise est manquante.

1. Développeur : utilisez l’exemple JSON autonome complet avec un objet de données de niveau supérieur, pas uniquement des produits/rôles ou uniquement des attributs.
2. Développeur : placez l’identifiant, le type et les attributs dans les données. Obtenez l’ID de préférence à partir des préférences GET self et utilisez type=userRecommendationsPreferences.
3. Développeur : confirmez que la demande est envoyée au format JSON avec le type de contenu documenté, puis réessayez le corps corrigé.

**Propriétaire de l&#39;interface utilisateur et vérifiez :** Aucun paramètre d&#39;interface utilisateur administrateur/auteur répare un wrapper JSON manquant. Il s’agit d’une correction de charge utile appartenant au développeur.

### Type d’attribut incorrect

**HTTP:** 400. **Titre de l&#39;erreur :** `Field Type incorrect`.

**S&#39;applique à :** le POST/PATCH de préférences lorsqu&#39;un attribut analysé a un type incorrect.

1. Développeur : conservez les ID d’utilisateur et de critère sous forme de chaînes. Envoyez des produits/rôles sous la forme de tableaux d’objets et de niveaux de choix sous la forme d’un tableau de chaînes, et non d’une chaîne de niveau scalaire.
2. Développeur : comparez le corps avec la section [Champs de demande de préférence](#preference-request-fields) et supprimez les métadonnées de réponse uniquement. D’autres formes de corps mal formées peuvent produire une erreur d’entrée générique. Par conséquent, ne diagnostiquez pas uniquement par un nom de champ.
3. Développeur : réessayez le corps JSON corrigé et inspectez le statut HTTP et les informations de diagnostic renvoyés.

**Propriétaire de l&#39;interface utilisateur et vérifier :** Aucun administrateur/auteur ne modifie les types de champs JSON de l&#39;interface utilisateur. Le développeur corrige le format de la demande.

### Corps JSON non valide

**HTTP:** 400. **Titre de l&#39;erreur :** `Invalid format supplied for attributes/body, please check your input payload`.

**S&#39;applique à :** JSON illisible ou mal formé pour le POST/PATCH de préférences.

1. Développeur : utilisez un corps complet prêt pour le collage. Vérifiez les noms de propriété et les chaînes entre guillemets doubles, les accolades/crochets équilibrés et l’absence de virgules à la fin.
2. Développeur : vérifiez Content-Type et assurez-vous que le corps du document est au format JSON et non un document ou un champ de formulaire JSON entre guillemets.
3. Développeur : remplacez les exemples d’ID par les ID de chaîne renvoyés par le compte et soumettez la demande corrigée.

**Propriétaire de l&#39;interface utilisateur et vérifiez :** aucune modification de l&#39;interface utilisateur administrateur/auteur ne corrige la syntaxe JSON. L’implication de l’administrateur d’intégration est nécessaire uniquement pour un problème d’informations d’identification ou d’autorisation distinct.

### ID de DELETE manquants

**HTTP:** 400. **Titre de l&#39;erreur :** `Missing Parameter`.

**Texte ou valeur de diagnostic :**

- `ids`

**S&#39;applique à :** le DELETE de préférences lorsque la requête d&#39;id requise est absente.

1. Développeur : lisez les préférences actuelles et identifiez les ID de produit/rôle sélectionnés à supprimer.
2. Développeur : ajoutez une requête d’ID non vide avec au plus dix ID de critère séparés par des virgules.
3. Développeur : n’envoyez aucun corps JSON et confirmez les choix restants avec les préférences GET self.

**Propriétaire de l&#39;interface utilisateur et vérification :** Aucun paramètre d&#39;interface utilisateur administrateur/auteur ne remplace un paramètre de requête manquant. Le développeur fournit la requête.

### ID de DELETE vides

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `No valid criteria Ids supplied!`

**S&#39;applique à :** le DELETE de préférences lorsque la requête ne contient aucun ID de critère non vide.

1. Développeur : n’envoyez pas une valeur d’ID vide en raccourci pour effacer les préférences.
2. Développeur et élève : sélectionnez les choix existants prévus dans les préférences GET self ; s’il n’y a pas de choix à supprimer, aucune demande de suppression n’est nécessaire.
3. Développeur : soumettez des ID non vides explicites par lots d’au plus dix et lisez à nouveau les préférences.

**Propriétaire de l&#39;interface utilisateur et cochez :** Aucune modification de l&#39;interface utilisateur Administrateur/Auteur n&#39;est nécessaire pour les valeurs de requête vides. Le développeur prépare une véritable demande de suppression sélectionnée.

### ID de critère de DELETE incorrect

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Invalid criteria Ids supplied : [...]`

**S&#39;applique à :** le DELETE de préférences lorsqu&#39;un ID n&#39;est pas un identifiant de critère de produit ou de rôle.

1. Développeur : copiez les ID recommendationProduct ou recommendationRole complets à partir des préférences personnelles ou de la recherche correspondante.
2. Développeur : ne placez pas d’ID utilisateur, d’ID de ressource de préférence, d’ID d’objet d’apprentissage ou de nom de critère dans cette requête.
3. Développeur : envoyez les ID corrigés séparés par des virgules sans corps de la demande et inspectez les choix restants par la suite.

**Propriétaire de l&#39;interface utilisateur et cochez :** Aucun paramètre d&#39;interface utilisateur administrateur/auteur ne modifie la grammaire de l&#39;ID de critère. Utilisez Admin > Recommendations uniquement si une valeur globale prévue ne peut pas être retrouvée.

### Format d&#39;ID d&#39;objet d&#39;apprentissage non valide

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Either LO id is blank or not as per public api specification`

**S&#39;applique à :** les deux ignorent les opérations.

1. Développeur : obtenez l&#39;ID d&#39;objet d&#39;apprentissage complet à partir de GET /learningObjects en utilisant le filtre de type approprié, puis inspectez-le avec GET /learningObjects/{id}.
2. Développeur : utilisez l’ID de cours, de programme d’apprentissage ou de certification renvoyé dans loId. N’utilisez pas de titre, de numéro brut ou de préfixe modifié.
3. Administrateur et auteur : si la formation prévue est introuvable lors de la découverte, consultez son accès au catalogue et la publication de la formation. Ces vérifications ne corrigent pas une chaîne mal formée ; le développeur fournit toujours l&#39;ID retourné correct.

**Propriétaire de l&#39;interface utilisateur et vérifiez :** le développeur corrige le formatage d&#39;ID. L’administrateur est propriétaire de l’accès au catalogue ; l’auteur est propriétaire de la formation et de la publication prévues, sans autorisation préalable.

### Type d&#39;objet d&#39;apprentissage non pris en charge

**HTTP:** 400. **Titre de l&#39;erreur :** `Bad request. Check url, params and headers`.

**Texte ou valeur de diagnostic :**

- `Lo type supplied is not valid`

**S&#39;applique à :** les deux ignorent les opérations, y compris les demandes qui utilisent jobAid.

1. Développeur : choisissez un cours, un parcours d’apprentissage ou une certification pour ce workflow ignorer pris en charge.
2. Développeur : découvrez l’ID approprié via GET /learningObjects avec sa valeur filter.loTypes explicite et conservez le préfixe retourné.
3. Administrateur et auteur : laissez les assistances à la tâche en dehors de ce workflow ignorer. Ne renommez pas leurs ID et ne modifiez pas les autorisations du compte pour que ce point de terminaison les accepte.

**Propriétaire et vérification de l&#39;interface utilisateur :** il n&#39;existe aucun paramètre d&#39;interface utilisateur Administrateur/Auteur qui active l&#39;assistance à la tâche pour ces deux opérations.

### Touche de sélecteur de champ incorrecte

**HTTP:** 400. **Titre de l&#39;erreur :** `Incorrect field key`.

**S&#39;applique à :** les trois opérations de GET lorsqu&#39;un sélecteur de champs utilise une clé de ressource non valide.

1. Développeur : utilisez des champs[recommendationProduct], des champs[recommendationRole] ou des champs[userRecommendationsPreferences] pour la lecture appropriée.
2. Développeur : conservez l’orthographe exacte du type de ressource plutôt qu’une catégorie d’interface utilisateur renommée ou un nom de point d’entrée pluralisé.
3. Développeur : supprimez le sélecteur et effectuez un nouveau GET si la sélection des champs n’est pas nécessaire.

**Propriétaire de l&#39;interface utilisateur et cochez :** Aucune modification de l&#39;interface utilisateur par l&#39;administrateur/l&#39;auteur ne corrige une clé de ressource API. Il s’agit d’une correction de requête appartenant au développeur.

### Valeur de sélecteur de champ incorrecte

**HTTP:** 400. **Titre de l&#39;erreur :** `Incorrect field value`.

**S&#39;applique à :** les trois opérations de GET lorsqu&#39;un nom de champ demandé n&#39;est pas valide.

1. Développeur : utilisez les noms de champ répertoriés pour ce modèle dans la table de paramètres du point de terminaison. N’utilisez pas un chemin d’accès data.attributes complet comme nom de champ.
2. Développeur : conservez l’ID de critère intégré lors de la correspondance de type et d’ID suivante.
3. Développeur : omettez la sélection des champs pour une réponse propre lors du diagnostic des valeurs absentes.

**Propriétaire et vérification de l&#39;interface utilisateur :** renommer les critères de l&#39;interface utilisateur n&#39;ajoute pas de nouveau champ API. Aucun paramètre d’administrateur/auteur ne corrige un nom de champ non valide.

### Types de médias non pris en charge

**HTTP:** 400. **Titre de l&#39;erreur :** `Unsupported Media Types`.

**S&#39;applique à :** demandes dont les en-têtes de média ne sont pas acceptés pour l&#39;opération.

1. Développeur : utilisez Accepter : application/vnd.api+json;charset=UTF-8 pour la réponse.
2. Développeur : pour le POST/PATCH de préférences, envoyez le corps JSON avec Content-Type : application/vnd.api+json;charset=UTF-8. N’ajoutez pas de corps JSON aux appels d’ignorance ou au DELETE de préférences avec chemin d’accès uniquement.
3. Développeur : URL de demande Inspect, méthode, en-têtes et corps réel dans la référence API, avec les secrets biffés.

**Propriétaire de l&#39;interface utilisateur et cochez :** Aucun paramètre d&#39;interface utilisateur administrateur/auteur ne corrige les en-têtes de média. Le développeur corrige la requête HTTP. L’administrateur d’intégration vérifie les autorisations uniquement en cas d’échec d’autorisation distinct.

### Validation de page sur une pagination non prise en charge

**HTTP:** 400. **Titres d’erreur :** `Page limit exceeded` pour une limite fournie excessive ; `Bad request. Check url, params and headers` pour des valeurs de page négatives.

**Texte ou valeur de diagnostic :**

- `10` pour une limite de pages fournie excessive.

**S&#39;applique à :** un paramètre de page non pris en charge peut toujours échouer à la validation. Ces opérations n&#39;implémentent pas la pagination.

1. Développeur : supprimez page[limit], page[offset], page[cursor] et effectuez un tri à partir de ces huit opérations plutôt que de réduire le format de la page et de supposer que la réponse est paginée.
2. Développeur : utilisez au maximum dix ID pour les recherches de critères ciblés ou les suppressions de préférences. Pour une liste de découverte d’API différente, suivez ses propres règles de pagination.
3. Développeur : faites une demande propre et inspectez le résultat à l’aide de la liste correcte ou d’une enveloppe à ressource unique.

**Propriétaire et vérification de l&#39;interface utilisateur :** Aucun paramètre d&#39;interface utilisateur administrateur/auteur n&#39;active la pagination dans cette famille ou valide les valeurs de page négatives.

### Type de ressource de préférence non reconnu

**HTTP:** 400. **Titre de l&#39;erreur :** `Model path doesn't exist`.

**S&#39;applique à :** un data.type non reconnu dans un corps de préférence. Un autre type de ressource inscrit peut produire une erreur d&#39;entrée générique.

1. Développeur : utilisez data.type=userRecommendationsPreferences avec exactement cette orthographe.
2. Développeur : copiez le même ID de préférence de l’élève à partir des préférences de GET self et conservez les produits/rôles dans data.attributes.
3. Développeur : remplacez un corps préparé pour une autre famille d’API par l’exemple de préférence autonome, puis réessayez avec l’autorisation d’élève appropriée.

**Propriétaire de l&#39;interface utilisateur et cochez :** le paramètre d&#39;interface utilisateur Aucun administrateur/auteur ajoute un nouveau type de ressource de préférence. Le développeur corrige le corps.

### Erreur d’entrée générique

**HTTP:** 400. **Titre de l&#39;erreur :** `Generic Error. Check your input.`.

**S&#39;applique à :** autres formes ou conversions d&#39;entrée non valides qui ne fournissent pas de diagnostic plus spécifique.

1. Développeur : comparez la méthode, l’hôte régional, les ID de chemin d’accès, les noms de requête et la structure de données/d’ID/type JSON requise à l’exemple de cette opération.
2. Développeur : supprimez les paramètres non pris en charge et les champs de corps en réponse seule. Reconstruisez le corps avec les ID de chaîne et les tableaux documentés.
3. Développeur : Effectuez le GET propre approprié pour vérifier l&#39;appelant et les critères. Si vous avez besoin d’aide, partagez la méthode/le chemin d’accès, l’état et le diagnostic biffé plutôt que les informations d’identification ou une réponse complète de l’utilisateur.

**Propriétaire de l’interface utilisateur et vérifiez :** le développeur corrige la forme de la demande. Admin > Recommendations est pertinent pour la configuration du compte ; Integration Admin > Applications est pertinent pour un problème d’autorisation distinct. Ni l’un ni l’autre ne peut se substituer à une saisie valide.

### Recherche de critère vide

**HTTP:** 200. **Résultat :** collection vide réussie ; aucun titre d&#39;erreur n&#39;est attendu.

**Forme de réponse :** `data` est un tableau vide.

**S&#39;applique à :** la recherche de produit ou de rôle sans critère renvoyé.

1. Développeur : supprimez les ID et la sélection des champs pour essayer une liste propre. Confirmez le même contexte d’élève/de compte plutôt que d’interpréter une recherche d’ID vide comme un inventaire global.
2. Administrateur : passez en revue la fonctionnalité en direct, la famille activée et les valeurs actives dans Recommendations. Pour le filtrage d’élève par défaut, vérifiez également l’accès au catalogue de l’élève.
3. Auteur : vérifiez les mappages de produit ou de rôle de la formation prévue où des critères liés au catalogue sont attendus.
4. Développeur : utilisez filter.showAllrecommendationCriteria=true sans ID lorsque le workflow nécessite des critères de compte actifs plutôt que l’ensemble par défaut filtré par l’élève. Conservez une correspondance manquante non résolue au lieu d’inventer des métadonnées.

**Propriétaire de l&#39;interface utilisateur et vérification :** l&#39;administrateur possède la configuration des recommandations, les valeurs actives et les catalogues ; l&#39;auteur possède les mappages de formation. Un tableau de 200 vides n’est pas un problème de format de jeton et ne prouve pas qu’il n’existe aucun critère global.

## Notes d’utilisation importantes

| Rubrique | Ce qu’il faut savoir |
| --- | --- |
| Données personnelles par rapport aux données globales | Les écritures de préférence modifient les sélections de l’élève. L’administrateur gère les valeurs globales de produit/rôle et la configuration du compte |
| Rôles et subventions OAuth | Un rôle de recommandation est une catégorie d’intérêts, pas un rôle de compte ni une autorisation OAuth |
| sécurité des POST | POST remplace le produit et l’ensemble de rôles. Incluez tous les choix destinés à rester. |
| sécurité des PATCH | Les baies de familles vides ou omises ne suppriment pas les choix. Un niveau omis sur un choix fourni efface le niveau stocké |
| Niveaux effectifs | La préférence lue utilise ADVANCED pour une sélection sans niveau stocké lorsque cette famille a des niveaux activés |
| Suppression | Le DELETE de préférences nécessite des ID de critère explicites. Ignorer le DELETE nécessite un ID d&#39;objet d&#39;apprentissage. Ni la formation globale ni les critères de compte ne sont supprimés |
| Valeurs actives | Les nouveaux critères ajoutés après le démarrage de la mise en service sont inactifs ; l’existence dans l’interface utilisateur d’administration seule ne suffit pas |
| Lectures vides | Les ID de recherche manquants, inactifs ou hors de portée peuvent être omis. N’utilisez pas un résultat vide comme preuve de suppression globale |
| Informations connexes | Les produits/rôles sont des attributs de préférence incorporés. Lire les descriptions et les images via des recherches distinctes, sans inclure |
| Suite | Ces huit opérations n’ont pas d’interface de pagination ou de curseur. Les curseurs utilisés par une autre API ne sont pas des points de contrôle de synchronisation durables |
| Organismes de réussite | Le POST/PATCH de préférences et les deux actions ignorer renvoient vide 202 ; le DELETE de préférences renvoie vide 204 |

Avant de répéter une modification après un résultat de réseau incertain, vérifiez l&#39;état pertinent et l&#39;élève prévu. Gardez une distinction claire entre le remplacement de choix, la suppression de choix et la suppression d’une exclusion de formation.

## Création de workflows communs

### Configuration d’un écran de préférences d’élève

1. **Administrateur et auteur :** terminez la configuration des recommandations en direct, les valeurs de critère actives et les mappages de formation prévus.
2. **Administrateur de l&#39;intégration :** enregistrez une application avec les autorisations de lecture et d&#39;écriture de l&#39;élève nécessaires pour ce workflow.
3. **Développeur :** appelez GET /user et conservez le data.id de l’élève connecté pour userId.
4. **Développeur :** appelez les préférences de GET et conservez son data.id pour le corps du POST, même si les attributs actifs sont vides.
5. **Développeur :** chargez les listes de produits et de rôles pour les familles activées. Utilisez les listes visibles par défaut de l’élève ou l’option documentée tous les actifs appropriée à l’écran des préférences.
6. **Élève :** choisissez des produits, des rôles et un niveau autorisé pour la famille associée.
7. **Développeur :** envoyez le corps de remplacement applicable à partir du point de terminaison 4 et comparez les choix renvoyés via les préférences GET self.

Ne modifiez pas les clés API et les types de ressources si l’interface utilisateur utilise des étiquettes telles que Rubriques ou Régions. Obtenir les ID de critère à partir des réponses de leur liste ; ne pas les dériver des noms d’affichage.

### Modifier une préférence sans perdre les autres

1. Lire la ressource d’auto-préférence actuelle et identifier le choix à modifier par son ID complet.
2. Obtenez cet ID de critère à partir de la liste de produits ou de rôles correspondante s’il doit être redécouvert.
3. Utilisez l’exemple de PATCH approprié. Omettez les choix sans rapport au lieu d’envoyer un POST de remplacement.
4. Inclure explicitement le niveau effectif prévu dans un choix de niveau activé fourni.
5. Lisez à nouveau la ressource des préférences et comparez à la fois le choix modifié et les choix devant rester.

Un tableau de familles vide dans le PATCH n&#39;est pas une commande de suppression. Utilisez plutôt le workflow de suppression sélectionnée.

### Supprimer les choix sélectionnés par lots

1. Lisez les préférences de GET et identifiez les ID de produit/rôle que l’élève souhaite supprimer.
2. Utilisez un DELETE de préférences avec au plus dix ID séparés par des virgules, en mélangeant les ID de produit et de rôle uniquement lorsque cela est prévu.
3. Vérifiez que la version 204 est vide et lisez à nouveau la ressource de préférence.
4. Pour les suppressions supplémentaires, formez le lot explicite suivant à partir des ID prévus restants.
5. Arrêtez-vous lorsque les suppressions prévues sont terminées. N&#39;envoyez pas de requête d&#39;ID vide et n&#39;implémentez pas de boucle de curseur pour cette famille.

Ce workflow supprime les choix personnels. Les définitions de critères de l&#39;administrateur restent distinctes.

### Ignorer une recommandation et supprimer l’exclusion ultérieurement

1. Choisissez la formation existante prévue pour le workflow de l&#39;élève et obtenez son ID à partir de l&#39;appel de découverte d&#39;objet d&#39;apprentissage pertinent dans la section [Trouver les ID dont vous avez besoin](#find-the-ids-you-need).
2. Inspect a choisi la formation avec GET /learningObjects/{id} et conserve l’ID et le contexte de type exactement renvoyés.
3. Ajoutez l’exclusion avec le POST /recommendationPreferences/learningObjects/{loId}/ignore à l’aide du jeton de l’élève et sans corps de demande.
4. Vérifiez la réponse 202 vide. Pour confirmer l’exclusion, exécutez `POST /learningObjects/query` pour le même élève avec `filter.excludeIgnoredRecommendations=true`.
5. Si l’élève supprime l’exclusion, utilisez le DELETE sur le même chemin d’accès et complétez l’ID, à nouveau sans corps.

L’enregistrement de l’action de l’application et l’interface utilisateur des élèves sont distincts du GET des préférences. Ce GET n’expose pas une liste de formations ignorées. La suppression d’une exclusion n’est pas une commande de publication, d’inscription ou de recommandation forcée de la formation.

### Lire les métadonnées de préférence plus riches

1. Commencez par les préférences GET self sans sélection ni inclusion de champ.
2. Lisez les ID de produit et de rôle incorporés sous data.attributes.
3. Regroupez les ID de produit et les ID de rôle séparément en lots de dix maximum.
4. Utilisez GET /recommendationProducts?ids=... et GET /recommendationRoles?ids=... avec les ID copiés réels.
5. Faites correspondre chaque choix par le type de ressource attendu et son ID complet. Lire les attributs de l&#39;objet de recherche correspondant pour sa description ou son URL d&#39;image.
6. Conservez une correspondance manquante non résolue et vérifiez les critères actifs auprès de l’administrateur au lieu de joindre les métadonnées d’une autre ressource par position de baie.

Voir [Inclure l&#39;assistance et les informations associées](#include-support-and-related-information) pour une demande complète et des exemples JSON. Il s’agit d’appels de lecture distincts, et non d’une extension include imbriquée.

### Conserver le niveau prévu pendant une modification

1. Lisez le choix de préférence actuel et son niveau effectif pour la famille associée au compte.
2. Confirmez le niveau prévu de l’élève avant de modifier ce choix.
3. Envoyez le niveau explicitement avec le choix fourni lorsque la conservation est prévue.
4. Utilisez la variante du PATCH avec ID uniquement uniquement lorsque l’élève utilise le niveau par défaut.
5. Lisez la sélection et comparez son niveau. Ne confondez pas l’effacement d’un niveau avec la suppression du choix du critère.

## Préparation pour le lancement

- **Administrateur :** confirmez l&#39;expérience de recommandation en direct et l&#39;environnement de compte pris en charge. Considérez la mise en ligne comme une décision de compte permanente.
- **Administrateur :** confirmez les familles activées, les valeurs actives et l&#39;association au niveau du produit/rôle. Passez en revue les valeurs inactives nouvellement ajoutées avant de les exposer dans le flux de sélection des élèves.
- **Auteur :** vérifiez les mappages de formation et la publication prévus ; **L&#39;administrateur** vérifie l&#39;accès au catalogue pertinent.
- **Administrateur de l&#39;intégration :** vérifiez les autorisations de lecture et d&#39;écriture de l&#39;élève de l&#39;application ainsi que l&#39;autorisation pour l&#39;élève/le compte prévu.
- **Développeur :** maintenez la distinction entre les ID utilisateur, les ID de préférence, les ID de produit, les ID de rôle et les ID d&#39;objet d&#39;apprentissage. Obtenez-les à partir des points de terminaison de découverte répertoriés dans la section [Trouver les ID dont vous avez besoin](#find-the-ids-you-need).
- **Développeur :** créez délibérément un POST de remplacement. Utilisez le PATCH pour les modifications sélectionnées et le DELETE pour les suppressions sélectionnées.
- **Développeur :** conservez explicitement le niveau effectif prévu lors de la mise à jour d&#39;un choix avec niveaux.
- **Développeur :** gérez les réponses de réussite 202 et 204 vides sans attendre de ressources JSON. Le cas échéant, utilisez la lecture de préférence distincte.
- **Développeur :** utilisez au maximum dix ID de requête et respectez le taux publié. N’ajoutez pas de pagination, de tri ou de paramètres non pris en charge.
- **Développeur :** faites correspondre les métadonnées associées par type et ID, et non par index de tableau, nom ou suffixe numérique. Gérer les champs facultatifs absents sans créer de valeurs.
- **Administrateur du développement et de l’intégration :** conservez les jetons et les données personnelles hors des journaux, de la sortie Curl partagée, des captures d’écran et des exemples de support. Utilisez l’hôte régional attribué au compte.
- **Élève et développeur :** exercez les workflows de remplacement, de mise à jour, de suppression et ignorez-les avec les données de test avant de les utiliser avec les données d&#39;élève.

## FAQ

**Un jeton d’administration peut-il lire ou modifier les préférences de recommandation d’un élève ?**
Non. Les huit opérations de cette famille sont réservées aux élèves. Les préférences de lecture et d’écriture sont autonomes ; les opérations ignorer utilisent le propre élève du jeton. L’accès administrateur à d’autres familles d’API n’autorise pas ces appels.

**Un rôle de recommandation est-il identique à un rôle de compte ALM ?**
Non. Un rôle de recommandation correspond à une catégorie d’intérêt configurée, telle que Analyste de données. Il n’affecte pas les autorisations Élève, Administrateur, Auteur ou Administrateur de l’intégration et n’est pas une autorisation OAuth.

**Où puis-je obtenir l’ID de préférence pour le premier POST ?**
Obtenez l&#39;ID utilisateur de l&#39;appelant à partir de GET /user, puis appelez GET /users/{userId}/recommendationPreferences. Copiez le fichier data.id de cette réponse. La ressource de préférence peut être renvoyée même en l’absence de choix.

**Dois-je utiliser POST ou PATCH ?**
Utilisez POST pour un remplacement complet délibéré du produit et des choix de rôle. Utilisez le PATCH pour ajouter ou mettre à jour les choix fournis tout en conservant les choix non mentionnés. Utilisez un DELETE avec des ID de critère pour supprimer les choix sélectionnés.

**Pourquoi un tableau de rôles ou de produits vide ne supprime-t-il pas les choix dans le PATCH ?**
Un tableau de familles omis ou vide ne modifie pas les sélections existantes de cette famille. La suppression est effectuée avec le DELETE de préférences et les ID de critère explicites. Une famille activée vide dans le POST échoue à sa vérification de la sélection requise.

**Pourquoi un niveau est-il passé à AVANCÉ ?**
Un choix fourni sans niveau dans le PATCH efface le niveau stocké. Lorsque les niveaux de cette famille sont activés, la préférence lue utilise ADVANCED pour une sélection sans niveau stocké. Envoyez le niveau prévu explicitement pour le conserver.

**Un critère sélectionné peut-il avoir plusieurs niveaux ?**
Non. Au maximum un niveau est accepté par critère fourni. Les valeurs autorisées sont BEGINNER, INTERMEDIATE et ADVANCED, avec la casse exacte indiquée ici.

**Les produits et les rôles peuvent-ils avoir des niveaux dans la même payload ?**
Non. Le compte associe des niveaux à des produits ou des rôles. Niveaux d’envoi uniquement pour la famille associée ; utilisez la configuration de l’administrateur pour choisir la variante de corps correcte.

**Pourquoi un critère est-il manquant dans une recherche ?**
La liste renvoyée dépend des valeurs actives et, pour la découverte par défaut, du filtrage de l&#39;élève et du contexte du catalogue. Une recherche d’ID ciblée omet les ID manquants, inactifs ou intercomptes. L’administrateur vérifie les valeurs Recommendations et actives, tandis que l’auteur vérifie les mappages de formation pertinents.

**Pourquoi une recherche d’ID explicite diffère-t-elle d’une liste propre ?**
Les identifiants explicites sélectionnent directement les critères de compte actif demandés au lieu d’utiliser la découverte d’ID visibles par défaut. Le paramètre show-all est ignoré avec les ID. Utilisez une liste propre pour vérifier la famille activée et ses résultats par défaut visibles par l’élève.

**Un élève peut-il sélectionner des critères en dehors de la liste filtrée par défaut ?**
Les écritures de préférence utilisent des critères de compte actifs. L’option show-all documentée sans ID peut récupérer les critères de compte actifs plutôt que l’ensemble filtré par catalogue par défaut. Une sélection de critères ne donne pas accès à toutes les formations associées.

**Une valeur existe dans l&#39;interface utilisateur d&#39;administration. Pourquoi n’est-il pas disponible pour la sélection ?**
Vérifiez son statut actif, pas seulement son existence. Les nouvelles valeurs de critère ajoutées après le démarrage de la mise en service sont inactives. L’administrateur gère leur disponibilité ; un POST de préférences ne crée ni n’active de valeurs globales.

**Pourquoi include n&#39;est-il pas pris en charge lorsque le modèle affiche des relations ?**
Include est une fonctionnalité de point de terminaison, et non une conséquence automatique d&#39;un modèle ayant des relations. Aucune de ces huit opérations ne comprend de tracés. Les produits et les rôles sont des attributs incorporés dans les préférences ; les pages facultatives sont des liens dans les réponses de recherche. Utilisez des lectures de critères distinctes pour les métadonnées supplémentaires.

**Puis-je paginer un produit ou une liste de rôles ?**
Aucun paramètre de pagination ou de tri n’est pris en charge dans ces opérations. La limite de dix ID s’applique aux lots de requêtes ciblés, et non à une page de la collection non filtrée. N’importez pas le comportement de page à partir d’une autre famille d’API.

**Les préférences de GET affichent-elles les résultats de formation ou de recommandation ignorés ?**
Non. Cela renvoie les sélections de produits et de rôles avec les niveaux applicables. Les opérations ignore ne renvoient pas de ressource ignore-list. Passez en revue l’expérience de recommandation de l’élève séparément lors de l’évaluation de ce workflow.

**Puis-je ignorer une assistance à la tâche avec ces points de terminaison ?**
Non. Ils acceptent les ID de cours, de programme d’apprentissage et de certification. Les assistances à la tâche sont rejetées et aucun paramètre Administrateur/Auteur ne fait de jobAid un type accepté ici.

**Puis-je renommer des produits en rubriques dans mon interface utilisateur ?**
Oui, les étiquettes de critères du compte peuvent être renommées dans l’interface utilisateur d’administration. Ne modifiez pas les clés API, les produits/rôles, les types de ressources recommendationProduct/recommendationRole et les chaînes d’ID renvoyées.

**L’annulation du DELETE de préférences peut-elle être activée ?**
Non. La mise en ligne est permanente. Le DELETE de préférences supprime les choix d’élèves sélectionnés ; il ne rétablit pas la configuration des recommandations de compte.

**Pourquoi la liste de référence d&#39;API est-elle 200 alors qu&#39;une écriture renvoie 202 ou 204 ?**
Gérez l’état de réussite répertorié pour l’opération dans ce guide : le POST/PATCH de préférences et les deux actions Ignorer retournent vide 202 Accepté ; le DELETE de préférences retourne vide 204 Aucun contenu. Lisez les préférences par GET plutôt que d’attendre une ressource JSON dans la réponse en écriture.

## Ressources supplémentaires

| Ressource | Ce qu’il couvre |
| --- | --- |
| [Manuel du développeur Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/integration/developer-manual) | Inscription d’applications, autorisations OAuth, conventions d’API et workflows généraux des développeurs |
| [Recommendations dans Adobe Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | Configuration de l’administrateur, préparation des données, mise en ligne, mappages d’auteurs et workflows de recommandations des élèves |
| [Présentation des recommandations basées sur l&#39;IA](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/ai-based-recommendations) | Contexte de l’expérience de recommandation de l’IA ; utilisez la configuration de compte appropriée pour les workflows basés sur des critères dans ce guide |
| [Référence API Swagger américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) | Choisissez Élève pour ces huit opérations ; utilisez l’hôte américain uniquement pour un compte attribué à cette région |
| [Référence de l’API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | Sélecteur de rôle régional et référence de point de terminaison pour un compte UE |
| [Référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | Sélecteur de rôle régional et référence de point de terminaison pour un compte APAC |
| [Référence de l’API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | Sélecteur de rôle régional et référence de point de terminaison pour un compte France |

Utilisez toujours l’hôte régional affecté au compte pour les autorisations et les demandes. Passez en revue les conditions préalables pour les familles activées avant d’utiliser un corps JSON à partir d’une autre configuration de compte.
