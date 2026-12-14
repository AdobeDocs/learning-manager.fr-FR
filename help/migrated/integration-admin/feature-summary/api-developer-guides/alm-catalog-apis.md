---
title: API du catalogue Adobe Learning Manager - Guide du développeur
description: Aidez les élèves à découvrir un apprentissage pertinent et connectez vos applications aux catalogues et au contenu ALM.
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# API du catalogue Adobe Learning Manager

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Réponses et limites applicables à chaque opération dans ce guide**

* **Format d&#39;erreur.** Une réponse d&#39;erreur d&#39;API contient l&#39;état HTTP, un `title` en anglais et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement pour les erreurs « l&#39;objet n&#39;existe pas ». Correspond à l&#39;état et à `title`.
* **Défaillances inattendues.** Une défaillance inattendue côté serveur renvoie HTTP 400 avec le titre `Generic Error. Check your input.`
* **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre l&#39;API.
* **Demandes trop nombreuses.** Les taux de demande affichés dans la référence API sont des étiquettes d’information. Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Les opérations qui n&#39;ont pas leur propre taux peuvent partager un budget de requête pour chaque utilisateur et méthode HTTP. Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`, qui ne suit pas le format d&#39;erreur ci-dessus. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

**Noms d&#39;erreur utilisés dans ce guide.** Si ce guide utilise un nom d&#39;erreur en majuscules, recherchez le `title` correspondant dans la réponse. Quelques erreurs n&#39;ont pas de texte en anglais et renvoient le nom en majuscules lui-même comme titre (par exemple `FORBIDDEN`).

