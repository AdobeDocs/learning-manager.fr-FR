---
title: API utilisateur Adobe Learning Manager - Guide du développeur
description: Connectez les profils d’élève, les inscriptions, les réussites, les compétences, les notifications et les récompenses à vos applications.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# API utilisateur Adobe Learning Manager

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

Connectez vos personnes et vos workflows d’apprentissage avec les API utilisateur Adobe Learning Manager. Créez des expériences d’apprentissage personnalisées, automatisez les tâches d’utilisateur et d’inscription prises en charge et intégrez des réussites, des compétences, des notifications et des récompenses dans vos applications.

Ce guide explique 34 opérations de l’API utilisateur, notamment l’accès des élèves et des administrateurs, des exemples de demande, des informations connexes, les exigences de configuration et le dépannage. Utilisez les tables d’autorisations de point de terminaison pour choisir le bon accès pour chaque tâche.

**Avant de commencer :** enregistrez votre application et obtenez un jeton d’accès avec les autorisations requises. Testez les modifications d&#39;utilisateur, les inscriptions, les réinitialisations de progression, les grades et les transactions de point dans un compte de test avant de les utiliser avec les données de l&#39;élève.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration, d’auteur et d’intégration](#admin-author-and-integration-setup-dependencies)
4. [Authentification, zones géographiques, confidentialité et sécurité en écriture](#authentication-regions-privacy-and-write-safety)
5. [Conventions, familles de charges utiles, pagination et limites](#conventions-payload-families-pagination-and-limits)
6. [Champ de ressource et référence de relation](#resource-field-and-relationship-reference)
7. [Point de terminaison 1 : GET /utilisateur](#endpoint-1)
8. [Point de terminaison 2 : GET /userGroups/{userGroupId}/users](#endpoint-2)
9. [Point de terminaison 3 : GET /users](#endpoint-3)
10. [Point de terminaison 4 : POST /utilisateurs](#endpoint-4)
11. [Point de terminaison 5 : GET /users/{email}/accounts](#endpoint-5)
12. [Point de terminaison 6 : DELETE /users/{id}](#endpoint-6)
13. [Point de terminaison 7 : GET /users/{id}](#endpoint-7)
14. [Point de terminaison 8 : PATCH /users/{id}](#endpoint-8)
15. [Point de terminaison 9 : GET /users/{id}/enrollments](#endpoint-9)
16. [Point de terminaison 10 : POST /users/{id}/enrollments](#endpoint-10)
17. [Point de terminaison 11 : DELETE /users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [Point de terminaison 12 : GET /users/{id}/enrollments/{enrollmentId}](#endpoint-12)
19. [Point de terminaison 13 : PATCH /users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [Point de terminaison 14 : POST /users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [Point de terminaison 15 : GET /users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [Point de terminaison 16 : POST /users/{userId}/moduleResetPost](#endpoint-16)
23. [Point de terminaison 17 : GET /users/{userId}/skillInterests](#endpoint-17)
24. [Point de terminaison 18 : GET /users/{userId}/userBadges](#endpoint-18)
25. [Point de terminaison 19 : GET /users/{userId}/userBadges/{id}](#endpoint-19)
26. [Point de terminaison 20 : GET /users/{userId}/userGroups](#endpoint-20)
27. [Point de terminaison 21 : POST /users/{userId}/userModuleGrade](#endpoint-21)
28. [Point de terminaison 22 : GET /users/{userId}/userNotifications](#endpoint-22)
29. [Point de terminaison 23 : GET /users/{userId}/userSkills](#endpoint-23)
30. [Point de terminaison 24 : GET /users/{userId}/userSkills/{id}](#endpoint-24)
31. [Point de terminaison 25 : POST /users/externalGamificationPoint](#endpoint-25)
32. [Point de terminaison 26 : POST/avatar](#endpoint-26)
33. [Point de terminaison 27 : DELETE/avatar](#endpoint-27)
34. [Point de terminaison 28 : GET /users/{id}/calendar](#endpoint-28)
35. [Point de terminaison 29 : GET /users/userNotifications/{id}](#endpoint-29)
36. [Point de terminaison 30 : PATCH /users/{userId}/userNotifications/{id}](#endpoint-30)
37. [Point de terminaison 31 : PUT /users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [Point de terminaison 32 : GET /userSettings](#endpoint-32)
39. [Point de terminaison 33 : PATCH /userSettings](#endpoint-33)
40. [Point de terminaison 34 : GET /loResourceGrades/{id}](#endpoint-34)
41. [Résolution des erreurs](#troubleshoot-errors)
42. [Notes d’utilisation importantes](#important-usage-notes)
43. [Création de workflows communs](#build-common-workflows)
44. [Résoudre les problèmes et préparer le lancement](#resolve-issues-and-prepare-for-launch)
45. [FAQ](#faq)
46. [Ressources supplémentaires](#additional-resources)

Pour connaître les clés JSON exactes et les étapes d&#39;extension de nettoyage des appels, consultez [Utiliser l&#39;option inclure pour récupérer les informations associées](#use-include-to-retrieve-related-information).

## Portée et mappage des ressources

La balise **user** est un regroupement de références d&#39;API, pas une seule limite d&#39;autorisation uniforme. Ces opérations couvrent plusieurs types de ressources et workflows d’application.

| Zone | Opérations | Principale préoccupation |
| --- | --- | --- |
| Identité et cycle de vie de l’utilisateur | Utilisateur actuel ; liste/détail d’utilisateurs/créer/mettre à jour/supprimer ; découverte de compte de messagerie | Identité, propriété du système responsable de ces détails, confidentialité, caractère modifiable des champs |
| Groupes | Membres du groupe ; groupes de l’utilisateur | Abonnement et visibilité de l’audience, pas inscription automatique |
| Inscriptions | List/create/detail/update/delete sous /users/{id}/enrollments | Dates d’accès au contenu et d’attribution administrative du cours |
| Informations d’identification | Liste/détail des badges par utilisateur et badges par objet d’apprentissage | Distinctions gagnées par rapport aux définitions de badges configurées |
| Compétences | Centres d’intérêt pour les compétences et compétences acquises/en progression des utilisateurs | L’intérêt n’est pas une réussite et une compétence d’utilisateur n’est pas une définition de compétence |
| Notifications | Liste des notifications utilisateur, détails, mise à jour et marquage-lecture | La liste est en libre-service dans l’API, y compris dans le contexte d’administration ; les détails, la mise à jour et la lecture des marques sont réservés à l’élève |
| Progression et notation | moduleResetPost ; userModuleGrade | Modifications destructives de progression, effets secondaires de réussite, identité du contenu/de l’instance |
| Ludification | Échanger des points ; ajouter des points externes | Discipline transactionnelle de type financier et vérification des résultats |
| Élève en libre-service | Avatar ; calendrier ; paramètres de ne pas déranger ; niveau de ressources d’un module | Opérations réservées aux élèves qui agissent sur l’élève connecté |

### Terminologie importante

- **Utilisateur** : utilisateur d&#39;un compte ALM, identifié par un ID utilisateur de chaîne. Une personne/une adresse e-mail peut être associée à plusieurs comptes. Un enregistrement d’utilisateur ALM n’est pas une API de suppression d’identité Adobe.
- **Interne/Externe** : populations d’utilisateurs ; rôles OAuth non pris en compte. L’opération de création d’utilisateurs accepte ici INTERNES uniquement, même si l’interface utilisateur prend en charge d’autres workflows d’intégration d’utilisateurs externes.
- **Élève/Administrateur** : rôles d’API effectifs. Une personne détenant les deux rôles dans l’interface utilisateur ne fait pas en sorte qu’un jeton de contexte d’élève se comporte comme un jeton d’administrateur.
- **Objet d’apprentissage (LO)** : cours, learningProgram, certification ou jobAid. Les programmes d’apprentissage (également appelés « parcours d’apprentissage ») conservent le terme API « programme d’apprentissage ».
- **Instance LO** : une instance/planification concrète d&#39;un objet d&#39;apprentissage. Un ID d&#39;instance publique n&#39;est pas un ID d&#39;inscription utilisateur.
- **Inscription** : inscription d&#39;un utilisateur spécifique dans une instance. Les ID renvoyés doivent être conservés ; ne les dérivent pas en fractionnant d’autres ID dans le code de l’application.
- **Inscription principale et supplémentaire** : lorsqu&#39;un cours permet plusieurs inscriptions, un élève dispose d&#39;une inscription principale au cours et peut avoir des inscriptions supplémentaires dans d&#39;autres instances du même cours. Chacun a son propre ID d’inscription. La liste d&#39;inscription par défaut renvoie uniquement les inscriptions principales. Voir Point de terminaison 10.
- **Pastille utilisateur/Compétence utilisateur/Intérêt pour les compétences** : respectivement un enregistrement d’attribution, un enregistrement de compétence/progression d’élève et un intérêt d’élève. Aucun n’est interchangeable avec sa définition de badge/compétence sous-jacente.

## Référence rapide et matrice des rôles

Tous les chemins sont relatifs à l&#39;hôte régional suivi de **/primeapi/v2**. Les chemins et les noms de paramètres sont sensibles à la casse. « Non pris en charge » signifie absent de la référence d’API Swagger de ce rôle, et non que l’ajout de paramètres de requête supplémentaires l’autorisera.

| # | Opération | Contexte de l’élève | Contexte d’administration | Restriction principale |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | élève:read | admin:read | Appelant authentifié |
| 2 | `GET /userGroups/{userGroupId}/users` | Non pris en charge | admin:read | Lecture de l’appartenance au groupe d’administrateurs |
| 3 | `GET /users` | élève:read | admin:read | Règles de visibilité et de ludification des élèves |
| 4 | `POST /users` | Non pris en charge | admin:write | Création interne ACTIVE uniquement |
| 5 | `GET /users/{email}/accounts` | Aucune portée spécifique au rôle | Aucune portée spécifique au rôle | Déclaration de découverte de compte spécial (voir Point de terminaison 5) |
| 6 | `DELETE /users/{id}` | Non pris en charge | admin:write | 204 dans l’API ; pas une opération de purge permanente |
| 7 | `GET /users/{id}` | élève:read | admin:read | Cible explicite, visibilité et restrictions de champs de pairs |
| 8 | `PATCH /users/{id}` | élève:write | admin:write | Sous-ensemble auto/modifiable de l’élève ; l’administrateur est différent |
| 9 | `GET /users/{id}/enrollments` | Non pris en charge | admin:read | Administrateur uniquement ; cours de type LO par défaut |
| 10 | `POST /users/{id}/enrollments` | Non pris en charge | admin:write | Affectation d’administrateur ; paramètres de requête, aucun corps JSON |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | Non pris en charge | admin:write | Administrateur uniquement ; désinscription de l’assistance à la tâche rejetée |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | Non pris en charge | admin:read | L’inscription doit appartenir à l’utilisateur du chemin d’accès |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | Non pris en charge | admin:write | Cours lastAccessDate uniquement |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | Non pris en charge | admin:write | Écriture point d’échange administrateur |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | Non pris en charge | admin:read | Administrateur uniquement ; pagination du curseur |
| 16 | `POST /users/{userId}/moduleResetPost` | élève:write, élève:read | admin:read, admin:write | Modifications de la progression de l’élève ; contrôles spécifiques au rôle |
| 17 | `GET /users/{userId}/skillInterests` | élève:read | admin:read | Filtre de type Intérêt obligatoire |
| 18 | `GET /users/{userId}/userBadges` | élève:read | admin:read | Décalage de l’élève ; curseur d’administration |
| 19 | `GET /users/{userId}/userBadges/{id}` | élève:read | admin:read | Vérification de l’identité de l’élève ; attribution de chèques de propriété |
| 20 | `GET /users/{userId}/userGroups` | élève:read | admin:read | Élève soi-même ; filtre d’annonce pour l’élève uniquement |
| 21 | `POST /users/{userId}/userModuleGrade` | Non pris en charge | admin:write | Niveau de qualité du module ; mise à jour non partielle |
| 22 | `GET /users/{userId}/userNotifications` | élève:read | admin:read | Autonomie, même pour l’administrateur |
| 23 | `GET /users/{userId}/userSkills` | élève:read | admin:read | Vérification de l’identité de l’élève ; vérification de l’identité explicite |
| 24 | `GET /users/{userId}/userSkills/{id}` | élève:read | admin:read | Personnalisation de l’élève ; propriété de l’ID de compétence de l’utilisateur |
| 25 | `POST /users/externalGamificationPoint` | Non pris en charge | admin:write | Écriture d’événement de point externe de l’administrateur |
| 26 | `POST /avatar` | élève:write | Non pris en charge | Élève lui-même ; l’image est fournie par l’URL |
| 27 | `DELETE /avatar` | élève:write | Non pris en charge | Élève lui-même ; supprime l’avatar |
| 28 | `GET /users/{id}/calendar` | élève:read | Non pris en charge | Calendrier des élèves ; choisissez une fenêtre mensuelle, trimestrielle ou annuelle |
| 29 | `GET /users/userNotifications/{id}` | élève:read | Non pris en charge | Une notification ; aucun ID utilisateur dans le chemin |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | élève:write | Non pris en charge | Élève lui-même ; état de lecture et d’action |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | élève:write | Non pris en charge | Élève lui-même ; corps du tableau JSON |
| 32 | `GET /userSettings` | élève:read | Non pris en charge | Paramètres de non-perturbation de l&#39;appelant |
| 33 | `PATCH /userSettings` | élève:write | Non pris en charge | Mise à jour partielle des paramètres de l’appelant |
| 34 | `GET /loResourceGrades/{id}` | élève:read | Non pris en charge | La note doit appartenir à l&#39;appelant |

### Règles d&#39;autorisation non évidentes

- Les cinq opérations /users/{id}/enrollments sont **admin-only**. Des points d’entrée d’inscription d’élève distincts existent ailleurs ; ils ne sont pas disponibles en remplaçant leur propre ID dans ces parcours.
- GET /user résout toujours l&#39;appelant authentifié. GET /users/{id} est une lecture de profil explicitement ciblée et soumise à visibilité, pas nécessairement une opération autonome.
- Le PATCH de profil d’un élève est autonome uniquement, avec un sous-ensemble modifiable restreint. Le PATCH d’administration n’est pas un sur-ensemble : les deux rôles peuvent modifier des champs différents (voir Point de terminaison 8).
- GET /users/{userId}/userNotifications est **autonome uniquement, même pour un jeton d’administration** dans l’API. L&#39;administrateur répertorié :read ne signifie pas « lire la boîte de réception de chaque utilisateur ».
- Les centres d’intérêt des compétences, les compétences des utilisateurs, les badges des utilisateurs et les groupes d’utilisateurs limitent les appels des élèves à eux-mêmes. Les lectures par l’administrateur sont soumises aux vérifications spécifiques au compte et à l’opération.
- `moduleResetPost` modifie la progression même si la référence de l&#39;API Swagger répertorie les autorisations de lecture et d&#39;écriture. Utilisez-le uniquement dans un élève approuvé ou un workflow de support. Demandez à l’administrateur d’intégration de confirmer les autorisations de l’application ; ne traitez pas l’action en lecture seule en raison d’un libellé d’autorisation.
- La découverte de compte de messagerie est décrite dans la référence API comme ne nécessitant pas de vérification d’authentification et elle ne déclare aucune portée spécifique au rôle. Confirmez la configuration requise pour la passerelle ou le réseau avant de l’exposer et consultez le point de terminaison 5 pour connaître les avertissements de confidentialité qui s’appliquent.
- Les points de terminaison 26 à 34 (avatar, calendrier, détail des notifications, mise à jour et marquage-lecture, paramètres et niveau de ressource) sont **réservés à l’élève**. Ils sont absents de la référence de l’API d’administration, de sorte qu’un jeton d’administration ne peut pas les appeler, même avec l’ID de l’élève.

## Dépendances de configuration d’administration, d’auteur et d’intégration

### Configuration de la gestion des identités et des utilisateurs

1. Enregistrez l’application Integration/OAuth avec uniquement les autorisations requises. Conservez les informations d’identification d’administration sur un serveur principal approuvé.
2. Confirmez le compte régional ALM, la population d’utilisateurs, les exigences de licence/d’enregistrement et le système prévu responsable des données pour chaque champ.
3. Dans l&#39;interface utilisateur d&#39;administration, inspectez **Utilisateurs > Interne/Externe**, les champs actifs/personnalisés, les valeurs autorisées, les règles d&#39;identifiant unique, les affectations du responsable et les stratégies de compte applicables.
4. Si une intégration de RH, de répertoire, de CSV, de SSO ou de connecteur gère les détails de l’utilisateur, convenez du système propriétaire de chaque valeur. Mettez à jour le système responsable ou les modifications de coordonnées afin que la prochaine synchronisation ne remplace pas les valeurs de profil prévues.
5. Pour les utilisateurs externes, configurez le workflow **profil d&#39;inscription externe** pris en charge : activation, limites de places, expiration, domaines autorisés et vérification par e-mail, le cas échéant. Le POST /users n&#39;est pas un point d&#39;entrée d&#39;enregistrement d&#39;utilisateur externe.
6. Configurez les groupes d&#39;utilisateurs/les règles d&#39;audience et les profils d&#39;inscription externes avant de supposer qu&#39;un élève peut découvrir un autre élève ou qu&#39;un utilisateur apparaît dans le catalogue/tableau des scores souhaité.
7. Testez séparément les jetons réels d’élève/d’administrateur. La visibilité de l’interface utilisateur d’administration n’est pas un test de visibilité des élèves adéquat.

### Mappage de dépendance de configuration à API

| Propriétaire/paramètre | Impact de l’API | Règle d’intégration |
| --- | --- | --- |
| Administrateur : champs actifs/métadonnées personnalisées | Champs de profil accessibles en écriture, valeurs autorisées, regroupement, éventuels échecs d’unicité/de validation | Utilisez des noms de champ exacts et des valeurs prises en charge par le compte ; n’inventez pas la liste de champs à partir d’un seul compte |
| Système d’identité de l’administrateur/en amont : adresse e-mail et ID unique | Collisions d’identités, liaison de connexion, synchronisation future | Traiter les modifications comme des opérations d’identité et non comme des modifications en affichage seul |
| Administrateur : type d’utilisateur/profil d’enregistrement externe | Limites de visibilité des pairs et de découverte des utilisateurs | Ne supposez pas que les élèves internes et externes partagent un répertoire global |
| Administrateur : responsable et rôles | Hiérarchie organisationnelle et autorisations | Un champ de réponse n&#39;est pas la preuve que chaque appelant peut le modifier |
| Administrateur : activation/portée/confidentialité de la ludification | Comportement de la liste des utilisateurs et du tableau des scores ; présentation des points | Les résultats d’élève vides/restreints peuvent être intentionnels ; respectez la confidentialité des utilisateurs et la concurrence étendue |
| Administrateur : paramètres d’apprentissage par les réseaux sociaux et de visibilité des élèves | Peut affecter la découverte des autres utilisateurs par les élèves dans la logique de visibilité | N’utilisez pas la liste des élèves comme exportation administrative sans restriction |
| Administrateur : groupes/règles de regroupement dynamique | Listes de membres de groupe et appartenance à un groupe d’utilisateurs | La mise à jour des champs peut affecter les groupes après le traitement ; l’adhésion n’implique pas automatiquement une inscription directe au cours |
| Auteur : Publication LO, modules, étiquettes de compétences, badges | Ce qui peut être attribué, réinitialisé, noté ou finalement gagné | Lisez d’abord la configuration ; une pièce jointe de badge/compétence n’est pas un devoir acquis |
| Administrateur/Auteur : instances, places, échéances, type d’inscription | Éligibilité à l’inscription/à la désinscription et sélection d’instance | La visibilité ou un ID d’objet d’apprentissage seul est insuffisante pour identifier l’inscription prévue |
| Administrateur/Auteur : paramètres de multi-inscription/commutateur d’instance | Instances de cours multiples et attribution de grade | Sélectionnez explicitement l’instance correcte ; allowMultiEnenrollment n’est pas une renonciation universelle à la stratégie de compte. |
| Administrateur/Auteur : réinitialisation du module/tentatives multiples | Commandes de réinitialisation des élèves et workflows de tentatives autorisées | Utiliser la sémantique de lecteur/réinitialisation prise en charge ; ne pas fabriquer d’horodatage de tentative ou ignorer les règles de verrouillage/stratégie |
| Administrateur : processus de ludification/récompense externe | Attribution de points et vérifications des résultats d’échange | Gérer votre propre journal d’événements/d’échange ; aucune clé de prévention des doublons n’est établie par ces charges |
| Administrateur : compétences internes/alignées sur le secteur | Types d’intérêt pour les compétences et définitions disponibles | Les intérêts alignés sur le secteur nécessitent la fonctionnalité/configuration applicable |
| Administrateur : canaux de notification et localisation | Quelles notifications existent et leur langue de rendu | La mise en vente n&#39;envoie pas de notifications et ne les marque pas comme lues |
| Administrateur : stratégie de suppression/rétention des utilisateurs | Cycle de vie et effets en aval | DELETE /users/{id} est une suppression logicielle et non la preuve d&#39;une purge ou d&#39;une suppression irréversible de chaque système d&#39;Adobe ; la purge est une étape d&#39;administrateur distincte |

### Conditions préalables d’inscription et de contenu

Avant l’écriture d’une inscription, lisez l’objet d’apprentissage prévu et ses instances via les API de contenu documentées séparément. Utilisez les ID renvoyés pour le compte cible et vérifiez le type d’objet d’apprentissage, le cycle de publication/vie, l’état de l’instance, les dates et la stratégie d’inscription concernée. Pour la création de rapports, incluez la ressource objet d’apprentissage/instance associée appropriée au lieu de la déduire d’un ID d’inscription.

Avant de publier des notes ou de réinitialiser la progression, confirmez l&#39;élève, l&#39;inscription, l&#39;instance de cours et l&#39;ID de module/ressource actuel. Demandez à l’auteur de confirmer la version du module et les exigences d’achèvement. Vérifiez le résultat par la suite, car ces modifications peuvent affecter la progression de l’apprentissage et les réalisations associées.

### Limites de l’interface utilisateur et de l’API

L’interface utilisateur d’administration peut prendre en charge les importations en bloc, l’enregistrement externe, la gestion des rôles, la purge, la création de rapports et la configuration des notifications au-delà de cet ensemble de 34 opérations. L’interface utilisateur d’auteur gère le contenu/les instances et la configuration d’achèvement. Ces API utilisateur ne remplacent pas toutes les actions de l’interface utilisateur et n’établissent pas de points d’entrée en écriture non documentés pour les compétences, les badges, les notifications ou la création de compte.

## Authentification, zones géographiques, confidentialité et sécurité en écriture

La plupart des opérations utilisent des jetons de support OAuth avec l’élève :read, l’élève :write, l’administrateur :read ou l’administrateur :write, comme indiqué par point de terminaison. La détection des comptes de messagerie a une déclaration distincte : la référence API indique qu’elle ne nécessite pas de vérification d’authentification. Voir la section sur son point de terminaison. Le sélecteur de rôle de référence modifie la référence d’API affichée, et non les privilèges d’un jeton existant.

### Test dans la référence API Swagger

Ouvrez la référence de la région qui héberge votre compte Adobe Learning Manager. Utilisez le même hôte régional pour les demandes d’autorisation et d’API. Si vous ne savez pas quelle région utiliser, demandez à votre administrateur de confirmer la région de connexion de votre compte.

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** comme spécifié pour le point de terminaison. Sélectionnez **Autoriser** et connectez-vous au compte correspondant. La sélection d’un rôle dans la référence API modifie les points de terminaison affichés ; elle n’accorde pas d’autorisations supplémentaires à votre application.
2. Développez **utilisateur** et ouvrez le point de terminaison que vous souhaitez tester. Entrez le chemin d&#39;accès et les valeurs de requête requis. Pour les points de terminaison qui acceptent un corps JSON, collez l’exemple de corps dans le champ du corps de la demande après avoir remplacé les valeurs d’exemple par les détails de votre compte de test.
3. Sélectionnez **Tester !** pour envoyer la demande. Vous pouvez essayer les points de terminaison disponibles pour votre rôle et votre compte. Vérifiez l&#39;**URL de demande**, la valeur **Curl** générée, ainsi que l&#39;état et le corps de la réponse sur la même page. Confirmez que l’URL de demande utilise l’hôte régional de votre compte.
4. Supprimez tous les jetons d’accès et données personnelles de l’URL de demande, de la valeur de boucle ou de la réponse avant de les partager.

**Important :** utilisez un compte de test et des enregistrements de test pour les demandes qui modifient des données. **Essayer !** envoie une demande réelle et peut modifier les profils, les inscriptions, les grades, la progression ou les points.

### En-têtes

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour les écritures JSON-body, utilisez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST ne signifie pas toujours un corps JSON. La création de l’inscription administrative et la réinitialisation du module utilisent des paramètres de requête ; leurs exemples ne doivent pas être réécrits dans un corps JSON non documenté.

### Confidentialité et privilèges minimaux

- Utilisez les API des élèves inscrits et connectés. Conservez l’accès de chaque élève individuellement ; n’utilisez pas un jeton d’élève partagé pour fournir une source de données anonyme.
- Appliquez l’autorisation dans votre propre back-end. N’exposez pas un point de terminaison qui accepte des ID utilisateur arbitraires et les transfère sous un jeton d’administration puissant.
- Les adresses e-mail, les profils, les champs personnalisés, l’historique d’inscription, les notifications, les enregistrements de compétences, les assertions et l’appartenance à un groupe peuvent tous être sensibles sur le plan personnel ou organisationnel. Retournez les données approuvées et réduisez la journalisation/mise en cache.
- La recherche de compte peut révéler les associations de compte. Ne le transformez pas en énumération d&#39;e-mails ; protégez le flux de découverte environnant et limitez-le.
- Ne publiez pas de jetons de support, de secrets client, d’objets utilisateur inclus complets, d’URL signées, de contenu de notification ou de diagnostics de débogage du serveur. Biffez les exemples et les journaux.
- Le partage d’informations d’identification publiques nécessite un consentement distinct, des références de partage étendues, l’expiration/la révocation et la vérification prise en charge par l’émetteur. include=badge seul ne récupère pas le nom de l’élève ; include=learner n’autorise pas la divulgation publique de chaque champ renvoyé.

### Traitement sûr des modifications

Conservez une référence d’opération et la cible souhaitée dans votre application avant d’envoyer une modification. Ces demandes ne fournissent pas de clé de prévention des doublons documentée. Après un délai d’expiration, vérifiez si l’action est déjà terminée avant de la renvoyer. Ceci est particulièrement important pour la création d&#39;utilisateurs, le changement de notes ou de tentatives et l&#39;attribution ou l&#39;échange de points. Corrigez les échecs de validation identifiables avant d’envoyer une autre demande. Un HTTP 400 générique n&#39;identifie pas en lui-même la cause ; si un résultat d&#39;écriture est incertain, vérifiez d&#39;abord le résultat.

Utilisez un compte de test et une confirmation d&#39;opérateur délibérée pour les workflows destructifs. Un DELETE sans corps de réponse peut être un succès, pas un échec d’analyse JSON. Ne confondez pas chaque réponse HTTP 200 avec une ressource JSON et n’utilisez pas les tentatives de GET comme modèle de stratégie pour tous les appels de POST/PATCH/DELETE.

## Conventions, familles de charges utiles, pagination et limites

### Identifiants et enveloppes de ressources

Utilisez les ID de chaîne tels qu’ils sont renvoyés. Un ID utilisateur, un ID de groupe, un ID de compte, un ID d’inscription, un ID de module/ressource et un ID userBadge/userSkill identifient différentes ressources. Utilisez un générateur d&#39;URL pour coder les valeurs de chemin d&#39;accès/de requête. Pour la recherche d&#39;adresse e-mail, codez le segment de chemin d&#39;accès d&#39;adresse e-mail, y compris les caractères spéciaux tels que + (codé en tant que %2B), plutôt que de concaténer une URL sans échappement.

La découverte LO utilise des ID publics préfixés tels que course:77341 et learningProgram:9102. Les instances et les inscriptions ont leurs propres formulaires d’identification publique. **Les charges utiles de niveau module utilisent les relations cours/module/courseInstance distinctes indiquées dans leur exemple** ; ne remplacez pas mécaniquement un identifiant learningObject ou loResource dans ces relations.

Structure de réponse typique des ressources :

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

Cet exemple abrégé de profil personnel/d’administration ne garantit pas qu’un élève peut lire un e-mail/un responsable. Les listes renvoient normalement des données sous forme de tableau. L’option Inclure les demandes renvoie les ressources associées à l’option Inclure lorsque disponible ; joindre par (type, id), et non par la position du tableau ou l’ID seul. Gérer les données associées absentes, nulles, vides, biffées et partiellement indisponibles.

### Les organismes de demande ne sont pas uniformes

| Opération | Format de la demande | Règle importante |
| --- | --- | --- |
| POST /users | Données/type/attributs JSON:API-style | type=user ; no data.id ; required email, name, userType=INTERNAL |
| PATCH /users/{id} | Données/ID/type/attributs JSON:API-style et relations prises en charge | data.id doit correspondre à l’ID du chemin d’accès ; l’élève ne peut pas faire muter chaque champ utilisateur lisible |
| POST /users/{id}/enrollments | Paramètres de requête | loId et loInstanceId requis ; incluez allowMultiEnenrollment délibérément ; aucun corps JSON n’est publié |
| inscription au PATCH | Données/ID/type/attributs JSON:API-style | Course lastAccessDate uniquement ; pas de PATCH de progression/score/état arbitraire |
| Points récupérés par le POST | JSON plat | pointsToBeReeded ; aucun wrapper de données |
| module POST ResetPost | Paramètres de requête | Identifiants de cours/ressource ; contrôles de tentative de l’élève ; corps JSON |
| userModuleGrade POST | Données/type/attributs/relations JSON:API-style | élève, module, cours obligatoire ; courseInstance n&#39;est pas requis par l&#39;API, mais envoie l&#39;instance prévue pour un classement spécifique à l&#39;instance |
| POST externalGamificationPoint | JSON plat | userId, eventTime, points, source ; pas d’enveloppe de données |
| POST /avatar | JSON plat | Attribut unique `imageUrl` ; pas d&#39;enveloppe de données |
| PATCH /users/{userId}/userNotifications/{id} | Données/ID/type/attributs JSON:API-style | `attributes.read` est requis |
| PUT /users/{userId}/userNotificationsMarkRead | Tableau JSON d’ID de notification | Type de contenu `application/json` ; pas d&#39;enveloppe de données |
| PATCH /userSettings | Données/ID/type/attributs JSON:API-style | `data.id` correspond à `<userId>_setting`. Seules les valeurs DND que vous envoyez sont modifiées |
| Opérations de GET/DELETE ici | Aucun corps de requête JSON publié | N’inventez pas un corps pour remplacer les paramètres de chemin/requête |

Les clés ou attributs de charge utile inconnus peuvent être ignorés dans certaines parties de l’API plutôt que rejetés de manière fiable. Les valeurs Null JSON peuvent également être traitées différemment de « effacer ce champ ». Ne déduisez pas la sémantique de mise à jour/suppression d’une réponse 200 ; utilisez des champs spécifiques au point de terminaison et lisez à nouveau les valeurs prévues.

### La pagination est spécifique au rôle et au point de terminaison

| Liste | Référence de l’API de l’élève | Référence de l’API d’administration | Notes |
| --- | --- | --- | --- |
| /users | Décalage (utiliser le décalage ; un curseur renvoyé n&#39;est pas utilisé pour les élèves) | Curseur pour `sort=id` ou `sort=-id` sans `ids` ; autrement, décalage | Préférer la suite renvoyée ; le décalage est plafonné par un plafond (500 par défaut ; peut différer par compte) et les tris de noms sont rejetés par défaut |
| /userGroups/{userGroupId}/users | Non pris en charge | Décalage | Utilise la pagination décalée et non la pagination du curseur |
| /users/{id}/enrollments | Non pris en charge | Curseur | Filtre par défaut.loTypes=course, pas les quatre types LO |
| /users/{userId}/learningObjects/{loId}/userBadges | Non pris en charge | Curseur | La référence API de rôle ne publie pas le décalage ici |
| /users/{userId}/skillInterests | Décalage | Décalage | Filtre de type obligatoire ; tri par défaut=dateCreated |
| /users/{userId}/userBadges | **Décalage** | **Curseur** | Ne copiez pas le schéma de continuation d&#39;un rôle dans l&#39;autre |
| /users/{userId}/userGroups | Décalage | Décalage | Le filtre réservé à l’annonce de l’élève n’est pas un paramètre administrateur |
| /users/{userId}/userNotifications | Curseur | Curseur, auto uniquement | Le curseur est une position de nombre entier ; les valeurs renvoyées sont considérées comme la continuation et non comme un flux de modification |
| /users/{id}/calendar | Non paginé | Non pris en charge | Choisissez un mois, un trimestre, une année avec un mois ou le mois en cours au lieu de paginer |
| /users/{userId}/userSkills | Décalage | Décalage | Le tri par défaut=dateAchived ; ids comporte des contrôles de propriété |
| Recherche de compte de messagerie | Aucun paramètre de page publié | Aucun paramètre de page publié | N’inventez pas une interface de pagination/exportation |

Démarrez une nouvelle séquence de demandes pour les numérisations planifiées. Renvoyer les curseurs renvoyés uniquement dans le même contexte de demande : région/compte, rôle/utilisateur, filtres, inclusions et tri. Un curseur n&#39;est pas une position enregistrée pour une synchronisation ultérieure, un instantané stable, un flux de données à accès unique ou un flux de suppression. Supprimez les enregistrements en double et comparez les résultats par type de ressource et par ID. Ne mélangez pas les schémas de décalage/curseur ou les ID d’analyse pour créer un curseur.

Pour les numérisations décalées, préférez les liens de service suivants lorsqu’ils sont fournis ; sinon, avancez en fonction de la taille de page demandée, utilisez des garde-bouts et revérifiez les résultats lorsque la liste change. Une page courte filtrée/partiellement chargée n’établit pas systématiquement l’achèvement ; inspectez la suite et les erreurs. Rejetez les pointeurs/liens répétés pour éviter les boucles infinies.

### Limites de pages, limites de lots et unités de taux

- Les descriptions de page publiées sont généralement au nombre de 10 par défaut et au maximum de 10. Des exemples dans ce guide utilisent 10 de manière portable.
- Utiliser `page[limit]=10` comme point de départ standard. Plusieurs points de terminaison de liste (`/users`, membres du groupe, inscriptions, intérêts en matière de compétences, groupes d&#39;utilisateurs, compétences des utilisateurs et listes de badges) acceptent également jusqu&#39;à 100 lorsque `include` n&#39;est pas utilisé ; toute demande avec `include` est limitée à 10. Vérifiez le point de terminaison dans la référence de l’API Swagger avant d’utiliser une page plus grande.
- Utilisez un format de page de 10 pour les demandes de notification. Ne copiez pas un paramètre de format de page plus grand à partir d’un point de terminaison de liste différent.
- Les compétences des utilisateurs publient `restrictPageLimitIncludes`. Il est réservé et n&#39;a aucun effet, alors laissez-le désactivé. Gérez PAGE\_LIMIT\_OVER\_MAX et revenez à 10.
- Les lots d’ID explicites sont limités à 10 dans la validation par défaut partagée pour ces opérations, comptés comme valeurs séparées par des virgules (un ID répété compte à nouveau). Les pages sans inclusion plus grandes n’élèvent pas la limite des identifiants. Les identifiants peuvent ignorer la pagination ordinaire ou utiliser un chemin de recherche directe ; ne supposez pas que la sémantique normale de la page/du tri/du filtre reste identique.
- Chaque tracé d’inclusion individuel est limité à 7 segments séparés par des points. La limite s’applique par chemin d’accès, et non à la chaîne d’inclusion totale séparée par des virgules.
- Les listes de membres d’utilisateur/de groupe utilisent par défaut le tri id / -id dans la référence API ; le tri name / -name est obsolète et rejeté, sauf si le tri des noms hérités est activé pour le compte. Ne faites pas dépendre un client d&#39;un tri de noms qui ne figure pas dans les valeurs autorisées actuelles.
- Le décalage `/users` a un plafond : 500 par défaut, et un compte peut avoir une valeur différente. Un décalage supérieur renvoie `BAD_REQUEST` avec le message « La valeur de décalage de page prise en charge est N », où N est le plafond qui s&#39;applique. Utilisez la pagination du curseur (administrateur, `sort=id`) pour des analyses plus approfondies.

Chaque section de point de terminaison répertorie ses propres taux publiés. Le terme **tr/min** désigne les demandes par minute et les demandes **tr/min** par heure. Plusieurs opérations de GET d’inscription/d’utilisateur administrateur annoncent 500 tr/min et non 500 tr/min. L’absence d’un numéro publié n’est pas une utilisation illimitée ; des limites de compte/application/passerelle partagée peuvent s’appliquer. Respecter la rétentative après lorsqu’elle est fournie, réduire la simultanéité et utiliser l’option Bounded backoff avec variation pour les échecs de limitation/transitoires appropriés.

### Inclure les informations associées

Utiliser des noms de relation dans `include`. Par exemple, un utilisateur a `manager` et `account` ; une inscription a `learningObject` et `loInstance` ; un badge utilisateur a `badge`, `learner` et `model`. L’option Ajouter inclut uniquement lorsque le point de terminaison répertorie le paramètre. Les lectures de notification ne le prennent pas en charge, le calendrier publie les relations `course`, `containerLO`, `instructors` et `room` et la liste des groupes de l&#39;utilisateur l&#39;ignore.

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

Chaque exemple nécessite toujours le rôle et le contexte utilisateur appropriés. La demande d’un utilisateur via une autre ressource ne supprime pas les restrictions de confidentialité/visibilité des champs. Les champs sélectionnés, lorsqu’ils sont pris en charge par le framework partagé, ne sont pas une limite d’autorisation et ne garantissent pas que toutes les données non spécifiées/appliquées disparaissent. Assurez-vous que chaque inclusion est utile ; les graphes de relations volumineux augmentent le coût et la surface de défaillance.

### Utilisation de l’option Inclure pour récupérer les informations associées

**Remarque :** les exemples utilisent des exemples d&#39;ID et des réponses raccourcies. Remplacez les ID par les valeurs de votre compte. Les champs disponibles et les informations associées dépendent des autorisations de l’appelant et des paramètres du compte.

#### Clés JSON à lire avant d’ajouter une inclusion

| Question | Réponse avec une seule ressource | Réponse de la liste |
| --- | --- | --- |
| Où se trouve la ressource principale ? | **données** | Chaque entrée dans **data\[]** ; data\[0] n&#39;est qu&#39;un exemple, et non le résultat complet |
| De quel type de ressource s&#39;agit-il? | **data.type** | **data\[index].type** |
| Où se trouve son ID ? | **data.id** | **data\[index].id** |
| Où se trouvent les valeurs de champ ordinaires ? | **data.attributes** | **data\[index].attributes** |
| Quel est le lien entre une relation et un autre? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Où se trouvent les ressources associées entièrement incluses ? | **inclus\[]** de niveau supérieur | Le même **élément inclus\[]** de niveau supérieur, partagé par tous les enregistrements principaux |
| Où est l&#39;indice de modèle de rémunération d&#39;un badge ? | **data.attributes.modelType** | **data\[index].attributes.modelType** |
| Où se trouve son identifiant exact en matière de modèle de rémunération ? | **data.relations.model.data** lorsqu&#39;il est renvoyé | **data\[index].relations.model.data** lors du retour |

**le modèle n&#39;est pas une clé JSON universelle.** Il s’agit d’une relation sur userBadge. Un profil utilisateur utilise des relations telles que responsable/compte ; une inscription utilise learningObject/loInstance ; un objet d’apprentissage utilise des compétences/instances/sous-objets d’apprentissage. Les attributs modelIds/modelTypes/modelNames de notification ne sont pas des relations génériques.model que vous pouvez développer à l&#39;aide de include=model.

Les données d&#39;une relation peuvent être un objet **{type, id}**, un tableau de tels objets ou null/vide. Un objet de liaison type/id n&#39;est pas l&#39;objet associé complet. Ses attributs complets, une fois renvoyés, sont trouvés en faisant correspondre **le type et l&#39;id** dans inclus, et non en utilisant inclus\[0].

#### Commencez par un appel propre, puis développez délibérément

1. Appelez le point de terminaison pris en charge **sans inclure** et confirmez le rôle/compte, le type de données principal, les attributs nécessaires et toute liaison de relation réellement renvoyée.
2. Si la relation souhaitée est absente, ne concluez pas immédiatement qu&#39;il n&#39;existe aucun document connexe. Certaines réponses par défaut/partielles omettent la liaison. Inspect le modèle de ressource dans la référence sous le **même rôle** et confirmez que les publications du point de terminaison incluent.
3. Demandez un nom de relation valide, par exemple include=model sur un userBadge ou include=manager sur un utilisateur. Ne modifiez pas les filtres, le tri, la taille de page ni le rôle existants. Utilisez **?include=...** en l&#39;absence de paramètres de requête ; utilisez **\&amp;include=...** lorsqu&#39;une chaîne de requête existe déjà.
4. Lisez `relationships.<name>.data` de la ressource principale. Résolvez chaque liaison par rapport au tableau inclus à plat par la paire **(type,id)**, puis lisez les attributs de la ressource correspondante.
5. Inspect les relations propres à la ressource correspondante ou sa liste de champs. Étendez le chemin d&#39;inclusion d&#39;origine avec un point et le **nom de la relation suivante**, et non son type, son ID ou son nom d&#39;attribut.
6. Répétez cette opération uniquement pour les informations dont vous avez réellement besoin. L’option Inclure la profondeur du chemin est limitée à sept segments ; un chemin valide sur le plan syntaxique ne remplace toujours pas les autorisations, les données non disponibles, les restrictions de point de terminaison ou la configuration de la fonction.

Les exemples répertorient explicitement les tracés parents le long de tracés plus profonds pour plus de lisibilité. Ne vous fiez pas à une commande présumée dans inclus. Une réponse composée plus profonde reste **plate au niveau supérieur inclus** ; ALM n’a pas besoin d’imbriquer l’objet de compétence complet dans l’objet skillLevel complet.

#### Grammaire du chemin d’accès : noms des relations uniquement

| Inclure la valeur | Interprétation |
| --- | --- |
| **badge, modèle** | Deux relations frères à partir du badge utilisateur principal |
| **model.skill** | Suivre le modèle, puis la relation de compétence du niveau de compétence inclus |
| **skills.skillLevel.skill** | Suivez les compétences LO, puis learningObjectSkill.skillLevel, puis skillLevel.skill |
| **manager.manager** | Suivez user.manager, puis le responsable de cet utilisateur, sous réserve de visibilité |
| **data.relations.model** | Erreur : les clés de conteneur de réponse JSON ne sont pas des segments de chemin d’accès inclus |
| **model.attributes.name** | Faux : nom est un attribut à lire après la résolution de l’objet associé |
| **included.model** | Erreur : inclus est un conteneur de réponse, pas une relation |
| **model.skillLevel** | Ce n&#39;est pas un moyen de sélectionner le type du modèle ; utilisez le type de ressource retourné réel et sa liste de relations |

La virgule signifie « inclure également ce chemin distinct ». Point signifie « continuer le long de cette chaîne de relations ». Une chaîne **modelType** est un conseil sur la forme de la ressource de modèle. Elle n&#39;est pas en soi une relation ou un segment include.

#### Ajouter des inclusions sans modifier la demande

Conservez les filtres, le tri et le format de page d&#39;origine lors de l&#39;ajout de `include`. Commencez à la première page lorsque vous modifiez les chemins d’inclusion et conservez les mêmes chemins lors de la lecture des pages restantes.

#### Données manquantes et non prises en charge :

- Aucune clé incluse sur une réponse propre n&#39;est normale. Aucun lien de relation sur une réponse propre n&#39;est pas une garantie universelle de « pas de relation ».
- Si une relation est explicitement nulle/vide, il se peut qu&#39;aucun enregistrement ne soit associé dans ce contexte. Si un lien valide est présent mais que son objet complet est manquant, traitez-le comme non résolu plutôt que de faire semblant que ses attributs existent.
- Un modèle ayant des relations ne prouve pas en lui-même que **ce point de terminaison/rôle** prend en charge l&#39;inclusion. Vérifiez d&#39;abord la table des paramètres de point de terminaison.
- Ne construisez pas de points d’entrée de suivi en pluralisant les types ou en divisant les ID. Utilisez uniquement des API détaillées documentées séparément pour la famille de ressources renvoyée et le rôle autorisé, ou un lien associé pris en charge. Avant d’envoyer un jeton de support à une URL renvoyée, appliquez votre politique d’origine et d’autorisation approuvée.
- Des noms de relation non valides peuvent produire MODEL\_PATH\_DOESNT\_EXIST ; des chemins trop profonds peuvent produire TOO\_LONG\_MODEL\_PATH. D&#39;autres restrictions de point de terminaison peuvent échouer en tant que BAD\_REQUEST. Champs d’erreur réels d’Inspect plutôt que de supposer que chaque réponse comporte une propriété d’erreur plate.
- L’option Inclure réduit la taille d’une page autorisée à 10 enregistrements. Commencez par la page\[limit]=10 et conservez une pagination normale. Inclure une collection associée ne prouve pas que chaque enregistrement associé est renvoyé sans ses propres limites.
- Une erreur lors du chargement d&#39;une ressource incluse ne produit pas toujours une réponse d&#39;erreur ; `included` peut être partiel. Comparez chaque liaison dans `data` avec `included` avant de vous fier au résultat.
- Il s’agit de procédures pas à pas en forme de lecture, et non d’une preuve d’apprentissage terminé, d’un diplôme acquis, de l’éligibilité actuelle ou de l’autorisation d’exposer aux données publiquement.

#### Prise en charge des 34 opérations utilisateur

Les nombres correspondent à la référence du point de terminaison. « Non publié » signifie **ne pas compter sur include pour cette opération**, et non pas que chaque serveur renvoie nécessairement le même rejet pour un paramètre de requête inconnu. Une réponse de création/PATCH contenant des relations n&#39;ajoute pas de paramètre include non documenté à cette écriture.

| # | Opération | Inclure les éléments publiés pour | Première extension/extension plus poussée ou alternative prise en charge | Liaison JSON/clé à inspecter |
| --- | --- | --- | --- | --- |
| 1 | GET /utilisateur | Élève/Administrateur | manager, account ; puis manager.manager si autorisé | data.relations.manager.data |
| 2 | GET /userGroups/{userGroupId}/users | Administrateur | manager ; puis manager.manager | data\[].relations.manager.data |
| 3 | GET /users | Élève/Administrateur | manager, account ; puis manager.manager si autorisé | data\[].relations.manager.data |
| 4 | POST /users | Non publié | Pas d&#39;inclusion ; suivre un GET autorisé /users/{id} après la création | Les données de création ne sont pas une demande include |
| 5 | GET /users/{email}/accounts | Non publié | Aucune recherche d’inclusion de compte | data\[].attributes ; ne pas déduire une relation de modèle générique |
| 6 | DELETE /users/{id} | Non publié | Pas d’inclusion ; un succès vide peut être normal | Aucune extension de ressources associées sur DELETE |
| 7 | GET /users/{id} | Élève/Administrateur | manager, account ; puis manager.manager si autorisé | data.relations.manager.data |
| 8 | PATCH /users/{id} | Non publié | Pas d&#39;inclusion ; lecture avec le GET pris en charge /users/{id} | Les champs de charge utile inscriptibles sont séparés des champs de lecture inclus |
| 9 | GET /users/{id}/enrollments | Administrateur | learningObject ; puis learningObject.skills.skillLevel.skill | data\[].relations.learningObject.data |
| 10 | POST /users/{id}/enrollments | Non publié | Pas d’inclusion ; utiliser l’ID d’inscription renvoyé dans son GET pris en charge | Conserver les paramètres de requête d&#39;inscription requis inchangés |
| 11 | DELETE /users/{id}/enrollments/{enrollmentId} | Non publié | Pas d’inclusion lors de la désinscription | Aucune réponse de ressource associée requise |
| 12 | GET /users/{id}/enrollments/{enrollmentId} | Administrateur | learningObject, loInstance ; puis loInstance.badge | data.relations.loInstance.data |
| 13 | PATCH /users/{id}/enrollments/{enrollmentId} | Non publié | Non inclus ; utilisez le GET d’inscription pris en charge pour l’extension | L&#39;écriture lastAccessDate du cours n&#39;est pas une requête de relation |
| 14 | POST /users/{id}/userRedeemGamificationPoints | Non publié | Pas d’inclusion ; conserver la charge utile des points plats | Aucun corps de ressource JSON:API n&#39;est requis en cas de réussite |
| 15 | GET /users/{userId}/learningObjects/{loId}/userBadges | Administrateur | badge, élève, modèle ; puis model.skills.skillLevel.skill pour un modèle d’objet d’apprentissage | data\[].relations.model.data |
| 16 | POST /users/{userId}/moduleResetPost | Non publié | Pas d’inclusion lors de la réinitialisation ; utiliser des lectures de progression/détail autorisées séparément | La réponse de réinitialisation est un corps de service brut, éventuellement JSON ou vide, pas un graphe inclus |
| 17 | GET /users/{userId}/skillInterests | Élève/Administrateur | userSkills ; puis userSkills.skillLevel.skill | data\[].relations.userSkills.data\[]; conserver le filtre de type intérêt requis |
| 18 | GET /users/{userId}/userBadges | Élève/Administrateur | badge, élève, modèle ; choisissez modèle.skill ou modèle.skills en fonction du type de modèle réel | data\[].relations.model.data |
| 19 | GET /users/{userId}/userBadges/{id} | Élève/Administrateur | badge, élève, modèle ; choisissez sa forme de ressource réelle avant de l’étendre | data.relations.model.data |
| 20 | GET /users/{userId}/userGroups | Non publié | Aucune inclusion dans cette opération d&#39;appartenance ; une valeur d&#39;inclusion est ignorée | data\[].attributes; not a user list to expand with include=users |
| 21 | POST /users/{userId}/userModuleGrade | Non publié | Pas d&#39;inclusion ; les relations de talus sont entrées/écho, pas les commandes d&#39;expansion | Vérifier le résultat par le biais des lectures d’inscription/de niveau autorisées prises en charge |
| 22 | GET /users/{userId}/userNotifications | Non publié | Non inclus ; modelIds/modelTypes/modelNames sont des attributs | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | GET /users/{userId}/userSkills | Élève/Administrateur | skill, skillLevel ; puis skillLevel.skill ; ou learnerBadge.badge | data\[].relations.skillLevel.data |
| 24 | GET /users/{userId}/userSkills/{id} | Élève/Administrateur | skill, skillLevel ; puis skillLevel.skill ; ou learnerBadge.badge | data.relations.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | Non publié | Non inclus ; conserver l’événement plat JSON | Aucun ID de ressource ou de transaction renvoyé n’est promis |
| 26 | POST /avatar | Non publié | Pas d’inclusion ; la réponse est la ressource utilisateur | data.attributes.avatarUrl |
| 27 | DELETE /avatar | Non publié | Pas d’inclusion ; la réponse est la ressource utilisateur | data.attributes.avatarUrl |
| 28 | GET /users/{id}/calendar | Gestion | cours, conteneurLO, instructeurs, salle | data\[].relations.course.data |
| 29 | GET /users/userNotifications/{id} | Non publié | Non inclus ; modelIds/modelTypes/modelNames sont des attributs | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH /users/{userId}/userNotifications/{id} | Non publié | Pas d’inclusion ; à lire avec le point de terminaison 29 | L&#39;écriture n&#39;a pas de réponse de ressource associée |
| 31 | PUT /users/{userId}/userNotificationsMarkRead | Non publié | Pas d’inclusion ; relecture avec la liste des notifications | L&#39;écriture n&#39;a pas de réponse de ressource associée |
| 32 | GET /userSettings | Non publié | Pas d’inclusion | data.attributes.dndSetting |
| 33 | PATCH /userSettings | Non publié | Pas d’inclusion ; à lire avec le point de terminaison 32 | data.attributes.dndSetting |
| 34 | GET /loResourceGrades/{id} | Non publié | Non inclus ; suivez la liaison loResource avec les détails de l’objet d’apprentissage | data.relations.loResource.data |

Toutes les restrictions de visibilité des élèves/pairs et de compte administrateur s’appliquent toujours. Le graphe de liste de champs montre comment un chemin est construit ; il ne promet pas que la chaîne de gestionnaire privée d&#39;une autre personne ou les données utilisateur sont disponibles. Pour skillInterests, conservez **filter.skillInterestTypes=ADMIN\_DEFINED** ou l’autre type requis pris en charge, et pour les listes, conservez la pagination correcte du rôle.

#### Exemple d’utilisateur A : un profil propre lu

Les exemples de chaîne de responsable suivants utilisent un **contexte d&#39;administrateur autorisé:read** pour l&#39;utilisateur cible. Un élève peut utiliser /user pour lui-même et demander une relation de responsable autorisée, mais le responsable du pair suivant peut être biffé. Un chemin manager.manager valide ne permet pas de contourner cette restriction.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

Lire **data.type = utilisateur** et les attributs du profil. Cette réponse n&#39;a pas de relation de modèle générique et omet délibérément la liaison du responsable. La liste des champs utilisateur publie manager et les détails de l&#39;utilisateur GET incluent, alors demandez **include=manager** ensuite.

#### Exemple d’utilisateur B : résoudre le responsable direct

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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

Lire **data.relationship.manager.data**, puis faire correspondre type=user/id=48001 dans **attributes.name** inclus et lu. Ne vous attendez pas à un objet utilisateur complet à data.attributes.manager ou data.relationship.manager.data.attributes.

#### Exemple d’utilisateur C : demander le responsable du responsable

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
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
          "id": "48001",
          "type": "user"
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
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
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

Le premier segment commence à partir du profil principal. Le deuxième responsable est une relation de l’48001 d’utilisateur correspondant, et non un deuxième champ de responsable sur l’utilisateur principal. Les deux ressources de gestionnaire complet restent des entrées distinctes dans incluses.

La liaison nulle/manquante/biffée doit rester distinguable d’un utilisateur entièrement résolu dans l’application. Évitez de fabriquer un nom, de supposer qu’aucun responsable n’existe globalement ou de divulguer des champs de pairs simplement parce que la même liste de champs publics les répertorie.

#### Exemple d’inscription A : nettoyer la liste d’inscription administrative

Ce chemin d’inscription utilisateur est réservé aux administrateurs. La demande de son propre ID n’en fait pas un appel d’élève.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

Le type de données principal est **learningObjectInstanceEnenrollment**, et non learningObject. Sa relation **learningObject** pointe vers la définition de contenu. Commencer par :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

Résolvez ensuite data\[index].relations.learningObject.data par type/id et lisez les attributs.localizedMetadata de l’objet d’apprentissage correspondant pour un titre d’affichage. N&#39;utilisez pas include=model : le modèle d&#39;inscription a learningObject/loInstance, et non une relation de modèle générique.

#### Exemple d&#39;inscription B : exploration de l&#39;inscription vers les compétences du cours

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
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
  ],
  "included": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

Suivez la séquence exacte :

1. Inscription principale **relations.learningObject.data** -> full learningObject inclus.
2. Les enregistrements **relations.skills.data\[]** -> full learningObjectSkill de cet objet d’apprentissage sont inclus.
3. Chaque balise de compétence est **relations.skillLevel.data** -> skillLevel.
4. **relations.skill.data** -> définition de compétence de chaque niveau ; lisez son attribute.name.

Ce tracé comporte quatre segments de relation. Aucun des segments n’est un attribut, un ID, des données, des relations ou n’est inclus. À chaque étape, associez les éléments `type` et `id` liés à l&#39;objet correspondant dans `included`. L’ordre des objets peut varier.

Par exemple, une autre branche est **include=loInstance,loInstance.badge** sur un GET d&#39;inscription administrative pris en charge. Un badge configuré n’est pas une récompense gagnée ; la relation learnerBadge de l’inscription, lorsqu’elle est disponible et autorisée, pointe plutôt vers un userBadge réel.

#### Plus d&#39;appels non faussés et d&#39;ajouts délibérés

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

Ces lignes couplées illustrent le changement d’URL et non une seule demande HTTP combinée. Utilisez les en-têtes d’autorisation du point de terminaison et le contexte élève-auto/administrateur correct. Un intérêt n’a pas besoin d’avoir une userSkill acquise, la branche userSkills peut donc être vide. Un userSkill n’est pas la définition de compétence ; suivez ses relations compétence/niveau de compétence.

Pour les enregistrements userBadge, inspectez les **attributs.modelType** et les **relations.model.data.type** avant de les étendre. Utilisez **model.skill** pour un modèle skillLevel ou **model.skills.skillLevel.skill** pour un modèle learningObject. Les mêmes règles de résolution de liaison s’appliquent que dans les exemples clean/model/deep du guide de badges.

#### Lorsque la réponse comporte des ID de modèle, mais aucun paramètre include

Les notifications publient **attributes.modelIds**, **modelTypes** et **modelNames** pour les références de message. Ces tableaux ne sont pas des liaisons de relations JSON:API génériques, et ce GET de notification ne publie pas les éléments suivants : N&#39;ajoutez pas include=model et ne construisez pas d&#39;URL de suivi arbitraires à partir de ces types. Utilisez les données d’affichage autorisées déjà renvoyées ou une API détaillée autorisée documentée séparément pour la famille de ressources réelle lorsque le workflow en prend en charge une.

La liste des groupes de l&#39;utilisateur (Point de terminaison 20) ignore `include` et la recherche d&#39;adresse e-mail/de compte ne la prend pas en charge. Pour une écriture, utilisez sa charge utile documentée et suivez-la avec une lecture prise en charge séparément si vous avez besoin d’informations supplémentaires. N&#39;ajoutez pas `include` à une demande de note, de points, de réinitialisation, de création ou de suppression, sauf si le point de terminaison répertorie ce paramètre.

## Champ de ressource et référence de relation

Les tableaux suivants décrivent les champs de réponse principaux pour l&#39;accès d&#39;élève et d&#39;administrateur. Un champ qui peut être lu n’est pas automatiquement accessible en écriture. Gérez les valeurs manquantes ou vides et suivez l’exemple de demande du point de terminaison lors de l’envoi des modifications.

### Profil utilisateur (`user`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `avatarUrl` | chaîne | Les deux | URL de l’avatar de l’utilisateur |
| `binUserId` | chaîne | Les deux | UserId dans le binaire |
| `bio` | chaîne | Les deux | Biographie de l’utilisateur |
| `contentLocale` | chaîne | Les deux | Langue préférée du contenu utilisée par l’utilisateur |
| `email` | chaîne | Les deux | ID de messagerie de l’utilisateur |
| `enrollOnClick` | booléen | Les deux | Si un clic sur un module inscrit l’utilisateur et lance l’objet d’apprentissage |
| `fields` | objet | Les deux | Ensemble de champs utilisateur définis par compte |
| `gamificationEnabled` | booléen | Les deux | indicateur de Booléen indiquant si la ludification est activée ou non pour l’utilisateur |
| `lastLoginDate` | chaîne | Les deux | Heure de la dernière connexion de l’utilisateur |
| `metadata` | objet | Les deux | Ensemble d&#39;attributs utilisateur qui ne forment pas d&#39;attributs regroupables |
| `name` | chaîne | Les deux | Nom de l’utilisateur |
| `pointsEarned` | entier | Les deux | Points gagnés par l’utilisateur |
| `pointsRedeemed` | entier | Les deux | Points récupérés par l’utilisateur jusqu’à présent |
| `preferredResolution` | chaîne | Les deux | Résolution préférée de l’utilisateur. Les valeurs possibles sont AUTO, 1080px, 720px, 480px, 360px, 240px, 144px |
| `profile` | chaîne | Les deux | Profil de l’utilisateur dans l’organisation |
| `roles` | tableau | Les deux | Rôles associés à l’utilisateur dans Adobe Learning Manager. Les valeurs possibles dans une réponse sont Administrateur, Auteur, Responsable, Élève et Administrateur d’intégration. Les noms de rôle acceptés par une demande diffèrent ; voir Point de terminaison 8 |
| `state` | chaîne | Les deux | Valeur de cycle de vie de l’utilisateur renvoyée, par exemple ACTIVE ou DELETED ; conserve sa casse. La création accepte ACTIF uniquement et le PATCH ignore ce champ |
| `timeZoneCode` | chaîne | Les deux | Fuseau horaire de l’utilisateur enregistré dans Adobe Learning Manager |
| `uiLocale` | chaîne | Les deux | Langue préférée utilisée par l’utilisateur pour l’interface utilisateur |
| `userType` | chaîne | Les deux | Type d’utilisateur interne ou externe |
| `userUniqueId` | chaîne | Les deux | ID unique de l’utilisateur |

| Relation | Cible/description |
| --- | --- |
| `account` | compte : id de compte de l’utilisateur |
| `manager` | utilisateur : id utilisateur du responsable de l’utilisateur |

### Inscription (`learningObjectInstanceEnrollment`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `completionDeadline` | chaîne | Les deux | Date d’échéance de l’inscription à l’objet d’apprentissage |
| `dateCompleted` | chaîne | Les deux | Date à laquelle l&#39;inscription aux objets d&#39;apprentissage est terminée. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateEnrolled` | chaîne | Les deux | Date d’inscription de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateStarted` | chaîne | Les deux | Date de début de l&#39;inscription aux objets d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `enrollmentSource` | chaîne | Les deux | Source de l’inscription de l’objet d’apprentissage. Les valeurs possibles sont SELF\_ENROLL, ADMIN\_ENROLL, MGR\_ENROLL, MGR\_APPROVAL, AUTO\_ENROLL et LMS\_MIGRATION |
| `hasPassed` | booléen | Les deux | \[appliqué] Si l’inscription des objets d’apprentissage est réussie |
| `lastAccessDate` | chaîne | Les deux | Dernière date jusqu’à laquelle le contenu est accessible (applicable uniquement aux cours) |
| `previousExpiryDate` | chaîne | Les deux | \[mise en vigueur] date d’expiration précédente de la certification |
| `previousState` | chaîne | Les deux | \[appliqué] état de certification précédent |
| `progressPercent` | entier | Les deux | \[appliqué] Pourcentage de progression de l’inscription aux objets d’apprentissage |
| `purchasedPrice` | Nombre | Les deux | Prix d’achat de l’objet d’apprentissage |
| `rating` | Nombre | Les deux | \[imposé] Évaluation d’un objet d’apprentissage fourni par l’élève |
| `score` | Nombre | Les deux | \[imposé] Score atteint lors de l’inscription à cet objet d’apprentissage |
| `state` | chaîne | Les deux | État actuel de l’inscription des objets d’apprentissage. Les valeurs possibles sont DÉMARRÉ, INSCRIT, EN ATTENTE, EN ATTENTE\_APPROBATION, EN ATTENTE\_ACCEPTATION, TERMINÉ, EXPIRÉ, REJETÉ, EXPIRANT |
| `url` | chaîne | Les deux | Url du fichier à télécharger comme preuve. |

| Relation | Cible/description |
| --- | --- |
| `learner` | utilisateur : id élève de l&#39;inscription aux objets d&#39;apprentissage |
| `learnerBadge` | userBadge : badge associé à l’inscription à l’objet d’apprentissage |
| `learningObject` | learningObject : ID d’objet d’apprentissage de l’inscription à l’objet d’apprentissage |
| `loInstance` | learningObjectInstance : instance d’objet d’apprentissage pour l’inscription d’objet d’apprentissage |
| `loResourceGrades` | \[appliqué] learningObjectResourceGrade : ID de niveau de ressource d’objet d’apprentissage valide pour cet objet d’apprentissage. Disponible uniquement pour les cours. |

### Badge utilisateur (`userBadge`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `assertionUrl` | chaîne | Les deux | URL d’assertion du badge pour l’utilisateur |
| `dateAchieved` | chaîne | Les deux | Date d’obtention du badge pour l’utilisateur. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `expiryDate` | chaîne | Les deux | Date d’expiration du badge pour l’utilisateur. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `modelType` | chaîne | Les deux | Type du modèle lié |

| Relation | Cible/description |
| --- | --- |
| `badge` | badge : id de badge associé à l’utilisateur |
| `learner` | utilisateur : nom de l’élève associé au badge |
| `model` | learningObject\|skillLevel : objet d’apprentissage ou compétence à travers lequel ce badge est acquis ou acquis |

### Intérêt pour les compétences (`userSkillInterest`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `dateCreated` | chaîne | Les deux | Date de création de l’intérêt pour les compétences de l’utilisateur. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `externalSkillName` | chaîne | Les deux | Nom de compétence externe associé à un objet d’apprentissage |
| `source` | chaîne | Les deux | Description de la source de l’intérêt pour les compétences de l’utilisateur lorsqu’elle est ajoutée |

| Relation | Cible/description |
| --- | --- |
| `skill` | compétence : id de la compétence |
| `user` | utilisateur : élève associé à ce modèle |
| `userSkills` | userSkill : ID de compétence utilisateur de l’utilisateur |

### Compétence utilisateur (`userSkill`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `dateAchieved` | chaîne | Les deux | Compétence acquise date de l’utilisateur. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateCreated` | chaîne | Les deux | Date de création de l’intérêt pour les compétences de l’utilisateur. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `pointsEarned` | Nombre | Les deux | Points de compétence de l’utilisateur |

| Relation | Cible/description |
| --- | --- |
| `learnerBadge` | userBadge : badge associé à la compétence de l’utilisateur |
| `learningObject` | learningObject : compétence de cours de l’utilisateur |
| `skill` | compétence : description de la compétence |
| `skillLevel` | skillLevel : niveau de compétence de l’utilisateur |
| `user` | utilisateur : élève associé à ce modèle |

### Notification utilisateur (`userNotification`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `actionTaken` | booléen | Les deux | Si l’utilisateur a pris des mesures ou non. La valeur est true si l’utilisateur a effectué une action |
| `channel` | chaîne | Les deux | Canaux de communication avec l&#39;utilisateur. Actuellement, il prend en charge les inscriptions d’administrateur, les auto-inscriptions et les annonces |
| `dateCreated` | chaîne | Les deux | Date de création de la notification. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `message` | chaîne | Les deux | Message de notification de l’utilisateur. #idX, #typeX, #nameX sont des variables. X peut être un nombre à partir de 0. Pour chaque X, il y aura une entité correspondante dans les trois tableaux - modelIds, modelTypes et modelNames. |
| `metadata` | tableau d&#39;objets | Les deux | Entrées de métadonnées de notification avec `id` et `type` ; pas un tableau de chaînes |
| `modelIds` | tableau | Les deux | Tableau des ID de modèle référencés dans le message |
| `modelNames` | tableau | Les deux | Tableau des noms de modèles référencés dans le message |
| `modelTypes` | tableau | Les deux | Tableau des types de modèles référencés dans le message |
| `read` | booléen | Les deux | Indique si la notification est lue |
| `role` | chaîne | Les deux | Rôle utilisateur associé à la notification |
| `announcement` | objet | Les deux | objet d’annonce : métadonnées d’annonce |

### Groupe d&#39;utilisateurs (`userGroup`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `dateCreated` | chaîne | Les deux | Date de création du groupe d’utilisateurs. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `description` | chaîne | Les deux | Description du groupe d’utilisateurs |
| `name` | chaîne | Les deux | Nom du groupe d’utilisateurs |
| `readOnly` | booléen | Les deux | Indique si le groupe d&#39;utilisateurs est en lecture seule ; `true` signifie que le groupe n&#39;est pas modifiable |
| `state` | chaîne | Les deux | État du groupe d’utilisateurs. Les valeurs possibles sont Active et Deleted |
| `userCount` | entier | Les deux | \[imposé] nombre d’utilisateurs dans le groupe d’utilisateurs |

### Niveau de module (`userModuleGrade`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `completed` | booléen | Administrateur | Terminé |
| `dateCompleted` | chaîne | Administrateur | Date de fin |
| `dateStarted` | chaîne | Administrateur | Date de début |
| `dateSuccess` | chaîne | Administrateur | Date obtenue |
| `duration` | entier | Administrateur | Durée |
| `highestScore` | entier | Administrateur | Score brut le plus élevé |
| `maxScore` | entier | Administrateur | Score max. |
| `minScore` | entier | Administrateur | Score minimal |
| `score` | entier | Administrateur | score |
| `started` | booléen | Administrateur | Commencé |
| `success` | booléen | Administrateur | Obtenu |

| Relation | Cible/description |
| --- | --- |
| `course` | cours : id de cours pour le niveau du module |
| `courseInstance` | courseInstance : ID d’instance de cours pour le niveau de module |
| `learner` | utilisateur : id élève du niveau de module |
| `module` | courseModule : ID de module pour le niveau de module |

### Modèle de charge utile de ludification externe (`externalGamificationPoint`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `eventTime` | chaîne | Administrateur | Horodatage du moment où les points ont été gagnés (format ISO 8601) |
| `points` | entier | Administrateur | Le nombre de points gagnés (entre 1 et 100000) |
| `source` | chaîne | Administrateur | Système source sur lequel les points ont été gagnés (128 caractères maximum) |
| `userId` | chaîne | Administrateur | ID utilisateur de l’utilisateur qui a obtenu les points |

### Compte renvoyé par la découverte (`account`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `catalogsVisible` | booléen | Les deux | Si les catalogues sont visibles pour les élèves |
| `complianceLabelDefaultValueId` | entier | Les deux | ID de valeur par défaut défini pour l&#39;étiquette de conformité |
| `currencyCode` | chaîne | Administrateur | Code devise du compte. Les réponses des élèves ne renvoient pas cette valeur |
| `customDomain` | chaîne | Les deux | Domaine personnalisé du compte |
| `dateCreated` | chaîne | Les deux | Date de création du compte dans Adobe Learning Manager. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `disabledApps` | Définir | Les deux | Ensemble d’applications désactivées pour ce compte (par exemple : mobile) |
| `elthorLocation` | chaîne | Les deux | Emplacement de téléchargement de l’application de bureau Elthor |
| `enableAiCoach` | booléen | Gestion | Si cette option est activée, les filtres Virtual Coach seront visibles par les élèves |
| `enableCardIcons` | booléen | Les deux | Si les icônes de carte sont activées pour les élèves |
| `enableCreditDuration` | booléen | Les deux | Indique si la durée de crédit est activée pour le compte |
| `enableECommerce` | booléen | Les deux | Indique si le commerce électronique est activé |
| `enableEnhancedLp` | booléen | Les deux | Si les programmes d’apprentissage améliorés sont activés dans ce compte |
| `enableExternalLearning` | booléen | Les deux | Si l’apprentissage externe est activé pour le compte |
| `enableExternalSkills` | booléen | Les deux | Si les compétences externes sont activées |
| `enableLaunchMode` | booléen | Les deux | \[appliqué] Si le mode de lancement est activé |
| `enableModulePreview` | booléen | Les deux | Indique si l’aperçu du module est activé |
| `enableOffline` | booléen | Les deux | Activer les rapports hors ligne pour ce compte |
| `enableSidebar` | booléen | Les deux | Indique si la barre latérale est activée |
| `enableSocialAsHome` | booléen | Les deux | Indique si les réseaux sociaux sont la page de destination par défaut du compte |
| `enableSocialLearning` | booléen | Les deux | Si l’apprentissage par les réseaux sociaux est activé par l’administrateur ou non |
| `evcEnabled` | booléen | Gestion | Si cette option est activée, la fonctionnalité de canaux vidéo est disponible pour les élèves |
| `expireSubmissionDuration` | entier | Gestion | Nombre de jours après lequel les envois expireront |
| `exploreSkills` | booléen | Les deux | Activation ou non de l’exploration des compétences |
| `flexLPValidationsEnabled` | booléen | Les deux | Vérifie si les validations de programmes d’apprentissage flexibles, telles que la limite de places et l’échéance d’inscription, sont activées. |
| `gamificationEnabled` | booléen | Les deux | Si la ludification est activée pour le compte |
| `gradebookVisibleLearner` | booléen | Les deux | Indique si l’annuaire de notes est visible pour les élèves |
| `hasExternalLearningSubmissions` | booléen | Gestion | Si l’élève a déjà reçu des demandes d’apprentissage externes |
| `hideRetiredTrainings` | booléen | Les deux | Si les formations retirées sont masquées pour les élèves |
| `lastSyncedDateCreatedForMagento` | chaîne | Les deux | Date de création pour le Magento lors de la dernière synchronisation |
| `learnerLayout` | chaîne | Les deux | Type de mise en page de l’élève (classique, immersif) |
| `lmsBaseUrl` | chaîne | Les deux | URL de base pour le système de gestion de l’apprentissage |
| `locale` | chaîne | Les deux | Paramètres régionaux par défaut pour ce compte |
| `loginInBrowser` | booléen | Les deux | Application de la connexion utilisateur via un navigateur web dans l’application mobile |
| `loginUrl` | chaîne | Les deux | URL de connexion pour ce compte |
| `logoStyling` | chaîne | Les deux | Style de logo du compte spécifié |
| `logoUrl` | chaîne | Les deux | URL du logo pour ce compte |
| `moduleResetEnabled` | booléen | Les deux | Activer la réinitialisation de la progression du module pour ce compte |
| `multiItemCartEnabled` | booléen | Les deux | Si cette option est activée, l’élève peut ajouter plusieurs articles au panier et les acheter ensemble |
| `multienrollmentEnabled` | booléen | Les deux | Si l’inscription multiple est activée pour le compte |
| `name` | chaîne | Les deux | Nom du compte Adobe Learning Manager |
| `pageSetting` | chaîne | Les deux | Paramètre de page pour le type d’affichage |
| `personalizedPathEnabled` | booléen | Gestion | Si cette option est activée, les élèves peuvent créer et gérer des parcours d’apprentissage personnalisés |
| `recommendationAccountType` | chaîne | Les deux | Type de compte de recommandation (Général, CPE, LMS) |
| `reportingUserIdPreference` | chaîne | Les deux | Définit la préférence de rapport pour les identifiants utilisateur au niveau du compte, en indiquant si vous souhaitez utiliser user\_id, user\_uuid ou user\_email lors de l’appel API de rapport LMS |
| `shouldPreReqConsiderPassStatus` | booléen | Les deux | Indique si les critères d’achèvement doivent tenir compte du statut de réussite |
| `showComplianceLabel` | booléen | Les deux | Afficher ou non l&#39;étiquette de conformité |
| `showEffectiveness` | booléen | Les deux | Affiche l’efficacité des objets d’apprentissage |
| `showLoRatingInPlayer` | booléen | Les deux | Si l&#39;évaluation doit être affichée dans le lecteur |
| `showRating` | booléen | Les deux | Indique si les notations LO sont activées |
| `socialPostApprovalType` | chaîne | Les deux | Type d&#39;approbation de curation de contenu de publication sociale via. AUTO, MANUEL, AUCUN |
| `subdomain` | chaîne | Les deux | Sous-domaine pour ce compte |
| `themeData` | chaîne | Les deux | Données de l’URL du thème utilisées par ce compte |
| `timeZoneCode` | chaîne | Les deux | Code de fuseau horaire par défaut pour ce compte |
| `viewType` | chaîne | Les deux | types de vue d’élève |
| `accountTerminologies` | tableau | Les deux | Tableau d&#39;objets accountTerminology : terminologies utilisées dans un compte de l&#39;utilisateur |
| `contentLocales` | tableau | Les deux | Tableau d&#39;objets localizationMetadata : paramètres régionaux de contenu pris en charge pour ce compte |
| `extensions` | tableau | Les deux | \[imposée] Tableau d’objets nativeExtension : extensions natives configurées |
| `filterPanelSetting` | objet | Les deux | filterPanelSetting, objet : paramètres pour le panneau Filtre |
| `gamificationLevels` | tableau | Les deux | Tableau d’objets GamificationLevel : niveaux de ludification pour ce compte |
| `learnerHelpLinks` | tableau | Les deux | Tableau d&#39;objets helpLink : liens d&#39;aide de compte |
| `prlCriteria` | objet | Les deux | objet prlCriteria : indique si les critères PRL sont activés dans le compte |
| `templateResources` | objet | Les deux | \[appliqué] objet templateResources : champ d’injections personnalisé pour l’élève défini par l’administrateur pour le modèle |
| `timeZones` | tableau | Les deux | Tableau d&#39;objets timeZone : fuseaux horaires pris en charge pour ce compte |
| `uiLocales` | tableau | Les deux | Tableau d’objets localizationMetadata : paramètres régionaux de l’interface utilisateur pris en charge pour ce compte |

### Session de calendrier (`userCalendar`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `course` | chaîne | Gestion | \[OBSOLÈTE] Nom du cours de la session. Utiliser `courseName` |
| `courseInstanceName` | chaîne | Gestion | Nom de l’instance de cours de la session |
| `courseName` | chaîne | Gestion | Nom du cours de la session |
| `courseType` | chaîne | Gestion | Type de cours : EN LIGNE, F2F, FUSIONNÉ, VC ou ACTIVITÉ |
| `dateEnd` | chaîne | Gestion | Date de fin prévue de la session. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateStart` | chaîne | Gestion | Date de début prévue de la session. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `enrolled` | booléen | Gestion | Indique si l’élève est inscrit au cours contenant la session |
| `enrolledToCourseInstance` | booléen | Gestion | Indique si l’élève est inscrit à l’instance de cours qui contient la session |
| `instructorNames` | tableau | Gestion | Noms des instructeurs de la session. Applicable uniquement aux sessions VC. Les instructeurs peuvent être externes à Adobe Learning Manager |
| `location` | chaîne | Gestion | Emplacement de la session. Nom de l&#39;espace lorsque la gestion des espaces est disponible pour le compte |
| `month` | entier | Gestion | Mois civil au cours duquel la session se déroule |
| `quarter` | entier | Gestion | Le trimestre, en fonction de la date de début financier configurée dans les paramètres d’administration du compte |
| `sessionName` | chaîne | Gestion | Nom de la session |

| Relation | Cible/description |
| --- | --- |
| `containerLO` | learningObject : objet d’apprentissage contenant un autre objet d’apprentissage |
| `course` | learningObject : le cours de la session |
| `instructors` | utilisateur : les instructeurs de la session |
| `room` | salle : salle de la session. Renseigné lorsque la gestion des salles est activée pour le compte |

### Paramètre utilisateur (`userSetting`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `type` | chaîne | Gestion | Groupe de paramètres. `dnd` est le seul groupe renvoyé par les opérations |
| `dndSetting.blockDirectEmail` | booléen | Gestion | `true` bloque les e-mails directs et `false` les débloque |
| `dndSetting.blockDirectReportsEmail` | booléen | Gestion | `true` bloque les e-mails de rapport direct et `false` les débloque |
| `dndSetting.blockEscalationEmailToMgr` | booléen | Gestion | `true` bloque les courriers électroniques d&#39;escalade et `false` les débloque |
| `dndSetting.blockSkipLevelReportsEmail` | booléen | Gestion | `true` bloque les e-mails de rapport de niveau d&#39;ignorance et `false` les débloque |

La ressource `id` est l’ID utilisateur de l’élève suivi de `_setting`. Il n&#39;a pas de relations.

### Niveau de ressource (`learningObjectResourceGrade`)

| Attribut | Type | Disponible pour | Description |
| --- | --- | --- | --- |
| `completed` | booléen | Gestion | Indique si le grade est terminé pour la ressource objet d’apprentissage |
| `dateCompleted` | chaîne | Gestion | Date à laquelle l&#39;inscription de la ressource est terminée. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateStarted` | chaîne | Gestion | Date de début de l&#39;inscription des ressources. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateSuccess` | chaîne | Gestion | Date de réussite de l&#39;inscription de la ressource. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `duration` | Nombre | Gestion | Temps en secondes passé sur la ressource |
| `hasPassed` | booléen | Gestion | Si l&#39;inscription de la ressource est réussie |
| `highestScore` | Nombre | Gestion | Score le plus élevé atteint lors de l’inscription des ressources |
| `maxScore` | Nombre | Gestion | Score maximal pouvant être atteint dans l’inscription de ressources |
| `progressPercent` | entier | Gestion | Pourcentage de progression de l&#39;inscription des ressources |
| `score` | Nombre | Gestion | Score atteint lors de l’inscription des ressources |

| Relation | Cible/description |
| --- | --- |
| `loResource` | learningObjectResource : ressource d’objet d’apprentissage (module) du niveau |

### Notes d&#39;interprétation qui annulent les hypothèses non sécuritaires

- Un élève qui lit le profil d’une autre personne peut ne pas recevoir de champs personnels tels qu’une adresse e-mail, un ID unique, des rôles, des champs personnalisés, un profil ou un responsable. Les informations disponibles dépendent de l’appelant et de la vue de profil autorisée. Lisez les champs et les relations réellement renvoyés. La demande d’informations connexes n’autorise pas la divulgation publique.
- La clé de champ actif dans le modèle utilisateur public est **fields**. Envoyer `fields` et non `activeFields` dans une payload JSON. `fields` et `metadata` sont des structures distinctes et peuvent être régies par un compte.
- GET /user n&#39;a pas d&#39;ID de chemin et résout l&#39;appelant. Un chemin d&#39;accès ID sur le GET /users/{id} ne sélectionne pas « utilisateur actuel », sauf s&#39;il s&#39;agit en fait de l&#39;ID de l&#39;appelant.
- Les valeurs d&#39;état d&#39;inscription sont publiées en majuscules, par exemple ENROLLED, STARTED, COMPLETED, WAITING, PENDING\_APPROVAL et EXPIRED. Il ne s’agit pas du vocabulaire de filtre de recherche d’élève en minuscules.
- L&#39;inscription **lastAccessDate** désigne la dernière date à laquelle le contenu du cours est accessible, et non l&#39;horodatage de la vue de contenu la plus récente. Ne lui attribuez pas à nouveau les étiquettes « dernière connexion » ou « dernière activité ».
- progressPercent, score, hasPassed, state, les dates d&#39;achèvement et d&#39;autres champs d&#39;inscription lisibles similaires ne sont pas pris en charge par les écritures arbitraires via le PATCH d&#39;inscription documenté ici.
- userBadge.assertionUrl correspond à une assertion JSON et non à une image ou un PDF de badge baké. Lire modelType et la relation de modèle liée plutôt que de diviser l&#39;ID userBadge. Les champs d’expiration/assertion peuvent être absents.
- Les enregistrements d’intérêt pour les compétences ne peuvent pas avoir de compétence utilisateur acquise. pointsGagnés sur un userSkill n&#39;est pas le solde général de ludification de l&#39;utilisateur ; ce sont les crédits gagnés pour la compétence. userSkill.dateAchived peut être absent lorsqu’un enregistrement d’intérêt/de progression n’est pas devenu une compétence acquise.
- Les messages de notification peuvent contenir des espaces réservés indexés (#idX, #typeX, #nameX) liés à modelIds/modelTypes/modelNames. Conserver la correspondance et échapper le texte rendu/les liens ; ne pas rendre le texte de notification non approuvé comme HTML exécutable.
- Une ressource de compte renvoyée lors de la détection est une métadonnée de compte et non la preuve d’une nouvelle connexion, d’un rôle d’utilisateur, d’un consentement ou de l’accès à chaque enregistrement d’utilisateur. Traitez les associations de comptes comme sensibles et vérifiez le contexte du compte authentifié par la suite.
- Certaines descriptions publiées sont génériques. Utilisez le contexte de ressource pour interpréter un champ plutôt que de compter sur un seul nom dans sa description.
- Les champs marqués comme \[appliqués] dans la référence sont exclus de la réponse, sauf si vous les demandez avec le paramètre de requête `enforcedFields`, par exemple `enforcedFields[learningObjectInstanceEnrollment]=progressPercent` (une liste de noms de champs séparés par des virgules pour un type de ressource). Certains champs balisés sont toujours renvoyés sans être demandés. Par conséquent, traitez-les comme facultatifs. Elles peuvent également être indisponibles, dépendantes d’une fonctionnalité ou uniquement liées plutôt que des ressources entièrement incluses. Aucun analyseur ne doit supposer que toutes les ressources associées sont renseignées à chaque réponse.
- La table de modèle externalGamificationPoint ne modifie pas le **corps de requête plat** du point de terminaison. Ne l&#39;enchaînez pas simplement parce que la liste de champs affiche un modèle de ressource.

## Point de terminaison 1

**GET /utilisateur**

Lire le profil utilisateur de l’appelant authentifié. Il s’agit de l’appel d’amorçage préféré pour déterminer la relation ID utilisateur/compte réelle associée au jeton actuel.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec l’utilisateur, telles que `manager` et `account` |

### Comportement et dépendances

Il n’y a pas de sélecteur de requête ID cible ou ID utilisateur. Les deux rôles peuvent demander des relations utilisateur prises en charge telles que responsable et compte. Un même être humain peut avoir différents ID utilisateur ou contextes de compte d’un compte à l’autre ; n’identifiez pas l’appelant uniquement par un e-mail fourni par le navigateur.

**Réussite :** une ressource utilisateur sous données, plus les ressources incluses lorsqu&#39;elles sont demandées et disponibles. Utilisez cette identité renvoyée pour les appels ultérieurs de l’élève lui-même. Ne mettez pas en équation le fait de détenir un rôle d&#39;administrateur dans le tableau de rôles retourné avec la demande actuelle ayant une autorisation OAuth administrative.

**Échecs/avertissements :** jeton non valide/portée effective, inclusion non valide/profonde, contexte régional/de compte incorrect, enregistrements associés non disponibles. Conserver les données de profil personnel privées ; les modifications de profil/rôle mises en cache doivent être revalidées en fonction de l’application.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur d’intégration de confirmer les autorisations de l’application et à l’administrateur de confirmer l’utilisateur et le compte connectés.
3. Aucune modification du contenu de l’auteur n’est nécessaire pour une erreur de profil personnel ou de jeton.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 2

**GET /userGroups/{userGroupId}/users**

Récupérez les membres d&#39;un groupe d&#39;utilisateurs valide. Cette direction de la relation est réservée aux administrateurs uniquement ; elle est différente de la question de savoir à quels groupes appartient un élève.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Administrateur | Ressources associées à retourner avec chaque utilisateur, telles que `manager` |
| `userGroupId` | chemin/chaîne | Obligatoire | Administrateur | ID du groupe d&#39;utilisateurs dont les utilisateurs doivent être récupérés |
| `page[offset]` | requête/entier | Facultatif ; `0` | Administrateur | Index de début des enregistrements à afficher dans la page |
| `page[limit]` | requête/entier | Facultatif ; `10` | Administrateur | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `sort` | requête/chaîne | Facultatif ; `"id"` | Administrateur | Type de tri à appliquer aux résultats. Autorisé : `id`, `-id` |

### Comportement et dépendances

- userGroupId doit identifier un groupe valide dans le compte autorisé. L’API rejette un groupe non valide avec BAD\_REQUEST et « userGroupId non valide ».
- La pagination de décalage est publiée. Le tri par défaut est id ; utilisez id ou -id. Les tris de noms hérités peuvent être rejetés lorsque la compatibilité du compte n’est pas activée.
- Les demandes Include utilisent les relations du modèle utilisateur, pas une relation utilisateur fictive dans cette liste d&#39;utilisateurs.
- Les populations de profils statiques/personnalisés, dérivés de règles et externes peuvent affecter l&#39;appartenance. Une lecture de groupe réussie n’est pas une affectation d’inscription et ne modifie pas le partage de catalogue.

**Réussite :** une liste de ressources utilisateur. **Échecs typiques :** rôle d&#39;élève, ID de groupe manquant/non valide, valeurs de page incorrectes, erreurs d&#39;inclusion, tri obsolète/non valide. Aucun curseur n’est publié pour ce point de terminaison.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer le groupe et ses membres dans l’interface utilisateur d’administration. Utilisez l’ID de groupe renvoyé pour ce compte.
3. Aucun changement d’auteur n’est nécessaire pour les erreurs d’identité de groupe, d’appartenance ou de pagination.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 3

**GET /users**

Répertoriez les utilisateurs du compte dans le contexte de répertoire/ludification autorisé de l’appelant effectif. Une réponse de l’élève n’est pas une exportation de répertoire d’administration complète.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | 500 rph |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec chaque utilisateur, telles que `manager` et `account` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de départ des enregistrements à afficher dans la page. Sous réserve d&#39;un plafond compensatoire (voir ci-dessous) |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `page[cursor]` | requête/chaîne | Facultatif | Les deux | Curseur renvoyé par la page précédente. Utilisé par les administrateurs avec `sort=id` ou `sort=-id` |
| `sort` | requête/chaîne | Facultatif ; `"id"` | Les deux | Type de tri à appliquer aux résultats. Autorisé : `id`, `-id` |
| `filter` | requête/chaîne | Facultatif | Les deux | Choisissez `gamification` pour récupérer 10 utilisateurs autour de l&#39;utilisateur spécifié par `userId`. Choisissez `gamificationAll` pour récupérer tous les utilisateurs de la portée de l’élève actuel. Autorisé : `gamification`, `gamificationAll` |
| `userId` | requête/chaîne | Facultatif | Les deux | ID de l’utilisateur autour duquel récupérer les utilisateurs liés avec la ludification, sous réserve des autorisations. Ce champ fonctionne uniquement si `gamification` est sélectionné dans le paramètre `filter` |
| `ids` | requête/tableau | Facultatif | Les deux (ID utilisateur) ; Administrateur (`email:` et `uuid:` formulaires) | Identifiants utilisateur séparés par des virgules. Un élève ou un administrateur peut envoyer des ID utilisateur. Dans le contexte de l&#39;administrateur, chaque valeur peut également être `email:<email address>` (par exemple `email:jordan.lee@example.com`) ou `uuid:<user unique ID>` (par exemple `uuid:emp102029`), et des valeurs de différentes formes peuvent être combinées dans une seule demande. Un jeton d&#39;élève ne peut pas utiliser les formulaires `email:` ou `uuid:`. Les valeurs `uuid:` sont utilisées uniquement lorsque le compte est activé pour les UUID. Dans un compte qui ne l&#39;est pas, les valeurs `uuid:` sont supprimées de la recherche et la réponse inclut un avertissement avec le titre `Failed to load some resources` dans ses informations `meta` ; elles ne sont pas signalées comme des ID non valides. Impossible d&#39;utiliser `filter` et `userId` avec ce champ. `page[offset]` et `page[limit]` ne sont pas honorés lorsque ce champ est fourni. Maximum 10 valeurs |

### Règles de filtrage et visibilité

| Formulaire de requête | Signification/restriction |
| --- | --- |
| Aucun filtre | Liste ordinaire des utilisateurs visibles dans le compte/rôle actuel |
| filter=gamification | Quartier/contexte de ludification autour d’un utilisateur ; l’ensemble/l’ordre/la pagination renvoyé n’est pas un sous-ensemble de répertoire générique |
| filter=gamificationAll | Contexte de l’élève uniquement, bien qu’il apparaisse dans la liste des champs d’administration |
| userId=`<id>` | Autorisé uniquement avec un filtre de ludification ; il ne s’agit pas d’un sélecteur ordinaire « Rechercher un utilisateur » |
| ids=\&lt;10 valeurs maximum> | Recherche directe par lot par ID utilisateur ; les administrateurs peuvent également utiliser `email:<email>` ou `uuid:<unique ID>` (le formulaire `uuid:` nécessite un compte UUID). Ne peut pas être combiné avec un ID utilisateur ou un filtre dans l’API |
| filter=gamificationAll plus userId | Rejeté |

Pour les élèves, l’API considère si la découverte de répertoire est disponible via la ludification/fonctionnalité de réseaux sociaux et la population d’utilisateurs de l’élève. La visibilité des utilisateurs externes peut être limitée par le profil d’inscription. Ne le simplifiez pas en disant « l’élève peut lire tout le monde » ou « l’élève ne peut voir que soi-même ». Une liste vide réussie peut être un résultat de visibilité intentionnel, et non un jeton incorrect. L&#39;exception de visibilité auteur/instructeur s&#39;applique à `GET /users/{id}` et non à cette liste.

Lorsque le profil d’un autre utilisateur est visible par un élève, les champs sensibles peuvent toujours être supprimés. La confidentialité de la ludification et les paramètres de portée peuvent modifier davantage la population visible du tableau. Ne déduisez pas les utilisateurs confidentiels des différences de comptage et ne republiez pas une liste étendue en tant que tableau des scores publics globaux.

### Pagination, tri et réponses

- Page **Élèves** avec décalage uniquement ; aucun curseur n&#39;est utilisé pour les élèves.
- Les **administrateurs** peuvent paginer avec un curseur uniquement lorsque `sort` est `id` ou `-id` et que `ids` n&#39;est pas fourni. Sinon, utilisez offset.
- **Décalage maximal :** le décalage maximal par défaut est de 500 et un compte peut avoir une valeur différente. Un décalage supérieur renvoie `BAD_REQUEST` avec le message « La valeur de décalage de page prise en charge est N ». La vérification s&#39;applique également lorsque `ids` est fourni.
- **Tri :** les valeurs de tri actuelles sont `id` et `-id`. `name` et `-name` sont rejetés, sauf si le tri des noms hérités est activé pour le compte.
- Les chemins de ludification peuvent avoir leur propre ordre basé sur des points et les combinaisons décalage/filtre non prises en charge peuvent apparaître sous la forme d’avertissements de métadonnées plutôt que sous la forme d’une réponse propre réservée aux ressources.

**Réussite :** tableau de données utilisateur, ressources incluses facultatives et liens/métadonnées. Comparez les identifiants renvoyés avec ceux que vous avez demandés ; les identifiants directs ne renoncent pas aux vérifications de confidentialité. **Échecs :** ID plus userId/filtre, gamificationAll sous l’administrateur, userId sans filtre, nombre de décalages/limites/ID excessif, tri/inclusion non valide, rôle insuffisant ou utilisateurs non disponibles.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer la population d’utilisateurs, le profil externe, le cas échéant, et les paramètres de ludification/visibilité sur les réseaux sociaux.
3. Pour un profil d’auteur de cours, vérifiez que le cours associé est disponible pour l’élève ; n’exposez pas les champs de pairs masqués.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Rechercher un utilisateur par ID unique (l&#39;élément `:` est codé en tant que `%3A`) :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Recherchez deux utilisateurs par adresse e-mail (les valeurs sont séparées par une virgule, codées en `%2C`, et `@` est codée en `%40`) :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Recherchez des utilisateurs avec une combinaison d’un ID utilisateur, d’une adresse e-mail et d’un ID unique dans une demande :

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 4

**POST /users**

Créez un utilisateur interne. Il s’agit d’une écriture de provisionnement administratif, et non d’une auto-inscription anonyme, d’une importation CSV en bloc ou d’une inscription de profil externe.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

Aucun chemin d’accès ni paramètre de requête ; envoyez le corps JSON ci-dessous.

### Champs de payload obligatoires et facultatifs

| Lieu | Exigence | Signification |
| --- | --- | --- |
| data | Objet requis | Enveloppe JSON:API-style |
| data.type | Obligatoire ; utilisateur | Sélectionne le modèle utilisateur |
| data.id | Doit être absent | L’API attribue l’ID utilisateur ; le préremplissage est rejeté |
| data.attributes.email | Obligatoire | E-mail d’utilisateur unique et valide ; la stratégie d’identité et les utilisateurs existants peuvent provoquer des collisions. Toujours l’envoyer : un e-mail vide est rejeté avec le message « L’adresse e-mail de l’utilisateur n’est pas valide ». |
| data.attributes.name | Obligatoire | Nom d’affichage de l’utilisateur |
| data.attributes.userType | Obligatoire ; **INTERNE** (majuscule) | EXTERNAL est rejeté. Une valeur dans une autre casse de lettre, telle que `Internal`, est également rejetée avec HTTP 400 et le message « UserType doit être INTERNAL uniquement. » Les réponses renvoient `Internal` |
| data.attributes.state | Ignorer pour ACTIVE par défaut, ou fournir ACTIVE | Les nouveaux utilisateurs sont limités à ACTIVE par cette API |
| Profil/champs/métadonnées et relation de responsable pris en charge | Dépendant du compte/workflow | Les champs actifs obligatoires supplémentaires, la politique d’identifiant, la validité du responsable et la propriété par le système responsable de ces détails s’appliquent toujours |

La référence API de base publiée appelle trois attributs obligatoires : email, name, userType. Ne décrivez pas ce minimum comme une garantie que chaque compte acceptera un utilisateur sans ses champs actifs obligatoires/sa politique d’identifiant ou de connecteur unique. Le workflow d’intégration/d’enregistrement/d’e-mail de bienvenue de l’interface utilisateur n’est pas identique à la validation de base de l’API ; la réussite de la création seule ne suffit pas à prouver que la personne a terminé l’authentification, la vérification de l’e-mail ou toutes les étapes d’enregistrement.

**Réussite :** l&#39;API retourne une ressource utilisateur (normalement HTTP 200 ici, et non un universal 201 présumé). Conservez l’ID renvoyé. Ne supposez pas qu’une demande affecte automatiquement des rôles d’administrateur arbitraires ou inscrit l’utilisateur dans le contenu.

**Problèmes courants :** valeurs requises manquantes, adresse e-mail non valide, adresse e-mail existante ou ID unique, `EXTERNAL` au lieu de `INTERNAL`, ID fourni par l&#39;appelant ou valeurs de profil non prises en charge. Un e-mail en double, un ID unique en double ou des caractères non valides dans les champs actifs renvoient tous HTTP 400 `ERROR_GENERIC` avec le même message : « L’ID de messagerie ou l’UUID existe déjà ou des caractères non valides dans les champs actifs. ». Il est donc préférable de vérifier chacune de ces causes. Demandez à l’administrateur de confirmer le profil prévu et les champs obligatoires. Les conflits d’identité renvoient HTTP 400 et non HTTP 409.

**Sécurité des tentatives :** il ne s&#39;agit pas d&#39;une demande de création ou de mise à jour documentée qui peut être répétée en toute sécurité. Les rôles sont attachés dans une deuxième étape après la création de l’utilisateur, de sorte qu’une demande qui échoue en retard peut laisser un utilisateur qui existe sans les rôles prévus. Après un dépassement de délai ou un échec tardif, déterminez si l’utilisateur existe déjà via un workflow de recherche/exportation pris en charge autorisé avant d’émettre une autre création. N’utilisez pas le point d’entrée de découverte de compte comme substitut à l’autorisation utilisateur ou à une logique complète de résolution de doublons.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de cocher Utilisateurs > Interne, adresse e-mail/ID unique existant, champs actifs requis et propriétaire du profil.
3. Aucune modification du contenu de l’auteur n’est nécessaire. Vérifiez si l’utilisateur a déjà été créé avant de réessayer.

### Exemples

#### Création d’un utilisateur de test interne

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Remplacez l’exemple d’adresse e-mail par une adresse e-mail unique que vous contrôlez. Si **Administrateur > Utilisateurs** nécessite des champs actifs, un identifiant unique ou un responsable, utilisez les valeurs du compte. N’ajoutez pas d’ID utilisateur au corps.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**Vérifier le résultat :** Vérifiez la réponse pour le nouvel ID utilisateur. Utilisez-le pour des tests ultérieurs.

## Point de terminaison 5

**GET /users/{email}/accounts**

Découvrez les comptes ALM associés à une adresse e-mail. Il s’agit de la découverte de métadonnées lors de la sélection d’un compte, et non d’une connexion utilisateur, d’une opération de création de compte ou d’une recherche d’utilisateur administratif.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Aucune portée spécifique au rôle (la référence API indique qu’aucune vérification d’authentification n’est requise) | 15 tr/min |
| Administrateur | Aucune portée spécifique au rôle (la référence API indique qu’aucune vérification d’authentification n’est requise) | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `email` | chemin/chaîne | Obligatoire | Les deux | Adresse e-mail de l’utilisateur pour lequel les comptes sont demandés |
| `onlyActive` | query/boolean | Facultatif ; `true` | Les deux | Comptes actifs uniquement |
| `socialEnabledAccounts` | query/boolean | Facultatif ; `false` | Les deux | Comptes activés pour les réseaux sociaux |

### Limite d’authentification et de confidentialité

La référence API indique que cette opération ne nécessite pas de vérification d’authentification et elle déclare aucune portée. Néanmoins, appliquez vos propres contrôles de passerelle et de réseau et utilisez la recherche de compte uniquement dans le cadre du workflow de sélection de compte pris en charge pour votre application. L’exemple ci-dessous est envoyé sans en-tête d’autorisation ; ajoutez-en un uniquement si votre passerelle en a besoin. Une association de compte renvoyée n’est pas une connexion ou une autorisation pour lire le profil de cette personne. Protect de la recherche à partir de l’énumération d’e-mails.

Codez l’e-mail en tant que segment de chemin d’accès unique : codez `+` en tant que `%2B` et `@` en tant que `%40`, et conservez les autres caractères valides. `onlyActive` est défini par défaut sur true ; `socialEnabledAccounts` est défini par défaut sur false. Les filtres sélectionnent les associations/capacités de compte renvoyées, et non si l’adresse e-mail a consenti à la divulgation des données.

**Réussite :** une liste de ressources de compte. Une personne peut avoir plusieurs associations ; ne choisissez pas le premier compte et n’utilisez pas le même ID utilisateur sur tous les comptes. Rétablissez le contexte de l’utilisateur/du compte authentifié après la sélection via le flux de connexion/OAuth pris en charge.

**Échecs/avertissements :** e-mail mal formé ou codé de manière incorrecte, valeurs de demande non prises en charge, restrictions de passerelle, back-end non disponible et résultats d&#39;association vides. N’assumez pas une garantie 404 ou d’existence de courrier électronique. Protect par rapport à l’énumération compte/e-mail, évitez de consigner inutilement les URL contenant des e-mails et ne divulguez que les informations minimales de sélection de compte.

Terminez le flux de connexion pris en charge avant de demander des informations spécifiques à l’utilisateur.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’association de compte et l’adresse e-mail prévues, et utilisez le workflow de sélection/connexion au compte pris en charge.
3. Aucun changement d’auteur n’est nécessaire. Une association de compte n’établit pas d’utilisateur connecté.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 6

**DELETE /users/{id}**

Supprimez l’utilisateur ALM identifié tout au long du cycle de vie administratif. Considérez-le comme un changement destructif d’utilisateur de compte avec des implications d’inscription, de création de rapports et d’identité en aval.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur à supprimer, sous réserve des autorisations |

### Comportement et mesures de protection

- Ciblez l’ID renvoyé par ALM dans le compte correct ; ne mappez pas un e-mail à un ID de compte croisé mis en cache arbitraire.
- Aucun corps JSON ni indicateur de mode de suppression/purge n’est publié ici.
- Une suppression réussie de l&#39;utilisateur retourne **HTTP 204 Aucun contenu**. Acceptez le statut Réussite sans essayer d’analyser un corps vide en tant que fichier JSON.
- La suppression est une suppression logicielle. Un utilisateur supprimé ne peut plus être mis à jour ou inscrit via l’API.
- Ce point de terminaison n&#39;est **pas une purge irréversible de la confidentialité** documentée, ni une suppression de l&#39;Adobe ID de la personne, ni la preuve que toutes les données d&#39;apprentissage/de rapport historiques disparaissent. La purge est une étape d’administrateur distincte. Utilisez les workflows de rétention et de purge pris en charge si nécessaire.
- Coordonnez-vous avec le propriétaire de l’identité/des RH/du connecteur en amont afin qu’une synchronisation ultérieure ne recrée pas ou ne modifie pas de manière inattendue l’utilisateur du compte supprimé. Confirmez les exigences de rétention et d’audit avant l’exécution.

**Problèmes courants :** autorisations incorrectes, stratégie de compte qui empêche l&#39;action, utilisateur qui détient le rôle de responsable (rejeté avec `INCORRECT_FIELD_VALUE` « Le responsable ne peut pas être supprimé »), ou utilisateur inconnu (HTTP 400 « L&#39;utilisateur est introuvable. »). Les deux dernières ne sont pas temporaires, alors ne les essayez pas de nouveau sans changer de nom. Si le résultat d’une demande est incertain, demandez à l’administrateur de vérifier le statut actuel de l’utilisateur avant de réessayer. Utilisez le processus de rétention/purge administratif pris en charge pour les exigences d’effacement permanent.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer la bonne personne dans Utilisateurs et de coordonner la suppression prévue avec tout système d’identité connecté.
3. Aucune modification du contenu de l’auteur n’est nécessaire. La suppression de l’utilisateur est distincte de la purge irréversible.

### Exemples

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 7

**GET /users/{id}**

Lire un utilisateur spécifique par ID. Malgré le résumé générique faisant référence à l’« utilisateur actuel », le chemin d’accès identifie une cible explicite ; GET /user est l’opération de profil personnel non ambiguë.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | 500 rph |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec l’utilisateur, telles que `manager` et `account` |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont les données sont demandées, sous réserve des autorisations |

### Rôle et visibilité des champs

Les lectures administrateur fonctionnent dans le compte autorisé. Les lectures par les élèves d’un autre utilisateur sont limitées par les règles de découverte des utilisateurs/visibilité des pairs, y compris l’auteur/instructeur concerné, le remplissage interne/externe et la logique du profil d’inscription. Un ID connu n’accorde pas l’accès.

Lorsqu’un rôle non administrateur lit le profil d’un autre utilisateur, ces champs sont supprimés : `email`, `userUniqueId`, `timeZoneCode`, `uiLocale`, `contentLocale`, `userType`, `roles`, `fields`, `metadata`, `profile`, `lastLoginDate` et `manager`. La relation `account` n&#39;est pas supprimée. Le même modèle utilisateur général s’affiche dans les deux vues de rôle de la référence d’API. Ne supposez donc pas que ces champs sont présents simplement parce que la ressource utilisateur elle-même est visible.

**Réussite :** une ressource utilisateur sous les données et les ressources incluses autorisées. **Échecs/avertissements :** compte/région incorrect, utilisateur non disponible ou invisible, inclusions non valides, portée non prise en charge et données associées partiellement indisponibles. Les ressources manquantes/invisibles peuvent être signalées avec HTTP 400 plutôt qu&#39;avec un 404 uniforme ; utilisez le corps et l&#39;état de l&#39;erreur réels.

N’utilisez pas de champs inclus ou sélectionnés comme moyen de contourner la confidentialité des pairs. Les clés de cache doivent inclure le contexte authentifié, et pas seulement l&#39;ID utilisateur cible.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer le profil cible et la visibilité prévue. Les lectures d&#39;un collègue par un élève peuvent omettre des champs personnels.
3. Aucune modification du contenu de l’auteur n’est normalement nécessaire ; utilisez les informations de profil autorisées.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 8

**PATCH /users/{id}**

Modifiez un utilisateur existant avec des autorisations de champ spécifiques au rôle. La payload est une ressource utilisateur JSON:API-style, et non un objet plat ni un tableau d&#39;opérations de correctifs JSON.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 10 tr/min |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur à modifier, sous réserve des autorisations |

### Charges utiles et vérifications d’identité requises

| Champ | Règle |
| --- | --- |
| data.type | l&#39;interface |
| data.id | Obligatoire ; doit correspondre exactement à l’ID de chemin |
| data.attributes | Uniquement les modifications prises en charge prévues |
| attributes.email, lorsqu’il est non vide | Validation de l’e-mail réussie ; la possibilité de modification des élèves est toujours restreinte |
| relations.manager, si autorisé/pris en charge | Un identifiant de ressource utilisateur, et non un nom d&#39;affichage de responsable |

**`state`n&#39;est jamais appliqué par cette opération.** Une valeur `state` dans le corps est ignorée pour les deux rôles. Le PATCH ne peut donc pas activer, suspendre ou désactiver un utilisateur. La seule protection est qu&#39;un utilisateur supprimé ne peut pas être mis à jour (HTTP 400 `OBJECT_DOESNT_EXIST` « L&#39;utilisateur supprimé ne peut pas être mis à jour. »). N’utilisez pas PATCH pour modifier le cycle de vie.

### Champs modifiables Élève et Administrateur

Le PATCH d&#39;administration n&#39;est **pas un sur-ensemble** du PATCH de l&#39;élève. Chaque rôle peut modifier un ensemble différent de champs.

| Contexte | Comportement |
| --- | --- |
| L’ID du parcours d’élève n’est pas automatique | Refusé avec HTTP 401 `UNAUTHORIZED_ACCESS`, « L&#39;utilisateur connecté n&#39;est pas l&#39;utilisateur demandé ! » |
| Préférences de base de l’élève | Les élèves peuvent mettre à jour bio, uiLocale, contentLocale, timeZoneCode, enrollOnClick et preferencesResolution sur leurs propres profils |
| Champs d’élève/métadonnées | Conditionnel au comportement de mise à jour automatique pris en charge par le compte ; peut être traité de manière asynchrone. Ne promettez pas que tous les champs actifs sont modifiables par l’élève |
| Nom/adresse e-mail/rôles/responsable/état de l’élève et autres champs lus | L’exemple général dans la référence de l’API n’est pas une liste de champs approuvés ; ne promettez pas qu’ils sont modifiables via le PATCH de l’élève |
| Administrateur | Peut définir **nom**, **adresse e-mail**, **profil**, **résolution préférée**, **enrollOnClick**, **userUniqueId** (ignoré en mode silencieux lorsque la fonctionnalité d’ID unique est désactivée), **champs** (uniquement les champs activés pour le compte, sinon `INCORRECT_FIELD_VALUE` ; les valeurs sont fusionnées par champ), **métadonnées** (remplace le mappage complet), **gestionnaire** (le responsable doit exister) supprimé et ne doit pas être l’utilisateur ; il ne peut pas être modifié pour les utilisateurs auto-inscrits, enregistrés en externe ou racine) et les **rôles** (voir le paragraphe ci-dessous). Le PATCH administrateur ignore bio, uiLocale, contentLocale, timeZoneCode, avatarUrl, userType et state, et un attribut ignoré ne provoque pas d’erreur |

**Rôles dans une demande.** Utilisez les noms de rôle `Admin`, `Author` et `Integration Admin` (la casse des lettres n&#39;est pas significative). Les étiquettes `Administrator` et `Integration Administrator` qui apparaissent dans les réponses ne sont pas acceptées dans une demande : elles renvoient HTTP 400 avec le titre `Incorrect field value` et le message « Certains rôles n&#39;existent pas et ne peuvent pas être définis ». Une liste `roles` non vide **remplace** l&#39;ensemble de ces trois rôles. Par conséquent, un rôle que l&#39;utilisateur détient et que vous laissez en dehors de la liste est supprimé. L&#39;envoi de `Learner` n&#39;a aucun effet. L&#39;ajout de `Manager` renvoie HTTP 400 avec le message « Impossible d&#39;ajouter le rôle de responsable à partir du champ de rôles. », et `Instructor` ne peut pas non plus être ajouté via ce champ. L’administrateur peut être accordé ou révoqué pour les utilisateurs internes uniquement. Lisez toujours d’abord les rôles actuels de l’utilisateur et envoyez la liste complète que vous souhaitez conserver.

Le fait de laisser un champ en dehors ou de le définir sur `null` ne l&#39;efface pas nécessairement. Après avoir mis à jour une préférence ou un champ actif, lisez à nouveau le profil pour confirmer la nouvelle valeur. Les modifications apportées aux champs actifs peuvent prendre du temps à s’afficher.

**Réussite :** une ressource utilisateur ; vérifiez les valeurs d&#39;écriture souhaitées via une lecture autorisée appropriée. **Échecs :** corps/données/id manquant, incompatibilité d&#39;ID corps/chemin d&#39;accès, e-mail/types/relations non valide, identité d&#39;élève incorrecte, collisions ou champs actifs non valides, portée insuffisante, validation en amont ou rechargement de réponse en échec après modification. Si le rechargement échoue après une écriture, relisez l’utilisateur au lieu de soumettre à nouveau un changement d’identité à l’aveugle. Une adresse e-mail ou un ID unique en double, ou des caractères non valides dans un champ actif, renvoient HTTP 400 `ERROR_GENERIC` avec le message « L’ID de messagerie ou l’UUID existe déjà ou des caractères non valides dans les champs actifs ».

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de vérifier Modifier le profil, l’état du compte, les champs obligatoires et le système qui gère les valeurs.
3. Aucun changement d’auteur n’est nécessaire. Confirmez le résultat de la mise à jour avant de reproduire une modification de profil.

### Exemples

#### Mise à jour de votre profil d’élève test

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:write`. Exécutez `GET /user` avec un accès en lecture à l&#39;élève pour le même élève connecté. Remplacez `48213` dans le chemin d&#39;accès et `data.id` par l&#39;ID de cet appel.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**Vérifiez le résultat :** lisez à nouveau le profil de l’élève pour confirmer la bio.

#### Mise à jour d’un champ défini par le compte sur un utilisateur test

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Utilisez un utilisateur test. Demandez à l&#39;administrateur quels champs actifs sont activés dans **Administrateur > Utilisateurs** et quelles valeurs il accepte. Remplacez `48213` aux deux endroits par l&#39;ID de l&#39;utilisateur de test, et remplacez `<enabledFieldName>` et `<value>` par un nom de champ activé et une valeur autorisée. Un champ qui n&#39;est pas activé pour le compte renvoie `INCORRECT_FIELD_VALUE`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**Vérifiez le résultat :** lisez à nouveau l&#39;utilisateur avec `GET /users/{id}` pour confirmer la valeur du champ. Les modifications apportées aux champs actifs peuvent prendre du temps à s’afficher.

## Point de terminaison 9

**GET /users/{id}/enrollments**

Répertoriez les inscriptions learning-object-instance d&#39;un utilisateur spécifié à l&#39;aide d&#39;une lecture administrative. Un jeton d’élève ne peut pas utiliser ce point de terminaison même lorsque l’ID de chemin est le sien.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:read | 500 rph |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Administrateur | Ressources associées à retourner avec chaque inscription, telles que `learningObject` et `loInstance` |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur dont les inscriptions sont demandées, sous réserve des autorisations |
| `page[cursor]` | requête/chaîne | Facultatif | Administrateur | Curseur renvoyé par la page précédente |
| `page[limit]` | requête/entier | Facultatif ; `10` | Administrateur | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `filter.loTypes` | requête/tableau | Facultatif ; `"course"` | Administrateur | Filtre basé sur le type d’objet d’apprentissage. Autorisé : `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.states` | requête/chaîne | Facultatif | Administrateur | Sélectionnez Actif pour obtenir uniquement les inscriptions actives. Autorisé : `active` |
| `sort` | requête/chaîne | Facultatif ; `"dateEnrolled"` | Administrateur | Type de tri à appliquer aux résultats. Autorisé : `dateEnrolled`, `-dateEnrolled` |

### Filtres et sémantique des résultats

- filter.loTypes est défini par défaut sur **cours**, mais pas tous les types d&#39;apprentissage inscrits. Demandez explicitement un cours, un programme d’apprentissage, une certification ou une assistance à la tâche lorsque cela correspond au périmètre de reporting prévu.
- La valeur filter.states publiée est **active**. Il ne s&#39;agit pas d&#39;un filtre général qui accepte chaque état de réponse d&#39;inscription tel que COMPLETED ou STARTED. Il réduit uniquement les inscriptions aux cours.
- sort prend en charge dateEnrolled et -dateEnrolled ; la valeur par défaut est ascendante. Ce tri est distinct du tri badge/date de réussite des compétences.
- La suite de curseur doit conserver le même utilisateur, les mêmes types d’objet d’apprentissage, les mêmes filtres, inclure et trier. Il ne s’agit pas d’un flux d’inscription incrémentiel durable.
- learningObject et loInstance sont des inclusions utiles pour les libellés de rapport/le contexte d’instance. La ressource d&#39;inscription peut exposer la liaison de progression et de grade ; cela n&#39;autorise pas les écritures arbitraires dans ces champs.

**Éléments omis par défaut dans la liste.** La liste affiche les propres inscriptions directes d’un utilisateur. Cela n’inclut pas les cours que l’utilisateur suit uniquement dans le cadre d’un programme d’apprentissage ou d’une inscription à une certification, ni les programmes d’apprentissage imbriqués dans un autre programme d’apprentissage. Les inscriptions supplémentaires qu&#39;un utilisateur a dans d&#39;autres instances du même cours (créé avec `allowMultiEnrollment=true`) ne font pas partie de cette liste par défaut. Conservez les ID d&#39;inscription renvoyés lorsque vous les créez et lisez chacun d&#39;eux par ID (voir Inscriptions multiples à un cours sous Point de terminaison 10). Les lignes d’assistance à la tâche sont générées par l’API : elles affichent toujours COMPLÉTÉ, 100 % de progression et réussi. L&#39;inscription `state` peut également être `OTHER` pour un état qui n&#39;a pas de valeur répertoriée.

**Réussite :** tableau learningObjectInstanceEnenrollment, ressources incluses facultatives et métadonnées/liens de continuation. Ne réduisez pas les inscriptions à plusieurs instances en une seule ligne uniquement par ID d’objet d’apprentissage. **Échecs :** portée de l&#39;élève, utilisateur cible non disponible, valeurs/page/inclusion autorisées non valides, compte incorrect et erreurs de chargement/visibilité. Un ensemble vide réussi ne prouve pas que l’utilisateur ne dispose d’aucun historique d’apprentissage en dehors de la portée de type/état demandée.

Utilisez uniquement les paramètres publiés dans ce guide, sauf s’ils sont pris en charge séparément.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’élève et le cours ou l’instance de programme d’apprentissage prévu, et à l’auteur de confirmer la disponibilité du contenu/de l’instance.
3. Vérifiez les types d’objets d’apprentissage demandés ; course est l’option par défaut.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 10

**POST /users/{id}/enrollments**

Inscription administrative de l’utilisateur cible dans une instance d’objet d’apprentissage. Cette opération n&#39;est pas le workflow d&#39;auto-inscription d&#39;élève documenté séparément.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur à inscrire, sous réserve des autorisations |
| `loId` | requête/chaîne | Obligatoire | Administrateur | ID de l’objet d’apprentissage, soumis aux autorisations |
| `loInstanceId` | requête/chaîne | Obligatoire | Administrateur | ID de l’instance de l’objet d’apprentissage |
| `allowMultiEnrollment` | query/boolean | Obligatoire | Administrateur | Indique si une inscription supplémentaire est autorisée en cas d’inscription multiple. False par défaut. Envoyez-le explicitement |

### Forme de requête obligatoire

| Entrée | Règle |
| --- | --- |
| ID du chemin d’accès | ID utilisateur ALM cible |
| LogoId de requête | ID LO public requis |
| Query loInstanceId | Instance obligatoire appartenant à cet objet d&#39;apprentissage |
| Query allowMultiEnenrollment | Publié selon les besoins avec la valeur par défaut false ; à envoyer explicitement. Elle s’applique aux cours et ne contourne pas la politique de compte |
| Corps de la demande | Aucun corps JSON n’est publié. |

L’API valide la correspondance entre l’objet d’apprentissage et l’instance avant l’envoi par cours/programme d’apprentissage/certification/type d’assistance à la tâche. Utilisez les ID renvoyés par les lectures de contenu/d’instance, et non un ID de module nu ou une instance par défaut estimée. La gestion des inscriptions multiples est spécifique au cours dans l&#39;API ; ne supposez pas que le paramètre allowMultiEnenrollment contourne la stratégie ou s&#39;applique de la même manière à chaque type d&#39;objet d&#39;apprentissage.

### Dépendances et résultats

Avant d’affecter l’apprentissage, confirmez l’élève, le contenu et l’instance sélectionnée. Les règles de compte, les places, les dates, les approbations, les conditions préalables et l’accès payant peuvent affecter le résultat. Lisez l’état d’inscription renvoyé et suivez le workflow d’administration pris en charge pour l’affectation prévue. Un utilisateur supprimé ne peut pas être inscrit.

**Réussite :** une ressource d&#39;inscription pour l&#39;utilisateur/l&#39;instance cible. Les listes de référence API publiques 200 ; ne supposez pas que toutes les opérations de création retournent 201. Pour un cours avec une inscription déjà valide, l’API peut renvoyer cette inscription existante même lorsque l’étape d’inscription signale une erreur. Par conséquent, 200 n’est pas la preuve qu’une toute nouvelle inscription a été créée pendant cette demande.

**Échecs :** appariement objet d&#39;apprentissage/instance non valide, champs de requête manquants, utilisateur/instance/objet d&#39;apprentissage non disponible, rôle non pris en charge et erreurs de stratégie d&#39;inscription. Le service peut mapper les conditions d&#39;inscription, d&#39;échéance et de siège en erreurs d&#39;application ; inspecter les diagnostics réels plutôt que d&#39;inventer un statut universel pour chaque échec.

**Sécurité des nouvelles tentatives :** vérifiez l&#39;inscription exacte de l&#39;utilisateur/de l&#39;objet d&#39;apprentissage/de l&#39;instance après un délai d&#39;expiration. N’activez pas accidentellement le multi-inscription et ne créez pas d’affectations répétées via une boucle de nouvelle tentative illimitée.

### Plusieurs inscriptions à un cours

Un cours peut permettre à un élève de conserver plusieurs inscriptions : une **inscription principale** et **des inscriptions supplémentaires** dans d&#39;autres instances du même cours. Cela s’applique uniquement aux cours. Les inscriptions multiples doivent être activées pour le compte et pour le cours. Le guide du développeur d’objets d’apprentissage décrit les règles de manière plus détaillée.

Une inscription supplémentaire est créée uniquement lorsque toutes ces conditions sont réunies :

1. L’élève dispose déjà d’une inscription principale active dans une autre instance du cours.
2. Le cours permet de s’inscrire plusieurs fois.
3. La demande envoie `allowMultiEnrollment=true`. Avec la valeur par défaut `false`, la demande est rejetée.
4. L&#39;élève n&#39;a pas encore d&#39;inscription dans l&#39;instance demandée.
5. La nouvelle inscription serait active immédiatement. Une demande qui placerait l’élève sur une liste d’attente ou dans un état d’approbation est rejetée.

| Les inscriptions de l’élève au cours | `allowMultiEnrollment` | Résultat |
| --- | --- | --- |
| Aucune | Tout | L’inscription est créée en tant qu’inscription principale |
| Une inscription dans l&#39;instance demandée, dans n&#39;importe quel état | Tout | Réponse positive avec cette inscription existante. Rien n’est créé |
| Inscription principale active dans une autre instance, et le cours permet les inscriptions multiples | `true` | Une inscription supplémentaire est créée |
| Inscription principale dans une autre instance, et le cours permet les inscriptions multiples | `false` | HTTP 400, `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| Inscription principale dans une autre instance et le cours n’autorise pas les inscriptions multiples | Tout | HTTP 400, `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| Inscription principale dans une autre instance qui n’est pas active et le cours permet les inscriptions multiples | `true` | HTTP 400, `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

Ces échecs utilisent le titre `Creation failed. Check inputs.`, le `errorId` affiché et un message dans `source.info` : `Course doesn't support Multi enrollments` pour `ERROR_CRS_DOESNT_SUPPORT_ME`, `Learner is already enrolled into this instance` pour `ERROR_LEARNER_ALREADY_ENROLLED` et `Learner is already enrolled into another instance` pour `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`. Une demande qui ne peut pas créer d&#39;inscription supplémentaire car elle ne serait pas active immédiatement renvoie le même titre avec le message `Given (Course, Learning Path OR Certification) is not available for enrollment.` et non `errorId`.

**Lire et supprimer des inscriptions supplémentaires.** La liste par défaut (Point de terminaison 9) renvoie uniquement les inscriptions principales. Conservez donc l&#39;ID d&#39;inscription renvoyé par la demande de création et lisez-le avec le Point de terminaison 12. `DELETE` (Point de terminaison 11) utilise l’instance dans l’ID d’inscription. La suppression d’une inscription supplémentaire laisse l’inscription principale en place. La suppression de l&#39;inscription principale alors que des inscriptions supplémentaires existent promeut l&#39;une d&#39;entre elles en inscription principale. Vous devez donc répertorier à nouveau les inscriptions de l&#39;élève et remplacer les ID que vous stockez.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de vérifier l’inscription de l’élève, les places d’instance, les échéances et tout workflow d’approbation.
3. Demandez à l’auteur de vérifier la publication, le type d’inscription, les conditions préalables et l’instance prévue.

### Exemples

#### Inscription d’un élève test dans une instance de cours

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Obtenez l’ID de l’élève test et l’ID du cours à partir du même compte. Lisez le cours avec `include=instances` et utilisez un ID d&#39;instance renvoyé pour ce cours. Demandez à l’administrateur ou à l’auteur de confirmer que l’instance accepte l’inscription et que l’élève peut être affecté. Gardez `allowMultiEnrollment=false` pour une inscription initiale.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corps de la demande :** Aucun. Saisissez les valeurs de chemin d’accès et de requête dans les champs correspondants de la référence API.

**Vérifier le résultat :** Vérifiez l&#39;inscription et l&#39;instance renvoyées. Utilisez l’ID d’inscription de la réponse, et non un ID assemblé à partir de l’exemple.

## Point de terminaison 11

**DELETE /users/{id}/enrollments/{enrollmentId}**

Désinscrire l’utilisateur cible de l’inscription spécifiée par voie administrative. L’utilisateur ou l’objet d’apprentissage n’est pas supprimé.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur dont l’inscription est supprimée, sous réserve des autorisations |
| `enrollmentId` | chemin/chaîne | Obligatoire | Administrateur | ID d’inscription à supprimer |

### Règles de propriété et de type objet d’apprentissage

L’ID utilisateur du chemin d’accès doit correspondre à l’utilisateur associé à l’identifiant d’inscription. Une inscription valide d’un autre utilisateur n’est pas acceptée simplement parce que l’appelant est un administrateur ; l’API renvoie USER\_MISMATCH. Conserver l’ID d’inscription renvoyé par ALM et valider la cible de l’application avant la suppression.

L’API prend en charge le cours, le programme d’apprentissage et la désinscription de la certification. La désinscription de l&#39;**assistance à la tâche est explicitement rejetée comme BAD\_REQUEST**, bien que l&#39;assistance à la tâche soit un type pris en charge dans certains chemins de lecture/création d&#39;inscription. Ne décrivez pas chaque type d&#39;inscription comme pouvant être supprimé symétriquement.

**Réussite :** l&#39;API renvoie un corps de réponse vide (listes de références publiques 200). Ne pas exiger d&#39;objet de données JSON ou supposer que cette opération partage le statut 204 explicite du DELETE /users/{id}.

Confirmez le compte, l’élève et l’inscription exacte avant de vous désinscrire. Utilisez un cours pris en charge, un programme d’apprentissage ou une cible de certification ; la désinscription de l’assistance à la tâche n’est pas prise en charge ici. La désinscription ne garantit pas la suppression de tous les historiques d’apprentissage. Après un délai d’expiration ambigu, vérifiez l’état d’inscription actuel par le biais d’une lecture administrative autorisée avant la relecture. Si l&#39;enregistrement est déjà absent/indisponible, classifiez ce résultat délibérément plutôt que de réessayer continuellement.

**Plusieurs inscriptions au cours.** L’instance dans l’ID d’inscription sélectionne ce qui est supprimé. La suppression d’une inscription supplémentaire laisse l’inscription principale et les autres inscriptions supplémentaires en place. La suppression de l&#39;inscription principale alors que des inscriptions supplémentaires existent promeut l&#39;une d&#39;entre elles en inscription principale. Répertoriez à nouveau les inscriptions de l&#39;élève et remplacez les ID que vous stockez. Voir Point de terminaison 10.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l&#39;administrateur de confirmer l&#39;inscription exacte de l&#39;élève et l&#39;action de désinscription autorisée.
3. Ne modifiez pas le contenu pour contourner un ID d’inscription incorrect ou une suppression d’assistance à la tâche non prise en charge.

### Exemples

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 12

**GET /users/{id}/enrollments/{enrollmentId}**

Lire l&#39;inscription d&#39;un utilisateur cible spécifique dans le contexte administratif. Il ne s’agit pas d’une lecture de profil utilisateur ou d’une demande pour toutes les instances d’un cours.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:read | 500 rph |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Administrateur | Ressources associées à retourner avec l&#39;inscription, telles que `learningObject` et `loInstance` |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur dont l’inscription est demandée, sous réserve des autorisations |
| `enrollmentId` | chemin/chaîne | Obligatoire | Administrateur | ID d&#39;inscription pour lequel les informations sont demandées |

### Interprétation et vérifications

Utilisez un ID d’inscription renvoyé pour l’utilisateur cible. Les vérifications de propriété/de compte s’appliquent ; une incompatibilité d’utilisateur/d’inscription est une erreur, et non une recherche de l’inscription sous un autre utilisateur. Incluez learningObject et loInstance lorsque le consommateur a besoin du titre du cours et de l’identité de l’instance.

**Réussite :** une ressource learningObjectInstanceEnenrollment sous données, plus les données associées sélectionnées. les champs état, score, progressPercent, dates et réussi/grade peuvent dépendre du type ou du workflow. lastAccessDate indique la date de fin d’accès au contenu pour les cours, et non la « dernière consultation ».

**Échecs :** contexte d&#39;élève/d&#39;administrateur insuffisant, inscription/utilisateur non disponible, incompatibilité de propriété, identifiants incorrects/non valides et inclusions incorrectes/profondes. Ne supposez pas qu&#39;un enregistrement manquant donne toujours 404 ou que tous les champs marqués appliqués sont non nuls.

En cas d’inscriptions multiples, lisez l’ID d’inscription renvoyé plutôt que de remplacer une inscription principale mise en cache ou de dériver un ID de l’objet d’apprentissage et des numéros d’utilisateur.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l&#39;administrateur de confirmer que l&#39;inscription appartient à l&#39;élève cible et à l&#39;instance sélectionnée.
3. Demandez à l’auteur de vérifier la disponibilité du contenu/de l’instance uniquement lorsque l’erreur identifie ce contenu.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 13

**PATCH /users/{id}/enrollments/{enrollmentId}**

Mettez à jour la **date de fin d&#39;accès au contenu** de l&#39;inscription au cours. Il ne s’agit pas d’une API générique d’état d’inscription, de score, de progression, d’achèvement ou de modification d’échéance.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur dont l’inscription est mise à jour, sous réserve des autorisations |
| `enrollmentId` | chemin/chaîne | Obligatoire | Administrateur | ID d’inscription à mettre à jour |

### Charge utile et modification prise en charge

| Lieu | Exigence |
| --- | --- |
| data | Objet JSON:API-style requis |
| data.type | learningObjectInstanceEnrollment |
| data.id | Obligatoire ; utilisez le même ID d’inscription que l’URL. |
| data.attributes.lastAccessDate | Horodatage ISO 8601 non vide obligatoire |
| Limite supérieure | **2038-01-19T03:14:07.000Z** inclus |

L’API valide l’horodatage et la limite supérieure, vérifie l’utilisateur codé par l’inscription à l’URL cible et met à jour la date d’accès au contenu du cours. Les mises à jour de **learningProgram, de certification et jobAid** sont rejetées. Il n’établit pas d’API générale pour modifier les champs progressPercent, state, score, dateCompleted, completionDeadline ou autres champs lisibles.

Utilisez l’ID d’inscription réel renvoyé par ALM et placez le même ID dans l’URL et le corps. Vérifiez cette paire dans votre application avant de modifier la date d&#39;accès afin que la demande cible l&#39;inscription d&#39;élève prévue.

L’API n’exige pas que la date soit ultérieure. Il vérifie uniquement que la valeur est un horodatage ISO 8601 non vide qui ne dépasse pas la limite supérieure. Appliquez donc votre propre politique commerciale avant de raccourcir ou d’étendre l’accès.

**Réussite :** ressource d&#39;inscription rechargée. **Échecs typiques :** données/id/date manquantes, horodatage non valide, date au-dessus du maximum de 2038, incompatibilité d&#39;utilisateur de chemin d&#39;accès, cible de non-cours, inscription non disponible, rôle incorrect ou échec de la mise à jour/rechargement. Un délai d&#39;attente ambigu nécessite des vérifications de résultats avant une autre écriture de fenêtre d&#39;accès.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’inscription au cours et la date de fin approuvée de l’accès au contenu.
3. Aucune modification du contenu Auteur n’est nécessaire pour un horodatage non valide, un ID non concordant ou un type de cible non pris en charge.

### Exemples

#### Mettre à jour la date de fin d&#39;accès sur une inscription à un cours

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Utilisez `GET /users/{id}/enrollments?filter.loTypes=course` avec un accès administrateur en lecture. Remplacez `48213` par cet ID utilisateur de test et utilisez l&#39;ID d&#39;inscription renvoyé dans l&#39;URL et dans `data.id`. Remplacez la date par la date de fin d&#39;accès approuvée au format UTC, au plus tard le `2038-01-19T03:14:07.000Z`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**Vérifiez le résultat :** lisez à nouveau la même inscription et vérifiez `lastAccessDate`. Cela ne change ni l’achèvement ni la progression.

## Point de terminaison 14

**POST /users/{id}/userRedeemGamificationPoints**

Enregistrement des points à récupérer pour l’utilisateur cible via une écriture administrative. Il ne s’agit pas d’un point de terminaison pour attribuer des points gagnés, acheter une récompense ou définir directement le total de tous les points.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur dont les points sont récupérés, sous réserve des autorisations |

### Charge utile JSON plate

| Propriété | Exigence | Interprétation |
| --- | --- | --- |
| pointsToBeReeded | Valeur numérique obligatoire non nulle | Points demandés pour l’échange |

Fournissez une valeur positive `pointsToBeRedeemed` approuvée par votre workflow de récompense. Vérifiez les enregistrements de l’élève et de la récompense avant l’échange, gérez tout solde ou erreur de stratégie renvoyé par ALM et n’utilisez pas cette demande pour définir ou réinitialiser le total de points de l’utilisateur.

Conservez le journal d’autorisation, d’exécution et d’échange de la récompense dans un service approuvé. Une action de l’interface utilisateur déclenchée par l’élève ne doit pas devenir un proxy de jeton d’administration non authentifié. Ne relisez jamais aveuglément un échange après un délai d’expiration : déterminez s’il a été appliqué avant d’émettre une autre demande.

**Réussite attendue :** aucun corps de ressource n&#39;est renvoyé ; la référence répertorie 200. Acceptez une réponse vide réussie, puis confirmez l’échange avec une lecture en amont. **Échecs :** rôle d&#39;élève, corps/valeur manquant/non valide, utilisateur cible non disponible et validation de points/compte. L&#39;actualisation d&#39;un jeton d&#39;élève ne le convertit pas en administrateur:write.

**Si un élève vérifié reçoit « ID utilisateur introuvable » :** HTTP 400 avec `OBJECT_DOESNT_EXIST` et `source.info` de « ID utilisateur introuvable ». peut se produire même lorsque `GET /users/{id}` confirme un utilisateur ACTIF avec `gamificationEnabled=true` et suffisamment de points disponibles. Capturez l’erreur exacte et faites-la remonter en tant que problème de service. Ne traitez pas le message comme une preuve que l’utilisateur n’existe pas, ne modifiez pas un ID déjà vérifié comme premier correctif ou ne présentez pas l’exemple ci-dessous comme une garantie d’échange réussie. La cause précise nécessite une enquête par le Support Adobe.

### Résolution d’une erreur de requête

1. **L’utilisateur vérifié a été rejeté avec l’ID utilisateur introuvable** (propriétaire : développeur) : capturez l’état HTTP, le corps/code de réponse exact, la méthode et le chemin d’accès de la demande, la région du compte, l’heure de la demande et l’identifiant de la demande si elle est renvoyée. Biffer les jetons au porteur et les données personnelles. Faites remonter ces preuves avant de modifier un ID utilisateur déjà vérifié.
2. **Vérifications du compte et remontée des problèmes** (Propriétaire : Administrateur) : confirmez le même utilisateur dans Utilisateurs et cochez Activation de la ludification, la portée, l’éligibilité et les points disponibles applicables. Si ceux-ci sont déjà vérifiés ou si le rejet persiste, contactez l’assistance technique de l’Adobe en tant que problème de service ; ne remplacez pas un autre élève simplement pour éviter l’erreur.
3. **Autres erreurs de demande** (Propriétaire : Développeur ; Administrateur d’intégration pour les autorisations) : suivez la procédure [Dépannage des erreurs](#troubleshoot-errors) et vérifiez le corps, le point de terminaison, la région et l’autorisation `admin:write` avant de réessayer. Un auteur ne peut pas corriger les autorisations de jeton pour ce rejet de recherche d’utilisateur.
4. **Lecture avant relecture** (Propriétaire : développeur et administrateur) : lisez le même utilisateur et passez en revue le journal de récompense/d’échange. Comparez les totaux de points avec les valeurs enregistrées avant la demande. Confirmez si un échange s’est produit avant de le renvoyer.

### Exemples

#### Enregistrer un échange de points de test

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Remplacez `48213` par un élève de test éligible du même compte. Lire `GET /users/{id}` avec accès en lecture administrateur et enregistrer l&#39;état de l&#39;utilisateur, l&#39;éligibilité à la ludification et les totaux de points. Demandez à l’administrateur de confirmer la configuration de la récompense, la portée de ludification applicable et le nombre de points disponibles suffisant. Utilisez un nombre entier positif que l’élève peut utiliser. Une demande valide peut toujours rencontrer le rejet d’utilisateur vérifié décrit ci-dessus.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**Vérifiez le résultat :** une réponse réussie peut être vide. Relisez `GET /users/{id}` avec un accès administrateur en lecture et comparez `pointsEarned` et `pointsRedeemed` avec les valeurs enregistrées. Confirmez le journal de récompense/d’échange auprès de l’administrateur. Si le rejet de l’utilisateur vérifié se produit, capturez-le et réacheminez-le ; ne signalez pas un échange terminé ou ne répétez pas la demande sans vérifier le résultat.

## Point de terminaison 15

**GET /users/{userId}/learningObjects/{loId}/userBadges**

Lire les badges acquis par un utilisateur spécifié via un objet d’apprentissage. Il s’agit d’une lecture administrative, pas d’un aperçu de badge configuré ou d’un raccourci en libre-service de l’élève.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Administrateur | Ressources associées à retourner avec chaque badge, telles que `badge`, `learner` et `model` |
| `page[limit]` | requête/entier | Facultatif ; `10` | Administrateur | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `page[cursor]` | requête/chaîne | Facultatif | Administrateur | Curseur renvoyé par la page précédente |
| `sort` | requête/chaîne | Facultatif ; `"dateAchieved"` | Administrateur | Type de tri à appliquer aux résultats. Autorisé : `dateAchieved`, `-dateAchieved` |
| `userId` | chemin/chaîne | Obligatoire | Administrateur | ID de l’utilisateur dont les badges sont demandés |
| `loId` | chemin/chaîne | Obligatoire | Administrateur | ID de l&#39;objet d&#39;apprentissage **avec son préfixe de type**, par exemple `course:77341` (également `learningProgram:<id>` et `certification:<id>`). Un identifiant sans préfixe, ou un identifiant `jobAid:`, renvoie HTTP 400 |

### Dépendances et réponse

Utilisez l’ID utilisateur de compte correct et l’identifiant d’objet d’apprentissage renvoyé par l’API de contenu, y compris son préfixe de type. L’utilisateur cible est validé : un utilisateur non valide renvoie HTTP 400 « userId non valide » au lieu d’un message de réussite vide.

**Réussite :** tableau de données userBadge, éventuellement avec badge, élève et ressources de modèle liées. **Lorsque l&#39;utilisateur n&#39;a pas de récompense pour l&#39;objet d&#39;apprentissage, l&#39;API renvoie HTTP 400 avec le message « Aucun badge utilisateur n&#39;existe pour la combinaison d&#39;utilisateur et d&#39;objet d&#39;apprentissage donnée », et non une liste vide.** Le même message est renvoyé pour un id nu ou `jobAid:`. Vérifiez donc d&#39;abord le format de l&#39;id. Ne réduisez pas « aucune récompense » en « le cours n’a pas été terminé », car l’achèvement et la configuration/émission de badge sont des faits distincts.

Le rôle d’administrateur publie la pagination du curseur, et non le décalage de page\[offset]. Il n’y a pas de filtre ID ici. Le cas échéant, demandez sort=-dateAchived pour obtenir la plus récente sortie en premier. Traitement par lots d’une population d’utilisateurs, délibérément et en fonction des demandes ; il n’y a pas d’appel de badge multi-utilisateurs à l’échelle de l’organisation dans cette opération.

**Échecs/avertissements :** jeton d&#39;élève (même soi), utilisateur non valide, identifiant de compte/objet d&#39;apprentissage incorrect, valeurs include/sort/page non valides, erreurs de chargement de ressources et utilisateur sans attribution pour l&#39;objet d&#39;apprentissage. L’option Aucun badge ne permet pas à une nouvelle API d’en émettre un. Le format JSON d’assertion n’est pas une exportation d’image bakée/PDF.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’élève et le badge dans Badges, et à l’auteur de confirmer l’instance de cours et la configuration de réussite correctes.
3. Confirmez l’accomplissement réel ; une récompense renvoyée est différente d’un badge configuré.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 16

**POST /users/{userId}/moduleResetPost**

Réinitialiser/fermer la tentative de module de cours d’un élève ou effectuer une réinitialisation de module d’administration, en fonction du rôle. Il s&#39;agit d&#39;une modification de progression même si la déclaration d&#39;étendue publiée inclut des étendues de lecture.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write, élève:read | 20 tr/min |
| Administrateur | admin:read, admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `loId` | requête/chaîne | Obligatoire | Les deux | ID LO pour lequel la réinitialisation du module est requise |
| `loResourceId` | requête/chaîne | Obligatoire | Les deux | loResource ID pour lequel la réinitialisation du module est requise |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID utilisateur pour lequel la réinitialisation du module dans l’objet d’apprentissage est requise |
| `i_qp_reset` | query/boolean | Requis pour les demandes des élèves (voir ci-dessous) | Gestion | Si la valeur est True, la tentative en cours est fermée et une nouvelle tentative est créée. i\_qp\_started\_time sera utilisé comme heure de fin de la tentative actuelle et comme heure de début de la nouvelle tentative. |
| `i_qp_started_time` | requête/entier | Requis pour les demandes des élèves (voir ci-dessous) | Gestion | Valeur de l’heure Epoch en secondes |
| `close` | query/boolean | Requis pour les demandes des élèves (voir ci-dessous) | Gestion | Si la valeur est true, il ferme la tentative en cours et définit i\_qp\_started\_time comme heure de fermeture de la tentative en cours. Aucune nouvelle tentative ne sera créée. Notez que si i\_qp\_reset et close sont tous deux définis sur true, alors close aura la priorité, ce qui signifie que la tentative actuelle sera fermée avec i\_qp\_started\_time comme heure de fin mais qu&#39;aucune nouvelle tentative ne sera créée. |

### Conditions préalables partagées

loId et loResourceId sont obligatoires. L’API vérifie que les identifiants objet d’apprentissage/ressource correspondent et accepte uniquement le **cours** ; les cibles learningProgram, certification et jobAid sont rejetées. Utilisez l&#39;ID de `learningObjectResource` renvoyé pour l&#39;instance de cours prévue, par exemple `course:77341_81401_3532430_1`. Son objet `resource` associé peut avoir un ID se terminant par `_resource` ; cet objet associé n&#39;est pas le `loResourceId` pour cette demande. Faites correspondre les relations entre l&#39;instance et la ressource dans la réponse détaillée du cours plutôt que de construire un ID à partir des numéros de module.

### Commandes de tentative de l’élève

| Champ de requête | Description publiée | Exigences de l’élève |
| --- | --- | --- |
| i\_qp\_reset | Fermer la tentative en cours et en démarrer une nouvelle lorsque la valeur est True | Requis en pratique (ne doit pas être vide), bien que la référence API la marque facultative. Une valeur manquante renvoie BAD\_REQUEST « Valeur i_qp_reset non valide » |
| i\_qp\_started\_time | Horodatage Epoch **en secondes** | Requis en pratique, bien que marqué comme facultatif dans la référence API. Une valeur manquante renvoie la valeur BAD_REQUEST « valeur i_qp_started_time non valide » |
| fermer | Fermer la tentative en cours sans en créer une autre | Requis en pratique, bien que marqué comme facultatif dans la référence API. Une valeur manquante renvoie la valeur BAD_REQUEST « valeur i_qp_close non valide ». A la priorité lorsque les paramètres close et i_qp_reset ont la valeur true |

Envoyez les trois contrôles d&#39;élève en utilisant les noms de requête publique `i_qp_reset`, `i_qp_started_time` et `close`. Une erreur peut faire référence à `i_qp_close`, mais le paramètre de requête publié est `close`, et non `i_qp_close`. Ces commandes ne sont pas publiées pour les demandes d’administrateur.

Le parcours d’apprentissage `userId` doit être l’élève connecté. Dans le cas contraire, l’API renvoie la valeur BAD\_REQUEST (« ID d’utilisateur non valide »). L’API requiert également un enregistrement de cours valide pour la ressource et renvoie « Aucun enregistrement trouvé pour la ressource lo donnée » lorsqu’il n’y en a pas. N’inventez pas d’horodatage, n’utilisez pas accidentellement des millisecondes ou ne réinitialisez pas l’appel pour contourner les règles de tentative, de verrouillage ou de contenu.

### Réinitialisation administrative

Les demandes d’administration ne publient que des loId, loResourceId et userId. La référence API indique qu’une réinitialisation de l’administrateur s’applique uniquement lorsque plusieurs tentatives sont désactivées pour le cours ou que toutes les tentatives sont utilisées, et qu’une tentative supplémentaire est créditée à l’élève. Demandez à l&#39;administrateur ou à l&#39;auteur de confirmer les paramètres de tentative du cours avant de l&#39;utiliser.

L’API vérifie ces conditions dans l’ordre et renvoie :

| Condition | Erreur |
| --- | --- |
| L’utilisateur n’a aucune inscription au cours | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| L&#39;ID de module et la version ne figurent pas dans la liste actuelle des modules du cours | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| L’inscription au cours appartient à un programme d’apprentissage ou à une certification | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

Un cours utilisable dans l’interface utilisateur n’est pas nécessairement réinitialisable via ce chemin. La réinitialisation de la disponibilité dépend des paramètres du cours, de l’inscription, du module et du compte. Demandez à l’administrateur ou à l’auteur de confirmer les options de réinitialisation et de tentative pour l’élève prévu. Utilisez le workflow autorisé et résolvez tout message de stratégie avant de réessayer.

**Réponse :** le point de terminaison renvoie le corps brut du service d&#39;apprentissage avec HTTP 200, et non une ressource de données JSON:API. Ses types de médias déclarés sont `application/json;charset=UTF-8` et `application/vnd.api+json;charset=UTF-8` ; le corps brut peut être JSON, un message d’erreur ou vide. Ne pas exiger `data` ou le classer comme `text/plain` uniquement parce que le corps est renvoyé sous forme de texte. Lire le corps de la réponse ainsi que l&#39;état : une réinitialisation refusée par le service d&#39;apprentissage peut revenir avec son message dans le corps. **Échecs :** utilisateur incorrect, contrôles d&#39;élève manquants, enregistrement manquant, paire cours/ressources non valide, module/version incorrect, cours non inscrit, cible hors cours, restriction du programme d&#39;apprentissage ou du cours de certification, portée et échecs de réinitialisation signalés par le service d&#39;apprentissage. Une erreur provoquée par votre saisie, telle qu’une incompatibilité d’utilisateur, est une requête HTTP 400 non reproductible.

**Confirmer le résultat :** le HTTP 200 seul ne prouve pas qu&#39;une tentative a été réinitialisée ou que l&#39;exécution a été supprimée. Une réponse de l’élève peut correspondre à des métadonnées de capacité plutôt qu’à un enregistrement de progression modifiée. Par exemple, le corps suivant indique `canReset=false` ; il n&#39;est pas certain qu&#39;une réinitialisation se soit produite. Ne déduisez pas une signification non documentée pour `attemptsRemaining=-1`.

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

Une demande d&#39;administrateur peut également renvoyer HTTP 200 avec un corps vide, tandis que la progression du module et de l&#39;inscription restent inchangées. Enregistrez l’inscription et l’état du module avant la demande, puis lisez la même inscription et inspectez à nouveau le module/la tentative par la suite. Comparez `state`, `progressPercent` et `dateCompleted` à l&#39;emplacement renvoyé, ainsi que le module ou l&#39;état de tentative. Si l’état reste inchangé, la réinitialisation n’est pas confirmée ; ne signalez pas l’achèvement en fonction uniquement de l’état ou relancez la réinitialisation automatiquement.

**Sécurité des tentatives :** confirmez la tentative en cours et la progression après chaque demande de réinitialisation/fermeture, y compris une réponse réussie ou vide. La relecture d’une demande de réinitialisation/fermeture peut modifier la séquence de tentative. Utilisez vos propres valeurs de test, de cours et de tentative.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l&#39;administrateur de vérifier l&#39;inscription, l&#39;action de réinitialisation disponible et la participation au programme d&#39;apprentissage/à la certification.
3. Demandez à l’auteur de vérifier la version du module et les paramètres de réinitialisation/tentatives multiples.

### Exemples

#### Réinitialiser une tentative d&#39;élève test

**Avant le test :** sélectionnez **Élève** et autorisez le workflow de réinitialisation approuvé. Utilisez l&#39;ID de l&#39;élève du test connecté, l&#39;ID du cours et son ID actuel `learningObjectResource` à partir de l&#39;instance de cours prévue. Demandez à l’auteur de confirmer qu’il existe une tentative de test et que la réinitialisation est autorisée. Remplacez `{attemptTimeInSeconds}` par le temps de réinitialisation réel en secondes depuis le 1er janvier 1970, et non en millisecondes. Pour cet exemple, entrez `true` pour `i_qp_reset` et `false` pour `close`.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corps de la demande :** Aucun. Saisissez les valeurs de chemin d’accès et de requête dans les champs correspondants de la référence API.

**Vérifiez le résultat :** lisez `GET /enrollments/{id}` pour la même inscription d&#39;élève connecté et vérifiez le module/la tentative dans le lecteur de l&#39;élève. Comparez le résultat avec l’état enregistré avant la demande. HTTP 200 ou `canLaunch=true` n&#39;établit pas de réinitialisation ; une réponse avec `canReset=false` ne doit pas être présentée comme une fin de réinitialisation.

#### Réinitialisation d’un module en tant qu’administrateur

**Avant le test :** sélectionnez **Administrateur** et autorisez le workflow de réinitialisation approuvé. Utilisez l’ID de l’élève au test inscrit et l’ID de ressource actuel pour le cours et l’instance. Demandez à l’administrateur et à l’auteur de confirmer que l’inscription au cours ne fait pas partie d’un programme d’apprentissage ou d’une certification et que le module est celui que vous avez l’intention de réinitialiser. N&#39;envoyez pas les champs de tentative de l&#39;élève pour cet exemple.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Corps de la demande :** Aucun. Saisissez les valeurs de chemin d’accès et de requête dans les champs correspondants de la référence API.

**Vérifiez le résultat :** lisez `GET /users/{id}/enrollments/{enrollmentId}` avec un accès en lecture administrateur pour l&#39;élève et l&#39;inscription exacts. Vérifiez l&#39;état du module/de la tentative, ainsi que l&#39;état `state`, `progressPercent` et `dateCompleted` de l&#39;inscription retourné. Un corps HTTP 200 vide peut accompagner une progression inchangée. Si aucune modification n’est confirmée, demandez à l’administrateur et à l’auteur de vérifier l’éligibilité des réinitialisations avant de répéter la demande.

## Point de terminaison 17

**GET /users/{userId}/skillInterests**

Lisez les centres d’intérêt de l’utilisateur cible pour une taxonomie des centres d’intérêt explicitement sélectionnée. Un intérêt signifie que l’élève s’intéresse à une compétence et non qu’il l’a acquise.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec chaque intérêt, telles que `skill` et `userSkills` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à afficher dans la page |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `sort` | requête/chaîne | Facultatif ; `"dateCreated"` | Les deux | Type de tri à appliquer aux résultats. Autorisé : `dateCreated`, `-dateCreated` |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont les intérêts en matière de compétences sont demandés |
| `filter.skillInterestTypes` | requête/chaîne | Obligatoire | Les deux | Choisissez un type d’intérêt pour les compétences. AdminDefined et IndustryAligned sont pris en charge. Autorisé : `ADMIN_DEFINED`, `INDUSTRY_ALIGNED` |

### Règles de type et de rôle obligatoires

filter.skillInterestTypes est **requis**, même pour une demande sans autre filtre. Utilisez les valeurs exactes autorisées **ADMIN\_DEFINED** ou **INDUSTRY\_ALIGNED**, et non les étiquettes en prose AdminDefined/IndustryAligned.

Les élèves peuvent lire leurs propres centres d’intérêt ; les administrateurs peuvent lire les utilisateurs autorisés dans le compte. Les intérêts du secteur exigent que cette fonction soit activée. Dans le cas contraire, la demande renvoie `BAD_REQUEST` avec `EXTERNAL_SKILLS_UNSUPPORTED` (une erreur, et non une liste vide), et cette vérification se produit avant la vérification de l’élève lui-même. Une liste vide signifie qu’aucun intérêt du type sélectionné n’a été renvoyé, et non que l’élève n’a pas de compétences acquises.

### Inclusions et pagination

La pagination offset et sort=dateCreated / -dateCreated sont publiées. skill, user et userSkills sont des relations. Pour un intérêt défini par l’administrateur, les compétences des utilisateurs peuvent être liées à des enregistrements réels de progression/réussite des compétences ; ne supposez pas que chaque intérêt en a déjà un ou que les intérêts alignés sur le secteur d’activité se résolvent exactement par la même structure de compétences.

**Réussite :** tableau userSkillInterest. **Échecs :** type d&#39;intérêt requis manquant/non valide, fonctionnalité non prise en charge, élève demandant un autre utilisateur, utilisateur non disponible, inclusions/pages/tris non valides et erreurs en aval. Ce GET n’ajoute pas/supprime un intérêt ; des API de compétences distinctes sont en dehors de ce guide.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer le type de compétence sélectionné et les fonctionnalités de compte disponibles.
3. Si vous avez besoin d’une progression dans les compétences acquises, demandez à l’auteur de confirmer les affectations de compétences/crédits et de lire userSkills.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 18

**GET /users/{userId}/userBadges**

Répertorier les enregistrements de badge acquis pour un utilisateur. Cela ne renvoie pas le catalogue de badges de compte ni les vignettes de badges verrouillés/non gagnés.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 21 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec chaque badge, telles que `badge`, `learner` et `model` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Gestion | Index de début des enregistrements à afficher dans la page |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `sort` | requête/chaîne | Facultatif ; `"dateAchieved"` | Les deux | Type de tri à appliquer aux résultats. Autorisé : `dateAchieved`, `-dateAchieved` |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont les badges sont demandés |
| `ids` | requête/tableau | Facultatif | Les deux | ID des userBadges pour lesquels des données sont demandées. 10 identifiants maximum |
| `page[cursor]` | requête/chaîne | Facultatif | Administrateur | Curseur renvoyé par la page précédente |

### Pagination et propriété spécifiques au rôle

| Contexte | Target | Suite publiée |
| --- | --- | --- |
| Gestion | Propre ID utilisateur uniquement | page\[offset]; no page\[cursor] in this role&#39;s API reference |
| Administrateur | Cible de compte autorisée | page\[curseur]; no page\[offset] dans la référence API de ce rôle |

Le tri par défaut est dateAchived (le plus ancien en premier) ; utilisez -dateAchived pour le plus récent en premier. ids accepte au maximum 10 **ID d&#39;enregistrement userBadge**, et non des ID de définition de badge. L&#39;API vérifie que les ID d&#39;attribution demandés appartiennent à l&#39;utilisateur du chemin d&#39;accès : un élève qui réussit les ID d&#39;attribution d&#39;un autre utilisateur reçoit `INCORRECT_FIELD_VALUE`, tandis que le rôle d&#39;administrateur n&#39;applique pas cette vérification de propriété. Les paramètres de pagination ne sont pas appliqués lorsque des identifiants sont fournis.

include=badge renvoie la définition nécessaire pour l’illustration/le nom ; include=model renvoie l’objet d’apprentissage ou le niveau de compétence ; include=learner demande des données utilisateur selon les règles de confidentialité applicables. Lisez modelType et le lien de relation au lieu de diviser les ID userBadge. Il s’agit de chaînes composées, et non de numéros séquentiels ou d’une liste de champs publics pour extraire les ID de cours/compétence.

**Réussite :** liste userBadge ; aucune récompense ne peut être un résultat vide normal pour un utilisateur valide. Un résultat d&#39;attribution vide n&#39;établit pas que l&#39;utilisateur existe ; confirmez la cible via `GET /users/{id}` avant de l&#39;interpréter. **Échecs :** conditions USER\_MISMATCH/INCORRECT\_FIELD\_VALUE, utilisateur/attribution indisponible, inclusion/page/tri incorrect et lots d&#39;ID surdimensionnés.

**Avertissement de synchronisation :** démarrez une nouvelle séquence de demandes pour les exécutions planifiées, utilisez le schéma de continuation pour le rôle réel, ajoutez ou mettez à jour des enregistrements et supprimez les doublons par ID d&#39;attribution. Il n&#39;y a pas de point de contrôle de curseur durable ou de promesse garantie de non-dépassement/de non-duplication sur un jeu de données en évolution. L’assertionUrl est une assertion JSON, et non un téléchargement d’image/de PDF en bloc.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’élève et le badge, et à l’auteur de vérifier la configuration prévue de l’instance ou de l’accomplissement du niveau de compétence.
3. Utilisez la pagination décalée de l&#39;élève ou la pagination du curseur administrateur comme indiqué pour ce point de terminaison.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 19

**GET /users/{userId}/userBadges/{id}**

Lire un enregistrement de badge utilisateur gagné. L’ID de chemin identifie l’enregistrement d’attribution de l’utilisateur, pas la définition de badge sous-jacente.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec le badge, telles que `badge`, `learner` et `model` |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont le badge est demandé |
| `id` | chemin/chaîne | Obligatoire | Les deux | ID du userBadge pour lequel les détails sont demandés |

### Autorisation et réponse

Les appels des élèves sont en libre-service uniquement. Les appelants administrateurs doivent toujours fournir un enregistrement appartenant au compte/utilisateur cible ; une incompatibilité de propriété peut être signalée comme USER\_MISMATCH ou INCORRECT\_FIELD\_VALUE selon la vérification. Le paramètre include prend en charge les badges, les élèves et les chemins de relation de modèle liés, le cas échéant.

**Réussite :** une ressource userBadge avec des données incluses sélectionnées. modelType distingue learningObject de skillLevel ; pour un objet d’apprentissage, le loType du modèle inclus distingue course, learningProgram et certification. dateAchived, expiryDate et assertionUrl ne remplacent pas un processus de vérification de validité/révocation distinct pris en charge par l’émetteur/le fournisseur.

**Confidentialité :** include=badge seul ne récupère pas le nom de l&#39;élève. Si un workflow de partage d’informations d’identification autorisé et consenti a besoin d’un nom, demandez à un élève de se connecter à un serveur principal approuvé et exposez uniquement une charge utile d’affichage approuvée. Ne publiez jamais l’objet d’élève inclus complet et ne laissez jamais les ID utilisateur/récompense publics arbitraires se substituer par le biais d’un jeton d’administration. L’API ALM elle-même n’est pas rendue anonyme par une page d’informations d’identification publique.

**Échecs :** identité d&#39;élève incorrecte, incompatibilité d&#39;enregistrement/d&#39;utilisateur, prime non disponible, erreurs de chemin d&#39;accès d&#39;inclusion, compte/région inapproprié et portée insuffisante. Les enregistrements manquants utilisent généralement 400 au lieu d&#39;un 404 garanti. La récupération d’assertionUrl récupère l’assertion JSON ; l’illustration configurée n’est pas nécessairement une image de badge bakée spécifique à l’élève.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer que l’allocation appartient à l’élève et au compte cibles.
3. Posez une question à l’auteur sur l’achèvement du contenu uniquement si la récompense attendue n’a pas été gagnée.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 20

**GET /users/{userId}/userGroups**

Répertorie les groupes associés à un utilisateur spécifié. Il s’agit du sens inverse de la liste des membres du groupe réservée à l’administrateur et non d’une API pour ajouter l’utilisateur à un groupe.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à afficher dans la page |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu’à 100 peuvent être acceptées |
| `sort` | requête/chaîne | Facultatif ; `"name"` | Les deux | Type de tri à appliquer aux résultats. Autorisé : `name`, `-name` |
| `filter.announcedGroupsOnly` | query/boolean | Facultatif ; `false` | Gestion | Filtrez uniquement les groupes d’utilisateurs annoncés par l’administrateur. La valeur par défaut est false. |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont les groupes sont demandés |

### Règles de rôle et de filtre

Les demandes des élèves sont limitées à leur propre ID utilisateur dans le chemin d’accès actuel. Les demandes d’administration fonctionnent dans le compte autorisé. filter.announcementsGroupsOnly est publié **pour le contexte de l’élève uniquement**, false par défaut ; il ne s’agit pas d’un paramètre général de sélection de groupe d’administrateur, bien qu’une demande d’administrateur qui l’envoie ne soit pas rejetée.

La pagination décalée et le tri par nom/nom sont publiés ici, contrairement à la liste des membres de groupe triée par id. Aucun paramètre include n&#39;est publié pour cette opération et une valeur include est ignorée. Ne copiez pas les options de liste/inclusion/curseur des utilisateurs sur celle-ci simplement parce que d’autres API liées au groupe les prennent en charge.

**Réussite :** tableau de données userGroup avec des métadonnées de groupe telles que nom, état, readOnly, userCount où renvoyées. Un groupe dont la propriété readOnly est définie sur true n’est pas modifiable ; la consultation d’un groupe n’autorise pas les modifications directes d’appartenance. Le filtrage de groupe annoncé n’est pas le même que tous les groupes de comptes ou toutes les audiences de catalogue.

**Dépendances/échecs :** ciblage des groupes/annonces configuré, appartenance/traitement des règles en cours, utilisateur valide, rôle/compte correct, page/tri non valide ou incompatibilité entre l&#39;élève et l&#39;utilisateur. Une modification de l’appartenance à un groupe peut nécessiter un traitement distinct des catalogues/affectations ; cette lecture ne prouve pas une autorisation d’inscription ou de visibilité spécifique.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de vérifier l’appartenance actuelle de l’utilisateur au groupe et les règles d’appartenance basées sur les champs dans l’interface utilisateur d’administration.
3. Aucune modification du contenu Auteur n’est nécessaire pour les erreurs d’appartenance à un groupe d’utilisateurs ou de tri/pagination.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 21

**POST /users/{userId}/userModuleGrade**

Soumettez un niveau de module d’élève via une écriture administrative. Le résumé « learner grade » décrit le grade écrit, et non l’autorisation pour un jeton d’élève de le soumettre.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Administrateur | ID de l&#39;utilisateur pour lequel le niveau de qualité de module est soumis, sous réserve des autorisations |
| `sourceUserId` | requête/chaîne | Facultatif | Administrateur | ID utilisateur source facultatif de la personne qui met à jour le niveau du module utilisateur |
| `sourceUserRole` | requête/chaîne | Facultatif | Administrateur | Rôle utilisateur source facultatif de la personne qui met à jour le niveau de qualité du module utilisateur. Les valeurs valides de sourceUserRole peuvent être ADMIN, MANAGER, INSTRUCTOR, MIGRATION, CONFIG\_ROLE, SELF |

### Payload JSON:API-style requise

| Lieu | Exigence / signification |
| --- | --- |
| data.type | **userModuleGrade** ; requis pour sélectionner le modèle de grade. Ne pas utiliser le type utilisateur ou un autre type de ressource |
| relations.learner | Relation utilisateur obligatoire ; la cible doit correspondre à l’ID utilisateur du chemin |
| relations.module | Relation courseModule requise ; utilise l&#39;identifiant de module réel de cette famille de ressources |
| relations.course | Relation de cours obligatoire ; pas learningObject |
| relations.courseInstance | Envoyez-le pour les cas d’utilisation d’inscription multi-instances. L’API n’en a pas besoin et l’ignore lorsqu’elle est vide. Par conséquent, l’omettre n’établit pas une valeur par défaut sécurisée pour chaque compte |
| attributs | Indicateurs de note, notes, durée et horodatages correspondants pour la mise à jour prévue. Les valeurs numériques doivent être des nombres JSON entiers. |
| paire de requêtes sourceUserId / sourceUserRole | Facultatif ; le fait d&#39;en fournir un seul est rejeté. Utilisez uniquement l’attribution de source autorisée prise en charge ; il ne s’agit pas d’un contournement d’emprunt d’identité |

L&#39;exemple envoie un enregistrement dans le tableau `data` de chaque relation. Un seul objet de relation est également accepté pour ces liens à enregistrement unique. Lorsqu&#39;une liste est envoyée, seul son premier élément est utilisé et une liste vide renvoie `MISSING_PARAM`. Soumettez un élève, un cours et un module par demande ; l’ajout de plusieurs entrées ne crée pas une mise à jour de niveau par lot.

Utilisez `data.type=userModuleGrade` et incluez les relations d’élève, de cours et de module requises. Ajoutez l&#39;instance de cours pour une inscription à plusieurs instances. Il s’agit d’une demande de niveau module, et non d’une mise à jour de profil utilisateur.

### Pas une mise à jour partielle

Incluez toutes les valeurs de grade que vous avez l&#39;intention de sauvegarder. Les indicateurs omis `started`, `completed` et `success` deviennent `false` et les valeurs de score omises, y compris `highestScore`, deviennent zéro. `duration` et les champs de date restent vides lorsqu&#39;ils sont omis. Préparez le résultat prévu complet et vérifiez l&#39;inscription ou le grade traité par la suite.

Assurez-vous que les indicateurs de score, commencé/terminé/réussite et `dateStarted`, `dateCompleted` et `dateSuccess` correspondent au résultat souhaité par l’élève. Confirmez l&#39;unité de durée requise par votre workflow de grade avant de convertir les valeurs. Utilisez des chaînes ISO 8601 pour les champs de date ; la réinitialisation de l’élève utilise des secondes d’époque à la place.

**Avertissement de durée de lecture-écriture :** une durée renvoyée par une inscription ou une lecture de grade peut être fractionnaire, par exemple `621.09`. Le POST `userModuleGrade` attend une durée entier. Ne collez pas une fraction de la valeur de GET directement dans ce corps. Convertissez-le en nombre JSON entier en utilisant l’unité de durée convenue et la politique d’arrondi de votre intégration avant d’envoyer la demande. Un entier numérique tel que `621` répond à l&#39;exigence de type du champ ; `621.09` et la chaîne entre guillemets `"621"` ne le répondent pas. Une valeur fractionnaire peut renvoyer HTTP 400 « Type de champ incorrect » avec `source.info` sur `duration`. La rectitude du type d&#39;Entier seul n&#39;établit pas l&#39;éligibilité du module, de l&#39;instance ou du grade.

### Validation, effets secondaires et réponse

La relation de l’élève est obligatoire, doit correspondre au chemin d’accès et doit identifier un utilisateur de compte valide. Un élève dans le corps qui diffère du chemin d&#39;accès que l&#39;utilisateur renvoie HTTP 400 (`ERROR_INTERNAL`, « L&#39;ID de l&#39;élève ne correspond pas à l&#39;ID dans l&#39;URL »). avant que quoi que ce soit ne soit écrit ; il n&#39;est pas possible de réessayer, alors corrigez la demande. La validité du contenu/module/instance, l’état d’inscription, les règles d’achèvement, le comportement du quiz/cahier de notes et le traitement des résultats en aval peuvent affecter le résultat réel. Une soumission réussie d&#39;une note ne prouve pas que chaque effet secondaire de cours/badge/compétence/notification est déjà observable à chaque lecture.

**Réussite :** la réponse fait écho aux données envoyées, y compris tous les attributs que l&#39;API ne reconnaît pas, avec un identifiant créé à partir des ID de l&#39;élève, du cours, de l&#39;instance de cours et du module. Cet identifiant n&#39;est pas un ID de niveau de qualité enregistré. Ne le stockez donc pas en tant que tel. Lisez l’inscription ou la note obtenue après le traitement pour confirmer le résultat d’apprentissage final et les réalisations associées.

**Échecs :** relations manquantes, incompatibilité de chemin d&#39;accès/élève, élève non valide, attribution de source non appariée, types/contenus/instances non valides, étendue incorrecte et erreurs de validation de niveau. Aucune garantie de prévention « une seule fois »/en double n’est établie ; après un délai d’expiration ambigu, lisez l’inscription ou l’enregistrement de note traité par l’élève avant de renvoyer une écriture qui change la progression.

### Résolution d’une erreur de requête

1. **« Type de champ incorrect » pour la durée** (Propriétaire : Développeur) : inspectez `data.attributes.duration`. Si elle a été copiée à partir d’une réponse lue, convertissez n’importe quelle valeur fractionnaire en un entier en utilisant l’unité convenue et la règle d’arrondi. Envoyez un numéro JSON entier, et non une chaîne entre guillemets, et vérifiez le corps avant de réessayer. Un changement de paramètre d’administrateur ou d’auteur ne corrige pas un type de champ JSON non valide.
2. **Autres erreurs de demande** (Propriétaire : Développeur ; Administrateur d’intégration pour les autorisations) : suivez [Dépannage des erreurs](#troubleshoot-errors), puis confirmez les autorisations du point de terminaison, les ID de relation et terminez les valeurs de note prévues.
3. **Vérifications d’inscription** (propriétaire : administrateur) : confirmez l’instance de cours sélectionnée par l’élève.
4. **Vérifications de contenu** (Propriétaire : Auteur) : vérifiez la version du module, les exigences d’achèvement et les paramètres de réussite/de classement applicables.

### Exemples

#### Soumettre une note pour un module de test

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Utilisez le même ID d&#39;élève dans le chemin d&#39;accès et `relationships.learner`. Utilisez les ID du cours, du module et de l&#39;instance de cours pour le même module inscrit, exactement comme votre compte les renvoie (l&#39;API transmet les ID tels qu&#39;ils sont donnés, de sorte que les exemples d&#39;ID ne sont que des balises d&#39;emplacement). Demandez à l’auteur de confirmer le module et à l’administrateur de confirmer l’inscription. Ne collez pas un `learningObject` ou un `loResourceId` dans ces relations. Remplacez les exemples d’indicateurs, de scores, de durée et d’horodatages UTC par les valeurs de la tentative de test. Utilisez un entier pour `duration` ; ne copiez pas une fraction de durée directement à partir d&#39;une réponse de GET. L&#39;exemple enregistre une tentative réussie.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**Vérifier le résultat :** Vérifiez le rapport d&#39;inscription ou de note de l&#39;élève pour confirmer le résultat. La réponse seule ne confirme pas que tous les détails de progression et d’achèvement ont été mis à jour.

## Point de terminaison 22

**GET /users/{userId}/userNotifications**

Lire les notifications pour l’utilisateur connecté. Les demandes de l&#39;élève et de l&#39;administrateur doivent utiliser l&#39;ID utilisateur de cet appelant.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 27 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `page[cursor]` | requête/chaîne | Facultatif | Les deux | Curseur renvoyé par la page précédente |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. Maximum 10 ; utiliser 10 pour ce point de terminaison |
| `read` | query/boolean | Facultatif | Les deux | Choisissez true pour toutes les notifications lues et false pour toutes les notifications non lues. |
| `announcementsOnly` | query/boolean | Facultatif ; `false` | Les deux | Choisissez True pour obtenir uniquement les annonces. |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont les notifications sont demandées ; doit être l’utilisateur connecté |
| `language` | requête/chaîne | Facultatif ; `"en_US"` | Les deux | Recevoir des notifications dans la langue spécifiée. Les abréviations en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR et ja\_JP représentent respectivement l’anglais, l’allemand, le français, l’espagnol, le chinois simplifié, l’italien, le portugais et le japonais des États-Unis. |
| `userSelectedChannels` | requête/tableau | Facultatif | Les deux | Choisissez un ou plusieurs canaux de notification dans la liste. Autorisé : `jobAid::adminEnrollment`, `certification::adminEnrollment`, `certification::autoEnrollment`, `certification::completed`, `certification::badgeIssued`, `certification::completionReminder`, `certification::expired`, `certification::recurrenceEnrollment`, `certification::republished`, `certification::learnerCertificationApprovalRequestApproved`, `certification::learnerCertificationApprovalRequestDenied`, `certification::deadlineMissed`, `course::adminEnrollment`, `course::autoEnrollment`, `course::badgeIssued`, `course::l1FeedbackPrompt`, `course::deadlineMissed`, `course::completed`, `course::completionReminder`, `course::sessionReminder`, `course::republished`, `course::courseOpenForEnrollment`, `course::learnerEnrollmentRequestApproved`, `course::learnerEnrollmentRequestDenied`, `course::waitListCleared`, `course::learnerNominationRequest`, `learningProgram::adminEnrollment`, `learningProgram::autoEnrollment`, `learningProgram::badgeIssued`, `learningProgram::republished`, `learningProgram::deadlineMissed`, `learningProgram::completionReminder`, `learningProgram::completed`, `learningProgram::l1Feedback`, `competency::assigned`, `competency::badgeIssued`, `competency::achieved`, `manager::added`, `admin::added`, `author::added`, `integrationAdmin::added`, `social::commentedOnPost`, `social::curationRequest`, `social::commentedOnComment`, `social::postLive`, `social::postRejected`, `social::reportAbuse`, `social::addedAsModerator`, `social::postUploadFailed`, `social::userTaggedOnPostCommentReply`, `announcement::received` |

### Accès en libre-service et comportement des filtres

- Un jeton d’administration n’autorise pas la lecture des notifications d’un autre utilisateur via ce chemin ; la vérification de l’égalité userId renvoie USER\_MISMATCH (HTTP 400), y compris pour les jetons d’administration.
- read=true filtre notifications de lecture ; read=false filtre notifications de non-lecture. L’omission de la lecture est différente de la sélection explicite de l’un ou l’autre sous-ensemble.
- announcementsOnly a la valeur par défaut false. Lorsque la valeur est true, seules les notifications d’annonce (canal annonce::Received) sont renvoyées, et la valeur userSelectedChannels que vous envoyez également n’affine pas le résultat, même s’il doit rester valide.
- userSelectedChannels accepte les valeurs autorisées complètes reproduites dans la table de paramètres. Une liste vide ou omise sélectionne un ensemble de canaux par défaut intégré ; il ne s’agit pas d’une promesse pour chaque catégorie de notification historique.
- langue par défaut **fr\_FR**. Utilisez des valeurs de paramètres régionaux documentées telles que en\_US, de\_DE, fr\_FR, es\_ES, zh\_CN, it\_IT, pt\_BR, ja\_JP ; une valeur non prise en charge revient à l’anglais. Cela affecte le contenu de la notification rendue, et non la limite d’autorisation.

### Avertissements de pagination et de réponse

La page du curseur est publiée. Le curseur est une position de nombre entier. Un curseur qui n&#39;est pas un nombre est remis à zéro, de sorte qu&#39;un curseur mal formé répète la première page plutôt que de échouer correctement, et un nombre négatif est rejeté avec HTTP 400. Un curseur suivant n’est émis que lorsque la page renvoyée est pleine, de sorte qu’une dernière page pleine peut être suivie d’une page vide. Il n’existe pas de paramètre de tri, ne partez donc pas du principe que le plus récent est le premier. Suivez la suite renvoyée, validez localement, détectez les répétitions et ne la réutilisez pas en tant que jeton d’horodatage/de flux de modification.

**Réussite :** liste userNotification. Ce GET n’envoie pas de notifications, ne les marque pas comme lues, n’accuse pas réception d’une action ou n’exporte pas la boîte de réception de chaque utilisateur. Aucun paramètre include n&#39;est publié ici.

peut contenir des espaces réservés indexés faisant référence à modelIds/modelTypes/modelNames. Conserver la correspondance et échapper tout le contenu rendu. La description du canal dans le tableau des attributs est plus courte que la liste autorisée ci-dessus ; utilisez la liste autorisée.

**Problèmes courants :** l&#39;utilisateur du chemin d&#39;accès n&#39;est pas l&#39;utilisateur connecté, une valeur de canal ou de page n&#39;est pas valide ou le service de notification ne peut pas retourner les données demandées. Vérifiez d’abord l’utilisateur et les filtres. Les notifications reflètent les événements et les canaux qui ont été activés ; utilisez les enregistrements d’inscription ou de réussite pour générer des rapports sur l’historique de l’apprentissage.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de vérifier le public de l’événement ; utilisez uniquement les notifications de l’utilisateur connecté.
3. Pour les rappels de cours, demandez à l&#39;administrateur ou à l&#39;auteur de vérifier les alertes de notification de l&#39;instance.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 23

**GET /users/{userId}/userSkills**

Répertoriez les enregistrements de progression/réussite des compétences de l’utilisateur cible. Il ne s’agit pas d’une liste de toutes les définitions de compétence de compte et elle n’est pas identique aux intérêts en matière de compétence.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 20 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec chaque enregistrement, telles que `skill`, `skillLevel` et `learnerBadge` |
| `page[offset]` | requête/entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à afficher dans la page |
| `page[limit]` | requête/entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; jusqu&#39;à 100 peuvent être acceptés lorsque `include` n&#39;est pas utilisé |
| `restrictPageLimitIncludes` | query/boolean | Facultatif ; `false` | Les deux | Réservé. Il n&#39;a aucun effet ; laissez-le désactivé |
| `sort` | requête/chaîne | Facultatif ; `"dateAchieved"` | Les deux | Type de tri à appliquer aux résultats. Autorisé : `dateAchieved`, `-dateAchieved` |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont les compétences sont demandées |
| `ids` | requête/tableau | Facultatif | Les deux | ID UserSkill pour lesquels des données sont demandées. 10 identifiants maximum |

### Autorisation et ID

Les élèves ne peuvent demander que leur propre ID utilisateur. Les lectures administrateur fonctionnent toujours dans le compte. ids contient au maximum 10 **ID d&#39;enregistrement userSkill**, et non des ID de définition de compétence standard ; les ID qui n&#39;appartiennent pas à l&#39;utilisateur cible sont rejetés avec `INCORRECT_FIELD_VALUE` (« Certains des ID n&#39;appartiennent pas à l&#39;utilisateur. »).

La pagination de décalage est publiée. Le tri par défaut est dateAchived ; utilisez d&#39;abord -dateAchived pour les enregistrements les plus récents. Des dates d’accomplissement nulles/absentes peuvent se produire. Utilisez 10 de manière portable et manipulez PAGE\_LIMIT\_OVER\_MAX avec un fallback à 10. Les réponses peuvent être mises en cache, de sorte qu’une modification apportée il y a quelques instants peut ne pas apparaître immédiatement.

### Progression des compétences en lecture

skill, skillLevel, user, learnerBadge et learningObject sont des relations publiées. Un userSkill peut se connecter à un badge gagné via learnerBadge ; les détails de la définition du badge peuvent ensuite être récupérés par le biais de cette relation de récompense si elle est prise en charge. `pointsEarned` correspond aux crédits gagnés pour la compétence. Il ne s&#39;agit pas d&#39;un solde de points de ludification général, et l&#39;absence de date de réalisation n&#39;est pas automatiquement une demande échouée.

**Réussite :** tableau userSkill avec ressources incluses sélectionnées. **Échecs :** incompatibilité entre l&#39;élève et l&#39;utilisateur, incompatibilité de propriété entre l&#39;attribution et les compétences de l&#39;ID, ID surdimensionnés, inclusion/tri/page non valide, utilisateur de compte ou enregistrement de compétence non disponible et échecs de chargement.

La lecture de ces enregistrements n’attribue pas de crédits et ne définit pas de niveau de compétence. Utilisez les workflows d’apprentissage/de compétences pris en charge en dehors de ce GET pour modifier les réussites ; n’inventez pas de charges de POST/PATCH à partir de la liste des champs lus.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer les enregistrements de compétence et d’élève.
3. Demandez à l’auteur de vérifier le niveau de compétence/les affectations de crédits et que l’apprentissage concerné a été terminé.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 24

**GET /users/{userId}/userSkills/{id}**

Lire un enregistrement userSkill pour l’utilisateur cible. L’ID est un identifiant d’enregistrement de compétence spécifique à l’élève renvoyé par la liste userSkills, et non l’ID de la définition de compétence.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | admin:read | Non publié |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | requête/chaîne | Facultatif | Les deux | Ressources associées à retourner avec l’enregistrement, telles que `skill`, `skillLevel` et `learnerBadge` |
| `userId` | chemin/chaîne | Obligatoire | Les deux | ID de l’utilisateur dont l’enregistrement de compétence est demandé |
| `id` | chemin/chaîne | Obligatoire | Les deux | L’ID du userSkill pour lequel les détails sont demandés |

### Identité et réponse

L’API vérifie que l’ID userSkill appartient à l’utilisateur du parcours et, pour le contexte de l’élève, que l’utilisateur du parcours est l’appelant. Un jeton d’administration ne renonce pas à la cohérence enregistrement/utilisateur. Considérez l’ID comme une chaîne opaque ; ne le créez pas en joignant des ID d’utilisateur et de compétence.

**Réussite :** ressource userSkill plus les données skill/skillLevel/learnerBadge demandées, le cas échéant. dateAchived, pointsEarned et relations décrivent l&#39;enregistrement, et non un seuil « expert » universel ou un portefeuille de ludification.

**Échecs :** incompatibilité utilisateur/chemin/enregistrement, enregistrement non valide ou indisponible, inclusions non valides, compte/rôle incorrect et échecs de chargement. Les valeurs USER\_MISMATCH et INCORRECT\_FIELD\_VALUE symboliques peuvent toutes deux apparaître le long de vérifications différentes ; analysez les champs d’erreur réels plutôt que d’adopter une structure de réponse d’erreur plate.

Utilisez un ID d’enregistrement renvoyé par le point de terminaison 23 à la place de l’espace réservé illustratif ci-dessous.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer que l’ID userSkill appartient à l’élève cible.
3. Demandez à l’auteur de vérifier la configuration de compétence/crédit concernée si l’accomplissement attendu est manquant.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## Point de terminaison 25

**POST /users/externalGamificationPoint**

Ajoutez des points de ludification gagnés dans un système externe au compte ALM de l’élève identifié via une écriture administrative. Il s’agit d’un workflow d’événement additif et non d’un paramètre général pour les totaux de points.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | Non pris en charge | Non applicable |
| Administrateur | admin:write | Non publié |

### Paramètres

Aucun chemin d’accès ni paramètre de requête ; envoyez le corps JSON ci-dessous.

### Charge utile et limites JSON plates

| Propriété | Exigence/validation |
| --- | --- |
| userId | Ciblez l’ID de l’élève du compte sous forme de chaîne. L’API ne vérifiant pas l’existence de l’utilisateur, confirmez d’abord l’ID avec une API utilisateur |
| eventTime | Obligatoire : horodatage ISO 8601 pour l’événement de gain externe réel. Une valeur non analysable n&#39;est pas rejetée ; les points sont enregistrés au 1970-01-01. Les valeurs valides sont tronquées à des secondes entières |
| points | Nombre entier compris entre 1 et 100000 |
| source | Chaîne obligatoire, maximum **128 caractères**. Une valeur manquante renvoie « 128 caractères maximum sont autorisés dans la source » ; une chaîne vide est acceptée |

La prose de référence dit « trois attributs obligatoires », mais en énumère quatre. Fournissez **les quatre**. Il n&#39;y a pas d&#39;enveloppe de données JSON:API et aucune propriété ID externe/clé de prévention dupliquée publiée par événement dans cette payload.

Envoyez une valeur ISO 8601 `eventTime` valide, un entier JSON pour `points`, des valeurs de chaîne pour `userId` et `source` et une valeur `source` en moins de 128 caractères. Validez-les dans votre application avant de publier. L&#39;API ne rejette pas un `eventTime` mal saisi, de sorte que les points seraient enregistrés en mode silencieux à 1970-01-01, et une valeur `userId` ou `source` autre qu&#39;une chaîne, ou une valeur `points` manquante, provoque une erreur de serveur générique plutôt qu&#39;un message clair.

### Configuration, doublons et vérifications des résultats

L’activation de la ludification, les paramètres des élèves internes/externes, la portée/confidentialité et l’intégration des récompenses prévue déterminent la présentation/l’éligibilité au compte. L’attribution de points n’émet pas de badge, ne termine pas un cours, n’ajoute pas un intérêt pour les compétences ou n’inscrit pas l’élève. N’utilisez pas le point de terminaison pour émuler toutes les règles de tâche de ludification native.

Conservez votre propre identifiant d’événement externe stable et un journal de traitement durable, sans prétendre que votre clé d’événement est dédupliquée de manière native par ALM. La relecture d’une demande peut dupliquer des points. La source du tampon temporel plus n’est pas une clé de prévention des doublons documentée. Un délai d’expiration après la publication est un résultat de transaction inconnu, et non la preuve qu’aucun point n’a été appliqué.

**Réussite :** l&#39;API renvoie un corps vide ; la référence répertorie 200. N’exigez pas de ressource utilisateur/points ni d’ID de transaction renvoyé. Lisez les totaux/rapports autorisés pertinents pour confirmer le résultat conformément au workflow de récompense pris en charge. **Échecs :** rôle incorrect, points en dehors de 1 à 100000, source manquante ou trop longue, valeur `userId` ou `source` non-chaîne, valeur `points` manquante et erreurs de stratégie de compte. Les entrées non valides doivent être empêchées localement même lorsque les diagnostics du serveur sont génériques.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de cocher Ludification > Paramètres et les enregistrements d’événement/récompense externes pour l’élève.
3. Aucune modification du contenu de l’auteur n’est nécessaire. Corrigez le corps de l’événement et vérifiez qu’une attribution a déjà réussi avant de le renvoyer.

### Exemples

#### Ajout de points d’un événement d’apprentissage de test

**Avant le test :** sélectionnez **Administrateur** et autorisez avec `admin:write`. Remplacez l&#39;ID d&#39;élève et `eventTime` par l&#39;élève de test et l&#39;heure réelle de l&#39;événement en UTC. Envoyez `points` sous forme de nombre entier de 1 à 100000 et utilisez un `source` de 128 caractères au maximum. Demandez à l’administrateur de confirmer la configuration de ludification prévue.

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**Vérifiez le résultat :** une réponse réussie peut être vide. Vérifiez que les points ont été appliqués avant de renvoyer un événement.

## Point de terminaison 26

**POST/avatar**

Remplacez l’avatar de l’élève connecté par une image que vous fournissez par URL. L’opération agit sur l’élève propriétaire du jeton. Il n’y a pas d’ID utilisateur dans le chemin.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 20 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

Aucun chemin d’accès ni paramètre de requête ; envoyez le corps JSON ci-dessous.

### Corps de la demande

| Propriété | Type | Exigence |
| --- | --- | --- |
| `imageUrl` | chaîne | Obligatoire. URL de la nouvelle image d’avatar. La référence API la décrit comme une URL S3 |

Envoyez un objet JSON plat avec l&#39;attribut unique `imageUrl`. Il n&#39;existe aucun wrapper JSON:API `data`. Un corps sans `imageUrl` non vide est rejeté avec HTTP 400, le titre `Bad request. Check url, params and headers` et le message `Missing attribute imageUrl in the request body`.

### Résultat

**Réussite :** HTTP 200 avec la ressource `user` de l&#39;élève (`data.type` est `user`). Lisez `data.attributes.avatarUrl` dans la réponse, puis relisez le profil avec `GET /user` pour confirmer l&#39;avatar stocké. Cette opération n&#39;a pas de paramètre `include`.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Vérifiez que le corps est un objet JSON avec un `imageUrl` non vide et que l&#39;URL de l&#39;image est une URL que le service peut lire.
3. Aucun paramètre Administrateur ou Auteur ne corrige un `imageUrl` manquant. Corrigez la demande. Demandez à l&#39;administrateur d&#39;intégration de vérifier l&#39;autorisation `learner:write` si la réponse est HTTP 401.

### Exemples

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:write`. Utilisez une URL d’image à partir du stockage que vous contrôlez et remplacez l’URL d’exemple.

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**Réponse abrégée**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**Vérifiez le résultat :** confirmez `data.attributes.avatarUrl`, puis appelez `GET /user`. La valeur `avatarUrl` dans la réponse est l’URL renvoyée par Learning Manager ; elle ne doit pas nécessairement être égale à `imageUrl` que vous avez envoyé.

## Point de terminaison 27

**DELETE/avatar**

Supprimez l’avatar de l’élève connecté. L’opération agit sur l’élève propriétaire du jeton. Il n’y a pas d’ID utilisateur dans le chemin.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 15 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

Aucun paramètre de chemin, de requête ou de corps.

### Résultat

**Réussite :** HTTP 200 avec la ressource `user` de l&#39;élève (`data.type` est `user`). Le service efface l’URL de l’avatar. Lisez `GET /user` ultérieurement et confirmez que `avatarUrl` est vide avant de mettre à jour l&#39;interface. Si l&#39;utilisateur est introuvable, la requête renvoie HTTP 400 avec le message `User doesn't exist`.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. N&#39;envoyez pas de corps. Vérifiez que le jeton appartient à l’élève dont vous avez l’intention de supprimer l’avatar et qu’il contient `learner:write`.
3. Aucun paramètre d’administrateur ou d’auteur ne modifie cette opération. Un jeton d’administration ne peut pas supprimer l’avatar d’un autre élève par ce chemin.

### Exemples

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Vérifiez le résultat :** appelez `GET /user` et confirmez que `data.attributes.avatarUrl` est vide.

## Point de terminaison 28

**GET /users/{id}/calendar**

Répertoriez les sessions planifiées dans le calendrier d’un élève. Choisissez un mois, un trimestre, une année avec un mois ou le mois en cours. Par défaut, la réponse contient uniquement la session la plus ancienne de chaque cours ; définissez `filter.allSessions=true` pour recevoir chaque session.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 12 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Gestion | ID utilisateur de l’élève. Utiliser l&#39;ID de l&#39;élève connecté de `GET /user` |
| `include` | requête/chaîne | Facultatif | Gestion | Ressources associées à retourner avec chaque session. Relations : `course`, `containerLO`, `instructors`, `room` |
| `month` | requête/entier | Facultatif | Gestion | Le mois à répertorier, de 1 à 12 |
| `year` | requête/entier | Facultatif | Gestion | Année à répertorier. Nécessite `month`. La période peut commencer au plus 2 ans après le mois en cours |
| `quarter` | requête/entier | Facultatif | Gestion | Quart à répertorier, de 1 à 4. Les trimestres suivent la date de début financier configurée par l’administrateur pour le compte. Ne pas combiner avec `month` |
| `currentMonthOnly` | query/boolean | Facultatif ; `false` | Gestion | `true` répertorie uniquement le mois en cours. Ne pas combiner avec `month`, `year` ou `quarter` |
| `filter.allSessions` | query/boolean | Facultatif ; `false` | Gestion | `true` renvoie chaque session. `false` renvoie uniquement la première session de chaque cours |
| `filter.catalogIds` | requête/tableau | Facultatif | Gestion | ID de catalogue séparés par des virgules. Limite la liste aux cours de ces catalogues que l’élève peut voir. Le filtre est ignoré lorsque la liste inclut le catalogue par défaut du compte |

### Règles de fenêtre et validation

- `month` sans `year` utilise l&#39;année en cours lorsque le mois est le mois en cours ou ultérieur (UTC) et l&#39;année suivante lorsque le mois est antérieur au mois en cours.
- `year` sans `month` renvoie HTTP 400 avec le message `Month must be provided when year is specified.`
- Une fenêtre plus de 2 ans après le mois en cours renvoie HTTP 400 avec le message `Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.`
- `currentMonthOnly=true` avec `month`, `year` ou `quarter` renvoie HTTP 400 avec le message `currMonthOnly parameter cannot be used with month, year, or quarter parameters.`
- `month` avec `quarter` renvoie HTTP 400 avec le message `Both quarter and month field can not be set.`

Ces erreurs de validation utilisent le titre `Bad request. Check url, params and headers`, avec le message dans `source.info`.

### Résultat

**Réussite :** une liste de `userCalendar` ressources, triée par `dateStart` avec la première session en premier. Voir [Session de calendrier (`userCalendar`)](#calendar-session-usercalendar) pour les champs. L&#39;entrée `id` est une valeur opaque ; ne l&#39;utilisez pas comme ID de session, de cours ou d&#39;inscription. Lire `courseType`, `sessionName`, `dateStart` et `dateEnd` pour l&#39;affichage. Utilisez `enrolled` et `enrolledToCourseInstance` pour indiquer à une session de l’instance de l’élève qu’elle provient d’une session d’une autre instance du même cours.

- Les sessions d’un cours qui utilise une inscription nommée par le responsable apparaissent uniquement pour les instances dans lesquelles l’élève est inscrit.
- Un tableau `data` vide n&#39;est pas la preuve que l&#39;élève n&#39;a pas de session. L&#39;échec de la lecture du calendrier peut renvoyer une liste vide, et la fenêtre `filter.catalogIds` et les inscriptions de l&#39;élève réduisent également le résultat.
- La liste ne contient aucun paramètre de pagination. Réduisez la fenêtre au lieu de demander plus d&#39;enregistrements.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Comparez les paramètres de la fenêtre avec les règles ci-dessus et envoyez une fenêtre à la fois. Demandez à l’administrateur de confirmer les inscriptions de l’élève et l’accès au catalogue, ainsi que la date de début financier du compte pour les trimestres.
3. Aucune modification du contenu Auteur n’est nécessaire pour corriger une fenêtre. Vérifiez les sessions de cours avec l’auteur uniquement lorsqu’une session attendue est manquante dans l’inscription de l’élève.

### Exemples

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:read`. Remplacez l’ID utilisateur par l’ID de l’élève connecté.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse abrégée**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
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

**Vérifiez le résultat :** lisez `data[].attributes` pour chaque session. Résolvez la liaison `course` uniquement lorsque vous avez demandé `include=course`, correspondant à `type` et `id` dans `included`.

## Point de terminaison 29

**GET /users/userNotifications/{id}**

Lire une notification par son ID. Utilisez-le pour ouvrir une notification trouvée dans la liste de notifications (Point de terminaison 22).

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Gestion | ID de notification, tel que renvoyé par `GET /users/{userId}/userNotifications` |
| `language` | requête/chaîne | Facultatif ; `"en_US"` | Gestion | Langue du message de notification. Autorisé : `en_US`, `de_DE`, `fr_FR`, `es_ES`, `zh_CN`, `it_IT`, `pt_BR`, `ja_JP` |

### Comportement et résultat

Le chemin n&#39;a pas d&#39;ID utilisateur : il s&#39;agit de `/users/userNotifications/{id}`. Utilisez un ID de la liste de notifications de l’élève connecté.

**Réussite :** HTTP 200 avec une ressource `userNotification`. Voir [Notification utilisateur (`userNotification`)](#user-notification-usernotification) pour les champs. Le message utilise les mêmes variables `#idX`, `#typeX` et `#nameX` que la liste, et `modelIds`, `modelTypes` et `modelNames` sont des attributs et non des relations. Ce GET ne marque pas la notification comme lue et ne comporte aucun paramètre `include`. Un ID inconnu renvoie HTTP 400 avec le code `OBJECT_DOESNT_EXIST` et l&#39;ID dans `source.info`.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Copiez l’ID de notification à partir de la réponse de liste et n’ajoutez pas d’ID utilisateur au chemin.
3. Demandez à l’administrateur de vérifier le public de l’événement s’il n’existe pas de notification attendue. Aucune modification du contenu de l’auteur n’est nécessaire.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse abrégée**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## Point de terminaison 30

**PATCH /users/{userId}/userNotifications/{id}**

Définissez l’état de lecture d’une notification et indiquez si l’élève a effectué l’action demandée par la notification.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 60 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Gestion | ID utilisateur de l’élève connecté |
| `id` | chemin/chaîne | Obligatoire | Gestion | L’ID de notification, tel que renvoyé par la liste des notifications |
| corps | body / Objet JSON:API-style | Obligatoire | Gestion | Le corps `userNotification` décrit ci-dessous |

### Corps de la demande

| Propriété | Exigence/validation |
| --- | --- |
| `data.id` | ID de notification |
| `data.type` | `userNotification` |
| `data.attributes.read` | Valeur booléenne obligatoire. Un corps sans `read` est rejeté avec HTTP 400 |
| `data.attributes.actionTaken` | Valeur booléenne facultative. `true` enregistre que l’élève a effectué l’action |
| `data.attributes.announcement` | Ignoré. Ne comptez pas sur cette opération pour modifier les données de l&#39;annonce |

Envoyez uniquement `read` et, si nécessaire, `actionTaken`. Les autres attributs de notification retournés par une lecture ne sont pas des modifications.

### Résultat et erreurs

**Réussite :** HTTP 204 avec un corps vide (la référence API répertorie 200). N’analysez pas un corps JSON et lisez à nouveau la notification (Point de terminaison 29) pour confirmer le nouvel état.

**Échecs :** un `userId` autre que l&#39;élève connecté renvoie HTTP 401 avec le titre `Unauthorized Access` et le message `Logged in user is not same as requested user!`. Un ID de notification inconnu renvoie HTTP 400 avec le code `OBJECT_DOESNT_EXIST`.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Utilisez `GET /user` pour confirmer l’ID de l’élève connecté, puis utilisez-le dans le chemin d’accès. Un jeton d’administration ne modifie pas la notification d’un autre élève.
3. Envoyez `Content-Type: application/vnd.api+json;charset=UTF-8` avec un corps contenant `data.attributes.read`. Aucun paramètre d’administrateur ou d’auteur ne modifie cette opération.

### Exemples

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:write`. Utilisez un ID de notification de votre propre liste de notifications.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**Vérifier le résultat :** une réponse réussie est vide. Lisez `GET /users/userNotifications/5403117` et vérifiez `read` et `actionTaken`.

## Point de terminaison 31

**PUT /users/{userId}/userNotificationsMarkRead**

Marquez plusieurs notifications lues dans une seule demande.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 5 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `userId` | chemin/chaîne | Obligatoire | Gestion | ID utilisateur de l’élève connecté. L&#39;ID d&#39;un autre utilisateur renvoie `USER_MISMATCH` (HTTP 400) |
| corps | body/tableau JSON | Obligatoire | Gestion | ID de notification pour marquer comme lu |

### Corps de la demande

Envoyez un tableau JSON de chaînes d’ID de notification. Cette opération n&#39;utilise pas d&#39;objet `data` et utilise un type de contenu différent des autres opérations d&#39;écriture de ce guide :

```http
Content-Type: application/json;charset=UTF-8
```

La référence indique 5 tr/min, le taux le plus bas parmi les opérations de notification. Par conséquent, marquez un lot d&#39;ID dans une demande au lieu d&#39;envoyer une demande pour chaque ID. Envoyez des ID que votre application lira à partir de la liste de notification propre à l’élève.

### Résultat et erreurs

**Réussite :** HTTP 204 avec un corps vide (la référence API répertorie 200). N’analysez pas le corps d’un fichier JSON. Lisez la liste de notifications avec `read=false` pour confirmer les notifications qui ne sont toujours pas lues.

**Échecs :** un `userId` autre que l&#39;élève connecté renvoie HTTP 400 avec le titre `User mismatch`.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Vérifiez que le corps est un tableau JSON brut et que `Content-Type` est de type `application/json;charset=UTF-8`, et non de type de média JSON:API.
3. Aucun paramètre d’administrateur ou d’auteur ne modifie cette opération. Utilisez `GET /user` pour confirmer l’ID de l’élève connecté.

### Exemples

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:write`. Remplacez les ID par des ID de notification de votre propre liste.

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
["5403117", "5403118"]
```

**Vérifier le résultat :** une réponse réussie est vide. Répertoriez les notifications avec `read=false` et confirmez que les ID ne sont plus renvoyés.

## Point de terminaison 32

**GET /userSettings**

Lisez les paramètres de l’élève connecté. Cette opération renvoie un groupe de paramètres : les paramètres d’e-mail « Do-not-disturb » (DND).

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

Aucun paramètre de chemin, de requête ou de corps. L’opération résout l’élève connecté.

### Résultat

**Réussite :** HTTP 200 avec une ressource `userSetting`. Voir [Paramètre utilisateur (`userSetting`)](#user-setting-usersetting) pour les champs. Lire `data.id` (l’ID utilisateur de l’élève suivi de `_setting`) et `data.attributes.dndSetting`. Chaque valeur DND est une valeur booléenne ; `true` bloque ce type d&#39;e-mail.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Vérifiez que le jeton est un jeton d’élève avec `learner:read`. Un jeton administrateur ne peut pas lire les paramètres d’un élève via ce chemin.
3. Aucun paramètre d’administrateur ou d’auteur ne modifie cette opération.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse abrégée**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## Point de terminaison 33

**PATCH /userSettings**

Modifiez les paramètres de courrier électronique « Ne pas déranger » (NPD) de l’élève connecté. La mise à jour est partielle : seuls les paramètres que vous envoyez sont modifiés.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:write | 15 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

Aucun chemin d&#39;accès ni paramètre de requête ; envoyez le corps JSON:API-style ci-dessous.

### Corps de la demande

| Propriété | Exigence/validation |
| --- | --- |
| `data.id` | Obligatoire. `id` renvoyé par `GET /userSettings` : l’ID utilisateur de l’élève connecté suivi de `_setting`. Un `id` manquant renvoie HTTP 400 avec le titre `Data object missing` et le message `userSetting id not found`. Un `id` pour un autre utilisateur renvoie `USER_MISMATCH` |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | Objet requis. Envoyez une ou plusieurs valeurs parmi `blockDirectEmail`, `blockDirectReportsEmail`, `blockEscalationEmailToMgr` et `blockSkipLevelReportsEmail`, chacune en tant que valeur booléenne. Seules les valeurs que vous envoyez changent |

Un corps sans valeur DND prise en charge est rejeté avec HTTP 400, le titre `Bad request. Check url, params and headers` et le message `Either some of the DND settings are not allowed or request payload not provided`.

### Résultat

**Réussite :** HTTP 200 avec la ressource `userSetting` mise à jour. Lisez `data.attributes.dndSetting` pour confirmer les valeurs.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Lisez `GET /userSettings` et copiez son `data.id` dans le corps. Envoyez des booléens sous la forme `true` ou `false`, et non sous forme de chaînes.
3. Aucun paramètre d’administrateur ou d’auteur ne modifie cette opération. Un jeton d’administration ne peut pas modifier les paramètres d’un élève via ce chemin.

### Exemples

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:write`. Utilisez `id` de votre propre réponse `GET /userSettings`.

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**Vérifiez le résultat :** lisez la réponse ou appelez `GET /userSettings` et confirmez que `blockDirectEmail` est `true` et que les autres valeurs sont inchangées.

## Point de terminaison 34

**GET /loResourceGrades/{id}**

Lire un résultat de niveau module pour l’élève connecté : temps passé, statut de réussite, progression et score d’une ressource d’objet d’apprentissage (module) dans une inscription.

| Contexte | Autorisations | Tarif annoncé |
| --- | --- | --- |
| Gestion | élève:read | 15 tr/min |
| Administrateur | Non pris en charge | Non applicable |

### Paramètres

| Paramètre | Emplacement / type | Obligatoire/par défaut | Disponible pour | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `id` | chemin/chaîne | Obligatoire | Gestion | ID `learningObjectResourceGrade`. Lisez-le à partir de `data.relationships.loResourceGrades.data[]` sur `GET /enrollments/{id}?include=loResourceGrades` (l’opération d’inscription de l’élève dans le guide des objets d’apprentissage). Utiliser l’ID tel qu’il est renvoyé |

### Comportement et résultat

**Réussite :** HTTP 200 avec une ressource `learningObjectResourceGrade`. Voir [Niveau de ressource (`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade) pour les champs et suivez `relationships.loResource` pour identifier le module. Ne créez pas d&#39;ID de grade à partir d&#39;autres ID et ne divisez pas l&#39;un d&#39;entre eux pour trouver son module. Une note qui appartient à un autre utilisateur renvoie HTTP 400 avec le titre `User mismatch` et le message `Requested grade for another user!`. Cette opération n&#39;a pas de paramètre `include`, et il s&#39;agit d&#39;une lecture : l&#39;écriture de niveau administrateur dans le point de terminaison 21 est une opération différente.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Lisez à nouveau l’inscription de l’élève avec `include=loResourceGrades` et copiez l’ID de niveau à partir du même jeton d’élève.
3. Demandez à l’administrateur de confirmer l’inscription de l’élève dans l’instance prévue. Demandez à l&#39;auteur de vérifier le module uniquement lorsque l&#39;inscription n&#39;a pas de note pour un module que vous attendez.

### Exemples

**Avant le test :** sélectionnez **Élève** et autorisez avec `learner:read`. Remplacez l&#39;espace réservé par un ID de niveau renvoyé par l&#39;inscription de l&#39;élève.

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**Réponse abrégée**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## Résolution des erreurs

Vérifiez l’état de la réponse et les informations d’erreur renvoyées avec la demande. Les détails de l&#39;erreur peuvent apparaître dans `code`, `title`, `source.info` ou `meta` ; toutes les réponses ne contiennent pas les mêmes champs. Faites correspondre le message aux étapes ci-dessous.

Les erreurs de validation de requête utilisent généralement HTTP 400 et les vérifications de rôle d’API utilisent HTTP 401. Les défaillances de service peuvent renvoyer d&#39;autres états, y compris HTTP 503 ; ne classifiez pas chaque 5xx comme réponse de passerelle uniquement. Inspect affiche le statut HTTP réel et les champs d’erreur disponibles.

**Important :** corrigez les échecs de validation identifiables avant de réessayer. Un HTTP 400 générique n&#39;identifie pas en lui-même la cause ; inspectez le message et la configuration cible plutôt que de supposer que chaque défaillance de ce type est permanente. Ne répétez pas une modification de points, de grade, de réinitialisation ou d&#39;inscription sans vérifier le résultat précédent.

### Jeton d&#39;accès ou problème de connexion (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Vérifiez que la demande inclut `Authorization: Bearer <access-token>` et que le jeton appartient au compte régional approprié. Actualisez un jeton expiré via le flux OAuth pris en charge.
2. Un jeton dont les autorisations accordées ne correspondent pas au rôle requis par le point de terminaison est également rejeté avec HTTP 401. Demandez à l&#39;**administrateur d&#39;intégration** d&#39;ouvrir **Applications**, sélectionnez l&#39;application et vérifiez ses autorisations d&#39;élève ou d&#39;administrateur. Demandez à l&#39;**administrateur** de confirmer que la personne autorisant l&#39;application dispose du rôle requis et d&#39;un compte actif.
3. Appelez `GET /user` avec le jeton pour confirmer l’utilisateur connecté avant de répéter la demande d’origine. Un auteur n’a pas besoin de modifier le contenu du cours pour résoudre un problème de jeton.

### L&#39;application n&#39;est pas autorisée à utiliser cette opération (HTTP 401 ou HTTP 403)

1. Vérifiez le tableau d&#39;autorisations du point de terminaison. Un jeton d’élève ne devient pas un jeton d’administrateur lorsque vous modifiez un ID utilisateur dans l’URL.
2. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier les autorisations de l&#39;application dans **Applications**. Demandez à l&#39;**administrateur** de confirmer le rôle d&#39;utilisateur prévu dans **Utilisateurs** et l&#39;accès approuvé pour cette intégration.
3. Utilisez une opération prise en charge pour ce rôle. N’accordez pas un accès plus large à un élève simplement pour contourner une restriction de point d’entrée.

### Enregistrement non disponible (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Vérifiez l’hôte et le compte régionaux, puis copiez l’ID à partir d’une réponse de liste autorisée. Utilisez l’ID complet et le type de ressource approprié. Un enregistrement manquant ou masqué renvoie HTTP 400 au lieu de 404.
2. Demandez à l&#39;**administrateur** de confirmer que l&#39;utilisateur ou l&#39;élément existe dans le compte et que l&#39;élève dispose de l&#39;accès prévu.
3. Demandez à l&#39;**auteur** de confirmer que le contenu est publié et que l&#39;instance prévue est disponible. Si l’enregistrement est supprimé intentionnellement, retiré ou n’est pas partagé avec cet élève, utilisez l’enregistrement disponible approprié au lieu de retenter le même ID.

### L&#39;utilisateur et l&#39;enregistrement ne correspondent pas (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` ou un message de propriété)

1. Utiliser `GET /user` pour identifier l&#39;appelant actuel. Pour un auto-accès réservé aux élèves, utilisez cet ID utilisateur. Pour une demande d’administrateur, vérifiez que l’inscription, le badge ou l’enregistrement de compétence appartient à l’utilisateur dans l’URL.
2. Demandez à l&#39;**administrateur** de confirmer l&#39;élève prévu dans **Utilisateurs** et, le cas échéant, l&#39;inscription ou la réussite de cet élève. Copiez les ID d’enregistrement à partir de l’API de lecture spécifique à l’utilisateur au lieu de les créer.
3. Corrigez la paire utilisateur/enregistrement et réessayez. Pour le point de terminaison des notifications, utilisez l’ID de l’appelant actuel même avec un jeton d’administrateur ; un changement de rôle d’auteur ou d’interface utilisateur ne peut pas supprimer cette restriction de point de terminaison.

### Les informations requises sont manquantes (`DATA_OBJECT_MISSING`, `FILED_MISSING`, `MISSING_PARAM` ou paramètre manquant)

1. Comparez la demande avec l’exemple de point de terminaison. Fournissez les valeurs de chemin/requête requises et la structure de corps correcte. Certaines écritures utilisent un objet `data` ; les transactions de point utilisent un objet JSON plat.
2. Si un champ utilisateur est manquant, demandez à l&#39;**administrateur** de vérifier le profil requis et les informations de champ actif pour ce compte. Pour obtenir des informations sur le cours ou l&#39;instance manquants, demandez à l&#39;**auteur** ou à l&#39;**administrateur** de confirmer le contenu et l&#39;instance prévus.
3. Envoyez la demande corrigée. La modification d’un paramètre d’interface utilisateur n’est pas requise lorsque le problème est simplement un paramètre ou un champ de corps omis.

### Valeur ou type de données non accepté (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` ou HTTP 400)

1. Vérifiez le nom du champ, la casse, les valeurs autorisées et le type JSON dans la table de point de terminaison. Envoyez un nombre sous forme de nombre, un booléen sous forme de `true` ou de `false` et des ID sous forme de chaînes.
2. Si la valeur provient de la configuration du compte, demandez à l&#39;**administrateur** de confirmer le nom du champ et les choix autorisés. S&#39;il fait référence à un cours, un module, une compétence ou une instance, demandez à l&#39;**auteur** de vérifier que l&#39;élément est configuré comme prévu.
3. Récupérez les nouveaux ID via l’API de lecture appropriée et réessayez une fois la demande corrigée. Ne modifiez pas les paramètres de compte sans lien pour transmettre une valeur non valide.

### Chemin d&#39;accès aux informations associées non disponible (`MODEL_PATH_DOESNT_EXIST`)

1. Supprimez `include` et vérifiez que l&#39;appel de base a réussi. Vérifiez que le point de terminaison et le rôle prennent en charge `include`.
2. Utilisez les relations de réponse et le modèle dans la référence API Swagger pour ajouter une relation à la fois. Utilisez uniquement des noms de relation, et non `data`, `included`, des noms d&#39;attributs ou des ID.
3. Si le chemin d&#39;accès est valide mais qu&#39;une valeur associée est vide, demandez à l&#39;**auteur** de vérifier la compétence, le badge, l&#39;instance ou l&#39;association de contenu applicable. Demandez à l&#39;**administrateur** de vérifier l&#39;accès. Un changement de configuration ne peut pas rendre valide un nom de relation non pris en charge.

### Le chemin d&#39;accès d&#39;inclusion est trop long (`TOO_LONG_MODEL_PATH`)

1. Comptez les noms des relations séparées par des points dans chaque chemin d’accès inclus séparé par des virgules. Limitez chaque tracé à sept segments.
2. Fractionner une longue demande en une inclusion plus petite et un appel détaillé pris en charge séparément. Conservez les mêmes autorisations de compte et d’utilisateur.
3. Aucune modification de l’interface utilisateur Administrateur ou Auteur n’est nécessaire pour la longueur du chemin. Confirmez l&#39;accès séparément si la demande plus courte ne peut toujours pas récupérer l&#39;élément associé.

### Trop d&#39;ID ont été fournis (`BAD_REQUEST`; message : le nombre maximal d&#39;ID pouvant être transmis à la fois est de 10)

1. Comptez les ID envoyés, y compris les doublons. Limitez chaque demande à 10 identifiants au maximum et utilisez le format de liste exact requis par le point de terminaison.
2. Supprimez les entrées vides, les crochets ou les guillemets des listes de requêtes séparées par des virgules. Conservez les tableaux JSON réels uniquement là où le corps de la demande s’y attend.
3. Divisez les recherches plus importantes en lots. Aucun paramètre d’administrateur ou d’auteur n’augmente cette limite de demande.

### Le format de page demandé est trop grand (`PAGE_LIMIT_OVER_MAX`)

1. Définissez `page[limit]=10` et réessayez. Toute demande avec `include` est limitée à 10 enregistrements par page.
2. Conservez le même rôle, les mêmes filtres et les mêmes valeurs de continuation prises en charge lors de la lecture des pages suivantes. Vérifiez la référence de l&#39;API Swagger avant d&#39;utiliser une page plus grande sans `include`.
3. Aucun paramètre de contenu ne doit être modifié par un administrateur ou un auteur.

### Un champ sélectionné n&#39;est pas reconnu (`INCORRECT_FIELD_KEY` ou `INCORRECT_FIELD_VALUE`)

1. Vérifiez `fields[resourceType]` et les noms de champ sélectionnés dans la référence API Swagger. Un attribut est lu à partir de `attributes` ; il ne s&#39;agit pas automatiquement d&#39;une relation `include`.
2. Si vous travaillez avec des champs utilisateur personnalisés, demandez à l&#39;**administrateur** de confirmer leurs noms exacts et les valeurs autorisées. Pour le contenu translaté manquant, demandez à l&#39;**auteur** de vérifier l&#39;entrée de langue pour le cours ou le programme d&#39;apprentissage.
3. Corrigez la sélection ou supprimez-la pour inspecter la réponse standard. Une erreur de type orthographe ou ressource doit être corrigée dans la demande, et non en modifiant les autorisations d’un élève.

### L&#39;ordre de tri sélectionné n&#39;est pas pris en charge (`INCORRECT_SORT_FIELD` ou `SORT_FIELD_NOT_SUPPORTED`)

1. Utilisez l’une des valeurs de tri répertoriées pour le point de terminaison et le rôle. Ne supposez pas que tous les tris prennent en charge un signe moins.
2. Demandez à l&#39;**administrateur** de vérifier l&#39;inscription de l&#39;élève et à l&#39;**auteur** de vérifier les dates d&#39;instance pertinentes uniquement lorsque les données attendues sont manquantes ; un tri qui n&#39;est pas répertorié pour le point de terminaison ne peut pas être activé par une modification de l&#39;interface utilisateur.
3. Choisissez un autre tri pris en charge. La modification de l&#39;échéance d&#39;un cours n&#39;active pas un tri non disponible pour ce point de terminaison ou ce rôle. Sur `/users` et dans la liste des membres du groupe, le tri `name` est rejeté, sauf si le tri par nom hérité est activé pour le compte.

### Les filtres ne peuvent pas être combinés (`INCORRECT_FILTER`, `FILED_UNEXPECTED` ou `BAD_REQUEST`)

1. Commencez par l’appel de base et ajoutez des filtres un par un. Suivez les règles de point de terminaison pour les ID, la ludification et les types compétence-intérêt.
2. Demandez à l&#39;**administrateur** de vérifier les valeurs de compte utilisées par le filtre, telles que les groupes d&#39;utilisateurs ou les paramètres de ludification.
3. Utilisez des demandes distinctes pour les sélections incompatibles. Un paramètre d’interface utilisateur ne peut pas rendre valide une combinaison de filtres non prise en charge.

### Le corps, la méthode ou les en-têtes de la requête sont incorrects (HTTP 400 ; d’autres états HTTP peuvent également se produire)

HTTP 400 peut utiliser `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` ou `Invalid format supplied for attributes/body, please check your input payload`. Corrigez la demande en fonction du titre et des informations renvoyés.

1. Vérifiez la méthode HTTP, l&#39;URL, l&#39;en-tête `Accept` et l&#39;exemple de requête du point de terminaison. Pour un corps JSON, utilisez le type de contenu requis et un fichier JSON valide.
2. Ne déplacez pas les paramètres de requête dans un corps JSON et n&#39;ajoutez pas d&#39;enveloppe `data` à une opération de corps plat. Vérifiez les types de relation et les ID de chemin/corps requis.
3. Aucune modification du contenu Auteur ou Administrateur n’est requise. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier un proxy ou un intergiciel uniquement s&#39;il réécrit la méthode, les en-têtes ou le corps.

### Les demandes sont limitées (HTTP 429)

1. Suspendre les demandes et suivre `Retry-After` lorsqu&#39;il est renvoyé. Vérifiez si la limite du point d’entrée est définie sur par minute ou par heure.
2. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier les tâches parallèles, les interrogations répétées et d&#39;autres applications utilisant le même compte. Réduisez les demandes parallèles et utilisez la pagination ou les lots dans les limites prises en charge.
3. Réessayez avec un délai limité. Un auteur n’a pas besoin de modifier le contenu d’apprentissage. Pour une écriture avec un résultat incertain, vérifiez le résultat avant de l’envoyer à nouveau.

### Impossible de terminer la demande (`ERROR_OTHER`, `ERROR_INTERNAL`, `CREATION_FAILED` ou HTTP 5xx)

1. Enregistrez l’état de la réponse, le message d’erreur et l’ID de la demande. Supprimez les jetons, les secrets, les URL signées et les données personnelles avant de partager les diagnostics.
2. Pour une réponse HTTP 5xx ou un résultat inconnu après un délai d&#39;expiration, vérifiez si la modification de l&#39;utilisateur, de l&#39;inscription, de la note, de la réinitialisation ou des points a déjà pris effet avant de la répéter. Un HTTP 400 avec un nom d&#39;erreur générique n&#39;identifie pas la cause en soi. Corrigez les échecs de validation connus avant de réessayer. Par exemple, vous pouvez supprimer un utilisateur inconnu (« Utilisateur introuvable »). et une demande de niveau module dont l’élève diffère de l’utilisateur du parcours. Corrigez la demande au lieu de la retenter sans la modifier.
3. Demandez à l&#39;**administrateur** de vérifier l&#39;enregistrement cible et à l&#39;**auteur** de vérifier le contenu associé lorsque le message identifie un problème de contenu. Si le problème persiste, contactez l’assistance Adobe Learning Manager en précisant la demande et la réponse expurgées.

### Un utilisateur existe déjà ou les valeurs de profil requises ne sont pas valides (`ERROR_GENERIC`)

1. Vérifiez l&#39;adresse e-mail, `userUniqueId` et les champs personnalisés requis. Le même message, « L’ID de messagerie ou l’UUID existe déjà ou des caractères non valides dans les champs actifs », couvre un e-mail en double, un ID unique en double et des caractères non valides dans les champs actifs. Ne réessayez pas la création avec une orthographe différente simplement pour contourner une identité existante.
2. Demandez à l&#39;**administrateur** de rechercher **Utilisateurs > Interne** et **Utilisateurs > Externe**, inspectez le profil correspondant et confirmez les valeurs de champ actif correctes. Coordonnez la gestion du profil avec le propriétaire des ressources humaines, du répertoire, du fichier CSV ou du connecteur.
3. Le cas échéant, utilisez l’utilisateur existant et une mise à jour prise en charge. Un auteur n’a pas besoin de modifier le contenu du cours. Après un délai d’expiration, confirmez si l’utilisateur a été créé avant d’envoyer une autre demande de création.

### Une mise à jour de profil est rejetée ou une modification n’est pas visible

1. Faites correspondre `data.id` à l&#39;ID utilisateur d&#39;URL et envoyez uniquement les champs pris en charge pour l&#39;appelant. Un élève peut mettre à jour ses préférences prises en charge, mais pas tous les champs renvoyés dans un profil, et le PATCH administrateur modifie un ensemble différent de champs (voir Point de terminaison 8).
2. Demandez à l&#39;**administrateur** d&#39;ouvrir l&#39;affichage **Modifier le profil** de l&#39;utilisateur et de vérifier les valeurs prévues, l&#39;état du compte actuel, les champs actifs requis et le système propriétaire de ces détails. Le mot de PATCH ne modifie jamais le statut d&#39;un utilisateur ; une valeur `state` dans le corps est ignorée.
3. Relisez le profil après traitement. Si une intégration en amont restaure une valeur antérieure, résolvez le conflit de propriété des données. Aucun changement d’auteur n’est requis pour un champ de profil utilisateur ou une erreur d’autorisation.

### Une demande d’inscription est bloquée

1. Confirmez l&#39;utilisateur cible, remplissez `loId` et recherchez `loInstanceId` correspondant. Ces opérations d’inscription d’utilisateur nécessitent un accès administrateur ; la création utilise des paramètres de requête et non un corps JSON.
2. Demandez à l&#39;**administrateur** d&#39;inspecter l&#39;inscription de l&#39;élève sur le cours ou l&#39;instance de programme d&#39;apprentissage prévu et de vérifier les restrictions de siège, d&#39;échéance, d&#39;approbation ou de compte identifiées par la réponse.
3. Demandez à l&#39;**auteur** de vérifier la publication, la configuration de l&#39;instance, le type d&#39;inscription et les conditions préalables. Réessayez via le workflow pris en charge une fois la configuration prévue confirmée. La désinscription de l’assistance à la tâche et le PATCH d’inscription hors cours ne sont pas activés en modifiant les paramètres de l’interface utilisateur.

### La mise à jour de la date d&#39;accès au cours échoue

1. Utilisez le même ID d’inscription dans l’URL et le corps. Fournissez `attributes.lastAccessDate` comme horodatage ISO 8601 valide au plus tard le `2038-01-19T03:14:07.000Z`.
2. Demandez à l&#39;**administrateur** de confirmer l&#39;inscription au cours de l&#39;élève et la date de fin prévue de l&#39;accès au contenu. Il ne s’agit pas d’un horodatage consulté pour la dernière fois ou d’une mise à jour d’achèvement générale.
3. Corrigez la date ou la cible dans la demande et lisez à nouveau l’inscription. Un auteur n’a pas besoin de modifier le contenu du cours pour corriger une date incorrecte ou un type d’objet d’apprentissage non pris en charge.

### Une réinitialisation de module est rejetée

1. Utiliser un cours et son `loResourceId` actuel. Dans une demande d’élève, utilisez l’ID de l’appelant (sinon `BAD_REQUEST` « ID utilisateur non valide ») et indiquez `i_qp_reset`, `i_qp_started_time` en secondes d’époque et `close`. Pour une demande d&#39;administrateur, les noms d&#39;erreur `UNENROLLED_COURSE`, `COURSE_MODULE_MISMATCH` et `MODULE_RESET_NON_EXCLUSIVE_COURSE` pointent vers l&#39;inscription manquante, un module qui ne figure pas dans la liste des modules actuels du cours et un cours qui appartient à un programme d&#39;apprentissage ou à une certification.
2. Demandez à l&#39;**administrateur** de confirmer que l&#39;élève est inscrit, que le module sélectionné appartient à cette instance de cours et que l&#39;action de réinitialisation est disponible pour cette inscription. Vérifiez si le cours fait partie d’un programme d’apprentissage ou d’une certification et si les tentatives multiples sont désactivées ou épuisées.
3. Demandez à l&#39;**auteur** de confirmer la version du module et les paramètres de réinitialisation/tentatives multiples pertinents. Ne modifiez pas l’achèvement ou l’appartenance simplement pour contourner une restriction de réinitialisation. Vérifiez la tentative en cours avant de répéter une demande de réinitialisation incertaine et lisez le corps de la réponse, et pas seulement le statut.

### Un niveau de module est rejeté ou la progression n&#39;est pas conforme aux attentes

1. Faites correspondre le chemin d&#39;accès de l&#39;élève à la relation `learner` et utilisez les identifiants `course`, `module` et, pour l&#39;inscription à plusieurs instances, `courseInstance` corrects. Fournissez les indicateurs et notes de note prévus complets. Un élève dans le corps du document qui diffère du chemin d&#39;accès que l&#39;utilisateur renvoie HTTP 400 (`ERROR_INTERNAL`) avant que quoi que ce soit ne soit écrit ; corrigez-le au lieu de réessayer.
2. Demandez à l&#39;**administrateur** de confirmer l&#39;inscription de l&#39;élève dans l&#39;instance sélectionnée. Demandez à l&#39;**auteur** de vérifier la version du module, les exigences d&#39;achèvement, les critères de réussite et les paramètres du registre de notes, le cas échéant.
3. Lisez la note ou l&#39;inscription traitée avant de réessayer. L&#39;identifiant dans la réponse n&#39;est pas un ID de note enregistré et ne signifie pas que tous les cours, compétences, badges et notifications ont déjà été mis à jour. Si l’attribution de source est utilisée, fournissez les deux paramètres source pris en charge ensemble.

### Les points de ludification sont rejetés, manquants ou dupliqués

1. Pour les points externes, envoyez un fichier JSON plat avec `userId`, un horodatage ISO valide dans `eventTime`, l’entier `points` de 1 à 100000 et un `source` d’au plus 128 caractères. Vérifiez `eventTime` vous-même, car l&#39;API enregistre une valeur non analysable à 1970-01-01 au lieu de la rejeter. Pour l&#39;échange, envoyez la valeur `pointsToBeRedeemed` approuvée dans le corps plat requis.
2. Demandez à l&#39;**administrateur** de vérifier **Ludification > Paramètres**, y compris la **Fonctionnalité de ludification**, l&#39;étendue et les paramètres de confidentialité pour l&#39;élève interne ou externe prévu. Comparez les points ALM de l’élève avec les enregistrements de récompense externes.
3. Vérifiez si l’allocation ou l’échange précédent a déjà été appliqué avant de le renvoyer. Conservez votre propre référence d’événement/d’échange pour éviter les doublons. Un auteur n’a pas besoin de modifier le contenu d’apprentissage pour corriger le format de la demande de points ou l’autorisation de récompense.

### Les centres d’intérêt pour les compétences acquises ou les compétences acquises manquent

1. Utilisez `filter.skillInterestTypes=ADMIN_DEFINED` ou `INDUSTRY_ALIGNED` pour vos centres d’intérêt et l’ID de l’appelant pour les demandes d’élèves. Lisez `userSkills` séparément lorsque vous avez besoin d&#39;obtenir des résultats ou de progresser.
2. Demandez à l&#39;**administrateur** de vérifier les définitions de compétences du compte et si les compétences alignées sur le secteur sont disponibles pour les élèves (dans le cas contraire, la demande renvoie `EXTERNAL_SKILLS_UNSUPPORTED`). Pour une compétence acquise, demandez à l&#39;**auteur** de vérifier le niveau de compétence et les crédits affectés au contenu terminé.
3. Répétez la lecture correcte après avoir confirmé le résultat d’apprentissage. Un intérêt seul ne permet pas d&#39;attribuer des crédits ou de prouver qu&#39;un niveau de compétence a été atteint.

### Les notifications sont manquantes ou la demande d’un mauvais utilisateur échoue

1. Utilisez `GET /user` et demandez des notifications pour ce même ID utilisateur, y compris avec un jeton d&#39;administration. Vérifiez `read`, `announcementsOnly`, `language` et les canaux sélectionnés.
2. Demandez à l&#39;**administrateur** de vérifier le public de notification ou d&#39;annonce pertinent pour l&#39;événement. Pour connaître la durée du rappel de cours, demandez à l&#39;**administrateur** ou à l&#39;**auteur** de vérifier les **alertes de notification** sur l&#39;instance de cours prévue.
3. Utilisez un curseur renvoyé et vérifiez les pages qui se répètent. Un changement de rôle d&#39;interface utilisateur ne peut pas obliger ce point de terminaison à lire la boîte de réception d&#39;un autre utilisateur, et les notifications de liste ne les marquent pas comme lus ou envoyés.

### Une demande en libre-service de l&#39;élève est rejetée (avatar, calendrier, mise à jour des notifications, paramètres ou niveau de ressource)

1. Vérifiez le corps de l&#39;opération. Le téléchargement d&#39;avatar prend un objet JSON plat avec `imageUrl`. Une mise à jour de notification prend un corps JSON:API-style avec `attributes.read`. Mark-read prend un tableau JSON brut avec `Content-Type: application/json;charset=UTF-8`. Une mise à jour des paramètres prend `data.id` sous la forme `<userId>_setting` et un objet `dndSetting` avec au moins un booléen.
2. Utilisez l’ID de l’élève connecté. Un autre utilisateur retourne `Unauthorized Access` pour une mise à jour de notification et `USER_MISMATCH` pour mark-read, une mise à jour des paramètres et une évaluation des ressources. Un jeton administrateur n’est pas accepté par ces opérations.
3. Pour le calendrier, envoyez une fenêtre et suivez ses règles : `year` nécessite `month`, `currentMonthOnly` n&#39;est pas combiné avec `month`, `year` ou `quarter` et `month` n&#39;est pas combiné avec `quarter`. Demandez à l&#39;**administrateur** de vérifier les inscriptions de l&#39;élève, l&#39;accès au catalogue et la date de début financier. Aucun changement d’auteur n’est nécessaire pour une erreur de format de requête.

### Exemples de réponse

Utilisez l’état HTTP et les détails de la réponse pour choisir les étapes de dépannage appropriées. L’exemple ci-dessous montre une réponse d’erreur. Une réponse vide réussie n’a pas besoin d’être analysée au format JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## Notes d’utilisation importantes

1. Les opérations utilisateur ont des autorisations différentes. Certains sont réservés à l&#39;administrateur uniquement et plusieurs opérations d&#39;élève sont limitées aux propres informations de l&#39;appelant. Vérifiez chaque point de terminaison avant de choisir les autorisations de l’application.
2. **L&#39;administrateur n&#39;est pas un paramètre personnalisé de données illimitées.** Les notifications sont en libre-service uniquement, même sous l&#39;administrateur :read ; les vérifications de propriété d&#39;enregistrement/d&#39;utilisateur s&#39;appliquent toujours aux inscriptions, aux compétences et aux badges.
3. **Les étendues de lecture répertoriées lors d&#39;une opération de réinitialisation ne rendent pas la réinitialisation sûre.** Classez-le par sa modification et utilisez un workflow explicitement autorisé.
4. **Les modèles de lecture ne sont pas des listes autorisées pour l&#39;écriture.** Un PATCH de profil d’élève ne peut pas être créé en modifiant des champs utilisateur renvoyés arbitraires.
5. **L’utilisateur actuel par rapport à l’utilisateur cible est important.** /user n&#39;a pas de cible de chemin. /users/{id} est une lecture explicitement ciblée avec des vérifications de visibilité.
6. **Les populations internes/externes ne sont pas interchangeables.** La visibilité des élèves externes peut être limitée au profil d’inscription et le POST/les utilisateurs créent des contenus INTERNES uniquement.
7. **La découverte de l&#39;utilisateur peut renvoyer intentionnellement un succès vide.** La ludification du compte/visibilité sur les réseaux sociaux et les règles de remplissage peuvent restreindre la liste des élèves indépendamment d&#39;une authentification valide.
8. **Les champs d’utilisateur homologue sont biffés.** Une liste de champs partagés dans la référence API ne garantit pas à l’élève l’accès à l’adresse e-mail, à l’ID unique, aux rôles, aux champs actifs/personnalisés, au profil, aux paramètres régionaux/au fuseau horaire, à la date de la dernière connexion ou au responsable d’un autre utilisateur. La relation de compte n’est pas biffée.
9. **Les champs actifs correspondent à la configuration du compte.** Les noms/valeurs des champs, le caractère modifiable, les identifiants requis et la propriété en amont diffèrent ; la charge utile d’un compte n’est pas la liste des champs d’un autre compte.
10. **Le PATCH ne change jamais d&#39;état et les deux rôles modifient des champs différents.** Une valeur `state` est ignorée. Le PATCH d’administration n’est pas un sur-ensemble du PATCH d’élève et le traitement conditionnel asynchrone des champs est un motif de lecture en amont plutôt qu’une hypothèse de mises à jour partielles atomiques.
11. **Les cinq chemins d’inscription des utilisateurs sont réservés aux administrateurs.** Un self userId ne les convertit pas en points d’entrée d’élève.
12. **La création d&#39;inscription utilise des paramètres de requête.** Un corps JSON copié à partir d’une autre API peut être ignoré ou ne pas être lié.
13. **Le PATCH d&#39;inscription est le cours lastAccessDate uniquement.** Ce champ indique la date de fin de l’accès au contenu et non la dernière activité, la progression, le score ou l’état d’achèvement.
14. **Les opérations d&#39;inscription à l&#39;assistance à la tâche ne sont pas symétriques.** Le fait d’être listable/créable via un chemin d’inscription générique ne permet pas de prendre en charge la désinscription des assistances à la tâche.
15. **Plusieurs instances nécessitent une identité explicite.** Une inscription LO principale n’est pas l’historique multi-instances complet. L’attribution de niveau module nécessite courseInstance pour l’inscription à plusieurs instances. Une inscription supplémentaire nécessite `allowMultiEnrollment=true` pour l&#39;opération d&#39;administrateur, possède son propre ID d&#39;inscription et ne figure pas dans la liste par défaut. La suppression de l’inscription principale peut en promouvoir une autre.
16. **La réinitialisation du module est spécifique au cours et au rôle.** Les contrôles de l’élève stipulent que les repères d’API facultatifs sont requis dans la pratique ; la réinitialisation de l’administrateur rejette les cours qui font partie d’un programme d’apprentissage ou d’une certification.
17. **Le niveau de module n&#39;est pas partiel.** Les indicateurs/scores manquants deviennent faux/zéro. Créez l’état prévu complet et utilisez les relations exactes cours/module/courseInstance.
18. **La réponse du grade fait écho à la demande.** Son identifiant n’est pas un ID de niveau enregistré, une transcription recalculée ou la preuve que chaque badge/compétence/notification en aval est immédiatement visible.
19. **Les intérêts ne sont pas des réalisations.** skillInterests et userSkills répondent à des questions différentes ; le support aligné sur le secteur est une dépendance et le type d’intérêt est obligatoire.
20. **La pagination de la liste de badges diffère selon le rôle.** Décalage de l’élève, curseur d’administration ; les badges par objet d’apprentissage sont réservés à l’administrateur et signalent « aucune allocation » en HTTP 400. Aucun curseur ne doit être décrit comme une position enregistrée pour une synchronisation ultérieure.
21. **Les assertions ne sont pas des téléchargements.** assertionUrl pointe vers JSON, et non vers une image ou un PDF baké. L’illustration est une définition de badge, pas automatiquement un identifiant téléchargeable spécifique à l’élève.
22. **Le GET de notification est en lecture seule.** Il ne marque pas les messages lus ou envoyés ; un flux de notification n&#39;est pas un livre d&#39;achèvement/d&#39;adjudication canonique.
23. **Les curseurs de notification mal formés peuvent répéter des données.** Un curseur non numérique se réinitialise à la première page ; il protège localement et détecte la continuation répétée.
24. **Les erreurs d&#39;étendue/de visibilité peuvent être de 400.** Toutes les conditions adjacentes à une autorisation n&#39;utilisent pas 401, et les enregistrements manquants n&#39;utilisent généralement pas 404.
25. **Les formes de réponse d&#39;erreur varient.** Gérer le code/titre/source de niveau supérieur, les diagnostics de métadonnées, les réussites d’écriture vide et les passerelles non JSON.
26. **Les limites de page publiées et le comportement réel peuvent différer.** Utilisez la valeur 10 de manière portable ; certaines listes acceptent jusqu’à 100 sans inclusion et toute demande avec inclusion est limitée à 10. Les identifiants de lot restent distincts.
27. **Les taux ont des unités.** 500 tr/min est beaucoup plus serré que 500 tr/min. Ne pas mettre en parallèle une exportation par utilisateur comme si chaque point de terminaison partageait un quota.
28. **Les événements de point externe sont sensibles aux doublons.** Aucune propriété clé de prévention des doublons/ID d’événement n’est établie ici ; l’horodatage/la source ne garantissent pas la déduplication.
29. **L’échange n’est pas un paramètre de solde total.** Conservez l’approbation/l’exécution des récompenses et un journal de traitement ; n’utilisez pas de valeurs négatives/ambiguës comme API de réinitialisation des points.
30. **La suppression n&#39;est pas une purge.** La suppression de l’utilisateur est une suppression brutale et non une promesse d’effacement irréversible sur l’identité, les rapports, l’apprentissage historique ou tout système connecté.
31. **La création n&#39;est pas terminée lors de l&#39;inscription.** Un enregistrement créé n’est pas une preuve de vérification par e-mail, de connexion, d’intégration terminée ou de droit automatique au contenu.
32. **La découverte du compte de messagerie n&#39;est pas une authentification.** Une association de compte n’établit pas d’utilisateur connecté ni n’autorise la lecture du profil de cette personne.
33. **Les récompenses configurées et les récompenses réellement gagnées diffèrent.** Un badge/une compétence sur la configuration d&#39;un cours n&#39;est pas la preuve qu&#39;un utilisateur l&#39;a mérité ; la rédaction d&#39;une note peut avoir des effets en aval régis par des règles d&#39;achèvement.
34. **Les modèles en lecture retardée nécessitent des vérifications de résultats.** Le traitement des champs de compte, les rapports, le cache et les réalisations ne doivent pas tous être mis à jour en même temps ; aucun engagement de propagation universel n&#39;est publié ici.
35. **Les opérations en libre-service de l&#39;élève sont réservées aux élèves.** L’avatar, le calendrier, les détails des notifications, la mise à jour des notifications, la lecture des marques, les paramètres et les lectures de niveau de ressource (points de terminaison 26 à 34) ne sont pas disponibles dans le contexte d’administration. Un jeton d’administration ne peut pas agir au nom d’un élève par son intermédiaire.
36. **Certaines des nouvelles écritures ne renvoient aucun corps.** Mise à jour des notifications et retour HTTP 204 marqué-lu. Le téléchargement et la suppression d’avatar renvoient la ressource utilisateur, et la mise à jour des paramètres renvoie le paramètre. Ne pas exiger JSON d’un 204.
37. **Marquer la lecture n&#39;est pas JSON:API.** Il prend un tableau JSON brut avec le type de contenu `application/json`, contrairement aux autres opérations d&#39;écriture dans ce guide.
38. **Le calendrier est une fenêtre, pas un flux.** Il n’a pas de page ; choisissez un mois, un trimestre, une année avec un mois ou le mois en cours. Une liste vide n’est pas la preuve de l’absence de session.

### Comportement de l’interface utilisateur et comportement de l’API

| Observation de l’interface utilisateur | Interprétation de l’API | Action correcte |
| --- | --- | --- |
| L’administrateur peut créer des profils d’inscription externes | POST /users accepte toujours INTERNES uniquement | Utiliser le workflow d’intégration externe pris en charge |
| L’interface utilisateur affiche le nom d’un collègue | Le profil de l’élève peut toujours biffer les champs d’e-mail/personnalisés | Rendu des champs facultatifs et respect de la confidentialité des pairs |
| L’utilisateur peut modifier les préférences de profil sélectionnées | Le PATCH de l’élève n’est pas une modification arbitraire de profil d’administrateur | Utiliser l’ensemble de champs spécifiques au rôle et la fonctionnalité de mise à jour automatique configurée |
| L’interface utilisateur propose de nombreuses actions d’inscription | Ces chemins ont des portées d’administrateur et des limitations spécifiques au type | Utiliser l&#39;opération autorisée réelle et valider l&#39;identité de l&#39;instance |
| L’interface utilisateur affiche l’activité « dernier accès » | Le terme lastAccessDate d’inscription d’API désigne ici la date de fin de l’accès | Utiliser un champ d&#39;activité/de rapport pris en charge séparément pour la dernière consultation |
| L’élève voit plusieurs tentatives | Les commandes de réinitialisation des élèves gèrent le nouveau comportement/la tentative de fermeture | Utiliser des secondes d&#39;époque réelle et corriger la priorité de fermeture |
| L’administrateur a une option de réinitialisation | Les vérifications d’inscription/de module/de version de cours et de programme d’apprentissage ou de certification peuvent toujours rejeter l’appel API | Vérifier les conditions préalables avant de proposer la réinitialisation |
| L’interface utilisateur affiche une compétence comme un intérêt | Elle peut ne pas être atteinte et ne pas avoir de dateAtteint | Lire skillInterests séparément de userSkills |
| L’interface utilisateur télécharge un PDF/une image de badge | userBadge renvoie l’URL d’assertion et la définition associée | Ne pas remplacer l’assertion JSON pour le téléchargement de l’interface utilisateur |
| L’administrateur peut voir les données d’organisation | Le point de terminaison des notifications vérifie toujours l’auto-ID utilisateur | Ne créez pas de proxy de boîte de réception pour un utilisateur arbitraire |
| L’interface utilisateur met à jour l’affichage des points/récompenses | L’attribution externe et le remboursement sont des écritures distinctes | Tenir un journal des événements/remboursements et vérifier le résultat de résultats ambigus |
| L’interface utilisateur a une gestion des suppressions/purges | L’utilisateur DELETE est un processus de suppression logicielle et non un processus de purge documenté | Suivre les actions de cycle de vie/rétention prises en charge |

## Création de workflows communs

### Profil et tableau de bord de l’élève authentifié

1. Identité du Bootstrap avec GET /user et conservation du contexte appelant/compte réel.
2. Récupérez les données d’auto-badge, d’intérêt pour les compétences, de groupe et de notification à l’aide de la pagination spécifique au rôle de chaque point de terminaison et des filtres requis.
3. Distinguer les intérêts des réalisations et la définition des badges des récompenses acquises.
4. Effectuez normalement le rendu des champs manquants/biffés et des listes vides ; inspectez les erreurs de chargement partiel.
5. Mettez à jour uniquement les préférences d’élève prises en charge via le PATCH /users/{id} à l’aide de son propre ID ; relectuez les valeurs affectées par le traitement des champs asynchrones/configurés.

**Dépendances :** élève authentifié sous licence, fonctionnalités du compte, intérêts/groupes/contenu configurés. **Évitez :** les informations d&#39;identification de l&#39;administrateur dans le code du navigateur, les sélecteurs d&#39;utilisateur arbitraire, un schéma de pagination copié partout et les champs d&#39;activité/d&#39;accomplissement créés de toutes pièces.

### Approvisionnement contrôlé des utilisateurs internes

1. Déterminez la source d’identité faisant autorité et un mappage de personnes stable côté intégration.
2. Générez le POST /users sans data.id et les valeurs INTERNAL/name/email requises, ainsi que les champs obligatoires du compte pris en charge.
3. En cas de réussite, conservez l’ID ALM renvoyé. Effectuez des mises à jour de responsable/champ/profil prises en charge séparément uniquement lorsqu’elles sont autorisées et détenues par cette intégration.
4. Après un délai d&#39;expiration, déterminez si l&#39;enregistrement existe déjà avant de réessayer. Ne modifiez pas l’adresse e-mail/UUID à la légère pour « faire fonctionner la création ».
5. Vérifiez séparément l’enregistrement/la connexion/les droits ; une ressource utilisateur renvoyée ne termine pas toutes les tâches d’intégration.

**Dépendances :** stratégie de champ actif/ID unique, responsable valide, propriété du connecteur d’identité, autorisations OAuth. **Évitez :** de traiter POST comme une API d&#39;enregistrement externe ou de complément ou de mise à jour.

### Audit de la liste d&#39;administration et du groupe

1. Utilisez les lectures par l’utilisateur administrateur et par les membres du groupe ; séparez les demandes de filtre de répertoire et de ludification.
2. Parcourir les pages avec les limites de continuation/décalage réellement prises en charge et le tri par ID actuel.
3. Comparer l’appartenance au groupe et l’état de l’utilisateur sans additionner les doublons comme des personnes distinctes.
4. Gérer les modifications du cycle de vie et les enregistrements supprimés/masqués délibérément ; ne pas appeler une analyse en lecture un flux de suppression durable.
5. Biffez les champs personnels/personnalisés dans les journaux/exportations et définissez l’accès au rapport.

**Dépendances :** ID de groupe valides, autorisations de compte, politique de rétention/confidentialité. **Évitez :** l&#39;exportation dans l&#39;annuaire des élèves, les hypothèses de tri des noms obsolètes et le traitement des groupes readOnly comme directement modifiables.

### Attribuer un cours et vérifier l&#39;inscription réelle de l&#39;instance

1. Découvrez le cours prévu et ses instances via des API de contenu.
2. Validez l’utilisateur/le compte cible et la stratégie d’affectation ; choisissez explicitement le comportement allowMultiEnenrollment. Utilisez `true` uniquement pour ajouter une inscription dans une deuxième instance pour un élève qui a déjà une inscription principale active dans le cours.
3. POST les paramètres de requête d’inscription d’administrateur.
4. Conservez l’ID d’inscription renvoyé, lisez-le avec les éléments learningObject/loInstance inclus et inspectez son état réel.
5. Vérifiez l’inscription actuelle avant de renvoyer une affectation ambiguë. Gardez les modifications d’achèvement/de grades et d’échéance d’accès au contenu distinctes de l’affectation.

**Dépendances :** publication, configuration de l&#39;instance, validité de l&#39;utilisateur, places/dates limites/stratégie, configuration de plusieurs inscriptions. **Évitez :** les ID d&#39;instance approximatifs et traitez 200 comme preuve d&#39;une toute nouvelle inscription terminée.

### Modification d’une fenêtre d’accès à un cours

1. Lisez l’inscription de l’utilisateur correcte et confirmez que la cible est une inscription à un cours.
2. Obtenir l’approbation de la date de fin d’accès au contenu prévu.
3. LastAccessDate PATCH avec l’URL/l’ID de corps correspondant et un horodatage ISO valide au-delà du plafond de 2038.
4. Lisez la date ; ne déduisez pas de modification du délai d&#39;achèvement ou de la dernière activité consultée.

**Dépendances :** autorisation de compte et stratégie d&#39;accès prévue. **Éviter :** les champs de progression/d&#39;achèvement arbitraires et les cibles hors cours.

### Ingestion de niveau module externe

1. Mappez l’élève externe, le cours, l’instance de cours et le module aux identités de ressource de niveau prises en charge exactes.
2. Lire/construire l’état complet de l’indicateur/score/horodatage prévu ; ne pas émettre de charges utiles de score partiel uniquement.
3. Indiquez les relations élève/module/cours et l&#39;instance requise pour l&#39;inscription à plusieurs instances.
4. Publiez avec une attribution de source autorisée uniquement lorsque les deux paramètres de source pris en charge sont nécessaires.
5. Vérifiez l’inscription/le grade/le rapport après le traitement ; la charge utile/l’ID de réponse n’est pas un relevé de notes recalculé faisant autorité.

**Dépendances :** inscription, version de contenu correcte, règles d&#39;achèvement/de classement, autorisation d&#39;écriture. **Évitez :** les tentatives à l&#39;aveugle, les instances incorrectes et le traitement de l&#39;ingestion de grade comme un raccourci d&#39;émission de badge.

### Workflow d’assistance pour la réinitialisation sécurisée

1. Vérifiez l’élève/l’inscription, la version de la ressource/du module de cours, la tentative actuelle et la politique de réinitialisation autorisée.
2. Distinguer les contrôles de fermeture/nouvelle tentative de l&#39;élève de la réinitialisation administrative.
3. Pour le flux d’élèves, indiquez des secondes d’époque réelle et des booléens explicites ; comprenez les priorités étroites.
4. Pour le flux d’administration, vérifiez la restriction du programme d’apprentissage/cours de certification et les paramètres de tentative (tentatives multiples désactivées ou épuisées).
5. Confirmer la progression/le résultat de la tentative avant toute reprise ; conserver une piste d’audit biffée du mode de réinitialisation approuvé.

**Dépendances :** cible du cours uniquement, inscription valide, compte/contenu réinitialisé/configuration de la tentative. **Évitez :** le traitement de reset en lecture seule en raison de ses étendues de lecture et de ses horodatages fabriqués.

### Pont d&#39;événement de ludification externe

1. Validez les événements externes approuvés à l’aide d’un ID d’événement externe stable dans votre propre système.
2. Tenez un journal de déduplication/traitement durable et notez avec exactitude l’élève, l’heure, les points et la source.
3. Envoyez un fichier JSON plat avec les quatre champs, les points d’entier 1..100000, la source &lt;=128 caractères et un horodatage d’événement valide que vous avez validé vous-même (l’API accepte un temps non analysable).
4. Marquez les résultats incertains pour les vérifications de résultats plutôt que la relecture immédiate.
5. Gardez les points attribués séparément de l’échange, du score de tâche natif, des compétences, des badges et de l’achèvement de l’apprentissage.

**Dépendances :** autorisation de récompense, configuration de ludification du compte, élève cible valide. **Évitez :** en supposant que source+timestamp est une clé de prévention des doublons prise en charge par le serveur.

### Échange de récompense autorisé

1. Authentifiez/autorisez le demandeur et récompensez la sélection sur un serveur principal de confiance.
2. Consultez la politique de solde/compte prise en charge et créez votre propre enregistrement de mode d’échange.
3. Envoyez le champ pointsToBeReused requis sous admin:write.
4. Acceptez une réponse vide réussie ; vérifiez l’exécution et pointez les résultats via le workflow pris en charge.
5. Ne jamais utiliser deux fois après un délai d’expiration sans vérifier si l’action précédente s’est appliquée.

**Dépendances :** stratégie de récompense/d&#39;équilibre, administration sécurisée, tenue de documents et exigences de confidentialité. **Évitez :** les ID utilisateur arbitraires fournis par le client, les astuces de points négatifs ou une attente de total retourné qui ne figurent pas dans la référence API.

### Partage d’informations d’identification sans exposer à l’annuaire des utilisateurs

1. Utilisez les lectures auto-administrées autorisées pour résoudre le badge utilisateur et la définition réels.
2. Ajoutez include=learner uniquement lorsqu&#39;un nom avec consentement est requis et autorisé.
3. Lier une référence de partage à un élève/une récompense autorisé(e) ; publier uniquement les champs d’affichage approuvés.
4. Prendre en charge l’expiration/la révocation et utiliser la vérification émetteur/fournisseur pour la validité.
5. N’exposez pas un proxy de jeton d’administration anonyme ou un flux d’élève générique ; confirmez que le partage externe prévu est pris en charge.

**Dépendances :** consentement, attribution légitime, contrôles de confidentialité, vérification du fournisseur. **Évitez :** la divulgation complète de l&#39;utilisateur inclus, les hypothèses d&#39;assertion en tant que PDF et les ID d&#39;attribution publics sans restriction.

### Parcourir les notifications d’un élève

1. Répertoriez les notifications pour l’élève connecté (point de terminaison 22), par exemple avec `read=false`, et conservez les ID renvoyés.
2. Ouvrez une notification par son ID (Point de terminaison 29) lorsque l’application a besoin du message complet et de ses références.
3. Lorsque l’élève le lit ou agit dessus, envoyez `PATCH` (point de terminaison 30) avec `read` et, le cas échéant, `actionTaken`. Pour effacer un lot, envoyez un `PUT` (point de terminaison 31) avec un tableau d&#39;ID JSON.
4. Répertoriez à nouveau les notifications avec `read=false` pour confirmer le résultat. Traitez HTTP 204 comme une réussite et n’analysez pas un corps.

**Dépendances :** un jeton d’élève avec `learner:read` et `learner:write`, et l’ID de l’élève connecté de `GET /user`. **Évitez :** un jeton administrateur, un ID utilisateur dans le chemin d&#39;accès détaillé de la notification et une demande de lecture marquée par notification.

## Résoudre les problèmes et préparer le lancement

### Tableau de dépannage

| Symptôme | Explication/action probable |
| --- | --- |
| La demande d’inscription de l’élève échoue même avec son propre ID | Ces cinq chemins d’inscription des utilisateurs sont réservés aux administrateurs |
| Les notifications d’administration échouent pour un autre utilisateur | La vérification de l’auto-seule s’applique aux deux rôles |
| /users renvoie une liste d’élèves vide | La visibilité peut dépendre de la ludification/des réseaux sociaux et de la population d’utilisateurs ; pas automatiquement de l’échec des jetons |
| Adresse e-mail/rôles/responsable d’un autre utilisateur manquant | Biffure du champ d’homologue de l’élève ; la liste des champs partagés ne garantit pas ces valeurs |
| échec de la requête utilisateur id | Lot > 10 ou combiné avec filter/userId ; séparer la recherche directe des vues de ludification. Chaque valeur doit être un ID utilisateur, une adresse e-mail :<address> ou uuid :<unique ID>, avec : codé en tant que %3A dans l’URL |
| gamificationAll échoue en tant qu’administrateur | Elle est disponible dans le contexte de l’élève uniquement, bien qu’elle apparaisse dans la liste des champs d’administration |
| Échec du tri du nom | Refusé par défaut ; utiliser id/-id lorsqu’il est publié |
| Un décalage important échoue | /users offset limit (500 par défaut, peut différer par compte) ; utilisez la pagination du curseur avec sort=id pour les administrateurs |
| La création de l’utilisateur échoue avec EXTERNAL | Opération interne uniquement ; utilisation de l’intégration externe prise en charge |
| La création d’utilisateurs minimale échoue toujours | Champs actifs obligatoires du compte, UUID, collision d’identité, responsable ou stratégie en amont |
| Les modifications de profil disparaissent ultérieurement | Une autre source de RH/répertoire/connecteur peut posséder et remplacer des champs |
| Le PATCH de l’élève ignore les champs d’administration copiés | Sous-ensemble modifiable étroit ; le modèle lisible n&#39;est pas une liste de champs approuvés en écriture |
| Le PATCH n&#39;a pas modifié le statut de l&#39;utilisateur | Le PATCH ignore l&#39;état ; l&#39;état ne peut pas être modifié avec cette opération |
| Les champs actifs mis à jour ne sont pas immédiatement reflétés | Traitement asynchrone conditionnel/cache ; relecture sans délai fixe |
| L’utilisateur DELETE a réussi, mais l’analyse JSON a échoué | Contenu 204/no explicite dans l’API |
| L’utilisateur du DELETE renvoie 400 « Utilisateur introuvable ». | ID utilisateur inconnu. La condition n’est pas temporaire. Corrigez l’ID. |
| La désinscription ne renvoie aucune donnée | Le corps vide réussi peut être normal ; ne nécessite pas de données JSON:API |
| échec de la désinscription de jobAid | Explicitement non pris en charge par cette API |
| La liste d’inscription des administrateurs ne contient pas de cours | Par défaut, il masque les cours suivis via les inscriptions au programme d&#39;apprentissage ou à la certification et les programmes d&#39;apprentissage imbriqués dans un autre ; les inscriptions supplémentaires créées avec allowMultiEnenrollment=true peuvent également être manquantes |
| Le PATCH d’inscription du score/de la progression ne fait rien | La modification prise en charge est course lastAccessDate uniquement |
| lastAccessDate est différent de la dernière activité de l&#39;interface utilisateur | Cela signifie la date de fin de l’accès au contenu, et non la dernière consultation |
| Date de refus du PATCH d’inscription | Format ISO requis / limite supérieure 2038-01-19T03:14:07.000Z |
| La réinitialisation échoue sans les valeurs booléennes/temps de l’élève | La référence API les marque comme facultatifs, mais les demandes des élèves les exigent |
| La réinitialisation rejette un cours visible | Inscription/module/version, cible non liée au cours, ou restriction de programme d’apprentissage/certification |
| Mauvaise temporisation de la tentative après la réinitialisation | Millisecondes d&#39;époque envoyées au lieu de secondes, temps inventé ou priorité proche mal comprise |
| Échec de la liste des compétences/intérêts | Filtre ADMIN\_DEFINED/INDUSTRY\_ALIGNED requis manquant ou fonctionnalité désactivée |
| Les intérêts existent mais pas de date d’accomplissement des compétences | L’intérêt n’est pas atteint compétence ; inspecter les compétences des utilisateurs séparément |
| La pagination de la liste de badges diffère selon le jeton | Décalage de l’élève par rapport au curseur d’administration |
| L’appel de badge par objet d’apprentissage renvoie 400 « Aucun badge utilisateur n’existe... » | L’utilisateur n’a pas de récompense pour cet objet d’apprentissage, ou loId ne dispose pas de son préfixe de type (par exemple course:77341) |
| Téléchargement de l’assertion de badge au format JSON | Image/PDF baké non attendu. |
| ID de compétence/badge utilisateur rejeté par l’administrateur | L’enregistrement doit toujours appartenir à l’utilisateur/au compte cible |
| Répétitions de la première page de notification | Un curseur non numérique se réinitialise à zéro ; il valide et détecte les répétitions |
| La demande de calendrier renvoie 400 | `year` a besoin de `month` ; `currentMonthOnly` n&#39;est pas combiné avec `month`, `year` ou `quarter` ; `month` n&#39;est pas combiné avec `quarter` ; une fenêtre située plus de 2 ans en avance est rejetée |
| La liste Calendrier est vide | Une liste vide n’est pas la preuve qu’il n’y a pas de sessions : vérifiez la fenêtre, `filter.catalogIds`, `filter.allSessions` et les inscriptions de l’élève |
| Le chargement d&#39;avatar renvoie 400 avec `Missing attribute imageUrl in the request body` | Envoyer un objet JSON plat avec un `imageUrl` non vide |
| Le PATCH de notifications ou Mark-read ne renvoie aucun corps | HTTP 204 est la réponse de réussite ; n’analysez pas JSON |
| Marquer comme lu ou mise à jour des paramètres rejetée avec incompatibilité d’utilisateur | Utiliser l’ID de l’élève connecté ; pour les paramètres, `data.id` est `<userId>_setting` |
| Aucune inscription supplémentaire n’est créée | Le POST administrateur a besoin de `allowMultiEnrollment=true`, d&#39;une inscription principale active dans une autre instance, d&#39;un cours qui permet les inscriptions multiples et d&#39;une instance qui active immédiatement l&#39;inscription |
| Un événement de notification est absent | Le canal/la configuration/la génération/le filtre/l’historique ne garantit pas un historique d’apprentissage complet |
| L’écriture de niveau réinitialise les indicateurs/scores de manière inattendue | Champs omis mappés sur false/zero ; construction de l’état prévu complet |
| Grade a renvoyé un ID, mais l&#39;achèvement en aval diffère | La réponse fait écho à la demande ; vérifiez la souscription/le grade/l&#39;état réellement traité(e) |
| Niveau de qualité multi-instances appliqué à un contexte incorrect | Identité de coursInstance ou de module manquante/incorrecte |
| Points récupérés/externes dupliqués | La demande ambiguë a été relue sans vérification des résultats ; aucune prévention des doublons n&#39;est établie dans la référence API |
| Les points externes indiquent une date de 1970 | L’API accepte un eventTime non analysable et l’enregistre au 1970-01-01 ; applique une validation d’entrée locale stricte |
| Corps de points externes rejeté | Forme plate, les quatre champs, entier 1..100000, source &lt;=128, ID utilisateur de chaîne et source |
| Succès vide confondu avec erreur | Point de terminaison sans corps de réponse ; décoder le corps uniquement lorsqu’il n’est pas vide |
| 400 utilisés au lieu des 404/409 attendus | Mappage d’erreurs d’application ; inspection du code/titre/source/meta disponible |
| Crashs d’erreur de passerelle non JSON client | Conserver le statut/les diagnostics biffés avant d’analyser les hypothèses |
| Accélération de l’exportation des limitations pour les administrateurs | Vérifier les quotas rph par rapport aux quotas rpm et partagés ; traiter les demandes |

### Avant de passer en direct

Utilisez la liste de contrôle suivante dans un compte de test qui représente les workflows d’élève et d’administrateur prévus.

- [ ] Compte régional correct, autorisations OAuth/rôles effectifs et utilisation par les élèves sous licence.
- [ ] élèves internes et externes distincts, y compris différents profils externes, ainsi que des exemples d&#39;auteur/instructeur, le cas échéant, en termes de visibilité.
- [ Profil personnel ], profil d&#39;homologue autorisé, homologue masqué, profil d&#39;administrateur et vérifications de biffures de champs sensibles.
- [ ] groupes valides/non valides, groupes dérivés de règles/en lecture seule, groupes ciblés par l&#39;annonce et au moins deux pages d&#39;utilisateurs/membres.
- [ ] Recherche d&#39;utilisateur avec ID par ID utilisateur, adresse e-mail :<address> et uuid :<unique ID>, y compris une liste mixte et une valeur inconnue.
- [ ] Utilisateur créé avec champs/identifiant actif requis, identité en double, adresse e-mail non valide, ID fourni interdit et rejet EXTERNE.
- [ ] Liste des champs approuvés par l&#39;administrateur et l&#39;élève par le PATCH, incompatibilité de chemin d&#39;accès/ID du corps, confirmation que le PATCH ne change pas d&#39;état, propriété de la synchronisation en amont et comportement de lecture.
- [ Utilisateur du mot de DELETE ] dans une installation jetable, gestion prévue en 204 et stratégie de purge/rétention explicitement séparée.
- [ Lecture de l&#39;inscription à ] Course/learningProgram/certification/jobAid avec des types d&#39;objet d&#39;apprentissage explicites ; vérification du comportement du cours par défaut.
- [ ] ID d&#39;objet d&#39;apprentissage/d&#39;instance valides et non concordants ; propriété exacte de l&#39;utilisateur/inscription ; sélection d&#39;inscription multi-instances.
- [ Cours de DELETE d&#39;inscription ] par rapport à jobAid non pris en charge ; gestion des réponses vides.
- [ ] Mise à jour de Course lastAccessDate, format non valide, limite supérieure à 2038, validation de l&#39;égalité corps/URL et rejet des cibles hors cours.
- [ ] Réinitialisation de l’élève avec les valeurs booléennes/secondes requises, priorité de fermeture, inscription non valide, module/version correct et restrictions du programme d’apprentissage/de la certification de l’administrateur.
- [ ] ADMIN\_DEFINI et activé/désactivé INDUSTRY\_ALIGNED requêtes d&#39;intérêt, auto-restrictions et distinction entre intérêts et compétences acquises.
- [ ] Décalage du badge de l’élève et curseur du badge de l’administrateur ; lots de compétences/récompenses valides et appartenant à des propriétaires incorrects ; appel de badge par objet d’apprentissage avec un loId préfixé, avec et sans récompense.
- [ ] Comportement auto-notification par rapport aux autres utilisateurs sous les deux rôles, les filtres de canal, la localisation, les curseurs non valides/répétés et la page de terminal vide.
- [ ] Opérations en libre-service de l&#39;élève : téléchargement et suppression d&#39;avatar, fenêtres de calendrier et cas de liste vide, détails de la notification, mise à jour et marquage-lecture (204, corps de tableau simple), mise à jour partielle des paramètres NPD et une note de ressource pour l&#39;appelant et pour un autre utilisateur.
- [ ] inscriptions multiples : administrateur `allowMultiEnrollment=true` et `false`, inscription existante dans l&#39;instance demandée, suppression d&#39;une inscription supplémentaire et de l&#39;inscription principale et remise en vente des ID par la suite.
- [ ] Types de ressources/relations de niveau de module, instance requise, indicateurs/scores complets, attribution de source appariée et vérifications de résultats en aval.
- [ ] Limites de points externes 1 et 100000 ; zéro/négatif/chaîne/flottant/points surdimensionnés, un temps non analysable (enregistré en 1970-01-01), source manquante, >128 source et récupération d&#39;événements en double.
- [ Flux de validation/d&#39;équilibrage de l&#39;échange de points ], prévention des doublons, réponse vide et vérifications de résultats de délai d&#39;expiration ambigu.
- [ ] Inclure/profondeur/limites de page, mode sans inclusion plus important en option, validation stricte des filtres locaux et diagnostics de charge partielle.
- [ ] Quota, Réessayer après, échecs réseau, succès vide, erreurs non JSON et aucune reprise automatique en écriture.
- [ ] Aucun jeton porteur/secret client/objet personnel complet dans les offres groupées client, les journaux, les URL, les analyses ou les partages publics.

## FAQ

**Un administrateur peut-il appeler chaque point de terminaison pour chaque utilisateur ?**
Non. La liste de notifications est autonome, même avec l&#39;administrateur :read ; la propriété de l&#39;enregistrement/du compte et d&#39;autres vérifications du point de terminaison s&#39;appliquent toujours. La découverte de compte est décrite comme ne nécessitant pas de vérification d’authentification ; il ne s’agit pas d’une fonctionnalité d’administration globale.

**Comment inscrire un élève à une deuxième instance du même cours ?**
Utilisez l&#39;opération d&#39;inscription administrateur (Point de terminaison 10) avec l&#39;ID de l&#39;autre instance et `allowMultiEnrollment=true`. Le cours doit permettre des inscriptions multiples et l&#39;inscription principale de l&#39;élève doit être active. La liste par défaut ne renvoyant pas l’inscription supplémentaire, conservez l’ID renvoyé par la demande.

**Mon application peut-elle modifier l’avatar ou les paramètres de notification d’un élève ?**
Oui, dans un jeton d’élève uniquement. Utilisez `POST /avatar` avec un `imageUrl`, un `DELETE /avatar` et un `PATCH /userSettings` pour les paramètres de messagerie ne pas déranger. Les jetons d’administration ne sont pas acceptés par ces opérations.

**L’opération de calendrier renvoie-t-elle chaque session à laquelle l’élève est inscrit ?**
Pas par défaut. Elle renvoie la session la plus ancienne de chaque cours dans la fenêtre choisie, sauf si vous définissez `filter.allSessions=true`. Choisissez un mois, un trimestre, une année avec un mois ou le mois en cours, car l&#39;opération ne comporte aucune page.

**Un élève peut-il utiliser les parcours d’inscription ici pour l’auto-inscription ?**
Non. Les opérations /users/{id}/enrollments sont réservées aux administrateurs. Utilisez plutôt le workflow d&#39;inscription des élèves documenté séparément.

**Est-ce que /users/{id} désigne toujours l’utilisateur actuel ?**
Non. /user résout l&#39;appelant actuel. /users/{id} identifie un sujet cible explicite soumis à la visibilité, et le PATCH /users/{id} dispose d&#39;autorisations spécifiques au rôle.

**Puis-je rechercher des utilisateurs par adresse e-mail ou par ID unique au lieu de l’ID utilisateur ?**
Oui. Sur GET /users, chaque valeur de `ids` peut être un ID utilisateur, `email:<email address>` ou `uuid:<unique ID>`, et les formulaires peuvent être mélangés dans une demande de 10 valeurs maximum. Codez `:` en tant que `%3A`, `,` en tant que `%2C` et `@` en tant que `%40` dans l&#39;URL (voir les exemples dans Point de terminaison 3).

**Pourquoi un élève peut-il voir le nom d’un collègue, mais pas l’adresse e-mail ou le responsable ?**
Certains champs de profil personnel ne sont pas disponibles dans la vue Élève d’un autre utilisateur. Affichez les champs autorisés renvoyés par l’API et conservez les informations privées hors des pages publiques.

**Le POST/les utilisateurs peuvent-ils créer des élèves externes ?**
Pas cette opération. Il requiert userType=INTERNAL. L’enregistrement/le provisionnement externe utilise le workflow/la configuration distincts pris en charge.

**L’exemple de création d’utilisateur à trois champs est-il suffisant pour chaque compte ?**
Indiquez `name`, `email` et `userType=INTERNAL`, ainsi que toutes les valeurs de profil supplémentaires requises pour votre compte. Demandez à l’administrateur de confirmer les champs actifs requis, les identifiants uniques et les informations du responsable.

**Le PATCH de profil est-il un tableau de correctifs JSON ou une modification arbitraire de l’utilisateur renvoyé ?**
Ni l’un ni l’autre. Utilisez une payload de données/d’ID/de types/d’attributs utilisateur, faites correspondre l’ID de chemin d’accès et respectez les champs modifiables du rôle. Les champs inconnus/en lecture seule et les valeurs nulles ne sont pas des commandes « set/clear » garanties.

**Le PATCH peut-il modifier le statut d’un utilisateur ?**
Non. Une valeur `state` dans le corps est ignorée. L&#39;activation, la suspension ou la désactivation d&#39;un utilisateur n&#39;est donc pas possible via cette opération.

**Le PATCH d’inscription peut-il marquer un cours comme terminé ?**
Aucune écriture d&#39;achèvement générale n&#39;est établie ici. L’API modifie uniquement le cours lastAccessDate (date de fin d’accès au contenu), avec la limite supérieure documentée.

**Pourquoi certaines écritures réussies n&#39;ont-elles pas d&#39;objet de données ?**
Plusieurs opérations ne retournent aucun corps ou corps de service brut plutôt qu&#39;une ressource JSON:API, et l&#39;utilisateur DELETE retourne explicitement 204. Une exigence de réponse générique JSON:API est incorrecte pour ces opérations.

**Pourquoi les autorisations de lecture de la liste moduleResetPost ?**
L&#39;opération modifie toujours la progression. Utilisez un workflow de réinitialisation approuvé et demandez à l’administrateur d’intégration de confirmer les autorisations de l’application avant de l’activer dans votre application.

**Les booléens de réinitialisation de l’élève sont-ils facultatifs ?**
La référence API les marque comme facultatifs, mais les demandes des élèves nécessitent i\_qp\_reset, i\_qp\_started\_time et close. La durée est de quelques secondes et l&#39;option Fermer est prioritaire par rapport au lancement d&#39;une nouvelle tentative.

**UserModuleGrade conserve-t-il les valeurs omises ?**
Pas en toute sécurité. Par défaut, l’API a omis les indicateurs sur false et omis les scores sur zéro. Il ne s&#39;agit pas d&#39;un PATCH de classe partielle ; préparer et vérifier l&#39;état prévu complet.

**Quel format de demande dois-je utiliser pour un niveau de module ?**
Utilisez `type=userModuleGrade` avec les relations d&#39;élève, de cours et de module dans l&#39;exemple. Inclure `courseInstance` pour l&#39;inscription à plusieurs instances.

**Pourquoi skillInterests et userSkills diffèrent-ils ?**
L’un exprime son intérêt ; l’autre suit les progrès/réalisations des compétences spécifiques à l’utilisateur. Un intérêt n’a pas besoin d’avoir une date/un historique de compétences atteint.

**Puis-je réutiliser le curseur de la nuit dernière pour récupérer uniquement les nouveaux enregistrements ?**
Lancez une nouvelle analyse pour une nouvelle exécution de synchronisation ou utilisez un workflow de modification/synchronisation pris en charge séparément. Utilisez les curseurs renvoyés pour continuer la séquence de requête actuelle, et non comme point de départ enregistré garanti pour une exécution ultérieure.

**Est-ce que assertionUrl télécharge un PDF ou prouve qu&#39;un identifiant est actuellement valide ?**
Non. Il identifie l’assertion JSON. Utiliser les workflows de téléchargement et de vérification de l’émetteur/fournisseur pris en charge ; le partage public nécessite le consentement et l’autorisation.

**Le serveur empêche-t-il la duplication de points externes avec les mêmes valeurs source et eventTime ?**
Ne supposez pas que ce soit le cas. Conservez votre propre ID/journal d’événement stable et vérifiez le résultat de résultats incertains. La payload ne dispose pas de clé de prévention des doublons établie.

**Un 400 signifie-t-il que mon fichier JSON est toujours mal formé ?**
Non. Cela peut signifier une validation d’entrée, une incompatibilité utilisateur/enregistrement, des données indisponibles/masquées, une opération non prise en charge ou un échec générique. Champs de diagnostic réels et état d’Inspect.

**L’utilisateur du DELETE est-il l’API de purge RGPD ?**
Aucune garantie de ce type n&#39;est établie. Le mot de DELETE est une suppression logicielle. Utilisez le workflow de rétention et de purge des comptes/utilisateurs pris en charge pour les exigences d’effacement irréversible.

**La recherche de compte de messagerie authentifie-t-elle une personne ?**
Non. Cela renvoie les associations de compte, et non la preuve d’identité ou l’autorisation au profil d’un autre utilisateur.

## Ressources supplémentaires

Continuez à développer votre intégration avec ces ressources Adobe Learning Manager :

- [Manuel du développeur : authentification, modèles d’API, paramètres et exemples](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Référence de l’API Swagger par zone géographique](#test-in-the-swagger-api-reference). Sélectionnez le rôle correspondant à votre application.
- [Ajouter et gérer des utilisateurs](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurer les catalogues et le partage](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs).
- [Créer des cours et configurer des instances](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses).
- [Configurez la ludification](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/gamification).

En cas d’erreur persistante, contactez l’assistance Adobe Learning Manager en précisant le point de terminaison, les ID de compte/d’enregistrement concernés, l’état de la réponse et les détails de l’erreur expurgée. N’incluez jamais de jetons d’accès ou de secrets client.
