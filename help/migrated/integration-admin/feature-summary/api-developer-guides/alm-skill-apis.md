---
title: API de compétence Adobe Learning Manager - Guide du développeur
description: Lisez les définitions et les niveaux de compétence, suivez la progression des compétences de l’élève et gérez ses intérêts dans vos applications.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# API de compétence Adobe Learning Manager - Guide du développeur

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
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Intégrez des compétences Adobe Learning Manager dans vos propres applications. Avec les API de compétence, vous pouvez afficher les compétences définies par votre organisation, afficher la progression de chaque élève vers les niveaux de compétence et permettre aux élèves d’enregistrer les compétences qu’ils souhaitent développer afin que votre expérience puisse suggérer un apprentissage pertinent.

Ce guide explique les huit opérations du groupe **compétence** de la référence API, pour l&#39;accès d&#39;élève et d&#39;administrateur. Pour chaque opération, vous trouverez les autorisations, les paramètres, les exemples de demande et de réponse, les informations connexes que vous pouvez demander avec `include`, les exigences de configuration et les étapes de dépannage.

**Avant de commencer :** enregistrez votre application et obtenez un jeton d’accès avec les autorisations requises. Testez les demandes qui ajoutent ou suppriment des centres d’intérêt dans un compte de test avant de les utiliser avec les données de l’élève.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration, d’auteur et d’intégration](#admin-author-and-integration-setup-dependencies)
4. [Authentification, zones géographiques, confidentialité et sécurité en écriture](#authentication-regions-privacy-and-write-safety)
5. [Conventions, identifiants, pagination et limites](#conventions-identifiers-pagination-and-limits)
6. [Champ de ressource et référence de relation](#resource-field-and-relationship-reference)
7. [Point de terminaison 1 : GET/compétences](#endpoint-1)
8. [Point de terminaison 2 : GET /skills/{id}](#endpoint-2)
9. [Point de terminaison 3 : GET /skillInterest/search](#endpoint-3)
10. [Point de terminaison 4 : GET /users/{userId}/skillInterests](#endpoint-4)
11. [Point de terminaison 5 : POST /users/{userId}/skillInterest/{id}](#endpoint-5)
12. [Point de terminaison 6 : DELETE /users/{userId}/skillInterest/{id}](#endpoint-6)
13. [Point de terminaison 7 : GET /users/{userId}/userSkills](#endpoint-7)
14. [Point de terminaison 8 : GET /users/{userId}/userSkills/{id}](#endpoint-8)
15. [Résolution des erreurs](#troubleshoot-errors)
16. [Notes d’utilisation importantes](#important-usage-notes)
17. [Création de workflows communs](#build-common-workflows)
18. [Résoudre les problèmes et préparer le lancement](#resolve-issues-and-prepare-for-launch)
19. [FAQ](#faq)
20. [Ressources supplémentaires](#additional-resources)

Pour connaître les clés JSON exactes et développer étape par étape les informations associées, voir [Utiliser l&#39;inclusion pour récupérer les informations associées](#use-include-to-retrieve-related-information).

## Portée et mappage des ressources

Le groupe **skill** dans la référence API rassemble trois types d&#39;informations. Conservez-les séparément dans votre application, car chacun répond à une question différente.

| Zone | Opérations | Question à laquelle il répond |
| --- | --- | --- |
| Définitions des compétences | `GET /skills`, `GET /skills/{id}` | Quelles compétences et niveaux l’organisation a-t-elle définis, et que nécessite chaque niveau ? |
| Centres d’intérêt pour les compétences | `GET /skillInterest/search`, `GET /users/{userId}/skillInterests`, `POST` et `DELETE /users/{userId}/skillInterest/{id}` | Quelles compétences un élève souhaite-t-il développer ? |
| Compétences des utilisateurs | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | Dans quelle mesure un élève a-t-il progressé vers un niveau de compétence et ce niveau a-t-il été atteint ? |

### Terminologie importante

- **Compétence (`skill`)** : une définition de compétence créée par un administrateur, par exemple « Visualisation des données ». Il possède un nom, une description facultative, un état et un ou plusieurs niveaux. Une définition de compétence n’est pas un enregistrement de la progression d’un élève.
- **Niveau de compétence (`skillLevel`)** : un niveau de compétence, avec un nom, un numéro de niveau, les crédits nécessaires pour l’atteindre (`maxCredits`) et un badge facultatif. Dans l’application d’administration, une compétence peut avoir jusqu’à trois niveaux.
- **Compétence utilisateur (`userSkill`)** : enregistrement d’un élève pour un niveau de compétence. Elle affiche les crédits que l’élève a acquis (`pointsEarned`), la date de création de l’enregistrement et la date à laquelle le niveau a été atteint. Les élèves sont associés à des compétences par le biais de l’apprentissage auquel ils sont inscrits ou lorsqu’un administrateur attribue une compétence.
- **Intérêt pour les compétences (`userSkillInterest`)** : une compétence qu’un élève a dit vouloir développer. Un intérêt n’accorde pas de crédits, n’inscrit l’élève à rien et n’est pas la preuve qu’une compétence a été acquise.
- **Compétence définie par l’administrateur (`ADMIN_DEFINED`)** : compétence définie dans votre compte Adobe Learning Manager, y compris les compétences importées d’un fournisseur de contenu dans la liste des compétences du compte.
- **Compétence alignée sur le secteur (`INDUSTRY_ALIGNED`)** : compétence de la liste de compétences du secteur que Adobe Learning Manager utilise pour les centres d’intérêt et les recommandations en matière de compétences. Il ne fait pas partie des définitions de compétence du compte, il n&#39;apparaît donc jamais dans `GET /skills`. Les compétences alignées sur le secteur d’activité doivent être activées pour le compte avant que vous puissiez les utiliser.
- **Crédits** : crédits de compétence qu’un élève acquiert en suivant un apprentissage mappé à un niveau de compétence. Les crédits de compétences ne sont pas des points de ludification.

## Référence rapide et matrice des rôles

Tous les chemins sont relatifs à l&#39;hôte régional suivi de **/primeapi/v2**. Les chemins et les noms de paramètres sont sensibles à la casse. « Non publié » signifie que la référence API ne répertorie pas de taux pour ce rôle. Cela ne signifie pas que l&#39;opération est illimitée.

| # | Opération | Contexte de l’élève | Contexte d’administration | Taux d’élèves | Restriction principale |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | élève:read | admin:read | 50 tr/min | Renvoie les définitions et non les compétences d’un élève. |
| 2 | `GET /skills/{id}` | élève:read | admin:read | 20 tr/min | La compétence doit exister dans le compte et avoir au moins un niveau |
| 3 | `GET /skillInterest/search` | élève:read | admin:read | 15 tr/min | Type d’intérêt requis ; compétences actives uniquement ; pagination du curseur |
| 4 | `GET /users/{userId}/skillInterests` | élève:read | admin:read | 15 tr/min | Type d’intérêt obligatoire ; les élèves peuvent lire uniquement le leur |
| 5 | `POST /users/{userId}/skillInterest/{id}` | élève:write | admin:write | 15 tr/min | Paramètre de requête uniquement, pas de corps ; les élèves ne peuvent ajouter que le leur |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | élève:write | admin:write | 15 tr/min | Paramètre de requête uniquement, pas de corps ; confirmez le résultat avec une lecture |
| 7 | `GET /users/{userId}/userSkills` | élève:read | admin:read | 20 tr/min | Les élèves peuvent lire uniquement les leurs ; les ID doivent appartenir à l’utilisateur du chemin d’accès |
| 8 | `GET /users/{userId}/userSkills/{id}` | élève:read | admin:read | 15 tr/min | L’ID utilisateur-compétence doit appartenir à l’utilisateur du chemin d’accès |

La référence API publie uniquement les taux des élèves. Aucun taux d&#39;administrateur n&#39;est publié pour ces opérations. Les limites de compte, d’application et de passerelle peuvent toujours s’appliquer.

### Règles d&#39;autorisation non évidentes

- **Les deux rôles sont répertoriés pour chaque opération, mais le rôle d&#39;administrateur n&#39;est pas un sur-ensemble du rôle d&#39;élève.** Chaque rôle est vérifié séparément. Un jeton d’élève ne peut pas appeler une opération en utilisant des autorisations d’administrateur, et un jeton d’administrateur ne déverrouille pas le comportement d’élève uniquement.
- **Les appels des élèves sont en libre-service** pour les centres d’intérêt et les compétences des utilisateurs. Le `userId` dans le chemin d’accès doit être le propre ID utilisateur de l’élève connecté. Utilisez `GET /user` pour le trouver.
- **Les appels administrateur peuvent cibler n&#39;importe quel utilisateur du compte**, mais les ID d&#39;enregistrement que vous passez doivent toujours appartenir à l&#39;utilisateur dans le chemin d&#39;accès.
- **`filter.excludeSkillInterest`sur `GET /skills` utilise toujours les propres intérêts de l&#39;appelant.** Avec un jeton d’administration, il fait référence aux intérêts de l’administrateur, pas à ceux d’un élève sur lequel vous travaillez.
- **Les étendues sont des autorisations OAuth accordées à votre application, et non des rôles de compte.** Une personne qui détient le rôle d’administrateur dans l’application Administration a toujours besoin d’un jeton d’accès avec les portées d’administration pour les appels d’administrateur.

## Dépendances de configuration d’administration, d’auteur et d’intégration

### Configuration des compétences

1. **Administrateur :** dans l&#39;application Administration, sélectionnez **Compétences** dans le volet de gauche. Créez chaque compétence avec **Ajouter > Ajouter des compétences**, donnez-lui un nom et une description, ajoutez jusqu&#39;à trois niveaux, définissez les crédits pour chaque niveau et, éventuellement, choisissez un badge pour chaque niveau. Une compétence sans niveaux n’est pas renvoyée par ces API.
2. **Administrateur :** Utilisez les onglets **Actif** et **Retiré** de la page Compétences pour gérer le cycle de vie des compétences. Une compétence retirée ne peut pas être associée à de nouveaux cours ou assistances à la tâche, ni affectée à des élèves, tant qu&#39;elle n&#39;est pas republiée. Les associations existantes ne sont pas affectées. Seule une compétence retirée sans élèves, cours ou assistances à la tâche associés peut être supprimée.
3. **Auteur :** attribuez des niveaux de compétence et des crédits aux cours et autres objets d&#39;apprentissage. Dans un cours, utilisez **Paramètres > Compétences du cours**. Les élèves acquièrent des crédits de compétence lorsqu’ils terminent un apprentissage mappé à un niveau de compétence.
4. **Administrateur :** vous pouvez éventuellement affecter une compétence directement aux élèves ou aux groupes d&#39;utilisateurs à partir de la page Compétences.
5. **Administrateur :** si les compétences sont importées à partir d&#39;un fournisseur de contenu (**Paramètres > Général > Importation de compétences**), les compétences importées sont ajoutées aux compétences définies par l&#39;administrateur du compte. Ce ne sont pas des compétences alignées sur l&#39;industrie.
6. **Administrateur :** vérifiez si les compétences professionnelles sont activées pour le compte avant que votre application n&#39;offre le type d&#39;intérêt `INDUSTRY_ALIGNED`. En cas de doute, contactez votre représentant de support technique Adobe Learning Manager.
7. **Administrateur d&#39;intégration :** enregistrez l&#39;application avec uniquement les portées dont elle a besoin : élève:read et élève:write pour une expérience orientée vers l&#39;élève, ou administrateur:read et administrateur:write pour un back-end d&#39;administration approuvé.

### Mappage de dépendance de configuration à API

| Propriétaire/paramètre | Impact de l’API | Règle d’intégration |
| --- | --- | --- |
| Administrateur : compétences et niveaux | Compétences, niveaux, crédits et badges qui apparaissent dans `/skills` | Lire les définitions de l’API au lieu de les coder en dur ; les compétences sans niveaux ne sont pas renvoyées |
| Administrateur : état actif/retiré | Les compétences retirées sont renvoyées par `GET /skills`, sauf si vous envoyez `filter.activeSkillsOnly=true` | Filtrez sur les compétences actives lorsque vous proposez des choix aux élèves |
| Administrateur : badge de niveau | `skillLevel.relationships.badge` et `userBadge` gagné par l’élève | Un badge configuré n’est pas une récompense méritée |
| Auteur : compétences et crédits de cours | Crédits gagnés par les élèves vers `userSkill.pointsEarned` | Demander à l’auteur de vérifier les crédits lorsqu’un élève n’atteint pas un niveau |
| Administrateur : affectation de compétences aux élèves | Quels enregistrements `userSkill` un élève possède ? | Une compétence d’utilisateur peut exister avant que des crédits ne soient acquis |
| Administrateur : activation des compétences alignées sur le secteur | Si `INDUSTRY_ALIGNED` demandes ont abouti | Lorsque cette option est désactivée, chaque demande `INDUSTRY_ALIGNED` renvoie une erreur, y compris les lectures |
| Administrateur : importation de compétences à partir d’un fournisseur de contenu | Les compétences importées se comportent comme des compétences définies par l’administrateur | Utiliser `ADMIN_DEFINED` pour ces compétences |
| Administrateur d’intégration : étendues d’application | Quelles opérations de rôle votre jeton peut appeler ? | Demander uniquement les portées dont l’application a besoin |

### Limites de l’interface utilisateur et de l’API

Ces API lisent les définitions de compétences et les enregistrements de compétences des élèves, et gèrent les intérêts en matière de compétences. Ils ne créent, ne modifient, ne retirent ou ne suppriment pas de compétences, ne modifient pas les niveaux ou les crédits, n’attribuent pas de compétences aux élèves ou n’accordent pas de crédits. Utilisez l’application Administrateur et l’application Auteur pour ces tâches.

## Authentification, zones géographiques, confidentialité et sécurité en écriture

Chaque opération de ce guide utilise un jeton de support OAuth. Les opérations de lecture nécessitent un élève:read ou un administrateur:read, et les opérations d&#39;ajout et de suppression d&#39;intérêts nécessitent un élève:write ou un administrateur:write, comme indiqué pour chaque point de terminaison. Le rôle que vous choisissez dans la référence API modifie les opérations et les descriptions affichées ; il ne modifie pas les autorisations d’un jeton existant.

### Test dans la référence API Swagger

Ouvrez la référence de la région qui héberge votre compte Adobe Learning Manager. Utilisez le même hôte régional pour les autorisations et les demandes d’API. Si vous ne savez pas quelle région utiliser, demandez à votre administrateur de confirmer la région de connexion de votre compte.

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

Les opérations, paramètres et modèles de compétence sont identiques dans les trois régions.

1. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur**, comme spécifié pour le point de terminaison. Sélectionnez **Autoriser** et connectez-vous au compte correspondant. La sélection d’un rôle dans la référence API modifie les points de terminaison affichés ; elle n’accorde pas d’autorisations supplémentaires à votre application.
2. Développez **compétence** et ouvrez le point d&#39;entrée que vous souhaitez tester. Entrez le chemin d&#39;accès et les valeurs de requête requis. Aucune des opérations de compétence n’accepte un corps de requête JSON.
3. Sélectionnez **Tester !** pour envoyer la demande. Vérifiez l&#39;**URL de demande**, la valeur **Curl** générée, ainsi que l&#39;état et le corps de la réponse sur la même page. Confirmez que l’URL de demande utilise l’hôte régional de votre compte.
4. Supprimez les jetons d’accès et les données personnelles de l’URL de demande, de la valeur de boucle ou de la réponse avant de les partager.

**Important :** utilisez un compte de test et un élève de test pour les opérations du POST et du DELETE. **Essayer !** envoie une demande réelle et modifie les intérêts de l’élève en matière de compétences.

### En-têtes

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Aucune opération de ce groupe n&#39;envoie de corps de requête. Vous n&#39;avez donc pas besoin d&#39;en-tête `Content-Type`.

### Confidentialité et privilèges minimaux

- Utilisez des jetons d’élève pour les élèves connectés et conservez l’accès de chaque élève individuellement. N’utilisez pas un jeton d’élève partagé pour traiter les données d’autres personnes.
- Conservez les jetons d’administration sur un serveur principal approuvé. N’exposez pas un point de terminaison qui accepte un ID utilisateur et le transfère avec un jeton d’administrateur.
- Les compétences, les progrès et les intérêts d’un élève sont des informations personnelles. Affichez-les uniquement à l’élève et aux personnes autorisées par votre organisation, et limitez les journaux au minimum.
- Les réponses d&#39;erreur peuvent inclure l&#39;URL de la demande dans `source.debugInfo`. Supprimez les ID utilisateur et les jetons avant de partager les diagnostics.

### Traitement sûr des modifications

L’ajout ou la suppression d’un intérêt pour les compétences modifie le profil de l’élève et peut modifier ses recommandations.

- Aucune des deux demandes ne possède de clé de prévention des doublons. L’ajout d’un même intérêt deux fois renvoie une erreur (« Cet intérêt pour les compétences est déjà ajouté pour l’utilisateur »), et la suppression d’un intérêt qui n’est pas présent renvoie également une erreur.
- Après une expiration de délai ou un résultat incertain, lisez les centres d’intérêt de l’élève avec `GET /users/{userId}/skillInterests` avant de renvoyer la modification.
- Un DELETE qui réussit renvoie HTTP 200 avec un corps vide, mais cette réponse ne prouve pas à elle seule que l&#39;intérêt a été supprimé. Confirmez toujours le résultat par une lecture.
- Une réponse HTTP 400 décrit un problème lié à la requête ou aux données. Corrigez-le avant de renvoyer la demande.

## Conventions, identifiants, pagination et limites

### Identifiants et enveloppes de ressources

Utilisez des ID de chaîne exactement comme l’API les renvoie. Les ressources de compétence utilisent ces formulaires d’ID :

| Ressource | Formulaire d’identification | Exemple |
| --- | --- | --- |
| `skill` (défini par l&#39;administrateur) | Chaîne numérique | `"41002"` |
| `skill` (aligné sur le secteur, dans une relation) | `external:` suivi d&#39;un nombre | `"external:903417"` |
| `skillLevel` | ID de compétence et niveau, avec un tiret de soulignement | `"41002_1"` |
| `userSkill` | ID utilisateur, ID de compétence et niveau, rejoints par des tirets de soulignement | `"10234567_41002_1"` |
| `userSkillInterest` | ID de la compétence, sans préfixe | `"41002"` ou `"903417"` |
| `skillInterestSearchResult` | ID de la compétence tel que renvoyé par la recherche | `"41002"` |
| `learningObject` (dans une relation utilisateur-compétence) | Saisir le préfixe et le numéro | `"course:5503321"`, `"learningProgram:88012"` |

Copiez les identifiants des réponses au lieu de les créer. En particulier, le chemin `{id}` pour ajouter ou supprimer un intérêt est le numéro de compétence nue. N&#39;ajoutez pas le préfixe `external:`. L&#39;API l&#39;ajoute pour les compétences alignées sur le secteur.

Une réponse typique à ressource unique se présente comme suit :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

Les réponses de liste retournent `data` sous forme de tableau. Les attributs sans valeur sont exclus de la réponse au lieu d&#39;être renvoyés en tant que `null`. Par conséquent, traitez chaque attribut comme facultatif.

### Corps de la demande

Aucune des huit opérations n’accepte de corps de requête JSON.

| Opération | Format de la demande | Règle importante |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | Valeurs de chemin et un paramètre de requête ; **aucun corps** | `filter.skillInterestTypes` est requis |
| `DELETE /users/{userId}/skillInterest/{id}` | Valeurs de chemin et un paramètre de requête ; **aucun corps** | `filter.skillInterestTypes` est requis |
| Toutes les opérations de GET | Valeurs de chemin et paramètres de requête ; **aucun corps** | Ne pas déplacer les paramètres de requête dans un corps |

### Pagination

| Liste | Suite | Tri par défaut | Notes |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]` et `page[limit]` | `name` | `ids` renvoie les compétences demandées sans pagination |
| `GET /skillInterest/search` | `page[cursor]` et `page[limit]` | Défini par le service de recherche (aucun paramètre `sort`) | Renvoyer le curseur de `links.next` |
| `GET /users/{userId}/skillInterests` | `page[offset]` et `page[limit]` | `dateCreated` | Type d’intérêt obligatoire |
| `GET /users/{userId}/userSkills` | `page[offset]` et `page[limit]` | `dateAchieved` | `ids` renvoie les enregistrements demandés sans pagination |

Le schéma de pagination est le même pour les jetons d’élève et d’administrateur sur chaque liste de ce groupe.

- **Listes de décalage :** suivez `links.next` lorsqu&#39;il est présent. Un lien `next` est renvoyé chaque fois qu&#39;une page est pleine. Ainsi, lorsque le total est un multiple exact du format de la page, le dernier lien `next` renvoie une page vide. Traiter un tableau `data` vide comme la fin. Lorsque `ids` est envoyé, aucun lien `next` n&#39;est renvoyé.
- **Liste des curseurs (recherche) :** suivez `links.next` ou renvoyez sa valeur `page[cursor]` sans la modifier. Le curseur est opaque ; ne le créez ni ne le modifiez.
- Conservez les mêmes filtres, triez, incluez des chemins d’accès et le même format de page pendant que vous lisez les pages restantes et recommencez à partir de la première page si vous modifiez l’un d’entre eux.
- **Un curseur ou un décalage n&#39;est pas une position de synchronisation enregistrée.** Commencez une nouvelle séquence pour chaque exécution planifiée, supprimez les doublons par type de ressource et par ID, et ne supposez pas qu&#39;une liste changeante renvoie chaque enregistrement exactement une fois. Arrêter si le même curseur ou lien `next` est renvoyé deux fois.

### Limites de pages, limites de lots et unités de taux

- La référence API indique une valeur par défaut et un maximum de 10 pour `page[limit]`. Utilisez `page[limit]=10` comme format de page standard.
- Les listes de décalages de ce groupe acceptent également jusqu&#39;à 100 enregistrements par page lorsque `include` n&#39;est pas utilisé. Toute demande avec `include` est limitée à 10. Une valeur plus élevée renvoie `PAGE_LIMIT_OVER_MAX` (« Limite de pages dépassée »). Pour l’opération de recherche, limitez-la à 10, car les pages plus grandes n’ont pas été confirmées.
- `page[offset]` et `page[limit]` ne doivent pas être négatifs. Aucun plafond de décalage fixe n&#39;est publié pour ces listes, mais les numérisations restent limitées.
- `ids` accepte au maximum 10 valeurs séparées par des virgules sur `GET /skills` et `GET /users/{userId}/userSkills`. Une valeur répétée compte à nouveau. Les lots plus volumineux renvoient « Le nombre maximal d’identifiants pouvant être transmis à la fois est de 10 ». Un format de page plus grand n’augmente pas cette limite.
- Chaque chemin `include` peut comporter au maximum sept segments séparés par des points.
- `restrictPageLimitIncludes` sur `GET /users/{userId}/userSkills` n&#39;a aucun effet. Laissez-le désactivé.
- Les valeurs autorisées respectent la casse. `ADMIN_DEFINED` fonctionne ; `admin_defined` est rejeté.

Chaque section de point de terminaison répertorie son taux d’élèves. **tr/min** désigne les demandes par minute. L’absence de tarif administrateur publié ne signifie pas une utilisation illimitée. Respecter `Retry-After` lorsqu&#39;il est retourné, réduire la simultanéité et utiliser l&#39;arrière-plan limité pour la limitation.

### Inclure les informations associées

Utiliser des noms de relation dans `include`. Une compétence a `levels` ; un niveau de compétence a `skill` et `badge` ; une compétence utilisateur a `skill`, `skillLevel`, `learningObject`, `learnerBadge` et `user` ; un intérêt pour une compétence a `skill`, `user` et `userSkills`.

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

Chaque ligne affiche uniquement le changement d’URL. Chaque demande a toujours besoin de l’en-tête d’autorisation et du contexte d’élève ou d’administrateur approprié.

### Utilisation de l’option Inclure pour récupérer les informations associées

**Remarque :** les exemples utilisent des exemples d&#39;ID et des réponses raccourcies. Remplacez les ID par les valeurs de votre compte. Les champs et les informations associées que vous recevez dépendent des autorisations de l’appelant et des paramètres du compte.

#### Clés JSON à lire avant d’ajouter une inclusion

| Question | Réponse avec une seule ressource | Réponse de la liste |
| --- | --- | --- |
| Où se trouve la ressource principale ? | **données** | Chaque entrée dans **data[]** ; data[0] n&#39;est qu&#39;un exemple, et non le résultat complet |
| De quel type de ressource s&#39;agit-il? | **data.type** | **data[index].type** |
| Où se trouve son ID ? | **data.id** | **data[index].id** |
| Où se trouvent les valeurs de champ ordinaires ? | **data.attributes** | **data[index].attributes** |
| Quel est le lien entre une relation et un autre? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Où se trouvent toutes les ressources connexes? | **inclus[]** de niveau supérieur | Le même **inclus[]** de niveau supérieur, partagé par tous les enregistrements principaux |
| Où est la page suivante ? | Non applicable | **links.next**, le cas échéant |

L&#39;objet `data` d&#39;une relation peut être un objet `{type, id}`, un tableau de tels objets ou manquant. Un objet de liaison n&#39;est pas la ressource associée complète. Pour lire les champs de la ressource associée, recherchez l&#39;entrée dans `included` dont le **type et l&#39;id correspondent** à la liaison, puis lisez son `attributes`. Ne vous fiez pas à la position des entrées dans `included`.

#### Commencez par un appel propre, puis développez délibérément

1. Appelez le point de terminaison **sans include** et confirmez le rôle, le `data.type` principal, les attributs dont vous avez besoin et la liaison de relation renvoyée.
2. Vérifiez la table des paramètres du point de terminaison pour confirmer qu&#39;il accepte `include` pour votre rôle.
3. Ajoutez **un** nom de relation, par exemple `include=levels` sur une compétence. Conservez les filtres, le tri et le format de page existants. Utilisez `?include=` lorsque l&#39;URL n&#39;a pas de chaîne de requête et `&include=` lorsqu&#39;elle en a déjà une.
4. Lisez `relationships.<name>.data` sur la ressource principale, associez chaque liaison à `included` par **(type, id)** et lisez la ressource correspondante `attributes`.
5. Pour aller plus loin, examinez les relations propres à la ressource correspondante et étendez le chemin avec un point et le **nom de la relation suivante**, par exemple `levels.badge`. Utilisez uniquement des noms de relation, jamais des types, des ID ou des noms d’attributs.
6. Répétez cette opération uniquement pour les informations dont vous avez besoin. Chaque tracé peut comporter au maximum sept segments.

La réponse reste **plate** : un chemin plus profond ajoute d&#39;autres entrées au même tableau `included` de niveau supérieur. Un niveau de compétence n’est pas imbriqué dans sa compétence.

#### Grammaire du chemin d’accès : noms des relations uniquement

| Inclure la valeur | Signification |
| --- | --- |
| **niveaux** | À partir d’une compétence, renvoyer ses niveaux de compétence |
| **levels,levels.badge** | Renvoyer les niveaux et le badge configuré pour chaque niveau |
| **skill, skillLevel** | Deux relations frères d’une compétence utilisateur |
| **skillLevel.badge** | À partir d’une compétence d’utilisateur, suivez le niveau, puis le badge configuré pour le niveau |
| **learnerBadge.badge** | À partir d’une compétence d’utilisateur, suivez le badge acquis de l’élève, puis sa définition de badge |
| **userSkills.skillLevel** | D’un intérêt pour les compétences, suivez les compétences d’utilisateur de l’élève, puis chaque niveau |
| **data.relationship.levels** | Erreur : les clés de réponse ne comprennent pas de segments |
| **levels.attributes.maxCredits** | Erreur : `maxCredits` est un attribut à lire une fois le niveau résolu |
| **skillLevels** | Erreur : la relation sur une compétence est nommée `levels` |

Une virgule signifie « inclure également ce chemin distinct ». Un point signifie « continuer dans cette relation ».

#### Incluez la prise en charge des 8 opérations de compétence

| # | Opération | Inclure les éléments acceptés pour | Premières et plus profondes expansions | Liaison JSON à inspecter |
| --- | --- | --- | --- | --- |
| 1 | GET/compétences | Élève et administrateur | `levels` ; puis `levels.badge` | data[].relations.levels.data[] |
| 2 | GET /skills/{id} | Élève et administrateur | `levels` ; puis `levels.badge` | data.relations.levels.data[] |
| 3 | GET /skillInterest/search | Non accepté pour aucun des rôles | Pas d’inclusion ; chaque résultat comporte uniquement `id`, `type` et `name` | data[].attributes.name |
| 4 | GET /users/{userId}/skillInterests | Élève (auto-apprentissage) et administrateur | `skill`, `userSkills` ; puis `userSkills.skillLevel`, `skill.levels` | data[].relations.skill.data et userSkills.data[] |
| 5 | POST /users/{userId}/skillInterest/{id} | Non accepté | Pas d’inclusion ; la réponse de réussite est vide | Lire le résultat avec l&#39;opération 4 |
| 6 | DELETE /users/{userId}/skillInterest/{id} | Non accepté | Pas d’inclusion ; la réponse de réussite est vide | Lire le résultat avec l&#39;opération 4 |
| 7 | GET /users/{userId}/userSkills | Élève (auto-apprentissage) et administrateur | `skill`, `skillLevel`, `learningObject`, `learnerBadge` ; puis `skillLevel.badge`, `learnerBadge.badge` | data[].relations.skillLevel.data |
| 8 | GET /users/{userId}/userSkills/{id} | Élève (auto-apprentissage) et administrateur | Identique à l&#39;opération 7 | data.relations.skillLevel.data |

Lors de l&#39;opération de recherche, une valeur `include` est ignorée au lieu d&#39;être rejetée. Ne vous y fiez pas.

#### Exemple de compétence A : une lecture de compétence propre

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La réponse correspond à la compétence affichée dans [Identifiants et enveloppes de ressources](#identifiers-and-resource-envelopes). Lisez **data.type = skill** et **data.attributes.name**. Les niveaux sont répertoriés uniquement en tant que liaison dans **data.relationship.levels.data[]**. Vous ne pouvez donc pas encore lire leurs crédits.

#### Exemple de compétence B : résolution des niveaux

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

Pour chaque entrée dans **data.relationship.levels.data[]**, recherchez l&#39;entrée `included` avec **type = skillLevel** et le même **id**, puis lisez `attributes.name` et `attributes.maxCredits`. Le niveau 2 n&#39;a pas de relation `badge`, car aucun badge n&#39;est configuré pour celui-ci.

#### Exemple de compétence C : ajouter les badges configurés

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La réponse ajoute une entrée avec **type = badge** et **id = 7701** à `included`, avec des attributs tels que `name`, `imageUrl` et `state`. Suivez les **niveaux de → de compétence → badge**, en les faisant correspondre (type, id) à chaque étape. Ce badge est le badge configuré du niveau. Cela ne signifie pas qu’un élève l’a mérité ; le badge gagné d’un élève correspond à la relation `learnerBadge` sur une compétence d’utilisateur.

#### Exemple de compétence de l’utilisateur : résolution du niveau et de l’apprentissage

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. Pour chaque entrée **data[]** (type `userSkill`), lisez `attributes.pointsEarned` et `attributes.dateAchieved`.
2. Suivez **relations.skillLevel.data** sur `skillLevel` dans `included` et lisez `maxCredits` pour comparer la progression.
3. À partir de ce niveau, suivez **relations.skill.data** jusqu&#39;au `skill` et lisez `name`.
4. **relations.learningObject.data** est un tableau de liens `learningObject`. Différents types d&#39;apprentissage partagent ce type. Le préfixe d&#39;ID (`course:` ou `learningProgram:`) et le `attributes.loType` de la ressource incluse vous indiquent donc de quel type il s&#39;agit.

#### Exemple compétence-intérêt : deux formes de la même relation de compétence

La relation `skill` sur un intérêt pointe vers une ressource `skill` dans les deux types d&#39;intérêt, mais la ressource a un aspect différent :

| Type d’intérêt | `relationships.skill.data.id` | Ce que `include=skill` retourne |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | Compétence du compte, avec `name`, `description`, `state` et `levels` |
| `INDUSTRY_ALIGNED` | `"external:903417"` | Compétence avec `name` uniquement ; elle n&#39;a aucun niveau et n&#39;est pas une compétence de compte |

Faites correspondre la liaison par (type, id) et vérifiez les attributs présents au lieu d’adopter la forme définie par l’administrateur. `userSkills` est retourné uniquement pour les intérêts définis par l’administrateur.

#### Données manquantes et non prises en charge :

- Une réponse propre sans clé `included` est normale.
- Un nom de relation inconnu renvoie `MODEL_PATH_DOESNT_EXIST` (« Le chemin d&#39;accès au modèle n&#39;existe pas »). Un chemin d&#39;accès avec plus de sept segments renvoie `TOO_LONG_MODEL_PATH` (« Chemin d&#39;accès du modèle trop long »).
- Toute demande avec `include` est limitée à 10 enregistrements par page.
- Si une ressource associée ne peut pas être chargée, la réponse peut toujours réussir. Il peut omettre cette liaison ou la conserver sans entrée `included` et ajouter une entrée `meta.errors` (`FEW_RESOURCE_LOAD_FAILED`, « Échec du chargement de certaines ressources »). Comparez chaque liaison avec `included` avant de vous y fier.
- Un chemin d’inclusion valide n’accorde pas d’autorisations supplémentaires. Par exemple, `include=user` suit toujours le rôle et les règles de confidentialité de l&#39;appelant.

## Champ de ressource et référence de relation

Les modèles de ressources sont les mêmes pour les jetons d’élève et d’administrateur. Un champ répertorié dans le modèle peut toujours être absent d’une réponse particulière. Par conséquent, traitez chaque attribut comme facultatif. Aucun de ces champs ne peut être modifié via les API Skill.

### Compétence (`skill`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `name` | chaîne | Les deux | Nom de la compétence |
| `description` | chaîne | Les deux | Description de la compétence ; absente lorsque la compétence n’a pas de description |
| `state` | chaîne | Les deux | État actuel de la compétence, y compris Actif, Retiré ou Supprimé pour les définitions conservées. Vérifier l’état renvoyé avant d’offrir une compétence pour la sélection |

| Relation | Cible/description |
| --- | --- |
| `levels` | skillLevel[] : niveaux définis pour la compétence |

### Niveau de compétence (`skillLevel`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `level` | chaîne | Les deux | Numéro de niveau sous forme de chaîne, par exemple `"1"` |
| `name` | chaîne | Les deux | Nom du niveau de compétence |
| `maxCredits` | Nombre | Les deux | Crédits requis pour atteindre le niveau. Peut être une valeur décimale |
| `type` | chaîne | Les deux | Répertorié dans la référence de l’API, mais non renvoyé actuellement |

| Relation | Cible/description |
| --- | --- |
| `skill` | compétence : la compétence à laquelle appartient ce niveau |
| `badge` | badge : badge configuré pour ce niveau, lorsqu’il y en a un |

### Compétence utilisateur (`userSkill`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `pointsEarned` | Nombre | Les deux | Crédits de compétences que l’utilisateur a acquis pour ce niveau. Pas les points de ludification |
| `dateCreated` | chaîne | Les deux | Lors de la création de l’enregistrement des compétences de l’utilisateur, au format ISO 8601. La référence API la décrit comme une « date de création de l’intérêt pour les compétences », mais elle appartient à la compétence de l’utilisateur |
| `dateAchieved` | chaîne | Les deux | Lorsque l&#39;utilisateur a atteint le niveau, au format ISO 8601. Absent lorsque le niveau n’a pas été atteint |

| Relation | Cible/description |
| --- | --- |
| `skill` | compétence : la compétence |
| `skillLevel` | skillLevel : niveau suivi par cet enregistrement |
| `user` | utilisateur : utilisateur auquel l&#39;enregistrement appartient |
| `learningObject` | learningObject[] : cours et programmes d&#39;apprentissage mappés à ce niveau de compétence auquel l&#39;utilisateur est inscrit |
| `learnerBadge` | userBadge : badge obtenu par l’utilisateur pour ce niveau, lorsqu’il en existe un |

### Intérêt pour les compétences (`userSkillInterest`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `dateCreated` | chaîne | Les deux | Lorsque l&#39;intérêt a été ajouté, au format ISO 8601 |
| `externalSkillName` | chaîne | Les deux | Nom de la compétence alignée sur le secteur. Renvoyé uniquement pour les intérêts `INDUSTRY_ALIGNED` et pas toujours pour les jetons d’administration ; utilisez `include=skill` comme solution de secours |
| `source` | chaîne | Les deux | Comment l’intérêt a été ajouté. Affichez-le comme renvoyé ; les valeurs autorisées ne sont pas publiées |

| Relation | Cible/description |
| --- | --- |
| `skill` | compétence : la compétence qui vous intéresse (préfixe `external:` pour les compétences alignées sur le secteur d&#39;activité) |
| `user` | utilisateur : l’élève qui est intéressé |
| `userSkills` | userSkill[] : compétences d&#39;utilisateur de l&#39;élève pour cette compétence. Intérêts définis par l’administrateur uniquement ; peut être vide |

### Résultat de la recherche d&#39;intérêt pour les compétences (`skillInterestSearchResult`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `name` | chaîne | Les deux | Nom de la compétence correspondante |

Cette ressource n&#39;a pas de relations. Utilisez sa valeur de chemin `id` comme valeur de chemin `{id}` lorsque vous ajoutez l&#39;intérêt.

### Notes d’interprétation

- **Une définition de compétence n&#39;est pas un enregistrement d&#39;élève.** `GET /skills` répertorie les compétences dans le compte pour chaque appelant, y compris les élèves. Cela n’affiche pas les compétences d’un élève. Utilisez `userSkills` pour cela.
- **Progrès par rapport à la réussite**. Comparez `userSkill.pointsEarned` avec le niveau `maxCredits` pour afficher la progression. Un `dateAchieved` présent signifie que le niveau a été atteint.
- **Un intérêt n&#39;est pas une réussite.** Un intérêt défini par l&#39;administrateur peut avoir une relation `userSkills` vide et un intérêt aligné sur le secteur n&#39;en a jamais.
- **Un badge configuré n&#39;est pas un badge gagné.** `skillLevel.badge` est la définition du badge du niveau. `userSkill.learnerBadge` est la récompense gagnée par l’élève.
- **Les définitions retirées et supprimées peuvent rester visibles.** `GET /skills` n&#39;exclut pas ces états par défaut. Utilisez `filter.activeSkillsOnly=true` pour la sélection ; une définition lisible n&#39;est pas nécessairement éligible pour un nouvel intérêt.

## Point de terminaison 1

**GET/compétences**

Répertoriez les définitions de compétence dans le compte, avec leurs niveaux sur demande. Utilisez-le pour créer des catalogues de compétences, des filtres et des sélecteurs d’intérêts.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 50 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner, telles que `levels` et `levels.badge` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à renvoyer |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Enregistrements par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 est accepté sans `include` |
| `sort` | requête/chaîne | Facultatif ; `name` | Les deux | Autorisé : `name`, `-name` |
| `ids` | requête/tableau | Facultatif | Les deux | Jusqu’à 10 ID de compétence. La pagination n&#39;est pas appliquée lorsque `ids` est envoyé |
| `filter.excludeSkillInterest` | query/boolean | Facultatif | Les deux | `true` laisse de côté les compétences que l&#39;**appelant** a marquées comme étant des intérêts |
| `filter.activeSkillsOnly` | query/boolean | Facultatif ; `false` | Les deux | `true` renvoie uniquement les compétences actives, à l&#39;exclusion des compétences retirées et supprimées |

### Comportement et dépendances

- Les deux rôles reçoivent les mêmes définitions de compétences de compte. Un jeton d’élève n’est pas limité aux compétences de l’élève.
- **Les compétences retirées et supprimées peuvent être incluses par défaut.** Envoyez `filter.activeSkillsOnly=true` lorsque vous proposez des compétences pour la sélection. Le filtre s&#39;applique également lorsque vous envoyez `ids`. Utilisez le `state` renvoyé, et non le nom, pour déterminer si une compétence est active.
- **Seules les compétences d’au moins un niveau sont renvoyées.**
- **Les compétences alignées sur le secteur ne sont pas renvoyées.** Utilisez `GET /skillInterest/search` avec `INDUSTRY_ALIGNED` pour les trouver.
- **`filter.excludeSkillInterest=true`utilise les propres intérêts de l&#39;appelant.** Avec un jeton d’élève, il donne « compétences que je n’ai pas encore choisies », ce qui est utile pour un sélecteur d’intérêt. Avec un jeton d’administration, il utilise les intérêts de l’administrateur. Par conséquent, pour créer un sélecteur pour un autre élève, lisez les intérêts de cet élève et filtrez la liste dans votre application. Ce filtre n&#39;est pas appliqué lorsque vous envoyez `ids`.
- **`ids`:** ID inconnus, ID non numériques, ID d&#39;un autre compte et compétences sans niveau sont exclus du résultat sans erreur. La réponse peut être un tableau vide. Les résultats sont triés par nom.
- La référence API mentionne le tri par score de recommandation pour certains objets d’apprentissage. Cela ne s’applique pas aux compétences ; seuls `name` et `-name` sont disponibles.

**Réussite :** HTTP 200 avec un tableau `skill`, `links.self` et `links.next` lorsque la page est pleine. **Échecs typiques :** un format de page supérieur à la limite, plus de 10 ID, une valeur de tri non prise en charge, un chemin d&#39;inclusion non valide ou un jeton sans l&#39;étendue requise.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état et le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors).
2. Si une compétence attendue est manquante, demandez à l&#39;**administrateur** de vérifier la compétence sur la page **Compétences** : confirmez qu&#39;elle existe dans ce compte, qu&#39;elle a au moins un niveau et qu&#39;elle se trouve dans l&#39;onglet **Retiré**.
3. Aucun changement d’auteur n’est nécessaire pour répertorier les définitions de compétence.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Exemple de réponse (raccourci)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## Point de terminaison 2

**GET /skills/{id}**

Lire une définition de compétence. Ajoutez `include=levels` pour lire les noms de niveau, les crédits et les badges configurés.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 20 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID de compétence, par exemple `41002` |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner, telles que `levels` et `levels.badge` |

### Comportement et dépendances

- Cette opération n&#39;a pas de filtre actif uniquement et peut renvoyer des définitions retirées conservées ou supprimées. Vérifiez `state` avant de proposer une compétence renvoyée pour la sélection.
- Un ID inconnu, un ID d&#39;un autre compte, un ID non numérique ou une compétence sans niveaux renvoie HTTP 400 avec `code` `OBJECT_DOESNT_EXIST` (« Object does pas exist »). Il ne renvoie pas 404 ni un `data` vide.
- Utilisez l’ID numérique nu. Les compétences alignées sur le secteur (`external:` ID) ne sont pas des compétences de compte et ne peuvent pas être lues avec cette opération.

**Réussite :** HTTP 200 avec une ressource `skill` et `included` sur demande.

### Résolution d’une erreur de requête

1. Pour `OBJECT_DOESNT_EXIST`, copiez l&#39;ID d&#39;une réponse `GET /skills` pour le même compte régional et réessayez.
2. Demandez à l&#39;**administrateur** de confirmer sur la page **Compétences** que la compétence existe, qu&#39;elle comporte au moins un niveau et qu&#39;elle n&#39;a pas été supprimée.
3. Pour d&#39;autres erreurs, suivez [Dépannage des erreurs](#troubleshoot-errors).

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Voir [Exemple de compétence B](#skill-example-b-resolve-the-levels) pour obtenir un exemple de réponse.

## Point de terminaison 3

**GET /skillInterest/search**

Recherchez des compétences actives par nom, afin qu’un élève puisse choisir les compétences à ajouter en tant qu’intérêts.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | requête/chaîne | Obligatoire | Les deux | Autorisé : `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `nameStartsWith` | requête/chaîne | Facultatif | Les deux | Texte à rechercher dans les noms de compétence |
| `page[cursor]` | requête/chaîne | Facultatif | Les deux | Curseur de la page précédente `links.next` |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Enregistrements par page. Utiliser 10 ou moins |

### Comportement et dépendances

- Seules les compétences **actives** sont retournées, pour les deux types d&#39;intérêt. Les compétences retirées n’apparaissent pas.
- `ADMIN_DEFINED` recherche les compétences du compte. `INDUSTRY_ALIGNED` recherche dans la liste des compétences du secteur et nécessite l&#39;activation des compétences du secteur pour le compte. Dans le cas contraire, la demande renvoie HTTP 400 avec « Les compétences du secteur ne sont pas activées pour ce compte. Veuillez contacter votre administrateur. » (orthographié comme renvoyé).
- La référence API décrit la correspondance comme des noms qui contiennent le texte, tandis que le paramètre est nommé `nameStartsWith`. La correspondance est effectuée par le service de recherche. Testez donc avec vos propres noms de compétence et envoyez toujours au moins quelques caractères au lieu de vous fier aux résultats d’une recherche vide.
- Les résultats ont `id`, `type` (`skillInterestSearchResult`) et `name` uniquement. Il n&#39;existe aucun paramètre `include`.
- Continuer avec `links.next`. Un lien `next` est renvoyé uniquement lorsque le service de recherche signale une autre page. Le curseur est opaque.
- Pour `ADMIN_DEFINED` résultats, `id` est l&#39;ID de compétence du compte. Pour les résultats `INDUSTRY_ALIGNED`, transmettez le `id` renvoyé à l&#39;opération d&#39;ajout exactement tel que renvoyé et confirmez le format dans votre compte de test avant de l&#39;utiliser.

**Réussite :** HTTP 200 avec un tableau `skillInterestSearchResult`, qui peut être vide. **Échecs typiques :** type d&#39;intérêt manquant ou mal orthographié, compétences alignées sur le secteur non activées ou jeton sans la portée requise.

### Résolution d’une erreur de requête

1. Pour « Paramètre manquant » ou `FIELD_TYPE_INCORRECT`, envoyez `filter.skillInterestTypes=ADMIN_DEFINED` ou `INDUSTRY_ALIGNED` en majuscules.
2. Pour le message correspondant au secteur d&#39;activité, demandez à l&#39;**administrateur** de confirmer que les compétences correspondant au secteur d&#39;activité sont activées pour le compte. Utilisez `ADMIN_DEFINED` jusqu&#39;à ce qu&#39;ils le soient.
3. Si une compétence attendue définie par l&#39;administrateur est introuvable, demandez à l&#39;**administrateur** de vérifier qu&#39;elle est active sur la page **Compétences**.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Exemple de réponse**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## Point de terminaison 4

**GET /users/{userId}/skillInterests**

Dressez la liste des compétences qu’un utilisateur a choisies comme centres d’intérêt, pour un type d’intérêt à la fois.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Les deux | Utilisateur dont vous souhaitez connaître les centres d’intérêt. Les élèves doivent utiliser leur propre ID |
| `filter.skillInterestTypes` | requête/chaîne | Obligatoire | Les deux | Autorisé : `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées, telles que `skill`, `userSkills` et `userSkills.skillLevel` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à renvoyer |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Enregistrements par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 est accepté sans `include` |
| `sort` | requête/chaîne | Facultatif ; `dateCreated` | Les deux | Autorisé : `dateCreated` (plus ancien en premier), `-dateCreated` (plus récent en premier) |

### Comportement et dépendances

- **Un type par demande.** Les intérêts définis par l’administrateur et ceux du secteur ne sont jamais mélangés. Pour afficher les deux, envoyez deux demandes.
- Le type `INDUSTRY_ALIGNED` nécessite des compétences alignées sur le secteur d&#39;activité pour être activé pour le compte. Cette vérification se produit avant toute autre vérification, de sorte que la demande échoue même pour un élève qui lit ses propres intérêts.
- **Les jetons d’élève sont en libre-service uniquement.** L&#39;ID d&#39;un autre utilisateur renvoie `USER_MISMATCH` (« Incompatibilité d&#39;utilisateur »).
- **Jetons d&#39;administrateur :** un ID utilisateur inconnu ou inactif n&#39;est pas signalé comme une erreur ; la réponse est un tableau vide. Confirmez l’utilisateur à l’aide des API utilisateur lorsqu’un résultat vide est inattendu.
- L&#39;enregistrement `id` est l&#39;ID de compétence. `relationships.skill.data.id` est l’ID de compétence de compte pour les intérêts définis par l’administrateur et `external:<number>` pour les intérêts alignés sur le secteur.
- Les intérêts pour les compétences retraitées sont toujours rétablis. Vérifiez les compétences `state` avec `include=skill` si vous devez les masquer.
- `userSkills` lie les compétences utilisateur de l’élève pour la même compétence. Elle est renvoyée uniquement pour les intérêts définis par l’administrateur et peut être vide lorsque l’élève n’a pas encore progressé.
- `externalSkillName` est renvoyé pour les intérêts alignés sur le secteur dans les réponses des élèves, mais peut être manquant dans les réponses de l&#39;administrateur. Utilisez `include=skill` et lisez la compétence incluse `name` comme méthode de secours.
- La référence API mentionne le tri par score de recommandation pour certains objets d’apprentissage. Cela ne s&#39;applique pas ici.

**Réussite :** HTTP 200 avec un tableau `userSkillInterest`, qui peut être vide. **Échecs typiques :** type d&#39;intérêt manquant, compétences alignées sur le secteur d&#39;activité non activées, ID d&#39;un autre utilisateur avec un jeton d&#39;élève, taille de page ou erreurs d&#39;inclusion.

### Résolution d’une erreur de requête

1. Pour « Paramètre manquant » ou `FIELD_TYPE_INCORRECT`, ajoutez `filter.skillInterestTypes=ADMIN_DEFINED` ou `INDUSTRY_ALIGNED`.
2. Pour `USER_MISMATCH`, appelez `GET /user` avec le même jeton d’élève et utilisez cet ID.
3. Pour le message correspondant au secteur d&#39;activité, demandez à l&#39;**administrateur** de confirmer que les compétences correspondant au secteur d&#39;activité sont activées pour le compte.
4. Pour obtenir un résultat d&#39;administrateur vide de manière inattendue, demandez à l&#39;**administrateur** de confirmer l&#39;utilisateur dans **Utilisateurs** et que l&#39;élève a ajouté des intérêts de ce type.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Exemple de réponse (défini par l’administrateur, raccourci)**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**Exemple de réponse (conforme au secteur, raccourci)**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## Point de terminaison 5

**POST /users/{userId}/skillInterest/{id}**

Ajoutez une compétence aux centres d’intérêt d’un utilisateur. Les élèves peuvent ajouter des intérêts pour eux-mêmes ; les administrateurs peuvent les ajouter pour un utilisateur du compte.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 15 tr/min |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Les deux | Utilisateur pour lequel ajouter l’intérêt. Les élèves doivent utiliser leur propre ID |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID de compétence numérique vide, sans préfixe `external:` |
| `filter.skillInterestTypes` | requête/chaîne | Obligatoire | Les deux | Autorisé : `ADMIN_DEFINED`, `INDUSTRY_ALIGNED`. Doit correspondre au type de compétence dans `id` |

**Corps de la demande : aucun.** Ce POST utilise des valeurs de chemin et un paramètre de requête. Ne pas envoyer de corps JSON.

### Ordre de validation

Les vérifications ci-dessous s’exécutent dans cet ordre. Le premier échec détermine l’erreur.

1. **Paramètre de requête requis :** un `filter.skillInterestTypes` manquant renvoie « Paramètre manquant ».
2. **Autorisations et valeurs autorisées :** un jeton sans la portée requise renvoie `UNAUTHORIZED_ACCESS` (HTTP 401). Un type d&#39;intérêt qui ne fait pas partie des valeurs autorisées renvoie `FIELD_TYPE_INCORRECT`.
3. **Compétences alignées sur le secteur d&#39;activité activées :** pour `INDUSTRY_ALIGNED` uniquement. Erreur : « Les compétences alignées sur le secteur ne sont pas activées pour ce compte. Veuillez contacter votre administrateur. »
4. **Auto-vérification de l’élève :** un jeton d’élève avec l’ID d’un autre utilisateur renvoie `USER_MISMATCH`.
5. **Déjà ajouté :** « Cet intérêt pour les compétences est déjà ajouté pour l’utilisateur ».
6. **La compétence existe :** « ID de compétence non valide » lorsque l’ID n’est pas une compétence dans le compte (défini par l’administrateur) ou dans la liste de compétences du secteur (alignée sur le secteur).
7. **Traitement :** si l’intérêt ne peut pas être enregistré, la réponse est « L’utilisateur n’est pas autorisé à ajouter des intérêts de compétence », « Une erreur interne s’est produite lors de l’enregistrement des intérêts de compétence pour l’utilisateur donné », « Cet intérêt de compétence n’est pas ajouté pour l’utilisateur » ou HTTP 401 avec « L’utilisateur n’est pas autorisé à enregistrer les intérêts de compétence » (orthographié comme renvoyé).

Toutes ces erreurs renvoient HTTP 400, sauf les erreurs d&#39;autorisation qui renvoient HTTP 401.

### Comportement et dépendances

- **Les compétences définies par l’administrateur retirées et supprimées ne peuvent pas être ajoutées en tant que nouveaux intérêts.** La demande est rejetée avec HTTP 400. Choisissez les ID actifs de `GET /skillInterest/search` ou `GET /skills?filter.activeSkillsOnly=true`.
- Utilisez le même type d’intérêt que celui utilisé pour rechercher la compétence. Un ID de compétence défini par l&#39;administrateur envoyé avec `INDUSTRY_ALIGNED` est vérifié par rapport à la liste de compétences du secteur à la place, et peut échouer ou faire référence à une compétence différente.
- L’API ne confirme pas séparément que l’utilisateur cible d’un administrateur existe et est actif. Confirmez l’utilisateur avec les API utilisateur avant d’ajouter des centres d’intérêt pour celui-ci.
- Il n&#39;y a pas de clé de prévention des doublons et la demande n&#39;est pas idempotente : l&#39;envoyer à nouveau après le succès renvoie « déjà ajouté ».

**Réussite :** HTTP 200 avec un **corps vide**. La réponse ne contient pas le nouvel intérêt.

### Ajouter un centre d’intérêt pour un élève test

**Avant le test :**

- **Rôle et autorisation :** sélectionnez **Élève** avec un jeton d&#39;élève:write pour son propre ID ou **Administrateur** avec un jeton d&#39;administrateur:write.
- **ID à remplacer :** remplacez `10234567` par l&#39;ID utilisateur de l&#39;élève test (de `GET /user` pour un jeton d&#39;élève) et `41002` par un ID de compétence actif de `GET /skillInterest/search`.
- **Conditions préalables :** la compétence est active dans le compte, l’élève ne manifeste pas déjà cet intérêt et pour `INDUSTRY_ALIGNED`, l’administrateur a confirmé que les compétences alignées sur le secteur sont activées.

Les exemples d’ID sont des espaces réservés et ne fonctionneront pas dans votre compte tel qu’il est écrit.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Aucun corps de requête.

**Confirmez le résultat :** appelez `GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10` et recherchez une entrée dont `id` est `41002`. Pour un intérêt correspondant au secteur d&#39;activité, utilisez `filter.skillInterestTypes=INDUSTRY_ALIGNED` et recherchez `relationships.skill.data.id` `external:<id>`.

### Résolution d’une erreur de requête

1. Pour « déjà ajouté », lisez les centres d’intérêt de l’élève. L’intérêt est déjà présent et aucune modification n’est nécessaire.
2. Pour « ID de compétence non valide », copiez l&#39;ID de `GET /skillInterest/search` en utilisant le même type d&#39;intérêt. Demandez à l&#39;**administrateur** de confirmer que la compétence définie par l&#39;administrateur existe dans ce compte.
3. Pour `USER_MISMATCH`, utilisez le propre ID de l’élève de `GET /user`.
4. Pour le message correspondant au secteur d&#39;activité, demandez à l&#39;**administrateur** de confirmer que les compétences correspondant au secteur d&#39;activité sont activées pour le compte.
5. Pour HTTP 400 avec le titre « INTERDIT » et `source.info` « L’utilisateur n’est pas autorisé à ajouter des intérêts de compétence », demandez à l’**administrateur** de vérifier si l’option Explorer les compétences est activée pour la sélection des intérêts de l’élève. Pour le message de traitement HTTP 401, demandez à l&#39;**administrateur d&#39;intégration** de vérifier les autorisations de l&#39;application.
6. Pour HTTP 400 avec le titre « Une erreur interne s’est produite » et `source.info` « Cet intérêt pour les compétences n’est pas ajouté pour l’utilisateur », vérifiez que la compétence définie par l’administrateur sélectionnée est active ; ne réessayez pas une compétence retirée ou supprimée inchangée. Pour les autres échecs de traitement, lisez les centres d’intérêt de l’élève avant de décider de réessayer.

## Point de terminaison 6

**DELETE /users/{userId}/skillInterest/{id}**

Supprimer une compétence des centres d’intérêt d’un utilisateur.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 15 tr/min |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Les deux | Utilisateur auquel supprimer l’intérêt. Les élèves doivent utiliser leur propre ID |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID de compétence numérique vide, sans préfixe `external:` |
| `filter.skillInterestTypes` | requête/chaîne | Obligatoire | Les deux | Autorisé : `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

**Corps de la demande : aucun.**

### Ordre de validation

1. `filter.skillInterestTypes` manquant : « Paramètre manquant ».
2. Autorisations et valeurs autorisées : `UNAUTHORIZED_ACCESS` (HTTP 401) ou `FIELD_TYPE_INCORRECT`.
3. Compétences alignées sur le secteur activées (`INDUSTRY_ALIGNED` uniquement).
4. Auto-vérification de l&#39;élève : `USER_MISMATCH`.
5. Intérêt présent : « Cet intérêt pour les compétences n’est pas ajouté pour l’utilisateur » lorsque l’utilisateur n’a pas cet intérêt.
6. La compétence existe : « ID de compétence non valide ».

### Comportement et dépendances

- La suppression d’un intérêt ne modifie pas les compétences des utilisateurs, les crédits, les badges ou les inscriptions de l’élève.
- **HTTP 200 avec un corps vide est renvoyé une fois les vérifications réussies, même si la suppression n&#39;a pas pu être effectuée par la suite.** Confirmez toujours le résultat par une lecture.
- Le renvoi de la demande après une suppression réussie renvoie « Cet intérêt pour les compétences n’est pas ajouté pour l’utilisateur ».

### Supprimer un centre d’intérêt pour un élève test

**Avant de tester :** utilisez les mêmes rôles, autorisations et règles d&#39;ID que l&#39;opération d&#39;ajout. Remplacez `10234567` par l&#39;ID de l&#39;élève du test et `41002` par un ID d&#39;intérêt de `GET /users/{userId}/skillInterests`.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Aucun corps de requête.

**Confirmez le résultat :** lisez les centres d’intérêt de l’élève avec le même type d’intérêt et vérifiez que `41002` n’est plus répertorié. S’il figure toujours dans la liste, attendez un peu et lisez à nouveau avant de reprendre le DELETE.

### Résolution d’une erreur de requête

1. Pour « Cet intérêt pour les compétences n’est pas ajouté pour l’utilisateur », lisez les intérêts de l’élève. L’intérêt n’étant pas présent, aucune modification n’est nécessaire. Vérifiez également que vous avez utilisé le bon type d’intérêt.
2. Pour « ID de compétence non valide », copiez l’ID de la liste des centres d’intérêt de l’élève.
3. Pour `USER_MISMATCH` ou le message aligné sur le secteur, suivez les mêmes étapes que pour l’opération d’ajout.

## Point de terminaison 7

**GET /users/{userId}/userSkills**

Répertoriez les enregistrements de compétence d’un utilisateur, un par niveau de compétence, avec les crédits obtenus et les dates d’accomplissement.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 20 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Les deux | Utilisateur dont vous souhaitez acquérir les compétences. Les élèves doivent utiliser leur propre ID |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées, telles que `skill`, `skillLevel`, `learningObject` et `learnerBadge` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à renvoyer |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Enregistrements par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 est accepté sans `include` |
| `sort` | requête/chaîne | Facultatif ; `dateAchieved` | Les deux | Autorisé : `dateAchieved` (plus ancien en premier), `-dateAchieved` (plus récent en premier) |
| `ids` | requête/tableau | Facultatif | Les deux | Jusqu’à 10 ID de compétence utilisateur appartenant à l’utilisateur du chemin d’accès. La pagination n&#39;est pas appliquée lorsque `ids` est envoyé |
| `restrictPageLimitIncludes` | query/boolean | Facultatif ; `false` | Les deux | N’a aucun effet. Laisser désactivé |

### Comportement et dépendances

- **Les jetons d’élève sont en libre-service uniquement.** L&#39;ID d&#39;un autre utilisateur renvoie `USER_MISMATCH` (« Incompatibilité d&#39;utilisateur »).
- **Chaque ID dans `ids` doit commencer par l&#39;ID de l&#39;utilisateur du chemin d&#39;accès**, pour les deux rôles. Dans le cas contraire, la demande renvoie `INCORRECT_FIELD_VALUE` avec « Certains des ID n&#39;appartiennent pas à l&#39;utilisateur ». Les identifiants qui ont le bon utilisateur, mais qui n’existent pas, sont ignorés sans erreur.
- **Un enregistrement par niveau de compétence.** Un utilisateur peut avoir un enregistrement pour un niveau sans crédits ni date de réalisation pour le moment. Les enregistrements sans `dateAchieved` sont répertoriés après les enregistrements datés.
- **Jetons d&#39;administrateur :** une demande de liste d&#39;administrateur pour un utilisateur qui ne se trouve pas dans le compte peut renvoyer `OBJECT_DOESNT_EXIST`. Les demandes avec `ids` ne vérifient pas l&#39;utilisateur.
- La référence API mentionne le tri par score de recommandation pour certains objets d’apprentissage. Cela ne s&#39;applique pas ici.

**Réussite :** HTTP 200 avec un tableau `userSkill`, qui peut être vide pour un utilisateur sans compétences. **Échecs typiques :** l&#39;ID d&#39;un autre utilisateur avec un jeton d&#39;élève, des ID appartenant à un autre utilisateur, plus de 10 ID, la taille de la page ou des erreurs d&#39;inclusion.

### Résolution d’une erreur de requête

1. Pour `USER_MISMATCH`, appelez `GET /user` avec le jeton d’élève et utilisez cet ID.
2. Pour « Certains ID n’appartiennent pas à l’utilisateur », copiez les ID à partir de la réponse de liste de cet utilisateur.
3. Si les compétences attendues sont manquantes, demandez à l&#39;**administrateur** de vérifier que la compétence est affectée à l&#39;élève ou mappée à l&#39;apprentissage auquel l&#39;élève est inscrit, et demandez à l&#39;**auteur** de vérifier **Paramètres > Compétences de cours** sur le cours.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Exemple de réponse (raccourci)**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

Le premier enregistrement a un `dateAchieved`. Le niveau 1 est donc atteint. Le second a obtenu 6,5 des 25 crédits requis pour le niveau 2 et n&#39;a pas de `dateAchieved`, il est donc en cours.

## Point de terminaison 8

**GET /users/{userId}/userSkills/{id}**

Lire un enregistrement de compétence utilisateur.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Les deux | Utilisateur auquel l’enregistrement appartient. Les élèves doivent utiliser leur propre ID |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID utilisateur-compétence, par exemple `10234567_41002_1` |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées, telles que `skill`, `skillLevel`, `learningObject` et `learnerBadge` |

### Comportement et dépendances

- La première partie de `id` doit être le chemin `userId`. Sinon, la demande renvoie `USER_MISMATCH`, pour les jetons d’administration également.
- Les jetons d’élève peuvent lire uniquement leurs propres enregistrements. L&#39;ID d&#39;un autre utilisateur renvoie `USER_MISMATCH`.
- Un ID correctement formé qui n&#39;existe pas pour cet utilisateur renvoie HTTP 400 avec `code` `OBJECT_DOESNT_EXIST`.
- Copiez l’ID à partir d’une réponse de liste. Ne le construisez pas à partir d’ID de compétence et de niveau sauf si vous avez confirmé l’existence de l’enregistrement.

**Réussite :** HTTP 200 avec une ressource `userSkill` et `included` sur demande.

### Résolution d’une erreur de requête

1. Pour `USER_MISMATCH`, vérifiez que l&#39;ID commence par le même ID utilisateur que le chemin d&#39;accès et, pour un jeton d&#39;élève, qu&#39;il s&#39;agit de l&#39;ID de l&#39;appelant de `GET /user`.
2. Pour `OBJECT_DOESNT_EXIST`, listez les compétences de l’utilisateur et copiez un ID existant.
3. Si l&#39;élève doit avoir ce niveau, demandez à l&#39;**administrateur** de vérifier l&#39;affectation des compétences de l&#39;élève et à l&#39;**auteur** de vérifier les crédits affectés à l&#39;apprentissage associé.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Lorsque l&#39;élève a obtenu le badge du niveau, `data.relationships.learnerBadge.data` lie un `userBadge`. Lisez-le via `included` et conservez son ID tel qu&#39;il est renvoyé. `skillLevel.badge` renvoie la définition de badge configurée, qui existe que l&#39;élève l&#39;ait méritée ou non.

## Résolution des erreurs

Vérifiez l’état de la réponse et les détails de l’erreur. Les erreurs renvoient un objet JSON avec `status`, `title` et généralement `source.info`. Seul `OBJECT_DOESNT_EXIST` définit également `code`. Les réponses qui proviennent d’une passerelle située devant l’API peuvent avoir un corps différent ou ne pas avoir de fichier JSON du tout.

L’API renvoie HTTP 400 pour chaque erreur, à l’exception des problèmes d’autorisation et de connexion, qui renvoient HTTP 401. Des états tels que 403, 404, 405, 406, 415, 429 et 5xx proviennent de la passerelle.

**Important :** une réponse 400 décrit un problème lié à la demande ou aux données. Le renvoyer sans modification renvoie le même résultat. Corrigez d’abord la demande, puis, pour POST ou DELETE, lisez les centres d’intérêt de l’élève avant de réessayer.

### Problème de jeton d&#39;accès ou d&#39;autorisation (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Vérifiez que la demande envoie `Authorization: Bearer <access-token>`, que le jeton n’a pas expiré et qu’il a été émis pour le compte et la région que vous appelez.
2. Vérifiez la table d’autorisations du point de terminaison. Un jeton d’élève ne peut pas appeler une opération avec des autorisations d’administrateur, et un jeton d’administrateur ne peut pas l’appeler avec des autorisations d’élève. Un jeton qui a reçu uniquement des portées en lecture ne peut pas ajouter ou supprimer des intérêts.
3. Demandez à l&#39;**administrateur d&#39;intégration** d&#39;ouvrir **Applications**, sélectionnez votre application et confirmez ses portées d&#39;élève ou d&#39;administrateur. Demandez à l&#39;**administrateur** de confirmer que la personne qui a autorisé l&#39;application dispose du rôle requis et d&#39;un compte actif.
4. Appelez `GET /user` avec le jeton pour confirmer qui est connecté. Aucun changement d’auteur n’est nécessaire.

### Type d&#39;intérêt obligatoire manquant (paramètre manquant)

1. Ajoutez `filter.skillInterestTypes=ADMIN_DEFINED` ou `filter.skillInterestTypes=INDUSTRY_ALIGNED`. Il est requis sur les opérations de recherche, de liste d’intérêt, d’ajout et de suppression. Le nom du paramètre apparaît dans `source.info`.
2. Aucune modification de l’interface utilisateur Administrateur ou Auteur n’est nécessaire.

### Une valeur n&#39;est pas une des valeurs autorisées (`FIELD_TYPE_INCORRECT`)

1. Lisez `source.info`, qui affiche le paramètre et les valeurs qui ont été envoyées.
2. Utilisez les valeurs autorisées de la table de point de terminaison exactement, dans la même casse de lettre : `ADMIN_DEFINED` et `INDUSTRY_ALIGNED` pour les types d&#39;intérêt, et `name`/`-name`, `dateCreated`/`-dateCreated` ou `dateAchieved`/`-dateAchieved` pour le tri.
3. Aucune modification de l’interface utilisateur ne peut activer une valeur qui n’est pas répertoriée.

### Les compétences alignées sur le secteur ne sont pas activées (« les compétences alignées sur le secteur ne sont pas activées pour ce compte... »)

1. Utilisez `ADMIN_DEFINED` pour l&#39;instant ou masquez l&#39;option alignée sur le secteur dans votre application.
2. Demandez à l&#39;**administrateur** de confirmer si les compétences alignées sur le secteur sont activées pour le compte. Si tel est le cas, l’administrateur peut contacter le support Adobe Learning Manager.
3. Réessayez la demande une fois que l’administrateur a confirmé la modification. Le modèle de compte de la référence API répertorie également `enableExternalSkills`, ce qui peut aider votre application à décider d&#39;afficher ou non l&#39;option.

### L&#39;utilisateur ne correspond pas (`USER_MISMATCH`)

1. Pour un jeton d’élève, appelez `GET /user` et utilisez cet ID dans le chemin d’accès. Les demandes des élèves concernant leurs centres d’intérêt et leurs compétences sont autonomes.
2. Pour `GET /users/{userId}/userSkills/{id}`, vérifiez que l&#39;ID commence par le même ID utilisateur que le chemin d&#39;accès, pour les deux rôles.
3. Demandez à l&#39;**administrateur** de confirmer l&#39;élève prévu dans **Utilisateurs**. Aucun changement d’auteur n’est nécessaire.

### Certains ID n&#39;appartiennent pas à l&#39;utilisateur (`INCORRECT_FIELD_VALUE`)

1. Copiez les ID utilisateur-compétence à partir de la réponse de liste du même utilisateur. Chacun doit commencer par l’ID de l’utilisateur du chemin d’accès.
2. Supprimez les ID des autres utilisateurs et renvoyez la demande. Aucune modification de l’interface utilisateur n’est nécessaire.

### Enregistrement non disponible (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Vérifiez l’hôte et le compte régionaux, puis copiez l’ID à partir d’une réponse de liste autorisée. Un enregistrement manquant renvoie HTTP 400, et non 404.
2. Pour une compétence, demandez à l&#39;**administrateur** de confirmer sur la page **Compétences** qu&#39;elle existe dans ce compte, qu&#39;elle comporte au moins un niveau et qu&#39;elle n&#39;a pas été supprimée.
3. Pour une compétence d’utilisateur, listez les compétences de l’utilisateur et vérifiez que l’enregistrement existe. Pour une demande de liste d&#39;administrateurs, demandez à l&#39;**administrateur** de confirmer l&#39;utilisateur dans **Utilisateurs**.

### La compétence n’est pas valide (« ID de compétence non valide »)

1. Utilisez l’ID numérique nu et le même type d’intérêt que vous avez utilisé pour trouver la compétence. Ne pas envoyer le préfixe `external:`.
2. Copiez l’ID de `GET /skillInterest/search` pour un ajout, ou de la liste des centres d’intérêt de l’élève pour une suppression.
3. Demandez à l&#39;**administrateur** de confirmer qu&#39;une compétence définie par l&#39;administrateur existe dans ce compte. Une ID non numérique peut également renvoyer « Erreur générique ». Vérifiez votre saisie. »; corrigez l’ID au lieu de réessayer.

### L’intérêt existe déjà ou n’existe pas

1. « Cet intérêt pour les compétences est déjà ajouté pour l’utilisateur » signifie que l’ajout n’est pas nécessaire. « Cet intérêt pour les compétences n’est pas ajouté pour l’utilisateur » sur une suppression signifie que l’intérêt n’existe pas ou que vous avez utilisé un type d’intérêt différent.
2. Lisez les centres d’intérêt de l’élève avec chaque type d’intérêt pour confirmer l’état actuel.
3. Aucune modification de l’interface utilisateur n’est nécessaire.

### L’intérêt n’a pas pu être enregistré (« l’utilisateur n’est pas autorisé à ajouter des intérêts liés aux compétences », « une erreur interne s’est produite lors de l’enregistrement des intérêts liés aux compétences pour l’utilisateur donné » ou « l’utilisateur n’est pas autorisé à enregistrer les intérêts liés aux compétences »)

1. Lisez les centres d’intérêt de l’élève pour vérifier s’ils ont été sauvegardés.
2. Demandez à l&#39;**administrateur d&#39;intégration** de confirmer la portée d&#39;écriture de l&#39;application et à l&#39;**administrateur** de confirmer que l&#39;utilisateur cible est actif dans le compte.
3. Si le message d’erreur interne persiste pour un utilisateur et une compétence valides et actifs, contactez l’assistance Adobe Learning Manager en lui communiquant la demande et la réponse expurgées.

### Le format de page est trop grand (`PAGE_LIMIT_OVER_MAX`)

1. Définissez `page[limit]=10` et réessayez. Les demandes avec `include` sont limitées à 10 ; les demandes sans `include` acceptent jusqu&#39;à 100 sur les listes de décalages.
2. Aucune modification de l’administrateur ou de l’auteur ne peut augmenter la limite.

### Trop d’ID (BAD_REQUEST, « le nombre maximal d’ID pouvant être transmis à la fois est de 10 »)

1. Envoyez au maximum 10 ID séparés par des virgules par demande, en comptant les valeurs répétées.
2. Divisez les recherches plus importantes en lots. Aucun paramètre d’interface utilisateur n’augmente cette limite.

### Valeur de page négative (BAD_REQUEST, « requête incorrecte. check url, params and headers »)

1. Utilisez des nombres entiers égaux ou supérieurs à zéro pour `page[offset]` et `page[limit]`.
2. Vérifiez le codage URL des crochets dans `page[offset]` et `page[limit]` si votre outil les modifie.

### Un chemin d&#39;inclusion n&#39;est pas valide (`MODEL_PATH_DOESNT_EXIST` ou `TOO_LONG_MODEL_PATH`)

1. Supprimez `include` et vérifiez que l&#39;appel de base fonctionne.
2. Ajoutez un seul nom de relation à la fois en utilisant les noms dans [Inclure la prise en charge des 8 opérations de compétence](#include-support-for-all-8-skill-operations). Utiliser `levels` et non `skillLevels` sur une compétence.
3. Limitez chaque tracé à sept segments ou moins. Si un chemin valide ne renvoie aucune donnée associée, demandez à l&#39;**administrateur** de vérifier les niveaux et les badges de la compétence.

### Les demandes sont limitées (HTTP 429, de la passerelle)

1. Suspendre et suivre `Retry-After` lorsqu&#39;il est renvoyé. Les tarifs des élèves sont par minute.
2. Demandez à l&#39;**administrateur d&#39;intégration** de rechercher des tâches parallèles et d&#39;autres applications utilisant le même compte.
3. Réessayez avec un délai limité. Pour POST et DELETE, lisez les centres d’intérêt de l’élève avant de renvoyer la modification.

### Impossible de terminer la demande (HTTP 5xx, `ERROR_INTERNAL` ou `ERROR_OTHER`)

1. Enregistrez le statut, le message et l’heure de la demande. Supprimez les jetons et les données personnelles avant de partager les diagnostics.
2. Pour POST et DELETE, lisez les centres d’intérêt de l’élève pour voir si la modification a pris effet avant de la répéter.
3. Si le problème persiste, contactez l’assistance Adobe Learning Manager en précisant la demande et la réponse expurgées.

### Les résultats sont vides ou une compétence est manquante

1. Pour `GET /skills`, vérifiez `filter.activeSkillsOnly` et `filter.excludeSkillInterest`. Les compétences alignées sur le secteur et les compétences sans niveau ne sont jamais répertoriées.
2. Pour les intérêts, cochez le type d’intérêt ; chaque demande renvoie un seul type d’intérêt. Pour une demande d’administrateur, confirmez l’ID utilisateur, car un utilisateur inconnu renvoie une liste vide.
3. Pour les compétences des utilisateurs, demandez à l&#39;**administrateur** de vérifier l&#39;attribution des compétences de l&#39;élève et à l&#39;**auteur** de vérifier les crédits attribués dans **Paramètres > Compétences du cours**. Si un élève a terminé un cours mais n&#39;a pas atteint un niveau, comparez les crédits acquis avec les crédits requis pour le niveau, par exemple dans un rapport Relevé de notes de l&#39;élève qui inclut des données de compétences.

### Exemple de réponse

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

Les réponses POST et DELETE réussies ont un corps vide. Ne les analysez pas au format JSON.

## Notes d’utilisation importantes

1. **Les définitions, les progrès et les centres d’intérêt sont des ressources différentes.** Utilisez `skills` pour les définitions, `userSkills` pour la progression et l’accomplissement et `skillInterests` pour ce qu’un élève souhaite développer.
2. **Le rôle d&#39;administrateur n&#39;est pas un sur-ensemble du rôle d&#39;élève.** Chaque opération vérifie séparément le rôle de l&#39;appelant et celui de l&#39;utilisateur dans le chemin d&#39;accès.
3. **Les appels des élèves sont en libre-service** uniquement en raison de leurs centres d&#39;intérêt et de leurs compétences. Utilisez `GET /user` pour obtenir l&#39;ID de l&#39;appelant.
4. **Les compétences retirées sont retournées par défaut** dans `GET /skills` et `GET /skills/{id}` et peuvent être ajoutées en tant qu&#39;intérêts. Filtrer avec `filter.activeSkillsOnly=true` ou utiliser l&#39;opération de recherche, qui renvoie uniquement les compétences actives.
5. **Les compétences sans niveaux ne sont retournées** par aucune opération de compétence.
6. **Les compétences alignées sur le secteur d’activité ne sont pas des compétences de compte.** Ils n&#39;apparaissent jamais dans `/skills`, utilisent `external:` ID dans les relations et ont besoin du paramètre de compte.
7. **Les compétences importées d’un fournisseur de contenu sont des compétences définies par l’administrateur.**
8. **`filter.excludeSkillInterest`utilise les intérêts de l&#39;appelant,** et est ignoré lorsque `ids` est envoyé.
9. **Envoyer l&#39;ID de compétence nue** pour ajouter ou supprimer un intérêt. L&#39;API ajoute le préfixe `external:`.
10. **Un DELETE ayant réussi n&#39;est pas une preuve de suppression.** Confirmez par une lecture.
11. **Les centres d&#39;intérêt n&#39;ont pas de clé de prévention en double.** Lire l&#39;état actuel après un résultat incertain.
12. **`pointsEarned`correspond à des crédits de compétence,** pas aux points de ludification de l’élève.
13. **`dateAchieved`est absent jusqu&#39;à ce que le niveau soit atteint.**
14. **Un badge de niveau n&#39;est pas un badge gagné.** Utilisez `learnerBadge` pour la récompense gagnée.
15. **Tailles de page :** utilisez 10. Jusqu&#39;à 100 fonctionnent sur les listes décalées sans `include` ; tout élément inclus limite la page à 10.
16. **ID de lot :** au maximum 10 par demande.
17. **Les curseurs et les décalages ne sont pas des points de contrôle de synchronisation.**
18. **Les enregistrements manquants retournent HTTP 400** et non 404, et les erreurs ne sont pas toujours présentes dans `meta`.
19. **Les lectures administrateur pour un utilisateur inconnu peuvent renvoyer une liste vide** au lieu d&#39;une erreur.

### Notes sur la référence de l’API

| Rubrique | Texte de référence de l’API | Comportement réel |
| --- | --- | --- |
| `page[limit]` maximum | 10 | 10 avec `include` ; jusqu&#39;à 100 sans `include` dans les listes de décalages |
| Recherche de correspondances | « contient le nom de la requête d&#39;entrée » | Le paramètre est `nameStartsWith` ; la correspondance est effectuée par le service de recherche |
| `filter.excludeSkillInterest` | Exclut l’intérêt pour les compétences | Exclut les propres intérêts de l&#39;appelant ; ignoré avec `ids` |
| Filtrage de l’état des compétences | Non décrit | Les compétences retirées sont renvoyées sauf si `filter.activeSkillsOnly=true` |
| Compétences sans niveaux | Non décrit | Jamais renvoyé |
| `restrictPageLimitIncludes` | Description de l’espace réservé | N’a aucun effet |
| `userSkill.dateCreated` | « Date de création de l’intérêt pour la compétence » | Date de création de l’enregistrement de compétence d’utilisateur |
| `externalSkillName` | « associé à un objet d’apprentissage » | Nom de la compétence alignée sur le secteur d’activité dans un intérêt |
| `skillLevel.type` | Répertorié | Non renvoyé |
| Trier les descriptions | Score de recommandation de la mention | Seuls les tris de date ou de nom répertoriés s’appliquent |
| Modèle d’erreur | `meta.error` et `meta.detail` | `status` de niveau supérieur, `title`, `source` et parfois `code` |
| succès du DELETE | 200 | 200 avec un corps vide, même lorsque l&#39;enlèvement n&#39;a pas pu être terminé |

### Comportement de l’interface utilisateur et comportement de l’API

| Observation de l’interface utilisateur | Interprétation de l’API | Action correcte |
| --- | --- | --- |
| La page Compétences comporte des onglets Actif et Retiré | `GET /skills` renvoie les deux par défaut | Utiliser `filter.activeSkillsOnly=true` pour les compétences actives |
| Un élève voit « En cours » et « 2 sur 10 atteints » | `pointsEarned` comparé à `maxCredits`, sans `dateAchieved` | Calculer la progression à partir de ces deux valeurs |
| Un niveau montre une image de badge | `skillLevel.badge` est le badge configuré | Utiliser `userSkill.learnerBadge` pour le badge gagné |
| Les compétences LinkedIn Learning ou Go1 importées apparaissent sur la page Compétences | Ce sont des compétences définies par l’administrateur | Utiliser `ADMIN_DEFINED` |
| L’application Administration peut créer, retirer et supprimer des compétences | Les API de compétence sont en lecture seule pour les définitions | Modifier les définitions dans l’application d’administration |

## Création de workflows communs

### Tableau de bord des compétences de l’élève

1. Appelez `GET /user` avec le jeton de l’élève et conservez l’ID utilisateur renvoyé.
2. Appelez `GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel` et suivez `links.next` jusqu’à ce que vous atteigniez une page vide.
3. Pour chaque enregistrement, résolvez `skillLevel` et `skill` dans `included` par (type, id). Afficher le nom de la compétence, le nom du niveau et `pointsEarned` par rapport à `maxCredits`.
4. Marquer un niveau comme atteint uniquement lorsque `dateAchieved` est présent.
5. Pour afficher l&#39;apprentissage associé, ajoutez `learningObject` à l&#39;inclusion et lisez le nom et le type de chaque objet d&#39;apprentissage à partir de `included`.

**Dépendances :** compétences avec niveaux et crédits, apprentissage mappé aux niveaux de compétence et inscriptions de l’élève. **Évitez :** de traiter les points de ludification comme des crédits de compétence ou de répertorier `GET /skills` comme les propres compétences de l’élève.

### Sélecteur d’intérêts de l’élève

1. Lisez les centres d’intérêt actuels de l’élève pour chaque type que vous prenez en charge : `ADMIN_DEFINED` et `INDUSTRY_ALIGNED` uniquement lorsqu’il est activé pour le compte.
2. Lorsque l’élève tape, appelez `GET /skillInterest/search` avec `nameStartsWith` et le type sélectionné. Masquer les résultats dont dispose déjà l’élève.
3. Lorsque l’élève sélectionne un résultat, appelez `POST /users/{userId}/skillInterest/{id}` avec le résultat `id` et le même type. Aucun corps n&#39;est envoyé.
4. Lisez à nouveau les centres d’intérêt pour confirmer la modification et actualiser l’écran.
5. Pour supprimer un intérêt, appelez `DELETE` avec le `id` et le type de l&#39;intérêt, puis lisez à nouveau pour confirmer.

Pour un sélecteur simple défini par l’administrateur, un jeton d’élève peut également utiliser `GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true` pour répertorier les compétences actives que l’élève n’a pas encore choisies.

**Dépendances :** compétences actives et le paramètre correspondant au secteur pour `INDUSTRY_ALIGNED`. **Évitez :** d&#39;envoyer le préfixe `external:`, d&#39;envoyer un corps ou de supposer qu&#39;une réponse du DELETE signifie que l&#39;intérêt a été supprimé.

### Rapport des compétences administratives

1. Avec un jeton administrateur sur un serveur principal approuvé, listez les définitions de compétence avec `GET /skills?page[limit]=10&include=levels`.
2. Pour chaque utilisateur inclus dans la portée, dressez la liste des compétences d&#39;utilisateur avec `page[limit]=10` et une inclusion, ou avec jusqu&#39;à 100 par page sans inclusion et une recherche de niveau distincte à l&#39;étape 1.
3. Joignez les compétences des utilisateurs aux niveaux de `relationships.skillLevel.data.id` et aux compétences de `relationships.skill.data.id`.
4. Lancez une nouvelle numérisation pour chaque exécution planifiée, supprimez les doublons par type et ID, et placez les demandes.
5. Restreindre l&#39;accès au rapport et supprimer les données personnelles des journaux.

**Dépendances :** administrateur:read, la liste des utilisateurs des API utilisateur. **Évitez :** d&#39;enregistrer les décalages en tant que positions de synchronisation et d&#39;exposer le back-end à des ID utilisateur arbitraires.

### Amorcer les intérêts d&#39;un élève à partir d&#39;un serveur administratif

1. Confirmez l’utilisateur cible avec les API utilisateur et confirmez la liste de compétences approuvée.
2. Lisez les centres d’intérêt actuels de l’élève afin d’ajouter uniquement les centres manquants.
3. Appelez le POST une fois par compétence avec l&#39;administrateur :write. Considérez « déjà ajouté » comme n’exigeant aucune modification.
4. Lisez à nouveau les centres d’intérêt et notez le résultat.

**Dépendances :** raison professionnelle approuvée, administrateur:write, compétences actives. **Évitez :** d&#39;ajouter des centres d&#39;intérêt pour des compétences obsolètes ou de réessayer après un délai sans avoir lu au préalable.

## Résoudre les problèmes et préparer le lancement

### Tableau de dépannage

| Symptôme | Explication/action probable |
| --- | --- |
| Un élève ne peut pas lire les compétences d’un autre élève | Les centres d’intérêt et les compétences des utilisateurs sont en libre-service uniquement pour les jetons d’élève |
| Les compétences retirées apparaissent dans un sélecteur | Envoyer `filter.activeSkillsOnly=true` ou utiliser l&#39;opération de recherche |
| Une compétence existe dans l’application d’administration, mais elle n’est pas renvoyée | Il n’a pas de niveau, il a été supprimé ou il s’agit d’une compétence alignée sur le secteur |
| `GET /skills/{id}` renvoie 400 pour un ID d&#39;apparence valide | La compétence n’a pas de niveau, appartient à un autre compte ou n’existe pas |
| `excludeSkillInterest` ne masque pas les intérêts d’un élève pour un administrateur | Il utilise les intérêts de l&#39;appelant ; filtrer dans votre application |
| `excludeSkillInterest` n&#39;a aucun effet avec `ids` | Il est ignoré lorsque `ids` est envoyé |
| Chaque demande alignée sur le secteur échoue | Les compétences alignées sur le secteur ne sont pas activées pour le compte |
| L’ajout d’un intérêt renvoie « ID de compétence non valide » | Type d&#39;intérêt incorrect, préfixe `external:` envoyé ou compétence absente du compte ou de la liste des secteurs d&#39;activité |
| L’ajout d’un retour d’intérêt « déjà ajouté » | L&#39;intérêt existe, aucun changement n&#39;est nécessaire |
| DELETE a renvoyé 200 mais les intérêts sont toujours listés | La suppression n’a pas pu être effectuée. Lisez à nouveau et réessayez une fois |
| Un intérêt aligné sur le secteur n&#39;a pas de `externalSkillName` | Utiliser `include=skill` et lire le nom de la compétence incluse |
| Un intérêt n&#39;a pas de `userSkills` | L’élève n’a pas encore progressé pour cette compétence, ou l’intérêt est aligné sur le secteur d’activité |
| Une compétence utilisateur a des crédits, mais pas de `dateAchieved` | Le niveau est en cours |
| Un élève a terminé un cours mais n’a pas atteint un niveau | Les crédits gagnés sont inférieurs aux crédits requis du niveau |
| `PAGE_LIMIT_OVER_MAX` avec `include` | Les demandes avec `include` sont limitées à 10 |
| Le dernier lien `next` renvoie une page vide | Attendu lorsque le total est un multiple du format de page |
| Une liste d’intérêts d’administrateur est vide | L’ID utilisateur est peut-être incorrect ; aucune erreur n’est renvoyée pour un utilisateur inconnu |
| Un POST vide ou une réponse de DELETE interrompt l’analyse JSON | Les réponses réussies n&#39;ont pas de corps |

### Avant de passer en direct

Utilisez la liste de contrôle suivante dans un compte de test qui représente vos workflows d’élève et d’administrateur.

- [ ] Hôte régional correct, portées d&#39;application pour chaque rôle et jeton d&#39;élève pour chaque élève de test.
- [ ] compétences avec un, deux et trois niveaux ; une compétence retirée ; et une compétence avec un badge de niveau.
- [ ] `GET /skills` avec et sans `filter.activeSkillsOnly`, avec `ids` (y compris un ID inconnu) et avec `include=levels,levels.badge`.
- [ ] `GET /skills/{id}` pour une compétence active, une compétence retirée et un ID inconnu.
- [ ] Effectuez une recherche avec les deux types d&#39;intérêt : texte court et long, et au moins deux pages.
- [ ] Liste d&#39;intérêts pour chaque type, avec un ID d&#39;élève et un ID d&#39;autre utilisateur, et une demande d&#39;administrateur pour un utilisateur inconnu.
- [ ] Ajoutez et supprimez un intérêt pour les deux types ; ajoutez deux fois ; supprimez deux fois ; confirmez chaque modification par une lecture.
- [ ] demandes alignées sur le secteur avec le paramètre activé et désactivé, si les deux états sont disponibles.
- [ ] compétences utilisateur avec les niveaux atteint et en cours, `ids` lots avec l&#39;ID d&#39;un autre utilisateur et l&#39;opération détaillée avec un ID non concordant.
- [ ] Format de page 10 avec `include`, pages plus grandes sans `include`, dernières pages vides et détection de liens répétés.
- [ ] Gestion des erreurs pour les corps HTTP 400 et 401, erreurs de passerelle sans JSON, corps de succès vides et `Retry-After`.
- [ ] Aucun jeton, secret client ou donnée d&#39;élève dans le code client, les journaux, les URL ou les analyses.

## FAQ

**Est-ce que `GET /skills` renvoie les compétences attribuées à un élève ?**
Non. Elle renvoie les définitions de compétence du compte pour n’importe quel appelant. Utilisez `GET /users/{userId}/userSkills` pour les compétences d’un élève.

**Pourquoi mes résultats contiennent-ils une compétence retirée ?**
Les compétences retirées sont renvoyées par défaut. Envoyez `filter.activeSkillsOnly=true` ou utilisez l&#39;opération de recherche, qui renvoie uniquement les compétences actives.

**Pourquoi une compétence de l’application d’administration est-elle manquante ?**
Les compétences sans niveau ne sont pas renvoyées et les compétences alignées sur le secteur ne font jamais partie de `/skills`. Demandez à l’administrateur de vérifier les niveaux et l’état de la compétence.

**Quelle est la différence entre `ADMIN_DEFINED` et `INDUSTRY_ALIGNED` ?**
Les compétences définies par l’administrateur sont les compétences du compte, y compris celles importées à partir d’un fournisseur de contenu. Les compétences alignées sur le secteur proviennent de la liste de compétences du secteur, nécessitent le paramètre de compte et sont identifiées par un préfixe `external:` dans les relations.

**Puis-je ajouter un intérêt avec un corps JSON ou en bloc ?**
Non. Chaque POST ajoute un intérêt à l’aide des valeurs de chemin et du paramètre de requête requis, sans corps.

**L’ajout d’un intérêt donne-t-il des crédits à l’élève ou l’inscrit-il ?**
Non. Les centres d’intérêt ne modifient pas les crédits, les inscriptions, les compétences des utilisateurs ou les badges.

**Pourquoi le DELETE a-t-il renvoyé 200 mais l’intérêt est toujours là ?**
La réponse positive est renvoyée une fois les vérifications réussies, même si la suppression n’a pas pu être effectuée. Lisez à nouveau les centres d’intérêt et réessayez si nécessaire.

**Un administrateur peut-il utiliser `filter.excludeSkillInterest` pour un élève ?**
Non. Il utilise toujours les propres intérêts de l&#39;appelant. Lisez les centres d’intérêt de l’élève et filtrez dans votre application.

**Comment afficher la progression vers un niveau ?**
Comparez `userSkill.pointsEarned` avec le niveau `maxCredits`. Le niveau est atteint lorsque `dateAchieved` est présent.

**`pointsEarned` est-il le point de ludification de l’élève ?**
Non. Il s&#39;agit des crédits de compétences obtenus pour ce niveau.

**Comment trouver le badge obtenu par un élève pour un niveau ?**
Incluez `learnerBadge` (et `learnerBadge.badge` pour la définition) sur la compétence de l’utilisateur. `skillLevel.badge` est uniquement le badge configuré.

**Puis-je créer un ID de compétence utilisateur moi-même ?**
Copiez les ID des réponses. L’ID combine l’utilisateur, la compétence et le niveau, mais un enregistrement n’existe que lorsque l’utilisateur possède ce niveau.

**Puis-je utiliser un curseur ou un décalage pour récupérer uniquement les modifications apportées depuis ma dernière exécution ?**
Non. Lancez une nouvelle numérisation pour chaque exécution et supprimez les doublons par type et par ID.

**Pourquoi est-ce que j&#39;obtiens HTTP 400 au lieu de 404 pour un enregistrement manquant ?**
L&#39;API signale les enregistrements manquants en HTTP 400 avec `code` `OBJECT_DOESNT_EXIST`.

## Ressources supplémentaires

Continuez à développer votre intégration avec ces ressources Adobe Learning Manager :

- [Manuel du développeur : authentification, modèles d’API, paramètres et exemples](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Référence de l’API Swagger par zone géographique](#test-in-the-swagger-api-reference). Sélectionnez le rôle correspondant à votre application.
- [Créer et modifier des compétences et des niveaux](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/skills-levels).
- [Compétences et niveaux pour les élèves](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/skills-levels).
- [Importer des compétences à partir de sources externes](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/import-skills-external-sources).
- [Impossible d&#39;acquérir une compétence après avoir suivi un cours](https://experienceleague.adobe.com/en/docs/learning-manager/using/knowledge-base/skill-not-achieved).

En cas d’erreur persistante, contactez l’assistance Adobe Learning Manager en précisant le point de terminaison, les ID de compte et d’enregistrement concernés, l’état de la réponse et les détails de l’erreur expurgée. N’incluez jamais de jetons d’accès ou de secrets client.