| Nom utilisé dans ce guide | `title` dans la réponse |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` (également renvoyé en tant que `code`) |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

Aidez les élèves à trouver le bon apprentissage dans les applications qu&#39;ils utilisent chaque jour. Les API de catalogue Adobe Learning Manager vous permettent d’afficher des catalogues, d’explorer les cours et programmes d’apprentissage disponibles et de connecter du contenu d’apprentissage à votre portail ou à vos applications métier.

Utilisez ce guide pour préparer des catalogues et du contenu, choisir l&#39;accès élève ou administrateur, récupérer des informations connexes avec `include` et résoudre les demandes. Elle couvre sept opérations de catalogue et d’objet d’apprentissage, y compris la requête d’objet d’apprentissage en lecture seule.

**Avant de commencer :** vérifiez que le contenu est publié, que le catalogue est activé et partagé avec le public visé et que votre application dispose des autorisations requises par le point de terminaison.

[Ouvrez la référence API Swagger pour la zone géographique de votre compte](#test-in-the-swagger-api-reference).

## Table des matières

1. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
2. [Ce que représentent les catalogues et les objets d’apprentissage](#what-catalogs-and-learning-objects-represent)
3. [Dépendances de configuration des administrateurs et des auteurs](#admin-and-author-setup-dependencies)
4. [Authentification, zones géographiques et limites d’utilisation publique](#authentication-regions-and-public-use-boundaries)
5. [Demandes, réponses, ID, pagination et limites](#requests-responses-ids-pagination-and-limits)
6. [Champs de ressources et relations](#resource-fields-and-relationships)
7. [Point de terminaison 1 : GET/catalogues](#endpoint-1-get-catalogs)
8. [Point de terminaison 2 : GET /catalogues/{id}](#endpoint-2-get-catalogsid)
9. [Point de terminaison 3 : GET /learningObjects](#endpoint-3-get-learningobjects)
10. [Point de terminaison 4 : GET /learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [Point de terminaison 5 : GET /learningObjects/{id}/relatedLO](#endpoint-5-get-learningobjectsidrelatedlos)
12. [Point de terminaison 6 : GET /learningObjects/isMemberOfVisibleCatalogues](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [Point de terminaison 7 : POST /learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [Résolution des erreurs](#troubleshoot-errors)
15. [Notes d’utilisation importantes](#15-important-usage-notes)
16. [Création de workflows communs](#build-common-workflows)
17. [Résoudre les problèmes et préparer le lancement](#resolve-issues-and-prepare-for-launch)
18. [FAQ](#faq)
19. [Ressources supplémentaires](#additional-resources)

Pour connaître les clés JSON exactes et les étapes d&#39;extension de nettoyage des appels, consultez [Utiliser l&#39;option inclure pour récupérer les informations associées](#use-include-to-retrieve-related-information).

## Référence rapide et matrice des rôles

Tous les chemins ci-dessous sont relatifs à l’hôte régional suivi de **/primeapi/v2**. Les chemins et les noms de paramètres sont sensibles à la casse. Utilisez **/catalogues**, et non /Catalogues, et **/learningObjects/{id}**, en incluant la barre oblique avant l’ID.

| # | Procédé et chemin | Portée de l’élève | Portée de l’administrateur | Objectif | Pagination |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /catalogues | élève:read | admin:read | Définitions de catalogue disponibles dans le contexte de l&#39;appelant | Décalage |
| 2 | GET /catalogues/{id} | élève:read | admin:read | Une définition de catalogue, soumise à la visibilité | Aucune |
| 3 | GET /learningObjects | élève:read | admin:read | Parcourir/interroger les objets d’apprentissage ; les filtres et les données diffèrent selon le rôle | Curseur |
| 4 | GET /learningObjects/{id} | élève:read | admin:read | Un objet d’apprentissage ; comprend les champs autorisés spécifiques au rôle | Aucune |
| 5 | GET /learningObjects/{id}/relatedLO | élève:read | Non prise en charge | Recommendations, les programmes d’apprentissage associés ou les alternatives sources pour l’élève actuel | Limite supérieure N, pas pagination du curseur |
| 6 | GET /learningObjects/isMemberOfVisibleCatalogues | élève:read | Non prise en charge | Vérification de l’appartenance au catalogue par lots de cours uniquement | Aucun ; jusqu’à 10 identifiants demandés |
| 7 | POST /learningObjects/query | élève:read | Non prise en charge | Requête d’élève en lecture seule avec des filtres dans un corps JSON | Curseur |

### Différences entre administrateur et élève

| Préoccupation | Contexte de l’élève | Contexte d’administration |
| --- | --- | --- |
| La perspective de qui ? | L’élève authentifié ; ces chemins d’accès n’acceptent pas un ID utilisateur cible | Inventaire du compte d’administration, pas une perspective arbitraire de l’élève |
| Visibilité du catalogue | Les règles de partage de catalogue et de visibilité des élèves s’appliquent | L’accès administratif est différent ; ne supposez pas que le résultat reproduise la liste du catalogue d’un élève |
| Liste des objets d’apprentissage | Contenu visible par l’élève, contexte d’inscription/de signet personnel et un ensemble plus large de filtres | Liste administrative ; ensemble de filtres publiés plus étroit |
| Relation d’inscription personnelle | Présents dans le modèle de l’élève, le cas échéant | Pas dans le modèle d’objet d’apprentissage d’administrateur |
| durée/creditDuration | Publié dans le modèle de l’élève | Non publié dans le modèle d’objet d’apprentissage d’administrateur |
| authorDetails / analysisLaunchUrl / isAlternateComplete | Champs de modèle réservés aux élèves dans la référence de l’API Swagger | Non publié dans le modèle d’administration |
| adaptiveConfigs | Non publié dans le modèle de l’élève | Champ de modèle réservé à l’administrateur |
| Objets d’apprentissage associés, appartenance à un catalogue visible, requête POST | Pris en charge | Non pris en charge ; utilisez le workflow d’élève correctement autorisé, et non un remplacement d’administrateur présumé |

>[!IMPORTANT]
>
>Les rôles d’interface utilisateur d’un utilisateur, les portées accordées à une application OAuth et le rôle effectif utilisé pour une demande d’API sont liés mais distincts. Un administrateur qui utilise un jeton de contexte d’élève obtient toujours la sémantique d’élève. Ne déduisez pas le contexte d’API effectif uniquement à partir de la personne propriétaire du compte.

## Ce que représentent les catalogues et les objets d’apprentissage

Un **catalogue** est une collection de contenu d&#39;apprentissage gérée administrativement et partagée avec un public. Il ne s’agit pas d’une inscription d’élève ni d’un cours en soi. Un objet d’apprentissage peut appartenir à plusieurs catalogues.

Un **learningObject** est la représentation de ressource publique partagée pour :

| loType public | Terme typique de l’interface utilisateur | Exemple d’ID public |
| --- | --- | --- |
| cours | Cours | course : 77341 |
| learningProgram | Programme d’apprentissage (parcours d’apprentissage) | learningProgram:9102 |
| certification | Certification | certification:2201 |
| de l’assistance à la tâche | Assistance à la tâche | jobAid:8801 |

L’API utilise le nom **learningProgram** pour les programmes d’apprentissage (également appelés parcours d’apprentissage dans certains textes de produits). Ne le remplacez pas par learningPath dans les ID ou les filtres. Ce guide utilise le terme « Programme d’apprentissage » aux mêmes fins.

### Quatre questions qu’il ne faut pas confondre

1. **Abonnement au catalogue :** est-ce qu&#39;un cours d&#39;un catalogue est visible pour cet élève ?
2. **Visibilité LO :** cet appelant peut-il récupérer cet objet d&#39;apprentissage ?
3. **Éligibilité à l&#39;inscription :** cet élève peut-il s&#39;inscrire dans une instance particulière maintenant ?
4. **Consommation/achèvement :** l’élève peut-il lancer des modules et les a-t-il terminés ?

Une réponse positive à la première question n’établit pas les trois autres. La politique de publication/retrait, les conditions préalables, le type d’inscription, les échéances, les places, l’approbation, l’accès payant et la configuration de l’instance peuvent encore avoir de l’importance.

### Ces sept opérations ne configurent pas les catalogues

Utilisez l&#39;application Administrateur ou Auteur, ou une API prise en charge séparément, pour créer et configurer des catalogues et du contenu d&#39;apprentissage. Les sept opérations ici lisent les informations de catalogue/contenu ; `POST /learningObjects/query` exécute une requête et ne crée pas d&#39;objet d&#39;apprentissage.

## Dépendances de configuration des administrateurs et des auteurs

### Configuration minimale pour un catalogue d’élèves authentifié

1. **Créez le contenu d’apprentissage.** Dans l’application d’auteur, créez le cours ou un autre objet d’apprentissage en ajoutant des modules, des noms/descriptions localisés, des compétences, des balises et des paramètres pertinents.
2. **Publish it.** L’enregistrement d’un brouillon n’est pas en cours de publication. Une API d’élève n’est pas un aperçu de création ni une exportation de contenu de brouillon.
3. **Configurer les instances utilisables.** Vérifiez l’état de l’instance, les dates, les échéances, les limites de places, les détails de la session et la politique d’inscription. Un cours publié et une instance ouverte ne sont pas des concepts interchangeables.
4. **Créez ou sélectionnez un catalogue.** Dans l&#39;application d&#39;administration, ouvrez **Catalogues** et sélectionnez/créez le catalogue approprié.
5. **Ajoutez le contenu.** Sous la zone **Contenu** du catalogue, ajoutez les cours, programmes d&#39;apprentissage, certifications ou assistances à la tâche pertinents et enregistrez.
6. **Activez le catalogue.** Sa création et son ajout ne l’activent pas en soi pour les élèves.
7. **Partagez-le avec le public visé.** Utilisez **Partager en interne** et les groupes d&#39;utilisateurs appropriés. Confirmez l&#39;appartenance réelle au groupe de l&#39;élève test, y compris les règles de remplissage des utilisateurs externes.
8. **Vérifiez le catalogue par défaut.** Le catalogue par défaut créé par le compte partage du contenu avec les élèves par défaut. Si l&#39;accès doit être sélectif, vérifiez également cet itinéraire ; limiter uniquement un catalogue personnalisé n&#39;est pas une preuve suffisante que tous les autres accès ont été supprimés.
9. **Testez avec le contexte autorisé de l’élève prévu.** La comparaison d&#39;une vue de l&#39;interface utilisateur d&#39;administration avec une réponse de l&#39;API de l&#39;élève n&#39;est pas un test d&#39;autorisation valide.

### Mappage de dépendance Paramètres-API

| Propriétaire/zone de la configuration | Éléments à vérifier | Effet d’API/conséquence d’intégration |
| --- | --- | --- |
| Administrateur : catalogues | Abonnement au contenu, état Activé/Désactivé, partage | Modifie le catalogue/l&#39;ensemble de contenus détectables ; l&#39;existence du catalogue seule n&#39;est pas une visibilité |
| Administrateur : groupes d’utilisateurs et champs actifs | Abonnement actuel de l’élève au public | Un ID de catalogue correct n’accorde pas l’accès à un élève en dehors du public partagé |
| Administrateur : catalogue par défaut | Sa stratégie de visibilité et le chemin d’accès alternatif qu’elle fournit | Explique pourquoi un cours peut rester accessible en dehors du catalogue personnalisé que vous avez modifié |
| Administrateur : présentation du catalogue | isListable, isInternallySearchable, images, métadonnées localisées | Les indicateurs de présentation/liste/recherche ne sont pas synonymes de la décision d’autorisation complète |
| Auteur : publication/lifecycle | Brouillon et publié ; retrait et republication | Détermine la disponibilité de l’élève et l’actualisation/état des métadonnées renvoyées |
| Administrateur : paramètre **Retirer** | Si les élèves inscrits conservent l’accès au contenu retiré | Ne codez pas en dur pour que chaque objet d’apprentissage retiré soit visible par tout le monde ou invisible pour tout le monde |
| Auteur/Administrateur : type d’inscription | Auto-inscription, approbation du responsable, nomination du responsable, inscription automatique | La visibilité n’autorise pas l’auto-inscription directe |
| Auteur/Administrateur : configuration de l’instance | Échéances d’inscription/d’achèvement, places, heures de session, état de l’instance | Un objet d’apprentissage visible peut ne pas avoir d’instance actuellement inscriptible |
| Auteur : conditions préalables et commande | LO prérequis requis requis ; ordre des sous-LO/modules | Utilisez les objets d’apprentissage prérequis et les champs d’application ; le rendu du contenu ne lève pas les exigences |
| Auteur : métadonnées localisées | Traductions authentiques créées | language et sortLanguage ne translatent pas le contenu manquant |
| Auteur : tags, compétences, crédits | Noms de balise/compétence et affectations de niveau exacts | Génère les filtres et les relations de compétences correspondants ; une balise absente ne peut pas être déduite du titre du cours |
| Administrateur : étiquettes de catalogue | Indique si les étiquettes de catalogue sont affichées (**Paramètres > Général > Afficher les étiquettes de catalogue**) et les étiquettes définies sous **Paramètres > Étiquettes de catalogue** | Les filtres d&#39;étiquette peuvent échouer lorsque l&#39;étiquette n&#39;existe pas ou que les étiquettes ne sont pas utilisées |
| Administrateur/Auteur : critères de recommandation | Produits/rôles/niveaux de recommandation configurés et contenu d’apprentissage approprié | Les filtres de recommandation et le tri par score de recommandation nécessitent la fonctionnalité/les données pertinentes |
| Administrateur : configuration du commerce ; Auteur : price | connecteur/configuration de Commerce et contenu payant/gratuit | Les filtres de prix ne sont utiles que lorsque le contenu commercial est configuré ; ne déduisez pas l’autorisation de paiement de la visibilité |
| Administrateur/Auteur : emplacements de salle de classe | Hiérarchie des emplacements de compte et affectations de session valides | Utilisez des valeurs de filtre de ville/d’emplacement valides ; les ID d’emplacement sont des valeurs hiérarchiques et non du texte arbitraire |
| Auteur/Administrateur : Programmes d’apprentissage | Configuration améliorée/adaptative et objets d’apprentissage constitutifs | Les programmes améliorés sont omis par le paramètre ignoreEnhancedLP par défaut ; le contenu enfant peut nécessiter le traitement du programme d’apprentissage parent ou de la certification |
| Administrateur : partage de catalogue externe | Partage accepté, expiration, plafond d’inscription, configuration du compte de réception | Un catalogue de compte source n’est pas automatiquement utilisable par un élève du compte de réception |
| Auteur/Administrateur : badges | Badge associé à l’instance LO ou au niveau de compétence approprié | instances.badge est la configuration ; les badges gagnés sont un problème userBadges distinct |

### Le partage externe n’est pas un accès anonyme

La documentation du produit public décrit le partage de catalogue entre les comptes ALM : l’administrateur destinataire accepte le partage. Un catalogue est partagé en interne ou en externe, pas les deux, et le catalogue par défaut ne peut pas être partagé en externe. Le partage peut avoir des plafonds d’inscription et une date d’expiration. La propriété, les restrictions de modification et la propagation des mises à jour diffèrent pour le contenu acquis. L’expiration/l’annulation du partage peut retirer des objets d’apprentissage acquis et bloquer de nouvelles inscriptions sans impliquer un comportement identique pour les élèves existants.

Utilisez les ID renvoyés dans le compte dont le jeton effectue la demande. Pour les catalogues acquis, demandez à l’administrateur du compte destinataire de confirmer le partage, l’acceptation et la disponibilité du contenu. Répétez la lecture concernée après un changement de configuration ; les comptes connectés ne peuvent pas être mis à jour exactement au même moment.

### Ce que l’interface utilisateur intégrée de l’élève fait que ces points de terminaison ne font pas

L’interface utilisateur ALM combine des catalogues avec la configuration de la page d’accueil, les données d’inscription, les recommandations, la disponibilité des instances/sessions, le commerce, le branding et d’autres services. Une liste d’API n’est pas une copie sérialisée de la page complète de l’interface utilisateur. Traitez d’abord les incohérences d’interface utilisateur/d’API comme une enquête de configuration/contexte, et non automatiquement comme un bogue d’enregistrement manquant.

## Authentification, zones géographiques et limites d’utilisation publique

Les sept opérations nécessitent un jeton de support OAuth valide. Utilisez l&#39;étendue prise en charge la moins privilégiée : **élève:read** pour les expériences des élèves et **administrateur:read** pour les lectures administratives prises en charge. Le jeton doit être émis pour le compte, l’autorisation de l’application et le déploiement régional corrects.

### Test dans la référence API Swagger

Ouvrez la référence de la région qui héberge votre compte Adobe Learning Manager. Utilisez le même hôte régional pour les demandes d’autorisation et d’API. Si vous ne savez pas quelle région utiliser, demandez à votre administrateur de confirmer la région de connexion de votre compte.

| Région Compte | Référence de l’API Swagger | hôte API |
| --- | --- | --- |
| US | [Ouvrir la référence API Swagger des États-Unis](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| UE | [Ouvrir la référence API EU Swagger](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| APAC | [Ouvrir la référence API APAC Swagger](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| France | [Ouvrir la référence API France Swagger](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** comme spécifié pour le point de terminaison. Sélectionnez **Autoriser** et connectez-vous au compte correspondant. La sélection d’un rôle dans la référence API modifie les points de terminaison affichés ; elle n’accorde pas d’autorisations supplémentaires à votre application.
2. Développez **catalogue** et ouvrez le point d&#39;entrée que vous souhaitez tester. Entrez le chemin d&#39;accès et les valeurs de requête requis. Pour les points de terminaison qui acceptent un corps JSON, collez l’exemple de corps dans le champ du corps de la demande après avoir remplacé les valeurs d’exemple par les détails de votre compte de test.
3. Sélectionnez **Tester !** pour envoyer la demande. Vous pouvez essayer les points de terminaison disponibles pour votre rôle et votre compte. Vérifiez l&#39;**URL de demande**, la valeur **Curl** générée, ainsi que l&#39;état et le corps de la réponse sur la même page. Confirmez que l’URL de demande utilise l’hôte régional de votre compte.
4. Supprimez tous les jetons d’accès et données personnelles de l’URL de demande, de la valeur de boucle ou de la réponse avant de les partager.

`POST /learningObjects/query` récupère les données sans les modifier. Collez le filtre JSON dans le champ de corps et saisissez `include`, les valeurs de tri et de pagination dans les champs de requête.

### Élèves authentifiés, et non flux de catalogue anonyme public

La référence limite explicitement les API d’élève aux workflows impliquant un élève disposant d’une licence complète/inscrit avec un jeton d’utilisateur valide. Ils ne doivent pas être réutilisés tels quels pour les visiteurs anonymes, les utilisateurs non connectés ou les utilisateurs avec accès partagé. Un guide du développeur lisible publiquement ne rend **pas** l&#39;API lisible publiquement sans authentification.

Conservez les jetons d’administration et les secrets des clients OAuth hors du code de navigateur, des offres groupées d’applications mobiles, des URL, des analyses, des captures d’écran et des exemples. Un proxy principal n’autorise pas en lui-même la republication de contenu restreint ou l’utilisation du jeton d’un élève pour des visiteurs sans lien. Confirmez la capacité du produit non connecté pris en charge appropriée avec l’Adobe pour ce cas d’utilisation.

### En-têtes

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour la requête de POST, envoyez également :

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

les demandes de GET n’ont pas de corps de demande. Utilisez la configuration OAuth appropriée à votre application ; la sélection d’Admin dans le sélecteur de rôle de la documentation modifie la référence API affichée, et non les privilèges d’un jeton existant.

## Demandes, réponses, ID, pagination et limites

### Identifiants publics

- Les ID de catalogue sont des chaînes, généralement de type numérique, telles que **123**. Utilisez les ID renvoyés par l’API plutôt que de synthétiser des alias.
- Les ID LO incluent leur préfixe de type public, tel que **course:77341** ou **learningProgram:9102**. Un numéro de base de données vide n&#39;est pas un ID LO public.
- Le type de ressource reste **learningObject** dans les réponses JSON. Ce n&#39;est pas un cours ; le type spécifique est dans **attributes.loType**.
- Les ID d’instance, d’inscription, de niveau de compétence et de ressource LO sont des identifiants distincts. N’en dériver aucun d’un autre ou ne pas passer d’ID d’instance à un point de terminaison LO.
- Traitez chaque ID comme une chaîne et utilisez un générateur d’URL pour coder les valeurs de chemin/requête. Conservez l’ID exact renvoyé par le service.

### Structure de ressources JSON:API-style

Les réponses aux GET/requêtes de catalogue et d&#39;objet d&#39;apprentissage placent les enregistrements sous **données**. Les champs métier scalaires sont sous **attributs** et la liaison de ressources associées est sous **relations**. Les ressources incluses sont normalement placées dans une collection **incluse** de niveau supérieur.

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Il s’agit d’une réponse illustrative détaillée délibérément raccourcie, et non d’une garantie de champ exhaustive. Les listes renvoient un tableau dans les données. Les lectures à enregistrement unique renvoient une ressource lorsqu’elles réussissent. Les attributs/relations facultatifs manquants et les valeurs nulles doivent être traités.

**Exception :** isMemberOfVisibleCatalogues renvoie un objet JSON **ID vers booléen** direct, et non des données/ressources. Ne l&#39;insérez pas dans un décodeur de liste JSON générique :API.

Résoudre les enregistrements inclus par **(type, id)**, et non par la position du tableau ou l&#39;ID uniquement. Une opération include demande des ressources associées et non des colonnes scalaires supplémentaires ; localizedMetadata est un attribut et non une opération include de relation.

### Pagination par point de terminaison

| Point de terminaison | Demande initiale | Continuer | Ne pas présumer |
| --- | --- | --- | --- |
| /catalogues | page\[offset]=0 et page\[limit]=10 | Suivez le lien suivant fourni, le cas échéant ; sinon, avancez offset de la taille de page demandée jusqu’à une page de terminal vide | Prise en charge du curseur ; une page correspond à l’inventaire complet du catalogue |
| GET /learningObjects | Ignorer la page\[curseur] lors de la première demande | Utiliser le curseur/lien suivant renvoyé avec le même rôle, les mêmes filtres, inclusions et le même tri | prise en charge de page\[offset], curseur numérique, instantané stable ou position enregistrée pour une synchronisation ultérieure |
| POST /learningObjects/query | Premier POST sans curseur | Répétez l’opération POST avec les mêmes options de corps et de requête, en ajoutant la page renvoyée\[curseur] | Un lien renvoyé peut être suivi en toute sécurité en tant que GET ; les corps du POST ne sont pas codés dans les liens suivants |
| /relatedLOs | limit=5 par défaut | Pas de continuation de curseur/décalage publiée | Meta.count implique que tous les résultats peuvent être paginés |
| Opérations d’enregistrement unique et d’abonnement | Aucune pagination | Non applicable | L’ajout de paramètres de page étend leur portée |

Une page courte ne signifie pas nécessairement que l’analyse est terminée : la visibilité ou le chargement des ressources peut réduire le nombre d’enregistrements renvoyés. Préférez le curseur/lien suivant. Protégez-vous des curseurs répétés, des ID en double et des boucles infinies. Les curseurs sont spécifiques au contexte de la demande ; ne les divisez pas, ne les modifiez pas et ne les réutilisez pas entre les rôles ou les filtres modifiés.

Pour un inventaire complet planifié, commencez une nouvelle séquence de demande à chaque exécution et ajoutez ou mettez à jour par (type, id). Ces sept opérations n&#39;établissent pas un flux enregistré de modifications ou de flux de suppression. N’enregistrez pas de curseur de fin d’exécution et décrivez la prochaine exécution comme une synchronisation incrémentielle garantie.

### Tailles de page et limites de demandes

| Limite | Paramètre d’intégration de référence/conservateur publié | Notes d’utilisation |
| --- | --- | --- |
| Format de page par défaut | 10 | S’applique lorsque l’option page\[limit] est omise |
| Format de page avec une inclusion non vide | Utiliser au maximum 10 | Une valeur plus élevée est rejetée avec PAGE\_LIMIT\_OVER\_MAX |
| Format de page sans inclure | Le texte de référence de l’API décrit 10 maximum | Les opérations de liste et de requête acceptent également jusqu’à 100 lorsque include est absent ou vide. Traitez-le comme une note d’utilisation et non comme une limite transférable inconditionnelle |
| Lot d’identifiants de catalogue/objet d’apprentissage | Au maximum 10 | Les lectures d’ID explicites utilisent un chemin de recherche d’ID ; la pagination de liste n’est pas un moyen d’augmenter cette limite |
| Lot d’ID d’appartenance | Obligatoire ; 10 identifiants au maximum soumis | Les clés de sortie sont dédupliquées ; la limite compte les ID soumis séparés par des virgules ; les doublons ne justifient donc pas l’envoi d’une demande plus volumineuse |
| Chaque tracé d’inclusion en pointillé | Au maximum 7 segments | La limite est définie par chemin séparé par des virgules |
| sortLanguage | Au maximum 4 valeurs | Les valeurs excédentaires sont rejetées. |
| Expressions avancées de balises/libellés | Voir Requête POST | Au maximum 10 lignes ET et au maximum 20 alternatives OU par ligne |
| Recommandations associées / programmes d’apprentissage | limite par défaut à 5 | L’API limite ces deux modes de résultat à 10 |

Pour les exemples portables, ce guide utilise **page\[limit]=10**. Lorsqu’une opération autorise un format de page de 100, ce format s’applique uniquement lorsque la demande n’inclut pas. Avec include le maximum est 10, et une valeur plus grande renvoie PAGE\_LIMIT\_OVER\_MAX (titre `Page limit exceeded`). Cette règle est intégrée à l’API et ne varie pas en fonction du compte ou de la zone géographique. L’ajout de l’option inclure à une demande de page plus grande précédemment active la rend donc non valide. Ne laissez pas entendre qu’une page de 100 enregistrements permet 100 identifiants.

### Tarifs de demande publiés

Les taux ci-dessous correspondent aux valeurs affichées dans la référence API pour chaque opération et rôle. Il s’agit d’étiquettes d’information, et non des limites appliquées, que Adobe Learning Manager configure et qui peuvent différer selon le compte, l’application ou l’utilisateur (voir la note sur les limites sur demande en haut de ce guide). **tr/min** désigne les demandes par minute ; **tr/min** désigne les demandes par heure. Évaluez votre intégration avec prudence et respectez le protocole HTTP 429.

| Opération | Référence de l’élève | Référence de l’administrateur |
| --- | --- | --- |
| GET /catalogues | 10 tr/min | Aucun taux par opération publié dans cette vue |
| GET /catalogues/{id} | 15 tr/min | Aucun taux par opération publié dans cette vue |
| GET /learningObjects | 70 tr/min | 500 rph |
| GET /learningObjects/{id} | 15 tr/min | 500 rph |
| GET /learningObjects/{id}/relatedLO | 15 tr/min | Non pris en charge |
| GET /learningObjects/isMemberOfVisibleCatalogues | 15 tr/min | Non pris en charge |
| POST /learningObjects/query | 70 tr/min | Non pris en charge |

L’absence d’un numéro publié n’est pas un accès illimité. Les opérations qui n&#39;ont pas de limite propre partagent un budget de requête pour chaque utilisateur et méthode HTTP, de sorte que les appels vers différents points de terminaison qui utilisent la même méthode sont comptabilisés dans la même limite. Respecter la fonction Réessayer après lorsqu’elle est fournie et utiliser l’option Arrière-plan délimité avec variation pour la limitation. Évitez un appel détaillé distinct par enregistrement pour chaque carte lorsque les résultats de la liste et les inclusions ciblées sont suffisants.

### Inclure les chemins et les champs

Les points de terminaison d&#39;objet d&#39;apprentissage acceptent les relations telles que **instances**, **skills.skillLevel.skill**, **auteurs** et **prerequisiteLO**. Une demande détaillée de l&#39;élève peut également utiliser **inscription**. Validez les chemins plus profonds par rapport au modèle de ressource et au rôle actuels associés.

Exemples :

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

Le chemin d&#39;accès **loResources** est marqué comme déconseillé/inaccessible pour les opérations de **liste et de requête POST** LO ; son utilisation, y compris en tant que chemin imbriqué tel que instances.loResources, peut être rejetée. Récupérez plutôt la ressource détaillée/d’instance appropriée et vérifiez que le point de terminaison inclut une référence API. Ne vous engagez pas à ce que la liste de tous les modules de cours soit prise en charge simplement parce qu&#39;une relation de module existe ailleurs dans le graphe.

Les demandes de liste/détail de catalogue publient **aucun paramètre d&#39;inclusion**, même si la liste des champs de catalogue expose une relation de pages. Ne supposez pas qu&#39;une inclusion est acceptée simplement parce qu&#39;elle apparaît dans le modèle de ressource.

Utilisez `fields[learningObject]=loType,localizedMetadata` lorsque vous avez besoin de champs sélectionnés. Vérifiez les noms de champ dans la référence de l’API Swagger et gérez les valeurs supplémentaires ou non disponibles en toute sécurité. La sélection des champs ne modifie pas les autorisations d’accès de l’appelant.

### Utilisation de l’option Inclure pour récupérer les informations associées

> **Remarque :** les exemples utilisent des exemples d&#39;ID et des réponses raccourcies. Remplacez les ID par les valeurs de votre compte. Les champs disponibles et les informations associées dépendent des autorisations de l’appelant et des paramètres du compte.

#### Clés JSON à lire avant d’ajouter une inclusion

| Question | Réponse avec une seule ressource | Réponse de la liste |
| --- | --- | --- |
| Où se trouve la ressource principale ? | **données** | Chaque entrée dans **data\[]** ; data\[0] n&#39;est qu&#39;un exemple, et non le résultat complet |
| De quel type de ressource s&#39;agit-il? | **data.type** | **data\[index].type** |
| Où se trouve son ID ? | **data.id** | **data\[index].id** |
| Où se trouvent les valeurs de champ ordinaires ? | **data.attributes** | **data\[index].attributes** |
| Quel est le lien entre une relation et un autre? | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| Où se trouvent les ressources associées entièrement incluses ? | **inclus\[]** de niveau supérieur | Le même **élément inclus\[]** de niveau supérieur, partagé par tous les enregistrements principaux |
| Où se trouve le nom d’affichage d’un objet d’apprentissage ? | **data.attributes.localizedMetadata\[].name** | **data\[index].attributes.localizedMetadata\[].name** |

Les données d&#39;une relation peuvent être un objet **{type, id}**, un tableau de tels objets ou null/vide. Un objet de liaison type/id n&#39;est pas l&#39;objet associé complet. Ses attributs complets, une fois renvoyés, sont trouvés en faisant correspondre **le type et l&#39;id** dans inclus, et non en utilisant inclus\[0]. Un learningObject utilise des relations telles que les compétences, les instances, les auteurs et les sousLO ; localizedMetadata est un attribut, il ne peut donc pas être développé avec `include`.

#### Commencez par un appel propre, puis développez délibérément

1. Appelez le point de terminaison pris en charge **sans inclure** et confirmez le rôle/compte, le type de données principal, les attributs nécessaires et toute liaison de relation réellement renvoyée.
2. Si la relation souhaitée est absente, ne concluez pas immédiatement qu&#39;il n&#39;existe aucun document connexe. Certaines réponses par défaut/partielles omettent la liaison. Inspect le modèle de ressource dans la référence sous le **même rôle** et confirmez que les publications du point de terminaison incluent.
3. Demandez un nom de relation valide, par exemple include=instances sur un learningObject. Ne modifiez pas les filtres, le tri, la taille de page ni le rôle existants. Utilisez **?include=...** en l&#39;absence de paramètres de requête ; utilisez **\&amp;include=...** lorsqu&#39;une chaîne de requête existe déjà.
4. Lisez `relationships.<name>.data` de la ressource principale. Résolvez chaque liaison par rapport au tableau inclus à plat par la paire **(type,id)**, puis lisez les attributs de la ressource correspondante.
5. Inspect les relations propres à la ressource correspondante ou sa liste de champs. Étendez le chemin d&#39;inclusion d&#39;origine avec un point et le **nom de la relation suivante**, et non son type, son ID ou son nom d&#39;attribut.
6. Répétez cette opération uniquement pour les informations dont vous avez réellement besoin. L’option Inclure la profondeur du chemin est limitée à sept segments ; un chemin valide sur le plan syntaxique ne remplace toujours pas les autorisations, les données non disponibles, les restrictions de point de terminaison ou la configuration de la fonction.

Les exemples répertorient explicitement les tracés parents le long de tracés plus profonds pour plus de lisibilité. Ne vous fiez pas à une commande présumée dans inclus. Une réponse composée plus profonde reste **plate au niveau supérieur inclus** ; ALM n’a pas besoin d’imbriquer l’objet de compétence complet dans l’objet skillLevel complet.

#### Grammaire du chemin d’accès : noms des relations uniquement

| Inclure la valeur | Interprétation |
| --- | --- |
| **instances, auteurs** | Deux relations frères de l’objet d’apprentissage principal |
| **skills.skillLevel.skill** | Suivez les compétences LO, puis learningObjectSkill.skillLevel, puis skillLevel.skill |
| **instances.badge** | Suivre les instances LO, puis la relation de badge de chaque instance |
| **data.relations.instances** | Erreur : les clés de conteneur de réponse JSON ne sont pas des segments de chemin d’accès inclus |
| **instances.attributes.state** | Faux : state est un attribut à lire après la résolution de l’objet associé |
| **included.instances** | Erreur : inclus est un conteneur de réponse, pas une relation |

La virgule signifie « inclure également ce chemin distinct ». Point signifie « continuer le long de cette chaîne de relations ».

#### Ajouter des inclusions sans modifier la demande

Conservez les filtres, le tri et le format de page d&#39;origine lors de l&#39;ajout de `include`. Commencez à la première page lorsque vous modifiez les chemins d’inclusion et conservez les mêmes chemins lors de la lecture des pages restantes.

Pour `POST /learningObjects/query`, ajoutez `include` à l&#39;URL. Conservez la méthode du POST et le corps du filtre JSON inchangés.

#### Données manquantes et non prises en charge :

- Aucune clé incluse sur une réponse propre n&#39;est normale. Aucun lien de relation sur une réponse propre n&#39;est pas une garantie universelle de « pas de relation ».
- Si une relation est explicitement nulle/vide, il se peut qu&#39;aucun enregistrement ne soit associé dans ce contexte. Si un lien valide est présent mais que son objet complet est manquant, traitez-le comme non résolu plutôt que de faire semblant que ses attributs existent.
- Un modèle ayant des relations ne prouve pas en lui-même que **ce point de terminaison/rôle** prend en charge l&#39;inclusion. Vérifiez d&#39;abord la table des paramètres de point de terminaison.
- Ne construisez pas de points d’entrée de suivi en pluralisant les types ou en divisant les ID. Utilisez uniquement des API détaillées documentées séparément pour la famille de ressources renvoyée et le rôle autorisé, ou un lien associé pris en charge. Avant d’envoyer un jeton de support à une URL renvoyée, appliquez votre politique d’origine et d’autorisation approuvée.
- Des noms de relation non valides peuvent produire MODEL\_PATH\_DOESNT\_EXIST ; des chemins trop profonds peuvent produire TOO\_LONG\_MODEL\_PATH. D&#39;autres restrictions de point de terminaison peuvent échouer en tant que BAD\_REQUEST. Champs d’erreur réels d’Inspect plutôt que de supposer que chaque réponse comporte une propriété d’erreur plate.
- Un include permet de réduire une page plus grande autorisée à la limite normale de 10 enregistrements. Commencez par la page\[limit]=10 et conservez une pagination normale. Inclure une collection associée ne prouve pas que chaque enregistrement associé est renvoyé sans ses propres limites.
- Il s’agit de procédures pas à pas en forme de lecture, et non d’une preuve d’apprentissage terminé, d’un diplôme acquis, de l’éligibilité actuelle ou de l’autorisation d’exposer aux données publiquement.

#### Mappage de prise en charge de l’inclusion de l’API de catalogue

| Opération | Inclure les éléments publiés pour | Clean call / première extension | Chemin profond utile ou alternative |
| --- | --- | --- | --- |
| GET /catalogues | Aucun rôle | GET /catalogues?page\[limit]=10 | Lire les attributs de catalogue ; interroger learningObjects avec filter.catalogIds pour le contenu |
| GET /catalogues/{id} | Aucun rôle | GET /catalogues/123 | La relation de pages dans sa liste de champs ne crée pas de paramètre include |
| GET /learningObjects | Élève et administrateur | Ajouter include=skills à une liste autorisée | skills.skillLevel.skill ; instances.badge ; respecter les restrictions de liste |
| GET /learningObjects/{id} | Élève et administrateur | Ajouter include=instances aux détails de l’objet d’apprentissage | instances.badge ; skills.skillLevel.skill |
| GET /learningObjects/{id}/relatedLO | Élève uniquement | Ajouter include=skills à la liste associée | skills.skillLevel.skill, sous réserve de visibilité |
| GET /learningObjects/isMemberOfVisibleCatalogues | Aucun rôle | Requête ID de cours ; mappage booléen direct | Pas de liste de ressources JSON:API et pas de paramètre include |
| POST /learningObjects/query | Élève uniquement | Ajoutez include à l’URL et non au corps du filtre. | skills.skillLevel.skill ; maintien de la méthode et du corps de filtre en continu |

Les **catalogues** et **localizedMetadata** d&#39;un objet d&#39;apprentissage sont des attributs, et non des relations à inclure. N&#39;envoyez pas include=catalogues ou include=localizedMetadata pour demander des définitions/traductions de catalogue. Lisez attributes.localizedMetadata et utilisez la lecture de catalogue documentée séparément lorsque des définitions de catalogue sont nécessaires. Le point de terminaison doit prendre en charge l&#39;inclusion même si son modèle contient certaines relations.

#### Exemple de catalogue A : nettoyage de la liste d’objets d’apprentissage

Cet exemple représente une page de cours visibles pour le rôle autorisé. Toutes les valeurs sont illustratives ; la sortie par défaut peut différer. Le type de ressource principal est learningObject, tandis que attributes.loType indique course.

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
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
      }
    }
  ]
}
```

