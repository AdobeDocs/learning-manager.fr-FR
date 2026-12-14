---
title: API Adobe Learning Manager Divers - Guide du développeur
description: Connectez les outils de recherche, d’annonces, de filtres de données, de création de rapports d’assistance à la tâche et d’importation en bloc à vos applications.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# API Adobe Learning Manager Divers - Guide du développeur

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Intégrez des outils de découverte de l’apprentissage et de workflow utiles à vos applications avec les API Adobe Learning Manager Misc. Aidez les élèves à trouver le contenu approprié avec des recherches et des suggestions, à afficher des annonces en temps opportun, à créer des menus de filtre, à enregistrer des téléchargements d’assistances à la tâche et à exécuter des tâches d’importation en bloc prises en charge.

Ce guide explique les 18 opérations de l’API Misc, notamment l’accès des élèves et des administrateurs, les exemples de demande, la pagination, les inclusions, les exigences de configuration et le dépannage. Utilisez la matrice des rôles dans la section [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix) pour choisir l&#39;accès dont chaque tâche a besoin.

**Avant de commencer :** enregistrez votre application et obtenez un jeton d&#39;accès avec les portées répertoriées pour chaque opération. Les tests terminés sont actualisés, les rapports de téléchargement des assistances à la tâche et l’importation en bloc sont exécutés dans un compte de test avant que vous ne les utilisiez avec des données d’élève ou de compte en direct.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration, d’auteur et d’intégration](#admin-author-and-integration-setup-dependencies)
4. [Authentification, zones géographiques et sécurité en écriture](#authentication-regions-and-write-safety)
5. [Conventions, pagination, tri et limites](#conventions-pagination-sorting-and-limits)
6. [Champ de ressource et référence de relation](#resource-field-and-relationship-reference)
7. [Point de terminaison 1 : GET /compte](#endpoint-1)
8. [Point de terminaison 2 : GET /go](#endpoint-2)
9. [Point de terminaison 3 : POST /jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [Point de terminaison 4 : POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [Point de terminaison 5 : GET/annonces](#endpoint-5)
12. [Point de terminaison 6 : GET /announcements/{id}](#endpoint-6)
13. [Point de terminaison 7 : GET/données](#endpoint-7)
14. [Point de terminaison 8 : GET /données/filtres](#endpoint-8)
15. [Point de terminaison 9 : GET /search](#endpoint-9)
16. [Point de terminaison 10 : POST /search/query](#endpoint-10)
17. [Point de terminaison 11 : GET /search/suggestions](#endpoint-11)
18. [Point de terminaison 12 : GET /social/search](#endpoint-12)
19. [Point de terminaison 13 : GET /uploadInfo](#endpoint-13)
20. [Point de terminaison 14 : GET /uploadSignature](#endpoint-14)
21. [Point de terminaison 15 : GET /elthor/check](#endpoint-15)
22. [Point de terminaison 16 : GET /bulkimport/cansync](#endpoint-16)
23. [Point de terminaison 17 : GET /bulkimport/runStatus](#endpoint-17)
24. [Point de terminaison 18 : POST /bulkimport/startrun](#endpoint-18)
25. [Résolution des erreurs](#troubleshoot-errors)
26. [Notes d’utilisation importantes](#important-usage-notes)
27. [Création de workflows communs](#build-common-workflows)
28. [Résoudre les problèmes et préparer le lancement](#resolve-issues-and-prepare-for-launch)
29. [FAQ](#faq)
30. [Ressources supplémentaires](#additional-resources)

Pour plus d&#39;informations sur la pagination, l&#39;inclusion et la structure des réponses, voir [Conventions, pagination, tri et limites](#conventions-pagination-sorting-and-limits).

## Portée et mappage des ressources

Les opérations de groupes de balises **misc** n&#39;appartiennent pas à une famille de ressources. Ils couvrent le contexte du compte, un assistant de lien qui ne nécessite pas de connexion, la recherche d’élèves, les annonces, les listes de filtrage, les rapports d’assistance à la tâche, les assistants de chargement de contenu, une vérification de l’application de bureau et les tâches d’importation en bloc de l’administrateur. Les opérations ne partagent pas une seule limite d&#39;autorisation, alors vérifiez la matrice des rôles pour chaque tâche.

| Zone | Opérations | Principale préoccupation |
| --- | --- | --- |
| Compte et liens | `GET /account`; `GET /go` | Contexte du compte pour votre jeton ; lien vers les pages ALM qui n’a pas besoin de connexion |
| Activité d’apprentissage | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | Enregistre un téléchargement d’assistance à la tâche ou actualise l’état d’achèvement d’un élève |
| Annonces | `GET /announcements`; `GET /announcements/{id}` | Annonces attribuées à l’élève |
| Filtrer les listes | `GET /data`; `GET /data/filters` | Valeurs des sélecteurs de construction et des menus de filtres |
| Recherche | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | Découverte des élèves dans le contenu d’apprentissage et les forums et publications sur les réseaux sociaux |
| Assistants du chargement de contenu | `GET /uploadInfo`; `GET /uploadSignature` | Informations de mise à jour du contenu et signature d’un outil de téléchargement |
| Application de bureau | `GET /elthor/check` | Vérification de la prise en charge des versions pour l’application de bureau |
| Importation en bloc | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | L’administrateur vérifie, lance et exécute le statut |

### Terminologie importante

- **ID public** : identifiant préfixé tel que course:77341 ou jobAid:12345. Utilisez la valeur exacte renvoyée par ALM et n’ajoutez ni ne supprimez de préfixes.
- **Objet d’apprentissage (LO)** : cours, learningProgram (programme d’apprentissage, également appelé parcours d’apprentissage), certification ou jobAid.
- **Instance** : livraison spécifique d&#39;un objet d&#39;apprentissage. Obtenez les ID d’instance à partir de la documentation des API de contenu.
- **Annonce** : message d&#39;en-tête qu&#39;un administrateur affecte aux élèves.
- **Filtre** : valeur qui réduit une recherche ou une liste de données. Les élèves voient uniquement les valeurs autorisées par leurs paramètres de compte.
- **Résultat de la recherche** : objet d&#39;apprentissage, compétence, badge, catalogue, tableau, publication ou utilisateur correspondant à une recherche. Ses relations pointent vers la ressource associée.
- **Projet de migration et exécution** : le projet d’importation en bloc configuré pour votre compte et une exécution d’importation dans ce projet.

## Référence rapide et matrice des rôles

Tous les chemins sont relatifs à l&#39;hôte régional suivi de **/primeapi/v2**. Les chemins et les noms de paramètres sont sensibles à la casse. « Non pris en charge » signifie que l’opération n’est pas répertoriée dans la référence API pour ce rôle. Les taux sont les valeurs de demandes par minute affichées dans la référence de l’API.

| # | Opération | Contexte de l’élève | Contexte d’administration | Restriction principale |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | élève:read (15 par minute) | admin:read | Renvoie le compte lié au jeton. |
| 2 | `GET /go` | Aucune connexion répertoriée (15 par minute) | Aucune connexion répertoriée | Ouvre une page ALM ; la réponse est une redirection |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | élève:read (15 par minute) | admin:read | Enregistre un téléchargement bien que la portée soit une portée de lecture |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | élève:write (10 par minute) | Non pris en charge | Inscription de l&#39;élève à un cours ou à une instance de programme d&#39;apprentissage |
| 5 | `GET /announcements` | élève:read (15 par minute) | Non pris en charge | Annonces attribuées à l’élève |
| 6 | `GET /announcements/{id}` | élève:read (15 par minute) | Non pris en charge | Même règle d’affectation que la liste |
| 7 | `GET /data` | élève:read (12 par minute) | Non pris en charge | Un paramètre de filtre par demande |
| 8 | `GET /data/filters` | élève:read (15 par minute) | Non pris en charge | le type est obligatoire ; les résultats dépendent des paramètres du compte |
| 9 | `GET /search` | élève:read (10 par minute) | Non pris en charge | Paramètres de requête ; pagination du curseur |
| 10 | `POST /search/query` | élève:read (20 par minute) | Non pris en charge | Filtres dans le corps JSON ; pagination et tri dans l’URL |
| 11 | `GET /search/suggestions` | élève:read (20 par minute) | Non pris en charge | learnerHistory ou accountHistory |
| 12 | `GET /social/search` | élève:read (15 par minute) | Non pris en charge | Un type de réseau social par demande |
| 13 | `GET /uploadInfo` | élève:read (15 par minute) | Non pris en charge | Informations de mise à jour du contenu |
| 14 | `GET /uploadSignature` | élève:read (15 par minute) | Non pris en charge | Requiert to_sign et datetime |
| 15 | `GET /elthor/check` | Non pris en charge | admin:read | La version doit comporter quatre chiffres séparés par des points |
| 16 | `GET /bulkimport/cansync` | Non pris en charge | admin:write | Vérifier avant de copier des fichiers pour la synchronisation |
| 17 | `GET /bulkimport/runStatus` | Non pris en charge | admin:write | Trois identifiants d’entier sont requis |
| 18 | `POST /bulkimport/startrun` | Non pris en charge | admin:write | Paramètres de requête uniquement ; aucun corps de requête |

### Règles d&#39;autorisation non évidentes

- Les opérations de vérification et d&#39;état de l&#39;importation en bloc (`GET /bulkimport/cansync` et `GET /bulkimport/runStatus`) nécessitent l&#39;administrateur :write, et non l&#39;administrateur :read. Ne les appliquer qu’aux applications exécutant déjà des importations.
- Le rapport de téléchargement de l&#39;assistance à la tâche est un POST qui utilise des portées de lecture (élève:read ou administrateur:read). Appelez-le uniquement lorsqu’un téléchargement a réellement lieu.
- L&#39;actualisation terminée nécessite l&#39;élève :write. Un jeton avec seul l&#39;élève :read ne peut pas l&#39;appeler.
- Les requêtes de recherche utilisent le POST, mais ne lisent que les données. Par conséquent, `POST /search/query` nécessite un élève:read, et non une portée d&#39;écriture.
- La recherche, les annonces, les données et la recherche sur les réseaux sociaux sont répertoriées pour le contexte de l&#39;élève uniquement. Un jeton d’administration ne les convertit pas en listes d’administrateurs.
- `GET /account` renvoie uniquement le compte auquel votre jeton appartient. Il n’accepte pas d’ID de compte.

## Dépendances de configuration d’administration, d’auteur et d’intégration

### Liste de contrôle de configuration

1. Enregistrez l’intégration avec les portées répertoriées uniquement pour chaque opération. Conservez les jetons d’administration sur un serveur de confiance.
2. Confirmez le compte régional que votre application appelle (États-Unis, UE ou APAC) et utilisez cet hôte régional pour chaque demande.
3. Demandez à un administrateur de confirmer les paramètres du compte dans la section [Mappage de dépendance de configuration à l&#39;API](#configuration-to-api-dependency-map) qui affectent les fonctionnalités affichées par votre application.
4. Demandez à un auteur de publier le contenu d’apprentissage que les élèves doivent trouver. Le contenu non publié ou masqué n’apparaît pas dans les résultats de l’élève.
5. Testez les jetons d’élève et d’administrateur séparément, avec un compte de test d’élève et un compte de test d’administrateur.

### Mappage de dépendance de configuration à API

| Propriétaire et paramètre | Impact de l’API | Règle d’intégration |
| --- | --- | --- |
| Administrateur : affectation des annonces et dates de mise en ligne | Les élèves ne voient que les annonces attribuées qui sont en direct | Une liste d&#39;annonces vide est un résultat valide |
| Administrateur : visibilité des libellés de catalogue pour les élèves | résultats catalogLabel dans `GET /data/filters` | Si les élèves ne peuvent pas voir les étiquettes de catalogue, la liste des filtres est vide |
| Administrateur : paramètre Emplacements structurés | structuredLocations génère `GET /data/filters` et des filtres d&#39;emplacement dans la recherche | Sans ce paramètre, la demande renvoie une erreur 400 |
| Administrateur : fonctionnalités de recommandation | recommendationCriteria produit `GET /data` | La fonctionnalité de correspondance doit être activée pour les critères de produit, de rôle et de niveau |
| Administrateur : apprentissage par les réseaux sociaux et appartenance au forum | Résultats de `GET /social/search` | Les élèves ne voient que les forums et les publications auxquels ils peuvent accéder |
| Administrateur : visibilité des élèves et groupes d’utilisateurs | Résultats de la recherche, des suggestions et de l’annonce | Les résultats suivent les règles de visibilité, la recherche n’est donc pas un outil d’exportation |
| Auteur : paramètres de publication de contenu et d’instance | Résultats de recherche, téléchargements d’assistance à la tâche et actualisation de l’achèvement | Le contenu doit être publié et l’instance doit être active pour l’élève |
| Administrateur : stratégie d’inscription et d’achèvement | Résultats de l’actualisation de l’achèvement | L’élève doit être inscrit et l’élément doit respecter les règles d’achèvement |
| Administrateur : projets de migration | Opérations d’importation en bloc | Le projet doit exister et être prêt. Indiquez migrationProjectId lorsque votre compte comporte plusieurs projets. |
| Propriétaire de la version de l’application de bureau | `GET /elthor/check` | Utiliser la chaîne de version de la version installée par l’élève |

### Conditions préalables relatives au contenu, à l’inscription et à l’importation

- Avant d’actualiser l’achèvement, vérifiez que l’élève est inscrit à l’instance, que l’instance est à jour et que l’auteur a publié le cours ou le programme d’apprentissage.
- Avant de signaler le téléchargement d’une assistance à la tâche, confirmez que l’assistance à la tâche est publiée et disponible pour l’élève.
- Avant de commencer une exécution d’importation en bloc, confirmez le projet de migration et tout catalogue de destination auprès de votre administrateur. Exécutez d’abord l’opération de vérification.

### Limites de l’interface utilisateur et de l’API

L’interface utilisateur Administrateur et l’interface utilisateur Auteur gèrent les annonces, les paramètres de compte, la publication de contenu, les stratégies d’inscription et les projets de migration. Les API diverses lisent les données ou déclenchent les workflows pris en charge dans ce guide. Ils ne créent pas d&#39;annonces, ne modifient pas les paramètres du compte, ne publient pas de contenu et ne créent pas de projets de migration.

## Authentification, zones géographiques et sécurité en écriture

La plupart des opérations utilisent des jetons de support OAuth avec l’élève :read, l’élève :write, l’administrateur :read ou l’administrateur :write, comme indiqué pour chaque point de terminaison. `GET /go` ne nécessite pas de jeton. Le sélecteur de rôle dans la référence API modifie les opérations à afficher. Cela ne modifie pas les autorisations de votre jeton.

### Test dans la référence API Swagger

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Référence API Swagger américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Référence de l’API Swagger UE](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Référence de l’API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Utilisez la référence de la région qui héberge votre compte et le même hôte régional pour les demandes d’autorisation et d’API. Si vous ne savez pas quelle zone géographique votre compte utilise, adressez-vous à votre administrateur.

1. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** pour l&#39;opération que vous souhaitez tester. Sélectionnez **Autoriser** et connectez-vous avec le compte de test correspondant.
2. Développez le groupe **misc** et ouvrez l&#39;opération. Entrez le chemin d&#39;accès et les valeurs de requête requis. Pour `POST /search/query`, collez l&#39;exemple de corps à partir de [Point de terminaison 10](#endpoint-10) après avoir remplacé les valeurs d&#39;exemple.
3. Sélectionnez **Tester !** pour envoyer la demande. Sur la même page, vérifiez l&#39;**URL de demande**, la valeur **Curl**, ainsi que l&#39;état et le corps de la réponse. Confirmez que l’URL de demande utilise l’hôte régional de votre compte.
4. Supprimez les jetons d’accès et les données personnelles de l’URL de demande, de la valeur de boucle et de la réponse avant de les partager.

**Important :** utilisez un compte de test pour les exécutions d&#39;importation en bloc, les actualisations d&#39;achèvement et les rapports d&#39;assistance à la tâche. **Essayer !** envoie une demande réelle.

### En-têtes

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour `POST /search/query`, envoyez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

Le mot de POST ne signifie pas toujours un corps de requête. `POST /jobAid/{jobAidId}/jobAidDownloaded`, `POST refreshCompletion` et `POST /bulkimport/startrun` utilisent uniquement le chemin d&#39;accès ou les valeurs de requête.

### Confidentialité et privilèges minimaux

- Appelez les opérations de l’élève avec le jeton propre à chaque élève. Ne partagez pas un jeton d’élève entre plusieurs élèves.
- Appliquez l’autorisation dans votre back-end avant de transférer une demande. N’acceptez pas un ID utilisateur du navigateur et envoyez-le avec un jeton d’administration.
- Le texte de recherche et les résultats de recherche peuvent inclure des informations personnelles ou sensibles. Limitez la journalisation du texte de la requête et du contenu des résultats.
- L’état d’importation en bloc peut inclure des liens vers des fichiers d’erreur. Considérez ces liens comme sensibles et ne les publiez pas sur des canaux partagés.
- Ne publiez pas de jetons d’accès, de secrets client ou de corps de réponse d’administrateur complets.

### Traitement sûr des modifications

- Les actualisations d’achèvement, les rapports de téléchargement d’assistance à la tâche et l’importation en bloc commencent à modifier les enregistrements ou à traiter. Consignez l’heure de la demande, les ID envoyés et le résultat dans votre application.
- La référence API ne décrit pas de clé de prévention des doublons pour ces opérations. Après un délai d’expiration, vérifiez le résultat dans ALM avant de renvoyer la demande.
- Un début d’importation en bloc commence une exécution. Vérifiez `GET /bulkimport/cansync` et `GET /bulkimport/runStatus` avant de commencer une autre exécution.
- Une réponse HTTP 400 signifie que la demande doit être corrigée. Corrigez la demande avant de l’envoyer à nouveau.

## Conventions, pagination, tri et limites

### Identifiants et structure de réaction

- Utilisez les ID tels qu’ils sont renvoyés. Les ID publics contiennent un préfixe, tel que course :, learningProgram :, certification :, ou jobAid :.
- Encodez les valeurs de chemin et de requête. Les crochets dans les noms tels que page[limit] peuvent être envoyés sous la forme %5B et %5D.
- Les exemples utilisent l’hôte américain, learningmanager.adobe.com. Remplacez-le par l’hôte régional de votre compte dans chaque demande.
- La plupart des réponses utilisent le format JSON:API, avec un objet de données ou un tableau de données. Chaque ressource a un identifiant et un type. Les attributs et les relations apparaissent là où la ressource les inclut. Certaines opérations renvoient d’autres formats, comme indiqué dans chaque section.
- Les ressources associées apparaissent dans un tableau inclus uniquement lorsque vous les demandez avec le paramètre include.

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

Les valeurs ci-dessus sont des exemples. Les ID et les noms de votre compte de test seront différents.

- Les attributs décrivent la ressource elle-même, comme un nom ou une date. Les relations sont liées à une autre ressource par type et par ID.
- Une relation manquante ne prouve pas que l&#39;objet associé n&#39;existe pas. Cela peut signifier que la relation n’est pas visible pour votre rôle ou n’a pas été demandée.

### Pagination

| Opération | Style de pagination | Paramètres | Comment accéder à la page suivante |
| --- | --- | --- | --- |
| `GET /announcements` | Décalage | page[offset] (0 par défaut) ; page[limit] (10 par défaut) | Ajoutez page[limit] à page[offset]. Par exemple, décalage 0, puis 10, puis 20 |
| `GET /search`, `POST /search/query`, `GET /social/search` | Curseur | page[curseur] ; page[limite] (10 par défaut) | Envoyez la valeur de page[curseur] à partir du lien suivant dans la réponse |
| `GET /search/suggestions` | Limite uniquement | limit (10 par défaut) | Non paginée ; modifiez plutôt la limite |
| Autres opérations | Non paginé | Aucune | Non applicable |

Les curseurs vous déplacent dans un jeu de résultats. Ne stockez pas un curseur en tant que point de contrôle à long terme pour la synchronisation. Les résultats peuvent varier d&#39;un appel à l&#39;autre, et la durabilité des curseurs n&#39;est pas garantie.

Chaque objet de liens de réponse contient self et, lorsqu&#39;une autre page peut exister, next. Une page complète peut renvoyer un lien suivant même s’il ne reste aucun résultat. Arrêter lorsque la réponse n&#39;a pas de lien suivant ou que la liste de données est vide.

### Limites de pages

- Le format de page par défaut est 10.
- La référence API indique un maximum de 10 pour les annonces, la recherche et la recherche sur les réseaux sociaux.
- La référence API indique un maximum de 10 pour les suggestions accountHistory et de 200 pour les suggestions learnerHistory.
- Pour ces opérations, limitez la page[limit] à 10 ou moins dans votre application.

### Inclut

- Pris en charge : `GET /search`, `POST /search/query` et `GET /social/search`.
- Non pris en charge : toutes les autres opérations Divers, qui n’ont pas de paramètre include dans la référence API.
- Commencez chaque appel sans inclure. Ajoutez ensuite un élément à la fois et vérifiez chaque ajout.
- Séparez les valeurs include multiples par des virgules.

### Tri

- Annonces : `liveDate` (croissant) ou `-liveDate` (décroissant, par défaut). La référence API répertorie uniquement ces deux valeurs.
- Recherche (GET et POST) : pertinence (par défaut), nom, -name, -date, rating, -rating, effectivité, dateCreated et -dateCreated.
- Recherche sociale : pertinence uniquement.

### Limites de débit

- Chaque section d’opération affiche la valeur demandes par minute de la référence API. Ces valeurs sont des étiquettes d’information, et non les limites appliquées, qui peuvent différer selon le compte, l’application ou l’utilisateur (voir la note sur les limites sur demande en haut de ce guide).
- Si vous dépassez la limite imposée, le service renvoie HTTP 429 avec le corps `{"message":"429 Too many requests"}` et les en-têtes `Retry-After`, `x-rate-limit` et `x-burst`. Attendez `Retry-After`, puis réessayez plus lentement.

## Champ de ressource et référence de relation

### Résultat de la recherche (tapez searchResult)

| Nom | Type | Notes |
| --- | --- | --- |
| l&#39;identifiant | Identifiant des ressources | ID public de la ressource correspondante. Utiliser la valeur renvoyée |
| attributes.modelType | Attribut | Type de la ressource correspondante. Pour les cours, programmes d’apprentissage, certifications et assistances à la tâche, la valeur est learningObject. Les autres résultats utilisent leur propre type, tel que catalogue, compétence, badge, tableau, publication ou utilisateur |
| attributes.modelSubType | Attribut | Pour un objet d’apprentissage, le type spécifique : cours, programme d’apprentissage, certification ou assistance à la tâche. Pour les autres types de résultats, elle a la même valeur que modelType |
| attributes.name | Attribut | Nom d’affichage |
| attributes.description | Attribut | Texte de description, lorsqu’il est fourni |
| attributes.state | Attribut | Valeur d&#39;état fournie par ALM pour la ressource |
| attributes.skillType | Attribut | Type de compétence du résultat de la recherche |
| attributes.completionDeadline | Attribut | Date d’échéance de l’inscription de l’élève, le cas échéant |
| attributes.progressPercent | Attribut | Pourcentage de progression pour l’inscription de l’élève, le cas échéant |
| attributes.imageUrl | Attribut | URL miniature du modèle de recherche, le cas échéant |
| attributes.actionUrl | Attribut | Lien d’action pour le modèle de recherche, le cas échéant |
| attributes.effectivenessIndex | Attribut | Indice d’efficacité d’un objet d’apprentissage, si disponible |
| attributes.retireOn | Attribut | Date à laquelle l’objet d’apprentissage a été retiré, lorsqu’il est défini, au format ISO 8601 |
| attributes.snippets | Attribut incorporé | Correspondance des fragments de texte lorsque la mise en surbrillance est activée |
| attributes.email | Attribut | Adresse électronique de l’utilisateur. La référence API ne dit pas quels contextes la renvoient |
| relations.modèle | Relation | Ressource liée. Son type suit modelType, par exemple learningObject pour un cours. Il s’agit de la seule relation d’un résultat de recherche, et chaque chemin d’inclusion doit commencer par model |

Lorsque le service renvoie des valeurs, l&#39;objet meta de niveau supérieur inclut les valeurs formCount et informelCount.

### Données (type de données)

- **id** : un identifiant pour cette réponse de données. La référence de l’API ne décrit pas comment elle est créée. Utilisez-la telle quelle.
- **attributes.names** : liste de valeurs textuelles pour cet ensemble de données. La référence API ne décrit pas l’ordre, ne vous fiez donc pas à l’ordre des compétences ou des listes de balises.

### Filtre de données (type dataFilter)

- **id** : un identifiant pour cette réponse de filtre.
- **attributes.filters** : une liste d&#39;objets de filtre. Chaque filtre a un identifiant et un nom. Les filtres d’étiquette de catalogue renvoient une valeur de texte unique. Les filtres d’emplacement structuré renvoient une liste d’objets d’emplacement dans la valeur.
- Le filtre Emplacements structurés utilise l’ID locationId. Dans la recherche, envoyez-la en tant que filter.lo.locationId avec un chemin d’accès d’emplacement sous la forme pays, pays|état ou pays|état|ville. Dans l’URL, codez le fichier | caractère %7C.

### Autres types de réponse

- **Les annonces** utilisent le nom du type adminAnnouncement dans la référence API. La référence ne répertorie pas les noms d’attributs d’annonce dans cette vue, alors mappez les champs d’une réponse dans votre compte de test.
- **Le compte** utilise le type de compte. L’ID de données est votre ID de compte. La référence ne répertorie pas les noms d’attributs de compte dans cette vue.
- **Les suggestions de recherche** utilisent le type searchSuggestion. La référence ne répertorie pas leurs noms d’attributs dans cette vue.
- Les réponses **Télécharger les informations** peuvent être un objet vide ou des détails de téléchargement. La référence ne définit pas les champs, alors ne les codez pas en dur.
- Les réponses **Télécharger la signature** incluent un champ Signature de niveau supérieur qui contient la valeur de signature.

### Ressources incluses

- Les ressources incluses s’affichent uniquement lorsque vous les demandez avec l’option Inclure. Chaque élément inclus a un type et un identifiant.
- Faire correspondre un élément inclus à une relation à la fois par type et par ID. Ne correspond pas par position dans le tableau.

## Point de terminaison 1

**GET /account**

**Objectif.** Renvoie le compte lié à votre jeton d’accès, y compris la ressource du compte et son ID. Utilisez-le pour confirmer à quel compte et à quelle région votre jeton appartient avant d’appeler d’autres opérations.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : admin:read.

**Taux.** Contexte de l’élève : 15 demandes par minute. Contexte administrateur : aucun répertorié.

**Inclure.** Non pris en charge.

**Paramètres.** Aucun paramètre de requête.

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Remplacez l’hôte par l’hôte régional de votre compte.

**Réponse.**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

La référence API ne répertorie pas les noms d’attributs de compte dans cette vue. Lisez les champs de votre réponse au test.

**Résolvez cette opération.**

1. **401 Non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : confirmez que le jeton est à jour et qu’il a été émis pour le même hôte régional que votre demande. Confirmez que l&#39;application dispose d&#39;un élève:read pour les appels d&#39;élève ou d&#39;un administrateur:read pour les appels d&#39;administrateur. Demandez à l’administrateur de l’intégration de vérifier les autorisations accordées à l’application. Un auteur ne peut pas remplacer ces autorisations.
2. **400 Requête incorrecte** (Propriétaire : Développeur) : supprimez tous les paramètres de requête que la référence API ne répertorie pas pour cette opération.
3. **Compte incorrect renvoyé** (Propriétaire : Développeur) : confirmez la région et le compte du jeton, et utilisez l’hôte régional qui correspond à votre compte.

## Point de terminaison 2

**GET /go**

**Objectif.** Ouvre une page ALM à partir d’un lien. Utilisez-le dans les e-mails, les notifications ou les boutons de votre application pour envoyer des élèves à un cours, un programme d&#39;apprentissage, une certification, une assistance à la tâche ou une page d&#39;élève. La réponse est une redirection vers la page demandée, et non JSON.

**Accès.** Cette opération est ouverte dans un navigateur par un élève connecté. Il utilise la session de navigateur ALM de l’élève, pas un jeton d’accès OAuth, et n’utilise pas les portées d’API. La référence API ne répertorie aucune connexion pour le contexte d’élève ou d’administrateur.

**Taux.** La référence API affiche 15 demandes par minute. Considérez-le comme une étiquette d’information.

**Inclure.** Sans objet.

**Paramètres.**

| Nom | Obligatoire | Type | Par défaut | Description |
| --- | --- | --- | --- | --- |
| objectType | Non | chaîne | cours | Type d’objet, tel que cours, certification, assistance à la tâche ou programme d’apprentissage |
| objectId | Non | chaîne | Aucune | ID de l’objet nommé par objectType. Utiliser les retours ID ALM pour cet objet |
| deepLink | Non | booléen | Aucune | Valable uniquement pour les certifications. Lorsque la valeur est True, ouvre la version de certification qui s’applique à l’élève. La référence API ne décrit pas entièrement les autres valeurs |
| reprendreContenu | Non | booléen | faux | Reprend l’objet d’apprentissage. Requiert objectType et objectId |
| showEnenrollmentPage | Non | booléen | Aucune | Affiche la page d&#39;inscription de l&#39;objet. ObjectType requis. objectId est facultatif |
| showLearnerCatalog | Non | booléen | Aucune | Affiche le catalogue des élèves. objectType est facultatif |
| showLearnerBadges | Non | booléen | Aucune | Affiche la page des badges de l’élève |
| showLearnerGamification | Non | booléen | Aucune | Affiche la page de ludification de l’élève |
| showLearnerSkills | Non | booléen | Aucune | Affiche la page des compétences de l’élève |
| showLearnerNotifications | Non | booléen | Aucune | Affiche la page des notifications de l’élève |
| showLearnerPage | Non | booléen | Aucune | Affiche la page de l’élève |

**Demander des exemples.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**Réponse.** L&#39;opération répond par une redirection HTTP 302 vers la page demandée. Il ne renvoie pas JSON. Une requête avec des paramètres qui ne peuvent pas être combinés renvoie HTTP 400. Ouvrez la demande dans un navigateur disposant d&#39;une session d&#39;élève connecté pour la tester, à l&#39;aide d&#39;un compte d&#39;élève test.

**Résolvez cette opération.**

1. **La page demande à se connecter** (propriétaire : élève) : l’élève se connecte au compte ALM pour cette région. Si le lien s’ouvre sur un autre hôte régional, utilisez l’hôte du compte de l’élève (Propriétaire : développeur).
2. **Le mauvais objet s&#39;ouvre** (Propriétaire : Développeur) : vérifiez objectType et objectId, et utilisez les retours ALM ID pour cet objet.
3. **Une certification ouvre une version inattendue** (Propriétaire : Auteur) : confirmez les versions de certification dans votre compte de test, puis testez deepLink avec un élève de test.
4. **400 Requête incorrecte** (propriétaire : développeur) : supprimez les paramètres en conflit, tels que reprendreContenu sans objectId.
5. **401 s’affiche** même si aucune connexion n’est répertoriée (propriétaire : développeur) : supprimez tout en-tête d’autorisation inattendu, puis réessayez. Si l’erreur persiste, contactez votre équipe d’assistance ALM.

## Point de terminaison 3

**POST /jobAid/{jobAidId}/jobAidDownloaded**

**Objectif.** Enregistre un rapport de téléchargement pour une assistance à la tâche. Appelez-le lorsqu’un élève ou un administrateur télécharge l’assistance à la tâche pour que le téléchargement apparaisse dans le rapport d’assistance à la tâche.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : admin:read. Cette opération enregistre l’activité mais utilise une portée de lecture dans la référence API.

**Taux.** Contexte de l’élève : 15 demandes par minute. Contexte administrateur : aucun répertorié.

**Inclure.** Sans objet.

**Paramètres.**

| Nom | Dans | Obligatoire | Type | Description |
| --- | --- | --- | --- | --- |
| jobAidId | Chemin | Oui | chaîne | ID public de l’assistance à la tâche, y compris le préfixe jobAid, tel que jobAid:12345 |

**Corps de la demande.** Aucune. Cette opération utilise uniquement le chemin d’accès.

**Exemple de demande.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** La référence API décrit une réponse réussie avec un objet vide. Traiter HTTP 200 comme une réussite.

**Confirmez le résultat.** Demandez à votre administrateur de vérifier le rapport d’assistance à la tâche dans votre compte de test. Le nouveau téléchargement doit apparaître après l&#39;appel.

**Résolvez cette opération.**

1. **Demande 400 incorrecte ou l’ID est rejeté** (propriétaire : développeur) : envoyez l’ID public avec le préfixe jobAid. Une valeur sans préfixe peut échouer.
2. **L’élève ne peut pas accéder à l’assistance à la tâche** (propriétaire : auteur, puis administrateur) : confirmez que l’assistance à la tâche est publiée et attribuée au public de l’élève.
3. **Le rapport n&#39;affiche pas le téléchargement** (Propriétaire : Administrateur) : confirmez que l&#39;appel a retourné un message de réussite et que le téléchargement du test a eu lieu après l&#39;appel.
4. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : suivez les étapes de jeton et d’autorisation dans [Point de terminaison 1](#endpoint-1).

## Point de terminaison 4

**POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**Objectif.** Annule l’accomplissement de l’élève connecté pour un cours adaptatif ou une instance de programme d’apprentissage adaptatif. Cela efface le résultat d’achèvement et de réussite de cette instance, qui est une modification de l’enregistrement de l’élève, pas une actualisation en lecture seule. Pour un cours, il renvoie également les inscriptions de module inactives de l’élève à un état actif ou en attente, envoie une notification de progression et déclenche l’annulation de toute autre achèvement qui en dépendait. Utilisez-le uniquement lorsque votre application a l’intention de réinitialiser l’achèvement.

**Accès.** Contexte de l&#39;élève : élève:write. Contexte administrateur : non pris en charge.

**Taux.** 10 demandes par minute.

**Inclure.** Sans objet.

**Paramètres.**

| Nom | Dans | Obligatoire | Type | Description |
| --- | --- | --- | --- | --- |
| loId | Chemin | Oui | chaîne | ID public du cours ou du programme d’apprentissage, tel que course:77341 ou learningProgram:9102 |
| loInstanceId | Chemin | Oui | chaîne | ID public d’une instance de ce cours ou programme d’apprentissage. Obtenez-le à partir de la documentation des API de contenu |

**Règles.** loId et loInstanceId doivent être du même type. Seuls les cours et programmes d’apprentissage adaptatifs sont pris en charge. Un cours ou un programme d&#39;apprentissage qui n&#39;est pas adaptatif est rejeté avec HTTP 400 et le titre `An internal error occurred`.

**Corps de la demande.** Aucune. Cette opération utilise uniquement le chemin d’accès.

**Exemple de demande.**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** La référence API décrit une réponse 200 OK avec un corps vide en cas de réussite.

**Erreurs répertoriées dans la référence API.** Tous renvoient 400 : ERROR_NOT_ENROLLED, ERROR_NOT_COMPLETED, ERROR_NOT_ELIGIBLE_FOR_ROLLBACK, ERROR_NOT_FOUND et ERROR_BAD_REQUEST. Ces noms proviennent de la référence de l’API. Dans la réponse, une demande rejetée peut apparaître avec le titre `An internal error occurred`. Il faut donc la faire correspondre à l&#39;état HTTP et aux éléments `title` et `source.info` que vous recevez, et non au nom en majuscules.

**Confirmez le résultat.** Après l’appel, vérifiez l’état d’achèvement de l’élève pour le cours ou le programme d’apprentissage dans votre compte de test.

**Résolvez cette opération.**

1. **ERROR_NOT_ENROLLED** (Propriétaire : Administrateur) : confirmez que l’élève est inscrit dans cette instance. Cette opération n’inscrit pas l’élève.
2. **ERROR_NOT_COMPLETED** (Propriétaire : Auteur) : confirmez les exigences d’achèvement pour le cours ou le programme d’apprentissage, et confirmez que l’élève les a respectées avant de vous rappeler.
3. **ERROR_NOT_ELIGIBLE_FOR_ROLLBACK** (Propriétaire : Administrateur ou Auteur) : la stratégie d&#39;instance n&#39;autorise pas cette actualisation. N&#39;essaie pas de le forcer. Demandez au propriétaire de confirmer la stratégie.
4. **ERROR_NOT_FOUND** (Propriétaire : développeur, puis auteur) : vérifiez les deux ID, confirmez que l&#39;instance appartient au cours ou au programme d&#39;apprentissage, et confirmez que l&#39;instance est active.
5. **ERROR_BAD_REQUEST** (Propriétaire : Développeur) : confirmez que loId et loInstanceId sont du même type et que l&#39;objet est un cours adaptatif ou un programme d&#39;apprentissage adaptatif.
6. **401 non autorisé avec un jeton d’élève** (propriétaire : administrateur de l’intégration) : confirmez que l’application comporte un élève:write. Un jeton avec seul l&#39;élève :read ne peut pas appeler cette opération.
7. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez avant de réessayer. La limite est de 10 demandes par minute.

## Point de terminaison 5

**GET/annonces**

**Objectif.** Répertorie les annonces d&#39;en-tête attribuées à l&#39;élève, afin que votre application puisse afficher les messages actuels.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 15 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Par défaut | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- | --- |
| page[offset] | Non | entier | 0 | Nombre entier, 0 ou plus | Position du premier enregistrement à renvoyer |
| page[limit] | Non | entier | 10 | Jusqu’à 10 | Nombre d’enregistrements par page |
| tri | Non | chaîne | -liveDate | liveDate, -liveDate | Trier par date de mise en ligne. liveDate est ascendant et -liveDate est descendant |

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Le tableau de données contient des ressources d&#39;annonce. La référence API ne répertorie pas les noms d’attributs d’annonce dans cette vue. Mappez donc les champs de votre réponse de test.

**Pagination.** Parcourez les résultats en ajoutant la limite de pages au décalage. Par exemple, demandez le décalage 0 avec la limite 10, puis le décalage 10 avec la limite 10.

**Résolvez cette opération.**

1. **La liste est vide** (propriétaire : administrateur) : confirmez que l&#39;annonce est affectée à un groupe auquel l&#39;élève appartient et que sa date de mise en ligne est passée.
2. **400 Requête incorrecte pour la page[limite]** (propriétaire : développeur) : utilisez 10 ou moins.
3. **400 Requête incorrecte pour le tri** (Propriétaire : Développeur) : utilisez uniquement liveDate ou -liveDate, les valeurs répertoriées par la référence de l&#39;API.
4. **Les annonces se répètent sur les pages** (propriétaire : développeur) : confirmez que votre décalage augmente de la limite de pages à chaque fois.

## Point de terminaison 6

**GET /announcements/{id}**

**Objectif.** Renvoie une annonce affectée à l’élève. Utilisez-le pour une vue détaillée une fois que l’élève a sélectionné un élément dans la liste.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 15 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Dans | Obligatoire | Type | Description |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | chaîne | ID de l&#39;annonce, extrait de la réponse de la liste. L’annonce doit être affectée à l’élève |

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** L&#39;objet de données contient une ressource d&#39;annonce. La référence API ne répertorie pas les noms d’attributs d’annonce dans cette vue.

**Résolvez cette opération.**

1. **400 Requête incorrecte avec le code OBJECT_DOESNT_EXIST** (Propriétaire : développeur, puis administrateur) : confirmez que l’ID provient de la liste pour le même élève et la même région. Demandez à l’administrateur de confirmer que l’annonce existe et qu’elle est affectée au groupe de l’élève.
2. **400 Requête incorrecte sans code** (Propriétaire : Développeur) : vérifiez le chemin d&#39;accès. N’ajoutez pas de paramètres de requête que la référence API ne répertorie pas.
3. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : suivez les étapes de jeton et d’autorisation dans [Point de terminaison 1](#endpoint-1).

## Point de terminaison 7

**GET/données**

**Objectif.** Renvoie une liste de valeurs pour un filtre ou un sélecteur, telles que les noms de compétence, les noms de balise, les noms de ville ou les critères de recommandation. Chaque demande renvoie une liste.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 12 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Par défaut | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | Non | booléen | Aucune | vrai ou faux | Renvoie les noms de compétence. La référence API limite cette liste à 100 noms de compétence |
| filter.enrolled.skillName | Non | booléen | Aucune | vrai ou faux | Renvoie les noms de compétence auxquels l’élève est inscrit. La référence API limite cette liste à 100 noms de compétence |
| filter.tagName | Non | booléen | Aucune | vrai ou faux | Renvoie les noms des balises |
| filter.cityName | Non | booléen | Aucune | vrai ou faux | Renvoie les noms de ville |
| filter.recommendationCriteria | Non | chaîne | Aucune | produit, rôle, niveau | Renvoie les noms des critères de recommandation pour le type choisi |
| filter.showAllRecommendationsCriteria | Non | booléen | faux | vrai ou faux | Affiche tous les critères de recommandation, quelle que soit la visibilité de l’élève. Utilisez-le uniquement avec filter.recommendationCriteria |

**Règles.**

- Envoyez exactement un sélecteur par demande. Pour un sélecteur de Booléen, définissez-le sur `true` et omettez les autres paramètres du sélecteur au lieu de les définir sur `false`. `filter.showAllRecommendationCriteria` est une option pour `filter.recommendationCriteria` et non un second sélecteur.
- Un filtre de Booléen sélectionné associé à un autre sélecteur peut renvoyer HTTP 400 « Filtre incorrect », y compris un second sélecteur de Booléen défini sur `false`. Ne supposez pas que chaque paire de paramètres est rejetée : `filter.tagName=false&filter.cityName=false` peut retourner HTTP 200 avec une liste `names` vide.
- Pour un seul sélecteur de Booléen, utilisez `true` pour obtenir sa liste ; `false` peut renvoyer une liste vide. Une requête sans chaîne de requête peut renvoyer HTTP 400 avec le message « Erreur générique ». Vérifiez votre saisie. ». Une requête non vide non associée peut retourner HTTP 200 avec une liste vide, de sorte que ni une réponse vide ni HTTP 200 n&#39;établit qu&#39;un sélecteur pris en charge a été utilisé.
- filter.showAllRecommendationsCriteria n’a aucun effet lorsque vous envoyez d’autres filtres.

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**Résolvez cette opération.**

1. **400 Requête incorrecte avec « Filtre incorrect »** (Propriétaire : Développeur) : supprimez tous les autres paramètres de sélecteur, y compris les sélecteurs de Booléen définis sur `false`. Envoyez un sélecteur pris en charge, tel que `filter.tagName=true`, et vérifiez l’URL de demande exacte avant de réessayer.
2. **400 avec « Erreur générique. Vérifiez votre saisie. » sur une requête sans requête** (Propriétaire : Développeur) : vérifiez si l&#39;URL de la requête ne contient pas de chaîne de requête. Ajoutez un sélecteur pris en charge et envoyez-le seul. Ne généralisez pas cet échec à toutes les requêtes non vides non reconnues ; celles-ci peuvent retourner une réponse HTTP 200 vide à la place. Aucun changement de configuration de l’administrateur ou de l’auteur n’est un correctif pour un sélecteur manquant.
3. **400 Requête incorrecte pour recommendationCriteria** (Propriétaire : Administrateur) : vérifiez que les fonctionnalités de recommandation sont activées pour le compte et que le type de critère demandé est activé.
4. **Demande 400 incorrecte pour le niveau** (propriétaire : administrateur) : vérifiez que les critères de niveau sont activés pour le compte.
5. **Noms vides** (propriétaire : développeur, puis administrateur) : confirmez qu’un sélecteur pris en charge est présent et que sa valeur de Booléen est `true`, le cas échéant. Ensuite, demandez à l’administrateur de confirmer que le compte contient des données pour ce sélecteur, telles que des compétences publiées ou des balises.
6. **Les noms de compétence attendus sont manquants** (Propriétaire : Auteur) : confirmez que les compétences sont associées au contenu d’apprentissage publié que l’élève peut voir.

## Point de terminaison 8

**GET /données/filtres**

**Objectif.** Renvoie des valeurs de filtre pour les étiquettes de catalogue ou les emplacements structurés. Utilisez les valeurs pour créer des menus de filtre pour la recherche.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 15 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- |
| type | Oui | chaîne | catalogLabel, structuredLocations | Type de filtre à renvoyer |
| paramètres régionaux | Non | chaîne | Un code de paramètres régionaux pris en charge par votre compte | Langue des noms d’emplacements structurés. Si vous l’omettez, les paramètres régionaux par défaut sont utilisés. Cela ne modifie pas les résultats du libellé du catalogue |

**Règles.**

- catalogLabel renvoie les étiquettes que les élèves peuvent voir. Si le compte ne permet pas aux élèves de voir les étiquettes de catalogue, la liste des filtres est vide.
- structuredLocations nécessite le paramètre d’emplacements structurés pour le compte. Sans cela, la demande renvoie une erreur 400.

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

Les filtres d’étiquette de catalogue renvoient une valeur de texte unique. Les filtres d’emplacement structuré renvoient une liste d’objets d’emplacement dans la valeur. Pour les emplacements structurés, l’ID de filtre est locationId. Utilisez-le dans la recherche en tant que filter.lo.locationId. Les champs countryId, countryStateId et countryStateCityId restent les mêmes dans tous les paramètres régionaux. Les champs de pays, d’état et de ville utilisent les paramètres régionaux demandés ou les paramètres régionaux par défaut si vous omettez les paramètres régionaux.

**Résolvez cette opération.**

1. **Demande 400 incorrecte pour le type** (propriétaire : développeur) : utilisez catalogLabel ou structuredLocations exactement comme écrit.
2. **Demande 400 incorrecte pour structuredLocations** (propriétaire : administrateur) : demandez à un administrateur de confirmer que les emplacements structurés sont activés pour le compte. Les opérations décrites dans ce guide ne modifient pas les paramètres du compte.
3. **Filtres vides pour catalogLabel** (propriétaire : administrateur) : vérifiez que les étiquettes de catalogue existent et sont visibles par les élèves dans les paramètres du compte.
4. **Les noms d&#39;emplacement ne sont pas dans la langue attendue** (propriétaire : développeur, puis administrateur) : testez un code de paramètres régionaux différent. Vérifiez que les noms d’emplacement sont disponibles dans cette langue pour le compte.

## Point de terminaison 9

**GET/recherche**

**Objectif.** Recherche du contenu d&#39;apprentissage, des compétences, des badges, des catalogues et des balises pour l&#39;élève connecté, à l&#39;aide de paramètres de requête. Utilisez-le pour des pages de recherche simples. Pour les ensembles de filtres volumineux, utilisez [Point de terminaison 10](#endpoint-10).

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** La référence API affiche 10 demandes par minute. Considérez-le comme une étiquette d’information.

**Inclure.** Pris en charge. La seule relation d&#39;un résultat de recherche est `model`, de sorte que chaque chemin d&#39;inclusion doit commencer par `model`. Séparez les tracés par des virgules.

**Paramètres.** Pour les paramètres de tableau, séparez les valeurs multiples par des virgules.

| Nom | Obligatoire | Type | Par défaut | Valeurs ou format autorisés | Description |
| --- | --- | --- | --- | --- | --- |
| inclure | Non | chaîne | Aucune | `model` ou un chemin qui commence par `model` | Ajoute la ressource correspondante à la baie de disques incluse. Une valeur qui ne commence pas par `model`, telle que `course`, renvoie HTTP 400 avec le titre `Model path doesn't exist` |
| page[curseur] | Non | chaîne | Aucune | Curseur d’un lien précédent suivant | Obtient la page de résultats suivante |
| page[limit] | Non | entier | 10 | Jusqu’à 10 | Enregistrements par page |
| requête | Non | chaîne | Aucune | Tout texte de recherche | Rechercher du texte |
| filter.loTypes | Non | tableau | cours | cours, learningProgram, jobAid, certification, badge, compétence, catalogue, balise | Types de résultats à renvoyer |
| filter.catalogIds | Non | tableau | Aucune | ID de catalogue | Limite les résultats aux catalogues répertoriés |
| filter.learnerState | Non | tableau | Aucune | inscrit, terminé, démarré, non inscrit | États de l’élève à retourner |
| filter.snippetTypes | Non | tableau | Aucune | Une ou plusieurs des catégories suivantes : catalogName, catalogDescription, courseName, courseDescription, courseOverview, courseTag, badgeName, skillName, skillDescription, moduleName, moduleDescription, moduleTag, lpName, lpDescription, lpOverview, jobAidName, jobAidDescription, jobAidTag, certificationName, certificationDescription, certificationOverview, note, discussion, embedLpTag, embedLpDesc, embedLpName, embedLpOverview, certificationTag, lpTag, recProductName, recRoleName, loMetadata | Champs à rechercher |
| tri | Non | chaîne | pertinence | pertinence, name, -name, -date, rating, -rating, effectiveness, dateCreated, -dateCreated | Ordre de tri |
| filter.skillName | Non | tableau | Aucune | Noms de compétence exacts | Limite les résultats aux compétences répertoriées |
| filter.skill.level | Non | tableau | Aucune | Noms exacts des niveaux de compétence | Limite les résultats aux niveaux de compétence répertoriés |
| filter.tagName | Non | tableau | Aucune | Noms de balises exacts | Limite les résultats aux balises répertoriées |
| langue | Non | tableau | Aucune | Codes de langue, tels que en, fr ou ja | Langues à inclure |
| filter.skill.type | Non | chaîne | Aucune | Type de compétence | Limite les résultats de compétence à un type de compétence |
| filter.skill.external.all | Non | booléen | Aucune | vrai ou faux | Si la valeur est True, toutes les compétences externes sont incluses. |
| filter.duration.range | Non | tableau | Aucune | Plages telles que 0-200,300-1200 | Plages de durées à inclure |
| filter.loFormat | Non | tableau | Aucune | Activité, Mixte, Salle de classe, Auto-apprentissage, Salle de classe virtuelle | Formats de diffusion à inclure |
| filter.ignoreHigherOrderLOEnenrollment | Non | booléen | faux | vrai ou faux | Si la valeur est True, répertorie les cours qui appartiennent à un objet d’apprentissage d’ordre supérieur lorsque l’élève y est inscrit |
| filter.ignoreEnhancedLP | Non | booléen | vrai | vrai ou faux | Lorsque cette option est désactivée, elle inclut les programmes d’apprentissage améliorés. |
| filter.priceRange | Non | tableau | Aucune | Plages telles que 0-200,300-1200 | Fourchettes de prix à inclure |
| filter.cityName | Non | tableau | Aucune | Noms de ville exacts | Limite les résultats aux villes répertoriées |
| filter.lo.locationId | Non | tableau | Aucune | Chemin d’accès à un, deux ou trois niveaux : pays, pays et état, ou pays, état et ville | Filtre les objets d’apprentissage par emplacement. Obtenez les ID de GET /data/filters avec le type structuredLocations. Séparez les niveaux par le caractère de barre verticale. Dans l&#39;URL, codez la barre verticale comme %7C |
| filter.announcementsGroupes | Non | tableau | Aucune | ID de groupe d&#39;annonces | Limite les résultats aux groupes répertoriés |
| filter.price | Non | chaîne | Aucune | gratuit ou payant | Objets d’apprentissage gratuits ou payants |
| matchType | Non | chaîne | une phrase | phrase_and_match, phrase, match, bool | Correspondance des mots de la requête. Lorsque le mode est advanceSearch, seule expression_and_match est acceptée |
| mode | Non | chaîne | classicSearch | advanceSearch, classicSearch | Mode de recherche. advanceSearch nécessite matchType=expression_and_match. Avec la valeur par défaut matchType (expression), la requête renvoie HTTP 400 et le message « La recherche avancée ne prend pas en charge le type de correspondance exacte ». Une autre valeur renvoie HTTP 400 avec le titre `Field Type incorrect` |
| autoCompleteMode | Non | booléen | vrai | vrai ou faux | Changement de mode de saisie semi-automatique. En mode Recherche avancée, le service définit toujours la valeur sur true |
| persistSearchHistory | Non | booléen | vrai | vrai ou faux | Enregistre la requête afin qu&#39;elle puisse alimenter les suggestions de recherche |
| boursouflé | Non | booléen | faux | vrai ou faux | Utilise une chaîne de mots lors de la correspondance |
| highlightResults | Non | booléen | vrai | vrai ou faux | Met en surbrillance le texte correspondant dans les extraits de code |
| sortLanguage | Non | tableau | Aucune | Jusqu’à 4 codes de langue | Ordre des langues à utiliser avec les tris de noms |
| filter.creationDate.range | Non | tableau | Aucune | Une plage avec un début et une fin au format ISO 8601 | Plage de dates de création |
| filter.excludeAdaptiveLps | Non | booléen | Aucune | vrai ou faux | Si la valeur est True, exclut les programmes d’apprentissage adaptatif. |
| filter.alternateCompleteLoo.mode | Non | chaîne | Aucune | union, intersection | union inclut des éléments d&#39;achèvement alternatifs avec des résultats normaux. croisement renvoie uniquement les autres éléments de fin de production |
| filter.alternateCompleteLo.exclude | Non | chaîne | Aucune | completed | État de l’élève à exclure des autres résultats d’achèvement |

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

L&#39;objet meta inclut les valeurs formCount et informelCount lorsque le service les renvoie. L&#39;objet links contient self et, lorsqu&#39;une autre page peut exister, next. Utilisez la valeur page[curseur] dans le lien suivant pour charger la page suivante. Une page complète peut renvoyer un lien suivant même s’il ne reste aucun résultat. Arrêtez-vous donc lorsqu’une page renvoie une liste de données vide ou n’a pas de lien suivant.

**Résolvez cette opération.**

1. **Peu ou pas de résultats** (Propriétaire : Auteur) : confirmez que le contenu est publié et visible pour les élèves. (Propriétaire : Administrateur) : confirmez les paramètres de catalogue et de visibilité des élèves. (Propriétaire : développeur) : supprimez un filtre à la fois pour trouver le filtre qui réduit trop les résultats.
2. **400 Requête incorrecte pour une valeur** (Propriétaire : Développeur) : utilisez les valeurs autorisées telles qu&#39;elles sont écrites, y compris la casse, telles que notenrolled.
3. **La page suivante se répète ou s’arrête plus tôt** (propriétaire : développeur) : utilisez le lien suivant le plus récent. Ne réutilisez pas un ancien curseur avec une autre requête.
4. **L’option Inclure n’ajoute rien** (propriétaire : développeur, puis administrateur) : commencez sans inclure, puis ajoutez une inclusion à la fois. Demandez à l’administrateur de confirmer que la ressource associée est visible par l’élève.
5. **400 avec le chemin du modèle de titre n&#39;existe pas** (propriétaire : développeur) : le chemin d&#39;inclusion doit commencer par `model`. Utilisez `include=model` et non un nom de type tel que `course`.
6. **400 lorsque le mode est advanceSearch** (propriétaire : développeur) : envoyez `matchType=phrase_and_match` avec `mode=advanceSearch`. Le type de correspondance par défaut est rejeté dans ce mode.
7. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez la valeur `Retry-After` avant de réessayer. Le taux affiché dans la référence de l’API est de 10 demandes par minute et la limite appliquée peut différer.

## Point de terminaison 10

**POST /search/query**

**Objectif.** Exécute la même recherche que [Point de terminaison 9](#endpoint-9), avec le texte et les filtres de recherche dans un corps JSON. Utilisez-le lorsque vous disposez de nombreuses valeurs de filtre ou que vous souhaitez envoyer des listes de filtres structurés.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 20 demandes par minute.

**Inclure.** Pris en charge. Définissez inclure dans l’URL.

**Emplacement de chaque paramètre.** Définissez include, page[cursor], page[limit] et trier dans l&#39;URL uniquement. Le service remplace toutes les valeurs de ces quatre paramètres dans le corps par les valeurs d’URL (ou les valeurs par défaut). Les valeurs du corps n’ont donc aucun effet. Définissez le texte et les filtres de recherche dans le corps.

**Paramètres d&#39;URL.**

| Nom | Obligatoire | Type | Par défaut | Description |
| --- | --- | --- | --- | --- |
| inclure | Non | chaîne | Aucune | Modèles associés séparés par des virgules |
| page[curseur] | Non | chaîne | Aucune | Curseur d’un lien précédent suivant |
| page[limit] | Non | entier | 10 | Enregistrements par page. Jusqu’à 10 |
| tri | Non | chaîne | pertinence | Mêmes valeurs autorisées que l’opération de recherche de GET |

**Corps de la demande (prêt pour le collage).** Le corps est facultatif. Il s’agit d’un objet JSON plat. Remplacez les valeurs d’exemple avant d’envoyer la demande.

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**Champs du corps.** Le corps contient le texte et les filtres de recherche. Placez chaque champ au niveau supérieur de l’objet JSON, comme dans l’exemple. N’enchaînez pas les champs dans un objet de données ou d’attributs, même si le modèle searchQuery dans la référence API affiche cette structure. Les noms des champs correspondent aux noms des paramètres dans [Point de terminaison 9](#endpoint-9), à l&#39;exception des quatre paramètres d&#39;URL uniquement ci-dessus. La référence de l’API répertorie les filtres de recommandation, de disponibilité et de session dans le modèle courant sans description. Ce guide ne les documente donc pas. Testez chaque champ utilisé dans votre compte de test avant de vous y fier en production.

- Recherche de texte : requête
- Types et catalogues : filter.loTypes, filter.catalogIds
- États de l’élève : filter.learnerState
- Champs à rechercher : filter.snippetTypes
- Compétences et balises : filter.skillName, filter.skill.level, filter.skill.type, filter.skill.external.all, filter.tagName
- Langues : langue, triLangue
- Durée et prix : filter.duration.range, filter.priceRange, filter.price
- Livraison et inscription : filter.loFormat, filter.ignoreHigherOrderLOEnenrollment, filter.ignoreEnhancedLP, filter.excludeAdaptiveLps
- Emplacement et groupes : filter.cityName, filter.lo.locationId, filter.announcementsGroups
- Date de création : filter.creationDate.range
- Autre achèvement : filter.alternateCompleteLo.mode, filter.alternateCompleteLo.exclude
- Correspondance et affichage : matchType, stemmed, highlightResults, persistSearchHistory

**Exemple de demande (URL).**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

Envoyez ensuite le corps prêt à coller illustré ci-dessus.

**Réponse.** La réponse correspond à [Point de terminaison 9](#endpoint-9) : un ensemble de données de résultats de recherche, avec des méta-comptes et un lien suivant lorsque d&#39;autres résultats existent.

**Confirmez le résultat.** Vérifiez que les résultats correspondent à la requête et aux filtres envoyés. Dans votre compte de test, comparez un résultat avec la même recherche dans l’expérience de l’élève.

**Résolvez cette opération.**

1. **Demande 400 incorrecte pour une valeur de corps** (Propriétaire : Développeur) : vérifiez les valeurs autorisées pour filter.loTypes, filter.learnerState, filter.loFormat et matchType. Corrigez la valeur avant de renvoyer la demande.
2. **Le format ou le tri de page dans le corps ne s&#39;applique pas** (propriétaire : développeur) : déplacer la page[limite], page[curseur], inclure et trier vers l&#39;URL.
3. **Les résultats ne reflètent pas vos filtres** (Propriétaire : Développeur) : confirmez que le corps est un fichier JSON valide, que les noms de champ correspondent à la liste ci-dessus et que les tableaux utilisent la syntaxe de tableau JSON.
4. **Résultats vides** (Propriétaire : Auteur, puis Administrateur) : suivez les mêmes vérifications que [Point de terminaison 9](#endpoint-9).
5. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez avant de réessayer. La limite est de 20 demandes par minute.

## Point de terminaison 11

**GET /search/suggestions**

**Objectif.** Renvoie des suggestions de recherche pour une zone de recherche. Utilisez learnerHistory pour des suggestions basées sur les propres recherches de l’élève, et accountHistory pour des recherches populaires dans le compte.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 20 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Par défaut | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- | --- |
| limite | Non | entier | 10 | Jusqu’à 10 pour accountHistory. La référence API répertorie jusqu’à 200 pour learnerHistory | Nombre de suggestions à renvoyer |
| suggestionType | Non | chaîne | learnerHistory | learnerHistory, accountHistory | Source des suggestions |
| requête | Non | chaîne | Aucune | Tout texte de recherche | Texte à faire correspondre. La référence API indique que cela fonctionne uniquement avec accountHistory |
| langue | Non | tableau | Aucune | Codes de langue, tels que en, fr ou ja. Séparez les valeurs par des virgules | Langues à prendre en compte |

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Le tableau de données contient des ressources searchSuggestion. La référence de l’API ne répertorie pas leurs noms d’attributs. Confirmez donc les champs dans votre réponse au test.

**Résolvez cette opération.**

1. **learnerHistory ne renvoie aucune suggestion** (Propriétaire : Développeur) : vérifiez que vos appels de recherche enregistrent la requête. Utilisez persistSearchHistory=true, qui est l&#39;option par défaut, dans [Point d&#39;entrée 9](#endpoint-9) ou [Point d&#39;entrée 10](#endpoint-10). Testez ensuite avec un élève qui a exécuté des recherches.
2. **accountHistory ne renvoie aucune suggestion** (Propriétaire : Administrateur) : accountHistory utilise les recherches populaires dans le compte. Confirmez que le compte a une activité de recherche, puis essayez une requête plus courte.
3. **Demande de limite de 400 incorrecte** (propriétaire : développeur) : utilisez 10 ou moins pour accountHistory. Utilisez 200 ou moins pour learnerHistory.
4. **Le texte de la requête n&#39;a aucun effet** (Propriétaire : Développeur) : send suggestionType=accountHistory avec la requête. La référence API indique que la requête fonctionne uniquement avec accountHistory.
5. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : suivez les étapes de jeton et d’autorisation dans [Point de terminaison 1](#endpoint-1).
6. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez avant de réessayer. La limite est de 20 demandes par minute. Rejeter la saisie pour que chaque frappe de touche n’envoie pas de demande.

## Point de terminaison 12

**GET /social/search**

**Objectif.** Recherche l’élève connecté dans les tableaux et publications d’apprentissage par les réseaux sociaux. Utilisez-le pour une page de recherche de communauté.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 15 demandes par minute.

**Inclure.** Pris en charge. Séparez les valeurs par des virgules.

**Paramètres.**

| Nom | Obligatoire | Type | Par défaut | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- | --- |
| inclure | Non | chaîne | Aucune | Noms de modèles séparés par des virgules | Ajoute des ressources associées à la baie de disques incluse |
| page[curseur] | Non | chaîne | Aucune | Curseur d’un lien précédent suivant | Obtient la page de résultats suivante |
| page[limit] | Non | entier | 10 | Jusqu’à 10 | Enregistrements par page |
| requête | Non | chaîne | Aucune | Tout texte de recherche | Rechercher du texte |
| filter.socialTypes | Non | tableau | panorama | forum, publication | Type de résultat social. Envoyer une valeur par demande |
| filter.snippetTypes | Non | tableau | Aucune | La référence API ne répertorie pas les valeurs autorisées pour cette opération | Champs à rechercher |
| tri | Non | chaîne | pertinence | pertinence | Seul le tri par pertinence est disponible |
| langue | Non | tableau | Aucune | Codes de langue, tels que en | Langues à prendre en compte |
| restrictedScopeWrite | Non | booléen | faux | vrai ou faux | Applique la recherche aux forums sur lesquels l’élève dispose de l’autorisation Écriture, comme décrit dans la référence API |
| boardId | Non | chaîne | Aucune | ID du forum | Limite la recherche à un seul forum. Fonctionne uniquement lorsque filter.socialTypes est post |

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Les résultats utilisent le type searchResult, comme dans [Point de terminaison 9](#endpoint-9). La référence de l’API ne dit pas quels attributs sont inclus dans les résultats des réseaux sociaux. Vérifiez donc les champs dans votre réponse au test.

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

Les valeurs ci-dessus sont des exemples.

**Résolvez cette opération.**

1. **Les publications n&#39;apparaissent pas** (propriétaire : développeur) : confirmez que filter.socialTypes est une publication. Envoyez une valeur filter.socialTypes par demande.
2. **boardId est ignoré** (propriétaire : développeur) : boardId fonctionne uniquement lorsque filter.socialTypes est publié. Supprimez-le pour les recherches dans les tableaux.
3. **Un forum ou une publication est manquant** (Propriétaire : Administrateur) : vérifiez que l’élève a accès au forum dans vos paramètres d’administration. La référence API ne décrit pas les règles d’accès pour les forums.
4. **Résultats inattendus avec restrictedScopeWrite** (Propriétaire : Administrateur) : confirmez les forums pour lesquels l’élève dispose d’une autorisation d’écriture. Testez ensuite avec et sans le paramètre.
5. **Résultats vides pour une requête valide** (Propriétaire : Développeur, puis Administrateur) : supprimez les filtres de langue et d&#39;extrait de code, puis rajoutez-les un par un. Confirmez que le contenu du forum ou de la publication est publié et visible par l’élève.
6. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : suivez les étapes de jeton et d’autorisation dans [Point de terminaison 1](#endpoint-1).
7. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez avant de réessayer. La limite est de 15 demandes par minute.

## Point de terminaison 13

**GET /uploadInfo**

**Objectif.** Renvoie les informations de mise à jour du contenu. La référence API ne définit pas les champs de réponse. Confirmez-les dans votre compte de test avant de les développer.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 15 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.** Aucun paramètre de requête.

**Exemple de demande.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** La réponse est un objet vide ou un ensemble de détails de téléchargement. La référence API ne définit pas les champs de détails de téléchargement, ne les codez pas en dur.

**Résolvez cette opération.**

1. **Objet vide renvoyé** (Propriétaire : Développeur) : un objet vide est une réponse valide dans la référence API. Ne le traitez pas comme une erreur en soi. Confirmez le comportement attendu dans votre compte de test avant de vous y fier.
2. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : suivez les étapes de jeton et d’autorisation dans [Point de terminaison 1](#endpoint-1).
3. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez avant de réessayer. La limite est de 15 demandes par minute.

## Point de terminaison 14

**GET /uploadSignature**

**Objectif.** Renvoie une signature pour la valeur to_sign que vous envoyez. Utilisez-le lorsque votre flux de téléchargement de contenu nécessite une valeur signée.

**Accès.** Contexte de l&#39;élève : élève:read. Contexte administrateur : non pris en charge.

**Taux.** 15 demandes par minute.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- |
| to_sign | Oui | chaîne | Toute chaîne | Valeur to_sign à signer. La référence API ne décrit pas son format |
| datetime | Oui | chaîne | Toute chaîne | Valeur de date et d&#39;heure de la demande. La référence API ne décrit pas son format |

**Exemple de demande.** Encodez les deux valeurs par URL.

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Le champ Signature se trouve au niveau supérieur de la réponse. La réponse n&#39;est pas insérée dans un objet de données.

```json
{
  "Signature": "<signature-value>"
}
```

**Résolvez cette opération.**

1. **400 Requête incorrecte** (Propriétaire : développeur) : to_sign et datetime sont requis. Vérifiez les noms des paramètres et codez les deux valeurs par URL.
2. **Signature manquante dans la réponse** (Propriétaire : Développeur) : confirmez que la réponse est l’objet Signature ci-dessus et que vous appelez le chemin uploadSignature plutôt que uploadInfo.
3. **Le téléchargement est rejeté après que vous avez utilisé la signature** (Propriétaire : Développeur) : la référence API ne décrit pas la durée pendant laquelle une signature reste valide ni la façon dont la destination du téléchargement la vérifie. Demandez une nouvelle signature pour chaque tentative de téléchargement au lieu de réutiliser une ancienne.
4. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : suivez les étapes de jeton et d’autorisation dans [Point de terminaison 1](#endpoint-1).
5. **429 Demandes trop nombreuses** (propriétaire : développeur) : attendez avant de réessayer. La limite est de 15 demandes par minute.

## Point de terminaison 15

**GET /elthor/check**

**Objectif.** Vérifie si une version de l’application de bureau (elthor) est prise en charge. La réponse renvoie une valeur ok de true ou false.

**Accès.** Contexte de l’élève : non pris en charge. Contexte administrateur : admin:read.

**Taux.** La référence API ne répertorie pas de limite de débit pour cette opération.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- |
| version | Oui | chaîne | Quatre nombres entiers séparés par des points, par exemple 1.0.1.325 | Version de l’application de bureau à vérifier |

**Exemple de demande.** Cette opération n&#39;a pas de corps de requête.

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** La réponse est un objet plat. Il n&#39;est pas enveloppé dans un objet de données.

```json
{
  "ok": true
}
```

**Signification du résultat.** La référence API ne définit pas la règle derrière la valeur ok. N’utilisez pas ce résultat comme seule vérification de version. Confirmez le comportement attendu avec votre contact ALM avant de vous y fier.

**Résolvez cette opération.**

1. **400 Requête incorrecte** (propriétaire : développeur) : la version doit avoir exactement quatre nombres entiers séparés par des points, tels que 1.0.1.325. Supprimez les lettres, les espaces et les préfixes tels que v.
2. **ok est faux pour une version que vous pensez réussir** (Propriétaire : Développeur) : vérifiez que la chaîne de version correspond à la version signalée par l&#39;application de bureau. Confirmez ensuite le comportement attendu avec votre contact ALM, comme décrit ci-dessus.
3. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : cette opération nécessite un jeton de contexte administrateur avec l’administrateur:read. Suivez les étapes de jeton et d&#39;autorisation dans [Point de terminaison 1](#endpoint-1). Un auteur ne peut pas accorder cette portée.

## Point de terminaison 16

**GET /bulkimport/cansync**

**Objectif.** Vérifie si l&#39;exécution de l&#39;importation en bloc peut accepter des fichiers de contenu ou de métadonnées maintenant. Appelez cette opération avant de copier les fichiers dans le dossier FTP. La référence API indique de copier ces fichiers uniquement après le résultat de réussite.

**Accès.** Contexte de l’élève : non pris en charge. Contexte administrateur : admin:write. Cette opération utilise une demande de GET, mais nécessite la portée admin:write.

**Taux.** La référence API ne répertorie pas de limite de débit pour cette opération.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- |
| migrationProjectId | Non | entier | ID de votre projet de migration | Obligatoire lorsque plusieurs projets de migration d’API sont activés dans le compte ou lorsque vous souhaitez cibler un projet spécifique |

**Exemple de demande.** Cette opération n&#39;a pas de corps de requête.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Le résultat comporte un code de résultat et les deux résultats utilisent le format d&#39;erreur décrit dans [Résoudre les erreurs](#troubleshoot-errors).

- **Réussite :** HTTP 200 avec le code BULKIMPORT_CAN_SYNC_NOW. Copiez les fichiers uniquement après avoir obtenu ce résultat.
- **Pas prêt :** erreur avec le code BULKIMPORT_ERROR_CANNOT_SYNC et un message détaillé expliquant la raison.

Lisez le code, pas seulement le statut HTTP. La référence de l’API répertorie la réponse positive comme un objet vide. Utilisez donc le code pour distinguer les résultats.

**Résolvez cette opération.**

1. **BULKIMPORT_ERROR_CANNOT_SYNC est renvoyé** (propriétaire : développeur) : lisez le message détaillé pour la raison. Demandez ensuite à un administrateur de confirmer que la configuration de l’importation en bloc pour le compte est correcte (propriétaire : administrateur). Réessayez après confirmation de l’administrateur.
2. **Plusieurs projets de migration d’API sont activés** (Propriétaire : Développeur) : ajoutez migrationProjectId à la demande.
3. **Les fichiers ont été copiés avant le résultat** (Propriétaire : Développeur) : supprimez les fichiers copiés du dossier FTP, appelez à nouveau cette opération et copiez les fichiers uniquement après BULKIMPORT_CAN_SYNC_NOW.
4. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : le jeton a besoin de la portée d’administrateur:write. Un jeton d’élève ne fonctionne pas pour cette opération. Suivez les étapes de jeton et d&#39;autorisation dans [Point de terminaison 1](#endpoint-1).

## Point de terminaison 17

**GET /bulkimport/runStatus**

**Objectif.** Renvoie l’état d’une exécution d’importation en bloc. Lorsqu’une tâche comporte un fichier d’erreur, la réponse inclut un lien de téléchargement temporaire.

**Accès.** Contexte de l’élève : non pris en charge. Contexte administrateur : admin:write.

**Taux.** La référence API ne répertorie pas de limite de débit pour cette opération.

**Inclure.** Non pris en charge.

**Paramètres.**

| Nom | Obligatoire | Type | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- |
| migrationProjectId | Oui | entier | ID de votre projet de migration | Projet de migration d’API propriétaire de l’exécution |
| sprintId | Oui | entier | ID sprint du projet de migration | Le sprint qui contient la série |
| sprintRunId | Oui | entier | ID de la série de sprint correspondant à ce sprint | Exécuter pour vérifier |

**Exemple de demande.** Cette opération n&#39;a pas de corps de requête.

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Une réponse réussie possède le titre MIGRATION_STATUS_RETRIEVED_SUCCESSFUL et un objet migrationStatusResponse. La référence API ne définit pas les champs dans migrationStatusResponse.

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**Télécharger les liens.** Les valeurs errorCsvLink et errorLogLink sont des liens temporaires. Elles expirent 7 jours après la génération de la réponse. Si un champ de lien est manquant ou vide pour une tâche, la réponse ne contient aucun lien de téléchargement pour cette tâche.

**Résolvez cette opération.**

1. **Demande 400 incorrecte** (propriétaire : développeur) : les trois ID sont requis. Utilisez les ID de projet de migration, de sprint et de sprint qui appartiennent à la même exécution.
2. **Un lien de téléchargement a expiré ou l&#39;accès est refusé** (propriétaire : développeur) : appelez à nouveau cette opération pour obtenir un nouveau lien. Téléchargez le fichier rapidement, car les liens expirent après 7 jours.
3. **Aucun lien de téléchargement pour une tâche** (propriétaire : développeur) : vérifiez l&#39;entrée jobList pour la tâche attendue. Un champ de lien manquant ou vide signifie que la réponse ne contient aucun lien pour cette tâche.
4. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : le jeton a besoin de la portée d’administrateur:write. Suivez les étapes de jeton et d&#39;autorisation dans [Point de terminaison 1](#endpoint-1).

## Point de terminaison 18

**POST /bulkimport/startrun**

**Objectif.** Démarre une exécution d&#39;importation en bloc. Un ordre typique consiste à vérifier les fichiers avec [Point de terminaison 16](#endpoint-16), à copier les fichiers dans le dossier FTP, à démarrer l&#39;exécution ici, puis à vérifier la progression avec [Point de terminaison 17](#endpoint-17).

**Accès.** Contexte de l’élève : non pris en charge. Contexte administrateur : admin:write.

**Taux.** La référence API ne répertorie pas de limite de débit pour cette opération.

**Inclure.** Non pris en charge.

**Paramètres.** Tous les paramètres sont des paramètres de requête. Cette opération n&#39;a pas de corps de requête.

| Nom | Obligatoire | Type | Par défaut | Valeurs autorisées | Description |
| --- | --- | --- | --- | --- | --- |
| compte de verrouillage | Non | booléen | faux | vrai ou faux | Définissez sur true pour verrouiller le compte au démarrage de l’exécution. La valeur par défaut false ne verrouille pas le compte |
| catalogid | Non | entier | -1 | ID de catalogue | Catalogue de destination pour cette exécution. Le -1 par défaut est répertorié dans la référence API |
| migrationProjectId | Non | entier | Aucune | ID de votre projet de migration | Obligatoire lorsque plusieurs projets de migration d’API sont activés dans le compte ou lorsque vous souhaitez démarrer un projet spécifique |

**Exemple de demande.** Cette opération n&#39;a pas de corps de requête.

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse.** Une réponse réussie porte le titre BULKIMPORT_RUN_INITIATED_SUCCESSFUL et un objet source. L&#39;objet migrationInfo contient des détails d&#39;exécution. La référence API ne définit pas ses champs.

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**Utiliser un compte de test.** Le démarrage d’une exécution modifie le contenu. Définir lockaccount sur true verrouille également le compte au démarrage de l&#39;exécution. Testez les deux paramètres dans un compte de test.

**Résolvez cette opération.**

1. **L&#39;exécution ne démarre pas** (Propriétaire : Développeur) : lisez le message d&#39;erreur détaillé. Appelez ensuite [Point de terminaison 16](#endpoint-16) pour confirmer que les fichiers peuvent se synchroniser, puis réessayez.
2. **Plusieurs projets de migration d’API sont activés** (Propriétaire : Développeur) : ajoutez migrationProjectId à la demande.
3. **Le compte est verrouillé après le démarrage de l&#39;exécution** (Propriétaire : Admin) : lockaccount=true verrouille le compte au démarrage de l&#39;exécution. Utilisez false sauf si vous avez besoin du verrou. Demandez à un administrateur de confirmer le statut de verrouillage du compte dans l’interface utilisateur d’administration avant de le modifier.
4. **Vous ne pouvez pas voir la progression de la série** (Propriétaire : Développeur) : appelez [Endpoint 17](#endpoint-17) avec les ID de série de sprint et de série de sprint pour la série. La référence de l’API ne dit pas où trouver ces ID. Confirmez-les auprès de votre administrateur (propriétaire : administrateur).
5. **401 non autorisé** (propriétaire : développeur, puis administrateur de l’intégration) : le jeton a besoin de la portée d’administrateur:write. Suivez les étapes de jeton et d&#39;autorisation dans [Point de terminaison 1](#endpoint-1).

## Résolution des erreurs

Chaque réponse d’erreur comprend un code d’état HTTP. Le corps peut également inclure un nom d’erreur, un titre ou un message détaillé. Le format du corps peut varier selon les opérations. Lisez donc le corps entier avant de modifier la demande.

Certaines réponses de réussite renvoient également un code de résultat, tel que les résultats de l&#39;importation en bloc dans [Point d&#39;entrée 16](#endpoint-16), [Point d&#39;entrée 17](#endpoint-17) et [Point d&#39;entrée 18](#endpoint-18). Lisez le code ainsi que l’état.

### codes d’état HTTP

| Statut | Ce que cela signifie | Par où commencer | Propriétaire |
| --- | --- | --- | --- |
| 200 OK | La demande a réussi. Certaines opérations renvoient également un titre de résultat ou un code dans le corps. | Lisez le corps du titre ou du code. | Développeur |
| 400 Requête Incorrecte | Un paramètre, une valeur de chemin ou une valeur de corps est manquant, non valide ou non autorisé. Certaines opérations renvoient également une erreur nommée. | Suivez les étapes pour 400 erreurs dans la section [Étapes pour toute 400 mauvaise demande](#steps-for-any-400-bad-request). | Développeur, puis Auteur ou Administrateur lorsque l’erreur nomme une condition de données |
| 401 Non Autorisé | Le jeton est manquant, a expiré ou ne correspond pas au rôle ou à la portée dont l’opération a besoin. | Suivez les étapes relatives aux erreurs 401 dans la section [Étapes pour toute erreur 401 non autorisée](#steps-for-any-401-unauthorized). | Développeur, puis administrateur d’intégration ou administrateur |
| 429 Demandes De Trop | Les demandes pour l’opération sont au-dessus de la limite dans la référence API. | Patientez, puis réessayez plus lentement. | Développeur |
| 500 et versions ultérieures | ALM n&#39;a pas pu répondre à la demande. | Réessayez ultérieurement. Si l’erreur persiste, contactez le support ALM en indiquant l’heure et le point d’entrée. | Développeur, puis support ALM |

### Erreurs nommées

Recherchez le nom dans le corps de la réponse. Les propriétaires de chaque nom sont répertoriés dans les étapes de dépannage de l&#39;opération.

| Nom | Statut | L’endroit où il apparaît |
| --- | --- | --- |
| INCORRECT_FILTER | 400 | [Point de terminaison 7](#endpoint-7) |
| OBJECT_DOESNT_EXIST | 400 | [Point de terminaison 6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [Point de terminaison 4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [Point de terminaison 4](#endpoint-4) |
| ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | 400 | [Point de terminaison 4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [Point de terminaison 4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [Point de terminaison 4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | Réponse d’erreur | [Point de terminaison 16](#endpoint-16) |

Les résultats positifs utilisent également des codes de résultat. Considérez ces codes comme des réussites et non comme des erreurs.

| Code | L’endroit où il apparaît | Signification |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [Point de terminaison 16](#endpoint-16) | La vérification a réussi et la synchronisation peut commencer maintenant. Renvoie HTTP 200. |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFUL | [Point de terminaison 17](#endpoint-17) | L&#39;état d&#39;exécution a été renvoyé. |
| BULKIMPORT_RUN_INITIATED_SUCCESSFUL | [Point De Terminaison 18](#endpoint-18) | La course a commencé. |

### Étapes pour toute 400 mauvaise demande

1. Lisez le nom ou le message d’erreur dans le corps de la réponse. (Propriétaire : développeur)
2. Comparez la demande avec la table Paramètres de l&#39;opération. Vérifiez l’orthographe de chaque nom, les valeurs requises, les valeurs autorisées et le type de chaque valeur. (Propriétaire : développeur)
3. Vérifiez les valeurs de chemin et les ID. Vérifiez que chaque ID est du bon type, que l’objet existe et qu’il appartient au compte auquel vous êtes connecté. Confirmez que vous appelez l’hôte régional du compte. (Propriétaire : développeur)
4. Supprimez les paramètres facultatifs et rappelez l&#39;opération. Ensuite, ajoutez-les un par un pour trouver celui qui provoque l’erreur. (Propriétaire : développeur)
5. Si l’erreur nomme une condition de données, telle que l’inscription, l’achèvement ou un paramètre, vérifiez cette condition dans l’interface utilisateur de l’administrateur ou de l’auteur. Utilisez le propriétaire indiqué dans les étapes de l&#39;opération. Une erreur de format ou de type n’ayant pas de correctif d’interface utilisateur, corrigez plutôt la demande. (Propriétaire : Administrateur ou Auteur)
6. Si la demande est valide et que l’erreur persiste, contactez le support ALM. Incluez l’heure, le point de terminaison, les noms de paramètres et le nom d’erreur ou le message détaillé. Ignorer les jetons et les données personnelles. (Propriétaire : développeur)

### Étapes pour tout 401 non autorisé

1. Confirmez que la demande comprend un en-tête d’autorisation avec un jeton de support et que le jeton n’a pas expiré. Ne collez jamais de jetons dans des tickets, des documents ou des journaux. (Propriétaire : développeur)
2. Confirmez l’hôte régional. Utilisez l’hôte régional du compte pour Autoriser et pour chaque demande. (Propriétaire : développeur)
3. Confirmez le contexte du rôle. Utilisez un jeton d&#39;élève pour les opérations d&#39;élève et un jeton d&#39;administrateur pour les opérations d&#39;administrateur, comme l&#39;indique la ligne Accès dans chaque section. (Propriétaire : développeur)
4. Confirmez les portées. Le jeton doit inclure l’étendue dont l’opération a besoin : élève:read, élève:write, administrateur:read ou administrateur:write. Les portées sont des autorisations OAuth, pas des rôles de compte, un auteur ne peut donc pas les ajouter. Demandez à un administrateur d’intégration de confirmer l’octroi. Voir [Dépendances d&#39;administration, d&#39;auteur et de configuration d&#39;intégration](#admin-author-and-integration-setup-dependencies). (Propriétaire : Administrateur de l’intégration)
5. Confirmez le rôle de l’utilisateur. Les opérations d’administration nécessitent un utilisateur avec le rôle Admin. Un auteur ne peut pas remplacer les autorisations. Demandez à un administrateur de confirmer le rôle dans l’interface utilisateur d’administration. (Propriétaire : Administrateur)
6. Autorisez à nouveau avec le rôle et les portées corrects, soit via Sélectionner le rôle et Autoriser dans la référence d’API Swagger, soit via votre flux OAuth. Rappelez ensuite l’opération. (Propriétaire : développeur)
7. Si l’erreur persiste, contactez le support ALM en indiquant l’heure, le point de terminaison et le corps de la réponse. Ignorer les jetons. (Propriétaire : développeur, puis support ALM)

## Notes d’utilisation importantes

- **Testez avant de modifier les données.** Utilisez un compte de test pour les opérations qui modifient les données ou enregistrent l&#39;activité, telles que `refreshCompletion`, `jobAidDownloaded`, `startrun` et toute modification d&#39;administrateur.
- **Lire le code de résultat.** Les opérations d’importation en bloc peuvent renvoyer un message de réussite ou d’erreur dans le corps. Lisez le code ainsi que l’état HTTP. Voir [Résolution des erreurs](#troubleshoot-errors).
- **Vérifier l&#39;étendue des opérations de GET.** Certaines opérations de GET nécessitent des portées d&#39;écriture. `GET /bulkimport/cansync` et `GET /bulkimport/runStatus` utilisent admin:write. Cochez la ligne Accès dans chaque section.
- **Envoyez plusieurs valeurs sous forme de liste séparée par des virgules.** Par exemple : cours, programme d’apprentissage. La référence API n’affichant pas de format à paramètres répétés, testez chaque filtre matriciel dans votre compte de test.
- **Utilisez le curseur de l&#39;objet links.** Les curseurs vous déplacent dans un jeu de résultats. Ne les stockez pas comme points de contrôle pour la synchronisation. Voir [Conventions, pagination, tri et limites](#conventions-pagination-sorting-and-limits).
- **Les liens de téléchargement doivent expirer.** Les liens de téléchargement renvoyés par `GET /bulkimport/runStatus` expirent 7 jours après la génération de la réponse.
- **Conserver les jetons privés.** Envoyez des jetons uniquement dans l’en-tête Autorisation. Conservez-les en dehors des URL, des journaux, des captures d’écran et des tickets de support.
- **Respectez les valeurs de taux.** Chaque section d&#39;opération répertorie sa valeur de demandes par minute. La référence API ne décrit pas en détail le fonctionnement de l’application. Ajoutez donc des retards et des nouvelles tentatives à votre application.
- **Attendez-vous à des formes de réponse différentes.** La plupart des réponses utilisent le format JSON:API. La vérification de l&#39;application de bureau, la signature de téléchargement et les opérations d&#39;importation en bloc renvoient des objets plus simples, et `GET /go` renvoie une redirection. Chaque section affiche les champs.
- **Utilisez la norme ISO 8601 pour les dates.** Les filtres de date et les champs de date utilisent le format ISO 8601 indiqué dans chaque section.
- **Données d’élève Protect.** Certains résultats incluent des données personnelles, telles que des adresses e-mail. Stockez uniquement ce dont votre application a besoin.

## Création de workflows communs

Les workflows ci-dessous montrent comment les opérations s’emboîtent. Testez-les dans un compte de test.

### Page de recherche des élèves

1. Appelez `GET /search` avec la requête, les filtres, la limite de pages et l’ordre de tri dont votre page a besoin. Utilisez `POST /search/query` si vous préférez envoyer la même recherche qu’un corps JSON.
2. Pendant que l’élève tape, appelez `GET /search/suggestions` avec le texte saisi. Utilisez le paramètre limit pour contrôler le nombre de suggestions.
3. Afficher la première page. Pour la page suivante, envoyez la valeur page[curseur] à partir de l&#39;objet links. S’arrête lorsqu’aucun lien suivant n’est renvoyé ou que la liste de données est vide.
4. Lorsque l’élève modifie la requête ou un filtre, recommencez sans curseur.
5. Pour restaurer la dernière recherche de l’élève, stockez les valeurs de requête et de filtre dans votre application. N’utilisez pas de curseur comme point de restauration.

### Bannière d’annonce

1. Appelez `GET /announcements` avec la page[limit] à 10 ou moins et triez sur `-liveDate` pour afficher d&#39;abord les annonces les plus récentes.
2. Affichez la liste dans votre bannière ou panneau. Pour charger davantage, augmentez à chaque fois le décalage[de la page] de la limite de pages.
3. Lorsque l’élève sélectionne un élément, appelez `GET /announcements/{id}` avec l’ID dans la réponse de liste.

### Actualisation complète

1. Inscrivez d&#39;abord l&#39;élève au cours ou à l&#39;instance du programme d&#39;apprentissage. Cette opération n’inscrit pas l’élève.
2. Appelez `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` avec un jeton d&#39;élève dont la portée est l&#39;élève :write.
3. Une réponse réussie a un corps vide. Si la réponse nomme une erreur, suivez les étapes indiquées dans [Point de terminaison 4](#endpoint-4).
4. Vérifiez l’état d’achèvement de l’élève dans votre compte de test.

### Téléchargements d’assistance à la tâche

1. Lorsque l’élève télécharge réellement une assistance à la tâche, appelez `POST /jobAid/{jobAidId}/jobAidDownloaded` une fois pour ce téléchargement. Ne l’appelez pas pour les clics qui ne démarrent pas un téléchargement.
2. Utilisez l’ID d’assistance à la tâche renvoyé par ALM, y compris le préfixe jobAid.
3. Testez l&#39;appel dans un compte de test avant de publier la modification.

### Séquence d’importation en bloc (administrateur)

1. Appelez `GET /bulkimport/cansync` avec un utilisateur qui a le rôle d&#39;administrateur et un jeton avec la portée d&#39;administrateur:write. Continuez uniquement lorsque le code de résultat est BULKIMPORT_CAN_SYNC_NOW.
2. Préparez et copiez vos fichiers de migration comme décrit par votre processus d’importation, avant de commencer l’exécution.
3. Appeler `POST /bulkimport/startrun`. Le code de résultat BULKIMPORT_RUN_INITIATED_SUCCESSFUL indique que l’exécution a démarré.
4. Appelez `GET /bulkimport/runStatus` pour vérifier la progression. Lisez l’état de chaque réponse et réessayez après un certain délai.
5. Si la réponse inclut des liens de fichiers d’erreur, téléchargez-les dans les 7 jours.

### Vérification de la version de l’application de bureau

1. Appelez `GET /elthor/check` avec la version signalée par votre application, au format décrit par [Point de terminaison 15](#endpoint-15).
2. Lisez le résultat ok. La référence API ne décrit pas la règle de décision. Confirmez-la avec la prise en charge ALM avant d’utiliser le résultat pour bloquer des élèves ou afficher des invites.

## Résoudre les problèmes et préparer le lancement

Utilisez cette liste de contrôle avant de passer en direct. Chaque élément renvoie à la section qui l’explique.

- [ ] Confirmez que votre application utilise l&#39;hôte régional du compte pour l&#39;autorisation et chaque demande. Voir [Authentification, régions et sécurité en écriture](#authentication-regions-and-write-safety).
- [ ] Autorisez chaque rôle avec les étendues dont ses opérations ont besoin. Voir [Dépendances d&#39;administration, d&#39;auteur et de configuration d&#39;intégration](#admin-author-and-integration-setup-dependencies).
- [ ] Testez chaque opération que vous utilisez dans un compte de test, y compris les cas 400 et 401 dans [Résoudre les erreurs](#troubleshoot-errors).
- [ ] Testez les filtres de recherche, les options de tri et la pagination avec un compte d&#39;élève test. Confirmez que la boucle de votre curseur s’arrête lorsqu’aucun lien suivant n’est renvoyé.
- [ ] Testez la liste des annonces et les appels détaillés. Vérifiez que la limite de pages est inférieure ou égale à 10.
- [ ] Inscrivez un élève test, appelez `refreshCompletion` et confirmez l&#39;état d&#39;achèvement.
- [ ] Exécutez d&#39;abord les vérifications d&#39;importation en bloc, `GET /bulkimport/cansync` et `GET /bulkimport/runStatus`, dans un compte de test. Utilisez lockaccount=true en production uniquement avec l&#39;approbation d&#39;un administrateur.
- [ ] Stockez les jetons en toute sécurité et évitez de les enregistrer dans les journaux, les URL et les tickets.
- [ ] Gérer HTTP 429 avec un délai et une nouvelle tentative. Conservez chaque appel dans la valeur de demandes par minute de sa section.
- [ ] Vérifiez que les liens Swagger utilisés pointent vers la région utilisée par votre compte.

## FAQ

**Pourquoi la limite de pages dans le corps de ma demande ne s’applique-t-elle pas ?**
Les valeurs d&#39;URL remplacent les valeurs de page[limite], de page[curseur], incluent et trient les valeurs dans le corps. Si l’URL ne les inclut pas, les valeurs par défaut s’appliquent : 10 pour la limite de pages et la pertinence pour le tri. Envoyez les valeurs dans l’URL.

**refreshCompletion inscrit-il un élève ?**
Non. Inscrivez d’abord l’élève. L’opération renvoie ERROR_NOT_ENROLLED lorsque l’élève n’est pas inscrit.

**Pourquoi la vérification cansync retourne-t-elle HTTP 200 ?**
La réussite utilise HTTP 200 avec le code BULKIMPORT_CAN_SYNC_NOW. Lisez le code pour distinguer le succès de l’échec.

**Pourquoi la référence API affiche-t-elle un objet vide pour la réussite de l’importation en bloc ?**
La référence répertorie la réponse positive en tant qu’objet vide. Le code de résultat dans le corps affiche toujours le résultat.

**Pourquoi mes liens de téléchargement runStatus cessent-ils de fonctionner ?**
Les liens de téléchargement expirent 7 jours après la génération de la réponse. Appelez à nouveau `GET /bulkimport/runStatus` pour obtenir de nouveaux liens.

**Un auteur peut-il appeler les opérations d’administration ?**
Non. Les opérations d’administration nécessitent un utilisateur avec le rôle d’administrateur et un jeton avec des portées d’administration. Un auteur ne peut pas remplacer les autorisations.

**Pourquoi ma recherche renvoie-t-elle un lien suivant sur une page sans plus de résultats ?**
Une page complète peut inclure un lien suivant même s’il ne reste aucun résultat. Arrêter lorsque la réponse n&#39;a pas de lien suivant ou que la liste de données est vide.

**Pourquoi le lien /go demande-t-il à l’élève de se connecter ?**
L’élève se connecte au compte ALM de la région où le lien s’ouvre. Si le lien s’ouvre sur un autre hôte régional, utilisez l’hôte du compte de l’élève.

**Pourquoi la vérification de l’application de bureau ne correspond-elle pas à mes attentes ?**
La référence API ne décrit pas la règle de décision. Confirmez la règle avec la prise en charge d’ALM avant de l’utiliser.

## Ressources supplémentaires

- Référence de l’API Swagger, États-Unis : [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Référence de l’API Swagger, UE : [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Référence de l’API Swagger, APAC : [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Référence de l’API Swagger, France : [learningmanagerfr.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Manuel du développeur Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- Guides associés : Guide du développeur des API Badge ALM, Guide du développeur des API du catalogue ALM et Guide du développeur des API utilisateur ALM.
