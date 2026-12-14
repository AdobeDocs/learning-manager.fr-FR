---
title: API Adobe Learning Manager Channel - Guide du développeur
description: Intégrez des vidéos sélectionnées, des abonnements aux canaux et des discussions d’élèves dans vos applications.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# API de canal Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

- **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
- **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
- **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Intégrez le contenu vidéo organisé de votre organisation dans une expérience d’apprentissage personnalisée. Utilisez les API de canal pour répertorier les canaux et les enregistrements disponibles, gérer les abonnements et les mentions J’aime de l’élève connecté, afficher des discussions et enregistrer des vues vidéo.

Ce guide couvre les opérations de l’API 12 canaux. Toutes sont des opérations d’élève. Les administrateurs configurent les canaux dans l’interface Adobe Learning Manager ; un jeton d’administration ne fournit pas l’accès à ces points d’entrée.

**Avant de commencer :** enregistrez votre application avec les autorisations d&#39;élève requises. Remplacez chaque exemple d’identifiant par les valeurs de votre compte, puis testez les abonnements, les commentaires, les mentions J’aime et affichez le suivi dans un compte de test avant d’utiliser les données de l’élève.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Portée et mappage des ressources](#scope-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Dépendances de configuration d’administration, d’auteur et d’intégration](#admin-author-and-integration-setup-dependencies)
4. [Authentification, zones géographiques, confidentialité et sécurité en écriture](#authentication-regions-privacy-and-write-safety)
5. [Conventions, familles de charges utiles, pagination et limites](#conventions-payload-families-pagination-and-limits)
6. [Champ de ressource et référence de relation](#resource-field-and-relationship-reference)
7. [Point de terminaison 1 : GET/canaux](#endpoint-1)
8. [Point de terminaison 2 : GET/canaux/liés](#endpoint-2)
9. [Point de terminaison 3 : GET /canaux/consulté](#endpoint-3)
10. [Point de terminaison 4 : GET /channels/{id}/comments](#endpoint-4)
11. [Point de terminaison 5 : POST /channels/{id}/comments](#endpoint-5)
12. [Point de terminaison 6 : GET /channels/{id}/postStats](#endpoint-6)
13. [Point de terminaison 7 : GET /channels/{id}/records](#endpoint-7)
14. [Point de terminaison 8 : POST /channels/{id}/subscription](#endpoint-8)
15. [Point de terminaison 9 : DELETE /channels/{id}/subscription](#endpoint-9)
16. [Point de terminaison 10 : POST /channels/{id}/upvote](#endpoint-10)
17. [Point de terminaison 11 : DELETE /channels/{id}/upvote](#endpoint-11)
18. [Point de terminaison 12 : POST /channels/{id}/view](#endpoint-12)
19. [Résolution des erreurs](#troubleshoot-errors)
20. [Notes d’utilisation importantes](#important-usage-notes)
21. [Création de workflows communs](#build-common-workflows)
22. [Résoudre les problèmes et préparer le lancement](#resolve-issues-and-prepare-for-launch)
23. [FAQ](#faq)
24. [Ressources supplémentaires](#additional-resources)

Pour les appels propres, les clés JSON exactes et les lectures successives de ressources associées, voir [Lire les informations associées sans inclure](#read-related-information-without-include).

## Portée et mappage des ressources

Les canaux apportent dans Adobe Learning Manager du contenu d’apprentissage informel basé sur la vidéo provenant de pages Web d’entreprise et de pages Confluence Cloud. Ces API servent l’expérience de navigation et d’engagement de l’élève connecté. Ils ne permettent pas de créer, modifier, synchroniser, masquer ou supprimer des définitions de couche.

| Ressource ou workflow | Opérations | Ce que votre application reçoit ou modifie |
| --- | --- | --- |
| Canaux disponibles | GET /canaux | Métadonnées du canal, état de l’abonnement, nombre d’activités et ressources d’enregistrement fournies automatiquement |
| Enregistrements de canaux | GET /channels/{id}/records | Une page de métadonnées vidéo et d’URL de lecture |
| L’élève aime | GET /channels/liked ; POST/DELETE /channels/{id}/upvote | ID de publication aimés par l’appelant ; ajout ou suppression de l’ID d’appel |
| Vues des élèves | GET /channels/viewé ; POST /channels/{id}/view | Horodatage de la publication de l&#39;affichage pour l&#39;appelant ; envoi d&#39;un événement d&#39;affichage |
| Discussions vidéo | GET/POST /channels/{id}/comments | Lire une première page de commentaires ou ajouter un commentaire |
| Statistiques vidéo | GET /channels/{id}/postStats | Le nombre de mentions J’aime, J’affiche et Je commente, ainsi que l’état J’aime spécifique à l’appelant |
| Abonnements aux canaux | POST/DELETE /channels/{id}/subscription | S’abonner ou se désabonner de l’appelant |

### Terminologie importante

- **Canal :** une collection de vidéos configurée par l’administrateur. Son type de ressource publique est `channel`.
- **Enregistrement :** des métadonnées d&#39;une vidéo, représentées comme `channelRecording`. L’ID de ressource d’enregistrement, l’ID d’enregistrement source et l’ID de publication sur les réseaux sociaux sont des identifiants différents.
- **Forum et publication :** les identifiants de discussion associés à une vidéo de canal. Utilisez le forum et la publication renvoyés pour cet enregistrement lorsque vous demandez des commentaires, des statistiques, des mentions J’aime ou des vues.
- **Commentaire :** une entrée de discussion représentée par `channelComment`. Un ID de commentaire n’est pas un ID de publication.
- **Abonnement :** choix de l&#39;appelant pour suivre un canal. Il ne s’agit pas d’une inscription ou d’un changement de configuration de canal.
- **Contexte de l&#39;élève :** le contexte effectif du jeton d&#39;accès. Le fait de détenir des rôles d’administrateur ou d’auteur dans l’interface ne transforme pas un jeton d’administrateur en jeton d’élève.

## Référence rapide et matrice des rôles

Tous les chemins ci-dessous sont relatifs à l’hôte régional de votre compte, suivis de `/primeapi/v2`. Les noms et les chemins sont sensibles à la casse. Les portées OAuth sont des attributions d’applications, pas des rôles de compte.

| # | Opération | Portée de l’élève | Disponibilité pour les administrateurs | Succès | Corps de la demande |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /canaux | élève:read | Non pris en charge | 200 | Aucun corps |
| 2 | GET /channels/liked | élève:read | Non pris en charge | 200 | Aucun corps |
| 3 | GET /canaux/consulté | élève:read | Non pris en charge | 200 | Aucun corps |
| 4 | GET /channels/{id}/comments | élève:read | Non pris en charge | 200 | Aucun corps |
| 5 | POST /channels/{id}/comments | élève:write | Non pris en charge | 201 | Fichier JSON plat avec texte de niveau supérieur |
| 6 | GET /channels/{id}/postStats | élève:read | Non pris en charge | 200 | Aucun corps |
| 7 | GET /channels/{id}/records | élève:read | Non pris en charge | 200 | Aucun corps |
| 8 | POST /channels/{id}/subscription | élève:write | Non pris en charge | 200 | Aucun corps |
| 9 | DELETE /channels/{id}/subscription | élève:write | Non pris en charge | 200 | Aucun corps |
| 10 | POST /channels/{id}/upvote | élève:write | Non pris en charge | 200 | Aucun corps |
| 11 | DELETE /channels/{id}/upvote | élève:write | Non pris en charge | 200 | Aucun corps |
| 12 | POST /channels/{id}/view | élève:write | Non pris en charge | 200 | Aucun corps |

La référence API affiche un taux de **15 demandes par minute** pour chaque opération d&#39;élève. Cette valeur est une étiquette d’information, et non la limite imposée (voir la note sur les limites de demande en haut de ce guide). Il n’y a pas de taux d’administration applicable pour ces opérations d’administration non prises en charge.

### Règles d’accès à garder à l’esprit

- Utilisez `learner:read` pour les six opérations de GET et `learner:write` pour les six opérations qui modifient l&#39;engagement. Un workflow d’écriture et de confirmation a également besoin d’un accès en lecture pour sa demande de confirmation.
- Les abonnements, les mentions J’aime et les listes de publications consultées font référence à l’appelant actuel. Aucun paramètre `userId` cible ne permet à ces opérations d&#39;agir pour un autre élève.
- Un jeton d’administration n’est pas un sur-ensemble d’un jeton d’élève. Utilisez l’interface administrateur pour la gestion des canaux et un jeton de contexte d’élève pour ces API.
- Un ID de chemin de canal ne remplace pas les `boardId` et `postId` correspondants pour une vidéo. Obtenez les trois à partir du même canal/workflow d’enregistrement.
- Il n&#39;y a pas d&#39;opération PATCH dans cette famille. Seule la création de commentaire accepte un corps JSON.

## Dépendances de configuration d’administration, d’auteur et d’intégration

### Activation et préparation des canaux

L&#39;**administrateur** possède la configuration des canaux.

1. Dans l&#39;interface Administrateur, sélectionnez **Paramètres des canaux** et activez la fonction Canal.
2. Dans l&#39;onglet **Canaux**, sélectionnez **Ajouter un canal**. Entrez le nom et la description du canal, choisissez **Page web** ou **Page de confluence**, puis entrez l&#39;URL source.
3. Pour le contenu Confluence Cloud, terminez la configuration de l&#39;authentification source décrite dans [Créer des canaux](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/create-channels). Conservez les détails d’authentification source hors des exemples d’API et des journaux partagés.
4. Définissez **Visible par les élèves** pour le canal prévu. Configurez **la synchronisation automatique** séparément. La visibilité de l&#39;élève et la synchronisation automatique sont des paramètres différents.
5. Utilisez **Tester maintenant** pour confirmer que la source configurée produit des vidéos, puis créez ou enregistrez le canal.
6. Si nécessaire, configurez la couleur du thème de canal, la fréquence d&#39;analyse et la profondeur d&#39;analyse sous **Afficher les paramètres avancés**. L&#39;interface utilisateur prend en charge une profondeur d&#39;analyse maximale de 2 ; il s&#39;agit d&#39;un paramètre d&#39;analyse à la source et non d&#39;une profondeur d&#39;inclusion d&#39;API.
7. Ouvrez l’expérience de l’élève avec un élève de test approprié et confirmez que le canal et ses vidéos sont disponibles.

Les formats vidéo sources pris en charge sont MP4 et WebM. La navigation entre les canaux de l’élève dépend d’un canal visible contenant au moins une vidéo. La liste des canaux API peut toujours contenir un canal actif sans liste d’enregistrements remplie.

### Mappage de dépendance de configuration à API

| Propriétaire/paramètre | Impact de l’API | Éléments à vérifier |
| --- | --- | --- |
| Administrateur : fonction Canal | Disponibilité de l’expérience Canaux | Paramètres des canaux ; vérifiez que la fonctionnalité est activée |
| Administrateur : visible par les élèves | Si un canal est exposé aux élèves | Ouvrez le canal et inspectez sa visibilité ; vérifiez-le en tant qu’élève prévu |
| Administrateur : source et tester maintenant | Enregistrement des métadonnées et des URL de lecture | Confirmez que la source produit les vidéos prévues et enregistrez les modifications |
| Administrateur : synchronisation automatique et fréquence d&#39;analyse | Comment les modifications de la source atteignent le canal | Vérification des paramètres de synchronisation séparément de la visibilité |
| Administrateur : contenu source | Quelles vidéos restent disponibles | Inspect la source lorsqu’une vidéo disparaît ou n’a pas d’URL de lecture |
| Administrateur d’intégration : enregistrement de l’application | Autorisations de lecture/écriture des élèves | Applications ; enregistrez ou inspectez l’application et ses portées sélectionnées |
| Élève : abonnements, mentions J’aime et discussion | Engagement spécifique à l’appelant | Ouvrir les canaux Tous, Abonné ou Aimé, et la discussion sur la vidéo |
| Auteur : contenu d’apprentissage formel | Workflows de création distincts | La gestion des canaux est une tâche d’administrateur ; les autorisations Auteur n’autorisent pas ces API |

### Limites de l’interface utilisateur et de l’API

L’interface Administrateur prend en charge la création, la modification, le masquage, la désactivation, la suppression et la configuration des canaux. Ces 12 API prennent en charge l’accès et l’engagement des élèves, pas ces tâches de gestion.

L&#39;interface de l&#39;élève fournit les onglets **Tout**, **Abonné** et **Aimé**, **Afficher tout**, **Regarder la vidéo** et la section **Démarrer la discussion** d&#39;une vidéo. Utilisez-le pour confirmer un abonnement, un J’aime ou un commentaire avec le même élève utilisé pour la demande d’API.

Un événement en mode Canal enregistre un engagement vidéo informel. Ne l’interprétez pas comme une mise à jour de note, de résultat d’achèvement ou de présence à l’apprentissage formel.

## Authentification, zones géographiques, confidentialité et sécurité en écriture

Enregistrez l’application et obtenez un jeton d’accès OAuth avec les autorisations d’élève requises. Utilisez l’hôte affecté à votre compte pour les demandes d’autorisation et d’API.

### Test dans la référence API Swagger

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. Ouvrez la référence pour la région de votre compte. Dans **Sélectionner un rôle**, sélectionnez **Élève** pour les opérations de canal. La sélection de **Administrateur** n&#39;accorde pas l&#39;accès à ces opérations ni ne modifie les privilèges d&#39;un jeton existant.
2. Sélectionnez **Autoriser** et connectez-vous au compte de test correspondant avec les autorisations d&#39;application requises.
3. Développez **canal** et sélectionnez l&#39;opération. Saisissez le chemin d’accès et les valeurs de la requête. Pour la création de commentaires, collez le corps JSON séparé après avoir remplacé les exemples d’identifiants et de texte.
4. Sélectionnez **Tester !**. Il envoie une vraie demande. Utilisez un compte de test pour les commentaires, les abonnements, les mentions J’aime et le suivi des vues.
5. Inspect **URL de demande**, la valeur **Curl** générée, l&#39;état et le corps de la réponse. Confirmez l’hôte régional, les noms de pagination simples et les identifiants de tableau/publication distincts.
6. Biffez les jetons, les informations personnelles et les URL de vidéo restreintes avant de partager les détails de requête, de boucle ou de réponse. La valeur Courbure générée est utile pour le contrôle. Ce guide ne fournit pas d’exemples de ligne de commande.

### En-têtes

Utilisez les en-têtes suivants pour les demandes d’API :

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

Pour **POST /channels/{id}/comments**, utilisez également :

```http
Content-Type: application/json
```

Les exemples HTTP affichent les URL de requête complètes. Les demandes d&#39;abonnement, de vote positif et d&#39;affichage n&#39;ont **aucun corps**. Ne leur ajoutez pas d’enveloppe JSON:API.

### Confidentialité et privilèges minimaux

- Conservez l’accès de chaque élève individuellement. N’utilisez pas de jeton d’élève partagé pour exposer du contenu de canal privé à des utilisateurs anonymes.
- Renvoyer uniquement les informations de contenu et d’engagement appropriées pour l’élève connecté. Les ID de publication et les URL de vidéo ne sont pas des autorisations accordées ou des liens de partage public.
- Le texte des commentaires, les noms d’affichage, les ID utilisateur, les mentions J’aime et les horodatages des vues peuvent être sensibles sur le plan personnel ou organisationnel. Réduisez les journaux et les données mises en cache.
- Ne partagez jamais de jetons d’accès, de secrets d’application, de détails d’authentification source ou de diagnostics de réponse contenant des informations personnelles.
- Les autorisations Auteur et l’accès à l’interface utilisateur Administrateur ne remplacent pas les autorisations d’élève requises par cette famille d’API.

### Traitement sûr des modifications

Enregistrez le canal, le forum, la publication, l’élève et l’action prévus avant toute modification. Après un dépassement de délai ou une erreur, vérifiez le résultat avant de renvoyer la même modification, en particulier pour la création de commentaires.

Valider les sélecteurs de champs de réponse facultatifs avant une écriture. Une erreur de formatage de la réponse peut se produire après qu’une modification a déjà été appliquée. Une réponse 200 ou 201 avec `data: null` n&#39;est pas un échec d&#39;analyse JSON et le suivi des vues nécessite une vérification des résultats distincte.

## Conventions, familles de charges utiles, pagination et limites

### Obtention et utilisation des bons identifiants

Tous les exemples d’identifiants présentés dans ce guide sont fictifs. Remplacez-les par les identifiants retournés pour votre compte. Conservez les ID de ressource tels qu’ils sont renvoyés ; ne dérivez pas un ID de publication en fractionnant un ID d’enregistrement.

| Identificateur | Où l’obtenir | Où l’utiliser |
| --- | --- | --- |
| ID du canal | GET /channels : data[].id | Remplacer {id} dans les chemins de canal |
| ID du forum | GET /channels : data[].attributes.boardId ; ou GET /channels/{id}/recordings : data[].attributes.boardId | paramètre de requête boardId pour les commentaires, les statistiques, les votes positifs et les vues |
| ID de publication | GET /channels/{id}/recordings : data[].attributes.postId | Paramètre de requête postId pour les commentaires, les statistiques, les votes positifs et les vues ; à comparer aux ID de publication liés/affichés |
| Clé source | GET /channels/{id}/recordings : data[].attributes.sourceKey | sourceKey sur GET /channels/{id}/postStats lorsque l&#39;ID de post doit être résolu |
| Enregistrement de l’ID de ressource | GET /channels/{id}/records : data[].id ; ou GET /channels : included[].id où type=channelRecording | Correspondance des ressources et mise en cache des applications ; pas un chemin de canal ou une entrée postId |
| ID d’enregistrement source | Attributs d’enregistrement.recordingId | Identifier les métadonnées vidéo source, et non un ID de canal ou de postId |
| ID du commentaire | GET /channels/{id}/comments : data[].id | Identifier un commentaire renvoyé ; cette famille ne comporte aucune opération de mise à jour/suppression de commentaire |
| ID utilisateur de l’appelant | GET /user : data.id | Identifier l&#39;appelant actuel dans votre application ; aucune entrée utilisateur-cible sur les opérations de canal |
| ID utilisateur du commentateur | GET /channels/{id}/comments : data[].attributes.userId | Recherche de profil /users/{id} de GET autorisé, si nécessaire et autorisé |

Si `postId` est vide mais que `boardId` et `sourceKey` sont disponibles, appelez [postStats](#endpoint-6) et utilisez son `meta.postId` uniquement lorsqu&#39;il est renvoyé. Ne soumettez pas de commentaires ou de réactions avec une pseudo inventée.

Les exemples utilisent systématiquement le canal `410`, le forum `720` et le post `93001`. Ces numéros ne sont pas enregistrés dans votre compte.

### Ressources et enveloppes de métadonnées

Les listes de ressources utilisent `data` comme tableau. Les ressources ont `id`, `type` et `attributes`. Les objets Canal, Enregistrement et Commentaire ne fournissent pas d&#39;objet `relationships`.

Plusieurs opérations retournent plutôt `data: null` avec des informations utiles dans `meta` :

| Opération | Lisez ces touches exactes |
| --- | --- |
| GET /canaux | data[], inclus[], meta.total, meta.count, meta.limit, meta.offset |
| GET /channels/{id}/records | data[], meta.total, meta.limit, meta.offset |
| GET /channels/{id}/comments | données[] |
| GET /channels/liked | meta.likedPostIds[], meta.total |
| GET /canaux/consulté | meta.viewedPosts[].postId, meta.viewedPosts[].viewedAtMs, meta.total |
| GET /channels/{id}/postStats | meta.likeCount, meta.viewCount, meta.commentCount, meta.isLiked, facultatif meta.postId |
| POST/DELETE /channels/{id}/subscription | meta.channel_id |
| POST /channels/{id}/comments ; POST/DELETE /channels/{id}/upvote ; POST /channels/{id}/view | links.self et data:null ; aucune ressource créée n&#39;est fournie |

Les attributs de ressource à valeur nulle sont omis. Traiter les champs absents séparément des valeurs de chaîne zéro, false ou vide. Les ressources d&#39;enregistrement automatique apparaissent dans `included` lorsqu&#39;elles sont fournies, et non dans `data` sur la liste des canaux.

### Les organismes de demande ne sont pas uniformes

| Opération | Format de la demande | Règle importante |
| --- | --- | --- |
| POST /channels/{id}/comments | Objet JSON plat avec texte de niveau supérieur | Content-Type : application/json ; utilisation d’une chaîne non vide ; pas d’enveloppe data/type/attributes |
| POST/DELETE /channels/{id}/subscription | Tracé uniquement, pas de corps | Modifie l&#39;abonnement de l&#39;appelant |
| POST/DELETE /channels/{id}/upvote | Valeurs de requête Path et boardId/postId, pas de corps | Les deux paramètres de requête sont requis |
| POST /channels/{id}/view | Valeurs de requête Path et boardId/postId, pas de corps | Envoyer les deux valeurs pour le suivi des demandes |

Pour les commentaires, l’espace blanc environnant est coupé. Seule la valeur `text` de niveau supérieur est utilisée ; les autres champs du corps ne sélectionnent pas un autre utilisateur, canal ou publication. Fournissez une chaîne JSON même si d’autres valeurs JSON peuvent être converties en texte. Un Null JSON explicite n’est pas un commentaire approprié.

### Pagination et limites

| Opération | Limite par défaut | Décalage par défaut | Limite appliquée | Informations de pagination |
| --- | --- | --- | --- | --- |
| GET /canaux | 100 | 0 | 1-500 | meta.total/count/limit/offset |
| GET /channels/liked | 200 | 0 | 1-500 | meta.total ; offset géré par l&#39;appelant |
| GET /canaux/consulté | 200 | 0 | 1-500 | meta.total ; offset géré par l&#39;appelant |
| GET /channels/{id}/records | 20 | 0 | 1-500 | meta.total/limit/offset |
| GET /channels/{id}/comments | Fixe les 20 premiers | Fixe 0 | Non sélectionnable par l&#39;appelant | Aucun paramètre de pagination ou lien suivant |

Les quatre opérations de pagination appliquent des valeurs par défaut lorsque `limit` ou `offset` est omis. Les limites inférieures à 1 deviennent 1 ; les limites supérieures à 500 deviennent 500 ; les décalages négatifs deviennent 0. Envoyez des limites positives pratiques et des décalages non négatifs au lieu de compter sur la correction.

Utilisez **plain** `limit` et `offset`, et non `page[limit]`, `page[offset]` ou `page[cursor]`. Les noms de page[...] ne contrôlent pas ces pages. Si vous spécifiez une limite de pages[supérieure] à 10, une erreur de dépassement de la limite de pages peut se produire, même si la limite normale correcte prend en charge jusqu&#39;à 500. Supprimez le paramètre incorrect au lieu de réduire la limite de canaux à 10.

Aucune opération de canal ne génère `links.next`. Après avoir traité une page, avancez le décalage normal de la limite appliquée. Utilisez `meta.limit` lorsqu&#39;il est présent ; sinon, utilisez la limite demandée après la correction 1-500. Arrêter lorsque la page demandée est vide. N&#39;utilisez pas un enregistrement de secours `meta.total` seul comme preuve que toutes les vidéos ont été récupérées.

Les valeurs doivent être des nombres entiers qui correspondent à l&#39;entrée d&#39;entier de la demande. Des décalages très importants peuvent entraîner des erreurs arithmétiques de décalage. Les positions de pagination ne sont pas des points de contrôle de synchronisation durables ; les curseurs d’autres familles d’API ne peuvent pas être utilisés ici.

### Tri, filtres et champs dispersés

Il n&#39;y a pas de filtre `sort`, `ids`, de filtre de nom de canal, de filtre réservé aux abonnés ou de filtre de date pris en charge pour ces opérations. Leur ajout ne fournit pas ces comportements de sélection.

Utilisez `isSubscribed` dans la liste des canaux pour créer une vue Abonné. Intersection des ID de publication liés avec les valeurs `postId` d&#39;enregistrement disponibles pour créer une vue Lié. Ne pensez pas que la liste des liens contient uniquement des enregistrements de canaux ou que chaque publication répertoriée est toujours disponible.

Les enregistrements fournis automatiquement avec la liste des canaux sont assemblés en groupes d’activités triés par ordre décroissant d’horodatage publié. Il ne s’agit pas d’un ordre global sur tous les canaux. Le point de terminaison d’enregistrement dédié conserve son ordre renvoyé ; les autres listes n’établissent pas d’ordre sélectionnable par le client.

Les réponses de lecture peuvent utiliser des sélecteurs de champs fragmentés tels que `fields[channel]`, `fields[channelRecording]` et `fields[channelComment]`. Sélectionnez des noms dans les tables de champs de la section 6. La ressource `id` et `type` restent en dehors des attributs et la sélection des champs ne filtre pas `meta`.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

Conservez les attributs d’identifiant nécessaires à l’opération suivante. Testez les sélecteurs de champ sur une demande de lecture avant de les utiliser sur une demande d’écriture.

### Lire les informations associées sans inclure

L&#39;extension `include` demandée n&#39;est **pas prise en charge** par une opération de canal. Cela s’applique aux deux rôles : les opérations de l’élève ne développent pas les chemins demandés et les opérations elles-mêmes ne sont pas disponibles dans le contexte d’administration. Il n&#39;y a pas de tracés d&#39;inclusion imbriqués ou polymorphes dans cette famille.

Les enregistrements `included` automatiques sur GET /channels ne signifient pas qu&#39;un paramètre `include=recordings` est pris en charge. Gardez d’abord l’appel propre, puis récupérez des informations supplémentaires avec le point d’entrée approprié.

**Étape 1 : lire les canaux sans inclure.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Cet exemple abrégé illustre l’association entre un canal et un enregistrement fourni automatiquement :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**Étape 2 : faites correspondre les ressources et les champs d’association.**

Recherchez le canal dans `data[]` par son `(type,id)` : `(channel,410)`. Recherchez des objets d&#39;enregistrement dans `included[]` par leur propre `(type,id)`. Comparez le chiffre `attributes.channelId` de l&#39;enregistrement avec l&#39;ID de canal exprimé sous la forme du même texte d&#39;identifiant. Ne pas faire correspondre par position de tableau, par `boardId` seul ou par `id` sans `type`.

`boardId`, `postId`, `sourceKey` et `channelId` sont des attributs et non une liaison de relation. Un objet `relationships` absent n&#39;établit pas que le canal, le forum ou le post correspondant n&#39;existe pas.

**Étape 3 : récupération d’une page d’enregistrement dédiée.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Lisez les `data[].attributes.boardId`, `postId` et `sourceKey` de l’enregistrement. Pour plus de vidéos, faites avancer `offset`. Les enregistrements automatiques de la liste des canaux ne constituent pas une exportation d’enregistrement complète.

**Étape 4 : récupérez les statistiques et la discussion pour cette publication.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Les statistiques sont dans `meta`. Les commentaires se trouvent dans `data[]`, chacun avec `type=channelComment`. Si l’ID de publication doit être résolu, envoyez plutôt la clé source de l’enregistrement :

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Utilisez `meta.postId` uniquement s&#39;il est renvoyé. Zéro décompte sans ID de post ne prouve pas qu&#39;un vrai post n&#39;a pas d&#39;activité.

**Étape 5 : récupérez un profil utilisateur uniquement lorsque cela est nécessaire et autorisé.**

Les commentaires fournissent déjà `attributes.userName`, `initials` et `userId`. Si une recherche de profil autorisée est nécessaire, utilisez l&#39;ID utilisateur retourné avec GET /users/{id} ; utilisez GET /user pour l&#39;appelant. L&#39;ajout de `include=user` à un appel de canal n&#39;effectue pas cette recherche.

Toutes les activités d&#39;enregistrement conservent le type de ressource `channelRecording`. `activityType` n&#39;est pas un type de ressource polymorphe ni un remplacement pour `type` dans la correspondance des ressources.

## Champ de ressource et référence de relation

### Attributs de canal

La racine `id` est une chaîne et `type` est `channel`. Les noms suivants appartiennent à `attributes`.

| Champ | Valeur JSON | Signification et manipulation |
| --- | --- | --- |
| name | String | Nom d’affichage du canal |
| description | String | Description du canal ; peut être vide |
| isSubscribed | Booléen | Indique si l&#39;appelant actuel s&#39;abonne |
| activé | Booléen | État de configuration de canal associé à la synchronisation automatique ; pas un test de visibilité en soi |
| l&#39;état | String | Les canaux répertoriés ont l’état ACTIF |
| boardId | Entier | ID de la carte pour la discussion vidéo ; à utiliser comme boardId, et non comme ID de canal |
| recordingCount | Entier | Nombre accompagnant le jeu d’enregistrements récupéré ; ne pas utiliser comme total de vidéo active complet garanti |
| newCount | Entier | Nombre de nouvelles activités d&#39;enregistrement fournies ; peut être zéro |
| deletedCount | Entier | Nombre d&#39;activités d&#39;enregistrement supprimé fourni ; peut être zéro |
| summaryLabel | Chaîne lorsqu’elle est présente | Non fourni par ces réponses ; ne l’exigez pas pour l’affichage |
| couleur | String | Couleur du thème de la couche, telle qu’une couleur hexadécimale |

### Enregistrement des attributs

La racine `id` est un ID de ressource d&#39;enregistrement opaque, tel que `rec-410-a1111111-2222-4333-8444-555555555555`. `type` est `channelRecording`.

| Champ | Valeur JSON | Signification et manipulation |
| --- | --- | --- |
| titre | String | Titre de la vidéo ; un titre de secours peut être fourni |
| haut-parleur | String | Texte d’affichage du haut-parleur ; peut être vide |
| balise | String | Texte de la catégorie vidéo ; peut être vide |
| durationSeconds | Entier | Durée en secondes lorsqu’elle est fournie |
| url | String | URL de lecture ; vide pour un enregistrement supprimé |
| l&#39;état | String | Statut de l&#39;enregistrement ; le statut manquant est défini par défaut sur ACTIF ; DELETED identifie la suppression |
| isDeleted | Booléen | Indique si l’enregistrement est marqué comme supprimé |
| isNew | Booléen | Marqueur d’activité ; les pages d’enregistrement dédiées utilisent false |
| activityType | String | Catégorie d’activité ACTIVE, NEW ou DELETED ; les pages d’enregistrement dédiées utilisent ACTIVE |
| publishDateMs | Entier | Epoch milliseconds ; peut revenir à createdDateMs |
| createdDateMs | Entier | Époque en millisecondes lorsqu’elle est fournie |
| channelId | Entier | ID du canal parent ; à associer à l’ID de chaîne de la ressource de canal |
| channelName | String | Nom d’affichage du canal parent |
| boardId | Entier | ID du forum de discussion |
| sourceKey | String | Clé de recherche de source ; à utiliser avec postStats si un ID de publication doit être résolu |
| postId | String | ID de publication pour les commentaires, les statistiques, les mentions J’aime et les affichages ; peut être vide |
| recordingId | String | Identifiant d’enregistrement source ; non interchangeable avec l’ID racine ou le postId |

Utilisez la gestion numérique compatible 64 bits pour les millisecondes de l’époque et les ID de canal/carte numériques. Ne les contraignez pas à une représentation d’horodatage 32 bits. Les horodatages nuls ou non valides peuvent être omis ; ne traitez pas l’omission comme l’époque Unix.

Le jeu d&#39;enregistrements automatiques peut contenir des listes d&#39;activités qui se chevauchent. Les ressources partageant la même `(type,id)` conservent leur première occurrence fournie, de sorte que `isNew` et `activityType` ne sont pas des marqueurs durables à l&#39;état non lu ou à flux de modification. Inspect `isDeleted` et `url` avant d’offrir la lecture.

### Attributs de commentaire

`type` est `channelComment` et la racine `id` est l&#39;ID du commentaire.

| Champ | Valeur JSON | Signification et manipulation |
| --- | --- | --- |
| texte | String | Texte du commentaire ; peut être vide |
| userId | String | ID utilisateur du commentateur lorsqu’il est fourni |
| userName | String | Nom d’affichage ; possibilité de fournir un nom de secours générique |
| paraphe | String | Afficher le paraphe ; une fonction de secours peut être fournie |
| dateCreated | String | Date de création du commentaire lorsqu’elle est fournie |

### Relations et métadonnées

Ces trois modèles de ressources n&#39;ont pas de champs de relation. Ne créez pas de chemins `relationships.board`, `relationships.post` ou `relationships.user` à partir de noms d&#39;attributs.

`meta.viewedPosts` contient des objets ordinaires avec `postId` et `viewedAtMs` ; ce ne sont pas des ressources JSON:API avec leurs propres `type`/`id`. `meta.likedPostIds` est une liste de chaînes post-ID. Conservez cette distinction lors de leur correspondance avec des attributs d’enregistrement.

## Point de terminaison 1

**GET/canaux**

### Objectif

Lire les métadonnées du canal et l’état d’abonnement de l’élève connecté. La réponse peut également contenir des ressources d&#39;enregistrement et des comptes d&#39;activité fournis automatiquement.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:read | 15 demandes/minute | Aucune extension demandée ; les ressources d’enregistrement sont fournies automatiquement |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| limite | Requête | Non | 100 | Nombre entier ; corrigé à 1-500 |
| décalage | Requête | Non | 0 | Nombre entier ; les valeurs négatives deviennent 0 |
| fields[channel] | Requête | Non | Tous les attributs fournis | Noms de champ de canal séparés par des virgules de la section 6 |
| fields[channelRecording] | Requête | Non | Tous les attributs fournis | Noms des champs d’enregistrement séparés par des virgules de la section 6 |

### Demande et réponse

Commencez par un appel clair. La deuxième demande sélectionne explicitement la première page.

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

Réponse illustrative 200 pour la demande de pagination explicite :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Lire les ID de canal de `data[].id`. Lire `boardId` à partir du canal ou de ses attributs d&#39;enregistrement. L&#39;enregistrement des valeurs `postId`, et non de leurs ID d&#39;enregistrement racine, est une entrée pour les opérations d&#39;engagement vidéo.

### Pagination, tri et informations associées

Avancez le `offset` brut de `meta.limit` ; il n&#39;y a pas de lien ou de curseur suivant. Par exemple, après le décalage 0 avec la limite 20, demandez le décalage 20. `meta.count` décrit la page d&#39;ID de canal sélectionnée et `meta.total` la liste d&#39;ID de canal active.

Il n&#39;existe aucun paramètre de tri ou de filtre pris en charge. Utilisez `isSubscribed` pour créer une vue Abonné à partir des canaux renvoyés. L&#39;extension d&#39;inclusion demandée n&#39;est pas prise en charge pour les élèves ; le contexte d&#39;administration ne peut pas appeler l&#39;opération. Voir [procédure pas à pas pour un appel propre](#read-related-information-without-include) pour la correspondance automatique des ressources incluses.

### Erreurs et mises en garde

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Entrée numérique ou de pagination non valide | 400 | [Pagination et entrée numérique](#paging-and-numeric-input) |
| Sélection de champ non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible de récupérer les informations de canal | 503 ; Service non disponible | [Service non disponible](#service-unavailable) |

Une page de canal vide comporte `data: []`. Un canal actif peut être renvoyé avec `enabled: false` ; ce champ n&#39;est pas un test de visibilité autonome.

Le jeu d’enregistrements automatiques est demandé sous la forme d’une page initiale de 100 enregistrements ordinaires par canal, plus les listes d’activités fournies. Les informations d’enregistrement/d’activité peuvent être incomplètes lorsque la demande de canal aboutit. Utilisez le point de terminaison d&#39;enregistrement dédié pour les pages vidéo successives et n&#39;interprétez pas `recordingCount` comme un total de vidéo active complet garanti.

## Point de terminaison 2

**GET /channels/liked**

### Objectif

Récupérez les ID de publication approuvés par l’élève connecté. Utilisez ces ID avec les métadonnées d’enregistrement disponibles pour créer une vue Lié.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:read | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| limite | Requête | Non | 200 | Nombre entier ; corrigé à 1-500 |
| décalage | Requête | Non | 0 | Nombre entier ; les valeurs négatives deviennent 0 |

### Demande et réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

Réponse illustrative 200 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

Lire `meta.likedPostIds` et non `data[].id`. Faites correspondre ces chaînes à `attributes.postId` dans les ressources d’enregistrement obtenues à partir de GET /channels/{id}/recordings ou fournies automatiquement avec GET /channels.

### Pagination, tri et informations associées

Avancer le décalage brut de la limite de demande appliquée. Il n&#39;y a pas de lien `meta.limit` ou suivant dans cette réponse. `meta.total` décrit la liste complète des ID de publication liée avant que cette page ne soit sélectionnée.

Aucun tri, filtre d’ID ou extension d’inclusion n’est pris en charge. La réponse ne contient pas de titres vidéo, d&#39;URL ni de relation de publication JSON:API. Récupérez les enregistrements disponibles séparément et comparez leurs ID de publication.

### Erreurs et mises en garde

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Entrée numérique ou de pagination non valide | 400 | [Pagination et entrée numérique](#paging-and-numeric-input) |
| Sélection de champ non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| La demande ne peut pas être traitée | 400 ; Erreur générique. Vérifiez votre saisie. | [Erreurs de requête génériques](#generic-request-errors) |

La liste d&#39;ID de publication liée n&#39;est pas limitée aux publications d&#39;enregistrement de canal. Il ne s’agit pas d’une suppression ou d’une vérification de visibilité, et un ID répertorié n’autorise pas l’accès à sa publication. Afficher uniquement les enregistrements correspondants qui sont disponibles dans le workflow de canal de l’élève. Une liste vide est représentée par `meta.likedPostIds: []` et `meta.total: 0`, tandis que `data` reste nul.

## Point de terminaison 3

**GET /canaux/consulté**

### Objectif

Récupérez les horodatages d’enregistrement et de post-affichage associés à l’élève connecté. Faites correspondre chaque ID de publication aux métadonnées d’enregistrement disponibles pour présenter l’engagement vidéo précédent.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:read | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| limite | Requête | Non | 200 | Nombre entier ; corrigé à 1-500 |
| décalage | Requête | Non | 0 | Nombre entier ; les valeurs négatives deviennent 0 |

### Demande et réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

Réponse illustrative 200 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts` contient des objets ordinaires, pas des ressources JSON:API. Lisez `postId` et `viewedAtMs` ; l&#39;horodatage correspond à des millisecondes d&#39;époque. Obtenez les métadonnées de la vidéo correspondante à partir de GET /channels/{id}/records et comparez `attributes.postId`.

### Pagination, tri et informations associées

Avancer le décalage brut de la limite de demande appliquée. Il n’y a pas d’ordre de tri suivant sélectionné par l’appelant, le curseur ou le lien. Aucune extension d&#39;inclusion n&#39;est prise en charge dans le contexte de l&#39;élève ; le contexte administrateur ne peut pas appeler l&#39;opération. La liste d’affichage ne développe pas le post, le canal ou le profil de l’élève.

### Erreurs et mises en garde

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Entrée numérique ou de pagination non valide | 400 | [Pagination et entrée numérique](#paging-and-numeric-input) |
| Sélection de champ non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible de récupérer les informations d&#39;affichage | 400 ; Erreur générique. Vérifiez votre saisie. | [Erreurs de requête génériques](#generic-request-errors) |

Un horodatage de publication visualisée n’est pas une durée de visionnage, un pourcentage d’achèvement ou une note. Gardez-le à l’écart des rapports d’étape officiels. Après POST /channels/{id}/view, lisez cette liste pour confirmer les informations d&#39;affichage du post cible ; ne vous basez pas uniquement sur l&#39;état du POST.

## Point de terminaison 4

**GET /channels/{id}/comments**

### Objectif

Récupérez les 20 premiers commentaires pour une publication d’enregistrement, avec les informations d’affichage des commentaires le cas échéant.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:read | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels data[].id. Il n&#39;est pas utilisé pour sélectionner la vidéo : `boardId` et `postId` le font, et l&#39;API ne vérifie pas qu&#39;ils appartiennent à ce canal |
| boardId | Requête | Non ; envoyer pour la publication cible | Chaîne vide | Attributs d’enregistrement correspondants.boardId |
| postId | Requête | Non ; envoyer pour la publication cible | Chaîne vide | Attributs d’enregistrement correspondants.postId ; pas de données d’enregistrement.id |
| fields[channelComment] | Requête | Non | Tous les attributs fournis | Nom des champs de commentaire de la section 6 |

Obtenez la paire forum/post à partir de GET /canaux/{id}/enregistrements pour le canal sélectionné. Bien que les paramètres de requête aient des valeurs par défaut vides, ces valeurs par défaut n&#39;identifient pas la discussion vidéo que vous souhaitez afficher.

### Demande et réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

Réponse illustrative 200 :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

Lisez `data[].attributes.text` pour afficher et `data[].id` pour identifier le commentaire. Le commentateur `userId` peut être utilisé avec une recherche GET /users/{id} autorisée si davantage d&#39;informations de profil sont nécessaires ; préférez les champs d&#39;affichage fournis lorsqu&#39;ils sont suffisants.

### Pagination, tri et informations associées

Cette opération récupère une première page fixe de 20 commentaires au décalage 0. Aucune limite, aucun décalage, aucun tri, aucun lien suivant ni aucun curseur ne sont exposés. L’ajout de la limite/du décalage brut ne récupère pas les pages de commentaire ultérieures.

Il n’existe aucune relation de commentaire ou aucun chemin d’accès inclus pris en charge. Un ID utilisateur dans les attributs n&#39;est pas `relationships.user.data` et l&#39;ajout d&#39;include=user ne récupère pas de profil utilisateur.

### Erreurs et mises en garde

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| La demande ne peut pas être traitée | 400 ; Erreur générique. Vérifiez votre saisie. | [Erreurs de requête génériques](#generic-request-errors) |

Les noms d&#39;affichage et les initiales peuvent utiliser des options génériques. Un tableau de commentaires vide peut également se produire lorsque les informations de commentaire ne peuvent pas être interprétées. Vérifiez la discussion de la même vidéo dans l&#39;interface de l&#39;élève avant de conclure qu&#39;elle n&#39;a pas de commentaires.

L’ID de chemin de canal ne remplace pas la paire carte/publication de la vidéo. Conservez tous les identifiants associés au même enregistrement renvoyé et ne traitez pas un ID de chemin d’accès comme une autorisation d’accès à une publication arbitraire.

## Point de terminaison 5

**POST /channels/{id}/comments**

### Objectif

Ajoutez un commentaire à une publication d’enregistrement en tant qu’élève connecté. C&#39;est la seule opération de corps JSON de la famille.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:write | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

Les demandes de confirmation de lecture nécessitent également l&#39;élève :read. Une création réussie renvoie **201 Créé**, sans ressource de commentaire nouvellement créée dans la réponse.

### Avant d’envoyer

1. **Administrateur d&#39;intégration :** confirmez que l&#39;application a un élève:write, plus un élève:read pour les appels de découverte et de confirmation.
2. **Administrateur :** assurez-vous que le canal prévu est visible, que sa source a réussi le **test** et que la vidéo est disponible pour l&#39;élève participant au test.
3. **Élève :** ouvrez la vidéo prévue et sa section **Démarrer la discussion** pour confirmer le contexte de discussion approprié.
4. Récupérez l&#39;ID de canal à partir de GET /channels et sa paire de cartes/publications correspondante à partir de GET /channels/{id}/records.
5. Remplacez le canal d’échantillonnage 410, la carte 720, le 93001 de publication et l’exemple de texte. Les exemples d’identifiants n’identifient pas les enregistrements de votre compte.

### Paramètres et corps

| Paramètre ou champ | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels. Il n&#39;est pas utilisé pour sélectionner la publication : `boardId` et `postId` le font, et l&#39;API ne vérifie pas qu&#39;ils appartiennent à ce canal |
| boardId | Requête | Non ; envoyer pour la publication cible | Chaîne vide | Attributs d’enregistrement correspondants.boardId |
| postId | Requête | Non ; envoyer pour la publication cible | Chaîne vide | Attributs d’enregistrement correspondants.postId |
| texte | Corps JSON, niveau supérieur | Oui pour un commentaire valide | Aucune | Chaîne de commentaire non vide ; l’espace blanc environnant est coupé |

Ne placez pas de texte sous `data.attributes`. Les autres champs du corps sont ignorés et ne sélectionnent pas un autre élève ou publication. Envoyer une chaîne JSON, et non une valeur nulle, un nombre, un Booléen, un tableau ou un objet : les valeurs peuvent être converties en texte plutôt que rejetées pour leur type JSON.

### Procédé et chemin

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### Corps JSON prêt pour le collage

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

Cet objet JSON plat est le corps complet de la demande publique. Il n’a pas besoin d’enveloppe de type, d’ID ou de relations.

### Réponse et confirmation

Réponse illustrative **201 créée** :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. Demandez à /channels/410/comments d’utiliser les mêmes paramètres boardId et postId et d’utiliser le même élève.
2. Recherchez le nouveau texte et les informations sur les commentaires. Les ID de commentaire proviennent de `data[].id` sur cette lecture, pas de la réponse du POST.
3. Si le commentaire ne figure pas dans les 20 premières entrées, inspectez la section **Démarrer la discussion** de la vidéo dans l&#39;interface de l&#39;élève. Ne publiez pas de doublon simplement parce que la première page API corrigée ne l’affichait pas.
4. Après une erreur de délai d’attente ou de réponse, vérifiez cette discussion avant de réessayer.

### Pagination, tri, erreurs et avertissements

La création ne comporte pas de pagination, de tri ni d’extension include. L&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Texte manquant ou avec espaces | 400 ; Requête incorrecte. Vérifier l’URL, les paramètres et les en-têtes ; source.info : le texte du commentaire est requis | [Commenter le texte](#comment-text) |
| Corps JSON incorrect | 400 ; Format non valide fourni pour les attributs/le corps, veuillez vérifier votre payload d’entrée | [Corps JSON](#json-body) |
| Type de contenu incorrect | 400 ; types de médias non pris en charge | [Types de médias](#media-types) |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ de réponse non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible de terminer la demande de commentaire | 400 ; Erreur générique. Vérifiez votre saisie. | [Erreurs de requête génériques](#generic-request-errors) |

Un corps manquant ou un corps sans texte de niveau supérieur ne peut pas créer de commentaire valide. Des erreurs de champ de réponse facultatif peuvent se produire après l’envoi d’un commentaire. Par conséquent, effectuez toujours une vérification des résultats avant une autre tentative.

## Point de terminaison 6

**GET /channels/{id}/postStats**

### Objectif

Récupérer le nombre de publications J’aime, vues et commentaires d’un enregistrement, et si l’élève actuel l’a aimé. Vous pouvez également utiliser une clé source pour obtenir un ID de publication manquant.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:read | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels. Il n&#39;est pas utilisé pour sélectionner la publication : `boardId` et `postId` (ou `sourceKey`) le font, et l&#39;API ne vérifie pas qu&#39;ils appartiennent à ce canal |
| boardId | Requête | Non ; envoyer pour une recherche utile | Chaîne vide | Attributs d’enregistrement correspondants.boardId |
| postId | Requête | Non | Chaîne vide | Attributs d’enregistrement correspondants.postId ; a la priorité sur sourceKey |
| sourceKey | Requête | Non | Chaîne vide | Attributs d’enregistrement correspondants.sourceKey ; utilisé avec boardId lorsque postId est absent ou vide |

Envoyez boardId avec l’ID de publication ou la clé source de l’enregistrement sélectionné. Si postId est fourni, sourceKey ne le remplace pas.

### Demandes et réponses

Utilisez l’ID de publication lorsqu’il est disponible :

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

Utilisez la clé source lorsqu’un ID de publication doit être résolu :

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

Réponse illustrative 200 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

Lire les statistiques à partir de `meta`, et non à partir des attributs de ressource. La réponse de recherche de clé source peut contenir `meta.postId`. Utilisez cet ID renvoyé avec le forum pour les commentaires et les réactions.

### Informations de recherche manquantes

Lorsqu&#39;aucun ID de publication n&#39;est disponible ou que la recherche de clé source ne résout pas un ID, la réponse peut être 200 avec zéro décompte et isLiked=false, sans `meta.postId`. Ce résultat abrégé montre ce cas :

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

Ne déduisez pas de ce résultat qu&#39;un post réel et accessible n&#39;a aucune activité. Récupérez à nouveau les identifiants de l’enregistrement et confirmez la vidéo prévue dans l’interface de l’élève avant d’envoyer une écriture.

### Pagination, tri, informations associées et erreurs

Les statistiques sont un seul résultat de métadonnées, sans pagination, tri ni extension d’inclusion. Il n&#39;y a pas de ressource post associée dans le chemin de relation inclus et non polymorphe.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible de récupérer les statistiques | 503 ; Service non disponible | [Service non disponible](#service-unavailable) |

Un ID de chemin de canal n&#39;effectue pas la recherche de post par lui-même. Conservez la paire tableau/post correspondante et utilisez `meta.isLiked` avec le même élève lors de la confirmation d&#39;un vote positif ou de sa suppression.

## Point de terminaison 7

GET /channels/{id}/records

### Objectif

Récupérer une page d’enregistrement de métadonnées pour le canal sélectionné. Utilisez ce point de terminaison pour les pages vidéo successives au lieu de traiter les enregistrements automatiques de la liste des canaux comme une exportation complète.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:read | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Paramètres

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels data[].id |
| limite | Requête | Non | 20 | Nombre entier ; corrigé à 1-500 |
| décalage | Requête | Non | 0 | Nombre entier ; les valeurs négatives deviennent 0 |
| fields[channelRecording] | Requête | Non | Tous les attributs fournis | Enregistrement des noms de champ de la section 6 ; conservation des identifiants nécessaires à l’engagement |

### Demande et réponse

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

Réponse illustrative 200 :

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

Utilisez `attributes.postId` et `boardId` pour la discussion et les réactions de la vidéo. Utilisez `sourceKey` avec postStats si l&#39;ID de publication est vide. N’utilisez pas l’ID d’enregistrement racine comme ID de publication ou ID de canal.

### Pagination, tri et informations associées

Avancer le décalage normal de `meta.limit`. Il n’y a pas de lien ou de curseur suivant. Le `meta.total` signalé peut revenir à la taille de la page d&#39;enregistrement actuelle. N&#39;utilisez donc pas ce dernier comme décompte vidéo complet.

Aucun tri ni extension d&#39;inclusion n&#39;est demandé. Le point de terminaison préserve l&#39;ordre d&#39;enregistrement retourné et fournit les ressources d&#39;enregistrement dans `data[]`, et non dans le forum, la publication ou les relations utilisateur étendues. Utilisez les points d’entrée de statistiques/commentaires séparés avec les identifiants de l’enregistrement.

### Erreurs et mises en garde

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Entrée numérique ou de pagination non valide | 400 | [Pagination et entrée numérique](#paging-and-numeric-input) |
| Sélection de champ non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible de récupérer les informations de canal ou d’enregistrement | 503 ; Service non disponible | [Service non disponible](#service-unavailable) |

Une page vide renvoie `data: []`. Un 503 n&#39;est pas la preuve qu&#39;un canal n&#39;existe pas ; obtenez à nouveau l&#39;ID du canal et inspectez sa configuration avant de tirer cette conclusion.

Les pages d&#39;enregistrement dédiées utilisent `isNew=false` et `activityType=ACTIVE`. Inspect `status`, `isDeleted` et l’URL de lecture séparément. Les enregistrements supprimés ont une URL vide ; n’offrez pas de lecture pour eux. Les horodatages en millisecondes nécessitent une gestion numérique compatible 64 bits.

## Point de terminaison 8

**POST /channels/{id}/subscription**

### Objectif

Abonnez l’élève connecté à un canal. Cela ne modifie pas la définition du canal ou l’abonnement d’un autre élève.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:write | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Avant d’envoyer

1. **Administrateur d’intégration :** confirmez l’élève:write ; les demandes de découverte et de lecture ont également besoin de l’élève:read.
2. **Administrateur :** préparez un canal visible et confirmez sa disponibilité source/vidéo dans l&#39;interface Canaux.
3. **Élève :** sélectionnez le canal prévu dans GET /channels. Remplacez l&#39;exemple 410 par son `data[].id` et utilisez le même élève pour l&#39;écriture et la confirmation.

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels data[].id |

**Aucun corps.** Il n&#39;y a pas de paramètres de requête requis.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Réponse illustrative 200 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

La clé renvoyée est `meta.channel_id`, avec un trait de soulignement. Il identifie le canal cible, et non une ressource d’abonnement ou un nouvel ID utilisateur.

### Confirmer le résultat

1. Relisez GET /channels avec le même élève, en effectuant la pagination nécessaire pour localiser la cible `data[].id`.
2. Confirmez `attributes.isSubscribed=true` sur ce canal.
3. Dans l&#39;interface de l&#39;élève, recherchez le canal **Canaux abonnés**.
4. Après un délai d’expiration ou une erreur, effectuez cette lecture avant une autre demande d’abonnement.

### Pagination, tri, informations associées et erreurs

L’écriture ne comporte pas de pagination, de tri ni d’extension include. La réponse fournit `data:null` et les métadonnées, et non un objet d&#39;abonnement associé. Accès administrateur non pris en charge.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect ou accès refusé | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ de réponse non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Demande rejetée | 400 ; utiliser le titre et les informations renvoyés | [Erreurs de requête génériques](#generic-request-errors) |
| Échec du traitement de la demande | 500 ; Une erreur interne s&#39;est produite | [Erreurs de requête génériques](#generic-request-errors) |
| Service non disponible | 503 ; Service non disponible | [Service non disponible](#service-unavailable) |

N’ajoutez pas d’ID utilisateur cible ou de corps JSON pour abonner une autre personne. Un accusé de réception de métadonnées n’est pas le champ d’état d’abonnement actuel ; confirmez l’état via le canal read.

## Point de terminaison 9

**DELETE /channels/{id}/subscription**

### Objectif

Supprimez l’abonnement de l’élève connecté à un canal. Il s’agit d’une action de désabonnement, et non de suppression du canal.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:write | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Avant d’envoyer

1. **Administrateur d&#39;intégration :** confirmez l&#39;élève:write et l&#39;élève:read pour le workflow de lecture en amont.
2. **Élève :** localisez le canal prévu dans GET /channels et inspectez `isSubscribed`. Remplacez l’échantillon 410 par l’ID de canal renvoyé.
3. Utilisez le même élève pour la désinscription et la confirmation. Les commandes de gestion des canaux de l’administrateur sont distinctes de cette action d’abonnement personnelle.

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels data[].id |

**Aucun corps.** Il n&#39;y a pas de paramètres de requête requis.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

Réponse illustrative **200** et non 204 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### Confirmer le résultat

1. Relisez l’option GET/canaux et localisez le même canal, en effectuant une pagination si nécessaire.
2. Confirmez `attributes.isSubscribed=false`.
3. Dans l&#39;interface de l&#39;élève, vérifiez que le canal n&#39;apparaît plus sous **Abonné** ; la navigation disponible sur les canaux est distincte de l&#39;abonnement.
4. Si la demande a expiré ou a renvoyé une erreur, vérifiez l’état avant de l’envoyer à nouveau.

### Pagination, tri, informations associées et erreurs

Il n’y a pas de pagination, de tri ni d’extension include. L&#39;opération n&#39;est pas disponible dans le contexte d&#39;administration. Le résultat est des métadonnées plutôt qu’une ressource de canal supprimée.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect ou accès refusé | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ de réponse non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Demande rejetée | 400 ; utiliser le titre et les informations renvoyés | [Erreurs de requête génériques](#generic-request-errors) |
| Échec du traitement de la demande | 500 ; Une erreur interne s&#39;est produite | [Erreurs de requête génériques](#generic-request-errors) |
| Service non disponible | 503 ; Service non disponible | [Service non disponible](#service-unavailable) |

N&#39;interprétez pas la commande unsubscribe comme un changement de configuration de canal ou ne supposez pas que sa réponse contient un attribut `isSubscribed` mis à jour.

## Point de terminaison 10

**POST /channels/{id}/upvote**

### Objectif

Ajoutez l’élément J’aime de l’élève connecté au post d’enregistrement sélectionné.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:write | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Avant d’envoyer

1. **Administrateur d’intégration :** confirmer l’élève:write ; les appels de découverte et de confirmation ont besoin de l’élève:read.
2. **Administrateur :** vérifiez que le canal prévu est visible et que sa source vidéo est disponible.
3. **Élève :** sélectionnez une vidéo qui peut être ouverte dans l&#39;expérience Canaux. Obtenez son ID de canal à partir de GET /channels et sa paire carte/post à partir de GET /channels/{id}/recordings.
4. Remplacez le canal 410, le tableau 720 et 93001 par les valeurs correspondantes de votre compte de test. N’utilisez pas l’ID de ressource d’enregistrement dans postId.

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels. Il n&#39;est pas utilisé pour sélectionner la publication : `boardId` et `postId` le font, et l&#39;API ne vérifie pas qu&#39;ils appartiennent à ce canal |
| boardId | Requête | Oui | Aucune | Attributs d’enregistrement correspondants.boardId |
| postId | Requête | Oui | Aucune | Attributs d’enregistrement correspondants.postId ; résoudre le problème par postStats si nécessaire |

**Aucun corps.** Envoyez les deux paramètres de requête avec des identifiants réels.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Réponse illustrative 200 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Confirmer le résultat

1. Demandez /channels/410/postStats avec boardId=720 et postId=93001, en utilisant vos identifiants de remplacement et le même élève.
2. Confirmez `meta.isLiked=true`. La réponse POST ne contient pas elle-même cet état.
3. Si nécessaire, lisez GET /channels/liked, pagiez si nécessaire et recherchez l&#39;ID de publication dans `meta.likedPostIds`.
4. Dans l&#39;interface de l&#39;élève, vérifiez le contrôle **J&#39;aime** de la vidéo ou l&#39;entrée correspondante sous **J&#39;aime**.
5. Après un dépassement de délai ou une erreur, confirmez l’état actuel avant de tenter de nouveau de faire de même.

### Pagination, tri, informations associées et erreurs

L’écriture ne comporte pas de pagination, de tri ni d’extension include. Ni une publication ni un enregistrement ne sont développés dans la réponse. Le contexte d’administration n’est pas pris en charge.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Paramètre de requête obligatoire manquant | 400 ; Paramètre manquant ; source.info nomme boardId ou postId | [Paramètres de requête manquants](#missing-query-parameters) |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ de réponse non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible d’effectuer la demande de vote positif | 400 ; Erreur générique. Vérifiez votre saisie. | [Erreurs de requête génériques](#generic-request-errors) |

La publication cible est sélectionnée par la paire carte/publication, et non par le seul chemin de canal. Un ID de publication répertorié n’est pas une autorisation d’accès. N&#39;utilisez pas une seule modification globale du nombre de points similaires pour confirmer l&#39;état de l&#39;appelant ; utilisez `isLiked` avec le même élève.

## Point de terminaison 11

**DELETE /channels/{id}/upvote**

### Objectif

Supprimez la mention « J’aime » de l’élève connecté d’un post d’enregistrement. Cela ne supprime pas la publication, l’enregistrement ou le canal.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:write | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Avant d’envoyer

1. **Administrateur d’intégration :** confirmez l’élève:write et l’élève:read pour le workflow de découverte et de confirmation.
2. **Élève :** identifiez le canal et l’enregistrement sélectionnés. Obtenez l’ID de canal, le boardId et le postId correspondants à partir des lectures du canal/de l’enregistrement ; inspectez postStats si l’état d’aspect actuel est nécessaire.
3. Remplacez le canal d&#39;échantillonnage 410, la carte 720 et la 93001. Utilisez le même élève pour la suppression et la lecture.

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels. Il n&#39;est pas utilisé pour sélectionner la publication : `boardId` et `postId` le font, et l&#39;API ne vérifie pas qu&#39;ils appartiennent à ce canal |
| boardId | Requête | Oui | Aucune | Attributs d’enregistrement correspondants.boardId |
| postId | Requête | Oui | Aucune | Attributs d’enregistrement correspondants.postId |

**Aucun corps.** Les deux paramètres de requête sont requis.

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

Réponse illustrative **200** et non 204 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### Confirmer le résultat

1. Lire postStats pour le même forum/la même paire de publications et l&#39;élève ; confirmer `meta.isLiked=false`.
2. Si vous utilisez la liste des publications liées, GET /channels/liked et confirmez que la publication cible n&#39;est plus dans `meta.likedPostIds`.
3. Vérifiez la commande **J&#39;aime** de la vidéo dans l&#39;interface de l&#39;élève. Ne déduisez pas le succès uniquement des modifications apportées au nombre de mentions J’aime globales.
4. Après une erreur ou un dépassement de délai, vérifiez l’état avant de réessayer.

### Pagination, tri, informations associées et erreurs

Il n’y a pas de pagination, de tri ni d’extension include. La réponse ne fournit aucune ressource supprimée ou mise à jour comme état. Accès administrateur non pris en charge.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Paramètre de requête obligatoire manquant | 400 ; Paramètre manquant ; source.info nomme boardId ou postId | [Paramètres de requête manquants](#missing-query-parameters) |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ de réponse non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Impossible de supprimer le vote positif | 400 ; Erreur générique. Vérifiez votre saisie. | [Erreurs de requête génériques](#generic-request-errors) |

Un ID de chemin de canal ne remplace pas la paire carte/post correspondante. Conservez ces identifiants de l’enregistrement sélectionné et n’envoyez pas un corps JSON pour choisir un autre élève cible.

## Point de terminaison 12

**POST /channels/{id}/view**

### Objectif

Envoyez un affichage post-enregistrement à l’élève connecté. L&#39;événement utilise l&#39;heure actuelle de l&#39;élève et du serveur ; il n&#39;accepte pas d&#39;horodatage ou de niveau d&#39;évaluation sélectionné par le client.

| Rôle | Disponibilité | Portée OAuth | Taux pris en charge | Inclure l’assistance |
| --- | --- | --- | --- | --- |
| Gestion | Pris en charge | élève:write | 15 demandes/minute | Non prise en charge |
| Administrateur | Non pris en charge | Non applicable | Non applicable | Opération non disponible |

### Avant d’envoyer

1. **Administrateur d&#39;intégration :** confirmez l&#39;élève:write et l&#39;élève:read pour la découverte et la lecture de l&#39;identifiant.
2. **Administrateur :** confirmez la visibilité, la source et la vidéo prévue du canal via l&#39;interface Canaux et **Testez maintenant**.
3. **Élève :** obtenez l&#39;ID de canal à partir de GET /channels et le boardId et le postId de l&#39;enregistrement sélectionné à partir de GET /channels/{id}/recordings. Remplacez les échantillons 410, 720 et 93001.
4. Soumettez une vue pour une interaction réelle de vue vidéo dans votre workflow d’élève approuvé, plutôt que pour chaque demande de liste de canaux. Si vous avez besoin d’une comparaison avant/après, lisez d’abord l’entrée consultée/post existante de l’élève.

### Paramètres et demande

| Paramètre | Lieu | Obligatoire | Par défaut | Valeurs et traitement |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | Aucune | ID de canal de GET /channels. Il n&#39;est pas utilisé pour sélectionner la publication : `boardId` et `postId` le font, et l&#39;API ne vérifie pas qu&#39;ils appartiennent à ce canal |
| boardId | Requête | Non ; nécessaire pour demander le suivi | Chaîne vide | Attributs d’enregistrement correspondants.boardId |
| postId | Requête | Non ; nécessaire pour demander le suivi | Chaîne vide | Attributs d’enregistrement correspondants.postId |

**Aucun corps. Envoyer à la fois boardId et postId.** Une demande sans aucune de ces valeurs peut renvoyer 200 sans enregistrer de vue.

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

Réponse illustrative 200 :

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### Confirmer le résultat

1. Lisez le GET /channels/view avec le même élève et parcourez ses résultats si nécessaire.
2. Recherchez `meta.viewedPosts[].postId` pour la publication cible et inspectez `viewedAtMs`. Si vous avez enregistré une entrée précédente, comparez l’horodatage renvoyé.
3. Si l’entrée est absente ou inchangée, vérifiez à la fois les identifiants de la requête et la vidéo prévue dans l’interface de l’élève. Ne traitez pas la réponse 200 de POST comme une confirmation qu&#39;une vue a été stockée.

Entrée de lecture rétrospective illustrative dans une réponse de publication consultée :

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### Pagination, tri, informations associées et erreurs

L’écriture ne comporte pas de pagination, de tri ni d’extension include. La réponse ne contient pas de ressource view-event, d&#39;horodatage ou d&#39;indicateur de persistance. Le contexte administrateur ne peut pas appeler l&#39;opération.

| Condition | HTTP/message | Récupération |
| --- | --- | --- |
| Contexte de jeton incorrect | 401 ; Accès non autorisé | [Authentification et rôle](#authentication-and-role) |
| Sélection de champ de réponse non valide | 400 ; clé/valeur de champ incorrecte | [Sélection de champ](#field-selection) |
| Réponse 200 mais aucune entrée de vue confirmée | Vérification des résultats requise, et non garantie de succès | [Afficher le résultat du suivi](#view-tracking-result) |

Les échecs de suivi peuvent être supprimés tant que la demande renvoie toujours 200. Les valeurs boardId/postId manquantes ne constituent pas un signal d’erreur fiable, car elles peuvent ignorer le suivi. N’envoyez pas les champs userId, nowMs, watch duration, completion status ou grading comme corps de requête ; cette opération ne les accepte pas.

Un `viewedAtMs` stocké est un horodatage d&#39;affichage, et non une preuve de lecture complète ou d&#39;achèvement formel.

## Résolution des erreurs

Lisez **l&#39;état HTTP**, `title` et n&#39;importe quel `source.info` ensemble. Les corps d&#39;erreur peuvent utiliser les détails de niveau supérieur `status`, `title`, `source` et d&#39;autres détails facultatifs. N&#39;exigez pas que chaque réponse contienne `code`, ou supposez que chaque erreur est inférieure à `meta.error`.

Un jeton qui est non valide, qui a expiré ou dont l&#39;étendue requise est manquante est rejeté en premier, avec HTTP 401 et le titre `Execution Error`, avant l&#39;exécution de tout corps, paramètre ou vérification de pagination. Une fois le jeton accepté, les corps mal formés, les paramètres de requête requis manquants et les erreurs de pagination sont signalés comme des erreurs de requête. Le texte du commentaire est vérifié avant l’envoi du commentaire, tandis que la sélection du champ de réponse peut échouer après une écriture. Vérifiez le résultat d&#39;une écriture avant de réessayer lorsque l&#39;achèvement est incertain.

### Authentification et rôle

**HTTP 401 ; title : Accès non autorisé.**

1. **Développeur :** vérifiez l&#39;hôte régional et l&#39;en-tête d&#39;autorisation. Utilisez un jeton d’accès pour le compte prévu et l’élève connecté, et non un jeton de contexte d’administration.
2. **Administrateur d&#39;intégration :** ouvrez **Applications**, inspectez les portées sélectionnées de l&#39;application et confirmez l&#39;élève:read ou l&#39;élève:write pour l&#39;opération prévue. Un flux de travail d’écriture et de confirmation nécessite les deux octrois correspondants.
3. **Développeur :** obtenez ou autorisez le jeton de contexte d’élève approprié via le workflow OAuth normal, puis réessayez la demande appropriée. La modification du sélecteur de rôle dans la référence API ne modifie pas les privilèges d’un jeton.
4. **Administrateur, lorsque l&#39;accès au contenu doit également être vérifié :** inspectez **les paramètres des canaux**, le paramètre **Visible par les élèves** du canal et la vidéo cible avec l&#39;élève prévu.

Les vérifications de contenu de l’administrateur ne corrigent pas un jeton incorrect, expiré ou de contexte incorrect. Un auteur ne peut pas remplacer les autorisations OAuth ni rendre l’accès administrateur pris en charge pour ces points de terminaison.

### Texte du commentaire

**HTTP 400 ; title : Requête incorrecte. Vérifier l&#39;URL, les paramètres et les en-têtes ; source.info : le texte du commentaire est obligatoire.**

Corps de l’erreur abrégé :

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **Développeur :** utilisez Content-Type : application/json et un objet JSON avec du texte de niveau supérieur.
2. **Développeur :** fournissez une chaîne JSON non vide. Supprimez l’enveloppe data/type/attributes si elle masque la valeur du texte.
3. **Développeur :** vérifiez que le texte n&#39;est pas uniquement un espace blanc. N’utilisez pas le type Null ou un autre type JSON comme substitut du texte de commentaire.
4. **Développeur :** renvoyez la demande corrigée par rapport à la paire test-compte forum/post prévue, puis confirmez-la dans le commentaire lu ou la discussion de l&#39;élève.

Aucun paramètre de l’interface utilisateur Administrateur, Auteur ou Administrateur d’intégration ne corrige de texte de demande manquant ou vide. La section **Démarrer la discussion** de l&#39;élève peut confirmer la vidéo cible, mais elle ne corrige pas le corps de l&#39;API.

### Corps du fichier JSON

**HTTP 400 ; title : format non valide fourni pour les attributs/le corps, vérifiez votre payload d&#39;entrée.**

1. **Développeur :** confirmez que le corps est un fichier JSON valide, avec des noms de propriété et des valeurs de chaîne entre guillemets, sans virgules de fin et sans commentaires en langage de programmation.
2. **Développeur :** utilisez l&#39;objet plat prêt pour le collage sous [création de commentaires](#endpoint-5), et non un tableau JSON ou une enveloppe JSON:API.
3. **Développeur :** définissez Content-Type : application/json. Conserver les identifiants de tracé/de requête en dehors du corps du texte.
4. **Développeur :** corrigez la payload et testez-la à nouveau. Si une tentative antérieure distincte a expiré, inspectez d&#39;abord la discussion pour éviter un commentaire en double.

Aucune modification apportée à l’interface utilisateur Administrateur ou Auteur ne répare un fichier JSON non valide. Les portées d’application ne corrigent pas la syntaxe du corps ; le développeur est propriétaire de ce correctif.

### Types de médias

**HTTP 400 ; title : Types de médias non pris en charge.**

1. **Développeur :** demandez le type de réponse documenté avec Accepter : application/vnd.api+json;charset=UTF-8.
2. **Développeur :** pour le POST /channels/{id}/comments, send Content-Type : application/json.
3. **Développeur :** conservez les cinq opérations d’engagement sans corps sans corps sans corps de requête JSON inventé.
4. **Développeur :** répétez la demande correctement formatée dans un compte de test ; effectuez la vérification de lecture de l&#39;écriture le cas échéant.

Aucun paramètre de compte Administrateur, Auteur ou Administrateur d’intégration ne modifie le type de média requis. Corrigez les en-têtes de demande plutôt que de modifier les autorisations de contenu.

### Pagination et saisie numérique

**HTTP 400 ; une erreur de format numérique peut utiliser l&#39;erreur générique. Vérifiez votre saisie. Une page incorrecte[limite] peut utiliser une limite de pages dépassée.**

1. **Développeur :** utilisez la limite et le décalage standard sur les quatre opérations paginées. Supprimez la page[limite], le décalage[de page] et le curseur[de page]. Ils ne sélectionnent pas ces pages.
2. **Développeur :** envoyez des nombres entiers, en utilisant une limite de 1 à 500 et un décalage pratique non négatif. Le texte d&#39;entier non entier ou hors plage n&#39;est pas une valeur de requête valide.
3. **Développeur :** inspectez meta.limit et meta.offset le cas échéant, ou suivez la limite de demande appliquée pour les listes aimées/consultées. Un décalage négatif simple devient 0 ; il ne demande pas de page avant la première page.
4. **Développeur :** décale l&#39;avance en petites étapes de page et s&#39;arrête lorsqu&#39;une page vide est renvoyée. Évitez les décalages extrêmes susceptibles de dépasser les valeurs arithmétiques de décalage.

Il n’existe aucun contrôle d’interface utilisateur Administrateur ou Auteur pour corriger les noms des paramètres de requête ou augmenter la limite de pagination du canal. En particulier, une erreur de dépassement de la limite de pages de page[limit]=20 ne signifie pas que la limite normale correcte est limitée à 10.

### Sélection de champ

**HTTP 400 ; title : clé de champ incorrecte ou valeur de champ incorrecte.**

1. **Développeur :** utilisez le modèle de sélecteur approprié, tel que fields[channel], fields[channelRecording] ou fields[channelComment].
2. **Développeur :** sélectionnez les noms de champ exacts dans la section 6. Ne transformez pas les ID d’attribut en chemins de relation et ne vous attendez pas à ce que les champs filtrent les listes de métadonnées.
3. **Développeur :** testez le sélecteur sur un GET avant de le joindre à une écriture. Conservez boardId, postId et sourceKey lorsque l’action suivante en aura besoin.
4. **Développeur :** si une écriture a retourné une erreur de sélection de champ, vérifiez l&#39;abonnement résultant, comme, commentez ou affichez-le avant de réessayer. La modification a peut-être déjà eu lieu.

Aucun paramètre Administrateur ou Auteur ne crée de champ de réponse non documenté. Le développeur est propriétaire du sélecteur et de la navigation de réponse. Les octrois OAuth supplémentaires ne corrigent pas un champ mal orthographié.

### Service non disponible

**HTTP 503 ; title : Service indisponible.**

1. **Développeur :** confirmez l&#39;hôte régional et le point de terminaison prévu. Pause avant de répéter une lecture ; n’interprétez pas la règle 503 comme une preuve qu’un objet n’existe pas.
2. **Développeur :** réobtenez l&#39;ID de canal via GET /canaux et ses identifiants d&#39;enregistrement via GET /canaux/{id}/enregistrements lorsque ces lectures sont disponibles.
3. **Administrateur :** inspectez **les paramètres des canaux**, la visibilité du canal cible, l&#39;URL source et les paramètres de synchronisation. Utilisez **Tester maintenant** et vérifiez que la vidéo source prévue est toujours disponible.
4. **Élève et administrateur :** vérifiez la même vidéo dans l&#39;interface des canaux de l&#39;élève. Restaurez la configuration source prévue si nécessaire ; n’élargissez pas l’accès simplement pour supprimer une erreur.
5. **Développeur :** si l&#39;échec persiste, contactez le support avec les détails de la demande biffés, l&#39;état/le titre de la réponse et un identifiant de demande disponible. En cas d’échec d’écriture, vérifiez le résultat avant de lancer une nouvelle tentative.

Un administrateur d’intégration peut confirmer la configuration de l’application/du jeton si nécessaire, mais les vérifications source/vidéo ne corrigent pas un jeton non valide. Les auteurs ne gèrent pas les sources de canal et ne remplacent pas les autorisations d’application.

### Erreurs de requête génériques

**Une demande peut renvoyer HTTP 400 avec une erreur générique. Vérifiez votre saisie. ou Une erreur interne s’est produite. Les demandes d’abonnement peuvent également renvoyer HTTP 500 avec une erreur interne. Utiliser le statut HTTP retourné réel.**

1. **Développeur :** vérifiez la méthode, le chemin d&#39;accès régional, les noms de paramètres pris en charge et le format de la demande. Utilisez un corps de texte plat uniquement pour les commentaires et aucun corps pour les autres écritures de l’engagement.
2. **Développeur :** obtenez de nouveaux canaux et des identifiants d&#39;enregistrement. Vérifiez que boardId et postId appartiennent à l’enregistrement sélectionné pour ce workflow ; ne remplacez pas un ID de ressource d’enregistrement généré.
3. **Élève :** ouvrez le canal/la vidéo prévu(e) et inspectez l&#39;abonnement concerné, le contrôle J&#39;aime ou le résultat de la discussion Démarrer avant de réessayer d&#39;écrire.
4. **Administrateur, lorsque le contenu cible n&#39;est pas disponible :** inspectez **les canaux**, la visibilité, les paramètres source et **testez maintenant**. Le rôle d’un auteur ne corrige pas la disponibilité du canal et n’autorise pas l’opération d’API.
5. **Administrateur d&#39;intégration, lorsque le contexte de jeton ou les autorisations doivent être vérifiés :** inspectez **les applications** et l&#39;autorisation effective de l&#39;élève. Ne tenez pas pour acquis qu’une erreur générique signifie que des autorisations supplémentaires sont nécessaires.
6. **Développeur :** si la demande prise en charge et la cible sont correctes, mais que l&#39;erreur persiste, partagez les détails biffés avec l&#39;assistance. Évitez les écritures répétées lorsque le résultat est incertain.

Un titre générique n’identifie pas une cause spécifique. Une erreur de champ de réponse après une écriture est une autre raison de vérifier le résultat en premier.

### Paramètres de requête manquants

**HTTP 400 ; title : Paramètre manquant ; source.info identifie boardId ou postId.**

Exemple abrégé de boardId manquant :

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **Développeur :** lisez le nom du paramètre signalé, puis envoyez à la fois boardId et postId pour POST/DELETE /channels/{id}/upvote.
2. **Développeur :** récupérez boardId à partir du canal sélectionné ou des attributs d&#39;enregistrement et postId à partir de GET /canaux/{id}/enregistrements. Si postId est vide, utilisez le boardId/sourceKey correspondant avec postStats et utilisez meta.postId uniquement lorsqu’il est renvoyé.
3. **Développeur :** placez les identifiants dans la requête, et non un corps JSON, et conservez l&#39;ID de chemin de canal de GET /channels.
4. **Développeur :** testez la demande corrigée et confirmez que est lié via postStats avec le même élève.

Aucun paramètre d&#39;interface utilisateur Administrateur, Auteur ou Administrateur d&#39;intégration ne fournit un paramètre de requête manquant. Si la vidéo elle-même n&#39;est pas disponible, l&#39;administrateur peut vérifier sa source de canal avec **Tester maintenant**, mais cela ne permet pas de corriger la demande.

### Lectures vides ou incomplètes

**Une réponse 200 peut toujours nécessiter une vérification du contenu ou de la navigation dans les réponses.**

1. **Développeur :** lisez l&#39;enveloppe appropriée : data[] pour les ressources, included[] pour les ressources d&#39;enregistrement automatique et meta pour les ID et les statistiques liés/consultés. N&#39;interprétez pas les données :null comme une erreur d&#39;objet manquant.
2. **Développeur :** utilisez un appel propre ou des valeurs de pagination simples prises en charge. Confirmez l’ID de canal sélectionné et son identifiant de tableau d’enregistrement/publication correspondant.
3. **Administrateur :** vérifiez la fonctionnalité Canal, **Visible par les élèves**, le contenu source et **Testez maintenant**. Un canal actif peut exister dans l’API sans jeu d’enregistrements renseigné.
4. **Élève :** inspecter la même vidéo et sa discussion. Un résultat fixe de 20 premiers commentaires n&#39;est pas une exportation de discussion complète.
5. **Développeur :** distinguez les informations non renvoyées de l&#39;absence d&#39;activité. Les statistiques sans meta.postId peuvent être non résolues, les totaux d&#39;enregistrement peuvent décrire uniquement une page active et les informations d&#39;activité automatique peuvent être incomplètes.

N&#39;offrez pas d&#39;écritures de fiançailles avec des identifiants fabriqués ou ne traitez pas les liens absents comme une preuve que les objets liés n&#39;existent pas.

### Afficher le résultat du suivi

**Le POST /channels/{id}/view peut renvoyer 200 sans vue stockée.**

1. **Développeur :** envoyez à la fois un boardId et un postId non vides à partir de l&#39;enregistrement sélectionné. Un ID de canal seul, une valeur de requête manquante ou un corps inventé ne demande pas le suivi prévu.
2. **Développeur :** lu le GET /channels/consulté avec le même élève. Parcourez les résultats et localisez le postId cible et son viewAtMs.
3. **Élève et administrateur :** confirmez que la vidéo prévue peut être ouverte dans les canaux. L&#39;administrateur vérifie la visibilité/configuration source et **teste maintenant** si le contenu n&#39;est pas disponible.
4. **Développeur :** si l&#39;entrée reste absente ou inchangée, examinez avec les détails de la demande biffés avant de réessayer. La réponse du POST ne comporte aucun indicateur de persistance et les échecs de suivi peuvent être supprimés.
5. **Développeur :** ne fournissez pas un nowMs, un userId, un résultat d&#39;achèvement ou un grade sélectionné par le client en tant que corps. Afficher le suivi utilise l’heure actuelle de l’élève et du serveur.

Un horodatage de vue confirmé n’est pas une preuve de lecture complète ou de résultat d’achèvement formel.

## Notes d’utilisation importantes

- **Élève uniquement :** les 12 opérations nécessitent un contexte d’élève. Les administrateurs gèrent les canaux via l’interface, pas ces points de terminaison.
- **Une seule écriture JSON corps :** la création de commentaire utilise un objet de texte plat et renvoie 201. Les cinq autres écritures de fiançailles n&#39;ont pas de corps et en rapportent 200, y compris les deux opérations DELETE.
- **Famille d&#39;ID correcte :** les ID de canal, de ressource d&#39;enregistrement, de source, de publication, de forum, de commentaire et d&#39;utilisateur ne sont pas interchangeables. Utilisez le mappage de découverte de la section 5.
- **Aucun enregistrement inclus demandé :** les enregistrements inclus automatiques n&#39;établissent pas de chemin d&#39;inclusion. Il n&#39;existe aucune extension de relation imbriquée ou polymorphe pour ces modèles.
- **Pagination simple :** utilisez la limite/le décalage. Aucun lien.next ou curseur n&#39;est généré, et aucune position de page n&#39;est un point de contrôle de synchronisation durable.
- **Jeu d’enregistrements automatiques incomplet :** utilisez des pages d’enregistrement dédiées lorsque davantage de vidéos sont nécessaires. Les compteurs et les indicateurs d&#39;activité ne sont pas une exportation complète ou un flux d&#39;état non lu.
- **Page de commentaire corrigée :** seuls les 20 premiers commentaires sont récupérés par ce point de terminaison. Consultez la discussion de l&#39;élève pour rechercher un commentaire publié en dehors de cette première page.
- **J&#39;aime et je consulte l&#39;appelant :** ces opérations n&#39;acceptent pas d&#39;ID utilisateur cible. La liste des publications liées est plus large que les enregistrements de canal et ne constitue pas un test d’accès.
- **Aucun état actuel dans les accusés de réception en écriture :** relectuez la ressource ou les métadonnées pertinentes. Les réponses à l’abonnement identifient meta.channel_id ; les réponses aux votes positifs/commentaires/vues nécessitent une confirmation distincte.
- **Tentatives avec résultat en premier :** les erreurs de sélection de réponse peuvent suivre une écriture appliquée et les échecs d&#39;affichage peuvent être masqués par une réponse 200. Vérifier l’état avant une autre tentative.
- **Gestion du temps 64 bits :** traitez les millisecondes d&#39;époque comme des millisecondes, et non comme des secondes ou des entiers 32 bits. Gérer les attributs d’horodatage omis sans les remplacer par zéro.

## Création de workflows communs

### Création des vues Tout, Abonné et Aimé

1. Lisez GET /channels avec pagination simple et conservez les données [].id, name, boardId et isSubscribed de chaque canal.
2. Associez les objets channelRecording fournis automatiquement via attributes.channelId, en préservant l’identité du type/de l’ID de chaque ressource. Récupérez des pages d’enregistrement dédiées lorsque des vidéos supplémentaires sont nécessaires.
3. Générez **Subscribed** à partir des canaux avec isSubscribed=true ; il n&#39;y a pas de filtre réservé aux abonnés pris en charge sur la demande de liste.
4. Lisez GET /channels/liked, mettez en page sa liste de métadonnées et comparez likedPostId aux valeurs d’attributs d’enregistrement disponibles.postId.
5. Générez **J&#39;ai aimé** uniquement à partir des enregistrements de canal disponibles correspondants. La liste d’ID liés seule ne fournit pas de métadonnées vidéo et ne prouve pas l’accès actuel.
6. Si un engagement préalable est nécessaire, lisez GET /channels/viewed et associez viewPosts[].postId aux attributs d’enregistrement.

Aucun chemin d&#39;accès d&#39;inclusion ou paramètre cible utilisateur n&#39;est requis pour ces vues spécifiques à l&#39;appelant.

### Création d’un détail vidéo et d’une vue de discussion

1. Sélectionnez un ID de canal dans GET /canaux et une vidéo dans GET /canaux/{id}/enregistrements.
2. Conservez les paramètres boardId, postId, sourceKey, l’URL de lecture et l’état de suppression de l’enregistrement. Si postId est vide, résolvez-le via postStats à l’aide du même boardId/sourceKey ; n’activez pas une écriture avec un ID de post invité.
3. Lire postStats pour la paire tableau/post et afficher les comptes fournis et l&#39;état isLiked de meta.
4. Lire les commentaires de cette paire. Affichez le texte fourni, le nom d’utilisateur, le paraphe et la date de création ; tenez compte des options de substitution des noms génériques et de la limite de 20 premiers.
5. Utilisez l’URL de lecture renvoyée uniquement pour un enregistrement disponible et non supprimé dont l’URL n’est pas vide, en respectant les contrôles d’accès de la source.
6. Pour l’engagement d’affichage réel, soumettez la demande d’affichage sans corps et confirmez séparément les éléments viewéAtMs de la publication.
7. Envoyez un commentaire JSON plat lorsque l’élève choisit de publier, puis confirmez-le dans le commentaire lu ou Démarrer la discussion.

Exemple de lecture avec des identifiants fictifs :

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### Confirmer chaque modification d’engagement

| Modifier | Requête de lecture | Éléments à confirmer | Vérification de l’interface utilisateur de l’élève |
| --- | --- | --- | --- |
| S&#39;abonner | GET /channels ; localisez l’id cible | attributes.isSubscribed=true | Canaux Abonnés |
| Se désabonner | GET /channels ; localisez l’id cible | attributes.isSubscribed=false | Canal supprimé de l’Abonné |
| Aimer | GET /channels/{id}/postStats avec boardId/postId correspondant | meta.isLiked=true ; vérification likedPostIds facultative | Contrôle Vidéo - J’aime ou onglet Aimé |
| Supprimer comme | GET /channels/{id}/postStats avec boardId/postId correspondant | meta.isLiked=false ; vérification likedPostIds facultative | Contrôle Video Like |
| Ajouter un commentaire | GET /channels/{id}/comments avec boardId/postId correspondant | Nouveau texte de commentaire et commentaire ; 20 premières entrées uniquement | Discussion de démarrage de la vidéo |
| Mode Piste | GET /canaux/consulté | Correspondance entre postId et viewAtMs | Confirmez que la vidéo prévue peut être ouverte ; la persistance de l’API nécessite toujours la lecture |

Toutes les demandes de confirmation ont besoin de l&#39;élève :read et du même élève utilisé pour l&#39;écriture. Page de la liste lorsque la cible ne se trouve pas sur la première page. L’accès à l’interface utilisateur Administrateur ou Auteur ne remplace pas ce contexte d’élève.

### Actualiser les métadonnées d’enregistrement

1. Lisez la liste des canaux active et obtenez ses ID de canal.
2. Pour chaque canal sélectionné, récupérez les pages d’enregistrement dédiées successives en utilisant la limite/le décalage brut.
3. Conserver les ID de ressource d’enregistrement tels que renvoyés et faire correspondre les ressources par type/id dans les résultats. Ne générez pas d’ID en fractionnant d’autres identifiants.
4. Prendre en compte les pages modifiées, les champs omis, les enregistrements supprimés et les ressources d’activité automatique qui se chevauchent. Ne traitez pas recordCount, isNew, activityType ou un offset comme un point de contrôle de flux de modification.
5. Actualisez les métadonnées d’abonnement, d’exemple et d’affichage spécifiques à l’élève séparément des informations d’affichage vidéo partagées. Ne faites pas fuiter l’état d’engagement d’un autre élève via la mise en cache.

## Résoudre les problèmes et préparer le lancement

### Liste de contrôle de configuration et de demande

| Propriétaire | Vérifier | Prêt lorsque |
| --- | --- | --- |
| Administrateur d’intégration | Enregistrement des demandes et subventions | Les autorisations de lecture/écriture des élèves obligatoires sont sélectionnées ; les jetons d’administration ne sont pas utilisés pour les opérations de canal |
| Développeur | Demandes régionales | Les autorisations et les demandes utilisent l’hôte attribué au compte |
| L’administrateur | Configuration des canaux | Fonctionnalité activée, ensemble de visibilité prévu, réussite aux tests de la source maintenant et des vidéos sont disponibles |
| Élève et administrateur | Expérience des élèves | L’élève de test prévu peut trouver le canal et ouvrir la vidéo |
| Développeur | découverte d’Identifiant | Les ID de canal, de tableau, de publication, d’enregistrement et d’utilisateur proviennent des emplacements de réponse documentés |
| Développeur | Navigation dans les ressources | les données, les attributs, les inclusions et les métadonnées sont traités séparément ; la correspondance de type/id est utilisée |
| Développeur | Pagination | Limite/décalage standard sont utilisés ; les limites renvoyées sont respectées ; aucun lien ou curseur suivant n’est utilisé |
| Développeur | Demande de commentaire | Traitement des fichiers JSON de texte non vide plat, application/json et 201 |
| Développeur | No-body écrit | Les abonnements, les votes positifs et le suivi des affichages utilisent les chemins/requêtes documentés sans corps JSON |
| Développeur | Écrire une confirmation | Les résultats des abonnements/mentions J’aime/Commentaires/affichages sont vérifiés avec le même élève avant de réessayer. |
| Développeur | Gestion des erreurs | Le statut HTTP, le titre et les informations facultatives sont lus sans qu’une enveloppe d’erreur fixe soit nécessaire |
| Développeur | Traitement numérique | Les millisecondes d’époque et les ID de canal/carte numériques ne sont pas forcés dans les champs d’horodatage 32 bits |
| Développeur | Confidentialité | Les jetons, les détails d’authentification source, les informations personnelles et les URL restreintes sont biffés des journaux partagés |

### Résolution des symptômes courants

| Symptôme | Vérification de la première demande | Propriétaire/vérification de l’interface utilisateur applicable |
| --- | --- | --- |
| Canal manquant dans la navigation de l’élève | Lire les canaux disponibles ; confirmer le contexte de l’élève régional | Administrateur : fonctionnalité Canal, visible par les élèves et au moins une vidéo disponible |
| Canal renvoyé, mais aucune vidéo affichée | Inspect inclus séparément et demandez la page des enregistrements dédiés | Administrateur : URL source, Tester maintenant, paramètres de synchronisation |
| L’ID associé ne correspond pas à une vidéo | Comparer postId, sans enregistrer data.id ; utiliser les métadonnées d’enregistrement disponibles | Élève : onglet Aimé ; Administrateur : disponibilité vidéo prévue |
| Le commentaire ne figure pas dans le résultat de l’API | Confirmer la paire tableau/publication et mémoriser la limite de 20 premiers | Élève : démarrer la discussion ; ne pas publier à nouveau un doublon |
| Les statistiques sont égales à zéro sans ID de publication | Récupérez les identifiants d’enregistrement et utilisez la résolution de la clé source si nécessaire | Élève : vidéo prévue ; Administrateur : disponibilité source/vidéo |
| La réponse de l’abonnement n’affiche pas l’état | Lire isSubscribed à partir de la liste des canaux | Élève : onglet Abonné |
| Afficher le POST renvoie 200 mais aucune vue n&#39;est confirmée | Envoyer les deux boardId/postId ; lire les viewsPosts pour le même élève | Élève/Administrateur : accès vidéo ; recherche de la persistance séparément |
| JSON, en-têtes ou noms de requête non valides | Corriger le format de la demande | Aucun correctif d’interface utilisateur Administrateur ou Auteur ; le développeur est propriétaire de la demande |

## FAQ

**Un administrateur peut-il appeler des API de canal auprès de l&#39;administrateur:read ou de l&#39;administrateur:write ?**
Non. Les 12 opérations sont réservées aux élèves. Les administrateurs utilisent l’interface Canaux pour gérer les définitions et la configuration des canaux. Le rôle d’administrateur d’un utilisateur dans l’interface utilisateur ne modifie pas un jeton de contexte d’élève et un jeton d’administration n’est pas un sur-ensemble de jetons d’élève.

**Un auteur peut-il créer ou configurer un canal via ces points de terminaison ?**
Non. La création, les sources, la visibilité et la synchronisation des canaux sont des tâches de l’interface administrateur. Ces API ne fournissent pas ces écritures et les autorisations Auteur ne les autorisent pas.

**Où puis-je obtenir les ID de canal, de forum et de publication ?**
Utilisez GET /channels data[].id pour le canal et les attributs de canal/d&#39;enregistrement sélectionnés.boardId pour le forum. Utilisez GET /channels/{id}/recordings attributes.postId pour la publication. Si postId est vide mais qu’une sourceKey est fournie, utilisez postStats avec cet boardId/sourceKey et lisez meta.postId lorsqu’il est renvoyé. La carte complète se trouve à la section 5.

**Ai-je besoin d’inclure des enregistrements pour récupérer des vidéos ?**
Non. GET /channels fournit automatiquement les ressources d’enregistrement incluses lorsqu’elles sont disponibles. L’extension d’inclusion demandée n’est pas prise en charge. Utilisez le point de terminaison d’enregistrements dédiés pour les pages successives ; il n’existe pas de chemin d’accès de forum, de publication, d’utilisateur, imbriqué ou d’inclusion polymorphe pour ces opérations.

**Pourquoi une réponse réussie contient-elle des données:null ?**
Certaines opérations renvoient des informations sous forme de métadonnées plutôt que sous forme de ressources : identifiants liés, entrées consultées, statistiques et accusés de réception d’abonnement. Les écritures Comment, Upvote et View peuvent retourner des données:null avec links.self et aucune ressource créée. Lisez le bon emplacement de réponse et utilisez le GET de confirmation approprié.

**Puis-je utiliser un corps de données/type/attributs JSON:API pour un commentaire ?**
Non. Envoyez un objet JSON plat avec du texte de niveau supérieur, en utilisant Content-Type : application/json. La création de commentaires réussie renvoie 201. Les cinq autres écrits de fiançailles n&#39;ont pas de corps.

**Puis-je demander une page de commentaire 2 ou modifier la limite de commentaires ?**
Pas avec cette opération de canal. Il récupère un nombre fixe de 20 premiers commentaires au décalage 0 et n’expose aucun paramètre de pagination ou de tri. Utilisez la section Démarrer la discussion de la vidéo de l&#39;élève pour confirmer un commentaire en dehors de ce premier résultat ; ne déduisez pas qu&#39;il n&#39;a pas été publié.

**Pourquoi la page[limit]=20 échoue-t-elle lorsque la limite de canaux prend en charge 500 ?**
Ces points de terminaison utilisent une limite simple et non une limite de page[1&rbrace;. ]Le nom de la page [...] ne contrôle pas la page et peut déclencher une erreur de dépassement de la limite de pages distincte. Supprimez-le et envoyez limit=20 ou une autre valeur normale prise en charge.

**Puis-je demander uniquement des canaux abonnés ou uniquement des enregistrements aimés avec un filtre ?**
Il n’existe aucun filtre pris en charge pour ces vues. Build Subscribed from channel isSubscribed values and Liked en comparant meta.likedPostId aux attributs d’enregistrement disponibles. La liste d’ID liés est plus large que les enregistrements de canal et ne constitue pas une vérification d’autorisation.

**Est-ce que enabled=false signifie que le canal est invisible ?**
Pas par lui-même. Les canaux actifs peuvent être renvoyés avec enabled=false. La synchronisation automatique et la visibilité des élèves sont des paramètres distincts. L&#39;administrateur vérifie qu&#39;ils sont visibles et détermine la configuration source prévue.

**Un nombre nul prouve-t-il qu&#39;une publication n&#39;a aucune activité ?**
Non. postStats peut renvoyer zéro défaut sans meta.postId lorsqu’aucun post n’a été résolu. Réobtenez les identifiants et confirmez la vidéo prévue plutôt que de traiter ce résultat comme une preuve d’absence d’activité.

**Une réponse de 200 vues confirme-t-elle la lecture complète ou l’achèvement ?**
Non. Le suivi peut être ignoré ou échouer sans modifier la réponse 200. Confirmez l’horodatage cible de la publication visualisée via GET /channels/viewed. Un horodatage d’affichage n’établit pas la durée de l’observation, une note ou une fin formelle.

**Puis-je utiliser newCount, isNew ou un décalage de page comme point de contrôle de synchronisation ?**
Non. Les informations d’enregistrement/d’activité automatique peuvent être incomplètes, les ressources qui se chevauchent conservent leur première occurrence et les pages peuvent changer. Utilisez les lectures actuelles et les actualisations délibérées plutôt que de traiter ces valeurs ou les curseurs d’autres familles d’API comme des points de contrôle durables.

**Pourquoi summaryLabel est-il absent ?**
Ces réponses ne fournissent pas de valeur summaryLabel. Générez l’affichage à partir du nom fourni, des métadonnées d’enregistrement et des nombres sans avoir besoin de ce champ. Gérer les autres attributs omis séparément des valeurs de chaîne zéro, false ou vide explicites.

## Ressources supplémentaires

- [Manuel du développeur Adobe Learning Manager](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)
- [Création de canaux en tant qu’administrateur](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/create-channels)
- [Découvrir et utiliser les canaux en tant qu’élève](https://experienceleague.adobe.com/en/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [Référence de l’API Swagger pour les États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [Référence de l’API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [Référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [Référence de l’API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

Utilisez la référence API pour la région de votre compte, sélectionnez le rôle approprié et conservez les autorisations et les demandes sur l’hôte régional attribué.
