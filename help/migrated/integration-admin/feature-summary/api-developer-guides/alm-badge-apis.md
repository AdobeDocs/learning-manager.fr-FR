---
title: API de badge Adobe Learning Manager - Guide du développeur
description: Affichez les réussites des élèves et associez les badges gagnés à vos expériences d’apprentissage.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: badge
endpoint_count: 5
http_methods:
  - GET
source-git-commit: fd7dd17f95d1d3f3483c6d25455e1a6f60909474
workflow-type: tm+mt
source-wordcount: '11148'
ht-degree: 1%
---

# API de badge Adobe Learning Manager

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

Intégrez les réussites des élèves dans les expériences que vous créez. Les API Badge de Adobe Learning Manager vous aident à afficher les collections de badges, à afficher les informations d’identification acquises et à connecter les informations de réussite à votre portail d’apprentissage, votre plateforme de talents ou vos outils de création de rapports.

Utilisez ce guide pour comprendre la configuration des badges, choisir l’API de l’élève ou de l’administrateur appropriée, lire les informations associées avec `include` et résoudre les problèmes courants. Les cinq points de terminaison de ce guide récupèrent les informations de badge. La création et la configuration des badges sont gérées dans Adobe Learning Manager.

**Avant de commencer :** enregistrez votre application, obtenez un jeton d’accès avec les autorisations requises et utilisez l’hôte API pour la région de votre compte.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Qu’est-ce que la fonctionnalité de badges et qui la configure ?](#what-is-the-badges-feature-and-who-sets-it-up)
2. [Où les élèves voient les badges sur l’interface utilisateur](#where-do-the-learners-see-badges-on-the-ui)
3. [Famille d’API de badge : présentation](#the-badge-api-family-overview)
4. [Conventions courantes utilisées par chaque point de terminaison](#common-conventions-used-by-every-endpoint)
5. [Référence : tables de champs d’objet](#reference-object-field-tables)
6. [Point de terminaison 1 : GET/badges](#endpoint-1-get-badges)
7. [Point de terminaison 2 : GET /badges/{id}](#get-badges)
8. [Point de terminaison 3 : GET /users/{userId}/userBadges](#get-user-badges)
9. [Point de terminaison 4 : GET /users/{userId}/userBadges/{id}](#get-users-userbadges)
10. [Point de terminaison 5 : GET /users/{userId}/learningObjects/{loId}/userBadges](#get-users-learning-objects)
11. [Pourquoi il n’y a pas de POST/PATCH pour les badges](#why-there-is-no-postpatch-for-badges)
12. [Portée de l’administrateur et portée de l’élève : ce qui est réellement différent](#admin-scope-vs-learner-scope-whats-actually-different)
13. [Notes d’utilisation importantes](#important-usage-notes)
14. [Comparaison des résultats de l’interface utilisateur et de l’API](#compare-the-ui-and-api-results)
15. [Création d’expériences de badge](#build-badge-experiences)
16. [Connecter les badges aux données d’apprentissage](#connect-badges-with-learning-data)
17. [Résolution des problèmes courants](#resolve-common-issues)
18. [FAQ](#faq)

Pour connaître les clés JSON exactes et les étapes d&#39;extension de nettoyage des appels, consultez [Utiliser l&#39;option inclure pour récupérer les informations associées](#use-include-to-retrieve-related-information).

## Référence rapide

| # | Méthode | Chemin | Ressource | Objectif | Jeton de l’élève | Jeton d’administration | `include` | `ids` | Pagination |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges` | `badge` | Répertorier le catalogue de badges | ✅ | ✅ | ❌ | ✅ (max 10) | décalage |
| 2 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges/{id}` | `badge` | Obtenir une définition de badge | ✅ | ✅ | ❌ | — | — |
| 3 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` | `userBadge` | Répertorier les enregistrements de badge d&#39;un utilisateur (acquis lorsque `dateAchieved` est présent) | ✅ soi-même uniquement | ✅ tout utilisateur | ✅ | ✅ (max 10) | Élève : décalage ; Administrateur : curseur |
| 4 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` | `userBadge` | Obtenir un enregistrement de badge (obtenu lorsque `dateAchieved` est présent) | ✅ soi-même uniquement | ✅ tout utilisateur | ✅ | — | — |
| 5 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Enregistrement(s) de badge pour un utilisateur et un objet d’apprentissage (acquis lorsque `dateAchieved` est présent) | ❌ | ✅ tout utilisateur | ✅ | ❌ | Administrateur : curseur |

**Limites clés :** format de page par défaut **10** (certaines listes acceptent jusqu’à 100 lorsque `include` n’est pas utilisé ; toute demande avec `include` est limitée à 10) · `ids` max **10** · chaque `include` chemin d’accès max **7** segments séparés par des points · la validation et certaines erreurs d’enregistrement manquant retournent **HTTP 400** ; les échecs de rôle d’API retournent **HTTP 401** et d’autres états peuvent se produire ; inspecter l’autres états et le statut champs d’erreur disponibles ensemble.

## Qu’est-ce que la fonctionnalité de badges et qui la configure ?

Un **badge** dans Adobe Learning Manager (ALM) est une petite identification numérique partageable (une icône plus un nom) attribuée à un élève en reconnaissance d&#39;une réussite. Les badges font partie des **réussites** d&#39;ALM, à côté des certificats.

Les définitions de badge sont configurées par un **administrateur**, jamais par les élèves ni par le biais de cette API publique.

### Workflow d’administration

1. **Créez le badge.**
Dans l&#39;interface utilisateur d&#39;administration, ouvrez **Badges** à partir du volet de gauche et créez un badge en lui donnant un nom et en téléchargeant une image. À ce stade, le badge existe en tant qu’objet autonome dans le catalogue de badges du compte. Il n’est pas encore associé à quoi que ce soit. Consultez l’aide de Adobe Learning Manager pour connaître les formats et tailles d’image pris en charge.

2. **Associez le badge à un élément qu’un élève peut atteindre.** Un badge n’a de sens qu’une fois lié à l’un des éléments suivants :

   | Joindre la cible | L’emplacement où il est configuré |
   | --- | --- |
   | **Cours** | Paramètre **Badge** sur l&#39;instance de cours (par exemple, l&#39;instance par défaut) |
   | **Programme d’apprentissage** | Paramètre de badge lorsque vous modifiez l&#39;instance du programme d&#39;apprentissage |
   | **Certification** | Les paramètres de réussite de la certification, ainsi que les paramètres de certificat |
   | **Niveau de compétence** | Par niveau au sein d’une compétence (voir ci-dessous) |

   **Niveaux de compétence :** la fonctionnalité Compétences d&#39;ALM permet à un administrateur de définir plusieurs niveaux de compétence au sein d&#39;une compétence (par exemple, les niveaux 1, 2 et 3, ou vos propres noms de niveau). Un badge différent peut être attaché à chaque niveau, de sorte que les élèves progressent visiblement sur une « échelle de badge » à mesure qu&#39;ils progressent dans une compétence.

3. **Retirez (ou rétablissez) un badge.**
L&#39;état du cycle de vie d&#39;un badge est **Actif**, **Retiré** ou **Supprimé**. Retrait d’un badge :
   - **not** le supprime-t-il ;
   - est destiné à l’empêcher d’être rattaché à de nouveaux cours, programmes, certifications ou niveaux de compétence ;
   - le renvoie toujours aux élèves par le biais de l’API (les appels API des élèves renvoient les badges Actif et Retiré).

   Confirmez sur votre propre compte l’impact du retrait sur les badges que les élèves détiennent déjà avant d’y avoir recours dans un workflow.

### Comment les badges sont attribués

Les badges sont attribués **automatiquement**. Lorsqu&#39;un élève atteint l&#39;accomplissement sous-jacent (termine le cours, le programme ou la certification, ou atteint le niveau de compétence), ALM crée un enregistrement de **badge d&#39;utilisateur** pour cet élève. Les notifications des élèves dépendent des paramètres de notification de votre compte. Ce guide ne décrit pas une action d’API pour l’émission manuelle d’un badge.

### Badges externes

Le modèle de badge comporte deux champs, `externalBadgeId` et `externalBadgeProvider`, qui lient un badge ALM à un modèle de badge dans un service d&#39;émission de badge externe. Ils sont définis lorsque le badge est connecté à ce service. Dans la mise en œuvre actuelle, ce lien est établi par le biais du connecteur Credly. Le partage par les élèves des badges gagnés sur un sac à dos Badgr est une fonctionnalité distincte et ne définit pas ces champs.

- **Partage Badgr (fonctionnalité distincte ; non indiquée dans ces champs).** Badgr est une plateforme tierce de badges ouverts, qui fait partie d’Instructure. Un administrateur active l&#39;intégration sous **Paramètres > Général > Intégration Badgr**. Les élèves utilisent ensuite **Configurer Badgr** pour lier leur profil ALM à un compte Badgr personnel. L’intégration Badgr n’est pas disponible dans les comptes FedRAMP.
- Les badges ALM gagnés peuvent être partagés avec ce badge externe « backpack » afin qu’ils puissent être affichés et vérifiés en dehors d’ALM.
- Il s’agit d’un calque facultatif au-dessus de la fonction principale. Cela ne modifie **pas** la façon dont un badge est gagné dans ALM, mais uniquement là où il peut être affiché ailleurs.
- Ce guide ne couvre pas une API pour la connexion Badgr elle-même ; elle est configurée et utilisée dans les interfaces utilisateur ALM et Badgr.
- `externalBadgeId` et `externalBadgeProvider` peuvent être vides dans les réponses API, y compris lorsque le partage Badgr est activé, car le partage Badgr ne les définit pas. Traitez-les comme facultatifs.

### La ludification est indépendante

Les points de ludification et les tableaux des scores sont une fonctionnalité connexe mais indépendante. L&#39;indicateur `gamificationEnabled` d&#39;un utilisateur contrôle si les points/tableaux de scores lui sont affichés. Il n&#39;a **aucun effet** sur les badges : les badges s&#39;affichent toujours pour les utilisateurs dont la ludification (points) est désactivée.

## Où les élèves voient-ils les badges sur l’interface utilisateur ?

### Vues du badge de l’élève

Les élèves voient leurs badges dans la zone **Mes réussites** du portail des élèves. La mise en page exacte (quels badges sont affichés et comment ils sont regroupés) peut varier selon le compte et la version de Adobe Learning Manager. Vous pouvez donc la comparer à votre propre portail plutôt qu’à une mise en page fixe.

- Les badges que l’élève n’a pas encore gagnés sont estompés afin qu’il puisse voir les éléments disponibles sur lesquels il peut travailler.
- Les élèves peuvent télécharger les badges acquis : individuellement, tous en même temps sous forme de fichier zip (**Télécharger tous les badges**) ou en tant que PDF d&#39;enregistrements de badge (**Télécharger tous les enregistrements de badge**).
- Les téléchargements d’images de badge contiennent des métadonnées de badge conformes à la norme Badges ouverts. L’aide de Adobe Learning Manager indique qu’elle ne prend pas en charge les badges ouverts en tant que fonctionnalité. Par conséquent, vous devez traiter l’image téléchargée comme une image partageable avec des métadonnées plutôt que comme un identifiant de badge ouvert vérifié.

### Autres surfaces

- **Bannière de profil/d’accueil :** des icônes de badge plus petites peuvent apparaître en regard du total des points de l’élève et des indicateurs de niveau de compétence. Ils continuent de s&#39;afficher même lorsque la partie points/tableau des scores de la ludification est désactivée.
- **Notifications :** les élèves peuvent être avertis lorsqu&#39;un badge est émis ou mis à jour, en fonction des paramètres de notification du compte.

## Famille d’API de badge : présentation

Cinq points d&#39;entrée **en lecture seule** sur deux types de ressources :

| # | Méthode et chemin | Ressource | Objectif | Qui peut l&#39;appeler |
| --- | --- | --- | --- | --- |
| 1 | `GET /badges` | `badge` | Répertorier tous les badges définis dans le catalogue de badges du compte | Administrateur et élève |
| 2 | `GET /badges/{id}` | `badge` | Obtention de tous les détails d’une définition de badge spécifique | Administrateur et élève |
| 3 | `GET /users/{userId}/userBadges` | `userBadge` | Répertorier tous les badges qu’un utilisateur spécifique a réellement acquis | Administrateur (n’importe quel utilisateur) et Élève (autonome uniquement) |
| 4 | `GET /users/{userId}/userBadges/{id}` | `userBadge` | Obtention des détails d’un enregistrement de badge gagné spécifique | Administrateur (n’importe quel utilisateur) et Élève (autonome uniquement) |
| 5 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | Répertoriez les badges obtenus par un utilisateur spécifique pour un cours/programme d’apprentissage/certification spécifique | Administrateur uniquement |

### `badge` et `userBadge`

| | `badge` | `userBadge` |
| --- | --- | --- |
| **Représente** | La *définition* (nom, illustration, état du cycle de vie) est indépendante de toute personne | Le *fait* qu&#39;un élève spécifique a obtenu un badge, à une date spécifique, via un cours/programme/certification/niveau de compétence spécifique |
| **Forme** | Objet plat (`id`, `name`, image, `state`, champs de fournisseur externe) | Objet avec relations |
| **Relations** | Aucune | `badge` (la définition), `learner` (l’utilisateur), `model` (le cours/programme/certification ou le niveau de compétence par lequel il a été obtenu) |

### Test dans la référence API Swagger

Ouvrez la référence de la région qui héberge votre compte Adobe Learning Manager. Utilisez le même hôte régional pour les demandes d’autorisation et d’API. Si vous ne savez pas quelle région utiliser, demandez à votre administrateur de confirmer la région de connexion de votre compte.

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** comme spécifié pour le point de terminaison. Sélectionnez **Autoriser** et connectez-vous au compte correspondant. La sélection d’un rôle dans la référence API modifie les points de terminaison affichés ; elle n’accorde pas d’autorisations supplémentaires à votre application.
2. Développez **badge** et ouvrez le point de terminaison que vous souhaitez tester. Entrez le chemin d&#39;accès et les valeurs de requête requis.
3. Sélectionnez **Tester !** pour envoyer la demande. Vous pouvez essayer les points de terminaison disponibles pour votre rôle et votre compte. Vérifiez l&#39;**URL de demande**, la valeur **Curl** générée, ainsi que l&#39;état et le corps de la réponse sur la même page. Confirmez que l’URL de demande utilise l’hôte régional de votre compte.
4. Supprimez tous les jetons d’accès et données personnelles de l’URL de demande, de la valeur de boucle ou de la réponse avant de les partager.

Les cinq points d&#39;entrée Badge de ce guide sont des demandes `GET`. Saisissez uniquement le chemin d’accès et les valeurs de requête ; n’envoyez pas de corps de requête.

## Conventions courantes utilisées par chaque point de terminaison

### Type de média

Toutes les demandes et réponses utilisent le type de contenu JSON:API-style :

```text
application/vnd.api+json;charset=UTF-8
```

- Les réponses « Obtenir une liste » renvoient plusieurs enregistrements ; les réponses « Obtenir un » renvoient un seul enregistrement.
- Avec `include`, la réponse reporte également les enregistrements associés que vous avez demandés.

### Authentification et portées

- Chaque appel nécessite un **jeton porteur OAuth** valide.
- Les autorisations de l’application et l’utilisateur connecté du jeton déterminent les opérations disponibles. Utilisez les autorisations d’élève ou d’administrateur requises par le point de terminaison.
- Les points de terminaison 1 à 4 nécessitent `learner:read` dans le contexte de l’élève ou `admin:read` dans le contexte de l’administrateur. **Le point de terminaison 5 nécessite `admin:read` et n&#39;est pas disponible pour les élèves.**

### Limites de débit

Les valeurs ci-dessous correspondent aux taux indiqués dans la référence API. Il s’agit d’étiquettes d’information, et non de limites appliquées ; voir la note sur les limites sur demande en haut de ce guide.

| Opération | Taux d’élèves indiqué dans la référence API | Taux d’administrateur indiqué dans la référence API |
| --- | --- | --- |
| `GET /badges` | 15 demandes par minute | Non publié dans la référence API |
| `GET /badges/{id}` | 20 demandes par minute | Non publié dans la référence API |
| `GET /users/{userId}/userBadges` | 21 demandes par minute | Non publié dans la référence API |
| `GET /users/{userId}/userBadges/{id}` | 15 demandes par minute | Non publié dans la référence API |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Non disponible | Non publié dans la référence API |

Placez les demandes en dessous de ces valeurs et gérez HTTP 429 comme décrit en haut de ce guide.

### Pagination

| Paramètre | Par défaut | Notes |
| --- | --- | --- |
| `page[offset]` | `0` | Listes de catalogue de badges et listes de badges utilisateur de l&#39;élève. Les listes admin userBadges l&#39;ignorent et utilisent `page[cursor]` |
| `page[limit]` | `10` | Utilisez la valeur 10 pour un comportement portable. Certaines listes acceptent jusqu&#39;à 100 lorsque `include` n&#39;est pas utilisé ; avec `include`, le maximum est de 10. Testez des pages plus volumineuses sur votre compte avant de vous y fier |
| `page[cursor]` | — | Points de terminaison de la liste Admin userBadges (3 et 5). Le point de terminaison 3 de l’élève utilise le décalage. Continuez avec le curseur renvoyé et le même utilisateur, les mêmes filtres et le même tri. Un curseur autre qu’un nombre est considéré comme le début de la liste |

Utilisez un `page[cursor]` renvoyé uniquement pour continuer la séquence de demandes actuelle avec le même contexte de demande. Il ne s’agit pas d’un instantané stable garanti, d’une position enregistrée pour une synchronisation ultérieure ou d’un flux de modification. Les enregistrements peuvent changer pendant que vous pagiez. Vous pouvez donc les dupliquer et revérifier les résultats. Voir [Caveat 9](#important-usage-notes). La dernière page peut être vide même après une page complète.

### Tri

| Ressource | Champ de tri | Valeurs autorisées | Par défaut |
| --- | --- | --- | --- |
| `badge` listes | `name` | `name`, `-name` | `name` (croissant) |
| `userBadge` listes | `dateAchieved` | `dateAchieved`, `-dateAchieved` | `dateAchieved` (croissant — **plus ancien en premier**) |

> La plupart des interfaces utilisateur « réalisations récentes » veulent `sort=-dateAchieved`.

### Filtrage par id (`ids`)

- Pris en charge sur `GET /badges` et `GET /users/{userId}/userBadges`.
- Récupère un lot connu d&#39;enregistrements en un seul appel.
- **Maximum de 10 id** par appel, comptés comme valeurs séparées par des virgules (un id répété compte à nouveau). Il s’agit d’une limite de lot distincte : une page sans inclusion plus grande n’autorise pas plus d’ID dans un lot.
- Lorsque `ids` est fourni, les paramètres de pagination ne sont pas appliqués.
- Sur `GET /users/{userId}/userBadges`, utilisez les ID d&#39;attribution renvoyés pour l&#39;utilisateur dans l&#39;URL. Les demandes d&#39;élèves et les demandes par lots normales d&#39;administrateurs rejettent les ID appartenant à un autre utilisateur avec `INCORRECT_FIELD_VALUE` ; l&#39;accès administrateur n&#39;est pas autorisé à mélanger les récompenses de différents utilisateurs cibles.

### `include` : exploration dans les relations

- Pris en charge **uniquement** sur les points de terminaison `userBadge` (la ressource `badge` plate n&#39;a rien à inclure).
- Plusieurs chemins peuvent être passés, séparés par des virgules : `include=badge,learner,model`
- **Chaque tracé individuel en pointillé** (par exemple, `model.skill.levels`) peut comporter jusqu&#39;à **7 segments séparés par des points**. La limite s&#39;applique par tracé, pas à la valeur `include` combinée.
- Choisissez des chemins dans le graphe de relation réel. Les chaînes utiles peuvent dépasser trois segments, par exemple `model.skill.levels.badge` ou `model.skills.skillLevel.skill`. La limite de sept segments ne garantit pas que toutes les chaînes possibles sont prises en charge. Voir [Utiliser l&#39;inclusion pour récupérer les informations associées](#use-include-to-retrieve-related-information).
- Tout chemin qui ne correspond pas à une relation réelle est **rejeté catégoriquement** : vérifiez l’orthographe et la casse.

### Utilisation de l’option Inclure pour récupérer les informations associées

>[!NOTE]
>
>Les exemples utilisent des exemples d’ID et des réponses raccourcies. Remplacez les ID par les valeurs de votre compte. Les champs disponibles et les informations associées dépendent des autorisations de l’appelant et des paramètres du compte.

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

**le modèle n&#39;est pas une clé JSON universelle.** Sur les points d&#39;entrée Badge, il s&#39;agit d&#39;une relation sur `userBadge` uniquement.

Les données d&#39;une relation peuvent être un objet **{type, id}**, un tableau de tels objets ou null/vide. Un objet de liaison type/id n&#39;est pas l&#39;objet associé complet. Ses attributs complets, une fois renvoyés, sont trouvés en faisant correspondre **le type et l&#39;id** dans inclus, et non en utilisant inclus\[0].

#### Commencez par un appel propre, puis développez délibérément

1. Appelez le point de terminaison pris en charge **sans inclure** et confirmez le rôle/compte, le type de données principal, les attributs nécessaires et toute liaison de relation réellement renvoyée.
2. Si la relation souhaitée est absente, ne concluez pas immédiatement qu&#39;il n&#39;existe aucun document connexe. Certaines réponses par défaut/partielles omettent la liaison. Inspect le modèle de ressource dans la référence sous le **même rôle** et confirmez que les publications du point de terminaison incluent.
3. Demandez un nom de relation valide, par exemple include=model sur un userBadge. Ne modifiez pas les filtres, le tri, la taille de page ni le rôle existants. Utilisez **?include=...** en l&#39;absence de paramètres de requête ; utilisez **\&amp;include=...** lorsqu&#39;une chaîne de requête existe déjà.
4. Lisez `relationships.<name>.data` de la ressource principale. Résolvez chaque liaison par rapport au tableau inclus à plat par la paire **(type,id)**, puis lisez les attributs de la ressource correspondante.
5. Inspect les relations propres à la ressource correspondante ou sa liste de champs. Étendez le chemin d&#39;inclusion d&#39;origine avec un point et le **nom de la relation suivante**, et non son type, son ID ou son nom d&#39;attribut.
6. Répétez cette opération uniquement pour les informations dont vous avez réellement besoin. L’option Inclure la profondeur du chemin est limitée à sept segments ; un chemin valide sur le plan syntaxique ne remplace toujours pas les autorisations, les données non disponibles, les restrictions de point de terminaison ou la configuration de la fonction.

Les exemples répertorient explicitement les tracés parents le long de tracés plus profonds pour plus de lisibilité. Ne vous fiez pas à une commande présumée dans inclus. Une réponse composée plus profonde reste **plate au niveau supérieur inclus** ; ALM n’a pas besoin d’imbriquer l’objet de compétence complet dans l’objet skillLevel complet.

#### Grammaire du chemin d’accès : noms des relations uniquement

| Inclure la valeur | Interprétation |
| --- | --- |
| **badge, modèle** | Deux relations frères à partir du badge utilisateur principal |
| **model.skill** | Suivre le modèle, puis la relation de compétence du niveau de compétence inclus |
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
- Une erreur lors du chargement d&#39;une ressource incluse ne produit pas toujours une réponse d&#39;erreur ; `included` peut être partiel. Comparez chaque liaison dans `data` avec `included` avant de vous fier au résultat.
- Un modèle ayant des relations ne prouve pas en lui-même que **ce point de terminaison/rôle** prend en charge l&#39;inclusion. Vérifiez d&#39;abord la table des paramètres de point de terminaison.
- Ne construisez pas de points d’entrée de suivi en pluralisant les types ou en divisant les ID. Utilisez uniquement des API détaillées documentées séparément pour la famille de ressources renvoyée et le rôle autorisé, ou un lien associé pris en charge. Avant d’envoyer un jeton de support à une URL renvoyée, appliquez votre politique d’origine et d’autorisation approuvée.
- Des noms de relation non valides peuvent produire MODEL\_PATH\_DOESNT\_EXIST ; des chemins trop profonds peuvent produire TOO\_LONG\_MODEL\_PATH. D&#39;autres restrictions de point de terminaison peuvent échouer en tant que BAD\_REQUEST. Champs d’erreur réels d’Inspect plutôt que de supposer que chaque réponse comporte une propriété d’erreur plate.
- L’option Inclure réduit la taille d’une page autorisée à 10 enregistrements. Commencez par la page\[limit]=10 et conservez une pagination normale. Inclure une collection associée ne prouve pas que chaque enregistrement associé est renvoyé sans ses propres limites.
- Il s’agit de procédures pas à pas en forme de lecture, et non d’une preuve d’apprentissage terminé, d’un diplôme acquis, de l’éligibilité actuelle ou de l’autorisation d’exposer aux données publiquement.

#### Mappage de prise en charge de l’inclusion du point d’entrée du badge

| Opération | Inclure les éléments publiés pour | Première extension/chemin plus profond | Lire à partir du résultat |
| --- | --- | --- | --- |
| GET/badges | Aucun rôle | Aucune : les définitions de badge n’ont aucune relation | data\[].attributes.name/imageUrl/state |
| GET /badges/{id} | Aucun rôle | Aucune | data.attributes.name/imageUrl/state |
| GET /users/{userId}/userBadges | Élève lui-même ; administrateur | badge, modèle ; puis un chemin approprié au type de modèle ci-dessous | Chaque donnée\[].relations.model.data ; résoudre dans inclus |
| GET /users/{userId}/userBadges/{id} | Élève lui-même ; administrateur | badge, modèle ; puis un chemin approprié au type de modèle ci-dessous | data.relations.model.data ; résoudre dans inclus |
| GET /users/{userId}/learningObjects/{loId}/userBadges | Administrateur uniquement | badge, modèle ; parcours du modèle d’objet d’apprentissage | Lien vers le modèle de chaque récompense ; pas uniquement vers le badge configuré |

Un appel /badges ou /badges/{id} propre ne peut pas être développé pour indiquer qui a obtenu un badge : il n&#39;y a pas de relation inverse ou de paramètre include sur ces opérations. Utiliser une opération userBadge autorisée par utilisateur pour les données d&#39;attribution. Ne construisez pas include=users ou include=userBadges sur un appel de définition de badge.

#### Exemple de badge A : appel de détail propre, pas d’inclusion

Utilisez l’ID utilisateur et l’ID d’attribution renvoyés pour le compte autorisé. L’exemple suivant montre un badge obtenu en atteignant un niveau de compétence. Certaines réponses omettent les détails de la relation tant que vous ne les demandez pas.

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    }
  }
}
```

Lisez **data.type = userBadge** et **data.attributes.modelType = skillLevel**. Cela vous indique la famille de modèles de rémunération prévue, mais la réponse ci-dessus ne contient **aucun identifiant de modèle**. N’en extrayez pas un à partir de l’ID d’attribution. La liste de champs userBadge indique que le modèle est une relation. L’étape suivante prise en charge est donc include=model.

#### Exemple de badge B : demander le modèle

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=model
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      }
    }
  ]
}
```

1. Lire **data.relations.model.data** : {type : skillLevel, id : 279445_1}.
2. Recherchez l&#39;entrée dans **included\[]** dont le type est skillLevel et l&#39;id est 279445_1.
3. Lisez **attributes.name** (débutant) et **attributes.level** (« 1 ») de cette entrée.
4. Un modèle skillLevel a une relation **skill**. Si cette liaison est absente de cette réponse abrégée, confirmez-la dans la référence skillLevel ; ne concluez pas que la compétence n’a pas de parent uniquement à partir d’une liaison omise.

Ne **pas** lire data.attributes.model.name, included.model ou data.relationship.model.attributes.name. La liaison et la ressource associée complète sont des structures JSON distinctes.

#### Exemple de badge C : exploration de la compétence parent et de ses niveaux

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "badge": {
        "data": {
          "id": "1065991",
          "type": "badge"
        }
      },
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "1065991",
      "type": "badge",
      "attributes": {
        "name": "Cloud Security Fundamentals"
      }
    },
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "279445",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "279445",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "279445_1",
              "type": "skillLevel"
            },
            {
              "id": "279445_2",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "279445_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      }
    }
  ]
}
```

Les objets complets sont tous frères dans **inclus[]**. Parcourez-les comme suit :

| Étape | Clé de liaison à lire | Correspondance dans les données/inclus | Valeur que vous pouvez ensuite lire |
| --- | --- | --- | --- |
| Attribution d’un badge configuré | data.relations.badge.data | badge, 1065991 | attributes.name |
| Attribution au niveau atteint | data.relations.model.data | skillLevel, 279445_1 | attributes.name / level |
| Niveau atteint pour la compétence parente | match skillLevel.relations.skill.data | compétence, 279445 | attributes.name |
| Compétence parente à ses niveaux | match skill.relations.levels.data[] | chaque niveau de compétence par type/id | attributes.name / level de chaque niveau |

Le même skillLevel 279445_1 correspond au modèle principal et à l&#39;un des niveaux de compétence. Il apparaît une fois dans l&#39;élément inclus dans cet exemple ; n&#39;imaginez jamais un objet inclus par occurrence de relation ou un ordre de tableau spécifique.

Un autre chemin de relation pris en charge est **model.skill.levels.badge** (quatre segments) pour demander des badges configurés aux niveaux de la compétence. Certains niveaux n’ont pas de badge configuré ; cela n’en crée pas et ne prouve pas qu’il a été gagné. Conservez les tracés parents selon vos besoins pour obtenir une réponse composée claire.

#### Exemple de badge D : lorsque le modèle est plutôt un objet d’apprentissage

Si **attributes.modelType = learningObject** et que le type de la liaison de modèle retournée est learningObject, résolvez d&#39;abord cet objet et inspectez **attributes.loType**. Les cours, programmes d&#39;apprentissage et certifications partagent le type de ressource learningObject. Ils n&#39;ont pas de relation de compétence unique avec skillLevel.

| Modèle prévu | Tracés suivants valides | Pas la même chose |
| --- | --- | --- |
| skillLevel | model.skill ; model.skill.levels ; model.skill.levels.badge | modelType n&#39;est pas un segment de relation |
| learningObject | model.skills ; model.skills.skillLevel ; model.skills.skillLevel.skill | model.skill n’est pas la collection de balises de compétence de l’objet d’apprentissage |

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,model
```

Utilisez la première demande pour identifier l&#39;enregistrement lié de l&#39;allocation. Pour un badge obtenu dans le cadre d’un cours, d’un programme d’apprentissage ou d’une certification, utilisez l’ID renvoyé pour cette récompense avant de demander les relations d’objet d’apprentissage ci-dessous.

```text
include=badge,model,model.skills,model.skills.skillLevel,model.skills.skillLevel.skill
```

Pour un objet d&#39;apprentissage inclus, le nom d&#39;affichage réside dans **attributes.localizedMetadata\[].name**, et non dans un attribute.name plat. Dans le cas d&#39;une liste mixte de récompenses, faites la branche sur chaque liaison/type de modèle réel ; ne supposez pas qu&#39;un chemin plus profond soit significatif pour chaque récompense. La validité par graphe d&#39;un chemin plus profond ne garantit pas une valeur renseignée pour chaque enregistrement, fonctionnalité ou rôle.

### Relations/attributs « appliqués »

- Un champ marqué **\[appliqué]** peut toujours avoir une valeur vide ou pointer vers des informations qui ne sont pas disponibles pour l&#39;appelant. Vérifiez la relation renvoyée et l&#39;enregistrement `included` correspondant avant de lire les attributs associés.
- **Ni `badge` ni `userBadge` n&#39;ont de champs appliqués.**
- Si l&#39;objet `model` d&#39;un `userBadge` est résolu en objet d&#39;apprentissage complet (cours/programme/certification), plusieurs des champs de l&#39;objet *que* sont appliqués — consultez le tableau [Objet d&#39;apprentissage](#learning-object-key-fields).

### Réponses d’erreur

Vérifiez l’état de la réponse et les informations d’erreur renvoyées avec la demande. Les détails de l&#39;erreur peuvent apparaître dans `code`, `title`, `source.info` ou `meta` ; toutes les réponses ne contiennent pas les mêmes champs. Faites correspondre le message aux étapes ci-dessous.

Les erreurs de validation de requête utilisent généralement HTTP 400 et les vérifications de rôle d’API utilisent HTTP 401. Les défaillances de service peuvent renvoyer d&#39;autres états, y compris HTTP 503 ; ne classifiez pas chaque 5xx comme réponse de passerelle uniquement. Inspect affiche le statut HTTP réel et les champs d’erreur disponibles.

>[!IMPORTANT]
>
>Corrigez les échecs de validation identifiables avant de réessayer. Un HTTP 400 générique n&#39;identifie pas en lui-même la cause ; inspectez le message et la configuration cible plutôt que de supposer que chaque défaillance de ce type est permanente.

#### Référence du code d’erreur

Utilisez les noms d’erreur ci-dessous lorsqu’ils sont présents dans la réponse. Les étapes s’appliquent également lorsque le même problème est décrit comme un message.

#### Jeton d&#39;accès ou problème de connexion (`UNAUTHORIZED_ACCESS`, HTTP 401)

1. Vérifiez que la demande inclut `Authorization: Bearer <access-token>` et que le jeton appartient au compte régional approprié. Actualisez un jeton expiré via le flux OAuth pris en charge.
2. Un jeton dont les autorisations accordées ne correspondent pas au rôle requis par le point de terminaison est également rejeté avec HTTP 401. Demandez à l&#39;**administrateur d&#39;intégration** d&#39;ouvrir **Applications**, sélectionnez l&#39;application et vérifiez ses autorisations d&#39;élève ou d&#39;administrateur. Demandez à l&#39;**administrateur** de confirmer que la personne autorisant l&#39;application dispose du rôle requis et d&#39;un compte actif.
3. Appelez `GET /user` avec le jeton pour confirmer l’utilisateur connecté avant de répéter la demande d’origine. Un auteur n’a pas besoin de modifier le contenu du cours pour résoudre un problème de jeton.

#### Enregistrement non disponible (`OBJECT_DOESNT_EXIST`, HTTP 400)

1. Vérifiez l’hôte et le compte régionaux, puis copiez l’ID à partir d’une réponse de liste autorisée. Utilisez l’ID complet et le type de ressource approprié. Un enregistrement manquant ou masqué renvoie HTTP 400 au lieu de 404.
2. Demandez à l&#39;**administrateur** de confirmer que l&#39;utilisateur ou le badge existe dans le compte et que l&#39;élève dispose de l&#39;accès prévu.
3. Demandez à l&#39;**auteur** de confirmer que le contenu lié au badge est publié et que l&#39;instance prévue est disponible. Si l&#39;enregistrement est supprimé intentionnellement ou retiré, utilisez l&#39;enregistrement disponible approprié au lieu de retenter le même ID.

#### L&#39;utilisateur et l&#39;enregistrement ne correspondent pas (`USER_MISMATCH`, `INCORRECT_FIELD_VALUE` ou un message de propriété)

1. Utiliser `GET /user` pour identifier l&#39;appelant actuel. Pour un auto-accès réservé aux élèves, utilisez cet ID utilisateur. Pour une demande d’administrateur, vérifiez que l’enregistrement du badge appartient à l’utilisateur dans l’URL.
2. Demandez à l&#39;**administrateur** de confirmer l&#39;élève prévu dans **Utilisateurs** et l&#39;accomplissement de cet élève. Copiez les ID d’enregistrement à partir de l’API de lecture spécifique à l’utilisateur au lieu de les créer.
3. Corrigez la paire utilisateur/enregistrement et réessayez. Un changement de rôle d’auteur ou d’interface utilisateur ne peut pas supprimer la restriction d’auto-seule pour les jetons d’élève.

#### Valeur ou type de données non accepté (`FIELD_TYPE_INCORRECT`, `INCORRECT_FIELD_VALUE` ou HTTP 400)

1. Vérifiez le nom du paramètre, la casse, les valeurs autorisées et le format dans la table de point de terminaison. Envoyez un nombre sous forme de nombre et des ID sous forme de chaînes.
2. Si la valeur provient de la configuration du compte, demandez à l&#39;**administrateur** de confirmer les choix autorisés. S&#39;il fait référence à un cours, un module, une compétence ou une instance, demandez à l&#39;**auteur** de vérifier que l&#39;élément est configuré comme prévu.
3. Récupérez les nouveaux ID via l’API de lecture appropriée et réessayez une fois la demande corrigée. Ne modifiez pas les paramètres de compte sans lien pour transmettre une valeur non valide.

#### Chemin d&#39;accès aux informations associées non disponible (`MODEL_PATH_DOESNT_EXIST`)

1. Supprimez `include` et vérifiez que l&#39;appel de base a réussi. Vérifiez que le point de terminaison et le rôle prennent en charge `include`.
2. Utilisez les relations de réponse et le modèle dans la référence API Swagger pour ajouter une relation à la fois. Utilisez uniquement des noms de relation, et non `data`, `included`, des noms d&#39;attributs ou des ID.
3. Si le chemin d&#39;accès est valide mais qu&#39;une valeur associée est vide, demandez à l&#39;**auteur** de vérifier la compétence, le badge, l&#39;instance ou l&#39;association de contenu applicable. Demandez à l&#39;**administrateur** de vérifier l&#39;accès. Un changement de configuration ne peut pas rendre valide un nom de relation non pris en charge.

#### Le chemin d&#39;accès d&#39;inclusion est trop long (`TOO_LONG_MODEL_PATH`)

1. Comptez les noms des relations séparées par des points dans chaque chemin d’accès inclus séparé par des virgules. Limitez chaque tracé à sept segments.
2. Fractionner une longue demande en une inclusion plus petite et un appel détaillé pris en charge séparément. Conservez les mêmes autorisations de compte et d’utilisateur.
3. Aucune modification de l’interface utilisateur Administrateur ou Auteur n’est nécessaire pour la longueur du chemin. Confirmez l&#39;accès séparément si la demande plus courte ne peut toujours pas récupérer l&#39;élément associé.

#### Trop d&#39;ID ont été fournis (`BAD_REQUEST`; message : le nombre maximal d&#39;ID pouvant être transmis à la fois est de 10)

1. Comptez les ID envoyés, y compris les doublons. Limitez chaque demande à au plus 10 ID et utilisez le format exact de séparation des virgules requis par le point de terminaison.
2. Supprimez les entrées vides, les crochets ou les guillemets des listes de requêtes séparées par des virgules.
3. Divisez les recherches plus importantes en lots. Aucun paramètre d’administrateur ou d’auteur n’augmente cette limite de demande.

#### Le format de page demandé est trop grand (`PAGE_LIMIT_OVER_MAX`)

1. Définissez `page[limit]=10` et réessayez. Toute demande avec `include` est limitée à 10 enregistrements par page.
2. Conservez le même rôle, les mêmes filtres et les mêmes valeurs de continuation prises en charge lors de la lecture des pages suivantes. Vérifiez la référence de l&#39;API Swagger avant d&#39;utiliser une page plus grande sans `include`.
3. Aucun paramètre de contenu ne doit être modifié par un administrateur ou un auteur. Pour des limitations ou des limites persistantes, demandez à l&#39;**administrateur d&#39;intégration** de vérifier le trafic d&#39;applications et de contacter le support Adobe Learning Manager si nécessaire.

#### La méthode ou les en-têtes ne sont pas acceptés (HTTP 400 ; d&#39;autres états HTTP peuvent également se produire)

HTTP 400 peut utiliser les titres exacts `Method Not Supported` ou `Unsupported Media Types`. Un statut différent n&#39;identifie pas en lui-même le service qui l&#39;a renvoyé.

1. Vérifiez que chaque demande de badge utilise `GET` et que l&#39;en-tête `Accept` autorise `application/vnd.api+json`. N’envoyez pas le corps d’une demande.
2. Vérifiez l’URL par rapport à la table de point de terminaison, y compris les ID utilisateur et d’enregistrement.
3. Aucune modification du contenu Auteur ou Administrateur n’est requise. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier un proxy ou un intergiciel uniquement s&#39;il réécrit la méthode ou les en-têtes.

#### Les demandes sont limitées (HTTP 429)

1. Suspendre les demandes et suivre `Retry-After` lorsqu&#39;il est renvoyé. Voir [Limites de taux](#rate-limits) pour les limites d’élève qui s’appliquent à chaque point d’entrée.
2. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier les tâches parallèles, les interrogations répétées et d&#39;autres applications utilisant le même compte. Réduisez les demandes parallèles et utilisez la pagination ou les lots dans les limites prises en charge.
3. Réessayez avec un délai limité. Un auteur n’a pas besoin de modifier le contenu d’apprentissage.

#### Impossible de terminer la demande (`ERROR_OTHER`, `ERROR_INTERNAL` ou HTTP 5xx)

1. Enregistrez l’état de la réponse, le message d’erreur et l’ID de la demande. Supprimez les jetons, les secrets, les URL signées et les données personnelles avant de partager les diagnostics.
2. Pour une réponse HTTP 5xx, réessayez après une courte attente limitée. Pour un HTTP 400 avec un titre d’erreur générique, inspectez la cible et les informations disponibles. Corrigez les erreurs de requête identifiées ; recherchez un échec inexpliqué avant de le répéter.
3. Demandez à l&#39;**administrateur** de vérifier l&#39;enregistrement cible et à l&#39;**auteur** de vérifier le contenu associé lorsque le message identifie un problème de contenu. Si le problème persiste, contactez l’assistance Adobe Learning Manager en précisant la demande et la réponse expurgées.

#### L’apprentissage est terminé, mais il manque un badge d’apprentissage

1. Confirmez les ID d’élève et d’objet d’apprentissage et vérifiez le `userBadges` de l’élève plutôt que la liste des badges de compte. Sur le point de terminaison par objet d’apprentissage (Point de terminaison 5), l’ID de l’objet d’apprentissage doit inclure son préfixe de type et un élève sans récompense pour cet objet d’apprentissage reçoit une erreur HTTP 400, et non une liste vide. Sur les autres points de terminaison, une liste vide de réussites signifie qu&#39;aucune allocation correspondante n&#39;a été renvoyée.
2. Demandez à l&#39;**administrateur** d&#39;ouvrir **Badges** et confirmez le badge, puis vérifiez l&#39;élève et le cours ou l&#39;instance de programme d&#39;apprentissage prévu. Confirmez que le badge a été configuré pour l’instance correcte et à quel moment il a été joint.
3. Demandez à l&#39;**auteur** de vérifier les exigences d&#39;achèvement du cours ou le niveau de compétence associé à l&#39;accomplissement. Confirmez que l’élève a bien terminé. Le fait qu&#39;un badge attaché après qu&#39;un élève a terminé le cours lui soit attribué dépend du comportement de votre compte ; confirmez auprès d&#39;un élève test. Ne créez pas une allocation en modifiant la demande de lecture.

#### Une URL d’assertion renvoie un fichier JSON au lieu d’une image de badge ou d’un PDF

1. Utilisez `assertionUrl` pour obtenir des informations sur l&#39;attribution. Utilisez le badge `imageUrl` inclus uniquement pour son illustration configurée. Il ne s’agit pas nécessairement d’un badge téléchargeable spécifique à l’élève.
2. Demandez à l&#39;**administrateur** de vérifier le badge gagné de l&#39;élève dans l&#39;expérience de l&#39;élève et d&#39;utiliser le workflow de téléchargement ou d&#39;exportation de badge pris en charge. Si un fournisseur externe est utilisé, vérifiez que les options de connexion et de partage sont disponibles.
3. Ne modifiez pas l’extension de l’URL. Aucune modification du contenu Auteur n’est requise pour corriger une hypothèse de téléchargement JSON par rapport à un fichier.

### Exemples de réponse

Utilisez l’état HTTP et les détails de la réponse pour choisir les étapes de dépannage appropriées. L’exemple ci-dessous montre une réponse d’erreur. Une réponse vide réussie n’a pas besoin d’être analysée au format JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "6210"}
}
```

## Référence : tables de champs d’objet

Glossaire partagé pour chaque champ et relation entre les cinq points de terminaison. Les sections de point de terminaison sont référées ici.

### Badge : champs

| Champ | Exemple de valeur | Signification |
| --- | --- | --- |
| `id` | `6210` | Identifiant unique de cette définition de badge |
| `type` | `badge` | Toujours `badge` |
| `name` | `Cloud Security Fundamentals` | Nom d’affichage, présenté aux administrateurs et aux élèves |
| `imageUrl` | `https://cdn.example.adobelearningmanager.com/badges/6210.png` | URL hébergée de l’illustration du badge |
| `state` | `Active` | État du cycle de vie : `Active` (toujours joignable/accessible), `Retired` (plus nouvellement joignable) ou `Deleted`. Les appels des élèves ne renvoient que `Active` et `Retired` badges ; les appels des administrateurs peuvent renvoyer tous les statuts |
| `externalBadgeId` | *(vide sauf s&#39;il est lié)* | Le modèle de badge est l&#39;identifiant du service de badge externe connecté ; il est présent uniquement si le badge est lié à ce service |
| `externalBadgeProvider` | *(vide sauf s&#39;il est lié)* | Nom du service de badge externe auquel le badge est lié (par exemple, Credly) ; vide si le badge n’est pas lié en externe. Le partage de badges ne définit pas ce champ |

Relations : **aucune**. Champs imposés : **aucun**.

### UserBadge : champs

| Champ | Exemple de valeur | Signification |
| --- | --- | --- |
| `id` | `48213_1067320_COURSE_3750881_4186917` | Identifiant unique de cet enregistrement de badge gagné. **Une chaîne composée, et non un numéro séquentiel**. Voir la note ci-dessous |
| `type` | `userBadge` | Toujours `userBadge` |
| `assertionUrl` | `https://cdn.example.adobelearningmanager.com/assertions/48213_1067320_COURSE_3750881_4186917.json` | URL de l’assertion JSON Badges ouverts décrivant l’attribution ; non une image de badge bakée ou une URL de téléchargement du PDF. L’accès et la vérification indépendante dépendent de l’émetteur/du fournisseur |
| `dateAchieved` | `2026-06-02T10:15:00.000Z` | Lorsque l’élève a obtenu le badge (ISO 8601, UTC). Un enregistrement sans cette valeur représente un badge que l’élève n’a pas encore obtenu |
| `expiryDate` | *(omis lorsqu&#39;aucune valeur n&#39;est renvoyée)* | Attribuer la date d&#39;expiration lorsqu&#39;elle est fournie ; ne pas déduire une politique d&#39;expiration d&#39;une valeur absente |
| `modelType` | `learningObject` | Comment le badge a été obtenu : `learningObject` (cours, programme d’apprentissage ou certification) ou `skillLevel` (atteindre un niveau dans une compétence) |

Champs imposés : **aucun**.

#### À propos du format d&#39;ID `userBadge`

L’ID se compose de plusieurs segments joints par un tiret bas. Deux exemples illustratifs :

| Exemple d’ID | Gagné jusqu’au |
| --- | --- |
| `48213_1067320_COURSE_3750881_4186917` | Un cours |
| `48213_1065991_COMPETENCY_279445_1` | Un niveau de compétence |

- Le **premier segment** est l&#39;ID utilisateur de l&#39;élève.
- Le parcours est un **marqueur de type** — `COURSE`, `LP` (programme d’apprentissage), `CERTIFICATION` ou `COMPETENCY` (niveau de compétence) — plus granulaire que `modelType`.
- Les segments restants sont des numéros de référence dont le nombre et la signification diffèrent selon le type.

**Considérez l’ID entier comme une chaîne.**

- Utilisez l’ID complet exactement tel qu’il est renvoyé. Ses parties individuelles ne sont pas prises en charge comme un moyen de créer des identifiants pour d’autres demandes.
- Les numéros de référence incorporés ne sont pas garantis pour correspondre aux ID publics utilisés ailleurs (par exemple, dans la relation `model`).
- Le format peut être modifié sans préavis.

Utilisez-le uniquement pour identifier et redemander le même enregistrement (par exemple, dans `GET /users/{userId}/userBadges/{id}`). Ne le divisez pas pour extraire un ID de cours, un ID de compétence ou un ID de badge pour d’autres appels API.

### UserBadge : relations

| Relation | Se résout en | Signification |
| --- | --- | --- |
| `badge` | `badge` | À quelle définition de badge (nom/illustration) fait référence ce prix |
| `learner` | `user` | Quel élève l’a mérité |
| `model` | `learningObject` **ou** `skillLevel` | Le cours/programme/certification, ou niveau de compétence, le badge a été obtenu par. Vérifiez le champ `modelType` frère pour savoir à quelle forme s&#39;attendre |

### Élève (utilisateur) : champs clés renvoyés avec `include=learner`

| Champ | Exemple de valeur | Signification |
| --- | --- | --- |
| `id` | `48213` | Identifiant unique de l’utilisateur |
| `type` | `user` | Toujours `user` |
| `name` | `Jordan Lee` | Nom d’affichage |
| `email` | `jordan.lee@example.com` | Adresse électronique |
| `avatarUrl` | `https://.../avatar.png` | URL de la photo de profil |
| `roles` | `["Learner"]` | Rôles détenus : administrateur, auteur, responsable, élève, administrateur d’intégration (il peut y en avoir plusieurs) |
| `state` | `ACTIVE` | Valeur de cycle de vie de l’utilisateur renvoyée ; préserve sa casse plutôt que de copier les étiquettes d’état de définition de badge |
| `userType` | `Internal` | `Internal` ou `External` |
| `userUniqueId` | `E1234567` | ID unique de l’organisation pour cette personne (par exemple, ID d’employé) |
| `pointsEarned` / `pointsRedeemed` | `1200` / `300` | Renvoyé les totaux de ludification ; un paramètre d’affichage désactivé seul n’établit pas que les champs sont absents |
| `gamificationEnabled` | `true` | Indique si les points/le tableau des scores sont activés pour cet utilisateur |
| `profile` | `Sales` | Profil/segment organisationnel |
| `bio` | *(texte libre)* | Biographie auto-écrite, si définie |
| `uiLocale` / `contentLocale` | `en_US` | Langue préférée pour l’interface ALM / pour le contenu |
| `timeZoneCode` | *(code renvoyé)* | Code de fuseau horaire ALM inscrit à partir d’une réponse d’utilisateur autorisé ; ne déduisez pas sa valeur à partir d’un nom d’affichage |
| `lastLoginDate` | `2026-07-18T09:00:00.000Z` | Heure de la dernière connexion |
| `preferredResolution` | `1080px` | Résolution de lecture vidéo préférée |
| `fields` / `metadata` | *(objet)* | Champs/attributs utilisateur personnalisés définis par le compte |
| `manager` | *(relation)* → `user` | Le responsable de cette personne, s’il est affecté |
| `account` | *(relation)* → `account` | Compte ALM auquel appartient cet utilisateur |

Champs imposés : **aucun**.

### Compétence : champs

Pertinent lorsque le `model` d&#39;un badge est résolu via un niveau de compétence.

| Champ | Exemple de valeur | Signification |
| --- | --- | --- |
| `id` | `410` | Identifiant unique de la compétence |
| `type` | `skill` | Toujours `skill` |
| `name` | `Spreadsheet Analysis` | Nom d’affichage |
| `description` | *(texte libre)* | Description rédigée par l’administrateur |
| `state` | `Active` | `Active` ou `Retired` |
| `levels` | *(relation)* → liste de `skillLevel` | Chaque niveau de maîtrise défini pour cette compétence |

### Niveau de compétence : champs

| Champ | Exemple de valeur | Signification |
| --- | --- | --- |
| `id` | `410_2` | Identifiant des compétences et des niveaux de ressources ; utiliser la valeur renvoyée par l’API de compétence |
| `type` | `skillLevel` | Toujours `skillLevel` |
| `name` | `Advanced` | Nom d’affichage |
| `level` | `"2"` | Identifiant de niveau à valeur de chaîne au sein de sa compétence |
| `maxCredits` | `30.0` | Nombre maximum de crédits accordés pour avoir atteint ce niveau |
| `skill` | *(relation)* → `skill` | Compétence parente |
| `badge` | *(relation)* → `badge` | Pastille (le cas échéant) attachée à ce niveau |

### Compétence d’objet d’apprentissage : champs

Lien entre un cours/programme/certification et une étiquette de compétence associée.

| Champ | Exemple de valeur | Signification |
| --- | --- | --- |
| `id` | `course:77341_410` | Identifiant Learning-object-skill renvoyé par la relation de compétences learning-object |
| `type` | `learningObjectSkill` | Toujours `learningObjectSkill` |
| `credits` | `10.0` | Crédits cet objet d’apprentissage contribue à la compétence |
| `learningObjectId` | *(chaîne lorsqu&#39;elle est fournie)* | Identifiant de l’objet d’apprentissage associé ; utiliser les valeurs renvoyées plutôt que d’inventer un format |
| `skillLevel` | *(relation)* → `skillLevel` | Vers quel niveau de compétence l’achèvement de cet objet d’apprentissage compte |

### Objet d’apprentissage : champs clés

Cours / programme d&#39;apprentissage / certification, pertinent lorsque le `model` d&#39;un badge se résout en un seul. La liste complète des champs appartient à la documentation API d’objet d’apprentissage distincte d’ALM ; les champs les plus pertinents sont :

| Champ/relation | Exemple de valeur | Signification | Appliqué ? |
| --- | --- | --- | --- |
| `id` | `course:77341` | Identifiant d’objet d’apprentissage public avec son préfixe de type | — |
| `type` | `learningObject` | Toujours `learningObject` (type spécifique dans `loType`) | — |
| `loType` | `course` | `course`, `learningProgram`, `certification` ou `jobAid` | — |
| `imageUrl` | *(URL)* | Vignette | — |
| `state` | `Published` | `Published` ou `Expired` | — |
| `dateCreated` / `datePublished` | *(date)* | Lors de la création/publication | — |
| `duration` | `3600` | Durée totale en secondes (actuellement la durée combinée des modules individualisés) | — |
| `authorNames` | `["Jane Author"]` | Noms des auteurs | — |
| `uniqueId` | *(texte)* | Code de référence propre à l&#39;organisation pour cet élément | — |
| `localizedMetadata` | *(tableau, une entrée par langue)* | Emplacement réel du nom d’affichage, de la description et de la présentation. **Il n&#39;y a pas de champ `name` plat** — lisez l&#39;entrée correspondant aux paramètres régionaux souhaités (ou à la valeur par défaut du compte) | — |
| `catalogs` | `["Onboarding"]` | Catalogues auxquels appartient cet élément | **Oui** |
| `catalogLabels` | *(tableau)* | Étiquettes/balises de catalogue personnalisées | **Oui** |
| `sections` | *(tableau, programmes d&#39;apprentissage uniquement)* | Sections ordonnées composant un programme d’apprentissage | **Oui** |
| `authors` | *(relation)* → liste de `user` | Les auteurs | Non |
| `skills` | *(relation)* → liste de `learningObjectSkill` | Compétences identifiées sur cet élément. Pour un programme d&#39;apprentissage ou une certification, cette **agrégation** regroupe déjà les compétences de chaque sous-élément : pas besoin de passer en revue chaque sous-objet d&#39;apprentissage | Non |
| `instances` | *(relation)* → liste de `learningObjectInstance` | Instance(s) de cet élément (par exemple, différents horaires du même cours) | **Oui** |
| `subLOs` | *(relation)* → liste de `learningObject` | Éléments enfant (par exemple, cours dans un programme d&#39;apprentissage) | **Oui** |

>[!NOTE]
>
>loType` can be `jobAid` elsewhere in the ALM API, but this guide covers badges earned through `course`, `learningProgram`, or `certification` only. The per-learning-object badge endpoint (Endpoint 5) rejects `jobAid&grave; ID.

## Point de terminaison 1 : GET/badges

| | |
| --- | --- |
| **Objectif** | Répertoriez tous les badges du catalogue de badges du compte (nom, illustration, état du cycle de vie, et non qui les a gagnés). |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges` |
| **Qui peut l&#39;appeler** | Jetons d’élève et d’administrateur |
| **Retours** | Liste des enregistrements de [badge](#badge-fields) |
| **`include`** | ❌ non pris en charge (le badge n&#39;a aucune relation) |

### Paramètres de requête

| Paramètre | Type | Obligatoire | Par défaut | Notes |
| --- | --- | --- | --- | --- |
| `page[offset]` | entier | Non | `0` | Index de début de la page |
| `page[limit]` | entier | Non | `10` | Valeur par défaut 10. Les pages plus grandes (jusqu’à 100) peuvent être acceptées dans cette liste ; ce guide utilise 10 pour le comportement portable |
| `sort` | chaîne | Non | `name` | `name`, `-name` |
| `ids` | tableau | Non | — | ID de badge séparés par des virgules ; **max 10**. Les paramètres de pagination ne sont pas appliqués lorsque `ids` est fourni |

### Exemple de requête

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges?page[limit]=10&sort=-name
Authorization: Bearer <token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse

Liste des enregistrements de badge avec les champs : `id`, `type`, `name`, `imageUrl`, `state`, `externalBadgeId`, `externalBadgeProvider`.

### Administrateur et élève

- Les attributs retournés sont **identiques** pour les deux rôles.
- Les appels **Learner-context** retournent uniquement les badges dont `state` est `Active` ou `Retired`.
- Les appels **Admin-context** ne sont **pas filtrés par état** et peuvent également renvoyer `Deleted` badges. Gérer chaque valeur `state` dans votre intégration (voir [Caveat 4](#important-usage-notes)).

### Résolution d’une erreur de requête

1. Vérifiez les détails de l&#39;erreur et suivez les étapes correspondantes sous [Réponses aux erreurs](#error-responses). Confirmez le jeton, la région, l’utilisateur et l’ID d’enregistrement.
2. Demandez à l’administrateur d’ouvrir Badges et confirmez les définitions de badge et leur statut actuel.
3. Aucun changement d’auteur n’est requis pour les erreurs de pagination, de tri ou de format d’ID de catalogue.

### Erreurs possibles

`UNAUTHORIZED_ACCESS` (jeton incorrect/manquant); `BAD_REQUEST` (message : le nombre maximal d&#39;identifiants pouvant être transmis à la fois est de 10) (plus de 10 valeurs dans `ids`). Voir [Référence du code d&#39;erreur](#error-code-reference).

## Point de terminaison 2 : obtenir un badge par ID {#get-badges}

**`GET /badges/{id}`**

| | |
| --- | --- |
| **Objectif** | Détails complets d’un seul badge : nom, URL de l’image, état actuel |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges/{id}` |
| **Qui peut l&#39;appeler** | Jetons d’élève et d’administrateur |
| **Retours** | Un seul enregistrement de [badge](#badge-fields) |
| **`include`** | ❌ non pris en charge |

### Paramètres du chemin d’accès

| Paramètre | Type | Obligatoire | Notes |
| --- | --- | --- | --- |
| `id` | chaîne | Oui | Identifiant du badge |

### Exemple de requête

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges/6210
Authorization: Bearer <token>
```

### Filtrage d’État

La recherche à enregistrement unique suit la même règle d&#39;état que le point de terminaison de liste (voir [Caveat 4](#important-usage-notes)) :

- **Jeton d&#39;élève :** une définition supprimée n&#39;est pas disponible. Contrairement au point de terminaison de liste, cette recherche à ID unique renvoie HTTP 400 `OBJECT_DOESNT_EXIST` avec le titre `Object doesn't exist` lorsque la définition demandée est manquante ou filtrée.
- **Jeton d&#39;administration :** le badge est renvoyé dans l&#39;un des `state`.

### Résolution d’une erreur de requête

1. Vérifiez les détails de l&#39;erreur et suivez les étapes correspondantes sous [Réponses aux erreurs](#error-responses). Confirmez le jeton, la région, l’utilisateur et l’ID d’enregistrement.
2. Demandez à l’administrateur d’ouvrir Badges et confirmez que l’ID de badge appartient à ce compte.
3. Utilisez un ID de badge dans la liste des comptes ; un ID d’attribution userBadge est un identifiant différent.

### Erreurs possibles

| Scénario | Code d’erreur | état HTTP |
| --- | --- | --- |
| L’ID dans le chemin n’existe pas | `OBJECT_DOESNT_EXIST` | **400** (et non 404) |
| Jeton manquant/non valide | `UNAUTHORIZED_ACCESS` | 401 |

## Point de terminaison 3 : répertorier les enregistrements de badge d’un utilisateur {#get-user-badges}

| | |
| --- | --- |
| **Objectif** | Répertoriez les enregistrements de badge d’un utilisateur sur l’ensemble du compte (cours, programmes d’apprentissage, certifications et niveaux de compétence regroupés dans une seule liste). Les badges gagnés ont une valeur `dateAchieved`. La liste peut également contenir des badges que l&#39;utilisateur n&#39;a pas encore gagnés ; voir [Enregistrements gagnés et non encore gagnés](#earned-and-not-yet-earned-records) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` |
| **Qui peut l&#39;appeler** | Administrateur (n’importe quel `userId`) ; élève (**possède `userId` uniquement** — appliqué strictement) |
| **Retours** | Liste des enregistrements [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model` (et chemins plus profonds) |

### Paramètres du chemin d’accès

| Paramètre | Type | Obligatoire | Notes |
| --- | --- | --- | --- |
| `userId` | chaîne | Oui | Utilisateur dont vous souhaitez enregistrer le badge |

### Enregistrements acquis et non encore acquis

Traiter un enregistrement `userBadge` comme **gagné uniquement lorsque `dateAchieved` a une valeur**. Les points de terminaison `userBadges` retournent également des enregistrements pour les badges que l&#39;utilisateur n&#39;a pas encore gagnés. Ceux-ci reviennent comme des enregistrements ordinaires sans valeur `dateAchieved` :

- une inscription qui est toujours en cours, dans une instance de cours ou de programme d&#39;apprentissage auquel un badge est joint ;
- niveau de compétence auquel un badge est associé.

Filtrez sur `dateAchieved` dans votre application lorsque vous avez uniquement besoin de badges gagnés. La même règle s&#39;applique à `GET /users/{userId}/userBadges/{id}` et à la liste d&#39;objets d&#39;apprentissage dans le point de terminaison 5.

### Paramètres de requête

| Paramètre | Type | Obligatoire | Par défaut | Notes |
| --- | --- | --- | --- | --- |
| `include` | chaîne | Non | — | Voir la liste déroulante des relations ci-dessous |
| `page[offset]` | entier | Non | `0` | Rôle d&#39;élève uniquement : démarrage de l&#39;index. Le rôle d’administrateur l’ignore |
| `page[limit]` | entier | Non | `10` | Utilisez 10 avec `include` (valeur maximale lorsque `include` est utilisé). Les pages plus grandes peuvent être acceptées sans `include` |
| `page[cursor]` | chaîne | Non | — | Rôle d’administrateur uniquement : curseur de continuation, pas d’emplacement enregistré pour une synchronisation ultérieure |
| `sort` | chaîne | Non | `dateAchieved` | `dateAchieved`, `-dateAchieved` |
| `ids` | tableau | Non | — | ID userBadge spécifiques ; **max 10**. Les paramètres de pagination ne sont pas appliqués lorsque `ids` est fourni |

### Forage à trois niveaux de profondeur

`model` est **lié**. Le chemin d&#39;inclusion utile dépend donc de `modelType`.

**A. Acquis via un niveau de compétence (`modelType = "skillLevel"`)**

```text
include=badge,learner,model,model.skill,model.skill.levels
```

Résolution : badge → l’élève → le niveau de compétence atteint → la compétence parent de ce niveau → chaque niveau sous cette compétence (active « vous êtes au niveau 2 sur 4, voici ce qui va suivre »).

**B. Obtenu via un cours/programme d’apprentissage/certification (`modelType = "learningObject"`)**

```text
include=badge,learner,model,model.skills,model.skills.skillLevel
```

Résolution : badge → l’élève → l’objet d’apprentissage terminé → les compétences qui y sont identifiées → le niveau de compétence crédité par chaque balise de compétence.

### Exemple de requête

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,learner,model&sort=-dateAchieved&page[limit]=10
Authorization: Bearer <token>
```

### Réponse

Liste des enregistrements UserBadge. Avec `include=badge,learner,model`, la réponse contient en outre l&#39;intégralité des enregistrements Badge, Élève (utilisateur) et Modèle (chacun étant un `learningObject` ou un `skillLevel`, par `modelType`), à l&#39;aide de la section [Tables de champs d&#39;objet de référence](#reference-object-field-tables).

### Administrateur et élève

- Forme d’attribut identique.
- **Jeton d&#39;élève :** uniquement son propre ID utilisateur dans le chemin d&#39;accès. Toute autre erreur d’ID →, même avec un jeton valide.
- **Jeton d&#39;administration :** demandez un utilisateur existant dans le compte. Une liste d&#39;attribution vide n&#39;établit pas que l&#39;utilisateur existe ; confirmez l&#39;utilisateur via `GET /users/{id}` avant d&#39;interpréter le résultat.
- Les lots d&#39;élèves et d&#39;administrateurs normaux nécessitent que chaque ID d&#39;attribution fourni appartienne à l&#39;utilisateur dans l&#39;URL ; un lot non concordant renvoie `INCORRECT_FIELD_VALUE`.

### Résolution d’une erreur de requête

1. Vérifiez les détails de l&#39;erreur et suivez les étapes correspondantes sous [Réponses aux erreurs](#error-responses). Confirmez le jeton, la région, l’utilisateur et l’ID d’enregistrement.
2. Demandez à l’administrateur de confirmer l’élève et le badge.
3. Demandez à l’auteur de vérifier l’instance de cours prévue ou l’accomplissement du niveau de compétence et l’achèvement réel lorsqu’une récompense est manquante.

### Erreurs possibles

`USER_MISMATCH` · `BAD_REQUEST` (message : le nombre maximal d’identifiants pouvant être transmis à la fois est de 10) · `MODEL_PATH_DOESNT_EXIST` / `TOO_LONG_MODEL_PATH` (incorrect `include`) · `UNAUTHORIZED_ACCESS`. Voir [Référence du code d&#39;erreur](#error-code-reference).

## Point de terminaison 4 : obtenir un enregistrement de badge pour un utilisateur {#get-users-userbadges}

| | |
| --- | --- |
| **Objectif** | Un enregistrement spécifique de badge gagné en détail |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` |
| **Qui peut l&#39;appeler** | Administrateur (tout utilisateur) ; Élève (autonome uniquement, comme Point de terminaison 3) |
| **Retours** | Un seul enregistrement [UserBadge](#userbadge-fields) |
| **`include`** | ✅ `badge`, `learner`, `model`, plus les chemins plus profonds hors `model` (par exemple, `model.skill`) |
| **Pagination/tri** | Aucun (enregistrement unique) |

### Paramètres du chemin d’accès

| Paramètre | Type | Obligatoire | Notes |
| --- | --- | --- | --- |
| `userId` | chaîne | Oui | Utilisateur propriétaire de cet enregistrement de badge |
| `id` | chaîne | Oui | Identifiant propre à l&#39;enregistrement userBadge |

### Paramètres de requête

| Paramètre | Type | Obligatoire | Notes |
| --- | --- | --- | --- |
| `include` | chaîne | Non | Trois relations identiques à celles du point de terminaison 3, plus des chemins plus profonds hors `model` |

### Exemple de requête

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
Authorization: Bearer <token>
```

### Réponse

Un seul enregistrement UserBadge plus (avec l’inclusion ci-dessus) le badge associé, le niveau de compétence par lequel il a été acquis, la compétence parent de ce niveau et tous les niveaux sous cette compétence.

### Résolution d’une erreur de requête

1. Vérifiez les détails de l&#39;erreur et suivez les étapes correspondantes sous [Réponses aux erreurs](#error-responses). Confirmez le jeton, la région, l’utilisateur et l’ID d’enregistrement.
2. Demandez à l’administrateur de confirmer que l’allocation appartient à l’élève cible.
3. Demandez à l’auteur s’il a terminé l’apprentissage uniquement si la récompense attendue n’a pas été gagnée.

### Erreurs possibles

| Scénario | Code d’erreur | état HTTP |
| --- | --- | --- |
| La combinaison `userId`/`id` n&#39;existe pas | `OBJECT_DOESNT_EXIST` | 400 |
| Le `id` existe mais n&#39;appartient pas au `userId` dans le chemin | `INCORRECT_FIELD_VALUE` ou `USER_MISMATCH` | 400 |
| Jeton d&#39;élève utilisé avec le `userId` de quelqu&#39;un d&#39;autre | `USER_MISMATCH` | 400 |
| Jeton manquant/non valide | `UNAUTHORIZED_ACCESS` | 401 |

## Point de terminaison 5 : obtention des enregistrements de badge pour un objet d’apprentissage {#get-users-learning-objects}

| | |
| --- | --- |
| **Objectif** | Pour un utilisateur et un objet d’apprentissage (cours, programme d’apprentissage ou certification), les enregistrements de badge pour cet objet d’apprentissage. Un enregistrement est gagné lorsque `dateAchieved` est présent |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` |
| **Qui peut l&#39;appeler** | **Administrateur uniquement** : pas de portée d’élève ; un jeton d’élève est rejeté indépendamment de `userId` (y compris le sien) |
| **Utilisation prévue** | Rapports de l’administrateur/du responsable (« Cette personne a-t-elle obtenu le badge pour ce cours ? »), et non pas libre-service de l’élève |
| **Retours** | Liste des enregistrements [UserBadge](#userbadge-fields) lorsque des résultats correspondants sont disponibles ; aucun enregistrement correspondant n&#39;est une erreur |
| **`include`** | ✅ Mêmes relations que les points de terminaison 3 et 4 |
| **`ids`** | ❌ non pris en charge : il s&#39;agit d&#39;une liste étendue par utilisateur + objet d&#39;apprentissage, et non d&#39;un point de terminaison de recherche par id |

### Paramètres du chemin d’accès

| Paramètre | Type | Obligatoire | Notes |
| --- | --- | --- | --- |
| `userId` | chaîne | Oui | Utilisateur dont vous souhaitez obtenir le ou les badges |
| `loId` | chaîne | Oui | L&#39;ID d&#39;objet d&#39;apprentissage **avec son préfixe de type** : `course:77341`, `learningProgram:<id>` ou `certification:<id>`. Un identifiant sans préfixe, ou un identifiant `jobAid:`, est rejeté avec HTTP 400 |

### Paramètres de requête

| Paramètre | Type | Obligatoire | Par défaut | Notes |
| --- | --- | --- | --- | --- |
| `include` | chaîne | Non | — | Mêmes relations que les points de terminaison 3 et 4 |
| `page[limit]` | entier | Non | `10` | Utilisez 10 avec `include` (valeur maximale lorsque `include` est utilisé). Les pages plus grandes peuvent être acceptées sans `include` |
| `page[cursor]` | chaîne | Non | — | Curseur de continuation de la réponse précédente |
| `sort` | chaîne | Non | `dateAchieved` | `dateAchieved`, `-dateAchieved` |

### Exemple de requête

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge
Authorization: Bearer <admin-token>
```

### Réponse

Les enregistrements UserBadge correspondent à l’utilisateur spécifié et à l’objet d’apprentissage. Ne partez pas du principe qu’un résultat nul a été atteint ou qu’une limite universelle d’un prix a été atteinte.

**Aucun enregistrement correspondant → HTTP 400, pas de liste vide.** Lorsque l&#39;utilisateur existe et que l&#39;ID d&#39;objet d&#39;apprentissage est valide, mais qu&#39;il n&#39;existe aucun enregistrement correspondant, l&#39;API renvoie HTTP 400 avec le message « Aucun badge utilisateur n&#39;existe pour la combinaison d&#39;utilisateur et d&#39;objet d&#39;apprentissage donnée ». Cela se produit lorsque l’utilisateur n’est pas inscrit à l’objet d’apprentissage, lorsque l’instance à laquelle l’utilisateur est inscrit n’est associée à aucun badge ou lorsque l’utilisateur a terminé l’objet d’apprentissage sans recevoir le badge. Un ID d&#39;objet d&#39;apprentissage mal saisi ayant le même aspect, vérifiez d&#39;abord le format de l&#39;ID.

**Une inscription incomplète renvoie HTTP 200.** Lorsque l&#39;utilisateur est inscrit dans une instance qui a un badge mais qui ne l&#39;a pas terminé, l&#39;API renvoie un enregistrement sans valeur `dateAchieved`. Traiter un enregistrement comme gagné uniquement lorsque `dateAchieved` est présent.

### Résolution d’une erreur de requête

1. Vérifiez les détails de l&#39;erreur et suivez les étapes correspondantes sous [Réponses aux erreurs](#error-responses). Confirmez l&#39;ID de jeton, de région, d&#39;utilisateur et d&#39;enregistrement, et confirmez que `loId` porte son préfixe de type (par exemple `course:77341`).
2. Demandez à l’administrateur d’intégration de confirmer l’accès en lecture de l’administrateur et à l’administrateur de confirmer l’élève et l’objet d’apprentissage.
3. Demandez à l’auteur de vérifier le badge joint à l’instance prévue et les exigences d’achèvement lorsqu’aucune attribution n’est renvoyée.

### Erreurs possibles

| Scénario | Résultat |
| --- | --- |
| Jeton d’élève ou jeton d’administrateur non valide/expiré | La demande est rejetée ; voir [Problème de jeton d’accès ou de connexion](#access-token-or-sign-in-problem-unauthorized_access-http-401) |
| `loId` sans préfixe de type ou identifiant `jobAid:` | HTTP 400 « Aucun badge utilisateur n&#39;existe pour la combinaison utilisateur/objet d&#39;apprentissage donnée » |
| Objet d’apprentissage valide, mais l’utilisateur n’a pas d’inscription correspondante avec un badge (non inscrit, pas de badge sur l’instance ou terminé sans allocation) | HTTP 400 avec le même message |
| Objet d’apprentissage valide, utilisateur inscrit dans une instance avec un badge, mais pas terminé | HTTP 200 avec un enregistrement qui n&#39;a pas de `dateAchieved` |
| `userId` inconnu | HTTP 400 « ID utilisateur non valide » |
| `userId` ne correspond pas à l&#39;utilisateur propriétaire de l&#39;enregistrement d&#39;attribution | `INCORRECT_FIELD_VALUE` ou `USER_MISMATCH`, HTTP 400 |

## Pourquoi il n’y a pas de POST/PATCH pour les badges

Les cinq points de terminaison sont **en lecture seule (GET)**. Il n’existe aucun moyen documenté publiquement, via cette API, de :

- créer un badge ;
- mettre à jour le nom, l’illustration ou l’état d’un badge ;
- attacher un badge à un cours/programme/certification/niveau de compétence ;
- délivrer manuellement un badge à un élève.

Gérez les définitions de badge dans **Badges** (volet gauche de l’interface utilisateur d’administration) et joignez le badge dans les paramètres de cours, de programme d’apprentissage, de certification ou de niveau de compétence appropriés. Utilisez les cinq API de lecture pour récupérer les définitions de badge et les récompenses obtenues.

Par conséquent, il n’y a pas de charge utile de demande, pas d’exemple de charge utile JSON et pas de champs de charge utile obligatoires à documenter. Si votre intégration a besoin d’un badge pour exister, être jointe et remportée, configurez-le dans l’interface utilisateur d’administration ALM. La tâche de l’API est strictement de **lire** le catalogue de badges et les badges acquis par chaque élève pour les systèmes externes (intégrations LMS, systèmes de RH, portails personnalisés, création de rapports, etc.).

## Portée de l’administrateur et portée de l’élève : ce qui est réellement différent

La famille d&#39;API Badge ne modifie **pas** les attributs par rôle : les jetons d&#39;élève et d&#39;administrateur voient les mêmes champs sur `badge` et `userBadge`. Les différences sont les suivantes : **données** que vous pouvez demander et **états de badge** renvoyés.

| Aspect | Jeton de l’élève | Jeton d’administration |
| --- | --- | --- |
| `GET /badges`, `GET /badges/{id}` | Badges `Active` et `Retired` uniquement | Chaque badge, y compris `Deleted` |
| `GET /users/{userId}/userBadges(/{id})` | Uniquement lorsque `userId` = ID de l&#39;appelant | Tout `userId` dans le compte |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | Absolument inaccessible | Accès complet, tout utilisateur |
| États du cycle de vie du badge visibles dans `/badges` | Limité à `Active` / `Retired` | Non filtré par état |

**En pratique :**

- **Fonctionnalités destinées aux élèves** (page personnelle « Mes badges », flux « partager mes informations d’identification ») : points de terminaison 1 à 4 avec un jeton d’élève, `userId` = soi.
- **Fonctionnalités destinées aux administrateurs/responsables** (audits de badges à l’échelle de l’organisation, achèvement des cours + rapports de badges, exportation en bloc pour une migration LMS) : les cinq points de terminaison avec un jeton d’administration.

## Notes d’utilisation importantes

1. **« Introuvable » est renvoyé sous la forme HTTP 400 et non 404.**
Les enregistrements badge/utilisateur/userBadge manquants retournent généralement `400 Bad Request` avec `code: "OBJECT_DOESNT_EXIST"` lorsqu&#39;ils sont fournis par l&#39;API. Inspect affiche le statut réel et les diagnostics de métadonnées disponibles `code`, `title`, `source.info`, au lieu d&#39;utiliser un champ `error` plat. Un `400` peut également signifier une entrée mal formée ou une incompatibilité d&#39;accès élève/utilisateur. `401` indique un échec d&#39;authentification ou d&#39;autorisation, y compris un jeton qui ne dispose pas des autorisations requises ; d&#39;autres états peuvent également se produire, y compris des réponses d&#39;échec de service ; ne déduisez pas leur origine à partir du seul état. Voir [Réponses d&#39;erreur](#error-responses).

2. **Le retrait d’un badge ne le masque pas pour l’API.**
Un badge Retiré apparaît toujours dans `GET /badges` (jetons d’administrateur et d’élève) avec `state: "Retired"`. Pour afficher uniquement les badges actuellement disponibles, filtrez vous-même `state == "Active"`.

3. **Le badge déjà acquis par un élève n&#39;est pas affecté par une retraite ultérieure.**
Si le badge X est retiré après qu&#39;un élève l&#39;a acquis, son enregistrement `userBadge` continue de se résoudre normalement : même URL d&#39;assertion, même image. Le retrait est uniquement prospectif ; il ne supprime pas les récompenses gagnées de l’API.

4. **États du badge et qui les voit.**
Un badge est `Active`, `Retired` ou `Deleted`. Pour les jetons **d’élève**, `GET /badges`, le filtre `ids` et `GET /badges/{id}` retournent tous uniquement des badges `Active` et `Retired` ; un badge `Deleted` est omis dans les résultats de liste/lot réussis, tandis que la recherche avec un seul ID retourne HTTP 400 lorsque la définition demandée n’est pas disponible. Les jetons **d’administration** ne sont pas filtrés. Gérez donc `Deleted` dans les intégrations d’administration et ne traitez pas « not `Retired` » comme « sûrs » et actifs ».

5. **`modelType`a seulement deux valeurs : `learningObject` ou `skillLevel`.**
Jamais `course`, `certification` ou `learningProgram` directement — les trois sont réduits à `learningObject`. Pour savoir lequel, `include=model` et lire l&#39;objet résolu `loType`.

6. **Les jetons d’élève sont verrouillés sur leur propre `userId`.**
Tout autre ID utilisateur, même valide, est rejeté, généralement avec `USER_MISMATCH`. Il s’agit d’une vérification stricte par demande qui empêche un élève de lire l’historique des badges d’un autre.

7. **`/badges`et `/badges/{id}` n&#39;ont pas de paramètre `include`.**
Seuls les trois points de terminaison `userBadge` prennent en charge `include`. Pour obtenir le nom/l&#39;image d&#39;un badge avec un `userBadge`, utilisez `include=badge` sur l&#39;appel `userBadge`.

8. **Chaque tracé `include` est limité à 7 segments séparés par des points.**
La limite s&#39;applique par chemin séparé par des virgules (par exemple, `model.skill.levels` = 3 segments), et non à la valeur `include` entière. La procédure pas à pas comprend des chaînes à quatre segments utiles. Validez chaque segment par rapport aux restrictions réelles du modèle et du point de terminaison ; ne déduisez pas de chemins valides à partir de la profondeur maximale seule. Un problème lors du chargement d&#39;une ressource incluse peut laisser `included` incomplet sans erreur. Comparez donc les liens avec `included`.

9. **Commencer par `page[limit]=10`.**
Certaines demandes de liste de badges d&#39;utilisateur peuvent accepter des pages plus grandes lorsque `include` est omis ; l&#39;ajout de `include` limite la page à 10. Vérifiez le point de terminaison dans la référence de l’API Swagger avant d’augmenter la taille de la page. Conserver les lots d’identifiants à 10. Utilisez la pagination décalée pour les listes de badges des élèves et les curseurs renvoyés pour les listes de badges des administrateurs. Les listes des administrateurs ignorent `page[offset]` et traitent un curseur qui n&#39;est pas un nombre comme le début de la liste. Une page complète peut être suivie d’une page finale vide. Pour la synchronisation planifiée, lancez une nouvelle analyse et mettez à jour les enregistrements avec l&#39;ID `userBadge`. Un curseur enregistré n’est pas un point de départ garanti pour une synchronisation ultérieure.

10. **`ids`reste une limite de lot distincte de 10.**
Échec de la transmission de 25 identifiants en un seul appel ; lot par groupes de 10.

11. **`expiryDate`et `assertionUrl` sont facultatifs.**
Traitez `expiryDate` comme facultatif et ne déduisez pas une stratégie d&#39;expiration à partir d&#39;une valeur absente. Vérifiez que `assertionUrl` est présent avant de l&#39;utiliser.

12. **Les limites de taux d’élèves sont publiées par opération.**
La référence API répertorie 15, 20, 21 et 15 demandes par minute pour les quatre opérations accessibles aux élèves (voir [Limites de taux](#rate-limits)). Elle ne publie pas de limite pour le rôle d&#39;administrateur. Pour les tâches de synchronisation qui effectuent une boucle sur de nombreux utilisateurs, ajoutez une stimulation délibérée et traitez les réponses de limitation comme un signal pour ralentir, et non pour réessayer immédiatement. Confirmez les limites de votre compte avec l’assistance ALM : les seuils peuvent changer.

13. **Les noms de badge ne sont pas localisés.**
Un seul `name` est renvoyé — pas de tableau par langue, contrairement aux cours/programmes/certifications (qui exposent `localizedMetadata`). Dans les organisations multilingues, le nom du badge est renvoyé dans une seule langue (généralement la langue par défaut du compte), et non par langue d’élève.

14. **Chaque région ALM est un système entièrement distinct.**
Les hôtes commerciaux/américains, européens et APAC ne partagent aucune donnée : un jeton, un ID utilisateur ou un badge d’une région ne signifie rien pour une autre. Appelez toujours l’hôte régional sur lequel réside votre compte.

15. **Le point de terminaison 5 signale l&#39;erreur « aucun enregistrement correspondant ».**
Contrairement aux points de terminaison 3 et 4, un utilisateur sans enregistrement de badge correspondant pour l&#39;objet d&#39;apprentissage demandé reçoit HTTP 400, et non une liste vide. Un utilisateur avec une inscription incomplète sur une instance qui a un badge reçoit HTTP 200 et un enregistrement sans `dateAchieved` (voir [Point de terminaison 5](#get-users-learning-objects)).

## Comparaison des résultats de l’interface utilisateur et de l’API

| Comportement de l’interface utilisateur | Comportement de l’API | Implication |
| --- | --- | --- |
| Paramètre **Badge** sur une instance de cours ou de programme d&#39;apprentissage | Aucun booléen équivalent. Un badge configuré apparaît uniquement en tant que présence (ou absence) de la relation `badge` sur l&#39;instance de l&#39;objet d&#39;apprentissage | Pour savoir si cette instance possède un badge, vérifiez si la relation est résolue, et non pour un indicateur |
| Les affichages des élèves affichent les **badges non gagnés** grisés (téléchargement désactivé) | `userBadges` peut renvoyer des enregistrements pour les badges que l&#39;élève n&#39;a **pas encore acquis** (inscription en cours sur une instance qui a un badge ou niveau de compétence qui a un badge). Ces enregistrements n&#39;ont pas de valeur `dateAchieved` | Traiter un enregistrement avec `dateAchieved` comme acquis. Pour créer une grille verrouillée, déterminez quels badges existent et sont associés au contenu auquel l&#39;élève est inscrit ou auquel il a droit, puis comparez-les avec leur client `userBadges` |
| Les élèves peuvent **télécharger en bloc** les badges gagnés | Ces cinq points de terminaison ne documentent pas une opération de téléchargement massif d’images bakées ou de PDF. `assertionUrl` identifie l’assertion JSON ; le badge inclus `imageUrl` est une illustration de définition, pas nécessairement une image bakée spécifique à l’élève | Énumérez `userBadges` pour collecter les métadonnées/assertions d&#39;attribution. Utilisez le workflow de téléchargement de l’interface utilisateur pris en charge ou une fonctionnalité d’exportation documentée séparément pour les images/PDF bakés. La récupération de l’assertion JSON ne reproduit pas ces téléchargements |
| Image de badge chargée dans l’interface utilisateur d’administration | Un seul `imageUrl` résolu est renvoyé | Vous ne pouvez pas déduire le type de fichier chargé à l’origine |
| Un badge de niveau de compétence est configuré **par niveau** par un administrateur | `skillLevel` ne dit pas explicitement « pas de badge » — la relation `badge` ne se résoudra tout simplement pas | Ne pensez pas que chaque niveau de compétence possède un badge uniquement parce que les compétences sont activées |

## Création d’expériences de badge

1. **Synchronisation nocturne HRIS/LMS du portefeuille de badges complet d’un élève**
   - Point de terminaison : `GET /users/{userId}/userBadges?include=badge&sort=-dateAchieved`
   - Démarrer une nouvelle séquence de demande à chaque exécution planifiée. Le point de terminaison 3 de l’élève utilise la pagination décalée publiée ; le point de terminaison 3 de l’administrateur utilise les curseurs renvoyés uniquement dans cette exécution, en conservant le même utilisateur, les mêmes filtres et le même tri.
   - Ajoutez ou mettez à jour des enregistrements et supprimez les doublons avec l&#39;identifiant `userBadge`, puis vérifiez que le résultat contient les enregistrements dont votre intégration a besoin. Le curseur d&#39;une exécution précédente n&#39;est pas un point de contrôle incrémentiel garanti ni un flux de modification ; ne promettez pas qu&#39;il récupère uniquement les récompenses nouvelles ou mises à jour.
   - Écrivez le nom du badge + l’image + la date de réalisation dans le système externe talent/RH sans une deuxième recherche des détails du badge.

2. **Page « mur de réussite » à l’échelle de l’organisation pour un portail intranet**
   - Point de terminaison : `GET /badges?sort=name&page[limit]=10`, en boucle sur toutes les pages.
   - Crée un catalogue statique et consultable de chaque badge proposé, utile pour une page d’intégration « voici ce que vous pouvez gagner », actualisée selon un calendrier.

3. **Audit d&#39;intégrité du catalogue de badges**
   - Point de terminaison : `GET /badges` (administrateur), liste complète extraite périodiquement.
   - Marquer les badges dans l&#39;état `Retired` ou `Deleted` afin que L&amp;D dispose d&#39;une liste en cours d&#39;exécution à vérifier pour la réintégration ou le nettoyage, une vérification croisée indiquant quels élèves actifs sont toujours inscrits à leur cours/programme lié.

4. **Rapport d’achèvement + gestionnaire de badges par cours**
   - Point de terminaison : `GET /users/{userId}/learningObjects/{loId}/userBadges` (administrateur), par rapport direct pour un ID de cours donné avec son préfixe de type (par exemple `course:77341`).
   - Crée un tableau « cours terminé » par rapport à « terminé et obtenu le badge ». Traitez la réponse HTTP 400 « aucun badge » comme « aucun enregistrement de badge correspondant » et un enregistrement sans `dateAchieved` comme « en cours, non acquis ». Le fait qu&#39;un badge ajouté une fois que certains élèves ont terminé leur est attribué dépend du comportement de votre compte. Veuillez donc confirmer avec un élève du test.

5. Page **Vérifier ces informations d&#39;identification basée sur le consentement**
   - Recherche côté serveur autorisée : `GET /users/{userId}/userBadges/{id}?include=badge,learner`. `include=learner` récupère l&#39;utilisateur associé lorsqu&#39;un nom d&#39;élève consenti est nécessaire ; `include=badge` seul ne le fournit pas.
   - Chaque appel ALM nécessite toujours un jeton OAuth valide : un jeton d’élève est limité à son propre `userId` ; toute recherche administrative autorisée utilise un jeton de portée appropriée détenu uniquement sur un serveur principal approuvé. Conservez les jetons au porteur et les secrets des clients hors des pages publiques, du code de navigateur, des URL et des journaux.
   - Authentifiez la personne qui initie le partage et vérifiez son autorité pour partager cette allocation spécifique. Liez chaque partage à un élève/une récompense autorisé à l’aide d’une référence de partage inestimable ; n’exposez pas un proxy illimité qui accepte des paires `userId`/badge-id arbitraires sous un jeton d’administration.
   - Obtenez le consentement explicite de l’élève pour les informations exactes divulguées. Retournez uniquement une payload d’affichage approuvée, telle que le nom accepté, l’illustration du badge et la date d’accomplissement ; ne transférez jamais l’objet d’élève inclus complet, ni l’e-mail de publication, les champs personnalisés, les identifiants internes ou une URL d’assertion potentiellement identifiant par défaut. Prenez en charge l’expiration/la révocation du partage et évitez de conserver les données publiques/mises en cache après le retrait du partage.
   - Traiter une page de vérification publique comme un workflow d’application autorisé séparément, et non comme un point de terminaison ALM anonyme. Les API des élèves ne doivent pas être réutilisées en tant que flux d’utilisateurs anonymes/partagés ; confirmez que l’utilisation prévue de la vérification externe répond aux exigences d’utilisation et de confidentialité prises en charge par ALM. Validez l’émetteur et la validité actuelle des informations d’identification via le processus de vérification pris en charge par l’émetteur/le fournisseur ; l’affichage d’une illustration ou d’une URL d’assertion seule ne constitue pas une vérification indépendante.

## Connecter les badges aux données d’apprentissage

1. **Page de maîtrise totale des compétences**
   - Combinez `GET /users/{userId}/userBadges?include=model,model.skill,model.skill.levels` (badge au niveau de compétence actuel, sa compétence, chaque niveau de cette compétence) avec `GET /users/{userId}/userSkills` (progression actuelle/crédits).
   - Permet d’imprimer une page : « votre niveau actuel, le badge que vous détenez pour celui-ci et l’aspect du niveau suivant ».

2. **Aperçu du badge de cours avant l&#39;inscription, puis confirmation après**
   - **Avant l&#39;inscription :** utilisez la relation `badge` propre à l&#39;instance de cours (via les points d&#39;entrée de détails de cours/programme, en dehors de la portée de ce guide) pour afficher « Terminer ceci pour gagner : [nom/image de badge] ».
   - **Après l&#39;exécution :** utilisez `GET /users/{userId}/learningObjects/{loId}/userBadges` (administrateur, tableau de bord du responsable ; `loId` avec son préfixe de type) ou `GET /users/{userId}/userBadges` (page de l&#39;élève) pour confirmer l&#39;attribution.
   - Ce modèle en deux étapes (relation d’apprentissage avant l’achèvement, `userBadges` après l’achèvement) est le flux standard « vous allez gagner ceci » → « vous avez gagné cela ».

3. **Tableau des scores des meilleurs élèves à l’échelle de l’organisation**
   - En tant qu&#39;administrateur, lisez `GET /users/{userId}/userBadges` dans un groupe d&#39;utilisateurs et collectez tous les identifiants de badge distincts.
   - Résolvez les noms/images via `GET /badges?ids=<up to 10 ids>` par lots au lieu d&#39;une recherche par badge, ce qui réduit un problème d&#39;appel réseau à une poignée d&#39;appels.

4. **Exportation combinée d’informations d’identification de certificat et de badge**
   - Pour les objets d’apprentissage de type certification, associez le badge obtenu (`userBadges`, `modelType = learningObject`, `model` correspondant à la certification) aux propres données d’achèvement/d’inscription de la certification (en dehors de la portée de ce guide).
   - Crée un PDF ou une page web affichant à la fois le certificat d’achèvement et le badge, ce qui est utile pour les packages de conformité/audit.

5. **Transfert de la vérification externe**
   - Extraire `GET /users/{userId}/userBadges?include=badge`.
   - Pour tout badge inclus avec une valeur `externalBadgeProvider` non nulle, proposez à l’élève un lien vers les informations d’identification hébergées en externe, en utilisant le format d’URL documenté par ce fournisseur, en plus de l’élément `assertionUrl` de `userBadge`. Ne créez pas d&#39;URL de fournisseur à partir de `externalBadgeId`, sauf si le fournisseur documente ce modèle.
   - Ce chemin s’applique aux badges liés à un service de badges externe. Un badge qu&#39;un élève partage avec un sac à dos Badgr n&#39;a pas de valeur `externalBadgeProvider`. Ne vous attendez donc pas à en avoir un pour lui.
   - Permet aux élèves d’accéder aux informations d’identification hébergées en externe et vérifiables de manière indépendante (par exemple, pour LinkedIn).

## Résolution des problèmes courants

| Symptôme | Cause probable / action |
| --- | --- |
| **400** obtenu là où vous en attendiez **404** | Commun à cette famille d&#39;API ([Caveat 1](#important-usage-notes)). Inspect affiche le statut réel plus les diagnostics de métadonnées disponibles `code`, `title`, `source.info`. Ne supposez pas que chaque réponse comporte des champs `error`/`detail` plats |
| Jeton d&#39;élève rejeté pour un `userId` dont vous êtes sûr qu&#39;il est correct | Vous transmettez probablement un ID d’utilisateur différent — les jetons d’élève sont limités à leur propre ID sur chaque point d’entrée `userBadges` |
| Échec du jeton d&#39;élève sur `/users/{userId}/learningObjects/{loId}/userBadges` même avec son propre ID | Attendu : ce point de terminaison n’a pas la portée d’élève ; utilisez un jeton d’administration |
| Le point de terminaison 5 renvoie 400 « Aucun badge utilisateur n’existe... » | Vérifiez que `loId` a son préfixe de type (`course:`, `learningProgram:`, `certification:`). Si le format est correct, l’utilisateur n’a aucun enregistrement correspondant : il n’est pas inscrit à cet objet d’apprentissage, l’instance inscrite n’a pas de badge ou il l’a terminé sans recevoir le badge |
| Échec de la demande `ids` | Vous transmettez plus de 10 identifiants |
| Échec de `include` avec une erreur de chemin d&#39;accès | Vérifier la relation orthographe/casse ; confirmer qu’aucun tracé en pointillé ne dépasse 7 segments |
| Un badge retiré apparaît toujours partout | Attendu — le retrait ne le supprime pas de `/badges` ou des élèves qui l&#39;ont gagné ; filtrer côté client `state` |
| Un badge supprimé est manquant pour un jeton d’élève | Attendu — les appels de l&#39;élève ne retournent que `Active` et `Retired` badges |
| Un badge que l’élève n’a pas gagné apparaît dans `userBadges` | Attendu pour une inscription en cours sur une instance qui a un badge et pour un niveau de compétence qui a un badge. L&#39;enregistrement n&#39;a pas de valeur `dateAchieved`. Filtrer sur `dateAchieved` pour répertorier uniquement les badges gagnés |
| Le cours/programme/certification terminé ne produit pas de `userBadge` | Dans l’interface utilisateur d’administration, confirmez qu’un badge est joint à cette instance spécifique et s’il l’a été avant ou après la fin des activités de l’élève. L’attribution à des utilisateurs ayant terminé plus tôt dépend du comportement de votre compte ; confirmez auprès d’un élève du test |
| Ralentissement du débit/de la limitation des recherches de badges dans une boucle | La référence API affiche 15 à 21 demandes par minute pour les opérations de l’élève et la limite appliquée peut différer (voir la note sur les limites de demande en haut de ce guide). Respectez `Retry-After` sur HTTP 429, ajoutez une réduction et un rythme, et confirmez les limites de votre compte avec la prise en charge ALM |
| Nom du badge dans la mauvaise langue (paramètres régionaux multiples) | Attendu — le nom de badge est une chaîne unique non localisée |
| La demande renvoie « introuvable » ou est vide de manière inattendue | Confirmez que l’hôte (section 3) et le jeton correspondent à la région de votre compte. |

## FAQ

**Q : Puis-je créer ou mettre à jour un badge via l’API ?**
Non. La création, la modification, le retrait et l’association à un cours/programme/certification/niveau de compétence sont uniquement disponibles dans l’interface utilisateur d’administration. L’API est en lecture seule ; il n’existe aucun format de charge utile.

**Q : Un élève peut-il voir les badges d’un autre élève via cette API ?**
Pas avec un jeton de portée d’élève : il est limité à son propre ID utilisateur sur chaque point d’entrée par utilisateur. Les badges d’un autre utilisateur nécessitent un jeton de portée administrateur.

**Q : Pourquoi `GET /badges/{id}` ne prend-il pas en charge `include` ?**
La ressource badge n’a pas de relations : il s’agit d’un objet de définition plate. Seul `userBadge` a des relations (`badge`, `learner`, `model`).

**Q : `userBadges` renvoie-t-il uniquement les badges gagnés par un élève ?**
Non. Il peut également renvoyer des enregistrements pour les badges que l’élève n’a pas encore acquis : une inscription en cours sur une instance qui a un badge ou un niveau de compétence qui a un badge. Ces enregistrements n&#39;ont pas de valeur `dateAchieved`. Traiter un enregistrement comme gagné uniquement lorsque `dateAchieved` est présent.

**Q : Comment savoir si un `userBadge` a été obtenu via un cours ou un niveau de compétence ?**
Cochez `modelType` : `"learningObject"` couvre les cours, les programmes d&#39;apprentissage et les certifications (utilisez `include=model` et lisez `loType` pour savoir lequel). `"skillLevel"` signifie qu&#39;il a été obtenu en atteignant un niveau de compétence dans une compétence.

**Q : Est-ce que le retrait d&#39;un badge l&#39;enlève aux personnes qui l&#39;ont déjà gagné ?**
Non. Le retrait n&#39;affecte que sa possibilité d&#39;être nouvellement attaché. Les détenteurs existants ne changent rien.

**Q : que signifie « badge externe » et ai-je besoin de quelque chose de spécial pour le lire via l’API ?**
Il fait référence à un badge qui est lié à un service externe d&#39;émission de badges (le connecteur Credly dans la présente mise en œuvre). Aucun appel spécial n&#39;est nécessaire : si un badge est lié en externe, `externalBadgeId` / `externalBadgeProvider` sont renseignés sur le même objet badge. Le partage d’un badge gagné avec un sac à dos Badgr est une fonctionnalité distincte et ne les remplit pas.

**Q : Quel est le nombre maximal de badges/userBadges que je peux récupérer en un appel ?**
Utilisez un format de page de 10 pour le transfert et au maximum 10 valeurs dans un lot `ids`. Certaines demandes de liste acceptent jusqu&#39;à 100 enregistrements sans `include` ; toute demande avec `include` est limitée à 10. Vérifiez toute optimisation de page plus grande sur le point de terminaison cible plutôt que de supposer qu’elle s’applique à toute la famille.

**Q : J’ai un 401 — qu’est-ce que cela signifie ici, par rapport à un 400 ?**
401 indique un échec d’authentification ou d’autorisation (jetons manquants, non valides ou de portée insuffisante). Les enregistrements manquants et les entrées non valides utilisent 400 ; les incohérences entre l’élève et l’utilisateur utilisent également 400 et les échecs de passerelle peuvent utiliser d’autres états. Inspect affiche l&#39;état et les champs réellement renvoyés plutôt que d&#39;assumer une structure de réponse `{error, detail}` plate ou un code pour chaque erreur ; voir [Réponses à l&#39;erreur](#error-responses).

**Q : Puis-je obtenir une liste « verrouillée » des badges qu’un élève n’a pas encore gagnés, directement à partir de l’API ?**
Pas directement. `userBadges` renvoie uniquement les badges gagnés. Identifiez les badges existants et associés au contenu avec lequel l’élève est engagé, puis différenciez-les de leur liste `userBadges` réelle.

**Q : Puis-je essayer ces points de terminaison sans écrire de code au préalable ?**
Oui, chaque point de terminaison se trouve sous la balise `badge` sur les pages de référence des API interactives d&#39;ALM (section 3), une par zone géographique. Authentifiez-vous et recevez des demandes en direct de votre navigateur.

**Q : Mon compte se trouve sur l’instance EU ou APAC : est-ce que quelque chose change ?**
Non. Les points de terminaison, les paramètres, les champs et le comportement sont identiques dans toutes les régions. Seules la page hôte et la page de référence régionale changent. Les zones géographiques sont des copies entièrement indépendantes du même système, de sorte que les jetons et les ID de l’un ne fonctionneront pas sur l’autre.