Lisez **data\[index].attributes.localizedMetadata\[]** et sélectionnez les paramètres régionaux souhaités pour obtenir un nom d&#39;affichage. Aucun include n&#39;est nécessaire pour lire un attribut déjà présent. La réponse abrégée n’a intentionnellement aucun lien avec les compétences. Vérifiez le modèle learningObject : sa relation **compétences** cible learningObjectSkill, pas directement la compétence.

#### Exemple de catalogue B : incluez les enregistrements de balise de compétence

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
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
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

Le chemin d&#39;accès **data\[0].relationship.skills.data\[0]** identifie un enregistrement learningObjectSkill. Type de correspondance=learningObjectSkill et id=course:77341_410 inclus. Ses **attributs.credits** décrivent la contribution de l’objet d’apprentissage ; il ne s’agit pas du nom de la compétence. Pour trouver la définition de niveau et de compétence, suivez la relation **skillLevel** de cette ressource, puis la relation **skill** de skillLevel.

#### Exemple de catalogue C : développez le niveau et la définition de compétence

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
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
    }
  ],
  "included": [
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

| De | Lien de relation | Faire correspondre l’objet entier | Valeur de lecture |
| --- | --- | --- | --- |
| Chaque objet d’apprentissage principal | relations.skills.data\[] | learningObjectSkill, ID correspondant | attributes.credits |
| Chaque balise de compétence correspondante | relations.skillLevel.data | skillLevel, identifiant correspondant | attributes.name / level |
| Chaque niveau correspondant | relations.compétence.données | compétence, identifiant correspondant | attributes.name |

Il n’y a pas d’objet de compétence complet imbriqué dans data\[0].relationship.skills.data\[0].skillLevel.skill. Ces éléments de données sont des **identifiants**, et les objets complets restent plats dans inclus.

Répétez ces étapes pour chaque objet d’apprentissage et chaque balise de compétence liée. Si un élément ne figure pas dans `included`, affichez ses détails comme indisponibles. Ne traitez pas une valeur manquante comme un zéro crédit ou une compétence manquante.

#### Autre branche : badges configurés sur les instances d&#39;objet d&#39;apprentissage

| Commencer | Première extension | Expansion plus profonde | Signification |
| --- | --- | --- | --- |
| Détails de l’objet d’apprentissage | include=instances | include=instances, instances.badge | Configuration de l’instance et sa définition de badge configurée |
| Détails de l’objet d’apprentissage de l’élève | include=enrollment | Inspect le modèle d’inscription réservé à l’élève avant extension | Inscription personnelle, et non liste d’inscription à l’échelle du compte |
| Liste/Requête LO | include=skills | include=skills, skills.skillLevel, skills.skillLevel.skill | Étiquette de compétence pour passer du niveau à la compétence ; les restrictions de liste s’appliquent toujours |

Les badges d’instance configurés ne prouvent pas que l’élève les a gagnés. Utilisez le badge utilisateur approprié lu pour les récompenses gagnées. Le modèle d’objet d’apprentissage d’administrateur ne publie pas la relation d’inscription réservée à l’élève ; ne copiez pas le chemin d’accès de l’élève dans un objet d’inclusion d’administrateur simplement parce que l’URL est identique.

**Important :** n&#39;utilisez pas `loResources` ou `instances.loResources` sur la liste d&#39;objets d&#39;apprentissage ou la requête du POST. Utilisez une demande détaillée ou d’instance prise en charge lorsque des informations de module sont nécessaires et vérifiez ses relations autorisées dans la référence de l’API Swagger.

#### Développement d’une requête POST sans modifier la forme du corps

La requête en lecture seule propre comporte des filtres dans un objet JSON plat et la requête développée ajoute include dans l’URL. Voici le formulaire développé. Pour le nettoyer, supprimez uniquement le paramètre de requête include et laissez la méthode/le corps inchangé.

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**Exemple de corps de requête (JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

Ne placez pas include dans data.attributes et ne transformez pas le corps du filtre en une structure de réponse de ressource JSON:API. Conservez le même corps/la même méthode, le même rôle, le même tri et la même inclusion lorsque vous suivez un curseur de requête de POST renvoyé.

## Champs de ressources et relations

Les tableaux des champs ci-dessous sont un instantané des deux modèles de rôle publiés. **Les deux** signifient que le champ est publié dans les deux modèles, et non que chaque objet d&#39;apprentissage a une valeur non nulle. Les valeurs dépendantes de la fonction, spécifiques du type objet d’apprentissage, absentes et vides sont normales.

### Catalogue

La ressource a un ID de niveau supérieur (chaîne), un type (catalogue), des attributs et toute liaison de relation renvoyée. Le vocabulaire d’état du catalogue est **Activé/Désactivé**, contrairement au vocabulaire **Publié/Expiré** d’un objet d’apprentissage.

| Attribut | Type | Signification |
| --- | --- | --- |
| `contentImageUrl` | chaîne | URL de l’image de contenu pour le catalogue |
| `dateCreated` | chaîne | Date de création du catalogue. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateUpdated` | chaîne | Date de modification du catalogue. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `description` | chaîne | Description du catalogue |
| `imageUrl` | chaîne | Url miniature du catalogue |
| `isDefault` | booléen | Est-ce le catalogue par défaut ? |
| `isInternallySearchable` | booléen | Le catalogue peut-il faire l’objet d’une recherche interne ? |
| `isListable` | booléen | Est-il listable à des fins d&#39;affichage ? |
| `name` | chaîne | Nom du catalogue |
| `state` | chaîne | État actuel du catalogue. Les valeurs possibles sont Activé et Désactivé |
| `localizedMetadata` | tableau | Tableau d&#39;objets localizationMetadata : métadonnées localisées pour le catalogue |

Le modèle de catalogue expose également une relation **pages**. Aucune des opérations de catalogue publiées n&#39;inclut. Une ressource de catalogue est une métadonnée et non une liste incorporée de tous les cours qu&#39;elle contient. Pour obtenir du contenu, interrogez **/learningObjects?filter.catalogIds=...** et demandez explicitement les types d&#39;objet d&#39;apprentissage souhaités.

Ne pas traiter isListable, isInternallySearchable, isDefault et state comme interchangeable. Aucune à elle seule ne détermine l’éligibilité à l’inscription. Préférez les métadonnées localisées correspondant à vos paramètres régionaux d&#39;affichage et à une application de secours documentée ; le nom et la description du catalogue sont également présents en tant qu&#39;attributs plats dans le modèle publié.

### Champs d’objet d’apprentissage

L’ID de niveau supérieur est l’ID d’objet d’apprentissage avec préfixe public ; le type est learningObject. Le tableau couvre l’union des attributs d’élève et d’administrateur dans la référence API Swagger. Les objets imbriqués ont leur propre liste de champs ; les champs ne sont pas aplatis dans le parent.

| Attribut | Type | Rôle | Description |
| --- | --- | --- | --- |
| `adaptiveConfigs` | tableau | Administrateur | \[appliqué] Tableau d’objets adaptiveConfig : liste plate de règles adaptatives par (module, groupe d’utilisateurs) pour le cours. Chaque entrée lie un loResource à un groupe d&#39;utilisateurs avec un indicateur obligatoire. Administrateur uniquement. |
| `analysisLaunchUrl` | chaîne | Gestion | Assistance à la tâche uniquement, et uniquement lorsque loSubType a la valeur AI\_COACH : URL de redémarrage LTI permettant d&#39;afficher une analyse AI Coach générée précédemment, ou chaîne vide si aucune n&#39;existe encore |
| `authorDetails` | tableau | Gestion | Tableau d’objets d’auteur : détails des auteurs de l’objet d’apprentissage |
| `authorNames` | tableau | Les deux | Noms des auteurs de l’objet d’apprentissage. Inclut également les auteurs hérités |
| `bannerUrl` | chaîne | Les deux | URL de bannière pour l’objet d’apprentissage |
| `catalogLabels` | tableau | Les deux | \[imposé] Tableau d&#39;objets catalogLabel : étiquettes de catalogue associées à l&#39;objet d&#39;apprentissage donné |
| `catalogs` | tableau | Les deux | \[appliqué] Catalogues auxquels l’objet d’apprentissage appartient |
| `completionDateSameAsApprovalDate` | booléen | Les deux | Indique si la date d&#39;achèvement est identique à la date d&#39;approbation |
| `creditDuration` | Nombre | Gestion | Durée de crédit de l’objet d’apprentissage. Valeur numérique brute dont l&#39;unité est définie par la nomenclature de compte. |
| `dateCreated` | chaîne | Les deux | Date de création de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `datePublished` | chaîne | Les deux | Date de publication de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `dateUpdated` | chaîne | Les deux | Date de modification de l’objet d’apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `downloadable` | booléen | Les deux | Indique si l’objet d’apprentissage est téléchargeable. |
| `duration` | entier | Gestion | Durée de l’objet d’apprentissage en secondes. Actuellement, ce champ représente la durée totale de tous les modules en auto-apprentissage du cours. |
| `effectiveModifiedDate` | chaîne | Les deux | Date de la dernière modification de l’objet d’apprentissage. |
| `effectivenessData` | chaîne | Les deux | \[appliqué] Données d’efficacité de l’objet d’apprentissage |
| `effectivenessIndex` | entier | Les deux | Index d’efficacité d’un objet d’apprentissage |
| `enrollmentType` | chaîne | Les deux | Type d’inscription d’un objet d’apprentissage. Auto-inscription, Nomination du responsable, Approbation du responsable et Inscription automatique |
| `extensionOverrides` | tableau | Les deux | \[imposée] Tableau d’objets nativeExtension : remplacements d’extension dans l’objet d’apprentissage |
| `externalSkillNames` | tableau | Les deux | Noms de compétences externes associés à un objet d’apprentissage |
| `gracePeriod` | entier | Les deux | Délai de grâce d&#39;une certification |
| `gradebookAllModules` | booléen | Les deux | Indique si l&#39;annuaire de notes s&#39;applique à tous les modules du cours |
| `gradebookEnabled` | booléen | Les deux | Indique si l&#39;annuaire de notes est activé pour le cours |
| `gradebookPassingScore` | entier | Les deux | Score de réussite configuré pour le cahier de notes du cours |
| `gradebookVisibleLearner` | booléen | Les deux | Indique si l’annuaire de notes est visible par les élèves pour le cours |
| `hasOptionalLoResources` | booléen | Les deux | Indique si loResource de l&#39;objet d&#39;apprentissage donné comporte des modules facultatifs |
| `hasPreview` | booléen | Les deux | Indique si l&#39;objet d&#39;apprentissage contient un module d&#39;aperçu |
| `imageUrl` | chaîne | Les deux | URL miniature de l’objet d’apprentissage |
| `instanceSwitchEnabled` | booléen | Les deux | Si le commutateur d’instance est activé pour le compte |
| `isAdaptive` | booléen | Les deux | Indique si l’objet d’apprentissage est adaptatif |
| `isAlternateComplete` | booléen | Gestion | Si l’objet d’apprentissage a été remplacé par un autre objet d’apprentissage |
| `isBookmarked` | booléen | Les deux | Indique si l’objet d’apprentissage est marqué d’un signet. |
| `isEnhancedLP` | booléen | Les deux | Si le programme d’apprentissage est un programme d’apprentissage amélioré |
| `isExternal` | booléen | Les deux | Indique si l’objet d’apprentissage est interne ou externe |
| `isMqaEnabled` | booléen | Les deux | Si plusieurs tentatives de quiz sont activées |
| `isPrerequisiteEnforced` | booléen | Les deux | Indique si l’ordre des objets d’apprentissage requis est appliqué dans un objet d’apprentissage |
| `isSubLoOrderEnforced` | booléen | Les deux | Indique si l’ordre des objets de sous-apprentissage est appliqué dans un objet d’apprentissage |
| `localizedMetadata` | tableau | Les deux | Tableau d&#39;objets localizationMetadata : toutes les chaînes localisées telles que nom, description, présentation |
| `loFormat` | chaîne | Les deux | Type de livraison de l’objet d’apprentissage, par exemple ONLINE/BLENDED/F2F/ACTIVITY/VC |
| `loResourceCompletionCount` | entier | Les deux | Nombre minimum de loResources à utiliser pour terminer le cours |
| `loSubType` | chaîne | Les deux | Type de l’objet d’apprentissage tel que ONLINE, F2F, BLENDED, VC ou ACTIVITY based |
| `loType` | chaîne | Les deux | Type de l’objet d’apprentissage tel que cours, programme d’apprentissage, certification, assistance à la tâche |
| `moduleResetEnabled` | booléen | Les deux | Activer la réinitialisation de la progression du module pour ce compte |
| `modulesMandatory` | booléen | Les deux | modules obligatoires pour une certification |
| `multienrollmentEnabled` | booléen | Les deux | Si l’inscription multiple est activée pour le compte |
| `prequisiteConstraints` | tableau | Les deux | \[imposée] Tableau d&#39;objets prerequisiteConstraints : si les conditions préalables sont facultatives ou obligatoires. Le nom du champ API est orthographié prequisiteConstraints |
| `price` | Nombre | Les deux | Prix des objets d’apprentissage |
| `products` | tableau | Les deux | \[OBSOLÈTE] \[appliquée] Tableau d’objets recommendationProduct : produits de recommandation pour l’objet d’apprentissage |
| `rating` | objet | Les deux | objet d’évaluation : évaluation d’un objet d’apprentissage |
| `recurred` | booléen | Les deux | Si une certification a été récurrente |
| `recurringMonths` | entier | Les deux | Mois récurrents d’une certification |
| `recurVersion` | entier | Les deux | Version récurrente d’une certification |
| `retireOn` | chaîne | Les deux | Date de retrait de l&#39;objet d&#39;apprentissage. Date au format ISO 8601 aaaa-MM-jjTHH:mm:ss.fffZ |
| `roles` | tableau | Les deux | \[OBSOLÈTE] \[appliquée] Tableau d’objets recommendationRole : rôles de recommandation pour l’objet d’apprentissage |
| `rootCertificationId` | chaîne | Les deux | Il s&#39;agit de l&#39;ID de la certification racine de la chaîne. Cet attribut s’applique uniquement à la certification loType |
| `sections` | tableau | Les deux | \[appliqué] Tableau d’objets de section : sections dans un programme d’apprentissage |
| `showAggregatedResources` | booléen | Les deux | Afficher les ressources de cours constitutives regroupées au niveau du programme d’apprentissage |
| `state` | chaîne | Les deux | État actuel de l’objet d’apprentissage. Les valeurs possibles sont Publié et Expiré |
| `tags` | tableau | Les deux | Balises associées à un objet d’apprentissage |
| `unenrollmentAllowed` | booléen | Les deux | Si l’élève est autorisé à se désinscrire |
| `uniqueId` | chaîne | Les deux | ID unique attribué à un objet d’apprentissage par l’auteur/l’administrateur |
| `whoShouldTake` | tableau | Les deux | Description indiquant à qui l’objet d’apprentissage s’applique. Cette action est actuellement limitée aux cours uniquement |

### Relations entre les objets d’apprentissage

| Relation | Rôle | Signification cible/publiée |
| --- | --- | --- |
| `alternateCompletions` | Gestion | learningObject : objets d’apprentissage par lesquels cet objet d’apprentissage a été remplacé terminés. Renvoie uniquement la dernière occurrence de l’objet de ligne de commande. |
| `authors` | Les deux | utilisateur : auteurs de l’objet d’apprentissage |
| `enrollment` | Gestion | learningObjectInstanceEnenrollment : ID d’inscription principal de cet objet d’apprentissage pour l’utilisateur. |
| `instances` | Les deux | \[appliqué] learningObjectInstance : instances associées à un objet d’apprentissage |
| `prerequisiteLOs` | Les deux | \[appliqué] learningObject : conditions préalables d’un objet d’apprentissage |
| `recommendationProducts` | Les deux | recommendation Product : produits de recommandation pour l’objet d’apprentissage |
| `recommendationRoles` | Les deux | recommendationRole : rôles de recommandation pour l’objet d’apprentissage |
| `skills` | Les deux | learningObjectSkill : compétences associées à un objet d’apprentissage. Dans le cas d’un programme d’apprentissage ou d’une certification, toutes les compétences sub-LO sont acquises. |
| `subLOs` | Les deux | \[appliqué] learningObject : sous-objets d’apprentissage contenus dans cet objet d’apprentissage. |
| `supplementaryLOs` | Les deux | \[appliqué] learningObject : contenu d’assistance à la tâche supplémentaire pour un objet d’apprentissage |
| `supplementaryResources` | Les deux | ressource \[imposée] : contenu supplémentaire pour un objet d’apprentissage |

**Notes d&#39;interprétation importantes :**

- Il n&#39;y a **aucun attribut de nom plat sur learningObject**. Lire localizedMetadata\[].name. Sélectionnez les paramètres régionaux souhaités, puis une application/un compte de secours ; ne supposez pas que la position zéro du tableau corresponde toujours à la langue de l’élève.
- `catalogLabels` décrit les étiquettes, tandis que `catalogs` décrit les informations d&#39;appartenance au catalogue. Il n&#39;est pas nécessaire non plus d&#39;ajouter `include=catalogs`. Récupérez les définitions de catalogue via le point de terminaison de catalogue pris en charge lorsque vous avez besoin de leurs détails.
- durée est de secondes et est actuellement décrite comme la durée combinée du module individualisé. Il ne s’agit pas d’une durée d’horloge murale garantie pour l’apprentissage en salle de classe/mixte. creditDuration a une unité de nomenclature définie par le compte ; ne l&#39;étiquetez pas en secondes sans vérifier cette configuration.
- l&#39;inscription est la relation d&#39;inscription principale de l&#39;élève, elle n&#39;est pas une liste à l&#39;échelle de l&#39;organisation et elle ne constitue pas un historique d&#39;inscription multi-instances complet. Pour les workflows avec inscriptions multiples, consultez les API d’inscription/d’instance distinctes.
- isExternal sur un objet d’apprentissage concerne la nature externe de l’objet d’apprentissage. Il ne s’agit pas de la classification d’utilisateur interne/externe de l’élève.
- L&#39;orthographe API **prequisiteConstraints** est le nom du champ publié. Conservez-le exactement tel qu’il est publié et ne le renommez pas en prerequisiteConstraints dans votre propre code.
- La référence marque plusieurs attributs/relations **\[appliquée]**. Un champ appliqué n&#39;est pas inclus dans la réponse à moins que vous ne le demandiez avec le paramètre de requête `enforcedFields`, par exemple `enforcedFields[learningObject]=catalogLabels` (une liste de noms de champs séparés par des virgules pour un type de ressource). Certains champs balisés sont toujours renvoyés sans être demandés. Par conséquent, traitez-les comme facultatifs. Ne sous-entendez pas que chaque relation référencée comporte toujours un objet complet ou que chaque tableau est renseigné. Analyser de manière défensive.
- les produits et les rôles sont marqués comme obsolètes dans la référence. Préférez les relations recommendationProducts et recommendationRoles pour les nouvelles intégrations.
- Les champs du carnet de notes décrivent la configuration du cours. Un champ Tableau de notes activé visible n&#39;est pas un rapport de note de l&#39;élève ; l&#39;affichage de l&#39;élève dépend également des paramètres de visibilité du cours et du compte.
- Les remplacements d’extension et les URL associées au lancement dépendent des fonctionnalités. N’exécutez pas le texte/HTML renvoyé arbitrairement comme code et ne traitez pas une URL de lancement stockée comme une URL publique permanente.

### Ressources de support utilisées par les exemples

| Ressource | Attributs/relations clés | Pourquoi c’est important |
| --- | --- | --- |
| learningObjectInstance | startDate, enrollmentDeadline, completionDeadline, unenrollmentDeadline, seatLimit, state, timeZoneCode, locale, localizedMetadata ; badge, learningObject, loResources, subLoInstances | Une définition de cours ne contient pas tous les détails de session/instance activables |
| learningObjectSkill | crédits, learningObjectId, type ; skillLevel | Lien entre un objet d’apprentissage et son niveau de compétence crédité |
| skillLevel | name, level, maxCredits ; skill, badge | Vous permet de résoudre les noms/niveaux de compétence et les badges de compétence configurés |
| skill | Définition de compétence atteinte via skills.skillLevel.skill | Le filtrage des compétences utilise des valeurs configurées, et non des mots-clés de titre de cours déduits |
| l&#39;interface | Utilisateur auteur contacté par l’intermédiaire des auteurs | Les noms d’auteur et les enregistrements d’utilisateur ne doivent pas nécessairement être identiques à toutes les représentations d’auteur héritées/externes |
| learningObjectInstanceEnrollment | Représentation de l’inscription/de la progression de l’élève | Ressource distincte de l’objet d’apprentissage ; publiée uniquement dans le contexte de la relation d’objet d’apprentissage ici |
| badge | Définition de badge configurée atteinte via un niveau d’instance ou de compétence | La configuration n’est pas une preuve que l’élève actuel l’a mérité |
| catalogLabel | nom, description, obligatoire, valeurs, catalogLabelValueIds | Les définitions/valeurs de libellé sont différentes de l&#39;appartenance au catalogue |

## Point de terminaison 1 : GET/catalogues

**Objectif :** répertorie les définitions de catalogue. **Rôles :** élève:read et administrateur:read. **Renvoie :** tableau de données des ressources de catalogue. **include:** non publié. **Corps de la demande :** aucun.

### Paramètres

| Paramètre | Type | Obligatoire/par défaut | Rôle | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `page[offset]` | entier | Facultatif ; `0` | Les deux | Index de début des enregistrements à afficher dans la page |
| `page[limit]` | entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; des pages plus grandes (jusqu&#39;à 100) peuvent être acceptées lorsque `include` n&#39;est pas utilisé |
| `sort` | chaîne | Facultatif ; `"name"` | Les deux | Type de tri à appliquer aux résultats. Autorisé : `name`, `-name`, `dateCreated`, `-dateCreated`, `dateUpdated`, `-dateUpdated` |
| `ids` | tableau | Facultatif | Les deux | ID des catalogues pour lesquels des données sont demandées. 10 identifiants maximum |

La description de tri générique mentionne les scores de recommandation, mais le tri de catalogue est limité aux valeurs de catalogue autorisées ci-dessus. N&#39;envoyez pas -recommendationScore ici.

### Élève contre administrateur

Les demandes des élèves sont croisées avec les catalogues visibles par cet élève ; les ID ne contournent pas cette vérification. Les demandes administratives utilisent un contexte administratif et peuvent différer des résultats de l&#39;élève. Ne décrivez pas ce point de terminaison comme une liste de catalogue illimitée à l’échelle du compte pour chaque jeton. Les indicateurs d&#39;état Désactivé ou de présentation d&#39;un catalogue ne doivent pas être confondus avec le résultat d&#39;autorisation d&#39;un élève.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’état, le contenu et le partage du catalogue en interne pour le groupe de l’élève.
3. Demandez à l’auteur de vérifier la publication uniquement lorsque le problème concerne le contenu à l’intérieur du catalogue.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse illustrative

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

Cette réponse abrégée omet les champs facultatifs et les métadonnées de pagination. Un élève qui ne dispose pas de catalogues visibles correspondants peut recevoir une liste vide des élèves. Les filtres par lots peuvent renvoyer moins d’enregistrements que demandé ; comparez les ID renvoyés avec les ID que vous avez demandés au lieu d’assumer une correspondance de position.

### Demandes et mises en garde incorrectes

Utilisez un tri pris en charge, des valeurs de page non négatives et pas plus de 10 ID. Une valeur `sort` en dehors de la liste autorisée renvoie `FIELD_TYPE_INCORRECT`. Commencez par `page[limit]=10`, en particulier lors de l&#39;ajout de `include`. Suivez les instructions de pagination du point de terminaison pour récupérer des résultats supplémentaires.

## Point de terminaison 2 : récupérer les métadonnées d’un catalogue.

**GET /catalogues/{id}**

**Objectif :** récupérer les métadonnées d&#39;un catalogue. **Rôles :** élève:read et administrateur:read. **Renvoie :** une ressource de catalogue sous les données. **include/pagination/sort/body:** non publié pour cette opération.

| Paramètre | Lieu | Type | Obligatoire | Signification |
| --- | --- | --- | --- | --- |
| l&#39;identifiant | Chemin | String | Oui | ID de catalogue obtenu à partir de l’API |

Les jetons d’élève et d’administrateur peuvent récupérer les détails du catalogue. L’accès des élèves suit les règles de partage du catalogue. Le fait de connaître un ID de catalogue n’accorde pas l’accès à ce catalogue.

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La demande d&#39;administration utilise le même chemin et un jeton admin:read. La réussite renvoie le même modèle de catalogue, mais le contexte d&#39;accès peut différer.

**Avertissement d&#39;erreur :** ne promettez pas un 404 uniforme pour un catalogue inconnu ou inaccessible. Pour un élève, un catalogue invisible ou inconnu renvoie HTTP 400 avec une erreur générique telle que `ERROR_INTERNAL` ou `ERROR_OTHER`. La condition n’est pas temporaire. Corrigez donc l’ID ou le partage du catalogue au lieu de retenter la même demande. Une demande de détails d&#39;administrateur normale pour un catalogue manquant renvoie HTTP 400 `OBJECT_DOESNT_EXIST` avec le titre `Object doesn't exist`. Un échec de visibilité de l’élève utilise HTTP 400 `ERROR_INTERNAL` avec le titre `An internal error occurred` ; il s’agit de conditions différentes. Traiter distinctement les entrées non autorisées (401), mal formées, les données inaccessibles/manquantes et les défaillances génériques lorsque la réponse fournit suffisamment d&#39;informations. Préférez la découverte via la liste /catalogues de l’élève plutôt que d’explorer les ID.

Pour répertorier le contenu appartenant à ce catalogue, utilisez /learningObjects avec filter.catalogIds ; cet appel de détail n&#39;incorpore pas tous les objets d&#39;apprentissage.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer le catalogue et son public cible.
3. Utilisez un ID renvoyé par la liste de catalogue de ce rôle ; n’élargissez pas le partage pour corriger un ID deviné.

## Point de terminaison 3 : GET /learningObjects

**Objectif :** objets d&#39;apprentissage de liste/requête. **Rôles :** élève:read et administrateur:read, avec des filtres et des résultats sensiblement différents. **Renvoie :** tableau de données des ressources learningObject, des ressources incluses facultatives et de la pagination/méta lorsqu&#39;elle est fournie. **Type d&#39;objet d&#39;apprentissage par défaut :** cours uniquement. **Corps :** aucun.

### Terminer la matrice des paramètres de requête publiée

| Paramètre | Type | Obligatoire/par défaut | Rôle | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | chaîne | Facultatif | Les deux | Ressources associées supplémentaires à retourner avec chaque objet d&#39;apprentissage (voir [Utiliser l&#39;inclusion pour récupérer les informations associées](#use-include-to-retrieve-related-information)) |
| `page[cursor]` | chaîne | Facultatif | Les deux | Curseur renvoyé par la page précédente, utilisé pour continuer la même demande |
| `page[limit]` | entier | Facultatif ; `10` | Les deux | Nombre maximal d’enregistrements à afficher par page. La référence API indique un maximum de 10 ; des pages plus grandes (jusqu&#39;à 100) peuvent être acceptées lorsque `include` n&#39;est pas utilisé |
| `filter.loTypes` | tableau | Facultatif ; `"course"` | Les deux | Filtre basé sur le type d’objet d’apprentissage. Autorisé : `course`, `learningProgram`, `jobAid`, `certification` |
| `filter.catalogIds` | tableau | Facultatif | Les deux | ID de catalogue pour filtrer le résultat |
| `filter.learnerState` | tableau | Facultatif | Gestion | Filtre en fonction de l’état de l’élève. Autorisé : `enrolled`, `completed`, `started`, `notenrolled` |
| `filter.bookmarks` | booléen | Facultatif | Les deux | Filtrage en fonction des signets ou non. Aucun autre filtre ou champ ne s’applique lorsque vous choisissez cette option, à l’exception de `page[limit]`, `page[cursor]` et `include` |
| `sort` | chaîne | Facultatif ; `"name"` | Les deux | Type de tri à appliquer aux résultats. Élève : `name`, `date`, `dateCreated`, `dateEnrolled`, `-name`, `-date`, `dueDate`, `-dateCreated`, `-dateEnrolled`, `effectiveness`, `rating`, `-rating`, `-recommendationScore` ; Administrateur : `name`, `date`, `-name`, `-date`, `dueDate`, `effectiveness`, `rating`, `-rating` |
| `filter.cityName` | tableau | Facultatif | Gestion | Nom de ville exact pour filtrer les résultats |
| `filter.lo.locationId` | tableau | Facultatif | Gestion | Filtrez les objets d’apprentissage par ID d’emplacement (paramètres régionaux par défaut du compte). Accepte une ou plusieurs valeurs de chemin hiérarchique : pays uniquement, pays\|état ou pays\|état\|ville. Les ID sont renvoyés par /data/filters?type=structuredLocations. |
| `filter.announcedGroups` | tableau | Facultatif | Gestion | ID de groupe d&#39;annonces pour filtrer les résultats |
| `filter.skillName` | tableau | Facultatif | Gestion | Nom de compétence exact pour filtrer les résultats |
| `filter.skill.level` | tableau | Facultatif | Gestion | Niveaux de compétence exacts pour filtrer les résultats |
| `filter.tagName` | tableau | Facultatif | Gestion | Nom de balise exact pour filtrer les résultats |
| `language` | tableau | Facultatif | Gestion | Langues à prendre en compte, par exemple en, fr, ja |
| `ids` | tableau | Facultatif | Les deux | ID d&#39;objets d&#39;apprentissage pour lesquels des données sont demandées. `page[limit]` et `page[offset]` ne sont pas honorés lorsque ce champ est fourni. 10 identifiants maximum |
| `filter.duration.range` | tableau | Facultatif | Gestion | Plages de durées séparées par des virgules, par exemple `filter.duration.range=0-200,300-1200` |
| `filter.priceRange` | tableau | Facultatif | Gestion | Fourchettes de prix séparées par des virgules, par exemple `filter.priceRange=0-200,300-1200` |
| `filter.price` | chaîne | Facultatif | Gestion | Définissez `filter.price=paid` pour obtenir uniquement des objets d’apprentissage payants ou `filter.price=free` pour obtenir des objets d’apprentissage gratuits. Autorisé : `free`, `paid` |
| `filter.loFormat` | tableau | Facultatif | Gestion | Un ou plusieurs types de diffusion à appliquer en tant que filtre. Autorisé : `Activity`, `Blended`, `Classroom`, `Self Paced`, `Virtual Classroom` |
| `filter.jobAidType` | chaîne | Facultatif | Gestion | Filtrez les objets d’apprentissage par type d’assistance à la tâche (applicable uniquement avec les assistances à la tâche filtrage). Autorisé : `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | booléen | Facultatif | Gestion | Définissez `filter.ignoreHigherOrderLOEnrollment=true` pour répertorier les cours qui font partie d&#39;un objet d&#39;apprentissage de niveau supérieur dans lequel l&#39;élève est inscrit. La valeur par défaut est false : les cours qui font partie d’un objet d’apprentissage d’ordre supérieur dans lequel l’élève n’est pas inscrit ne sont pas répertoriés |
| `filter.ignoreEnhancedLP` | booléen | Facultatif ; `true` | Les deux | Définissez `filter.ignoreEnhancedLP=false` pour répertorier les programmes d&#39;apprentissage améliorés. La valeur par défaut est true |
| `sortLanguage` | tableau | Facultatif | Les deux | Ordre dans lequel les résultats de la recherche doivent être triés par langue. Utilisé avec des paramètres de tri tels que le nom. Un maximum de 4 valeurs peut être passé |
| `filter.creationDate.range` | tableau | Facultatif | Les deux | Filtre de plage horaire CreationDate. Une seule plage horaire peut être passée, comme un tableau [startTime, endTime] ; les heures de début et de fin doivent être au format ISO 8601 |
| `filter.excludeAdaptiveLps` | booléen | Facultatif | Les deux | Exclure les programmes d’apprentissage adaptatifs des résultats de recherche |
| `filter.alternateCompleteLo.mode` | chaîne | Facultatif | Les deux | Filtrez les objets d’apprentissage en fonction de leur autre état d’achèvement. Autorisé : `union` (inclure les autres objets d’apprentissage complets aux côtés des résultats normaux), `intersection` (retourner uniquement les autres objets d’apprentissage complets) |
| `filter.alternateCompleteLo.exclude` | chaîne | Facultatif | Les deux | Exclure les états d’élève des autres résultats d’achèvement. Applicable uniquement lorsque `filter.alternateCompleteLo.mode` est défini. Autorisé : `completed` |

Les valeurs de requête de tableau sont généralement séparées par des virgules. Utilisez un encodeur d’URL ; n’envoyez pas de littéral de tableau JSON dans les ID. La requête POST utilise des tableaux JSON réels à la place.

### Choix d’un ordre de tri

| Trier | Gestion | Administrateur |
| --- | --- | --- |
| name / -name | Pris en charge ; le comportement de nom localisé peut utiliser sortLanguage | Publié/pris en charge ; ne pas assumer le comportement de classement linguistique de l’élève |
| date / -date | Alias de tri des dates publiés | Trie par date de dernière mise à jour ; ne remplacez pas le jeton de tri dateUpdated littéral, qui ne figure pas dans les valeurs autorisées de la liste des objets d’apprentissage |
| dateCreated / -dateCreated | Publié ; rejeté lorsque jobAid est inclus dans loTypes | Pas dans les valeurs autorisées pour le tri par l’administrateur |
| dueDate | Nécessite un sous-ensemble learnerState explicite d’inscrit/démarré/terminé | Apparaît dans la référence de l’API, mais n’est pas pris en charge pour les administrateurs ; la réponse indique SORT\_FIELD\_NOT\_SUPPORTED dans ses métadonnées. Il ne s’agit donc pas d’un ordre d’échéance d’administrateur utilisable |
| dateEnrolled / -dateEnrolled | Nécessite un sous-ensemble learnerState explicite d’inscrit/démarré/terminé | Pas dans les valeurs autorisées pour le tri par l’administrateur |
| efficacité | Publié | Publié |
| rating / -rating | Publié | Publié |
| -recommendationScore | Élève uniquement ; fonctionnalité/données de recommandation pertinentes requises | Non publié |

N&#39;ajoutez pas de signe moins à chaque tri par convention : **-dueDate** et **-effectiveness** ne sont pas répertoriés. Pour les tris dueDate ou date d&#39;inscription, omettre learnerState ne suffit pas ; l&#39;état implicite défini inclut notenrolled et peut déclencher INCORRECT\_FIELD\_VALUE. Utilisez filter.learnerState=enrolled, started, completed. Une valeur de tri en dehors de la liste autorisée renvoie FIELD\_TYPE\_INCORRECT.

### Mises en garde relatives au filtrage et spécifiques au rôle

- La recherche d’élève respecte la visibilité de l’élève. Il n&#39;expose pas à tout le contenu du compte simplement parce que filter.catalogIds ou ids est fourni.
- Les filtres orientés élèves sont **ignorés, non rejetés**, sur les demandes de liste d&#39;objets d&#39;apprentissage de l&#39;administrateur. Pour un jeton d’administration, `filter.tagName`, `filter.skillName`, `filter.learnerState`, `filter.cityName`, `filter.priceRange`, `filter.duration.range`, `filter.loFormat` et `language` n’affinent pas le résultat. Par conséquent, une exportation qui en dépend revient sans filtrage avec HTTP 200. Seuls les paramètres administrateur de la table de rôle, tels que `filter.loTypes`, `filter.catalogIds`, `ids`, `sort` et la pagination, prennent effet. Appliquez les autres filtres aux enregistrements renvoyés dans votre application. Certaines valeurs non valides sont toujours rejetées avec HTTP 400 même si le filtre n&#39;a aucun effet : un `filter.learnerState`, un `filter.loFormat` ou un `filter.price` non valides (titre `Field Type incorrect`) et un `filter.duration.range` mal formé (message « Plage non valide »). Une valeur `filter.tagName`, `filter.skillName`, `filter.cityName`, `filter.priceRange` ou `language` incorrecte est acceptée et ignorée.
- **Important :** ne comptez pas sur `sortLanguage`, `filter.creationDate.range`, `filter.excludeAdaptiveLps` ou `filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude` pour limiter les résultats de la liste d&#39;objets d&#39;apprentissage de l&#39;administrateur. Utilisez les filtres administrateur pris en charge ou filtrez les résultats autorisés dans votre application. Supprimez ces options des demandes d&#39;administrateur lorsqu&#39;elles ne sont pas nécessaires, car les valeurs non valides (par exemple, une valeur `filter.creationDate.range` mal formée ou plus de quatre valeurs `sortLanguage`) sont toujours rejetées avec HTTP 400 même si l&#39;option n&#39;a aucun effet.
- filter.ignoreEnhancedLP prend par défaut la valeur true et s’applique aux deux rôles. Pour demander des programmes d’apprentissage améliorés, envoyez filter.loTypes=learningProgram et filter.ignoreEnhancedLP=false. Cela ne remplace toujours pas les autorisations du compte ou la disponibilité des fonctionnalités.
- filter.ignoreHigherOrderLOEnenrollment est un contrôle de recherche d’élève pour les cours constitutifs. Si des cours intégrés dans un programme d’apprentissage parent ou un objet d’apprentissage de certification sont manquants, inspectez la situation d’inscription des parents et ce paramètre ; ne le traitez pas comme une autorisation d’accès.
- filter.bookmarks=true sélectionne un chemin de signet personnel distinct et n’est pas limité à un rôle. Ne le combinez pas avec d’autres filtres. L&#39;API rejette les combinaisons avec le catalogue, l&#39;état de l&#39;élève, les compétences, les balises, la langue, les ID, la durée, le prix, le type de livraison, l&#39;inscription au programme d&#39;apprentissage parent ou à la certification et les filtres d&#39;exclusion adaptative (`INCORRECT_FIELD_VALUE`). D&#39;autres paramètres, tels que `filter.loTypes`, `sort` et `filter.ignoreEnhancedLP`, sont ignorés en silence au lieu d&#39;être rejetés. Le curseur sur ce chemin est un nombre et une page peut être courte ou vide. Continuez jusqu’à ce qu’aucun curseur ne soit renvoyé. Le libellé page\_offset de la description publique est générique ; cette opération publie page\[curseur].
- id sélectionne un chemin de recherche directe. Ce n’est pas un moyen de demander une intersection de recherche filtrée ; plusieurs filtres de recherche/chemins de tri sont ignorés. Récupérez au maximum 10 identifiants connus, puis vérifiez les identifiants et les erreurs renvoyés. Ne supposez pas que l’ordre de réponse est égal à l’ordre d’entrée. Pour un élève, les ID inconnus ou mal formés sont silencieusement exclus du résultat plutôt que signalés. Pour un administrateur, la visibilité des ID n’est pas vérifiée par rapport à celle des élèves et aucun curseur n’est renvoyé.
- Il n&#39;existe aucun paramètre de requête q/free-text pour cette opération. Utilisez l’API de recherche documentée séparément lorsque vous avez besoin d’une recherche de texte intégral ; le POST /learningObjects/query filtre par les champs documentés et n’est pas une recherche de texte libre.

### Filtrage de la syntaxe et des dépendances

| Famille de filtres | Interprétation correcte | Erreur courante |
| --- | --- | --- |
| filter.loTypes | course, learningProgram, certification, jobAid ; cours par défaut | En supposant que les quatre soient renvoyés par défaut ou à l’aide de learningPath |
| filter.learnerState | inscrit, démarré, terminé, non inscrit | Utilisation de texte d’interface utilisateur tel que En cours ou Non inscrit |
| filter.duration.range | Tableau/liste de plages numériques, par exemple 0-200,300-1200 ; la durée de l’objet d’apprentissage est décrite en secondes. Une limite négative devient 0 et les limites inversées sont permutées ; une valeur non numérique renvoie BAD\_REQUEST « Plage non valide » | Transmission des horodatages ou traitement de la longueur de l’horloge murale de la session en direct comme identique à la durée d’auto-apprentissage |
| filter.priceRange | Orthographe exacte des paramètres ; plages numériques | Utilisation du formulaire mal orthographié filter.price.range |
| filter.price | gratuit ou payant | Traitement d&#39;un objet payant visible comme acheté ou auquel une inscription automatique est autorisée |
| filter.loFormat | Activité, Mixte, Salle de classe, Auto-apprentissage, Salle de classe virtuelle | En supposant que les valeurs loFormat de sortie sont les valeurs d’entrée autorisées publiées |
| filter.skillName / filter.tagName | Noms configurés précis | Transmission des ID de compétence où les noms sont demandés |
| filter.skill.level | Valeurs de niveau configurées | En supposant un numéro de niveau, vous identifiez un niveau de compétence global. |
| filter.cityName | Valeurs de ville de compte valides | Inventer une ville ; les valeurs inconnues sont rejetées |
| filter.lo.locationId | Valeurs de hiérarchie des paramètres régionaux par défaut du compte : pays, pays\|état, pays\|état\|ville | Transmission d’un nom de salle de classe ou invention d’un ID d’emplacement numérique ; découverte de valeurs via /data/filters?type=structuredLocations |
| filter.announcementsGroupes | ID de groupe d&#39;annonces disponibles pour cet élève | Le traiter comme un filtre sur tout groupe d’utilisateurs de compte arbitraire |
| langue | Langues prises en compte dans la recherche d’élèves, par exemple en, fr | En supposant qu’il translate des métadonnées ou modifie l’autorisation |
| sortLanguage | Préférence d’ordre des langues, au plus 4 ; exemple fr-FR. Une valeur non prise en charge est rejetée | Confondre ceci avec les chaînes locales localizedMetadata telles que fr\_FR ou supposer qu&#39;il crée des traductions |
| filter.creationDate.range | Exactement deux horodatages ISO 8601 dans une plage | Plus de deux valeurs, horodatages non valides, limites inversées ou utilisation en tant que filtre Modifié depuis |
| filter.jobAidType | AI\_COACH ; significatif pour les requêtes jobAid | Attente de voir les requêtes de cours se transformer en assistances à la tâche d’AI Coach |
| filter.alternateCompleteLoo.mode | union ou intersection de résultats de fin alternative avec des résultats normaux | Traiter cela comme une modification d’achèvement |
| filter.alternateCompleteLo.exclude | Seule l’option Terminé est publiée ; le mode doit également être défini | Fourniture d&#39;une exclusion sans mode |

Utilisez des limites de plage non négatives et bien formées et validez-les localement. Certaines valeurs mal formées sont rejetées, tandis que certaines valeurs de filtre peuvent être normalisées ou non appliquées en fonction du rôle/chemin d’accès. HTTP 200 seul ne prouve pas qu&#39;un filtre mal orthographié/non pris en charge a contraint les données comme prévu.

### Exemples d’élèves

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Pour lire l’inscription personnelle d’un élève pour un cours répertorié, utilisez `include=enrollment` sur la demande détaillée de l’objet d’apprentissage (point de terminaison 4).

### Exemples d’administrateur

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

Une demande d&#39;administration n&#39;est pas un audit de disponibilité spécifique à l&#39;élève et ne renvoie pas la relation d&#39;inscription d&#39;élève uniquement. Utilisez le contexte d&#39;élève pertinent ou une opération d&#39;inscription/de création de rapports administrative documentée séparément pour cette question.

### Réponse et résultats vides

Chaque élément de liste utilise la structure d’objet d’apprentissage décrite à la section 5. Les ressources incluses sont jointes par type et par id. Les résultats de l&#39;élève peuvent inclure un nombre ; ne supposez pas que chaque liste administrative inclut un nombre identique ou qu&#39;il est toujours égal à data.length. Une page vide réussie peut signifier qu’aucun contenu accessible ne correspond, et non qu’il s’agit d’un jeton incorrect.

### Défaillances typiques

Valeurs autorisées incorrectes, ID non valides, ID trop nombreux, pagination non valide/négative, erreurs de chemin d’accès inclus, chemins d’accès loResources obsolètes/inaccessibles, filtres de ville/annonce non valides, signets incompatibles, plus de quatre langues de tri, plages de dates non valides, tri de la date d’échéance/d’inscription sans un élèveState approprié et tri de la date de création de l’assistance à la tâche non pris en charge. Voir le tableau des erreurs et les exemples de demandes incorrectes à la section 14.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de cocher Catalogues > Contenu et partage.
3. Demandez à l’auteur de confirmer la publication, la disponibilité des instances, les balises/compétences et les entrées linguistiques demandées.

## Point de terminaison 4 : obtenir une définition d’objet d’apprentissage et des ressources associées sélectionnées

**GET /learningObjects/{id}**

**Objectif :** une définition d&#39;objet d&#39;apprentissage et des ressources associées sélectionnées. **Rôles :** élève:read et administrateur:read. Ce guide couvre ces deux autorisations. Les autres étendues de rôle qui apparaissent dans la définition de l’API ne sont pas couvertes ici et ne signifient pas que ces rôles peuvent appeler les six autres opérations.

| Paramètre | Lieu | Obligatoire | Signification |
| --- | --- | --- | --- |
| l&#39;identifiant | Chemin | Oui | ID d’objet d’apprentissage public, par exemple cours 77341 |
| inclure | Requête | Non | Chemins de relation LO valides pour le rôle effectif |

Aucun filtre de liste, tri ou pagination n’est publié pour cette opération. Une lecture de détails ne peut pas être convertie en une lecture d’administrateur spécifique à l’élève en ajoutant un ID utilisateur.

### Exemple d’élève

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Exemple d’administrateur

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

La visibilité de l’accès des élèves est vérifiée. Un objet d’apprentissage invisible peut être signalé comme OBJECT\_DOESNT\_EXIST au lieu d’exposer s’il existe un enregistrement masqué. Les lectures administrateur fonctionnent toujours au sein du compte autorisé, pas entre les comptes, et ne gagnent pas les champs réservés aux élèves simplement en les incluant.

Utilisez cette opération pour charger une page de détails sélectionnée après la liste, plutôt que d&#39;émettre un appel de détails pour chaque fiche de liste. Pour inspecter les badges configurés, suivez instances.badge ; pour inspecter les badges **gagnés**, utilisez les points d&#39;entrée userBadge, qui ne font pas partie de cette famille.

### Défaillances typiques

ID numérique vide, préfixe/casse incorrect, ID d’objet d’apprentissage incorrect, chemin d’inclusion non valide, inclusion trop profonde, compte/région incorrect, objet d’apprentissage inconnu ou inaccessible et rôle/portée insuffisant. Les erreurs d’objet d’apprentissage manquantes/invisibles utilisent généralement HTTP 400 avec OBJECT\_DOESNT\_EXIST, et non un style REST 404. Voir la section 14 pour la mise en garde relative à la structure des réponses aux erreurs.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’accès de l’élève au catalogue/contenu prévu.
3. Demandez à l&#39;auteur de vérifier la publication, le cycle de vie et l&#39;instance de cours ou de programme d&#39;apprentissage sélectionnée.

## Point de terminaison 5 : récupérer les objets d’apprentissage associés pour l’élève authentifié

**GET /learningObjects/{id}/relatedLO**

**Objectif :** récupérer les objets d’apprentissage associés pour l’élève authentifié. **Étendue :** élève:read uniquement. **Administrateur :** non pris en charge dans la référence API Swagger. **Renvoie :** la liste LO, éventuellement les ressources incluses et meta.count.

### Paramètres

| Paramètre | Type | Obligatoire/par défaut | Rôle | Signification / valeurs autorisées |
| --- | --- | --- | --- | --- |
| `include` | chaîne | Facultatif | Gestion | Ressources associées supplémentaires à retourner avec chaque objet d’apprentissage |
| `limit` | entier | Facultatif ; `5` | Gestion | Limite supérieure du nombre d’objets d’apprentissage associés renvoyés |
| `id` | chaîne | Obligatoire | Gestion | ID de l’objet d’apprentissage pour lequel les données sont demandées, sous réserve des autorisations de l’élève |
| `type` | chaîne | Facultatif ; `"recommendations"` | Gestion | Type d&#39;objets d&#39;apprentissage associés à récupérer. `recommendations` renvoie les objets d’apprentissage recommandés, tandis que `learningPrograms` renvoie les programmes d’apprentissage associés. Autorisé : `recommendations`, `learningPrograms`, `sourceAlternateLOs` |

### Modes de relation

| type | Signification | Dépendances/avertissements |
| --- | --- | --- |
| recommandations | Objets d’apprentissage associés recommandés ; valeur par défaut | Les données de recommandation doivent exister. Les candidats sont des objets d’apprentissage que l’élève peut voir et qui sont ouverts pour inscription ; les cours déjà contenus dans un programme d’apprentissage ou une certification source et les programmes d’apprentissage intégrés dans un autre sont supprimés |
| les programmes d’apprentissage | Programmes d’apprentissage associés | Dépend des relations configurées réelles et de la visibilité de l’élève ; pas un synonyme pour le contenu recommandé |
| sourceAlternateLO | Autres objets d’apprentissage sources visibles pouvant terminer l’objet d’apprentissage cible | Seules les cibles de cours et de programme d’apprentissage sont acceptées. Une autre configuration d&#39;achèvement doit exister. Au maximum 50 variantes visibles sont prises en compte |

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer la visibilité des élèves et la fonctionnalité de recommandation pertinente.
3. Demandez à l’auteur de vérifier les éléments publiés, les affectations de compétences/balises et le programme d’apprentissage applicable ou une autre configuration d’achèvement.

### Exemples

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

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

### Nombre, limites et résultats vides

- **limit**, et non page\[limit], contrôle le résultat top-N. La valeur par défaut est 5.
- L’API limite les recommandations et les résultats des programmes d’apprentissage à 10, même si une limite plus élevée est demandée. Il n&#39;y a pas de séquence de requête de curseur/décalage publiée pour cette opération.
- sourceAlternateLOs prend en compte au maximum 50 variantes visibles et n’est pas régi par la même limite inconditionnelle de 10 résultats. Aucun maximum supérieur portable n&#39;est établi par ce guide ; utilisez une petite limite positive et confirmez le déploiement cible si une liste alternative plus longue est requise.
- meta.count est calculé avant que le résultat ne soit coupé à la limite ; il peut dépasser data.length. Pour les alternatives sources, il ne s’agit pas de la preuve d’un décompte exhaustif à l’échelle du compte.
- Aucun candidat associé ou aucun candidat visible ne peut produire une liste vide réussie avec le nombre 0. Il ne s’agit pas en soi d’un échec d’authentification. `limit=0` renvoie une liste de données vide tandis que `meta.count` signale toujours le nombre de candidats.
- Les éléments renvoyés nécessitent toujours leurs propres vérifications d&#39;instance/d&#39;inscription. Une recommandation n’est pas une inscription, un prérequis rempli ou un droit d’achat.
- Les autres objets d’apprentissage sources ne sont pas identiques à **alternateCompletions**, qui décrit la relation d’achèvement de remplacement réelle d’un élève sur un objet d’apprentissage.

### Demandes incorrectes

Les identifiants d’objet d’apprentissage incorrects, les valeurs de type inconnues, un identifiant source non valide, des chemins d’inclusion non valides et une cible certification/jobAid non prise en charge avec type=sourceAlternateLO peuvent échouer. L&#39;erreur cible de remplacement utilise BAD\_REQUEST et explique que les alternatives sont prises en charge uniquement pour les cours et les programmes d&#39;apprentissage. Un ID d&#39;objet d&#39;apprentissage source inconnu renvoie HTTP 400 « ID d&#39;objet d&#39;apprentissage non valide » pour type=recommandations. Utilisez des limites d&#39;entier positives ; une limite négative renvoie un HTTP 400 générique lorsque des candidats existent et n&#39;est pas une méthode prise en charge pour demander tous les résultats. Un jeton d’administration n’est pas accepté simplement parce que son propriétaire a également un rôle d’élève dans l’interface utilisateur.

## Point de terminaison 6 : GET /learningObjects/isMemberOfVisibleCatalogues

**Objectif :** pour un lot de **ID de cours** publics, indiquez si chaque cours est membre d&#39;un catalogue visible par l&#39;élève authentifié, directement dans un catalogue activé partagé ou via le catalogue par défaut du compte.

**Étendue :** élève:read uniquement. **Administrateur :** non pris en charge. **Il s&#39;agit d&#39;un abonnement uniquement, et non d&#39;une vérification d&#39;autorisation ou d&#39;inscription complète.**

| Paramètre | Lieu | Type | Obligatoire | Règles |
| --- | --- | --- | --- | --- |
| id | Requête | ID de cours public séparés par des virgules | Oui | Non vide ; au maximum 10 ID envoyés ; chacun doit avoir un format de cours valide :`<id>` |

Aucun ID utilisateur include, sort, pagination, body ou cible n’est publié.

### Requête

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### Réponse : une carte directe

```json
{
  "course:77341": true,
  "course:77342": false
}
```

Il ne s’agit pas d’une ressource de catalogue, d’objet d’apprentissage ou de tableau de données. L&#39;ordre des touches n&#39;a pas de sens.

### Interprétation exacte

- Chaque ID de cours demandé unique et bien formé est conservé comme clé de résultat ; les doublons sont réduits à une seule clé.
- Un ID de format valide qui n&#39;est pas membre, est introuvable ou appartient à un autre compte est mappé à **false**. L’API renvoie la valeur false lorsqu’aucun résultat d’appartenance n’est trouvé, plutôt que de supprimer la clé ou de renvoyer la valeur null.
- Cette ambiguïté délibérée signifie que false n&#39;est **pas la preuve que le cours n&#39;existe pas globalement**.
- true n’est pas une preuve que le cours est publié, actuellement inscriptible, auto-inscriptible, payant, dispose de places, a une échéance d’inscription ouverte, remplit les conditions préalables ou peut être lancé par cet élève.
- Il ne s’agit pas d’une API de visibilité par lot générale pour learningProgram, certification ou jobAid. Ces préfixes sont rejetés même si d’autres points de terminaison LO les prennent en charge.

### Ordre de validation et demandes incorrectes courantes

1. Les identifiants manquants sont rejetés en tant qu’erreur de paramètre obligatoire. ids= est explicitement rejeté comme entrée non valide/vide.
2. L’API supprime les valeurs en double avant de vérifier le format et le type de chaque ID. Les jetons mal formés ou les préfixes de non-cours sont rejetés avant la validation de la taille du lot.
3. La limite d’ID compte les ID soumis séparés par des virgules. Conservez la **liste soumise** à 10 ou moins, y compris les doublons ; n&#39;utilisez pas la déduplication pour contourner le plafond.
4. Ce n’est qu’ensuite que l’appartenance au catalogue est résolue dans le compte de l’appelant et le contexte de l’élève.

| Requête incorrecte | Pourquoi c’est faux |
| --- | --- |
| ?ids=\[« course:77341 »,« course:77342« ] | La syntaxe du tableau JSON n’est pas au format de liste de requête ; les crochets/guillemets deviennent des jetons mal formés |
| ?ids=77341 | Préfixe de cours public manquant |
| ?ids=learningProgram:9102 | Famille LO valide ailleurs, mais non prise en charge par ce point d’entrée de cours uniquement |
| ?ids=course:77341,,course:77342 | Jeton vide/mal formé ; ne générez pas de virgules doubles. |
| Plus de 10 valeurs envoyées | Extrémité du lot, même en cas de doublons |
| Add userId=personElse | Aucun paramètre utilisateur cible n’est publié ; il ne modifie pas l’élève authentifié |

Utilisez un générateur d’URL/de requêtes et joignez les ID validés par des virgules. Traitez une requête 400 entière comme une erreur d’entrée, et non comme un mappage dans lequel tous les cours doivent être marqués comme faux. Ne remplacez jamais un appel qui a échoué par un faux mappage créé avec succès.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l’administrateur de confirmer l’appartenance au catalogue, l’état activé, le partage et l’itinéraire de catalogue par défaut pour l’élève.
3. Confirmez l&#39;identité du cours ; l&#39;adhésion n&#39;est pas une garantie de publication ou de disponibilité des inscriptions.

## Point de terminaison 7 : POST /learningObjects/query

**Objectif :** exécutez une requête d’objet d’apprentissage d’élève en lecture seule avec des filtres dans un corps JSON. Elle est utile pour les filtres et les charges complexes qui sont gênants ou trop longs pour une URL de GET. Elle renvoie la même famille de ressources objet d&#39;apprentissage que la liste de GET de l&#39;élève, et non une ressource nouvellement créée.

**Étendue :** élève:read uniquement. **Administrateur :** non pris en charge. Pour les requêtes d’administration prises en charge, utilisez GET /learningObjects et le jeu de paramètres d’administration. N’envoyez pas de jeton d’administration à cette opération et attendez-vous à une exportation d’administrateur.

### Paramètres d’URL par rapport aux champs du corps

| Où | Noms | Règle |
| --- | --- | --- |
| requête URL | include, page\[curseur], page\[limite], sort | Placez ces commandes dans l’URL. Les valeurs de l’URL remplacent toutes les valeurs correspondantes dans le corps |
| Corps du fichier JSON | Touches de filtre en pointillés plats, ID, langue, sortLanguage, filtres complexes pris en charge | Utilisez des tableaux/booléens/objets JSON réels, et non des chaînes séparées par des virgules, sauf si le champ est une chaîne |
| En-têtes | Autorisation, Accepter, Type de contenu | Utiliser le type de média de la Section 4 |

**Le corps est un objet JSON plat, pas une structure de réponse de données/type/attributs JSON:API.** Une propriété nommée filter.catalogIds est une clé littérale ; ne la transformez pas en objet filtre imbriqué.

Le corps est facultatif dans l’API ; aucun filtre ne désigne les valeurs par défaut, y compris course comme type d’objet d’apprentissage par défaut. Ne dépendez pas du rejet de clés corporelles inconnues. Un champ mal orthographié ou un corps mal enveloppé peuvent ne pas appliquer les filtres prévus sur certains déploiements.

Envoyez la requête d’objet d’apprentissage en tant qu’objet JSON plat, comme indiqué dans l’exemple. Placez `include`, `sort`, `page[cursor]` et `page[limit]` dans l’URL. N&#39;utilisez pas un wrapper `data.attributes` ou un champ de corps nommé `pageLimit` pour contrôler cette requête.

### Champs de filtre principaux

Les filtres de GET d’élève partagé conservent les significations et les contraintes décrites à la section 9. Les principaux formulaires JSON sont les suivants :

| Incrustation Corps | Type JSON | Valeurs/règles |
| --- | --- | --- |
| filter.loTypes | Tableau de chaînes | course, learningProgram, certification, jobAid ; valeur par défaut course |
| filter.catalogIds | Tableau de chaînes | ID de catalogue dans le compte/contexte de l’élève |
| filter.learnerState | Tableau de chaînes | inscrit, démarré, terminé, non inscrit |
| filter.bookmarks | Booléen | true sélectionne le chemin d’accès distinct aux signets ; ne le combine pas avec d’autres filtres |
| filter.cityName | Tableau de chaînes | Noms de ville de compte valides |
| filter.lo.locationId | Tableau de chaînes | Valeurs d’emplacement hiérarchiques issues de structuredLocations |
| filter.announcementsGroupes | Tableau de chaînes | ID de groupe d&#39;annonces disponibles pour cet élève |
| filter.skillName | Tableau de chaînes | Noms de compétence configurés exacts |
| filter.skill.level | Tableau de chaînes | Niveaux de compétence, par exemple \[« 2 »] |
| filter.tagName | Tableau de chaînes | Noms de balises configurés exacts |
| langue | Tableau de chaînes | Recherche de valeurs de langue, par exemple \[« en »,« fr »] |
| id | Tableau de chaînes | Au maximum 10 identifiants d’objet d’apprentissage publics ; recherche directe plutôt qu’une intersection de recherche arbitraire |
| filter.duration.range | Tableau de chaînes | Plages de durées numériques, par exemple \[« 0-200 »,« 300-1200 »] |
| filter.priceRange | Tableau de chaînes | Fourchettes de prix numériques, par exemple \[« 0-200 »] |
| filter.price | String | gratuit ou payant |
| filter.loFormat | Tableau de chaînes | Activité, Mixte, Salle de classe, Auto-apprentissage, Salle de classe virtuelle |
| filter.jobAidType | String | AI\_COACH ; significatif pour jobAid |
| filter.ignoreHigherOrderLOEnenrollment | Booléen | Contrôle si les cours d&#39;un programme d&#39;apprentissage ou d&#39;une certification parent apparaissent dans la recherche d&#39;élèves |
| filter.ignoreEnhancedLP | Booléen | Vrai par défaut ; faux pour inclure les programmes d’apprentissage améliorés |
| filter.excludeAdaptiveLps | Booléen | Exclure les programmes d’apprentissage adaptatifs dans la recherche d’élèves prise en charge |
| filter.excludeIgnoredRecommendations | Booléen | Exclure les objets d&#39;apprentissage de recommandation ignorés par l&#39;élève |
| filter.creationDate.range | Tableau de exactement deux chaînes d’horodatage | Début/fin ISO 8601 ; il s’agit de l’heure de création et non d’un point de contrôle incrémentiel à date modifiée |
| sortLanguage | Tableau de chaînes | Au maximum quatre valeurs de classement linguistique |
| filter.alternateCompleteLoo.mode | String | union ou intersection |
| filter.alternateCompleteLo.exclude | String | terminé uniquement ; mode requis |

### Filtres et dépendances complexes

| Incrustation Corps | Forme | Règles/avertissements |
| --- | --- | --- |
| filter.author | Tableau d’objets avec authorId et authorType | Utilisez interne ou externe. Envoyez des objets author et non une liste de chaînes. L’API refuse de combiner des auteurs internes et externes dans une seule demande (INCORRECT\_FILTER) |
| filter.recommendationProducts | Tableau d’objets de produit | L&#39;exemple public utilise le nom et les niveaux ; nécessite des critères configurés valides |
| filter.recommendationRoles | Tableau d’objets de rôle | L&#39;exemple public utilise le nom et les niveaux ; nécessite des critères configurés valides |
| filter.advanced.catalogLabel | Tableau de tableaux d&#39;identifiants de valeurs de libellés de catalogue | OU à l&#39;intérieur d&#39;une ligne, ET entre les lignes ; les étiquettes doivent exister et être utilisées |
| filter.advanced.tagName | Tableau de tableaux de chaînes de balises exactes | OU à l’intérieur d’une ligne, ET entre les lignes |
| filter.availability | Tableau de chaînes | seatAvailable et/ou waitlistAvailable ; au plus deux valeurs. La disponibilité n&#39;est pas une place réservée ni une transaction d&#39;inscription |
| filter.session.range | Tableau de chaînes | Chaque valeur rejoint une heure de début et une heure de fin avec un tiret bas (startTime_endTime), toutes deux dans ISO 8601. La fin doit être postérieure au début, le début ne doit pas être antérieur et les deux peuvent être espacés d&#39;au plus 365 jours. Dans le cas contraire, la demande renvoie BAD\_REQUEST. Confirmez le format d’horodatage exact dans un compte de test avant de l’utiliser. |

La validation avancée des balises/étiquettes autorise au maximum **10 lignes AND** et **20 valeurs OR dans n&#39;importe quelle ligne**. Utilisez des lignes non vides ; le tableau externe regroupe les conditions, et non les catalogues. Par exemple, \[\[A,B],\[C,D]] signifie **(A OU B) ET (C OU D)**.

N&#39;utilisez pas `filter.effectiveModifiedDate.fromDate` et `filter.effectiveModifiedDate.toDate` comme raccourci de synchronisation des élèves. Ils sont acceptés, mais ne sont pas appliqués aux requêtes des élèves. Ils ne récupèrent donc pas uniquement les enregistrements modifiés. Utilisez une nouvelle numérisation ou un flux de synchronisation pris en charge séparément.

Utilisez uniquement les paramètres décrits pour le point de terminaison et le rôle. Consultez la référence de l’API Swagger ou contactez le support Adobe Learning Manager avant d’utiliser un filtre dont le format n’est pas spécifié.

### Rechercher des cours

Commencez par cette demande dans la vue **Élève** de la [référence API Swagger régionale](#test-in-the-swagger-api-reference). Autoriser en tant qu’élève inscrit. Saisissez `page[limit]` et `sort` dans les champs de requête, puis collez uniquement le fichier JSON dans le champ du corps. Aucun ID de catalogue, balise ou autre valeur spécifique au compte n’est requis pour cette première requête.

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

La réponse répertorie les cours disponibles pour cet élève. Une liste vide signifie qu’aucun cours ne correspond ou n’était disponible pour l’élève. Pour tester une requête filtrée, ajoutez `"filter.catalogIds": ["123"]` au même objet JSON et remplacez `123` par un ID renvoyé par `GET /catalogs` pour le même élève.

### Balises ET/OU avancées

Utilisez le même point de terminaison de POST et le même accès d&#39;élève pour les exemples restants. Collez un corps JSON à la fois. Remplacez les exemples de balises, les ID d’étiquette et les ID d’auteur par des valeurs du même compte.

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

Cela demande une correspondance de cours (Sécurité OU Confidentialité) AND (Fondation OU Intermédiaire), sous réserve de la visibilité de l’élève. Il ne crée pas de balises et ne modifie pas le cours.

### Libellés de catalogue avancés

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

Les identifiants d’étiquette ci-dessus illustrent le format dans l’exemple public, et non les ID existants dans votre compte. Découvrez les valeurs valides et assurez-vous que les étiquettes de catalogue sont configurées et utilisées. Une requête d’étiquette peut échouer même lorsque l’élève peut récupérer le cours.

### Exemples d’auteur et de disponibilité

Pour filtrer par auteur, utilisez les ID d&#39;auteur réels et le `authorType` correspondant. Conservez tous les auteurs dans une demande du même type.

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

Utilisez l’exemple de disponibilité seul. Demandez à l’administrateur ou à l’auteur de confirmer que l’élève peut accéder à un cours en salle de classe ou en salle de classe virtuelle avec des places ou une liste d’attente. Une demande valide ne peut renvoyer aucune correspondance.

### Pagination d’une requête POST

Conservez le corps du filtre d’origine pour chaque page et conservez les mêmes paramètres de tri/inclusion. Extrayez le curseur du lien suivant de la réponse ; recréez l’URL du POST avec ce curseur. Ne suivez pas un lien comme GET et perdez accidentellement le corps.

Lors du stockage des résultats, faites correspondre les enregistrements par type et par ID, vérifiez les erreurs de réponse et évitez de stocker le même enregistrement deux fois. Revérifiez un ensemble de données modifié selon les besoins ; la pagination ne fournit pas un instantané permanent et ne garantit pas que chaque enregistrement apparaît exactement une fois.

### Défaillances typiques

Rôle/portée incorrect, JSON mal formé, forme de corps incorrecte, types de valeurs JSON incorrects, types/états/prix/diffusion autorisés incorrects, lots d’ID excessifs, erreurs de chemin d’accès inclus, chemins de ressources obsolètes, filtres de ville/annonce incorrects, types d’auteurs mixtes, accès aux étiquettes non disponible, expressions ET/OU surdimensionnées, langues de tri trop nombreuses, plages de dates/sessions incorrectes, valeurs de disponibilité non valides et filtres de signets incompatibles.

### Résolution d’une erreur de requête

1. Vérifiez l&#39;état/le message de la réponse et suivez les étapes correspondantes dans [Résoudre les erreurs](#troubleshoot-errors). Confirmez les autorisations du point de terminaison et demandez un exemple avant de réessayer.
2. Demandez à l&#39;administrateur de vérifier l&#39;accès au catalogue, les libellés, les emplacements et les groupes d&#39;annonces utilisés par la requête.
3. Demandez à l’auteur de confirmer les balises, les compétences, la publication et les paramètres de langue pour le contenu prévu.

## Résolution des erreurs

Vérifiez l’état HTTP et les informations d’erreur renvoyées avec la demande. Une réponse d&#39;erreur contient l&#39;état HTTP, un `title` et un message `source.info` avec les détails. Un champ `code` est renvoyé uniquement lorsque le titre est `Object doesn't exist` et quelques réponses ajoutent `meta` ou `errors` détails. Faites correspondre le statut et `title` aux étapes ci-dessous.

Les erreurs de validation de requête utilisent généralement HTTP 400 et les vérifications de rôle d’API utilisent HTTP 401. Les défaillances de service peuvent renvoyer d&#39;autres états, y compris HTTP 503 ; ne classifiez pas chaque 5xx comme réponse de passerelle uniquement. Inspect affiche le statut HTTP réel et les champs d’erreur disponibles.

>[!IMPORTANT]
>
>Corrigez les échecs de validation identifiables avant de réessayer. Un HTTP 400 générique n&#39;identifie pas en lui-même la cause ; inspectez le message et la configuration cible plutôt que de supposer que chaque défaillance de ce type est permanente.

### Jeton d’accès ou problème de connexion (HTTP 401 ; titre `Unauthorized Access` ou `Execution Error`)

1. Vérifiez que la demande inclut `Authorization: Bearer <access-token>` et que le jeton appartient au compte régional approprié. Actualisez un jeton expiré via le flux OAuth pris en charge.
2. Demandez à l&#39;**administrateur d&#39;intégration** d&#39;ouvrir **Applications**, sélectionnez l&#39;application et vérifiez ses autorisations d&#39;élève ou d&#39;administrateur. Demandez à l&#39;**administrateur** de confirmer que la personne autorisant l&#39;application dispose du rôle requis et d&#39;un compte actif.
3. Appelez `GET /user` avec le jeton pour confirmer l’utilisateur connecté avant de répéter la demande d’origine. Un auteur n’a pas besoin de modifier le contenu du cours pour résoudre un problème de jeton.

### L&#39;application n&#39;est pas autorisée à utiliser cette opération (HTTP 401 ou HTTP 403)

1. Vérifiez le tableau d&#39;autorisations du point de terminaison. Un jeton d’élève ne devient pas un jeton d’administrateur lorsque vous modifiez un ID utilisateur dans l’URL. Un jeton dont les autorisations ne correspondent pas au rôle requis par le point de terminaison est rejeté avec HTTP 401.
2. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier les autorisations de l&#39;application dans **Applications**. Demandez à l&#39;**administrateur** de confirmer le rôle d&#39;utilisateur prévu dans **Utilisateurs** et l&#39;accès approuvé pour cette intégration.
3. Utilisez une opération prise en charge pour ce rôle. N’accordez pas un accès plus large aux élèves ou ne modifiez pas le partage de catalogue simplement pour contourner une restriction de point d’entrée.

### L&#39;enregistrement est indisponible (HTTP 400 ; titre `Object doesn't exist`)

1. Vérifiez l’hôte et le compte régionaux, puis copiez l’ID à partir d’une réponse de liste autorisée. Utilisez l’ID complet et le type de ressource approprié. Un enregistrement manquant ou masqué renvoie HTTP 400 au lieu de 404.
2. Demandez à l&#39;**administrateur** de confirmer que l&#39;utilisateur ou l&#39;élément existe dans le compte et que l&#39;élève dispose de l&#39;accès prévu. Pour le contenu du catalogue, cochez **Catalogues > Contenu**, l&#39;état du catalogue et **Partager en interne** avec le groupe d&#39;utilisateurs approprié.
3. Demandez à l&#39;**auteur** de confirmer que le contenu est publié et que l&#39;instance prévue est disponible. Si l’enregistrement est supprimé intentionnellement, retiré ou n’est pas partagé avec cet élève, utilisez l’enregistrement disponible approprié au lieu de retenter le même ID.

### Informations requises manquantes (titres `Data object missing`, `Field Missing`, `Missing Param` ou `Missing Parameter`)

1. Comparez la demande avec l’exemple de point de terminaison. Fournissez les valeurs de chemin/requête requises et, pour `POST /learningObjects/query`, un corps JSON plat.
2. Pour obtenir des informations sur le cours ou l&#39;instance manquants, demandez à l&#39;**auteur** ou à l&#39;**administrateur** de confirmer le contenu et l&#39;instance prévus.
3. Envoyez la demande corrigée. La modification d’un paramètre d’interface utilisateur n’est pas requise lorsque le problème est simplement un paramètre ou un champ de corps omis.

### Une valeur ou un type de données n&#39;est pas accepté (titres `Field Type incorrect` ou `Incorrect field value`, ou autre HTTP 400)

1. Vérifiez le nom du champ, la casse, les valeurs autorisées et le type JSON dans la table de point de terminaison. Envoyez un nombre sous forme de nombre, un booléen sous forme de `true` ou de `false` et des ID sous forme de chaînes.
2. Si la valeur provient de la configuration du compte, demandez à l&#39;**administrateur** de confirmer le nom du champ et les choix autorisés. S&#39;il fait référence à un cours, un module, une compétence ou une instance, demandez à l&#39;**auteur** de vérifier que l&#39;élément est configuré comme prévu.
3. Récupérez les nouveaux ID via l’API de lecture appropriée et réessayez une fois la demande corrigée. Ne modifiez pas les paramètres de compte sans lien pour transmettre une valeur non valide.

### Aucun chemin d&#39;accès aux informations associées n&#39;est disponible (titre `Model path doesn't exist`)

1. Supprimez `include` et vérifiez que l&#39;appel de base a réussi. Vérifiez que le point de terminaison et le rôle prennent en charge `include`.
2. Utilisez les relations de réponse et le modèle dans la référence API Swagger pour ajouter une relation à la fois. Utilisez uniquement des noms de relation, et non `data`, `included`, des noms d&#39;attributs ou des ID.
3. Si le chemin d&#39;accès est valide mais qu&#39;une valeur associée est vide, demandez à l&#39;**auteur** de vérifier la compétence, le badge, l&#39;instance ou l&#39;association de contenu applicable. Demandez à l&#39;**administrateur** de vérifier l&#39;accès. Un changement de configuration ne peut pas rendre valide un nom de relation non pris en charge.

### Le chemin d&#39;accès d&#39;inclusion est trop long (titre `Model path too long`)

1. Comptez les noms des relations séparées par des points dans chaque chemin d’accès inclus séparé par des virgules. Limitez chaque tracé à sept segments.
2. Fractionner une longue demande en une inclusion plus petite et un appel détaillé pris en charge séparément. Conservez les mêmes autorisations de compte et d’utilisateur.
3. Aucune modification de l’interface utilisateur Administrateur ou Auteur n’est nécessaire pour la longueur du chemin. Confirmez l&#39;accès séparément si la demande plus courte ne peut toujours pas récupérer l&#39;élément associé.

### Trop d&#39;ID ont été fournis (titre `Bad request. Check url, params and headers` ; `source.info` : le nombre maximal d&#39;ID pouvant être transmis à la fois est de 10)

1. Comptez les ID envoyés, y compris les doublons. Limitez chaque demande à 10 identifiants au maximum et utilisez le format de liste exact requis par le point de terminaison.
2. Supprimez les entrées vides, les crochets ou les guillemets des listes de requêtes séparées par des virgules. Conservez les tableaux JSON réels uniquement là où le corps de la demande s’y attend.
3. Divisez les recherches plus importantes en lots. Aucun paramètre d’administrateur ou d’auteur n’augmente cette limite de demande.

### Le format de page demandé est trop grand (titre `Page limit exceeded`)

1. Définissez `page[limit]=10` et réessayez. Toute demande avec `include` est limitée à 10 enregistrements par page.
2. Conservez le même rôle, les mêmes filtres et les mêmes valeurs de continuation prises en charge lors de la lecture des pages suivantes. Vérifiez la référence de l&#39;API Swagger avant d&#39;utiliser une page plus grande sans `include`.
3. Aucun paramètre de contenu ne doit être modifié par un administrateur ou un auteur.

### Un champ sélectionné n&#39;est pas reconnu (titres `Incorrect field key` ou `Incorrect field value`)

1. Vérifiez `fields[resourceType]` et les noms de champ sélectionnés dans la référence API Swagger. Un attribut est lu à partir de `attributes` ; il ne s&#39;agit pas automatiquement d&#39;une relation `include`.
2. Pour le contenu translaté manquant, demandez à l&#39;**auteur** de vérifier l&#39;entrée de langue pour le cours ou le programme d&#39;apprentissage.
3. Corrigez la sélection ou supprimez-la pour inspecter la réponse standard. Une erreur de type orthographe ou ressource doit être corrigée dans la demande, et non en modifiant les autorisations d’un élève.

### L&#39;ordre de tri sélectionné n&#39;est pas pris en charge (titres `Incorrect sort field`, `Sort field not supported`, `Incorrect field value` ou `Field Type incorrect`)

1. Utilisez l’une des valeurs de tri répertoriées pour le point de terminaison et le rôle. Une valeur de tri en dehors de la liste autorisée renvoie le titre `Field Type incorrect`. Ne supposez pas que chaque tri prenne en charge un signe moins de début ou fonctionne avec chaque type d’objet d’apprentissage.
2. `dueDate` ou `dateEnrolled` sans inscription/début/fin `filter.learnerState` renvoie le titre `Incorrect field value`, et `dateCreated` avec `jobAid` renvoie le titre `Incorrect sort field`. Pour un tri par date d&#39;échéance ou date d&#39;inscription pris en charge, utilisez un filtre inscrit/en cours/terminé approprié. Demandez à l&#39;**administrateur** de vérifier l&#39;inscription de l&#39;élève et à l&#39;**auteur** de vérifier les dates d&#39;instance pertinentes lorsque les dates attendues sont manquantes.
3. Choisissez un autre tri pris en charge pour une combinaison non prise en charge. La modification de l&#39;échéance d&#39;un cours n&#39;active pas un tri non disponible pour ce point de terminaison ou ce rôle.

### Impossible de combiner les filtres ou une valeur de filtre est rejetée (titres `Incorrect filter`, `Field Unexpected`, `Incorrect field value` ou `Bad request. Check url, params and headers`)

1. Commencez par l’appel de base et ajoutez des filtres un par un. Suivez les règles de point de terminaison pour les ID, les signets, les types d’auteurs et les états des élèves. Le titre vous indique la zone : les auteurs internes et externes mixtes renvoient `Incorrect filter` ; `filter.availability` et plus de quatre valeurs `sortLanguage` renvoient `Incorrect field value` ; une ville inconnue, un groupe d&#39;annonces, une étiquette, une balise, une durée mal formée, un problème d&#39;ID, une valeur de pagination négative ou une plage de dates non valide renvoient `Bad request. Check url, params and headers`.
2. Demandez à l&#39;**administrateur** de vérifier les valeurs de compte utilisées par le filtre, telles que les groupes d&#39;utilisateurs, les audiences des annonces ou les étiquettes. Demandez à l&#39;**auteur** de confirmer les balises, compétences ou affectations d&#39;auteur pertinentes.
3. Utilisez des demandes distinctes pour les sélections incompatibles. Un paramètre d’interface utilisateur ne peut pas rendre valide une combinaison de filtres non prise en charge.

### Le corps, la méthode ou les en-têtes de la requête sont incorrects (HTTP 400 ; d’autres états HTTP peuvent également se produire)

HTTP 400 peut utiliser `Method Not Supported`, `Unsupported Media Types`, `Missing Parameter` ou `Invalid format supplied for attributes/body, please check your input payload`. Corrigez la demande en fonction du titre et des informations renvoyés.

1. Vérifiez la méthode HTTP, l&#39;URL, l&#39;en-tête `Accept` et l&#39;exemple de requête du point de terminaison. Pour la requête de POST, utilisez le type de contenu requis et un fichier JSON valide.
2. Ne déplacez pas les paramètres de requête dans un corps JSON et n&#39;ajoutez pas d&#39;enveloppe `data` au corps plat de la requête POST.
3. Aucune modification du contenu Auteur ou Administrateur n’est requise. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier un proxy ou un intergiciel uniquement s&#39;il réécrit la méthode, les en-têtes ou le corps.

### Les demandes sont limitées (HTTP 429)

1. Suspendre les demandes et suivre `Retry-After` (le nombre de secondes à attendre) lorsqu&#39;il est renvoyé. Une requête limitée renvoie HTTP 429 avec le corps `{"message":"429 Too many requests"}` et les en-têtes `Retry-After`, `x-rate-limit` et `x-burst` ; elle n&#39;utilise pas le format d&#39;erreur standard. Les taux dans [les taux de demande publiés](#advertised-request-rates) sont des étiquettes de référence et la limite appliquée peut différer.
2. Demandez à l&#39;**administrateur d&#39;intégration** de vérifier les tâches parallèles, les interrogations répétées et d&#39;autres applications utilisant le même compte. Réduisez les demandes parallèles et utilisez la pagination ou les lots dans les limites prises en charge.
3. Réessayez avec un délai limité. Un auteur n’a pas besoin de modifier le contenu d’apprentissage.

### Impossible de terminer la demande (titre `An internal error occurred` ou HTTP 5xx)

1. Enregistrez l’état de la réponse, le message d’erreur et l’ID de la demande. Supprimez les jetons, les secrets, les URL signées et les données personnelles avant de partager les diagnostics.
2. Pour une réponse HTTP 5xx, réessayez après une courte attente limitée. Pour un HTTP 400 avec le titre `An internal error occurred` (par exemple, une demande d&#39;élève pour un catalogue invisible ou inconnu), corrigez l&#39;ID ou la configuration de partage ; répéter la demande sans la modifier ne permet pas de résoudre le problème. Un échec inattendu peut également renvoyer HTTP 400 avec le titre `Generic Error. Check your input.`
3. Demandez à l&#39;**administrateur** de vérifier l&#39;enregistrement cible et à l&#39;**auteur** de vérifier le contenu associé lorsque le message identifie un problème de contenu. Si le problème persiste, contactez l’assistance Adobe Learning Manager en précisant la demande et la réponse expurgées.

### Un catalogue ou un cours est manquant dans les résultats de l’élève

1. Confirmez l&#39;appelant avec `GET /user`. Commencez par une simple requête, demandez le `filter.loTypes` prévu et utilisez `filter.ignoreEnhancedLP=false` lorsque des programmes d&#39;apprentissage améliorés sont nécessaires.
2. Demandez à l&#39;**administrateur** de vérifier **Catalogues > Contenu**, confirmez que le catalogue est activé et cochez **Partager en interne** pour le groupe réel de l&#39;élève. Vérifiez également le catalogue par défaut et tout autre catalogue donnant accès.
3. Demandez à l&#39;**auteur** de confirmer que le cours ou le programme d&#39;apprentissage est publié et que l&#39;instance prévue est disponible. Répétez la demande de l&#39;élève après l&#39;enregistrement des paramètres prévus ; un résultat administrateur n&#39;est pas un aperçu de l&#39;élève.

### Un cours visible ne peut pas être inscrit à

1. Lisez le cours et l’instance prévus. Un résultat d&#39;appartenance au catalogue de `true` ne confirme pas que l&#39;inscription est disponible.
2. Demandez à l&#39;**administrateur** de vérifier l&#39;inscription existante de l&#39;élève, la disponibilité de l&#39;instance, les limites de places, les échéances et tout workflow d&#39;accès payant ou d&#39;approbation.
3. Demandez à l&#39;**auteur** de vérifier le type d&#39;inscription et les conditions préalables requises dans les paramètres du cours. Utilisez le flux d&#39;inscription pris en charge pour ces paramètres ; n&#39;essayez pas de les contourner avec un appel de catalogue ou de visibilité.

### Un filtre de libellé de catalogue, d’emplacement ou d’annonce est rejeté

1. Utilisez les valeurs disponibles dans le compte. Vérifiez le nom exact du filtre et supprimez les filtres indépendants lors du test. Pour les étiquettes/balises avancées, limitez-les à 10 groupes ET et à 20 choix par groupe.
2. Demandez à l&#39;**administrateur** de confirmer les étiquettes de catalogue configurées (**Paramètres > Étiquettes de catalogue**) et si les étiquettes sont affichées (**Paramètres > Général > Afficher les étiquettes de catalogue**), ou les emplacements de salle de classe et les audiences d&#39;annonce pertinents pour la demande.
3. Pour les balises ou les filtres de compétence, demandez à l&#39;**auteur** de vérifier les balises et les compétences attribuées au contenu. Corrigez les valeurs inconnues dans la demande ; la modification d’un cours n’active pas un filtre non pris en charge.

### Exemples de réponse

Utilisez l’état HTTP et les détails de la réponse pour choisir les étapes de dépannage appropriées. L’exemple ci-dessous montre une réponse d’erreur. Une réponse vide réussie n’a pas besoin d’être analysée au format JSON.

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. Notes d’utilisation importantes

1. **Les opérations de groupes de balises de catalogue ne correspondent pas à un modèle d&#39;autorisation uniforme.** Quatre prennent en charge les élèves et les administrateurs ; trois sont réservés aux élèves. Vérifiez à nouveau la matrice des rôles lors de la modification des jetons.
2. **La requête LO par défaut renvoie uniquement les cours.** Un catalogue apparemment incomplet est souvent une valeur filter.loTypes manquante.
3. **Programme d’apprentissage est le nom de l’API pour le parcours d’apprentissage.** La nomenclature de l’interface utilisateur ne renomme pas les ID, les valeurs autorisées pour les paramètres ni le loType de la ressource, qui reste learningProgram.
4. **Les ID connus n&#39;accordent pas l&#39;accès.** Les requêtes d’ID d’élève sont filtrées par visibilité et les lectures détaillées peuvent signaler les objets d’apprentissage masqués comme inexistants.
5. **L’abonnement, la visibilité, l’éligibilité et la consommation sont des vérifications distinctes.** N&#39;utilisez jamais membership=true comme unique raison pour activer l&#39;inscription ou le lancement.
6. **L&#39;abonnement est un cours seulement et délibérément ambigu pour faux.** Les ID de compte inconnus et autres ne permettent pas de savoir si un cours existe.
7. **Une réponse de l’administrateur n’est pas un aperçu de l’élève.** L’inscription personnelle et plusieurs champs d’élève ne sont pas publiés dans le modèle d’administration.
8. **La publication n&#39;est pas disponible pour l&#39;instance.** Les délais d’inscription, la politique de retrait, les places, l’approbation, l’accès payant, les conditions préalables et l’état de l’instance de cours s’appliquent toujours.
9. **La visibilité du catalogue peut avoir plusieurs itinéraires.** Le catalogue par défaut, un autre catalogue partagé et l&#39;inscription d&#39;élève existante peuvent expliquer les différences après la modification d&#39;un catalogue personnalisé.
10. **La mise hors service est configurable.** La documentation publique de l&#39;interface utilisateur décrit le paramètre **Retirer** qui contrôle si les élèves inscrits conservent l&#39;accès.
11. **Les indicateurs de catalogue ne sont pas interchangeables.** Activé, listable, interrogeable en interne et par défaut, décrivent chacun des éléments différents ; ne créez pas d’autorisation à partir d’une valeur booléenne.
12. **Aucune traduction n&#39;est implicite.** Les métadonnées doivent être créées pour les paramètres régionaux ; le filtrage de langue et sortLanguage ne le translatent pas.
13. **Les noms LO sont des attributs localisés.** Une recherche de nom d’attribut plat.name est incorrecte pour les objets d’apprentissage, même si le catalogue a un nom plat.
14. **Le texte au format de la page publiée et le comportement réel diffèrent.** Utilisez-en 10 de manière portable ; les pages sans inclusion plus grandes (jusqu’à 100) nécessitent une validation sur votre compte et une solution de secours. L’ajout de l’option inclure peut faire échouer un format de page précédemment valide.
15. **Les identifiants de lot sont toujours limités à 10.** Une page sans inclusion plus grande n’est pas une tolérance de recherche par lots plus grande.
16. **Les recherches avec ID explicite ne sont pas équivalentes à une recherche filtrée.** Ne comptez pas sur le respect de tous les autres filtres ou tris sur ce chemin.
17. **Les curseurs sont des jetons de continuation et non des abonnements.** Ils n’établissent pas de synchronisation incrémentielle durable, de snapshots stables ou de flux de suppression à l’échelle du compte.
18. **La pagination du POST doit préserver le corps du POST.** Un lien suivant ne remplace pas la payload de filtre d’origine.
19. **Les objets d’apprentissage associés sont de niveau supérieur, et non un catalogue paginé.** Le nombre peut dépasser la baie renvoyée ; les résultats dépendent des données et de la visibilité associées.
20. **Les valeurs manquantes ou vides sont normales.** Recherchez les champs manquants, nuls ou vides et les enregistrements associés non résolus, y compris les champs marqués comme **\[appliqué]**.
21. Les ressources **LO ne peuvent pas être incluses sans distinction dans les listes.** Les chemins loResources y sont obsolètes/inaccessibles ; utilisez des opérations prises en charge ciblées.
22. **Certains paramètres d&#39;administration sont annoncés mais ne sont pas appliqués en tant que filtres.** Voir la section 9.3 avant de les utiliser pour établir un rapport complet ; les valeurs non valides sont toujours rejetées.
23. **HTTP 200 n&#39;est pas l&#39;ensemble du critère de réussite.** Erreurs de métadonnées/ressources Inspect, liens suivants et ID requis manquants.
24. **HTTP 400 n&#39;est pas seulement une syntaxe incorrecte.** Il peut représenter des ressources masquées/manquantes ou un échec générique. Les formes de réponse d’erreur ne sont pas uniformes.
25. **Les images/liens de lancement peuvent être sécurisés ou temporaires.** Certaines URL de médias sont signées. Ne les conservez pas en tant que ressources publiques permanentes ni ne supprimez les signatures des requêtes.
26. **Les lectures de liste et de détail peuvent changer à différents moments.** Les mises à jour de contenu, les modifications de groupe, l’indexation et la mise en cache peuvent créer des incohérences temporaires. Relisez les détails et comparez les résultats ; aucun engagement de fraîcheur fixe n&#39;est publié ici.
27. **L&#39;API en lecture seule ne signifie pas la réutilisation illimitée des données.** Respectez les licences des élèves, la visibilité de l’audience, la confidentialité et les droits du contenu lors de la mise en cache/exportation.
28. **Une lecture de contenu n&#39;est pas une API d&#39;écriture.** La requête de mot de POST ne crée, n’inscrit, ne publie, ne partage, n’attribue ni ne termine rien.

### Comportement de l’interface utilisateur et comportement de l’API

| Observation de l’interface utilisateur | Interprétation de l’API | Réponse d’intégration correcte |
| --- | --- | --- |
| L’administrateur voit un cours, contrairement à la liste des élèves | Contexte différent, publication/partage, instance/politique de retrait ou actualisation de la recherche | Testez avec l’élève prévu, puis inspectez la configuration |
| Un cours apparaît dans un catalogue | L&#39;adhésion est établie dans cette perspective, pas nécessairement une autorisation d&#39;auto-inscription | Stratégie d’objet d’apprentissage/d’instance/d’inscription Inspect |
| Un programme d’apprentissage est visible dans l’interface utilisateur, mais absent d’une requête par défaut | Les propriétés loTypes=course par défaut et ignoreEnhancedLP=true peuvent masquer le type/la variante prévu | Définition explicite des loTypes et du comportement du programme amélioré |
| L’interface utilisateur propose un badge configuré sur un cours | La configuration de définition/d’instance de badge existe | Lire instances.badge pour la configuration ; userBadges pour l&#39;enregistrement Earned |
| L’interface utilisateur s’affiche en français, mais l’API affiche les métadonnées en anglais en premier | Les métadonnées contiennent des entrées de paramètres régionaux ; l’ordre des tableaux ne correspond pas au sélecteur de paramètres régionaux | Sélectionner délibérément l&#39;entrée de métadonnées localisées correcte et la procédure de secours |
| L’interface utilisateur permet à un auteur de modifier ou de prévisualiser un brouillon | Le workflow de création n’est pas la découverte de l’élève | N’utilisez pas les API du catalogue de l’élève en tant qu’aperçu/exportation de brouillon |
| Le cours comporte plusieurs instances/inscriptions | Une définition d’objet d’apprentissage et une inscription d’élève principal ne représentent pas chaque tentative | Utiliser les API d’instance/d’inscription pour le workflow complet |
| Un nouveau catalogue n’est pas visible pour les élèves | Le contenu existe, mais l’activation/le partage/l’appartenance à un groupe peut être incomplète | Vérifier toutes les étapes de configuration plutôt que de retenter indéfiniment la même demande |
| Un catalogue partagé en externe a été modifié de manière inattendue | Les mises à jour du propriétaire, les modifications locales, l’acceptation/l’expiration du partage ou les restrictions affectent le contenu acquis | Vérifier la configuration du partage des deux comptes et lire les ID des comptes de réception |
| Liste de catalogues et liste associée non acceptées | Différentes utilisations : parcourir l’inventaire par rapport aux relations top-N visibles | Ne vous attendez pas à une couverture ou une commande identique |

## Création de workflows communs

### Explorateur de catalogues des élèves

1. Authentifiez l’élève sous licence et appelez GET /catalogues.
2. Affiche uniquement les entrées de catalogue appropriées pour l’expérience ; ne réinterprète pas un indicateur de présentation en tant que décision d’autorisation.
3. Lors de la sélection du catalogue, appelez GET /learningObjects avec filter.catalogIds et les loTypes explicites. Décidez si des programmes d’apprentissage améliorés doivent être inclus.
4. Rendu des métadonnées localisées, des illustrations et des champs récapitulatifs disponibles. Résoudre les inclusions ciblées par type/id.
5. Continuez à utiliser le curseur renvoyé jusqu’à ce qu’il ne reste plus de page suivante, avec des repères de répétition du curseur et d’enregistrement en double.
6. Lors de la sélection d’un élément, récupérez les détails et les informations pertinentes sur l’instance/l’inscription avant de décider des actions à proposer.

**Dépendances :** catalogue activé/partagé ; élève dans le public visé ; contenu publié ; instances utilisables et fonctionnalités configurées. **Évitez :** un jeton d’administration derrière une interface utilisateur à l’attention des élèves, une demande détaillée par carte et la présentation de l’abonnement comme éligibilité à l’inscription.

### Inventaire du catalogue d&#39;administration

1. Utilisez admin:read sur les points d&#39;entrée de catalogue et d&#39;objet d&#39;apprentissage pris en charge.
2. Énumérer les catalogues avec pagination décalée et les objets d’apprentissage avec pagination du curseur, en demandant chaque type d’objet d’apprentissage prévu.
3. Normalisez les enregistrements par (type, id) ; un objet d’apprentissage peut apparaître dans plusieurs catalogues ; ne additionnez donc pas les nombres par catalogue comme des nombres d’objets d’apprentissage distincts.
4. Conservez l’état du catalogue, l’état de l’objet d’apprentissage, les entrées de paramètres régionaux et tous les avertissements renvoyés. N’inventez pas les champs d’élève uniquement manquants tels que la durée.
5. Démarrer une nouvelle séquence de demandes lors des exécutions suivantes et ajouter ou mettre à jour les enregistrements par (type, id) ; ces points de terminaison ne garantissent pas à eux seuls les modifications/suppressions depuis l&#39;exécution précédente.

**Dépendances :** contexte d&#39;administration pris en charge et accès au compte applicable. **Évitez :** les requêtes de POST pour les administrateurs, les filtres réservés aux élèves et en supposant qu&#39;un enregistrement d&#39;administrateur prouve qu&#39;un élève spécifique peut le voir.

### Contrôle en amont de l’abonnement au cours pour un widget d’élève

1. Validez localement les ID des candidats en tant qu’ID de cours public.
2. Supprimez localement les ID en double, puis effectuez un lot d’au plus 10 par demande.
3. Appelez isMemberOfVisibleCatalogues et mappez chaque clé renvoyée au candidat souhaité.
4. Utilisez ces résultats pour vérifier l’appartenance au catalogue uniquement. Utilisez les workflows de détails et d’inscription pris en charge pour vérifier la visibilité, l’inscription ou lancer la disponibilité.
5. En cas d’échec d’une demande, affichez un état indisponible/d’erreur plutôt que de traiter chaque élément comme faux.

**Dépendances :** contexte d&#39;élève autorisé valide. **Évitez :** l&#39;application de ce point de terminaison aux certifications, aux assistances à la tâche ou aux programmes d&#39;apprentissage.

### Découverte de l’apprentissage axée sur les compétences

1. Interrogation des objets d’apprentissage en utilisant des noms/niveaux de compétence exactement configurés ou des filtres complexes de POST pris en charge.
2. Incluez skills.skillLevel.skill pour résoudre le graphe de compétences réel.
3. Pour les programmes d’apprentissage et les certifications, la relation entre les compétences LO est documentée pour agréger les compétences sub-LO ; évitez de marcher aveuglément avec chaque enfant uniquement pour reconstruire le même ensemble.
4. Utilisez les API dédiées aux compétences des utilisateurs, en dehors de ce guide, lorsque vous avez besoin de crédits/progrès personnels plutôt que de balises de compétence de contenu.

**Dépendances :** associations de compétences créées et niveaux valides. **Évitez :** la confusion entre un badge de compétence configuré et un badge acquis.

### Découverte améliorée du programme d’apprentissage

1. Request filter.loTypes=learningProgram.
2. Définissez filter.ignoreEnhancedLP=false lorsque des programmes améliorés sont prévus.
3. Lisez isEnhancedLP, les sections, les sous-objets d’apprentissage et les champs de commande/prérequis où renvoyés.
4. Examinez séparément la visibilité des cours constitutifs ; le programme d’apprentissage parent ou le contrôle de recherche de l’élève de certification peut affecter l’affichage des cours composants.

**Dépendances :** fonctionnalités de compte, configuration, publication et partage du programme créé. **Évitez :** de remplacer learningProgram par learningPath dans la syntaxe de l’API.

### Panneau Contenu associé

1. Pour l’objet d’apprentissage sélectionné, appelez les objets d’apprentissage associés avec un type explicite et une limite modeste.
2. Effectuez normalement le rendu d’un état vide en l’absence de résultats associés visibles.
3. Séparez les recommandations, les programmes d’apprentissage associés et les autres objets d’apprentissage sources dans la logique de votre produit.
4. Lors de l’affichage des options de saisie semi-automatique, utilisez les types de cible pris en charge. La récupération des alternatives ne termine pas l’objet d’apprentissage cible.

**Dépendances :** données associées/de recommandation/de remplacement et visibilité de l’élève. **Évitez :** la création d&#39;une exportation de catalogue en bloc à partir d&#39;un point de terminaison de relation top-N.

### Navigation avancée à facettes par étiquettes

1. Découvrez les valeurs configurées valides et confirmez que les étiquettes de catalogue sont configurées et utilisées.
2. Générez le corps du filtre POST sous forme de touches pointillées littérales avec des tableaux imbriqués pour les expressions de Booléen.
3. Respectez les limites de 10 lignes ET et de 20 alternatives OU par ligne.
4. Envoi, tri, inclusion et pagination dans l’URL ; conservation du corps du filtre pour chaque POST de continuation.
5. Confirmez qu’un élément exclu/inclus connu se comporte comme prévu ; une réponse 200 ne peut pas remplacer la vérification de la sémantique du filtre.

**Dépendances :** étiquettes/balises créées et accès aux fonctionnalités pertinentes de l&#39;élève. **Évitez :** les lignes vides, les identifiants approximatifs, les types d&#39;auteurs mixtes et les objets de filtre imbriqués silencieusement.

### Aperçu du badge de préachèvement et confirmation des informations d’identification de post-achèvement

1. Dans les détails de l’objet d’apprentissage, lisez instances.badge ou le badge de niveau de compétence correspondant pour afficher la récompense configurée.
2. Une fois l’élève terminé, interrogez les badges utilisateur de l’élève à l’aide des autorisations API de badge documentées séparément.
3. Joignez le badge acquis à ses relations de définition/élève/modèle ; n’analysez pas les ID userBadge pour les ID objet d’apprentissage.

**Dépendances :** un badge configuré au niveau d’instance/de compétence approprié et la réussite sous-jacente réellement obtenue. **Évitez :** de traiter une pièce jointe de badge comme une preuve d’émission ou de traiter une URL JSON d’assertion comme un téléchargement d’image/de PDF baké prêt à l’emploi.

## Résoudre les problèmes et préparer le lancement

### Tableau de dépannage

| Symptôme | Explication probable | Éléments à vérifier |
| --- | --- | --- |
| Le jeton d’administration échoue sur la requête du POST | Aucune portée d’administrateur pour cette opération | Utiliser le GET d’administration pris en charge ou le workflow d’élève approprié |
| L’administrateur voit plus ou moins de contenu que l’élève | Sémantique rôle/visibilité différente | Public d’élèves, partage de catalogue, publication et jeton d’élève réel |
| Programmes d’apprentissage/certifications/assistances à la tâche manquants | loTypes=course par défaut | Définition explicite des types souhaités |
| Programmes améliorés manquants | ignoreEnhancedLP par défaut true | Définir la valeur false et confirmer la fonctionnalité/visibilité |
| Le catalogue existe, mais l&#39;élève ne peut pas le récupérer | Règles de partage/d’activation/de groupe | Liste des élèves/catalogues et configuration du catalogue d’administration |
| Le cours reste visible après la modification d’un catalogue personnalisé | Catalogue par défaut ou autre itinéraire d&#39;inscription existant | Toutes les voies d’accès et politiques de retrait applicables |
| Impossible d&#39;inscrire à un cours visible | La visibilité n’est pas une admissibilité | Type d&#39;inscription, approbation/nomination du responsable, conditions préalables, échéance, places, prix/droit, état de l&#39;instance |
| L’appartenance renvoie la valeur false pour un ID connu | Membre de catalogue non visible dans ce compte/contexte, ou compte manquant/autre | Corriger l’élève, le compte, la région et l’ID de cours public ; ne pas déduire la non-existence globale |
| L&#39;adhésion donne 400 | ID vides/mal formés/non pris en charge ou demande surdimensionnée | ID de cours séparés par des virgules uniquement, au maximum 10 |
| La réponse d’appartenance ne contient aucun champ de données | Réponse de mappage direct attendue | Lire la réponse sous forme de mappage ID vers booléen |
| Une seule page s’affiche | Pagination non implémentée par le client | Décalage pour les catalogues ; curseur pour les listes d’objets d’apprentissage |
| La page suivante du POST n’est plus filtrée | Le client a suivi ensuite comme GET ou a perdu le corps | Répétez l’opération en POST avec le corps d’origine et le curseur extrait |
| Une page plus grande échoue après l’ajout de l’élément include | La limite d’inclusion effective est de 10 | Réduire la taille de la page et séparer les ID de lot |
| Le filtre semble ignoré | Rôle/chemin d’accès non pris en charge, faute de frappe, branche de recherche d’ID, corps encapsulé ou paramètre d’administrateur publié mais non appliqué | Comparer la référence API de rôle exacte et la vérifier par rapport au contenu connu |
| La demande de signet échoue avec d’autres filtres | Chemin d’accès de l’API mutuellement incompatible | Exécuter une requête de signet autonome |
| échec du tri dueDate/dateEnrolled | notenrolled a été inclus implicitement ou explicitement | Définir le sous-ensemble d&#39;états de l&#39;élève sur Inscrit/Commencé/Terminé |
| L’échéance de l’administrateur renvoie un avertissement ou un ordre étrange | Publié mais non significatif dans le chemin d’administration | Utiliser les commandes prises en charge ; inspecter les méta-avertissements |
| échec du tri dateCreated pour jobAid | Combinaison de tri/texte non prise en charge | Choisir un autre tri publié |
| Échec de l’inclusion | Attribut utilisé comme relation, chemin/casse non valide, profondeur excessive, loResources inaccessible | Vérifier chaque chaîne de relation et point de terminaison/rôle |
| L’administrateur n’a pas de durée/inscription | Champs de modèle réservés à l’élève | Ne pas utiliser des champs de réponse identiques par rôle |
| L’aperçu du badge s’affiche, mais aucun badge gagné | Configuration et attribution | Vérifier l’achèvement réel et les enregistrements de badge utilisateur |
| Langue incorrecte | Traduction écrite manquante, sélection de paramètres régionaux incorrecte ou confusion de tri/filtre | localizedMetadata locale selection and fallback |
| Échec de la requête d’auteur mixte | Les auteurs internes/externes ne peuvent pas être mélangés dans la requête de l&#39;élève | Fractionner les demandes par authorType |
| Échec des libellés avancés | Libellé inexistant, libellés inutilisés ou expression surdimensionnée | Paramètres de compte, valeurs configurées, limites de 10 x 20 |
| Désaccord temporaire sur la liste/les détails après les modifications | Différent calendrier d’actualisation de la recherche/du cache | Relire et comparer ; ne pas supposer une cohérence complète immédiate |
| Corps d’erreur non JSON | Réponse de la passerelle/de l’authentification/de l’infrastructure | Conserver l’état et les diagnostics biffés ; ne pas échouer l’analyse JSON sans contexte |
| Le contenu partagé externe est retiré/indisponible | Partage local non accepté, expiré, non partagé, limité ou modifié | Configuration des catalogues des comptes source et récepteur |
| Les demandes sont limitées de manière inattendue | Quota horaire ou en minutes ou limites partagées | Unité annoncée exacte, mode de partage des limites, simultanéité/désactivation |

### Avant de passer en direct

Utilisez cette liste de contrôle dans un compte de test avant de lancer l’intégration. Incluez les utilisateurs et le contenu qui représentent les workflows que vous envisagez de prendre en charge.

- [ ] Hôte régional correct, autorisation d’application OAuth, contexte d’élève/administrateur effectif et utilisation d’élève sous licence.
- [ ] Un élève d&#39;une audience partagée voit le catalogue attendu ; un second élève en dehors de cette audience n&#39;y a pas accès par le biais d&#39;un identifiant invité.
- [ ] les itinéraires de catalogue par défaut et de catalogue de remplacement sont pris en compte lors du test des restrictions.
- [ ] Tous les types LO prévus sont interrogés ; les programmes d&#39;apprentissage améliorés se comportent comme prévu.
- [ ] Au moins deux pages de catalogue et deux pages d&#39;objet d&#39;apprentissage sont parcourues sans supprimer ni répéter indéfiniment des enregistrements.
- [ La suite de mot de POST ] conserve le corps, le rôle, le tri et l&#39;inclusion.
- [ ] La taille de page 10 fonctionne avec les inclusions prévues ; tout mode facultatif plus grand sans inclusion est vérifié et dispose d&#39;un secours.
- [ ] Un lot de 11 ID échoue correctement ; les ID sont regroupés localement à 10.
- [ L&#39;adhésion à ] préserve chaque clé de cours unique et bien formée et distingue les faux résultats de l&#39;échec de la demande.
- [ ] LO manquants/masqués, ID mal formés, appels de mauvais rôle, inclusions non valides et jetons expirés produisent des états appropriés pour l’utilisateur.
- [ ] formes/fautes de frappe de filtre non valides ne peuvent pas élargir en mode silencieux une exportation sensible ; des exemples d&#39;inclusion/exclusion connus sont testés.
- [ ] Les champs réservés aux administrateurs et aux élèves sont facultatifs dans les modèles de réponse partagés et ne sont pas créés.
- [ ] noms localisés, traductions manquantes, relations nulles/absentes et listes vides s&#39;affichent correctement.
- [ Les commandes d&#39;inscription/de lancement de ] utilisent le workflow d&#39;éligibilité pris en charge pertinent, pas l&#39;abonnement au catalogue seul.
- [ ] Les stratégies de limitation et d&#39;échec temporaire sont limitées ; les informations d&#39;identification et les URL signées sont biffées.
- [ ] La stratégie de cache/exportation choisie respecte les modifications de visibilité, la confidentialité et l&#39;attribution de licences de contenu.

## FAQ

**Un administrateur peut-il appeler les sept points de terminaison ?**
Non. Les références API de rôle public prennent en charge les lectures administrateur pour les listes/détails de catalogue et les listes/détails d’objet d’apprentissage. Les objets d’apprentissage associés, l’appartenance à un cours dans un catalogue visible et la requête du POST sont réservés à l’élève.

**Le choix d’un administrateur dans la référence API autorise-t-il mon jeton existant ?**
Non. Cela modifie la référence d’API affichée. Le rôle token/permission/effective contrôle toujours la demande réelle.

**Pourquoi le POST est-il utilisé pour une lecture ?**
Pour transporter des filtres complexes dans un corps. Cette opération ne crée pas d’objet d’apprentissage, n’inscrit pas d’élève ni ne conserve la requête.

**Dois-je enchaîner les filtres du POST dans data.attributes ?**
Non. Utilisez un objet JSON plat avec des touches pointillées littérales, comme indiqué dans la section 13. Insérez include, sort et pagination dans l’URL.

**Puis-je interroger le catalogue au nom d’un élève en ajoutant un ID utilisateur ?**
Pas avec ces tracés. La sémantique de l’élève fait référence à l’élève authentifié. Un appel d’inventaire d’administrateur n’est pas équivalent à la vue de cet élève.

**Comment accéder à tous les cours d’un catalogue ?**
Utilisez /learningObjects avec filter.catalogIds, filter.loTypes=course et la séquence de requête du curseur. /catalogues/{id} correspond à des métadonnées de catalogue et non à une liste de contenu complète incorporée.

**Pourquoi les programmes d’apprentissage sont-ils manquants ?**
Demandez explicitement learningProgram et cochez filter.ignoreEnhancedLP, qui est défini par défaut sur true. Vérifiez ensuite la publication, le partage et la visibilité des élèves.

**Le format de page maximal est-il de 10 ou 100 ?**
Utilisez 10 comme format de page standard, en particulier avec `include`. Certaines demandes de liste/requête peuvent autoriser jusqu&#39;à 100 sans `include`. Vérifiez le point de terminaison dans la référence de l’API Swagger et testez la demande plus volumineuse avant de l’utiliser. Les lots d’ID restent limités à 10.

**Puis-je enregistrer le curseur final pour récupérer uniquement les nouveaux objets de demain ?**
Lancez une nouvelle numérisation pour chaque exécution planifiée ou utilisez un workflow de modification/synchronisation pris en charge. Un filtre Date de création ne fournit pas un enregistrement complet des modifications ou suppressions ultérieures.

**L&#39;appartenance=true signifie-t-elle que je dois afficher un bouton d&#39;inscription ?**
Pas par lui-même. Il indique uniquement que le cours appartient à un catalogue visible par l’élève. Vérifiez la disponibilité des instances et le workflow d’inscription/d’éligibilité pris en charge.

**Pourquoi l&#39;appartenance=false ne renvoie-t-elle pas d&#39;erreur d&#39;objet manquant ?**
Le point de terminaison mappe intentionnellement les ID de cours non membre, manquants et autres comptes sur false, en conservant les clés demandées sans révéler si un cours existe ailleurs.

**Puis-je utiliser l’opération d’abonnement pour un programme d’apprentissage ?**
Non. Seuls les ID de cours publics sont acceptés.

**Pourquoi les champs Administrateur et Élève diffèrent-ils ?**
Les modèles publiés sont spécifiques à chaque rôle. Par exemple, la relation d’inscription et la durée d’objet d’apprentissage sont réservées aux élèves ; adaptiveConfigs est réservé aux administrateurs dans la référence API Swagger.

**Pourquoi un objet d’apprentissage manquant connu renvoie-t-il 400 ?**
L’API signale généralement les objets manquants ou invisibles avec HTTP 400. Inspect prend en compte les détails de la réponse et tout code ; ne vous fiez pas uniquement à la version 404.

**Chaque erreur est-elle juste une erreur et un détail ?**
Non. Les formes d’erreur réelles et de référence diffèrent. Gérer le statut réel et les diagnostics de code/titre/source ou méta de niveau supérieur disponibles, et tolérer les erreurs de passerelle/non-JSON.

**Puis-je afficher des catalogues aux visiteurs anonymes du site à l’aide d’un jeton d’élève ?**
La référence publique indique explicitement que les API de l’élève ne doivent pas être utilisées telles quelles pour l’accès hors connexion/utilisateur partagé. Utilisez un produit/workflow correctement pris en charge et confirmez les exigences de licence/sécurité avec Adobe.

**La langue ou sortLanguage translate-t-elle les noms de cours ?**
Non. Le flux de travail Auteur doit fournir les traductions. Votre interface utilisateur sélectionne une entrée de métadonnées localisée et applique une méthode de secours délibérée.

**Puis-je télécharger tout le contenu d’une image renvoyée ou lancer l’URL ?**
Une URL renvoyée n’est pas une autorisation générale de redistribuer du contenu, et certaines URL de support/lancement peuvent être signées ou temporaires. Suivez les règles d’API et de licence de contenu/lecteur pertinentes.

**La récupération des objets d’apprentissage sourceAlternateLO complète-t-elle l’objet d’apprentissage cible ?**
Non. Il découvre des alternatives configurées ; l’achèvement est un workflow de réussite d’élève distinct.

**Le partage de catalogue et la création de cours sont-ils configurables via ces sept opérations ?**
Non. Ils lisent les données de découverte/requête. Utilisez l’interface utilisateur d’administrateur/auteur concernée ou des API prises en charge documentées séparément pour effectuer des modifications.

## Ressources supplémentaires

Continuez à développer votre intégration avec ces ressources Adobe Learning Manager :

- [Manuel du développeur : authentification, modèles d’API, paramètres et exemples](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).
- [Référence de l’API Swagger par zone géographique](#test-in-the-swagger-api-reference). Sélectionnez le rôle correspondant à votre application.
- [Ajouter et gérer des utilisateurs](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/user-management/add-users-user-groups).
- [Configurer les catalogues et le partage](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/catalogs).
- [Créer des cours et configurer des instances](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses).
- [Configurez la ludification](https://experienceleague.adobe.com/en/docs/learning-manager/using/admin/gamification).

En cas d’erreur persistante, contactez l’assistance Adobe Learning Manager en précisant le point de terminaison, les ID de compte/d’enregistrement concernés, l’état de la réponse et les détails de l’erreur expurgée. N’incluez jamais de jetons d’accès ou de secrets client.
