---
title: Adobe Learning Manager xAPI - Guide du développeur
description: Connectez des expériences d’apprentissage externes, l’achèvement de module et les enregistrements d’apprentissage avec Adobe Learning Manager.
product: Adobe Learning Manager
api_version: xAPI 1.0.3
endpoint_count: 18
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '19706'
ht-degree: 2%
---

# Adobe Learning Manager xAPI

**URL de demande régionale :** les exemples de demande dans ce guide utilisent la région États-Unis. Confirmez la région de votre compte et utilisez les URL de demande régionales correspondantes. Les exemples ont été testés dans un compte de région des États-Unis et n&#39;ont pas été testés séparément dans les autres régions.

**Limites applicables à chaque opération de ce guide**

- **Jeton d’accès rejeté.** Une demande avec un jeton d&#39;accès non valide, expiré ou de portée insuffisante est rejetée par le service d&#39;autorisation avec HTTP 401 et le titre `Execution Error` avant d&#39;atteindre le magasin d&#39;enregistrements.
- **Demandes trop nombreuses.** Une demande dépassant la limite est rejetée avec HTTP 429 et le corps `{"message":"429 Too many requests"}`. La réponse inclut `Retry-After` (le nombre de secondes à attendre), `x-rate-limit` (le taux configuré) et `x-burst` (le burst configuré). Le taux appliqué est configuré par Adobe Learning Manager et peut différer selon le compte, l’application ou l’utilisateur. Attendez `Retry-After`, puis réessayez plus lentement et avec moins de simultanéité.

Ajoutez des expériences d’apprentissage externes dans Adobe Learning Manager (ALM). Utilisez des instructions xAPI pour enregistrer les actions d’un élève, capturer les résultats et connecter les activités externes éligibles à la progression du module ALM. Récupérez les enregistrements d&#39;apprentissage pour les rapports, enregistrez les données de reprise des élèves/activités via l&#39;état et stockez les documents d&#39;application via les API Profil d&#39;agent et Profil d&#39;activité.

Ce guide couvre 18 opérations dans cet ordre : **Instruction, Agents, Activité, État, Profil d&#39;agent, Profil d&#39;activité, À propos de**. Il explique l’accès des élèves et des administrateurs séparément, les corps pratiques des demandes, la découverte des identifiants, la navigation par réponse et le dépannage.

**Avant de commencer :** utilisez un compte de test et les autorisations OAuth xAPI correctes. Remplacez tous les exemples d&#39;adresses e-mail, d&#39;ID, d&#39;UUID et d&#39;IRI d&#39;activité par vos valeurs de test autorisées. Un exemple correctement formé n&#39;autorise pas un appelant ni ne crée d&#39;inscription d&#39;élève.

## Table des matières

1. [Mappage des objectifs et des ressources](#purpose-and-resource-map)
2. [Référence rapide et matrice des rôles](#quick-reference-and-role-matrix)
3. [Configuration d’un module xAPI et d’un cours de test](#set-up-an-xapi-module-and-test-course)
4. [Authentification, régions et en-têtes de requête](#authentication-regions-and-request-headers)
5. [Identifiants, charges utiles, pagination et limites](#identifiers-payloads-pagination-and-limits)
6. [Charge utile d’achèvement et référence de champ JSON](#completion-payload-and-json-field-reference)
7. [Instruction](#statement)
8. [Agents](#agents)
9. [Activité](#activity)
10. [État](#state)
11. [Profil de l&#39;agent](#agent-profile)
12. [Profil d’activité](#activity-profile)
13. [A propos de](#about)
14. [Navigation dans les réponses et prise en charge de l’inclusion](#response-navigation-and-include-support)
15. [Erreurs et dépannage](#errors-and-troubleshooting)
16. [Workflows courants et vérifications de lancement](#common-workflows-and-launch-checks)
17. [FAQ](#faq)
18. [Ressources supplémentaires](#additional-resources)

## Mappage des objectifs et des ressources

### Rôle de xAPI

L&#39;API Experience, communément appelée **xAPI**, décrit les expériences d&#39;apprentissage comme un **acteur, un verbe et un objet** : un élève a terminé un module, répondu à une question ou pratiqué une procédure. Un résultat facultatif enregistre l’achèvement, la réussite ou l’échec, les scores, la durée et les réponses. Le contexte et les extensions ajoutent des détails utiles à votre application d’apprentissage et à vos outils de création de rapports.

Un **magasin d&#39;enregistrements d&#39;apprentissage (LRS)** accepte et récupère ces instructions. ALM dispose d’un LRS intégré qui reçoit des instructions de fournisseurs d’activité xAPI externes. Le lecteur ALM n’enregistre pas les instructions xAPI à partir du contenu hébergé dans ALM ; utilisez un fournisseur d’activité xAPI externe pour envoyer des instructions au LRS. Il prend en charge xAPI 1.0.3. Ne supposez pas que la prise en charge de xAPI 1.0.3 établisse également la prise en charge de xAPI 2.0, d’un profil xAPI particulier ou d’un workflow de lancement cmi5.

Voir [xAPI.com](https://xapi.com/) et sa [Présentation du développeur](https://xapi.com/developer-overview/) pour la norme plus large. Utilisez les autorisations, identifiants et règles d’achèvement spécifiques à ALM dans ce guide pour les demandes ALM.

### Là où cela aide

- Connectez une plate-forme de formation externe, une évaluation ou un simulateur à un module ALM xAPI.
- Capturez des résultats plus détaillés qu’un indicateur d’achèvement seul, y compris les données de réponse et le temps passé.
- Corrélez une expérience entre plusieurs instructions à l&#39;aide d&#39;un UUID d&#39;enregistrement.
- Récupérer les enregistrements d&#39;apprentissage pour un flux de rapports ou un entrepôt de données approuvé.
- Stocker les préférences d&#39;application pour un agent ou les métadonnées partagées pour une activité sans traiter ces documents comme une configuration de cours ALM.

L’enregistrement d’une expérience dans le SR et la mise à jour d’un module ALM sont des résultats connexes mais différents. Une instruction peut être stockée sans modifier la progression du cours si son élève, son module IRI, son cours ou son instance de cours ne peuvent pas être résolus. L’achèvement du cours dépend toujours des exigences de cours configurées.

### Glossaire de ressources

| Ressource | Signification | Identité |
| --- | --- | --- |
| Instruction | Enregistrement d’une expérience. Une instruction existante n&#39;est pas modifiée par PATCH. | UUID de l&#39;instruction. |
| Agent | Personne représentée dans une déclaration d’élève ALM. | Utilisez l&#39;adresse e-mail enregistrée dans `mbox`, préfixée par `mailto:`. |
| Personne | Réponse d&#39;informations combinées des GET/agents. | Les valeurs d&#39;identité apparaissent dans des tableaux tels que `mbox`. |
| Verbe | Ce qui s’est produit, par exemple terminé ou répondu. | IRI de vocabulaire dans `verb.id`. |
| Activité | Expérience ou activité d’apprentissage. | Un IRI dans `object.id` ou `activityId`. |
| Définition d’activité | Détails lisibles par l’homme et structurés sur une activité. | Fait partie de l’activité, et non d’un nouveau cours ALM. |
| Document d’état | Données de reprise/signet/réponse d’application pour un agent et une activité, avec enregistrement facultatif. | Un UUID d’état distinct ; le schéma du corps appartient à votre application. |
| Profil de l&#39;agent | Document d&#39;application associé à un agent. | Un nouvel UUID de profil et une valeur de requête Agent. |
| Profil d’activité | Document d’application utilisé pour une activité. | Un nouvel UUID de profil et un IRI d’activité. |
| Inscription | Identifiant de corrélation pour une expérience ou une tentative particulière. | Un UUID ; pas un ID d’inscription composite ALM. |
| Objet d’apprentissage ALM, instance, inscription, ressource de module | Le cours ALM et l’affectation de l’élève utilisés pour connecter un résultat d’apprentissage. | Identifiants v2 distincts ; ne les remplacez pas par un IRI d’activité. |

## Référence rapide et matrice des rôles

Les chemins ci-dessous sont relatifs à la base LRS indiquée dans la référence API xAPI de votre compte. Pour la référence US, la base est `https://captivateprimelrs.adobe.com/api/xapi`. Voir [régions et en-têtes](#authentication-regions-and-request-headers).

Les portées OAuth sont des attributions d’applications, pas des rôles de compte. Le fait de maintenir Admin dans l&#39;interface utilisateur n&#39;ajoute pas `admin:xapi` à un jeton, et la sélection d&#39;un rôle dans la référence API ne modifie pas un jeton existant. Ne traitez pas l’accès administrateur comme un sur-ensemble universel de l’accès d’élève.

| Définir | Opération | Autorisation de l’élève et limite | Autorisation d’administration et limite |
| --- | --- | --- | --- |
| Instruction | `POST https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi` ; l&#39;acteur doit être l&#39;appelant. | `admin:xapi` ; l&#39;acteur doit être un utilisateur inscrit dans le compte. |
| Instruction | `PUT https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi` ; l&#39;acteur doit être l&#39;appelant. | `admin:xapi` ; l&#39;acteur doit être un utilisateur inscrit dans le compte. |
| Instruction | `GET https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi` ; collection liée à l’appelant ; les lectures individuelles valident également l’identité de l’élève. Les lectures d&#39;instructions annulées sont limitées. | `admin:xapi` ; enregistrements de compte, avec filtres pris en charge. |
| Agents | `GET https://captivateprimelrs.adobe.com/api/xapi/agents` | `learner:xapi` ; recherche d&#39;agent de compte enregistré. Il ne s’agit pas d’un répertoire public illimité. | `admin:xapi` ; recherche d&#39;agent de compte enregistré. |
| Activité | `GET https://captivateprimelrs.adobe.com/api/xapi/activities` | `learner:xapi` ; activité stockée sur le compte par IRI. | `admin:xapi` ; activité stockée sur le compte par IRI. |
| État | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant ; sélectionnez l&#39;UUID via le mappage d&#39;application correct. | `admin:xapi` ; agent de compte éligible ; des restrictions d&#39;association d&#39;UUID unique s&#39;appliquent. |
| État | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant ; nouvel UUID d&#39;état. | `admin:xapi` ; agent de compte éligible ; nouvel UUID d&#39;état. |
| État | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant ; créez/mettez à jour le document sélectionné. | `admin:xapi` ; agent de compte éligible ; créer/mettre à jour le document sélectionné. |
| État | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant ; approbation explicite du document/de la collection. | `admin:xapi` ; agent de compte éligible ; approbation de document/collection explicite. |
| Profil de l&#39;agent | `GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. | `admin:xapi` ; l&#39;agent fourni doit être enregistré dans le compte. |
| Profil de l&#39;agent | `PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. | `admin:xapi` ; l&#39;agent fourni doit être enregistré dans le compte. |
| Profil de l&#39;agent | `POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. | `admin:xapi` ; l&#39;agent fourni doit être enregistré dans le compte. |
| Profil de l&#39;agent | `DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. | `admin:xapi` ; l&#39;agent fourni doit être enregistré dans le compte. |
| Profil d’activité | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` ; document d&#39;activité de portée compte. | `admin:xapi` ; document d&#39;activité de portée compte. |
| Profil d’activité | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` ; document d&#39;activité de portée compte. | `admin:xapi` ; document d&#39;activité de portée compte. |
| Profil d’activité | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` ; document d&#39;activité de portée compte. | `admin:xapi` ; document d&#39;activité de portée compte. |
| Profil d’activité | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi` ; document d&#39;activité de portée compte. | `admin:xapi` ; document d&#39;activité de portée compte. |
| A propos de | `GET https://captivateprimelrs.adobe.com/api/xapi/about` | Découverte de version ; aucune donnée spécifique à l’élève. | Détection des versions ; aucune donnée spécifique à l’administrateur. |

**Taux pour les 18 opérations :** aucune valeur fixe par demande d&#39;opération par minute n&#39;est établie ici. Utilisez des volumes de demande limités, respectez un `429` et un `Retry-After` lorsqu’ils sont renvoyés, et demandez à l’assistance ALM les limites applicables à votre compte. N&#39;utilisez pas l&#39;absence d&#39;un tarif indiqué comme autorisation pour des appels illimités. La même règle s&#39;applique à chaque section de point de terminaison.

**Inclure pour les deux rôles :** ces opérations xAPI ne fournissent pas la fonctionnalité `include` de la ressource associée v2. [La navigation dans les réponses](#response-navigation-and-include-support) explique les formes JSON brutes correctes et la procédure pas à pas distincte pour la découverte v2.

## Configuration d’un module xAPI et d’un cours de test

Les étapes du module/cours ci-dessous prennent en charge les workflows de résultats d’apprentissage liés. Pour un stockage indépendant des données de CV, utilisez [Préparer un workflow d&#39;état](#prepare-a-state-workflow). Une publication de cours ou une inscription n&#39;est pas un prérequis uniquement pour ce stockage de documents.

### Administrateur d’intégration : enregistrement et autorisation de l’application

1. Connectez-vous en tant qu’administrateur d’intégration et ouvrez **Applications > S’inscrire**.
2. Enregistrez l’application et ses domaines de redirection autorisés.
3. Activez les autorisations d&#39;accès en lecture et en écriture **du rôle d&#39;élève xAPI** et/ou d&#39;accès en lecture et en écriture **du rôle d&#39;administrateur**. Octroyez uniquement ce dont l’application a besoin.
4. Enregistrez l’application. Gardez le secret du client dans votre environnement d’intégration approuvé.
5. Terminez l&#39;autorisation pour l&#39;octroi `learner:xapi` ou `admin:xapi` requis sur la région du compte. Générez et vérifiez chaque jeton de rôle effectif séparément.
6. Si l&#39;intégration découvre également des utilisateurs, des ressources de cours ou des inscriptions via la version 2, accordez l&#39;autorisation `learner:read` ou `admin:read` correspondante. Une autorisation xAPI n’accorde pas automatiquement les lectures v2 et une autorisation v2 n’accorde pas automatiquement l’accès xAPI.

La seule modification d&#39;une autorisation de demande ne peut se substituer à l&#39;obtention de la subvention approuvée prévue. L’actualisation d’un jeton ne doit pas être supposée ajouter une portée manquante.

### Auteur : créer le module d&#39;activité

1. Ouvrez le workflow de création de cours et ajoutez un **module d&#39;activité**.
2. Dans **Type**, choisissez **Module basé sur xAPI**.
3. Entrez l&#39;IRI d&#39;activité que la plate-forme externe enverra en tant que `object.id` ou laissez ALM générer un IRI.
4. Revenez à la page Module d’activité et copiez exactement l’IRI enregistré. Gardez la plate-forme externe et la configuration du module ALM synchronisées.
5. Publish du module et du cours via le workflow de création habituel.

Un IRI identifie une activité logique et doit être unique pour la configuration de module concernée. Ne réutilisez pas un IRI pour des modules indépendants. Les workflows de compte partagé et de certification récurrente peuvent produire un IRI différent ; découvrir la cible actuelle plutôt que de reporter une ancienne valeur.

### Administrateur : préparer l’élève et l’instance de cours

1. Dans **Utilisateurs > Internes** ou **Utilisateurs > Externes**, confirmez que l’élève est inscrit et éligible dans le compte cible.
2. Ouvrez le cours et confirmez son état de publication et l&#39;instance prévue.
3. Inscrivez l&#39;élève test dans cette instance via le workflow d&#39;inscription normal.
4. Vérifiez que le module xAPI est le module cible et vérifiez les autres modules obligatoires, les conditions préalables, les échéances et les exigences d’achèvement.
5. Si plusieurs inscriptions ou instances de cours sont concernées, identifiez explicitement l&#39;inscription prévue avant de soumettre l&#39;achèvement. Un UUID d&#39;inscription personnalisé seul ne sélectionne pas une instance de cours ALM. Voir [6.11 Élèves avec plusieurs inscriptions à un cours](#learners-with-more-than-one-enrollment-in-a-course).

### Connecter le fournisseur d’activité externe

Indiquez au fournisseur d’activité le point de terminaison LRS correct, le mécanisme d’autorisation approuvé, l’identité de l’élève inscrit et l’IRI d’activité du module. Un IRI d’activité est un identifiant ; il n’est pas nécessaire que ce soit la même URL qui ouvre la formation. Ne placez pas de jetons de support dans l’IRI d’activité, le corps du document, les extensions ou les captures d’écran partagées.

Pour un test simple de module mappé, utilisez la [charge utile d&#39;achèvement](#complete-an-alm-xapi-module) après avoir remplacé sa boîte aux lettres et son IRI d&#39;activité. Lisez l&#39;instruction renvoyée, puis confirmez le résultat du module dans ALM. Une réussite HTTP confirme le traitement de la demande, mais pas que toutes les exigences du cours ont été remplies.

### Téléchargement du rapport xAPI

**Administrateur :** Ouvrez **Rapports > Rapports Excel > rapport d&#39;activité xAPI**. Générez et téléchargez l’état à l’aide des contrôles d’état disponibles, puis vérifiez l’élève, l’activité et la période de rapport concernés. Le rapport est distinct du relevé de notes de l&#39;élève et de la réponse au GET de relevé de notes brut.

**Administrateur d&#39;intégration :** les workflows de connecteur FTP et Box peuvent générer ou planifier un **rapport d&#39;activité xAPI** pour une intégration aval approuvée. Configurez la destination et la planification via le connecteur, et non via un point d’entrée non documenté dans cette famille.

Les `result.response` facultatives, les métadonnées descriptives et les extensions personnalisées restent utiles dans les instructions récupérées même lorsqu&#39;elles ne sont pas rendues en tant que colonnes de transcription dédiées. Ne vous engagez pas à ce que chaque clé personnalisée devienne une colonne distincte de l’interface utilisateur ALM ou du rapport.

Voir [xAPI dans Learning Manager](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/xapi) pour la configuration du produit et le workflow des rapports.

## Authentification, régions et en-têtes de requête

### Ouvrez la référence de votre région de compte

| Région Compte | Référence des API xAPI Swagger | Référence de l’API Swagger v2 pour la prise en charge de la découverte |
| --- | --- | --- |
| US | [Référence xAPI américaine](https://learningmanager.adobe.com/docs/primeapi/xapi/) | [Référence v2 américaine](https://learningmanager.adobe.com/docs/primeapi/v2/) |
| UE | [Référence xAPI UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/) | [Référence EU v2](https://learningmanagereu.adobe.com/docs/primeapi/v2/) |
| APAC | [Référence xAPI APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/) | [Référence APAC v2](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) |
| France | [Référence xAPI France](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/) | [Référence France v2](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) |

Utilisez l’hôte ALM régional attribué au compte pour la connexion et l’autorisation OAuth. Utilisez l&#39;hôte de requête **LRS indiqué par cette référence régionale xAPI** pour les opérations xAPI. L’hôte d’autorisation ALM et l’hôte de requête LRS peuvent différer. N&#39;ajoutez pas ces chemins xAPI à `/primeapi/v2` et ne déduisez pas un nom d&#39;hôte LRS EU ou APAC en modifiant le nom d&#39;hôte US.

### Test dans la référence API Swagger

1. Ouvrez la référence xAPI pour la région de votre compte. Si nécessaire, utilisez le sélecteur d&#39;API pour choisir **xAPI**.
2. Dans **Sélectionner un rôle**, choisissez **Élève** ou **Administrateur** pour l&#39;opération que vous testez.
3. Sélectionnez **Autoriser** et autorisez le compte et la portée xAPI correspondants. Le sélecteur modifie le contexte de rôle affiché ; il ne met pas à niveau le jeton.
4. Développez l’ensemble et l’opération prévus. Entrez l’en-tête exact, les valeurs de requête et le corps de requête requis par le point de terminaison.
5. Sélectionnez **Tester !**. Vérifiez l&#39;**URL de demande**, le **curl** généré, l&#39;état de la réponse, les en-têtes de réponse et le corps de la réponse. Le curl généré est utile pour inspecter ce qui a été envoyé ; ce guide ne nécessite pas de demande de ligne de commande.
6. Supprimez les jetons, les informations personnelles et les URL protégées avant de partager l’une de ces informations.

**Essayez-le ! envoie une demande réelle.** Utiliser un compte de test pour les écritures de relevés, les mises à jour de profils et les suppressions. Si un champ de requête facultatif n’est pas disponible dans le formulaire de test, utilisez un outil d’API HTTP avec les paramètres documentés ici ; n’inventez pas un corps de requête JSON pour un GET de requête uniquement.

### En-têtes standard

Pour les opérations xAPI protégées :

```http
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

Pour les écritures JSON-body, envoyez également :

```http
Content-Type: application/json
```

Utilisez le type de média `application/json` exact pour les exemples de profil et d’état JSON. L’ajout d’un suffixe de jeu de caractères modifie le traitement de fusion de documents et peut entraîner un échec de type média incompatible. Pour un profil ou un document d&#39;état récupéré, utilisez son `Content-Type` renvoyé pour choisir l&#39;analyseur. Pour les instructions demandées avec `attachments=true`, gérez une réponse `multipart/mixed` plutôt que de supposer que la réponse entière est JSON.

Pour les demandes de profil avec `If-Match` ou `If-None-Match`, utilisez un serveur principal approuvé ou un client d’API HTTP si le navigateur bloque le contrôle en amont d’origine croisée. La stratégie d’origine croisée LRS peut rejeter ces en-têtes conditionnels avant que le point de terminaison ne reçoive la demande. Ne supprimez pas une condition de simultanéité requise pour contourner cette restriction du navigateur.

L&#39;opération About peut être appelée sans jeton de rôle ni en-tête de version de requête. Il signale uniquement la fonctionnalité de version ; sa réussite ne vérifie pas les autorisations requises pour les points de terminaison protégés.

Envoyer `X-Experience-API-Version` sur chaque demande protégée. La demande est acheminée en fonction de la présence de l&#39;en-tête et sa valeur est vérifiée par la suite. Une demande authentifiée qui omet l&#39;en-tête est traitée comme une demande héritée : pour les instructions, les activités et les demandes des agents, elle renvoie HTTP 400 sans corps, de sorte qu&#39;un en-tête manquant est facile à confondre avec un problème de jeton ou de paramètre.

### Confidentialité et modifications sécurisées

- Utilisez l’autorisation individuelle de l’élève pour les workflows d’élève enregistrés et connectés. Ne publiez pas un jeton d’élève partagé en tant que source de données anonyme.
- Conservez l’autorisation administrative sur un serveur principal de confiance et appliquez les vérifications d’autorisation dans votre propre application.
- Les relevés, les réponses, les documents de profil, les noms, les courriers électroniques et les pièces jointes peuvent contenir des informations personnelles ou sensibles. Collecter uniquement les détails approuvés.
- Utilisez un nouvel UUID d&#39;instruction pour un événement véritablement nouveau et réutilisez son UUID d&#39;origine lors de la vérification ou de la nouvelle tentative pour cet événement.
- Ne réessayez pas un événement d&#39;apprentissage avec un nouvel UUID après un délai d&#39;expiration : un deuxième événement peut ajouter de la durée ou mettre à jour une nouvelle note.
- Utilisez un nouvel UUID distinct pour chaque document indépendant d’état, de profil d’agent et de profil d’activité. Gardez les UUID d&#39;état séparés entre les activités et les enregistrements, et appliquez le mappage de document dans votre application. N&#39;utilisez pas les valeurs Agent/activité fournies par l&#39;appelant comme seul mécanisme d&#39;isolation pour un UUID réutilisé.
- Conservez les jetons et la configuration d’application confidentielle en dehors des extensions et documents personnalisés.

## Identifiants, charges utiles, pagination et limites

### D&#39;où vient chaque identifiant

| Entrée ou filtre | Où l’obtenir | Règle d’utilisation et de remplacement |
| --- | --- | --- |
| `statementId` ou Instruction `id` | Le tableau UUID renvoyé par le POST /instructions ; `statements[].id` à partir de GET /instructions ; ou un nouvel UUID généré par l&#39;application pour le PUT. | Conserver l&#39;UUID retourné. Pour PUT, un corps facultatif `id` doit correspondre à l&#39;UUID de requête. |
| `voidedStatementId` | L&#39;UUID de l&#39;instruction d&#39;origine obtenu avant l&#39;annulation, ou le `object.id` de la StatementRef d&#39;annulation. | Il s&#39;agit de l&#39;ID d&#39;origine annulé, et non de l&#39;ID du nouveau relevé d&#39;annulation. Les lectures des élèves utilisant ce filtre sont limitées. |
| `agent`, `actor.mbox` | v2 GET /user for self, ou un administrateur autorisé GET /users/{id} ; utilisez `data.attributes.email`. GET/agents fournissent des informations personnelles combinées. | Préfixez l&#39;adresse e-mail enregistrée avec `mailto:` et envoyez l&#39;agent au format JSON restreint pour une requête `agent`. GET /agents ne crée pas d&#39;élève ALM et n&#39;alloue pas de nouvel ID utilisateur. |
| `activity`, `activityId`, Activité `object.id` | L&#39;IRI du module d&#39;activité d&#39;auteur enregistré ; la ressource v2 associée correcte `attributes.location` ; ou l&#39;ID d&#39;activité dans une réponse instruction/GET/activités existante. | Copiez exactement l&#39;IRI actuel. `activity` est le nom du filtre d&#39;instruction ; `activityId` est utilisé par les points de terminaison d&#39;activité et de profil d&#39;activité. |
| `verb`, `verb.id` | Le vocabulaire xAPI choisi, tel que l&#39;IRI terminé de l&#39;ADL ou un `statements[].verb.id` existant. | Il n’y a pas de point d’entrée de liste de verbes dans ces sept ensembles. Conserver le vocabulaire IRI et sa signification. |
| Agent/Activité `profileId` | Un nouvel UUID généré par l&#39;application lors de la création d&#39;un document ; puis GET le point de terminaison de profil pertinent sans `profileId` pour répertorier les UUID stockés. | Il n&#39;y a pas de point de terminaison d&#39;émission d&#39;UUID de profil. Conservez des UUID distincts pour des documents distincts et réutilisez uniquement l’UUID du document en cours de mise à jour. |
| `stateId` | Générez un nouvel UUID d’application pour un document d’état ; GET /activités/état sans stateId répertorie les UUID stockés correspondants. | Aucun point de terminaison d’émission d’ID d’état. Conservez un UUID distinct et le mappage compte/Agent/Activité/Enregistrement correct pour chaque document indépendant. |
| `registration`, `context.registration` | L&#39;UUID d&#39;inscription attribué par le fournisseur d&#39;activité, ou `context.registration` à partir d&#39;une instruction récupérée précédemment. | Il n&#39;y a pas de point d&#39;entrée de création d&#39;inscription dans cette famille. Gardez un UUID pour l&#39;expérience que vous avez l&#39;intention de corréler. Ne remplacez pas un ID d’inscription ALM. |
| ID de cours ALM | v2 GET /learningObjects ou une lecture autorisée des détails du cours. | Pour la prise en charge de l&#39;installation uniquement, par exemple `course:70001`. Il ne s’agit pas de l’IRI d’activité xAPI. |
| ID d’instance de cours ALM | Relation `instances` ou instance incluse dans la lecture des détails du cours. | Sélectionnez l’instance prévue. Son ID public n&#39;est pas un UUID d&#39;enregistrement. |
| ID d’inscription ALM | Élève : GET v2/inscriptions. Administrateur : v2 GET /users/{id}/enrollments. | Utilisez le point de terminaison d’inscription spécifique au rôle approprié. Ne fractionnez pas un ID d’inscription composite pour fabriquer une identité xAPI. |
| ID de module/ressource | L&#39;instance de cours `loResources` et chaque relation de module `resources` dans la version 2. | Utilisez-le pour localiser le module correct et son IRI ; n’utilisez pas cet ID composite comme ID d’objet xAPI. |
| ID d’activité de contexte et clés d’extension personnalisées | Le vocabulaire de votre fournisseur d&#39;activités approuvé, le contexte existant dans une instruction récupérée ou un espace de noms contrôlé par votre organisation. | Aucun point de terminaison dans ces ensembles n&#39;émet d&#39;IRI de vocabulaire personnalisé. Une clé d’extension est un IRI et non un ID d’objet ALM. |
| Pièce jointe `fileUrl`, `length`, `sha2` | Votre banque de preuves approuvée, la longueur exacte des octets du fichier et le hachage de ces octets. | Aucun point de terminaison ici ne fabrique de métadonnées de pièce jointe valides. Remplacez toutes les valeurs ensemble lorsque le fichier est modifié. |

[La procédure pas à pas de découverte v2](#discover-the-module-iri-through-v2) affiche une navigation `data`, `attributes`, `relationships` et `included` exacte. Ceux qui prennent en charge les lectures ont besoin de leur propre portée v2.

### Valeurs de requête et familles de corps

xAPI utilise une instruction brute et un document JSON, et non une enveloppe v2 `data.type.attributes`. les exemples de GET et de DELETE sont **query-only : no body**. Le POST /statement accepte un objet Statement ou un tableau. Le PUT /statement accepte un objet Statement. Le PUT/POST de profil et le PUT/POST d&#39;état acceptent le document d&#39;application lui-même, pas un wrapper `content` obligatoire. Utilisez un objet JSON racine pour les exemples de document JSON exacts ; les tableaux imbriqués sont autorisés. Il n&#39;y a pas d&#39;opération PATCH dans cette portée de sept ensembles.

Par exemple, la valeur logique d&#39;une requête `agent` est :

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

Codez l’URL pour la valeur JSON complète une fois lors de son placement dans une chaîne de requête. Conservez les valeurs booléennes sous la forme `true`/`false` et les valeurs numériques sous la forme de nombres au format JSON ; ne les citez pas. Utilisez des tableaux où la charge définit des tableaux, y compris `attachments` et `contextActivities.parent`, `grouping`, `category` et `other`.

### Pagination et tri des instructions

| Paramètre ou comportement | Règle |
| --- | --- |
| `limit` | La valeur par défaut effective est 5. Les valeurs manquantes, nulles ou négatives utilisent la valeur par défaut ; envoyez une valeur limite positive pour une pagination prévisible. Un maximum positif universel n&#39;est pas établi ici. |
| `offset` | La valeur par défaut est 0. Les valeurs non positives commencent à 0. Préférez suivre l&#39;URL `more` renvoyée pour reconstruire la requête suivante. |
| `ascending` | La valeur par défaut est `false` : heure stockée descendante. `true` demandes en mode temps stocké croissant. |
| `since` | Sélectionne les instructions stockées strictement après l&#39;horodatage fourni. |
| `until` | Sélectionne les instructions stockées avant ou au niveau de l&#39;horodatage fourni. |
| `more` | URL de continuation comportant des paramètres basés sur le décalage ; elle peut être absente si aucune continuation n&#39;est fournie. Une page complète peut toujours être suivie d’une page vide. |
| Durée de stockage égale | Ne pas supposer un ordre secondaire stable pour les enregistrements ayant la même heure stockée. |
| Curseur, tri, inclusion | N&#39;ajoutez pas `page[cursor]`, `page[limit]`, `page[offset]`, `sort` ou `include` à un GET d&#39;instruction xAPI. Il ne s&#39;agit pas de cette syntaxe de paramètre de point de terminaison. |

Une URL `more` n&#39;est pas un point de contrôle de synchronisation durable. Avant de transférer l’autorisation, validez son hôte HTTPS, son chemin public et ses paramètres de requête par rapport aux points d’entrée approuvés pour votre région de compte. Une suite peut utiliser un nom d’hôte LRS d’Adobe différent de la référence API. Si ce nom d&#39;hôte n&#39;a pas été approuvé pour votre intégration, conservez le point de terminaison HTTPS LRS connu et appliquez la requête de pagination validée au même chemin `https://captivateprimelrs.adobe.com/api/xapi/statements` ; n&#39;envoyez pas de jeton à une origine non vérifiée. Conservez chaque filtre renvoyé et le décalage mis à jour.

Pour une extraction incrémentielle, utilisez une fenêtre de temps stocké limitée approuvée, conservez les UUID d&#39;instruction pour la déduplication, suivez chaque continuation validée et tenez compte des enregistrements de visibilité et d&#39;égalité de temps tardifs. N&#39;utilisez pas l&#39;événement d&#39;apprentissage `timestamp` comme s&#39;il s&#39;agissait du filtre d&#39;heure stockée LRS.

Les listes Profil et ID d’état ne comportent aucun paramètre de format de page, de décalage, de curseur ou de tri exposé. L&#39;heure de mise à jour des documents est filtrée par leur filtre facultatif `since`. La sélection de la liste d&#39;états utilise également les inscriptions Agent, Activité et Facultatif ; omettre l&#39;inscription peut inclure des documents correspondants entre les inscriptions. Les lectures des détails des agents et de l&#39;activité ne sont pas des collections paginées.

### Taille de la charge utile et sécurité des lots

Aucune valeur maximale de lot, d&#39;octet d&#39;instruction ou d&#39;octet de profil de déclaration universelle n&#39;est établie ici. Limitez les lots et les charges, puis suivez les conseils du compte et renvoyez les erreurs. Les écritures de profil d&#39;activité peuvent rejeter un corps surdimensionné avec `403`. N&#39;adoptez pas le même seuil numérique pour chaque compte ou pour les profils d&#39;agent.

N&#39;envoyez pas un lot mixte de nouvelles instructions et d&#39;ID d&#39;instruction précédemment stockés en supposant que chaque élément sera traité. Un ID comparable existant peut renvoyer `204` sans le tableau normal new-ID. Vérifiez les identifiants souhaités après une nouvelle tentative ou une réponse inhabituelle. Un tableau de mots de POST vide peut renvoyer `200` avec `[]`, ce qui ne prouve pas qu&#39;un événement d&#39;achèvement s&#39;est produit.

### Règles de fusion des profils et de simultanéité

| Opération | Comportement |
| --- | --- |
| PUT de profil, nouvel UUID | Fournissez `If-None-Match: *` pour une utilisation en création seule. Un PUT de nouveau document inconditionnel échoue. |
| PUT de profil, UUID existant | Lisez le document et réutilisez son ETag entre guillemets exact dans `If-Match`. Une mise à jour inconditionnelle provoque des conflits ; une balise obsolète ne remplit pas la condition préalable. |
| PUT ou POST de profil, exact `application/json` | Fusion superficielle des clés JSON de niveau supérieur. Les nouvelles valeurs remplacent les mêmes clés ; il reste des clés de niveau supérieur absentes. Les objets imbriqués et les tableaux sont remplacés à leur clé de niveau supérieur, et non fusionnés de manière récursive. |
| PUT de profil ou POST, autre type de contenu | Remplacement du contenu brut plutôt que la règle de fusion JSON. La modification entre du contenu JSON et non JSON peut échouer. |
| POST de profil | N&#39;applique pas les `If-Match` ou `If-None-Match` fournis. Préférez le PUT pour les mises à jour protégées. |
| DELETE de profil | N’applique pas ces en-têtes conditionnels. Confirmez le document prévu avant la suppression. |
| GET de profil, UUID manquant | Une réponse réussie ne peut pas avoir de corps de document. Ne traitez pas un `200` vide comme un document JSON rempli. |

La sémantique de mise à jour de l’état est distincte de la sémantique de profil : PUT crée un nouvel UUID d’état et est en conflit s’il existe déjà ; POST le crée/le met à jour. N’appliquez pas les conditions de mise à jour du profil ETag à l’état. Voir [État](#state) pour sa portée de fusion et de suppression JSON.

## Charge utile d’achèvement et référence de champ JSON

### Finalisation d’un module ALM xAPI

**Méthode et chemin d&#39;accès :** `POST https://captivateprimelrs.adobe.com/api/xapi/statements` sur la base LRS du compte. **Corps :** une instruction JSON brute. **Autorisation :** `learner:xapi` pour l’élève authentifié ou `admin:xapi` pour un workflow d’élève autorisé avec le même compte.

**Conditions préalables :** un élève inscrit, une inscription éligible dans l&#39;instance de cours prévue et un module d&#39;activité xAPI publié dont l&#39;IRI enregistré est exactement égal à `object.id`. Remplacez `xyzuser@example.com` par cet e-mail d’élève inscrit et remplacez l’exemple d’IRI d’activité par l’IRI de module enregistré. Il n’est pas garanti que ces valeurs d’exemple existent dans votre compte.

**JSON prêt pour le collage :**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

L&#39;instruction enregistre une activité terminée et réussie avec les valeurs de score fournies. `result.completion` et `result.success` expriment des faits différents : terminé et réussi. Un score seul n’est pas une instruction d’achèvement.

**Confirmer le résultat :**
1. Vérifiez la réponse du POST et conservez l&#39;UUID de l&#39;instruction renvoyée. Une réponse normale à une nouvelle instruction est un tableau UUID JSON.
2. Lisez cet UUID avec GET /instructions?statementId={returned-uuid} ; vérifiez l&#39;acteur, l&#39;IRI de l&#39;activité, le résultat, l&#39;horodatage et l&#39;heure stockée.
3. Confirmez le résultat de module cible et l’instance de cours dans le workflow de l’élève/du cours. D’autres modules requis peuvent maintenir le cours incomplet.
4. Demandez à l’administrateur de générer le rapport d’activité xAPI pour la période appropriée et de contrôler l’expérience enregistrée.

### Chaque clé de l’exemple d’achèvement

| Chemin JSON | Type | Valeur et objectif de l’échantillon |
| --- | --- | --- |
| `verb` | objet | Contient l’action. |
| `verb.id` | Chaîne IRI | La liste des tâches terminées identifie l&#39;action d&#39;achèvement ; ne la remplacez pas par du texte d&#39;affichage. |
| `actor` | objet | Identifie la personne dont l&#39;expérience est enregistrée. |
| `actor.mbox` | chaîne | `mailto:xyzuser@example.com` ; adresse e-mail ALM enregistrée, avec le préfixe mailto. |
| `actor.objectType` | chaîne | `Agent` ; représentation de personne utilisée pour l&#39;achèvement de ce module. |
| `object` | objet | Activité d’apprentissage qui a été terminée. |
| `object.id` | Chaîne IRI | L’IRI d’activité du module xAPI enregistré, et non un ID de cours, de ressource ou d’inscription. |
| `object.objectType` | chaîne | `Activity` ; le distingue d&#39;un objet Agent, StatementRef ou SubStatement. |
| `result` | objet | Résultat mesuré associé à cette activité. |
| `result.score` | objet | Valeurs d&#39;évaluation fournies ; elle ne marque pas elle-même la fin. |
| `result.score.max` | Nombre | 100 est la limite supérieure de l’échelle de score brut. |
| `result.score.min` | Nombre | 30 est la limite inférieure de l’échelle de score brut. Ce n&#39;est pas un seuil de passage. |
| `result.score.raw` | Nombre | 70 est le score brut obtenu. Lorsque des limites sont fournies, elles doivent s’y trouver. |
| `result.score.scaled` | Nombre | 0,77 est un score normalisé fourni séparément. La plage autorisée est comprise entre -1 et 1 ; pour le score en pourcentage ordinaire, elle représente 77 %. ALM ne le dérive pas des trois valeurs de score brut dans cette demande. |
| `result.success` | booléen | `true` indique que l&#39;élève a réussi ou atteint la condition de réussite prévue. |
| `result.completion` | booléen | `true` indique que l&#39;activité est terminée. |

**Cohérence de score :** cet exemple préserve un score brut de 70 et un score mis à l&#39;échelle de 0,77. Envoyez-les ensemble uniquement s’ils représentent avec précision la politique de notation de votre plateforme externe. Si votre intention est simplement de 70 %, choisissez la valeur d’échelle correspondante de 0,70. L&#39;API ne réinterprète pas `min: 30` comme une note de passage et ne calcule pas de score mis à l&#39;échelle pour vous.

### Ajouter des informations descriptives, un contexte et des résultats personnalisés

L&#39;exemple suivant conserve les mêmes valeurs d&#39;achèvement et de notation et ajoute des propriétés facultatives. Il s’agit d’un exemple distinct de la même conception de charge utile, et non d’un deuxième événement à publier immédiatement après le premier. Remplacez son UUID et ses horodatages par les valeurs de l’événement réel et utilisez uniquement les champs facultatifs pertinents pour votre intégration. Laissez `stored` géré par le serveur et normalement `authority` en dehors de la demande.

**Méthode et chemin :** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Autorisations et conditions préalables du module :** identiques à celles de la section 6.1. Les IRI d&#39;extension `example.com` personnalisés illustrent un schéma d&#39;application ; remplacez-les par votre vocabulaire approuvé. Les IRI d’activité de contexte décrivent l’expérience et ne créent pas ou n’inscrivent pas de cours ALM.

**Fichier JSON étendu prêt à être collé :**

```json
{
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {
      "en-US": "completed"
    }
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent",
    "name": "Jordan Learner"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safe equipment operation"
      },
      "description": {
        "en-US": "Complete the external equipment safety module."
      },
      "type": "http://adlnet.gov/expapi/activities/lesson",
      "moreInfo": "https://example.com/module-guides/safe-operation",
      "extensions": {
        "https://example.com/xapi/extensions/module-category": "safety",
        "https://example.com/xapi/extensions/content-version": "2.0"
      }
    }
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true,
    "duration": "PT12M30S",
    "extensions": {
      "https://example.com/xapi/extensions/attempt-number": 1,
      "https://example.com/xapi/extensions/competency-breakdown": {
        "procedure": 0.8,
        "judgement": 0.7
      },
      "https://example.com/xapi/extensions/feedback": "All required safety steps completed."
    }
  },
  "context": {
    "registration": "6a170993-6b78-4c77-9399-1f1a62a478ca",
    "platform": "External learning platform",
    "language": "en-US",
    "revision": "2.0",
    "contextActivities": {
      "parent": [
        {
          "id": "https://example.com/xapi/courses/equipment-safety",
          "objectType": "Activity"
        }
      ],
      "grouping": [
        {
          "id": "https://example.com/xapi/programs/onboarding",
          "objectType": "Activity"
        }
      ],
      "category": [
        {
          "id": "https://example.com/xapi/profiles/safety-training",
          "objectType": "Activity"
        }
      ],
      "other": [
        {
          "id": "https://example.com/xapi/campaigns/new-starter-training",
          "objectType": "Activity"
        }
      ]
    },
    "extensions": {
      "https://example.com/xapi/extensions/delivery-mode": "external-platform",
      "https://example.com/xapi/extensions/tags": [
        "onboarding",
        "safety"
      ]
    }
  },
  "timestamp": "2026-01-15T10:30:00.000Z",
  "version": "1.0.3"
}
```

**Confirmer :** conservez l&#39;UUID et lisez l&#39;instruction exacte avec cet ID. Vérifiez séparément les métadonnées ajoutées et le résultat de module prévu. Les extensions personnalisées n&#39;ajoutent pas automatiquement de colonnes ALM UI ni ne créent de nouvelles règles d&#39;étalonnage.

### Propriétés de niveau supérieur facultatives

| Propriété | Type | Objectif et utilisation d’ALM |
| --- | --- | --- |
| `id` | Chaîne UUID | Identité d&#39;instruction attribuée par le client pour le suivi et les nouvelles tentatives. Le POST peut l’allouer lorsqu’il est omis. Le PUT utilise un UUID de requête obligatoire. |
| `timestamp` | Chaîne de date/heure ISO | Lorsque l’expérience s’est produite. Utilisez une valeur UTC en millisecondes, par exemple `2026-01-15T10:30:00.000Z`. Si cette option est omise, l’instant présent est indiqué. Utilisez l&#39;heure de l&#39;événement et non une date d&#39;inscription prédéfinie. |
| `stored` | Chaîne date-heure ISO dans les réponses | Lorsque le LRS a stocké l&#39;enregistrement. Dans le cas d&#39;une écriture publique, ALM fournit cette valeur ; n&#39;essayez pas de la rétrograder. |
| `version` | chaîne | Version de l&#39;instruction xAPI ; utilisez `1.0.3`. Si cette option est omise, ALM fournit sa version xAPI. |
| `authority` | Agent ou groupe | Attribution de la soumission. Normalement, omettez-le et autorisez ALM à renseigner les informations de l’émetteur/de l’application authentifié. Ce n’est pas un moyen d’emprunter l’identité d’un élève ou d’accorder une autorisation. |
| `attachments` | tableau de métadonnées de pièces jointes | Preuves liées à une déclaration. Voir le tableau du champ de pièce jointe ; une référence de fichier n’est pas un badge ou un certificat émis par ALM. |
| `result` | objet | Facultatif pour les enregistrements d’apprentissage généraux. Incluez le résultat approprié pour un workflow de résultats de module ALM. Les propriétés d&#39;achèvement, de succès et de score omises ne deviennent pas fausses ou nulles simplement parce que le DTO d&#39;instruction existe. |
| `context` | objet | Informations facultatives connectant cet événement à l’expérience globale. |
| Propriétés de niveau supérieur arbitraires | emplacement d’extension non pris en charge | N&#39;ajoutez pas une propriété de niveau supérieur personnalisée `attributes`, `extensions`, `voided` ou non associée. Placez les données personnalisées sous les emplacements d’extension définis. |

### Propriétés de l&#39;agent, du verbe et de l&#39;activité

| Propriété | Type | Objectif et limites |
| --- | --- | --- |
| `actor.name` | chaîne | Nom lisible par l’homme facultatif. Il n’identifie ni ne renomme un utilisateur ALM. |
| `actor.mbox` | chaîne | Identité de boîte aux lettres enregistrée pour le relevé d&#39;élève ALM. Utilisez une seule identité prise en charge, et non des identifiants concurrents. |
| `actor.objectType` | chaîne | Utilisez `Agent` dans les exemples d&#39;achèvement. Un groupe ne remplace pas une fin d’élève mappée. |
| `verb.id` | Chaîne IRI | Identité de vocabulaire stable de l&#39;action. |
| `verb.display` | table des langues | Texte d&#39;action localisé facultatif, par exemple `{"en-US":"completed"}`. |
| `object.id` | Chaîne IRI | Identité d’activité stable. Copiez l’IRI du module ALM enregistré lors de la mise à jour de ce module. |
| `object.objectType` | chaîne | `Activity` pour l&#39;exemple d&#39;achèvement. Lorsque cette option est omise pour un objet en forme d&#39;activité, le formulaire d&#39;activité est utilisé. |
| `object.definition` | objet | Données descriptives/d&#39;interaction facultatives relatives à cette activité logique. |
| `object.definition.name` | table des langues | Titre d’activité localisé. Ne renomme pas le cours ALM. |
| `object.definition.description` | table des langues | Description de l’activité localisée. |
| `object.definition.type` | Chaîne IRI | Vocabulaire Type d’activité, tel que leçon, évaluation ou interaction cmi. ; pas un paramètre de type de cours ALM. |
| `object.definition.moreInfo` | chaîne d’URL | Emplacement d’informations lisibles par l’homme, distinct de l’identifiant Activité. |
| `object.definition.extensions` | Objet JSON avec clé IRI | Métadonnées de définition d&#39;activité personnalisées. |
| `object.definition.interactionType` | chaîne | Catégorie d’interaction pour les enregistrements de questions/interactions. Utilisez les valeurs d’interaction prises en charge correspondantes décrites ci-dessous. |
| `object.definition.correctResponsesPattern` | tableau de chaînes | Modèles de réponse pour une interaction. Incluez un type d’interaction lorsque vous fournissez les modèles de réponse corrects. |
| `object.definition.choices` | tableau de composants | Options de choix pour une interaction de choix ou de séquençage. |
| `object.definition.scale` | tableau de composants | Options de mise à l’échelle pour une interaction semblable. |
| `object.definition.source` | tableau de composants | Composants sources pour les interactions correspondantes. |
| `object.definition.target` | tableau de composants | Ciblez les composants pour les interactions correspondantes. |
| `object.definition.steps` | tableau de composants | Étapes pour les interactions de performances. |
| Composant `id` | chaîne | Un identifiant de choix/échelle/étape local défini par le fournisseur d’activité. Il ne s’agit pas d’un UUID de déclaration ou d’un ID utilisateur ALM. |
| Composant `description` | table des langues | Description localisée de ce composant d’interaction. |
| Clé de mappage de langue, telle que `en-US` | balise de langue | Identifiant linguistique. Chaque valeur est une chaîne ; un mappage de langue n’est pas une valeur de texte brut. |

Pour les instructions d&#39;élève ALM et les opérations de profil d&#39;agent, utilisez l&#39;identité `mbox` enregistrée. Seul `mbox` est pris en charge pour l’acteur : une identité `account`, `openid` ou `mbox_sha1sum` copiée à partir d’un exemple xAPI général est rejetée avec HTTP 400 et un corps vide. La boîte aux lettres doit appartenir à un utilisateur actif du même compte et un jeton d&#39;élève doit utiliser la boîte aux lettres de l&#39;élève. Une autorité remplie par le serveur ou un modèle de personne peut avoir une forme d’identité différente.

Les valeurs d’interaction utilisées pour les définitions d’interaction xAPI sont les suivantes : `true-false`, `choice`, `fill-in`, `long-fill-in`, `matching`, `performance`, `sequencing`, `likert`, `numeric` et `other`. Veillez à ce que le codage des réponses et les tableaux de composants restent cohérents avec l’interaction sélectionnée. Un enregistrement au niveau des questions ne complète pas, à lui seul, le module ALM dont l’IRI identifie l’ensemble de la formation.

### Propriétés des résultats et effets d’apprentissage

| Propriété | Type | Objectif et comportement |
| --- | --- | --- |
| `result.completion` | booléen | État d&#39;achèvement pour l&#39;activité/le module mappé. Ne le déduisez pas d’un score. |
| `result.success` | booléen | État Réussite/réussite, distinct de l’état Achèvement. |
| `result.score.scaled` | Nombre | Score normalisé ; doit être compris entre -1 et 1. Fournissez une fraction non négative pour un résultat en pourcentage ordinaire. |
| `result.score.raw` | Nombre | Score atteint à l’échelle du fournisseur. |
| `result.score.min` | Nombre | Limite inférieure de l’échelle brute, et non seuil de réussite. |
| `result.score.max` | Nombre | Limite supérieure de l’échelle brute. Conserver le maximum au minimum et le maximum à l’intérieur des limites fournies. |
| `result.response` | chaîne | Réponse de l’élève ou réponse spécifique à l’activité. Cela enrichit l’enregistrement ; il ne s’agit pas d’un point d’entrée automatique de configuration de quiz ALM. |
| `result.duration` | Chaîne de durée ISO | Temps écoulé, par exemple `PT12M30S` pendant 12 minutes 30 secondes. Pour un résultat de module mappé, la durée peut être ajoutée au temps d’apprentissage accumulé. |
| `result.extensions` | Objet JSON avec clé IRI | Données de résultat personnalisées. Une extension d&#39;étalonnage reconnue par ALM peut avoir un effet différent de votre propre extension descriptive. |

Utilisez les heures/minutes/secondes écoulées pour le temps d&#39;apprentissage du module plutôt que des mois ou des années calendaires. N&#39;utilisez pas un score pour coder la progression, n&#39;envoyez pas une durée en tant que nombre non qualifié, et ne relisez pas un événement sous un nouvel UUID juste pour vérifier l&#39;achèvement.

ALM résout l’élève, le cours, le module et l’instance de cours avant d’appliquer le résultat du module. Un résultat correspondant peut marquer l’apprentissage comme démarré, mettre à jour les valeurs d’achèvement/de réussite/de score fournies, ajouter une durée et déclencher des vérifications d’achèvement. Il peut y avoir d&#39;autres exigences de cours. Ne vous engagez pas à ce qu&#39;un résultat stocké soit équivalent à un cours terminé.

**Ce qui détermine la progression du module.** L&#39;instruction `verb` n&#39;est pas utilisée pour mettre à jour la progression du module. Toute instruction dont `object.id` correspond à l&#39;IRI d&#39;activité d&#39;un module et qui porte un `result` peut mettre à jour ce module pour l&#39;élève et l&#39;instance de cours résolus :

- `result.completion: true` marque le module comme terminé et enregistre l&#39;instruction `timestamp` comme date d&#39;achèvement. Une instruction ultérieure avec `result.completion: false` remplace l&#39;état d&#39;achèvement stocké. N&#39;envoyez donc pas `completion: false` pour un module que l&#39;élève a déjà terminé, sauf si vous prévoyez cette modification.
- `result.success` et les valeurs `result.score` remplacent les valeurs stockées à partir d&#39;instructions antérieures. `result.duration` est ajouté au temps cumulé.
- La première instruction avec un `result` pour un module qui n&#39;a pas été démarré enregistre l&#39;instruction `timestamp` comme date de début.

**Sélection de l&#39;instance de cours.** Lorsque vous l&#39;envoyez, ALM utilise l&#39;extension `courseInstanceId` dans `object.definition.extensions` (un IRI qui se termine par `/object/extensions/courseInstanceId` ; demandez à l&#39;assistance ALM l&#39;IRI exact pour votre environnement). Sinon, ALM utilise l’inscription de l’élève uniquement dans le cours. Si l’élève n’a pas d’inscription ou en a plusieurs, ALM ne peut pas choisir d’instance. La demande aboutit toujours avec une réponse normale et l&#39;instruction est stockée, mais le résultat du module n&#39;est **pas** mis à jour. Lorsqu&#39;un élève a plusieurs inscriptions à un cours, y compris une inscription supplémentaire créée via plusieurs inscriptions, envoyez toujours l&#39;extension `courseInstanceId`. Voir [6.11 Élèves avec plusieurs inscriptions à un cours](#learners-with-more-than-one-enrollment-in-a-course).

### Propriétés de contexte

| Propriété | Type | Objectif et limites |
| --- | --- | --- |
| `context.registration` | Chaîne UUID | Met en corrélation les déclarations associées pour une expérience ou une tentative. Il ne s’agit pas d’un ID d’inscription ALM ou d’un commutateur d’instance automatique. |
| `context.instructor` | Agent ou groupe | Contexte de l&#39;instructeur. La validation de l’acteur s’applique également à cette identité : un administrateur peut utiliser un agent de même compte éligible ; un élève ne doit pas utiliser ce champ pour soumettre une identité d’agent autrement non autorisée. |
| `context.team` | Groupe | Contexte de l’équipe ; les membres restent soumis aux vérifications d’identité et d’autorisation prises en charge. N’introduisez pas d’identités de groupe dans l’exemple d’achèvement de l’élève de base sans tester le workflow prévu. |
| `context.contextActivities` | objet | Associations d&#39;activité utilisant les quatre tableaux ci-dessous. |
| `context.contextActivities.parent` | ensemble d&#39;activités | Activité contenant directement l&#39;élément, telle que le cours externe qui contient cette leçon. |
| `context.contextActivities.grouping` | ensemble d&#39;activités | Associations plus larges, comme un programme ou un regroupement d&#39;apprentissage organisationnel. |
| `context.contextActivities.category` | ensemble d&#39;activités | Vocabulaire de catégorie/profil qui décrit la convention d’instruction ; il ne s’agit pas d’un document de profil utilisateur ALM. |
| `context.contextActivities.other` | ensemble d&#39;activités | Associations d&#39;activité supplémentaires non représentées par les catégories précédentes. |
| Activité de contexte `id` et `objectType` | Chaîne IRI et chaîne | Champs d&#39;identité Activité identiques utilisés dans `object` ; ces exemples utilisent `objectType: Activity`. |
| `context.revision` | chaîne | Révision du contenu expérimenté. La version d’un module ALM n’est pas modifiée. |
| `context.platform` | chaîne | Plateforme sur laquelle l’expérience s’est produite. |
| `context.language` | chaîne de balise de langue | Langue de l&#39;expérience, par exemple `en-US`. Cela ne modifie pas les préférences de l’interface utilisateur de l’élève. |
| `context.statement` | Objet StatementRef | Référence à une autre instruction associée ; utilisez son UUID réel et `objectType: StatementRef`. |
| `context.extensions` | Objet JSON avec clé IRI | Circonstances personnalisées de cette expérience. |

Si `revision` ou `platform` est inclus, l&#39;objet instruction doit être une activité. Ne les ajoutez pas à un objet Agent, Group, StatementRef ou SubStatement qui attend le même comportement.

### Extensions : choisir le bon emplacement et les clés stables

| Lieu | Utilisez-le pour | Exemples dans la payload développée |
| --- | --- | --- |
| `object.definition.extensions` | Propriétés de l&#39;activité/du contenu logique. | `.../module-category` = `safety`; `.../content-version` = `2.0`. |
| `context.extensions` | Les circonstances de cette expérience particulière. | `.../delivery-mode` = `external-platform` ; `.../tags` = tableau de chaînes d&#39;intégration/de sécurité. |
| `result.extensions` | Résultats mesurés ou rétroaction. | `.../attempt-number` = 1 ; `.../competency-breakdown` = l&#39;objet numérique ; `.../feedback` = la chaîne de retour d&#39;informations. |

Chaque clé d&#39;extension doit être un IRI complet. Préférez un vocabulaire existant ou un espace de noms que votre organisation possède ou est autorisée à utiliser. Conservez la même signification et la même forme de valeur JSON pour chaque clé dans toutes les instructions. Les valeurs peuvent être des chaînes, des nombres, des booléens, des tableaux ou des objets ; ALM ne requiert pas que chaque valeur d&#39;extension soit une chaîne.

Les clés `procedure` et `judgement` dans la valeur de répartition des compétences sont des noms de mesure définis par l&#39;application, chacun avec une valeur numérique. Ce ne sont pas des ID de compétence ALM et ils n’attribuent pas de compétence ALM. La valeur `tags` est un tableau de chaînes et non une chaîne séparée par des virgules. Aucun de ces exemples de clés personnalisées ne fournit de jeton, ne modifie de rôle, ne crée d&#39;inscription ou ne remplace la stratégie de cours.

ALM peut reconnaître les extensions de résultats désignées pour la progression du module et les commentaires. Leurs IRI exacts doivent être les identifiants ALM configurés et approuvés pour votre environnement. Ne devinez pas ces IRI à partir d&#39;un nom d&#39;hôte ou ne traitez pas une clé personnalisée arbitraire se terminant par `progress` ou `comment` comme une instruction d&#39;étalonnage ALM. Les touches `example.com` ci-dessus sont des données personnalisées descriptives.

Confirmez une extension ajoutée en lisant l&#39;instruction stockée exacte et en vérifiant son emplacement, sa clé IRI, son type de valeur et sa valeur. Ne supposez pas qu&#39;une clé personnalisée est un filtre de GET d&#39;instruction pris en charge ou une colonne de rapport dédiée.

### Objets d&#39;instruction polymorphes et attribution

| `object.objectType` | Champs clés | Signification et prudence en matière d’ALM |
| --- | --- | --- |
| `Activity` | `id`, facultatif `definition` | Formulaire d&#39;achèvement du module mappé. |
| `Agent` | `mbox`, facultatif `name` | Une expérience sur une personne. Les vérifications d&#39;identité des agents pris en charge s&#39;appliquent toujours ; il ne s&#39;agit pas du formulaire Activité utilisé pour compléter le module. |
| `Group` | Identité et membres du groupe | Modèle xAPI général. Ne le remplacez pas par un élève ALM individuel et n’assumez pas la prise en charge illimitée du workflow de groupe. |
| `StatementRef` | UUID `id` | Référence à une instruction stockée, y compris la cible d&#39;une instruction d&#39;annulation. |
| `SubStatement` | `actor`, `verb`, `object`, résultat/contexte/horodatage facultatif | Instruction incorporée. Il ne peut pas contenir une autre SubStatement comme objet et il ne dispose pas d&#39;un UUID LRS autonome. |

Une réponse `authority` peut être un agent ou un groupe représentant l&#39;application et l&#39;émetteur authentifié. Pour un groupe, `member` est un tableau ; un membre peut inclure une application `account` avec `homePage` et `name`. Il s’agit de valeurs d’attribution, pas d’informations d’identification ou d’ID de compte ALM nouvellement émis. Lisez le type d&#39;objet avant de supposer que chaque autorité est un agent réservé à l&#39;e-mail.

### Propriétés de la pièce jointe

| Propriété | Type | Objectif et exigences |
| --- | --- | --- |
| `attachments` | tableau | Un ou plusieurs objets de métadonnées, et non les octets du fichier binaire. |
| `attachments[].usageType` | Chaîne IRI | Pourquoi la pièce jointe accompagne-t-elle la déclaration ? Obligatoire. |
| `attachments[].display` | table des langues | Nom de la pièce jointe lisible par l’homme. Obligatoire. |
| `attachments[].description` | table des langues | Description plus complète facultative. |
| `attachments[].contentType` | chaîne MIME | Type de média de fichier réel. Obligatoire. |
| `attachments[].length` | entier | Longueur d&#39;octet réelle non nulle. Requis pour ces exemples/workflows. |
| `attachments[].sha2` | chaîne de hachage | Hachage des octets de la pièce jointe réelle. Obligatoire ; n’inventez jamais de hachage factice pour un vrai téléchargement. |
| `attachments[].fileUrl` | chaîne d’URL | Emplacement approuvé pour la récupération du fichier lorsqu’il n’est pas fourni en tant que contenu en plusieurs parties. |
| `X-Experience-API-Hash` multipart | valeur d’en-tête | Fait correspondre une pièce jointe fournie à son hachage de métadonnées. |

Les exemples d’achèvement omettent intentionnellement les pièces jointes afin qu’elles ne dépendent pas d’un fichier indisponible, d’un faux hachage ou d’un exemple d’URL de preuve. Si vous ajoutez une pièce jointe, fournissez ses métadonnées requises réelles et le contenu du fichier dans la demande en plusieurs parties prise en charge ou la référence de fichier appropriée. La gestion des pièces jointes multiparties ALM n&#39;est pas une interface de lot binaire à instructions multiples générale. Utilisez une instruction unique pour un téléchargement en plusieurs parties et vérifiez les octets chargés et le hachage pendant la récupération.

Conservez les métadonnées de la pièce jointe d’origine, le hachage, la longueur en octets et l’URL du fichier dans votre journal d’intégration. Les réponses de GET d&#39;instruction ALM peuvent omettre le tableau de métadonnées `attachments`, y compris de la partie JSON d&#39;une réponse en plusieurs parties `attachments=true`. Le contenu chargé peut toujours être renvoyé en plusieurs parties distinctes avec des en-têtes de contenu et un hachage correspondant. Une référence `fileUrl` seule ne signifie pas qu&#39;ALM télécharge ou reflète ce fichier ; ne vous attendez pas à une partie supplémentaire du contenu du fichier uniquement parce que la référence a été acceptée.

Pour plus de conseils sur la conception des champs, voir [Instructions 101](https://xapi.com/statements-101/), [Résultat](https://xapi.com/blog/deep-dive-result/), [Contexte](https://xapi.com/blog/deep-dive-context/), [Extensions](https://xapi.com/blog/deep-dive-extensions/) et [Pièces jointes](https://xapi.com/blog/deep-dive-attachments/).

### Élèves ayant plusieurs inscriptions à un cours

Un élève peut détenir plusieurs inscriptions à un même cours : une inscription principale et, lorsque le cours autorise plusieurs inscriptions, des inscriptions supplémentaires dans d&#39;autres instances. La section concernant les inscriptions multiples du guide du développeur d’objets d’apprentissage décrit comment ces inscriptions sont créées. ALM applique un résultat de module à une instance de cours, de sorte qu&#39;une instruction pour cet élève doit identifier l&#39;instance prévue.

**Comment ALM choisit l&#39;instance.** Pour une instruction provenant d&#39;un fournisseur d&#39;activité externe, ALM résout l&#39;instance dans l&#39;ordre suivant :

1. **L&#39;extension `courseInstanceId`.** Si `object.definition.extensions` contient l&#39;extension `courseInstanceId`, ALM utilise sa valeur comme instance. La valeur est l&#39;ID d&#39;instance numérique, par exemple `81401`, et non l&#39;ID public `course:70001_81401`.
2. **Inscriptions de l’élève au cours.** Sans l&#39;extension, ALM examine toutes les inscriptions de l&#39;élève au cours : l&#39;inscription principale et chaque inscription supplémentaire, quel que soit l&#39;état, y compris les inscriptions terminées. Il utilise l&#39;instance uniquement lorsqu&#39;il existe exactement une inscription.
3. **Un module IRI spécifique à l&#39;instance.** Si l&#39;IRI d&#39;activité du module appartient à une instance de cours spécifique au lieu du module dans son ensemble, ALM peut prendre l&#39;instance de l&#39;IRI lorsque les deux premières étapes ne donnent aucune instance. Demandez à l&#39;auteur ou à l&#39;administrateur si votre IRI de module est spécifique à l&#39;instance ; ne vous fiez pas à cette étape.
4. **Aucune instance.** Si aucune des étapes ne fournit d’instance, ALM ne met pas à jour le résultat du module. La demande renvoie toujours une réponse positive et l&#39;instruction est stockée.

`context.registration` ne participe pas à ce choix.

| Les inscriptions de l’élève au cours | Extension `courseInstanceId` | Résultat du module |
| --- | --- | --- |
| Une seule inscription | Non envoyé | Appliqué à l&#39;instance de cette inscription |
| Une inscription principale et une ou plusieurs inscriptions supplémentaires | Non envoyé | Non appliqué, sauf si le module IRI est spécifique à l&#39;instance |
| N’importe quel nombre | Envoyés | Appliqué à l&#39;instance dans l&#39;extension. Envoyer une instance dans laquelle l’élève est inscrit |
| Aucune | Non envoyé | Non appliqué. L’élève doit être inscrit |

**Éléments à envoyer.**

- Envoyez l&#39;extension `courseInstanceId` sur chaque déclaration d&#39;achèvement ou de progression d&#39;un cours qui permet plusieurs inscriptions, même lorsque l&#39;élève ne dispose que d&#39;une seule inscription aujourd&#39;hui. L&#39;ajout d&#39;une inscription supplémentaire modifie ultérieurement la façon dont les instructions sans extension sont résolues : elles arrêtent la mise à jour du module.
- Utilisez l’ID numérique de l’instance dans laquelle l’élève est inscrit. Lisez-le à partir de `data.relationships.loInstance.data.id` de l&#39;inscription prévue (par exemple `course:70001_81401`) et conservez le numéro après le trait de soulignement. La liste des élèves renvoie des inscriptions supplémentaires uniquement avec `includeMultiInstanceEnrollments=true`. Vous pouvez également lire les ID d&#39;instance à partir des détails du cours avec `include=instances`, comme indiqué dans [Découvrir l&#39;IRI du module jusqu&#39;à la v2](#discover-the-module-iri-through-v2).
- Demandez à l’assistance ALM l’extension IRI exacte pour votre environnement. Il se termine dans `/object/extensions/courseInstanceId`.

**Exemple.** L&#39;extension se trouve dans la définition d&#39;activité de `object`. Remplacez la base d&#39;extension par l&#39;IRI exact du support ALM, et remplacez la boîte aux lettres, l&#39;IRI d&#39;activité et l&#39;ID d&#39;instance par les valeurs de votre compte.

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "extensions": {
        "https://REPLACE-WITH-BASE-FROM-ALM-SUPPORT/object/extensions/courseInstanceId": 81401
      }
    }
  },
  "result": {
    "success": true,
    "completion": true
  }
}
```

**Confirmez le résultat.**

1. Lire l&#39;UUID d&#39;instruction retourné avec `GET /statements?statementId={returned-uuid}`.
2. Lisez l&#39;inscription de l&#39;instance prévue par son propre ID d&#39;inscription, avec `include=loResourceGrades.loResource`, et confirmez le résultat du module à cet endroit. Vérifiez que les autres inscriptions de l’élève au cours n’ont pas été modifiées.
3. Si le module n’a pas changé et que la réponse a été positive, examinez d’abord le nombre d’inscriptions et la valeur de l’extension. Un résultat de module ignoré n’est pas signalé comme une erreur.

## Instruction

Utilisez des instructions pour enregistrer, récupérer et invalider les expériences d’apprentissage. Un événement completed-module appartient à cet ensemble. POST et PUT stockent les enregistrements ; il ne s&#39;agit pas non plus de la modification d&#39;une instruction existante à l&#39;aide d&#39;un PATCH.

### Point de terminaison 1 : POST /instructions

**Objectif :** stocker une instruction d&#39;apprentissage ou un petit ensemble d&#39;instructions. Le corps d’achèvement à un objet est utile lorsqu’une plateforme externe termine un module ALM xAPI.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; chaque agent d&#39;élève concerné doit réussir la validation de l&#39;identité de l&#39;appelant. |
| Administrateur | `admin:xapi` ; agents de compte enregistrés éligibles. |
| Corps de la demande | Instruction ou tableau JSON brut ; obligatoire. |
| Pagination | Aucun pour l&#39;écriture ; la réponse est normalement un tableau d&#39;UUID d&#39;instruction. |
| Tri | Non applicable à l’écriture. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `X-Experience-API-Version` | Oui | Envoyer `1.0.3`. |
| `Content-Type` | Oui pour cet exemple | Envoyer `application/json`. |
| `Authorization` | Oui | Attribution de support xAPI correspondante. |
| Corps du fichier JSON | Oui | Instruction elle-même ou tableau ; pas d&#39;enveloppe `data` ou `attributes`. |
| Instruction `id` | Non pour le POST | Nouvel UUID pour un nouvel événement ; conservez le même UUID pour la nouvelle tentative/vérification. |

**Conditions préalables et remplacements :** suivez la [configuration du module](#set-up-an-xapi-module-and-test-course). Remplacez la boîte aux lettres par l’élève inscrit autorisé et l’IRI d’activité par l’IRI du module xAPI enregistré. Les appels contextuels de l’élève ne peuvent pas attribuer l’événement à un autre élève. Un IRI correspondant ne crée pas d&#39;inscription.

**requête HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/statements
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON prêt pour le collage :**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

Toutes les clés sont expliquées dans le tableau [champ d&#39;achèvement](#every-key-in-the-completion-sample). Pour le nom facultatif, les définitions localisées, la durée, le contexte et les valeurs d&#39;extension personnalisées, utilisez la [charge utile étendue](#add-descriptive-information-context-and-custom-results) expliquée séparément. Ne publiez pas les deux exemples sous la forme de deux enregistrements du même événement.

**Réponse type à un nouvel événement :** `200 OK`, avec un tableau UUID :

```json
[
  "2b5581fa-413c-4f11-8ad8-fa604c408d16"
]
```

L&#39;UUID est la nouvelle identité de l&#39;instruction. Il ne s’agit pas d’un ID d’utilisateur, d’activité ou d’inscription. Pour une demande de baie, conservez les ID renvoyés et confirmez les enregistrements prévus plutôt que de vous fier uniquement à la longueur de la baie après une nouvelle tentative inhabituelle.

**Petit corps de lot :** le tableau ci-dessous montre la forme JSON pour un événement. Ajoutez uniquement des événements véritablement distincts avec leurs propres UUID.

```json
[
  {
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/completed"
    },
    "actor": {
      "mbox": "mailto:xyzuser@example.com",
      "objectType": "Agent"
    },
    "object": {
      "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
      "objectType": "Activity"
    },
    "result": {
      "score": {
        "max": 100,
        "min": 30,
        "raw": 70,
        "scaled": 0.77
      },
      "success": true,
      "completion": true
    },
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
]
```

**Confirmer le résultat :**
1. Conserver chaque UUID renvoyé.
2. Lisez chaque enregistrement prévu à l&#39;aide de GET /instructions avec `statementId` uniquement, ainsi que toutes les options de format de réponse prises en charge.
3. Confirmer l’identité de l’acteur, l’IRI de l’activité et le résultat ; permettre la visibilité des enregistrements après le traitement.
4. Vérifiez le module mappé et l&#39;instance de cours concernée séparément.

**Erreurs et avertissements :**
- `401` ou autre échec d&#39;autorisation : échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.
- `400` : JSON incorrect/non pris en charge, identité non valide, ID en conflit dans un lot, scores/temps non valides ou pièces jointes non valides. Suivez les [vérifications JSON](#headers-query-values-and-json) et les [vérifications d’identité](#identity-course-and-activity-checks).
- `409` : un UUID existant est en conflit avec l&#39;enregistrement envoyé. Suivez [les vérifications d&#39;ID de relevé](#statement-ids-duplicates-and-voiding).
- `500` : échec du traitement ; suivez les [conseils en cas d&#39;erreur de serveur](#server-errors-and-throttling) et vérifiez les ID d&#39;origine avant de réessayer.
- Un tableau vide peut renvoyer `200` avec `[]`. Un UUID comparable précédemment stocké peut retourner `204` plutôt qu&#39;un nouveau tableau UUID. Aucune des deux réponses ne prouve que chaque nouvel événement dans un lot mixte de reprises a été stocké.
- **UUID existant dans un lot.** Si un ID d&#39;instruction du tableau est déjà stocké avec un contenu comparable, la requête entière renvoie `204` sans corps et aucune des autres instructions du tableau n&#39;est stockée, y compris les nouvelles. Un ID stocké avec un contenu différent renvoie `409`. Un ID répété dans le même tableau, ou toute instruction non valide, renvoie `400` pour l&#39;ensemble de la demande et rien n&#39;est stocké ; la vérification d&#39;un ID déjà stocké s&#39;exécute en premier, de sorte qu&#39;un lot qui en contient un peut renvoyer `204` avant que les autres instructions ne soient validées. Envoyez des relevés que vous n’avez jamais envoyés auparavant dans une demande distincte.
- **Le stockage est asynchrone.** Une instruction est stockée peu de temps après l&#39;acceptation de la demande, de sorte que la vérification en double d&#39;une nouvelle tentative peut la manquer. Si vous réessayez immédiatement avec le même ID d&#39;instruction, le score et la GET du résultat peuvent être appliqués une seconde fois, et un POST réussi peut temporairement ne pas trouver l&#39;instruction. Attendez avant de relire l&#39;instruction et ne la renvoyez pas uniquement parce qu&#39;elle n&#39;est pas encore visible.
- Les effets de durée et d’évaluation rendent une nouvelle tentative d’UUID non sécurisée pour le même événement d’apprentissage. Ce guide ne contient aucune garantie transactionnelle automatique ou maximale pour le nombre de lots.

### Point de terminaison 2 : PUT /instructions

**Objectif :** stockez une seule instruction sous l&#39;UUID attribué par votre application. Utilisez-le pour un nouvel événement avec une identité connue et non pour modifier un enregistrement stocké.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; l&#39;acteur élève doit correspondre à l&#39;appelant. |
| Administrateur | `admin:xapi` ; l&#39;acteur doit être éligible dans le compte. |
| Corps de la demande | Une instruction JSON brute ; obligatoire. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `statementId` | Oui | Interrogez l’UUID pour l’enregistrement en question. Générez un nouvel UUID pour un nouvel événement ou utilisez l&#39;UUID de l&#39;événement d&#39;origine pour une nouvelle tentative contrôlée. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution de support xAPI correspondante. |
| `Content-Type` | Oui pour JSON | `application/json`. |
| Corps du fichier JSON | Oui | Une déclaration. Si le corps `id` est présent, il doit être égal à `statementId`. |

**Conditions préalables et remplacements :** utilisez les mêmes conditions d&#39;inscription, d&#39;IRI de module enregistré, d&#39;inscription et de rôle que le POST. Remplacez l&#39;UUID de requête par l&#39;UUID de cet événement. Le corps suivant omet délibérément `id`, il n&#39;y a donc aucune incompatibilité d&#39;identité chemin/corps.

**requête HTTP:**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON prêt pour le collage :**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

**Réponse :** `204 No Content` en cas de réussite ; ne l’analysez pas en tant qu’objet JSON. Un événement comparable répété peut également produire `204` sans modifier l&#39;instruction stockée.

**Confirmez :** GET /instructions?statementId={the-same-uuid}, puis vérifiez l&#39;enregistrement et le module mappé séparément. Pour un événement stocké, conservez son identité et son contenu d’origine plutôt que d’essayer de les écraser.

**Erreurs et avertissements :** l&#39;UUID non valide/manquant, la version/l&#39;en-tête non valide, le corps mal formé, l&#39;échec d&#39;identité ou l&#39;incompatibilité d&#39;ID de corps/requête peut renvoyer `400` ; un UUID en conflit réutilisé peut renvoyer `409` ; les échecs de traitement peuvent renvoyer `500`. Suivez les [vérifications de requête/JSON](#headers-query-values-and-json), les [vérifications d’identité](#identity-course-and-activity-checks) et les [vérifications d’ID d’instruction/nouvelles tentatives](#statement-ids-duplicates-and-voiding). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 3 : GET /instructions

**Objectif :** récupérez une instruction normale ou annulée par UUID, ou une collection filtrée pour un workflow d&#39;enregistrement d&#39;apprentissage approuvé.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; le filtre de collection est limité à l&#39;agent authentifié. Les lectures individuelles valident également l’identité de l’élève. `voidedStatementId` n&#39;est pas disponible en tant qu&#39;élève en lecture illimitée. |
| Administrateur | `admin:xapi`; enregistrements de compte, y compris les lectures de relevés annulés éligibles. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | `limit`, `offset` et a renvoyé `more` suite. Limite effective par défaut 5. |
| Tri | Temps stocké décroissant par défaut ; `ascending=true` demande un ordre croissant. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Requête/en-tête | Obligatoire | Par défaut/type | Objectif et restrictions |
| --- | --- | --- | --- |
| `X-Experience-API-Version` | Oui | `1.0.3` | En-tête de version obligatoire. |
| `Authorization` | Oui | Jeton du porteur | Attribution xAPI correspondante. |
| `statementId` | Non | Chaîne UUID | Récupérer un enregistrement non annulé. Ne pas combiner avec des filtres de collection. |
| `voidedStatementId` | Non | Chaîne UUID | Récupérer un enregistrement d&#39;origine qui a été annulé. S&#39;excluant mutuellement avec `statementId` ; les lectures des élèves sont restreintes. |
| `agent` | Non | Agent stringifié JSON | L’administrateur sélectionne un agent de compte enregistré ; l’identité de l’élève est limitée à l’appelant. |
| `verb` | Non | Chaîne IRI | Filtrer par `verb.id` à partir du vocabulaire ou d&#39;un enregistrement précédent. |
| `activity` | Non | Chaîne IRI | Filtrer par ID d’activité. Il n&#39;est pas nommé `activityId` sur ce point de terminaison. |
| `registration` | Non | Chaîne UUID | Filtrer par `context.registration` enregistré. |
| `related_agents` | Non | `false`, booléen | Développez la recherche d&#39;agent pour les postes d&#39;agent associés, tels que l&#39;autorité et le contexte. N’accorde pas d’autorisations supplémentaires. |
| `related_activities` | Non | `false`, booléen | Commutateur facultatif de correspondance d’activité. N’en dépendez pas pour découvrir des correspondances d’activité contextuelles uniquement ; suivez les conseils ci-dessous. |
| `since` | Non | date-heure ISO | Conservé strictement après cette date. |
| `until` | Non | date-heure ISO | Stocké au plus tard à cette heure. |
| `limit` | Non | Date d’entrée en vigueur 5, entier | Format de page délimité positif ; les valeurs non positives utilisent la valeur par défaut. |
| `offset` | Non | 0, entier | Nombre de lignes ignorées ; préférez la suite renvoyée. |
| `ascending` | Non | `false`, booléen | Trier par heure stockée. |
| `format` | Non | `exact`, chaîne | Valeurs autorisées : `exact`, `ids`, `canonical`. Gardez `exact` pour la vérification complète de l’enregistrement d’origine. |
| `attachments` | Non | `false`, booléen | `true` demande une réponse en plusieurs parties avec gestion du contenu des pièces jointes. |
| `Accept-Language` | Non | Préférences de langue | Pertinent pour le rendu localisé/canonique ; pas un paramètre d’autorisation ou d’interface utilisateur de l’élève. |

Les restrictions d&#39;enregistrement unique **:** `statementId` et `voidedStatementId` ne peuvent pas être utilisées ensemble. Ne combinez aucun de ces identifiants avec `agent`, `verb`, `activity`, `registration`, les indicateurs associés, `since`, `until`, `offset`, `limit` ou `ascending`. `format` et `attachments` sont des choix de réponse, mais utilisez `format=exact` et aucune pièce jointe pour la vérification d’identité la plus simple.

**Découverte de l&#39;activité de contexte :** Une réponse réussie avec `related_activities=true` ne garantit pas que chaque parent, groupe, catégorie ou autre activité `contextActivities` correspondant sera retourné. Conservez l’ID d’activité principal comme filtre d’activité fiable pour les exemples de ce guide. Pour une exigence de rapport contextuelle uniquement, récupérez le jeu d&#39;enregistrement/de temps stocké autorisé approprié et inspectez les baies `context.contextActivities` retournées. N&#39;interprétez pas une requête contextuelle vide comme preuve qu&#39;aucune instruction de ce type n&#39;a été enregistrée.

**Nettoyer l&#39;appel de collection :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
Accept: application/json
```

**Réponse type de la collection :**

```json
{
  "statements": [
    {
      "verb": {
        "id": "http://adlnet.gov/expapi/verbs/completed"
      },
      "actor": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "object": {
        "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
        "objectType": "Activity"
      },
      "result": {
        "score": {
          "max": 100,
          "min": 30,
          "raw": 70,
          "scaled": 0.77
        },
        "success": true,
        "completion": true
      },
      "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
      "timestamp": "2026-01-15T10:30:00.000Z",
      "stored": "2026-01-15T10:30:02.000Z",
      "authority": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "version": "1.0.3"
    }
  ],
  "more": "https://captivateprimelrs.adobe.com/api/xapi/statements?offset=1&limit=1"
}
```

Il s’agit d’une page d’illustration d’une ligne avec une suite. L&#39;URL `more` réelle contient les paramètres de cette demande ; utilisez l&#39;URL renvoyée plutôt que cet exemple d&#39;URL. `more` peut être absent. Une requête valide sans enregistrement correspondant peut renvoyer `{"statements":[]}`.

**Ajouter un filtre, puis une fenêtre temporelle limitée :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&limit=5

GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&since=2026-01-15T00%3A00%3A00.000Z&until=2026-01-15T23%3A59%3A59.000Z&limit=5&ascending=true
```

Remplacez l&#39;IRI d&#39;activité et la fenêtre temporelle par votre véritable cible de reporting. Un filtre d&#39;élève de la collection peut correspondre à l&#39;agent authentifié dans l&#39;acteur ou à toute autre position d&#39;agent direct prise en charge ; cela ne signifie pas que chaque relevé de compte est visible. Une lecture d’ID individuel peut appliquer une validation d’identité d’élève plus stricte qu’une association de collections.

**Appel à enregistrement unique :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

**Réponse à un seul enregistrement :** l&#39;instruction elle-même, pas un wrapper `statements` à un élément :

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  },
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "stored": "2026-01-15T10:30:02.000Z",
  "authority": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "version": "1.0.3"
}
```

`id` est l’UUID de l’enregistrement, `timestamp` est l’heure de l’événement, `stored` est l’heure de stockage LRS, `authority` est l’attribution de l’envoi et `version` est la version xAPI. Les champs Acteur/Verbe/Objet/Résultat sont expliqués à la section 6. Les valeurs d’autorité peuvent différer entre les envois de l’élève et de l’administrateur.

**Formats de réponse :** `exact` est la représentation d&#39;enregistrement par défaut. `ids` réduit l&#39;identification des objets et peut omettre les détails d&#39;affichage/nom/définition. `canonical` utilise les définitions stockées disponibles et les préférences de langue. N&#39;exigez pas les mêmes clés descriptives ou détails de pièce jointe pour chaque format et ne transformez pas ces formats en demandes v2 `include`.

Utilisez `exact` pour la vérification de routine des enregistrements. Si une lecture non exacte échoue ou expire, réessayez le même UUID avec `format=exact` plutôt que de modifier ou de repositionner l&#39;événement d&#39;apprentissage. Une lecture exacte réussie ne garantit pas qu’une autre représentation du même enregistrement réussira. Si l’échec est spécifique à une représentation, conservez les détails du statut/de la demande biffés et contactez le support ALM.

**Erreurs et avertissements :**
- Une version non valide, un paramètre inconnu, un agent/UUID/temps mal formé ou des filtres à ID unique incompatibles peuvent renvoyer `400`. Suivez les [vérifications des demandes](#headers-query-values-and-json).
- Un UUID d&#39;instruction normale non existant peut retourner `404`. La lecture d&#39;un original annulé via `statementId` peut également renvoyer `404` ; une demande d&#39;enregistrement annulé incorrecte renvoie `400` et un jeton d&#39;élève qui lit avec `voidedStatementId` renvoie toujours `400`. Suivez les [vérifications d&#39;identité/d&#39;annulation](#statement-ids-duplicates-and-voiding).
- L&#39;incompatibilité appelant/agent peut retourner `400`, même si le jeton lui-même est valide. Suivez les [vérifications d&#39;identité](#identity-course-and-activity-checks).
- Les erreurs de traitement peuvent renvoyer `500`. Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.
- N&#39;ajoutez pas les paramètres `include`, `ids`, `sort` ou v2 `page[...]`. Suivez `more` uniquement dans le contexte de demande de compte/LRS approuvé et ne le traitez pas comme un point de contrôle de synchronisation durable.

## Agents

### Point de terminaison 4 : GET/agents

**Objectif :** obtenir des informations personnelles combinées pour un agent de compte enregistré. Cela ne crée pas d’utilisateur ALM, n’émet pas d’UUID utilisateur ou n’énumère pas chaque élève.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; recherche d&#39;agent de compte enregistré. Informations personnelles Protect dans l’application environnante. |
| Administrateur | `admin:xapi` ; recherche d&#39;agent de compte enregistré. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucun ; les informations sur les personnes sont un objet contenant des tableaux d’identité. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `agent` | Oui | Agent stringifié JSON. Utilisez le `mbox` enregistré avec `mailto:` ; obtenez l&#39;e-mail via une lecture utilisateur autorisée. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |

**Valeur de requête logique :**

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

**Requête HTTP codée :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Réponse illustrative :** `200 OK` :

```json
{
  "objectType": "Person",
  "name": [
    "Jordan Learner"
  ],
  "mbox": [
    "mailto:xyzuser@example.com"
  ]
}
```

`objectType` est une **personne** et non un agent. `name` et `mbox` sont des tableaux de valeurs combinées. Le nom peut être tiré du profil du compte enregistré plutôt que du texte facultatif dans la requête. Un modèle de personne peut également représenter des tableaux d&#39;identité standard tels que `account`, `openid` ou `mbox_sha1sum`. Ne supposez pas que ces tableaux peuvent remplacer la boîte aux lettres ALM enregistrée dans une écriture d&#39;achèvement.

**Confirmer :** vérifiez la boîte aux lettres enregistrée et le nom retournés, à l&#39;aide de la gestion des données approuvée. Conserver la découverte d’ID utilisateur ALM dans le workflow utilisateur v2 distinct.

**Erreurs et avertissements :** les données de version/requête/agent non valides ou une boîte aux lettres d&#39;élève inscrit inconnue peuvent renvoyer `400` ; une réponse ayant échoué peut être `{}`. Il n&#39;y a pas de `404` supposé pour un agent non enregistré. Suivez [les vérifications de requête](#headers-query-values-and-json) et [les vérifications d&#39;utilisateur enregistré](#identity-course-and-activity-checks). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

## Activité

### Point de terminaison 5 : GET/activités

**Objectif :** lire la définition stockée d&#39;une activité de compte par son IRI. Utilisez-le pour inspecter une activité déjà représentée dans le LRS ; il ne s’agit pas de l’API de création de cours/module ALM.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; recherche Activité du compte. |
| Administrateur | `admin:xapi` ; recherche Activité du compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucune ; une activité. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité exact à partir de la configuration de module enregistrée ou d&#39;une instruction d&#39;activité récupérée précédemment. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |

**requête HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Réponse illustrative :** `200 OK` :

```json
{
  "objectType": "Activity",
  "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
  "definition": {
    "name": {
      "en-US": "Safe equipment operation"
    },
    "description": {
      "en-US": "External equipment safety module."
    },
    "type": "http://adlnet.gov/expapi/activities/lesson"
  }
}
```

`id` est l&#39;IRI d&#39;activité. `definition` contient des données descriptives stockées ; ses `name` et `description` sont des mappages de langue et `type` est un IRI de vocabulaire de type Activité. Toutes les activités ne disposent pas de chaque clé de définition facultative. Cette réponse ne renvoie pas l’inscription v2 ou les relations de module.

**Confirmer :** comparez l&#39;IRI renvoyé exact avec la configuration du module Auteur et l&#39;Activité dans l&#39;instruction stockée. Un module publié peut exister avant que sa définition d’activité ne soit disponible via la lecture des détails LRS.

**Erreurs et avertissements :** version/requête/IRI non valide peut renvoyer `400` ; une activité non stockée pour le compte renvoie `404`. Un ID de cours tel que `course:70001` ne remplace pas l&#39;IRI de module prévu. Suivez les [vérifications d&#39;identité d&#39;activité](#identity-course-and-activity-checks). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

## État

Les documents d&#39;état contiennent les données d&#39;application pour un **agent et une activité**, avec un UUID d&#39;enregistrement facultatif pour une expérience ou une tentative. Utilisez cet ensemble pour les signets, les réponses enregistrées, les pages visitées ou les informations dont votre application externe a besoin pour reprendre une expérience. Votre application choisit le schéma du document et lit les valeurs enregistrées lors de la reprise.

L&#39;état est distinct des résultats d&#39;instruction, des profils d&#39;agent et d&#39;activité. Le stockage de `resumePosition`, `answers` ou d’autres clés personnalisées ne marque pas un module ALM comme terminé, n’ajoute pas de temps d’apprentissage, ne modifie pas un profil d’élève ou ne crée pas de déclaration d’apprentissage. Utilisez les API de déclaration pour les résultats d’apprentissage et les événements de reporting.

### Préparation d’un workflow d’état

1. **Administrateur d&#39;intégration :** enregistrez/autorisez l&#39;application pour l&#39;octroi `learner:xapi` ou `admin:xapi` prévu dans la région du compte. Une autorisation v2 uniquement n’est pas suffisante.
2. **Administrateur :** vérifiez que la boîte aux lettres de l&#39;élève sélectionnée est enregistrée et éligible dans le compte. Pour un jeton d’élève, l’agent fourni doit correspondre à l’élève connecté.
3. **Fournisseur ou auteur de l&#39;activité :** fournissez l&#39;IRI d&#39;activité absolu exact utilisé par ce workflow d&#39;application. L&#39;état nécessite un schéma tel que `https:` ou `urn:`. Un identifiant de module sans schéma ne peut pas être utilisé directement. Ne préparez pas un schéma uniquement pour réussir la validation, car cela modifie l’identité de l’activité.
4. Décidez si le document appartient à une activité sur plusieurs tentatives ou à un enregistrement. Omettez `registration` pour le premier ; utilisez votre UUID d&#39;inscription attribué par le fournisseur pour le second. Un UUID d’inscription xAPI n’est pas un ID d’inscription composite ALM.
5. Générez un nouvel UUID d’état pour chaque document indépendant. Conservez le mappage entre le compte, l’agent, l’activité, l’inscription facultative, l’objectif du document logique et l’UUID dans votre application. ALM n&#39;émet pas l&#39;UUID d&#39;état ni n&#39;accepte un nom arbitraire tel que `bookmark` à sa place.
6. Créez avec PUT, vérifiez avec GET et utilisez POST pour les mises à jour. Traitez le fichier JSON ou le document brut renvoyé dans votre application pour restaurer la position ou les réponses enregistrées.

Aucun cours publié ni aucune inscription n&#39;est nécessaire uniquement pour stocker un document d&#39;État indépendant. Pour un état lié à un module ALM, alignez l’application externe sur l’IRI enregistré absolu de ce module. Un IRI valide distinct utilisé pour le test des documents n&#39;est pas automatiquement lié à un cours.

### Identifiants, schémas et limites d’identité

| Valeur | Où l’obtenir | Utilisation |
| --- | --- | --- |
| `activityId` | Configuration du fournisseur d’activité, IRI du module Auteur enregistré lorsqu’elle est absolue, ou enregistrement d’activité/de déclaration existant. | IRI d’activité absolu exact ; pas un ID de cours/ressource composite ni une URL de lancement automatiquement normalisée. |
| `agent` | Boîte aux lettres enregistrée d&#39;un utilisateur v2 autorisé en lecture ou du flux d&#39;identité de l&#39;application approuvée. | Agent stringifié JSON avec `mbox: mailto:...` ; codez-le une fois par URL. |
| `stateId` | Générez un nouvel UUID dans votre application lors de la création ; GET la liste d&#39;états contextuelle pour récupérer les UUID stockés. | Requis pour les lectures/suppressions de PUT/POST et de document individuel. Aucun point de terminaison d’émission d’ID d’état n’existe. |
| `registration` | L&#39;UUID attribué par le fournisseur d&#39;activité, ou un `context.registration` enregistré précédemment à partir d&#39;une instruction. | Étendue de corrélation facultative ; non émise par une écriture d’état et non interchangeable avec un ID d’inscription ALM. |
| ETag | En-tête de réponse d&#39;un GET d&#39;état rempli. | Balise de contenu opaque ; conservez-la telle qu’elle est renvoyée. Il ne fait pas de PUT d’état ou de POST une mise à jour protégée. |
| Dernière modification | En-tête de réponse d’un document ou d’une liste renseignée, le cas échéant. | Métadonnées de l’heure de mise à jour du document, et non heure stockée de l’instruction ou horodatage de votre session personnalisée. |

**Important :** les UUID des documents officiels doivent être distincts pour les documents indépendants, y compris entre les activités et les inscriptions. Une recherche d&#39;état individuel résout le compte et l&#39;UUID après avoir validé le contexte de demande et l&#39;agent fournis ; il ne s&#39;agit pas d&#39;une vérification d&#39;association pour les valeurs d&#39;activité/d&#39;enregistrement que vous avez fournies. Utilisez une liste filtrée par contexte et votre propre mappage pour sélectionner l&#39;UUID correct. Ne transférez pas d’UUID arbitraires sous un jeton d’administration ou ne réutilisez pas un UUID pour différents élèves ou tentatives.

Une liste sans `registration` peut contenir des documents correspondants dans tous les enregistrements, y compris des documents créés sans enregistrement. Lors de la sélection d&#39;une tentative, fournissez son UUID d&#39;enregistrement exact. `since` filtre les listes par heure de mise à jour du document ; il ne conditionne pas une lecture UUID d&#39;un seul document.

### Point de terminaison 6 : GET /activités/état

**Objectif :** lisez un document State ou découvrez ses UUID stockés pour l&#39;agent/l&#39;activité fournie et l&#39;enregistrement facultatif.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent inscrit fourni doit être l&#39;élève authentifié. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être un utilisateur inscrit éligible dans le compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination et tri | Aucun paramètre de page, de décalage, de curseur ou de tri ; ne dépend pas de l’ordre des listes. |
| Inclure | Aucune fonctionnalité d’inclusion de ressources associées pour les deux rôles. |
| Taux et taille de la charge utile | Aucun taux numérique universel ni aucune limite de taille de document d’État ne sont établis ici. Réduisez la taille des documents d’application et limitez les volumes de demandes. |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité absolue. |
| `agent` | Oui | Agent enregistré unique JSON. |
| `stateId` | Non | UUID. Présent : lire un document. Omis : listez les UUID d&#39;état. |
| `registration` | Non | Filtre UUID pour la liste ; utiliser le contexte du document réel lors de la lecture d&#39;un UUID. |
| `since` | Non | Filtre date-heure ISO pour les listes : document mis à jour strictement après cette heure. Utilisez une valeur UTC en millisecondes, par exemple `2026-01-15T00:00:00.000Z`. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI de l’élève/de l’administrateur correspondante. |
| `Accept` | Recommandé | Sélectionnez l’analyseur de document à l’aide du type de contenu renvoyé. |

**Demande de nettoyage de la liste contextuelle : aucun corps.** Remplacez l&#39;IRI d&#39;activité et la boîte aux lettres enregistrée. Conservez les en-têtes d’autorisation/de version standard sur tous les exemples abrégés.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

**Réponse de liste illustrative :** `200 OK`, avec des chaînes UUID :

```json
[
  "08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8",
  "34f0e26e-8398-4f15-a055-83ea4fcbdb2c"
]
```

Ces chaînes sont des identifiants d’état et non des identifiants d’agent ou d’inscription. La commande n&#39;est pas une garantie. Un contexte sans document peut renvoyer `[]`. N&#39;utilisez pas d&#39;analyseur v2 `data`, `relationships` ou `included`.

**Limitez la liste à un enregistrement et à une fenêtre temporelle : aucun corps.**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b&since=2026-01-15T00%3A00%3A00.000Z
```

**Lire l&#39;UUID sélectionné : aucun corps.** Utilisez un ID de la liste appropriée ou votre propre enregistrement de création.

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
```

**Réponse de document JSON renseignée à l’aide d’une illustration :**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

Une lecture remplie renvoie le corps du document, son type de contenu stocké et les métadonnées ETag/Last-Modified le cas échéant. Un UUID valide manquant peut retourner `200` avec un corps vide ; ne le traitez pas comme un fichier JSON peuplé ou ne nécessite pas un 404.

**Confirmer :** comparez les valeurs d&#39;application retournées avec le document prévu et le mappage d&#39;identité que vous avez enregistré. Pour un flux de reprise, votre application utilise ensuite ces valeurs pour restaurer sa propre page/position/réponses. La lecture d’un document d’état ne reprend pas automatiquement un lecteur ALM.

**Erreurs et avertissements :** activité ou agent non valide/manquant, UUID/enregistrement/date/version non valide ou paramètre de GET inconnu peut renvoyer `400`, souvent sans corps. N&#39;ajoutez pas le paramètre `page[...]`, `sort`, `include` ou une instruction `format`. Les erreurs de jeton/d’octroi sont distinctes. Suivez les [conseils de dépannage d&#39;état](#state-errors-and-troubleshooting) et d&#39;[authentification](#authentication-and-permissions).

### Point de terminaison 7 : PUT /activités/état

**Objectif :** créez un document d&#39;état avec un nouvel UUID attribué par l&#39;application. Il ne s’agit pas du modèle de mise à jour protégée du profil : le PUT rejette un UUID d’état existant même si un en-tête If-Match est fourni.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent inscrit fourni doit être l&#39;élève authentifié. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être un utilisateur inscrit éligible dans le compte. |
| Corps de la demande | Corps du document brut ; obligatoire. Utilisez un objet avec exactement `application/json` pour l’exemple JSON. |
| Pagination et tri | Aucun paramètre de page, de décalage, de curseur ou de tri ; ne dépend pas de l’ordre des listes. |
| Inclure | Aucune fonctionnalité d’inclusion de ressources associées pour les deux rôles. |
| Taux et taille de la charge utile | Aucun taux numérique universel ni aucune limite de taille de document d’État ne sont établis ici. Réduisez la taille des documents d’application et limitez les volumes de demandes. |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité absolue. |
| `agent` | Oui | Agent enregistré unique JSON. |
| `stateId` | Oui | Nouvel UUID pour ce document indépendant. |
| `registration` | Non | Expérience/tentative d’UUID facultative. Veillez à ce qu’il reste cohérent avec le mappage du document. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Content-Type` | Oui pour JSON | Objet JSON racine `application/json` exact, avec des objets/tableaux imbriqués selon les besoins. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| `If-Match` / `If-None-Match` | Pas une condition de création/mise à jour d’état | Ne copiez pas le workflow de balise de profil. Un nouvel UUID d&#39;état n&#39;a pas besoin de ces en-têtes ; un UUID existant est toujours en conflit. |
| Corps du document | Oui | Les données de l&#39;application elles-mêmes, et non un wrapper d&#39;instruction `content`, `data` obligatoire. |

**Conditions préalables et remplacements :** une autorisation xAPI approuvée, un agent enregistré, un IRI d&#39;activité absolu et un nouvel UUID d&#39;état. Remplacez l’exemple d’e-mail/IRI/UUID par les valeurs approuvées. L&#39;UUID d&#39;inscription facultatif appartient à la requête, pas seulement en tant que champ de corps personnalisé. L&#39;existence de ces valeurs fictives n&#39;est pas garantie.

**Méthode et chemin d&#39;accès :** `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` sur la base LRS du compte.

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**JSON prêt pour le collage :**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

**Réponse :** `204 No Content`. Conservez l’UUID que vous avez envoyé ; le serveur ne renvoie pas le nouvel ID alloué. GET du document et vérification de son contenu. Pour un document spécifique à l&#39;inscription, ajoutez l&#39;UUID réel `registration` à la requête et conservez un UUID d&#39;état distinct.

**Gestion des conflits :** un UUID existant peut renvoyer `409` avec du texte tel que `document with id: <state-uuid>, already exists`. Si l’opération prévue est une mise à jour de votre document connu, utilisez POST. S&#39;il s&#39;agit véritablement d&#39;un nouveau document indépendant, utilisez un nouvel UUID et un nouveau mappage. Après un délai d’expiration, GET l’UUID d’origine avant de créer un autre document.

**Erreurs :** UUID, IRI, Agent, enregistrement, version ou corps/type de contenu manquant/non valide peuvent renvoyer `400`. La validation de l’agent inconnu/inéligible et de l’identité incorrecte de l’élève échoue également. Voir [Dépannage de l&#39;état](#state-errors-and-troubleshooting).

### Point de terminaison 8 : POST /activités/état

**Objectif :** créez ou mettez à jour le document sous l&#39;UUID fourni par votre application. Les mises à jour MIME JSON exactes effectuent une fusion de niveau supérieur superficielle.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent inscrit fourni doit être l&#39;élève authentifié. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être un utilisateur inscrit éligible dans le compte. |
| Corps de la demande | Corps du document brut ; obligatoire. Le format MIME JSON exact fusionne les clés d’objet ; les documents au format texte brut sont remplacés. |
| Pagination et tri | Aucun paramètre de page, de décalage, de curseur ou de tri ; ne dépend pas de l’ordre des listes. |
| Inclure | Aucune fonctionnalité d’inclusion de ressources associées pour les deux rôles. |
| Taux et taille de la charge utile | Aucun taux numérique universel ni aucune limite de taille de document d’État ne sont établis ici. Réduisez la taille des documents d’application et limitez les volumes de demandes. |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité absolue. |
| `agent` | Oui | Agent enregistré unique JSON. |
| `stateId` | Oui | UUID du document à créer/mettre à jour. |
| `registration` | Non | Utilisez la portée réelle de ce document indépendant. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Content-Type` | Oui pour la fusion JSON | Exact `application/json`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| En-têtes conditionnels | Non appliqué pour le POST d’état | Ne supposez pas que If-Match obsolète empêche la mise à jour. |
| Corps du fichier JSON | Oui | Clés d’application à écrire ; pas de baie de correctifs JSON ni d’enveloppe requise. |

**Conditions préalables et remplacements :** pour cet exemple de mise à jour, commencez par créer/lire votre document d’état comme décrit ci-dessus et vérifiez son mappage d’identité. Remplacez l&#39;UUID de requête, la boîte aux lettres et l&#39;IRI d&#39;activité. Le POST de nouveau document a toujours besoin d’un nouvel UUID attribué par le client ; aucun ID n’est émis dans la réponse.

**Méthode et chemin :** `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state`.

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
```

**JSON prêt pour le collage :**

```json
{
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "sessionNotes": "Updated resume position."
}
```

**Réponse :** `204 No Content`. Avec le MIME JSON exact, les touches de niveau supérieur omises sont conservées, tandis qu’un objet imbriqué ou un tableau fourni remplace toute cette valeur de niveau supérieur. Dans cet exemple, l&#39;ancien `resumePosition.offsetSeconds` est supprimé car `resumePosition` a été remplacé par un objet de page uniquement. Fournissez la valeur imbriquée complète lorsque vous devez conserver les deux champs.

**Document fusionné attendu sur le GET :**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Updated resume position."
}
```

**Confirmer :** le même document et vérifiez les clés prévues, les valeurs de niveau supérieur conservées et le GET des valeurs imbriquées. ETag peut changer après l&#39;écriture, mais le POST d&#39;état n&#39;applique pas de condition préalable ETag. Coordonnez les mises à jour multi-scripteurs dans votre application plutôt que de vous fier à un champ de version JSON personnalisé ou à un en-tête conditionnel ignoré comme verrou atomique.

**Alternative de texte brut :** utilisez un UUID distinct et `Content-Type: text/plain` pour un document brut. Un POST utilisant le même type de support stocké remplace l’ancien texte. Il ne l’ajoute pas et ne le fusionne pas au format JSON. Garantir la cohérence du type de contenu. Ne changez pas un document existant entre JSON et non JSON et n’ajoutez pas de suffixe de jeu de caractères en supposant qu’il s’agit du MIME de fusion JSON exact.

**Erreurs :** identité/UUID/enregistrement/version non valide, JSON incorrect, tableau JSON racine avec MIME JSON exact ou types de contenu incompatibles peuvent renvoyer `400`. Suivez le [dépannage d&#39;état](#state-errors-and-troubleshooting).

### Point de terminaison 9 : DELETE /activités/état

**Objectif :** supprimez un document d&#39;état sélectionné ou une collection de documents explicitement approuvée pour l&#39;agent/l&#39;activité fournie et l&#39;inscription facultative. La suppression affecte les données d’application enregistrées, et non la progression du cours ALM ou les instructions d’apprentissage.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent inscrit fourni doit être l&#39;élève authentifié. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être un utilisateur inscrit éligible dans le compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination et tri | Aucun paramètre de page, de décalage, de curseur ou de tri ; ne dépend pas de l’ordre des listes. |
| Inclure | Aucune fonctionnalité d’inclusion de ressources associées pour les deux rôles. |
| Taux et taille de la charge utile | Aucun taux numérique universel ni aucune limite de taille de document d’État ne sont établis ici. Réduisez la taille des documents d’application et limitez les volumes de demandes. |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité absolue. |
| `agent` | Oui | Agent enregistré JSON. |
| `stateId` | Facultatif, mais requis pour une suppression d’un seul document | Présent : supprimez l’UUID sélectionné. Omis ou vides : utilisez la portée de collection-suppression. |
| `registration` | Non | Filtre la suppression de la collection vers cet enregistrement lorsqu&#39;il est fourni. Sans cela, les documents d&#39;État correspondants entre les enregistrements peuvent être supprimés. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| En-têtes conditionnels | Pas un mécanisme de sécurité de suppression | Utilisez l&#39;approbation explicite de l&#39;application et l&#39;UUID/contexte correct ; ne supposez pas que les conditions ETag sont appliquées. |

**Supprimer un document : aucun corps.** Lisez-le/listez-le d’abord, confirmez le mappage et obtenez une approbation explicite avant de supprimer les réponses enregistrées ou les données de CV.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
```

**Réponse :** `204 No Content`. Un UUID valide manquant peut produire la même réponse de type no-op. Confirmez la suppression en listant le contexte correct et en traitant un GET individuel vide, qui peut toujours renvoyer 200.

**Suppression de la collection : aucun corps.** À utiliser uniquement après approbation explicite de l’ensemble de la collection sélectionnée. Répertoriez d&#39;abord la portée identique Agent/Activité/Inscription.

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b
```

**Sécurité de la suppression :** la suppression ou la vidange de `stateId` transforme une demande de document unique en une demande de collection. La suppression de `registration` élargit cette collection entre les inscriptions pour l&#39;agent/l&#39;activité. Ne supprimez aucune de ces valeurs pour contourner une erreur de saisie. Conservez le contenu de récupération et appliquez votre stratégie de rétention des données avant la suppression approuvée. Cette API ne fournit pas d’opération d’annulation de suppression.

**Erreurs :** identité/IRI/version requise manquante ou non valide, UUID/enregistrement incorrect ou contexte d&#39;agent non autorisé peuvent renvoyer `400` ou un échec d&#39;autorisation. Voir [Dépannage de l&#39;état](#state-errors-and-troubleshooting).

### Erreurs d’état et dépannage

| Condition | Réponse au handle | Chèques de propriétaire et chèques commandés |
| --- | --- | --- |
| Jeton manquant/expiré ou attribution xAPI manquante | Échec de l’autorisation, généralement 401. | Le développeur d’intégration vérifie l’hôte/le jeton/le rôle ; l’administrateur d’intégration vérifie l’autorisation xAPI des applications et l’autorisation approuvée ; réessayez un petit GET avant les écritures. |
| Agent manquant/non valide ou boîte aux lettres non éligible | 400, peut-être vide. | L’administrateur vérifie l’éligibilité des utilisateurs > Interne/Externe ; le développeur vérifie l’identité mailto exacte et la règle automatique de l’élève. |
| ActivityId non valide ou sans schéma | 400. | Le fournisseur/auteur de l’activité fournit l’IRI absolu exact ; le développeur vérifie le schéma et le codage. Ne fabriquez pas une identité différente en préparant un schéma. |
| ID d’état manquant/non valide dans le PUT/POST ; enregistrement non valide | 400. | Le développeur utilise le mappage UUID de l&#39;application et l&#39;enregistrement facultatif réel. Aucun paramètre d&#39;interface utilisateur d&#39;administrateur/auteur ne corrige la syntaxe UUID. |
| UUID d’état existant utilisé avec le PUT | 409 ; le texte d’un document existant peut être renvoyé. | Le développeur vérifie d&#39;abord le document connu ; utilisez le POST pour sa mise à jour, ou un nouvel UUID uniquement pour un document véritablement nouveau. If-Match ne transforme pas PUT en mise à jour. |
| Mauvais format du fichier JSON, tableau JSON racine ou MIME incompatible | 400, souvent vides. | Le développeur valide un objet JSON et un type de média JSON exact ou conserve un document brut distinct et son type de média. Aucun paramètre d’interface utilisateur ne corrige le formatage de la demande. |
| Paramètre de GET inconnu ou non valide depuis | 400. | Le développeur supprime les paramètres include/page/sort/Statement-format et vérifie la validité du filtre document-update-time. |
| UUID d’état valide manquant | Il peut s&#39;agir d&#39;une valeur vide de 200 ; la liste peut être []. | Le développeur gère le contenu absent, vérifie le mappage spécifique au contexte et évite d’analyser un corps vide au format JSON. |
| Délai d&#39;attente ou échec du service | Aucun état HTTP capturé par le client ou un état de service renvoyé. | Le développeur vérifie l’UUID d’origine et l’état du document avant de retenter une écriture ; coordonne les problèmes de service persistants avec l’administrateur d’intégration et la prise en charge ALM. |

Appliquez cette procédure ordonnée :
1. **Développeur d&#39;intégration :** identifiez la méthode exacte, l&#39;hôte, l&#39;en-tête de version, les valeurs de requête, le type de contenu, l&#39;état de réponse et tout message sécurisé. Ne supposez pas qu&#39;un corps vide possède un tableau d&#39;erreurs v2.
2. **Administrateur de l&#39;intégration :** pour les échecs d&#39;autorisation uniquement, confirmez l&#39;attribution de l&#39;application et le rôle effectif. Un auteur ne peut pas réparer l’autorisation OAuth via un paramètre de module.
3. **Administrateur :** pour les échecs de l&#39;agent, confirmez que l&#39;élève inscrit sélectionné est éligible. Un appel d&#39;élève doit utiliser sa propre identité d&#39;agent.
4. **Fournisseur/auteur de l&#39;activité :** pour les échecs d&#39;IRI, fournissez l&#39;identifiant absolu prévu. Pour le stockage indépendant par l’État, il n’est pas nécessaire de créer ou d’inscrire un cours uniquement pour corriger une demande de document.
5. **Développeur d&#39;intégration :** validez les UUID d&#39;état/d&#39;inscription, l&#39;objet JSON brut, les règles de fusion/MIME et les sélecteurs de liste par rapport à un sélecteur unique. Utiliser le POST pour un document d’état existant. Le formatage, les hypothèses périmées ou un UUID réutilisé n’ont pas de correctif d’autorisation d’interface utilisateur.
6. Lisez la liste/le document d’état approprié pour confirmer le résultat. N’utilisez pas un UUID différent ou n’élargissez pas la portée d’un DELETE simplement parce qu’une réponse était inattendue.

### Chaque clé de l’exemple d’état

Le document JSON est votre schéma d’application, et non un modèle d’état ALM fixe. Ces exemples de touches illustrent des données utiles de CV ; votre application doit les interpréter.

| Clé/chemin JSON | Type | Objectif |
| --- | --- | --- |
| `schemaVersion` | Nombre | Version de votre schéma de document d’application ; pas la version de l’API ALM ou xAPI. |
| `resumePosition` | objet | Position de l&#39;application enregistrée. Un POST doté de cette incrustation de niveau supérieur remplace l’objet entier. |
| `resumePosition.page` | Nombre | Valeur de page/index définie par l’application. Acceptez la convention d’indexation dans votre propre lecteur. |
| `resumePosition.offsetSeconds` | Nombre | Position facultative dans le support ou une page, en secondes ; temps d&#39;apprentissage cumulé non ALM. |
| `visitedPages` | tableau de nombres | Pages de l’application déjà visitées. Le mot de POST remplace la baie lorsqu&#39;il est fourni. |
| `answers` | tableau d&#39;objets | Réponses enregistrées définies par l’application ; pas une payload de création de quiz ou d’étalonnage ALM. |
| `answers[].questionId` | chaîne | L’identifiant de votre question d’application n’est pas un UUID de ressource de déclaration ou ALM. |
| `answers[].response` | chaîne | Réponse de l’application enregistrée. |
| `preferences` | objet | Préférences de l’application externe, et non paramètres du compte/utilisateur ALM. |
| `preferences.captions` | booléen | Préférence de légende de l’application. |
| `preferences.textSize` | chaîne | Préférence de taille de texte de l’application ; l’exemple utilise grand. |
| `sessionNotes` | chaîne | Note d’application associée à ce document d’état. |

Conservez les valeurs de requête d&#39;identité et d&#39;enregistrement dans votre mappage d&#39;application ; le fait de placer des champs personnalisés avec des noms similaires dans le corps ne fournit pas les paramètres de requête requis. Évitez de stocker des jetons, des secrets, des détails personnels inutiles ou des réponses de texte libre sensibles sans objectif approuvé.

### Reprendre, mettre à jour et conserver le document

1. Résolvez l’agent connecté, l’IRI d’activité exact, l’enregistrement facultatif et l’UUID d’état stocké via votre flux d’identité/de mappage approuvé.
2. GET du document ou liste le contexte correct pour récupérer son UUID. Gérer un résultat vide comme aucun état enregistré, et non comme un échec de cours.
3. Restaurez la position/les réponses via votre logique d&#39;application. Ne supposez pas que le GET d’état modifie l’interface utilisateur de l’élève ALM.
4. Dans le cas d’un document, effectuez un POST sur toutes les valeurs de niveau supérieur que vous avez l’intention de modifier ; incluez les objets/tableaux imbriqués complets si nécessaire.
5. GET à nouveau pour vérifier les valeurs d’application enregistrées. Conserver l&#39;UUID et le mappage de la portée pour la prochaine session.
6. Conservez le document conformément à la stratégie de l’application. Utilisez DELETE uniquement après approbation explicite de ce document ou de cette collection. Ne traitez pas la suppression d’un état comme un moyen de réinitialiser un module ALM.

Pour connaître les concepts généraux de xAPI, consultez [API d&#39;état et de profil d&#39;activité](https://xapi.com/blog/deep-dive-state-activity/). Utilisez les règles d’UUID ALM, d’identité, de mise à jour et de réponse ci-dessus pour les demandes réelles.

## Profil de l&#39;agent

Un profil d&#39;agent est un document d&#39;application tel que les préférences d&#39;affichage d&#39;une application d&#39;apprentissage externe. Son fichier JSON personnalisé ne modifie pas un profil d’utilisateur ALM, les rôles, l’adresse e-mail ou les paramètres du compte. Utilisez de nouveaux UUID distincts et maintenez le mappage agent-document dans votre application.

### Point de terminaison 10 : GET /agents/profil

**Objectif :** récupérer un document de profil ou répertorier les UUID de profil pour l&#39;agent fourni.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent fourni doit correspondre à l&#39;appelant. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être éligible dans le compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucun paramètre de page/décalage/curseur. Omettre `profileId` pour la liste des UUID. |
| Tri | Aucun paramètre de tri ; ne dépend pas de l’ordre des listes. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `agent` | Oui | Agent enregistré unique JSON. |
| `profileId` | Non | UUID. Présent : un document. Absent : répertorie les UUID de profil stockés. |
| `since` | Non | Filtre date-heure ISO pour les listes de documents : mis à jour strictement après cette heure. Il ne s&#39;agit pas d&#39;un filtre d&#39;instruction à temps stocké. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |

**Demande de nettoyage de liste :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
```

**Réponse de liste illustrative :**

```json
[
  "77153109-e065-48ab-aafb-98a88eecdc51"
]
```

Les valeurs du tableau sont des UUID de profil stockés, pas des ID d&#39;agent ou d&#39;utilisateur. Une liste sans enregistrement peut renvoyer `[]`.

**Récupérer l&#39;UUID retourné :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
```

**Réponse du document illustratif :** `200 OK`, avec le corps du document stocké :

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

Un document rempli peut renvoyer `ETag`, `Last-Modified` et son `Content-Type` stocké. Conservez la balise ETag exacte pour un PUT surveillé ultérieurement. Ne calculez pas une balise à partir d’une copie imprimée au format JSON. Les clés de document sont définies par l&#39;application : `schemaVersion` identifie votre schéma ; `preferredLanguage` est une préférence d&#39;application ; `preferences.textSize` et `preferences.captions` configurent l&#39;application externe, et non ALM.

**Erreurs et avertissements :** les paramètres de requête incorrects (identité, UUID, date, version ou inconnu) peuvent renvoyer `400`. Un UUID de document valide mais manquant peut produire `200` sans corps ou en-têtes de document utiles ; ne tentez pas l&#39;analyse JSON d&#39;un corps vide. Suivez les [vérifications d&#39;identité](#identity-course-and-activity-checks) et les [vérifications du contenu du profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 11 : PUT /agents/profil

**Objectif :** créez ou mettez à jour un document de profil avec une condition qui permet d&#39;éviter les remplacements accidentels. Les mises à jour `application/json` exactes utilisent une fusion de niveau supérieur superficielle.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être éligible dans le compte. |
| Corps de la demande | Document brut JSON ; obligatoire. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `agent` | Oui | Agent enregistré unique JSON. |
| `profileId` | Oui | UUID du nouveau document pour la création ; UUID du document existant pour une mise à jour. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Content-Type` | Oui pour ce corps | Exact `application/json`. |
| `If-None-Match` | Utiliser pour la création | `*` demande un traitement en création seule. |
| `If-Match` | Utiliser pour la mise à jour | Exact ETag entre guillemets du GET du document. Utilisez la condition appropriée et non des valeurs approximatives. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| Document JSON | Oui | Le document lui-même ; aucune enveloppe `content` n&#39;est requise. |

**Conditions préalables et remplacements :** validez l&#39;agent et le rôle enregistrés. Remplacez l&#39;UUID du profil par un nouvel UUID unique pour un nouveau document ; ne réutilisez pas un UUID associé à un agent ou un profil d&#39;activité différent. Ces paramètres affectent uniquement le document d’application externe.

**Requête HTTP en création seule :**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON prêt pour le collage :**

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

**Réponse :** `204 No Content`.

**Mise à jour protégée :** lisez le document, conservez exactement l&#39;ETag actuel et envoyez le document prévu avec `If-Match: <quoted-etag-from-get>` au lieu de la condition de création uniquement. Les objets imbriqués de même clé sont remplacés, alors incluez toutes les préférences imbriquées que vous avez l&#39;intention de conserver si vous mettez à jour `preferences`.

**Confirmer :** le même UUID de profil d&#39;agent, vérifiez les clés souhaitées et toutes les clés de niveau supérieur conservées, et conservez le nouvel ETag.

**Erreurs et mises en garde :** le PUT de nouveau document sans condition peut renvoyer `400` avec `expected etag not found` ; un PUT de document existant inconditionnel peut renvoyer `409` avec `document conflict` ; une balise obsolète/non concordante ou une cible de création uniquement existante peut renvoyer `412` avec `precondition match failed`. Les autres erreurs d&#39;identité/UUID/en-tête/contenu peuvent renvoyer `400`. Suivez les [conditions préalables et le contenu du profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 12 : POST /agents/profil

**Objectif :** créer/mettre à jour le document de profil d&#39;application sans condition de PUT protégé. À utiliser uniquement lorsque votre application a délibérément choisi ce comportement de simultanéité.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être éligible dans le compte. |
| Corps de la demande | Document brut JSON ; obligatoire. Exact JSON MIME shallow-merges top-level keys. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `agent` | Oui | Agent enregistré unique JSON. |
| `profileId` | Oui | UUID de ce document. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Content-Type` | Oui pour la fusion JSON | Exact `application/json`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| Corps du fichier JSON | Oui | Clés de document à écrire. |
| En-têtes conditionnels | Pas de mécanisme de sécurité ici | Le POST n&#39;applique pas les `If-Match` ou `If-None-Match` fournis. Utilisez PUT pour une mise à jour protégée. |

**Conditions préalables et remplacements :** choisissez l&#39;UUID de l&#39;agent et du document enregistrés prévu. Pour l’exemple de mise à jour, commencez par créer/lire le document de la section 11.2. Remplacez la valeur de préférence personnalisée par une valeur prise en charge par votre propre application.

**requête HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON prêt pour le collage :**

```json
{
  "preferredLanguage": "fr-FR"
}
```

**Réponse :** `204 No Content`. `preferredLanguage` est une préférence d&#39;application externe personnalisée, et non le paramètre régional de l&#39;élève ALM. Avec ce MIME JSON exact, les éléments `schemaVersion` et `preferences` de niveau supérieur existants sont conservés lorsque seul `preferredLanguage` est fourni.

**Confirmer :** vérifiez le document et la nouvelle préférence, ainsi que les GET que vous aviez l&#39;intention de conserver. S’il n’existe aucun document, le corps soumis peut correspondre au nouveau document. Ne supposez pas un schéma de préférences par défaut créé par le serveur.

**Erreurs et avertissements :** un agent, un UUID, une version, un fichier JSON ou un contenu JSON/non-JSON incompatible non valides peuvent renvoyer `400`. Ne vous attendez pas à ce que le POST vous protège contre les ETag obsolètes. Suivez les [vérifications de contenu/simultanéité de profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 13 : DELETE /agents/profil

**Objectif :** supprimez le document de profil d&#39;application sélectionné. Cela ne supprime pas un utilisateur ALM ni ne supprime la progression de l’apprentissage.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi`; l&#39;agent fourni doit être l&#39;appelant. |
| Administrateur | `admin:xapi` ; l&#39;agent fourni doit être éligible dans le compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `agent` | Oui | Agent enregistré unique JSON. |
| `profileId` | Oui | UUID du document à supprimer ; obtenez-le à partir de la liste/lecture du profil ou de votre mappage d’application. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| En-têtes conditionnels | Non appliqué | Confirmez l&#39;UUID prévu avant la suppression. |

**requête HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Réponse :** `204 No Content`. Un UUID valide qui est déjà manquant peut produire le même succès de no-op.

**Confirmez :** listez les profils d&#39;agent et vérifiez que l&#39;UUID prévu n&#39;est plus présent. Un autre GET de document unique peut être un `200` vide. Vous n’avez donc pas besoin d’un `404` pour confirmer la suppression.

**Erreurs et avertissements :** a omis `profileId`, l&#39;UUID/Agent/version est mal formé ou l&#39;identité de l&#39;agent non autorisée peut renvoyer `400`. N&#39;omettez pas l&#39;UUID pour tenter de tout supprimer et ne vous fiez pas aux en-têtes ETag du DELETE pour la protection de la simultanéité. Suivez les [vérifications de profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

## Profil d’activité

Les profils d’activité stockent les métadonnées d’application partagées pour une activité, telles que vos objectifs d’application externe et la durée estimée. Ils ne modifient pas le module Auteur, les exigences d’achèvement de cours ALM ou les notes de l’élève. L’accès aux documents dont la portée est limitée au compte est différent d’un profil d’agent spécifique à l’élève.

Les demandes de profil d&#39;activité nécessitent un IRI d&#39;activité absolu avec un schéma, tel que `https:` ou `urn:`. Un identifiant de module enregistré sans schéma peut être accepté dans une instruction d&#39;achèvement de module mais n&#39;est pas valide pour une demande de profil d&#39;activité. Ne préparez pas un schéma juste pour réussir la validation : cela crée une identité d’activité différente. Utilisez un IRI d&#39;activité absolu conçu de manière appropriée pour le flux de travail du document et maintenez-le distinct de l&#39;identifiant du module d&#39;origine.

### Point de terminaison 14 : GET /activités/profil

**Objectif :** récupérer un document de profil d&#39;activité ou répertorier ses UUID de document stockés.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; demande de document d&#39;activité de portée compte. |
| Administrateur | `admin:xapi` ; demande de document d&#39;activité de portée compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucun paramètre de page, de décalage ou de curseur. Omettre `profileId` pour la liste des UUID. |
| Tri | Aucun paramètre de tri ; l&#39;ordre des listes n&#39;est pas une garantie. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité exact à partir de la configuration du module/de l&#39;application ou de l&#39;enregistrement d&#39;activité existant. |
| `profileId` | Non | UUID pour un seul document ; omettre pour une liste. |
| `since` | Non | Heure de mise à jour du document strictement après l’horodatage ISO, pour la récupération de la liste. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |

**Demande de nettoyage de liste :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
```

**Réponse de liste illustrative :**

```json
[
  "314accc8-88d6-4f7b-8985-819170fc0a5b"
]
```

**Récupérer un document répertorié :**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
```

**Réponse du document illustratif :**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

`schemaVersion`, `estimatedMinutes`, `difficulty` et `objectives` sont votre schéma d’application. `objectives` est un tableau de valeurs de texte. Il ne s’agit pas d’identifiants de compétence ALM ou d’un moyen d’écraser la durée du cours d’auteur. Une réponse renseignée peut inclure le type MIME stocké, ETag et Last-Modified ; conservez les guillemets ETag exacts dans PUT.

**Erreurs et avertissements :** les clés de requête IRI/UUID/date/version non valides ou inconnues peuvent retourner `400` ; un UUID de document valide manquant peut retourner un `200` vide et une liste vide peut retourner `[]`. Conservez des UUID indépendants pour les documents indépendants de l’agent/de l’activité et appliquez l’accès aux documents dans l’application environnante. Suivez les [vérifications du contenu du profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 15 : PUT /activités/profil

**Objectif :** créer ou mettre à jour un document d&#39;activité partagé avec une demande protégée. Exact JSON MIME shallow-merges top-level keys.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; demande de document d&#39;activité de portée compte. |
| Administrateur | `admin:xapi` ; demande de document d&#39;activité de portée compte. |
| Corps de la demande | Document brut JSON ; obligatoire. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité exact. |
| `profileId` | Oui | Nouvel UUID pour la création ; UUID de ce document pour la mise à jour. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Content-Type` | Oui pour la fusion JSON | Exact `application/json`. |
| `If-None-Match` | Utiliser pour la création | `*` pour le traitement de création uniquement. |
| `If-Match` | Utiliser pour la mise à jour | Exact ETag entre guillemets du GET. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| Corps du fichier JSON | Oui | Le document d&#39;application lui-même. |

**Conditions préalables et remplacements :** identifiez l&#39;activité, utilisez un nouvel UUID de profil indépendant pour un nouveau document et approuvez le schéma de métadonnées personnalisé dans votre application externe. Ces écritures ne sont pas un processus de configuration de l’auteur.

**Requête HTTP en création seule :**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**JSON prêt pour le collage :**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

**Réponse :** `204 No Content`. Pour une mise à jour, GET le document actif et remplacez la condition de création uniquement par son ETag `If-Match` entre guillemets exacts.

**Confirmer :** effectuez le GET du document, vérifiez les métadonnées et conservez les clés de niveau supérieur, et conservez la balise ETag mise à jour.

**Erreurs et mises en garde :** un nouveau PUT sans condition peut renvoyer `400` avec `expected etag not found` ; un PUT inconditionnel existant peut renvoyer `409` avec `document conflict` ; une balise obsolète ou une cible de création uniquement existante peut renvoyer `412` avec `precondition match failed`. Un document Activité surdimensionné peut renvoyer `403`. La taille applicable dépend du compte et ne doit pas être déduite d&#39;un autre point de terminaison. Les autres erreurs IRI/UUID/header/JSON peuvent renvoyer `400`. Suivez [les conditions de profil et les vérifications de taille](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 16 : POST /activités/profil

**Objectif :** écrire les métadonnées de l&#39;application sans la condition protégée fournie par le PUT.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; demande de document d&#39;activité de portée compte. |
| Administrateur | `admin:xapi` ; demande de document d&#39;activité de portée compte. |
| Corps de la demande | Document JSON brut ; obligatoire. Exact JSON MIME shallow-merges top-level keys. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité exact. |
| `profileId` | Oui | UUID de ce document d&#39;application. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Content-Type` | Oui pour la fusion JSON | Exact `application/json`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| Corps du fichier JSON | Oui | Valeurs de document personnalisées. |
| En-têtes conditionnels | Non appliqué | Utilisez PUT si la mise à jour nécessite la protection par ETag. |

**Conditions préalables et remplacements :** identifiez d&#39;abord l&#39;activité et l&#39;UUID du document. Pour cet exemple, créez/lisez le document de la section 12.2 ; remplacez la valeur personnalisée estimée en minutes par la valeur que votre application a l’intention d’afficher.

**requête HTTP:**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**JSON prêt pour le collage :**

```json
{
  "estimatedMinutes": 25
}
```

**Réponse :** `204 No Content`. Avec le MIME JSON exact, d’autres clés de métadonnées de niveau supérieur restent. Cette estimation personnalisée ne met pas à jour le temps de transcription ALM ni la durée du cours d’auteur.

**Confirmer :** le même document et vérifiez l&#39;estimation et les clés conservées.

**Erreurs et avertissements :** les types de contenu IRI/UUID/version/JSON non valides ou incompatibles peuvent renvoyer `400` ; les données de profil d&#39;activité surdimensionnées peuvent renvoyer `403`. Le POST n&#39;applique pas une condition ETag fournie. Suivez les [vérifications de contenu/simultanéité/taille de profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

### Point de terminaison 17 : DELETE /activités/profil

**Objectif :** supprimez le document de métadonnées d&#39;application sélectionné sans supprimer une activité, un module, un cours ou une instruction d&#39;apprentissage.

| Élément | Règle |
| --- | --- |
| Gestion | `learner:xapi` ; demande de document d&#39;activité de portée compte. |
| Administrateur | `admin:xapi` ; demande de document d&#39;activité de portée compte. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| `activityId` | Oui | IRI d&#39;activité exact. |
| `profileId` | Oui | UUID de la liste/lecture du document ou de votre mappage d’application. |
| `X-Experience-API-Version` | Oui | `1.0.3`. |
| `Authorization` | Oui | Attribution xAPI correspondante. |
| En-têtes conditionnels | Non appliqué | Vérifiez le document souhaité avant de le supprimer. |

**requête HTTP:**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**Réponse :** `204 No Content`, y compris une exclusion pour un UUID valide manquant déjà.

**Confirmer :** listez les profils d&#39;activité et confirmez que l&#39;UUID sélectionné est absent. Une lecture individuelle peut renvoyer un `200` vide après la suppression.

**Erreurs et avertissements :** UUID manquant/mal formé, IRI/version non valide ou le traitement de la demande peut renvoyer `400`. N&#39;omettez pas `profileId` pour tenter une action de suppression globale. Un en-tête conditionnel n’est pas appliqué. Suivez les [vérifications de profil](#profile-preconditions-content-and-size). Échecs d&#39;authentification et d&#39;octroi : voir [autorisations](#authentication-and-permissions). Un jeton v2 valide seul n’établit pas l’accès xAPI.

## A propos de

### Point de terminaison 18 : GET /about

**Objectif :** découvrez la version xAPI prise en charge par le LRS. Il ne s’agit pas d’un test de lecture des détails d’activité ou d’autorisation de jeton.

| Élément | Règle |
| --- | --- |
| Gestion | Aucune donnée spécifique à l’élève ou allocation d’élève requise pour cette réponse de version publique. |
| Administrateur | Aucune donnée spécifique à l’administrateur ou octroi d’administration requis pour cette réponse de version publique. |
| Corps de la demande | Requête seule : aucun corps. |
| Pagination | Aucune. |
| Tri | Aucune. |
| Inclure | Non pris en charge pour les deux rôles ; réponse xAPI/document brute uniquement. |
| Gestion des taux | Aucun taux numérique fixe établi ici ; utilisez des volumes limités et suivez les [conseils de limitation](#server-errors-and-throttling). |

| Paramètre/en-tête | Obligatoire | Objectif |
| --- | --- | --- |
| Paramètres de requête | Aucune | Aucun identifiant ni filtre n’est nécessaire. |
| `X-Experience-API-Version` | Non pour À propos de | La découverte de version ne nécessite pas de deviner d’abord la version. |
| `Authorization` | Non pour cette réponse de version | Une réponse À propos réussie n’autorise pas les demandes xAPI protégées. |
| `Accept` | Recommandé | `application/json`. |

**requête HTTP:**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/about
Accept: application/json
```

**Réponse :** `200 OK` :

```json
{
  "version": [
    "1.0.3"
  ]
}
```

`version` est un tableau de chaînes de version xAPI prises en charge, et non une seule chaîne, un UUID d&#39;instruction ou une version majeure de l&#39;API ALM. Vous n&#39;avez pas besoin d&#39;une réponse en forme d&#39;instruction, d&#39;un graphe `included` ou d&#39;un en-tête de version renvoyé pour analyser cette réponse.

**Confirmer :** utilisez la version prise en charge signalée pour l&#39;en-tête de version de la demande protégée, puis vérifiez l&#39;octroi xAPI réel via une lecture protégée.

**Erreurs et avertissements :** les erreurs de point de terminaison/réseau/serveur sont distinctes de l&#39;autorisation de l&#39;élève. Vérifiez l&#39;URL LRS du compte et la disponibilité du service à l&#39;aide des [conseils sur les erreurs de serveur](#server-errors-and-throttling). Les filtres supplémentaires n’ajoutent pas de ressources associées et ne développent pas les informations À propos du compte/de l’activité.

## Navigation dans les réponses et prise en charge de l’inclusion

### Incluez la prise en charge pour chaque opération et rôle

Les instructions xAPI contiennent leurs propres structures actor, verb, object, result et context. Les profils renvoient un document ou une liste d’UUID. Il ne s&#39;agit pas de graphes de relation v2 et l&#39;ajout de `include` ne récupère pas un cours, un utilisateur ou une inscription ALM avec la réponse xAPI.

| Opération | Les élèves comprennent | Les administrateurs comprennent | Famille de réponses correcte |
| --- | --- | --- | --- |
| POST /instructions | Non prise en charge | Non prise en charge | Normalement, tableau UUID ; la gestion des enregistrements existants ne peut retourner aucun corps. |
| PUT /instructions | Non prise en charge | Non prise en charge | 204 sans corps. |
| GET /instructions | Non prise en charge | Non prise en charge | Une instruction ou une collection `statements` avec `more` facultatif. |
| GET /agents | Non prise en charge | Non prise en charge | Objet de personne ; tableaux de noms et d’identité. |
| GET/activités | Non prise en charge | Non prise en charge | Objet Activité. |
| GET /agents/profile | Non prise en charge | Non prise en charge | Document brut ou liste UUID. |
| PUT /agents/profile | Non prise en charge | Non prise en charge | 204 sans corps ou erreur. |
| POST /agents/profile | Non prise en charge | Non prise en charge | 204 sans corps ou erreur. |
| DELETE /agents/profile | Non prise en charge | Non prise en charge | 204 sans corps ou erreur. |
| GET /activités/profil | Non prise en charge | Non prise en charge | Document brut ou liste UUID. |
| PUT /activités/profil | Non prise en charge | Non prise en charge | 204 sans corps ou erreur. |
| POST /activités/profil | Non prise en charge | Non prise en charge | 204 sans corps ou erreur. |
| DELETE /activités/profil | Non prise en charge | Non prise en charge | 204 sans corps ou erreur. |
| GET /activités/état | Non prise en charge | Non prise en charge | Document d&#39;état brut ou liste d&#39;UUID correspondante. |
| PUT /activités/state | Non prise en charge | Non prise en charge | 204 sans corps ; un UUID d&#39;état existant peut entrer en conflit. |
| POST /activités/state | Non prise en charge | Non prise en charge | 204 sans corps après l’écriture d’un document. |
| DELETE /activités/state | Non prise en charge | Non prise en charge | 204 sans body ; la portée diffère lorsque stateId est omis. |
| GET /à propos | Non prise en charge | Non prise en charge | Tableau `version`. |

Pour les points d&#39;entrée de GET xAPI avec une liste blanche de requête définie, un paramètre `include` inconnu peut renvoyer `400`. L&#39;absence d&#39;une fonctionnalité include n&#39;implique pas que la ressource ALM correspondante n&#39;existe pas. Récupérez cette ressource via un point de terminaison v2 autorisé séparément.

### Découvrir le module IRI à v2

Ce workflow de prise en charge utilise **v2** et non la base xAPI. **Élève :** `learner:read`, pour un cours accessible. **Administrateur :** `admin:read`, pour le cours sur le compte. Conservez la même région de compte et vérifiez les deux contextes séparément.

Les identifiants ci-dessous sont fournis à titre indicatif. Utilisez les ID renvoyés pour votre compte ; ne créez pas une véritable ressource d’inscription ou de module en concaténant ces exemples de segments. Le fichier JSON affiché est abrégé en touches de navigation ; les champs de réponse sans rapport sont omis.

**Étape 1 : lisez le cours sans inclure.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001
Accept: application/vnd.api+json
Authorization: Bearer <v2-access-token>
```

**Réponse abrégée :**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

Lire `data.id` et `data.type`. `data.attributes.loType` décrit l&#39;objet d&#39;apprentissage ALM. `data.relationships.instances.data` est un tableau d&#39;objets de liaison : chacun a un `id` et un `type`. Il s&#39;agit d&#39;une liaison et non des données d&#39;instance complètes.

**Étape 2 : incluez les instances.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances
```

**Réponse abrégée :**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

Recherchez l&#39;objet inclus dont le **type et l&#39;ID correspondent** à la liaison de l&#39;instance prévue. Ne choisissez pas le premier élément dans `included` et ne faites pas correspondre uniquement par `id`. Lisez cette instance `relationships.loResources.data` pour découvrir ses ressources de module.

**Étape 3 : développez le chemin du module imbriqué.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources
```

**Réponse abrégée :**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    }
  ]
}
```

Faites correspondre la liaison de module en utilisant `(type, id)`. Pour un module d&#39;activité xAPI, inspectez les attributs de module retournés pour `resourceType: Activity` et `resourceSubType: XAPI`. Lisez son `relationships.resources.data`, qui renvoie à la ressource réelle. Un attribut est une valeur de l’objet ; une relation est un lien vers une autre ressource.

**Étape 4 : développez la ressource et copiez l&#39;IRI d&#39;activité.**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources.resources
```

**Réponse abrégée :**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1_resource",
      "type": "resource",
      "attributes": {
        "contentType": "Activity",
        "location": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111"
      }
    }
  ]
}
```

Suivez la même correspondance `(type, id)` de l&#39;instance de cours au module et à la ressource. Sur la ressource correspondante, lisez **`attributes.location`** et comparez-la avec l&#39;IRI du module xAPI Auteur enregistré. Il s&#39;agit de la valeur à utiliser comme activité d&#39;instruction d&#39;achèvement `object.id` ou comme `activity`/`activityId` dans la requête xAPI pertinente. Une ressource `id` n&#39;est pas un substitut de `location`.

Un chemin d’inclusion en pointillé est un chemin traversant dans la version 2 ; il ne s’agit pas d’un filtre xAPI. Les données associées peuvent être indisponibles ou absentes en raison de la configuration de la ressource, du compte, du rôle ou de la vue demandée. L&#39;absence de liaison n&#39;établit pas qu&#39;un objet n&#39;a jamais existé. Des données incluses vides ou manquantes n&#39;autorisent pas l&#39;appelant à utiliser un autre jeton de rôle ou à fabriquer un IRI.

### Lire correctement le fichier JSON xAPI natif

| Réponse | Où lire ? | Règle d’identité/de navigation |
| --- | --- | --- |
| Déclaration du POST | Tableau d’UUID de niveau supérieur | Chaque valeur est une identité d&#39;instruction ; utilisez-la en tant que `statementId` sur une lecture autorisée distincte. |
| GET de relevé unique | `id` de niveau supérieur, `actor`, `verb`, `object`, `result`, `context` | Aucun wrapper `data`. Lisez le `object.objectType` réel avant d&#39;interpréter `object.id`. |
| Collection de relevés | `statements[]` et `more` facultatif | Lire chaque instruction brute. Suivez la suite renvoyée ; aucun graphe v2 `links.next` ou `included` n&#39;est requis. |
| Objet Activité | `id`, `objectType`, facultatif `definition` | L’ID est un IRI. La définition contient des mappages de langue et des données d’interaction/extension facultatives. |
| Objet Agent | `objectType`, `mbox`, facultatif `name` | IFI de boîte aux lettres pour les instructions d&#39;élève ; ID utilisateur ALM non numérique. |
| Objet StatementRef | `objectType: StatementRef`, `id` | ID est un UUID d&#39;instruction, pas un IRI d&#39;activité. |
| Objet SubStatement | `objectType: SubStatement`, `actor`, `verb`, `object` | Instruction intégrée ; pas d&#39;ID d&#39;enregistrement LRS autonome distinct. |
| GET/agents de personne | `objectType: Person`, tableaux tels que `name` et `mbox` | Informations combinées, et non un agent doté de propriétés d&#39;identité scalaire. |
| Liste d’ID de profil | Tableau d’UUID de niveau supérieur | Recherchez et conservez l’UUID du document d’application prévu. |
| Document de profil | Corps plus stocké `Content-Type`, ETag et Dernière modification une fois rempli | Analysez en fonction de MIME et de votre schéma. Un 200 peut être vide. |
| Liste des UUID d’état | Tableau d’UUID de niveau supérieur | Utilisez la liste d&#39;agent/d&#39;activité/d&#39;enregistrement correcte et votre mappage d&#39;application ; pas de jointure type/id JSON:API. |
| Document d’état | Corps brut plus Content-Type, ETag et Last-Modified lorsqu’ils sont remplis | Schéma défini par l’application. Vide 200 peut signifier aucun document. Les valeurs d&#39;identité de la requête ne sont pas des champs d&#39;enveloppe courante. |
| A propos de | `version[]` | Chaînes de version prises en charge uniquement. |

Pour un objet d&#39;instruction en forme d&#39;activité sans type d&#39;objet explicite, utilisez l&#39;interprétation Activity. Pour les objets Agent et Groupe, l&#39;identité peut utiliser des champs de boîte aux lettres et des membres au lieu d&#39;un ID d&#39;activité. N&#39;essayez pas une jointure universelle `(type, id)` entre ces modèles xAPI natifs : la règle `(type, id)` s&#39;applique au graphe de relation v2 de prise en charge.

Les propriétés facultatives peuvent être absentes. N&#39;associez pas l&#39;absence `result.success` à l&#39;échec, l&#39;absence `result.completion` à une commande de réinitialisation de la progression ou l&#39;absence `definition` à un ID d&#39;activité non valide. Lisez la réponse réelle et conservez les clés d’extension inconnues pour votre application lors de l’archivage d’un enregistrement complet.

## Erreurs et dépannage

Utilisez l&#39;état HTTP, le type de contenu de la réponse, le message disponible et l&#39;opération/le rôle appelé. Certaines défaillances n&#39;ont pas de corps et certains messages sont en texte brut. N&#39;exigez pas que chaque échec corresponde à une baie v2 `errors` ou qu&#39;il ait un code d&#39;erreur xAPI nommé universel. Biffez les valeurs d’autorisation, les informations personnelles, les URL protégées et les détails de diagnostic avant de partager une erreur.

Chaque condition ci-dessous pointe vers une procédure ordonnée avec le propriétaire de l’intégration/de l’interface utilisateur responsable.

| Condition | HTTP/status ou message disponible | Procédure ordonnée |
| --- | --- | --- |
| Autorisation manquante, expirée ou non approuvée | 401 ; un échec d&#39;octroi peut indiquer `Approved scopes doesn't have permission to access this resource`. | [15.1 Authentification et autorisations](#authentication-and-permissions). |
| Version xAPI incorrecte ou en-tête obligatoire manquant | 400, peut-être vide. | [Format de demande 15.2](#headers-query-values-and-json). |
| Clé de requête inconnue, paramètre page/include/sort v2 ou filtre à ID unique incompatible | 400, peut-être vide. | [Format de demande 15.2](#headers-query-values-and-json). |
| JSON incorrect, type de valeur incorrect, clé d’extension non valide, balise de langue, score ou durée | 400, peut-être vide. | [Format de demande 15.2](#headers-query-values-and-json). |
| Incompatibilité d&#39;agent ou d&#39;acteur d&#39;élève inconnue/inéligible | 400 ; les GET /agents peuvent renvoyer `{}` en cas d&#39;échec. | [15.3 Identité/configuration](#identity-course-and-activity-checks). |
| Activité non stockée pour le compte | 404. | [15.3 Identité/configuration](#identity-course-and-activity-checks). |
| UUID d&#39;instruction manquant, non valide ou introuvable | Une entrée non valide peut renvoyer 400 ; un enregistrement normal inexistant peut renvoyer 404. | [15.4 ID et doublons](#statement-ids-duplicates-and-voiding). |
| L&#39;ID du corps du PUT diffère de l&#39;ID d&#39;instruction de requête ou des ID en double apparaissent dans un lot | 400. | [15.4 ID et doublons](#statement-ids-duplicates-and-voiding). |
| L&#39;UUID existant est en conflit avec l&#39;instruction envoyée | 409, normalement sans réponse de déclaration remplie. | [15.4 ID et doublons](#statement-ids-duplicates-and-voiding). |
| Mauvaise méthode de lecture d’un élève annulé original ou restreint annulé lecture annulée | La lecture annulée avec un ID normal peut renvoyer 404 ; les lectures annulées non valides/restreintes peuvent renvoyer 400. | [15.4 Annulation](#statement-ids-duplicates-and-voiding). |
| Le nouveau PUT de profil n’a pas de condition | 400 ; `expected etag not found` peut être renvoyé. | [Conditions préalables de profil 15.5](#profile-preconditions-content-and-size). |
| Le PUT de profil existant n’a pas de condition | 409 ; `document conflict` peut être renvoyé. | [Conditions préalables de profil 15.5](#profile-preconditions-content-and-size). |
| Le profil si la correspondance est obsolète ou la cible de création seule existe déjà | 412 ; `precondition match failed` peut être renvoyé. | [Conditions préalables de profil 15.5](#profile-preconditions-content-and-size). |
| L’UUID/JSON du profil/le type de contenu n’est pas valide ou le DELETE a omis son UUID | 400. | [Contenu du profil 15.5](#profile-preconditions-content-and-size). |
| Profil d’activité surdimensionné | 403 ; un message de rejet de taille peut mentionner un contenu supérieur à 1 Mo. Confirmez la limite de compte applicable réelle plutôt que de traiter ce libellé comme un seuil universel. | [Taille de profil 15.5](#profile-preconditions-content-and-size). |
| Échec du traitement du serveur | 500 ou une autre erreur de service. | [15.6 Erreurs de serveur](#server-errors-and-throttling). |
| Limitation des demandes, lorsqu’elle est renvoyée | 429 ; suivez la commande Réessayer après lorsqu’elle est fournie. | [15.6 Limitation](#server-errors-and-throttling). |
| Instruction stockée mais module/cours incomplet | Il peut s’agir d’un succès HTTP et non d’une enveloppe d’erreur. | [15.3 Identité/configuration](#identity-course-and-activity-checks). |
| Le PUT d’état réutilise un UUID existant | 409 ; le texte d’un document existant peut être renvoyé. | [Dépannage de l&#39;état](#state-errors-and-troubleshooting) ; utilisez le POST pour une mise à jour de document connue. |
| L’identité d’état, l’UUID, le corps, le MIME ou la requête de liste n’est pas valide | 400, souvent vides. | [Dépannage d’état](#state-errors-and-troubleshooting) ; aucun paramètre d’interface utilisateur ne corrige les erreurs de format. |
| Le DELETE d’état omet ou vide stateId | Une suppression de collection peut se produire, et non une nouvelle tentative de document unique. | Confirmez la portée et l&#39;approbation prévues dans le [DELETE d&#39;état](#endpoint-9-delete-activitiesstate) avant l&#39;envoi. |
| Résultat vide réussi | La requête d&#39;instruction peut avoir `statements: []` ; les listes de profils/états peuvent avoir la valeur `[]` ; un seul document manquant peut être un 200 vide ; le DELETE d&#39;un UUID manquant peut être le 204. | Vérifiez les formes de réponse attendues avant d’appliquer une procédure d’erreur. |

Un échec d’autorisation abrégé, avec l’omission des diagnostics sensibles, peut ressembler à :

```json
{
  "status": "UNAUTHORIZED",
  "title": "Execution Error",
  "source": {
    "info": "Approved scopes doesn't have permission to access this resource"
  }
}
```

`status` décrit le résultat de l&#39;autorisation, `title` décrit la réponse et `source.info` explique l&#39;échec de l&#39;octroi. Ne copiez pas et ne partagez pas un jeton ou une URL de diagnostic à partir de la réponse complète.

### Authentification et autorisations

**Propriétaire :** développeur d’intégration pour la gestion des demandes/jetons ; administrateur d’intégration pour les autorisations d’application. Un auteur ne peut pas réparer une autorisation OAuth en modifiant un module.

1. Confirmez que la demande utilise l’URL LRS régionale correcte et un jeton de support actuel, sans espace blanc accidentel ni autre identifiant de compte.
2. Confirmez que le rôle de jeton effectif est l’élève ou l’administrateur prévu. Un sélecteur de rôle ou un rôle d’interface utilisateur d’administration ne prouve pas une étendue xAPI accordée.
3. **Interface utilisateur d&#39;administration d&#39;intégration :** ouvrez **Applications**, sélectionnez l&#39;intégration et vérifiez l&#39;autorisation de lecture/écriture xAPI spécifique au rôle prévu. Ne remplacez pas une autorisation uniquement v2.
4. Terminez le flux d&#39;autorisation approuvé pour `learner:xapi` ou `admin:xapi` ; obtenez et vérifiez les informations d&#39;identification appropriées. Ne tenez pas pour acquis qu’une actualisation ajoute une attribution manquante.
5. Réessayez un petit GET protégé avant d’envoyer un achèvement ou une écriture de document. S’il échoue toujours, partagez uniquement un statut/message biffé et l’opération/le rôle avec le propriétaire de l’assistance.

### En-têtes, valeurs de requête et JSON

**Propriétaire :** développeur d&#39;intégration. Il n’existe aucun paramètre d’interface utilisateur Administrateur ou Auteur qui corrige un fichier JSON incorrect, une requête codée de manière incorrecte, un en-tête de version incorrect ou un type de valeur non valide.

1. Faites correspondre la méthode HTTP, le chemin xAPI, l’en-tête de version requis et la famille de corps au tableau de point de terminaison. Conserver les en-têtes standard sur les exemples de GET abrégés.
2. Supprimez les clés de requête inconnues, y compris la version 2 `page[...]`, `sort`, `ids` et `include`. Pour un seul ID de relevé, supprimez les filtres de collection et ne fournissez pas d&#39;ID normaux et annulés.
3. Vérifiez que l’agent JSON est codé une fois par URL. Vérifiez les UUID, les dates-heures, les limites de pages positives et les booléens par rapport à la table de paramètres.
4. Valider la syntaxe JSON et les types valeur : `object` plutôt qu&#39;une enveloppe fabriquée ; achèvement/succès booléen ; scores numériques ; tableaux pour les tableaux ; valeurs de mappage de langue sous forme de chaînes. Omettez les valeurs facultatives inconnues au lieu d&#39;insérer des valeurs nulles dans les champs d&#39;instruction ordinaires.
5. Vérifier les limites de score et la plage d&#39;échelle ; utiliser une durée ISO écoulée telle que `PT12M30S` ; utiliser des IRI complets pour les clés d&#39;extension et le type de valeur JSON prévu.
6. Réessayez uniquement la demande corrigée. Si une écriture peut déjà avoir été acceptée, vérifiez son UUID d&#39;origine avant de renvoyer.

### Vérifications d’identité, de cours et d’activité

**Propriétaires :** administrateur pour les élèves inscrits et les inscriptions ; auteur pour l&#39;IRI et la publication du module ; développeur d&#39;intégration pour la correspondance des identités de demande.

1. **Interface utilisateur d&#39;administration > Utilisateurs > Interne/Externe :** confirmez que la boîte aux lettres appartient à l&#39;élève inscrit et éligible prévu dans ce compte. N’utilisez pas d’e-mail de test non lié ou d’utilisateur d’un autre compte.
2. Comparez la boîte aux lettres avec le détenteur de jeton effectif pour un appel d&#39;élève. Vérifiez également les identités de l’agent dans les positions facultatives de l’instructeur/de l’équipe/de l’objet ; l’ajout de contexte ne contourne pas la validation des identités.
3. **Interface utilisateur de l&#39;auteur > cours > Module d&#39;activité :** confirmez l&#39;IRI du module xAPI enregistré, le type de module xAPI et la publication. Copiez exactement l’IRI plutôt que d’utiliser un ID de ressource composite ou l’URL de lancement externe sans vérifier.
4. **Workflow de cours/inscription d&#39;administrateur :** vérifiez l&#39;inscription et l&#39;instance de cours prévues de l&#39;élève, en particulier lorsque plusieurs instances ou des cours récurrents sont impliqués. L’UUID d’enregistrement n’est pas un sélecteur d’instance automatique. Lorsque l&#39;élève dispose d&#39;une inscription principale et d&#39;une inscription supplémentaire, envoyez l&#39;extension `courseInstanceId` ; voir [6.11 Élèves ayant plusieurs inscriptions à un cours](#learners-with-more-than-one-enrollment-in-a-course).
5. Lisez la déclaration enregistrée, comparez son acteur/IRI/résultat, puis vérifiez le module et les autres exigences d&#39;achèvement du cours. Un enregistrement LRS valide peut rester un enregistrement d’informations si le mappage ALM n’est pas résolu.
6. Pour le GET d’activité 404, confirmez qu’une activité pertinente a effectivement été enregistrée dans ce compte. La publication du module seul ne prouve pas l&#39;existence du détail de l&#39;activité LRS.
7. Pour signaler les différences, demandez à l&#39;administrateur de comparer le rapport d&#39;activité xAPI et le relevé de notes de l&#39;élève pour la période correcte. Vérifiez les valeurs mises à l’échelle/brutes/max fournies avant de modifier la configuration de l’auteur.

### ID de relevé, doublons et annulation

**Propriétaire :** développeur d&#39;intégration ; administrateur/propriétaire du support uniquement pour le workflow de correction de progression ALM approuvé distinct. Il n&#39;y a pas de paramètre d&#39;interface utilisateur qui répare un UUID d&#39;instruction mal formé ou réutilisé.

1. Récupérez l&#39;UUID prévu à partir de la réponse du POST d&#39;origine, d&#39;une instruction récupérée précédemment ou de votre journal des événements d&#39;origine. Ne le créez pas à partir d’un cours, d’un utilisateur ou d’un ID d’inscription.
2. Pour PUT, comparez un corps facultatif `id` à la requête `statementId`. Pour un lot, supprimez les ID en double dans cette demande.
3. Si un UUID d&#39;événement existe déjà, récupérez l&#39;original autorisé et comparez l&#39;événement prévu. N&#39;utilisez pas PUT pour modifier l&#39;événement stocké, et ne réessayez pas le même événement avec un nouvel UUID simplement pour éviter un conflit.
4. Après un délai d&#39;expiration ambigu, un lot mixte ou une réponse POST 204, vérifiez chaque UUID d&#39;origine prévu avant de décider ce qui doit être renvoyé.
5. Pour un original annulé, distinguez son UUID du nouvel UUID d&#39;instruction d&#39;annulation. Ne le demandez pas avec le filtre normal `statementId`. L’administrateur a annulé l’extraction des utilisateurs `voidedStatementId` ; les lectures de l’élève à l’aide de ce filtre sont limitées.
6. **Interface utilisateur administrateur/auteur :** aucun paramètre de module n&#39;annule une instruction ou ne modifie l&#39;UUID. Si la progression d’ALM doit être corrigée, coordonnez le workflow administratif pris en charge séparément. L’annulation d’un enregistrement n’annule pas les effets d’apprentissage déjà traités.

### Conditions préalables, contenu et taille du profil

**Propriétaire :** développeur de l’intégration pour l’identité, le schéma, le contenu et la simultanéité des documents ; administrateur de l’intégration pour les autorisations d’accès ; prise en charge ALM pour la limite de taille de service applicable. Ces documents ne sont pas des paramètres de cours d&#39;auteur.

1. Obtenez l&#39;UUID à partir de la liste des profils prévus ou de votre mappage d&#39;application. Le distinguer de tous les autres documents indépendants d&#39;agent/activité. Confirmez le contexte et l&#39;autorisation de l&#39;agent/activité avant de mettre à jour ou de supprimer.
2. Pour la création, envoyez un nouvel UUID avec `If-None-Match: *`. Pour un PUT de document existant, GET le document actif et copiez son ETag entre guillemets exact dans `If-Match`.
3. Le 409/412, relire le document et rapprocher les modifications prévues. Ne supprimez pas la condition préalable simplement pour forcer un remplacement. Le POST et le DELETE n’appliquent pas la condition annoncée. Utilisez donc un PUT protégé si nécessaire.
4. Utilisez `Content-Type: application/json` exact pour une fusion d&#39;objets JSON. Ne basculez pas involontairement entre JSON et d’autres types de contenu. Incluez tout le contenu imbriqué souhaité de l’objet/du tableau lors du remplacement de cette clé de niveau supérieur.
5. Pour un profil d’activité surdimensionné, supprimez le contenu inutile ou divisez votre conception d’application en documents indépendants de manière appropriée avec des UUID distincts. Demandez à l’assistance ALM de confirmer la limite de compte ; un champ d’interface utilisateur Administrateur/Auteur ne remplace pas un rejet de taille de charge utile de service.
6. Pour une GET vide réussie, gérez un document manquant plutôt que d’analyser un corps JSON inexistant. Pour le DELETE, conservez l&#39;UUID requis et confirmez la suppression dans la liste.
7. **Interface utilisateur de l&#39;administrateur d&#39;intégration :** vérifiez les autorisations des applications uniquement si l&#39;échec est un problème d&#39;autorisation/d&#39;octroi. Ne traitez pas une modification de jeton comme le remède contre un fichier JSON non valide ou un ETag obsolète.

### Erreurs de serveur et limitation

**Propriétaire :** développeur de l’intégration pour la discipline des nouvelles tentatives ; administrateur de l’intégration pour la coordination de l’assistance ; prise en charge ALM pour les échecs de service persistants ou les questions de limite de compte. Il n’existe aucun correctif pour l’interface utilisateur de création en cas de défaillance du serveur.

1. Enregistrez le statut HTTP, l’opération, l’heure et tout identifiant de corrélation sécurisé ; biffez les jetons, les enregistrements personnels et les URL de diagnostic protégées.
2. Si une réponse de taux inclut une nouvelle tentative après, respectez-la. Sinon, utilisez une limite d&#39;arrêt et réduisez le volume de demandes parallèles au lieu de répéter immédiatement.
3. Réessayez de lire lorsque cela est approprié. Pour une écriture, commencez par lire/vérifier l’UUID ou l’état du document d’origine pour éviter de créer un autre événement d’apprentissage ou d’appliquer une durée deux fois.
4. Conservez le même UUID d&#39;événement et la même payload prévue pour une nouvelle tentative justifiée. N’essayez pas à nouveau les versions 400, 409 ou 412 comme s’il s’agissait d’erreurs de serveur temporaires.
5. Si les échecs persistent, demandez à l’administrateur d’intégration de coordonner l’assistance ALM. Indiquez l’opération/le rôle/le statut expurgé et les faits de configuration pertinents, et non les informations d’identification.

## Workflows courants et vérifications de lancement

### Complétez un module, puis récupérez et rapportez l&#39;enregistrement

1. L’administrateur d’intégration approuve l’attribution xAPI spécifique au rôle ; l’auteur publie le module xAPI ; l’administrateur inscrit l’élève test.
2. Découvrez l&#39;IRI du module actuel exact et la boîte aux lettres de l&#39;élève inscrit à l&#39;aide du workflow de configuration/lecture autorisé.
3. Effectuez un POST de l’échantillon d’achèvement une fois avec vos valeurs réelles. Conserver l’UUID de l’événement renvoyé.
4. GET de l’instruction exacte et confirmation du résultat d’entrée et des métadonnées de stockage générées.
5. Confirmez le résultat du module et les exigences de cours restantes, puis générez le rapport d’activité Admin xAPI.
6. Archiver l’enregistrement conformément à votre politique de conservation et de confidentialité.

### Enregistrement d’une interaction plus riche au niveau des questions

Utilisez un IRI d’activité distinct pour une question distincte. Cet identifiant de question et les ID d’option locaux ci-dessous sont définis par votre fournisseur d’activité ; aucun point de terminaison ALM ne les émet automatiquement. Ne remplacez pas l&#39;ensemble du module IRI par une question IRI et supposez que l&#39;achèvement du module sera toujours mappé.

**Méthode et chemin :** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Autorisation :** élève `learner:xapi` avec la boîte aux lettres de l&#39;appelant ou administrateur `admin:xapi` avec un agent de compte éligible. **Conditions préalables :** autorisation xAPI approuvée, agent enregistré et schéma de questions/réponses accepté. Remplacez l&#39;UUID d&#39;événement, la boîte aux lettres, l&#39;IRI de question, les options et l&#39;horodatage.

**JSON prêt pour le collage :**

```json
{
  "id": "6f7cf43d-2907-4f77-a6e8-bc7b4fab2e44",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/answered",
    "display": {
      "en-US": "answered"
    }
  },
  "object": {
    "id": "https://example.com/xapi/activities/safety-check-question-1",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safety check"
      },
      "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
      "interactionType": "choice",
      "correctResponsesPattern": [
        "stop"
      ],
      "choices": [
        {
          "id": "stop",
          "description": {
            "en-US": "Stop and complete the safety check"
          }
        },
        {
          "id": "continue",
          "description": {
            "en-US": "Continue without checking"
          }
        }
      ]
    }
  },
  "result": {
    "response": "stop",
    "success": true,
    "duration": "PT8S"
  },
  "timestamp": "2026-01-15T10:20:00.000Z"
}
```

`answered` identifie l&#39;action ; `definition.type` identifie une activité d&#39;interaction ; `interactionType: choice` sélectionne le format de choix ; `correctResponsesPattern` répertorie les chaînes de réponse locales correctes ; `choices` définit l&#39;option `id` et le mappage de langue `description` ; `result.response: stop` est l&#39;ID local réellement sélectionné. `success: true` décrit ce résultat de réponse et `duration: PT8S` correspond à huit secondes. Aucun de ces ID d’option n’est un UUID de déclaration ou un ID utilisateur ALM.

**Confirmer :** conservez le nouvel UUID et effectuez le GET exact. Vérifiez la réponse choisie et la définition de l’interaction. Il s’agit d’un dossier d’apprentissage détaillé, et non d’une demande de création de cours ou de la garantie qu’ALM crée les colonnes de rapport/questions de quiz correspondantes.

### Ajout de métadonnées personnalisées sans inventer d&#39;instruction d&#39;étalonnage

1. Réutilisez la conception d’achèvement étendue pour un événement réel ; choisissez uniquement les propriétés pertinentes.
2. Placez les métadonnées de contenu dans `object.definition.extensions`, les circonstances dans `context.extensions` et les mesures de résultat dans `result.extensions`.
3. Utilisez des clés IRI approuvées et des formes de valeur JSON stables et documentées. Préférez les champs de contexte/résultat standard lorsqu’ils expriment déjà la signification.
4. Confirmez les clés et les valeurs stockées exactes avec le GET d&#39;instruction. Utilisez une logique de reporting en aval pour vos mesures personnalisées plutôt que de supposer qu&#39;ALM expose chaque clé en tant que colonne de filtre, de score, de compétence ou de relevé de notes.

### Tenir à jour les profils d’application

1. Choisissez la famille d’agents ou de profils d’activité appropriée. N’utilisez pas ces deux méthodes comme point de terminaison de paramètres utilisateur/cours ALM non documentés.
2. Générez un UUID de profil indépendant pour un document ; conservez le mappage dans votre application.
3. Créez avec PUT et `If-None-Match: *` ; GET et conservez la balise ETag active.
4. Pour une mise à jour, utilisez PUT avec la clé `If-Match` exacte et les clés JSON prévues. Réconciliez les objets/tableaux imbriqués avant de remplacer leur clé de niveau supérieur.
5. GET pour confirmer le nouveau contenu et l’ETag. Utilisez POST uniquement si l’application accepte intentionnellement la fusion non protégée.
6. Supprimez uniquement l’UUID prévu, puis vérifiez la liste des profils pertinente.

### Annuler un enregistrement d’apprentissage incorrect sans tenir compte d’une réinitialisation de la progression

Un enregistrement d’annulation invalide un enregistrement d’apprentissage précédent ; il ne s’agit pas d’une réinitialisation du module ALM. Utilisez cette option uniquement dans un flux de correction approuvé. Une instruction ne peut pas s&#39;annuler elle-même ou annuler une instruction qui est elle-même une instruction d&#39;annulation. Les vérifications de propriété de l’élève s’appliquent toujours.

**Méthode et chemin :** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`. **Autorisation :** `learner:xapi` pour une correction autorisée de l&#39;enregistrement de l&#39;appelant, ou `admin:xapi` pour une correction de compte autorisée. **Conditions préalables :** récupérez l&#39;original via un GET de relevés autorisé, confirmez son UUID et sa propriété réels et acceptez le processus de correction de progression ALM séparé si nécessaire. Remplacez les deux UUID : le niveau supérieur `id` est frais ; `object.id` est l&#39;UUID d&#39;enregistrement d&#39;origine.

**JSON prêt pour le collage :**

```json
{
  "id": "07d5420b-22cb-4d55-9d42-a8b6d5ff3f42",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/voided",
    "display": {
      "en-US": "voided"
    }
  },
  "object": {
    "objectType": "StatementRef",
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
}
```

L&#39;action est ADL `voided`. L&#39;objet est un `StatementRef` : son `id` est l&#39;UUID cible existant, pas l&#39;IRI du module. Le nouvel UUID de niveau supérieur identifie l&#39;enregistrement de correction.

**Confirmer :** conservez le nouvel UUID et lisez l&#39;enregistrement d&#39;annulation. Pour une vérification de l’original par un administrateur autorisé, utilisez :

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?voidedStatementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

N’utilisez pas cette lecture annulée de style administrateur comme un appel d’élève sans restriction. Ne supposez pas que l&#39;annulation inverse les scores ALM, le temps d&#39;apprentissage, l&#39;achèvement, les badges ou d&#39;autres effets traités. Coordonnez toute correction de progression requise avec l’administrateur à l’aide du workflow pris en charge séparément.

### Lancer la liste de contrôle

- Vérifiez la zone géographique exacte du compte, l’URL LRS, la version xAPI et les autorisations effectives des élèves/administrateurs.
- Testez chaque rôle séparément ; ne déduisez pas la visibilité de l’élève à partir d’une réponse de l’administrateur.
- Vérifiez l&#39;IRI du module enregistré, la boîte aux lettres de l&#39;élève, l&#39;inscription et l&#39;instance de cours prévue.
- Pour les cours qui permettent plusieurs inscriptions, envoyez l&#39;extension numérique `courseInstanceId` et confirmez le résultat dans l&#39;inscription de l&#39;instance prévue.
- Conserver les UUID d&#39;événement pour les tentatives et la réconciliation ; conserver les UUID de profil distincts pour les documents indépendants.
- Utiliser la sémantique de notation réelle : achèvement versus succès, limites brutes versus seuil de réussite, score mis à l&#39;échelle fourni versus hypothèses dérivées.
- Validez le format JSON, le codage de requête, les mappages de langue, les chaînes de durée et les formes de clé/valeur d’extension.
- Confirmez le résultat à la fois dans l’enregistrement exact du relevé et dans le module/workflow de cours ALM pertinent.
- Vérifiez la gestion des corps vides, 204, des listes vides, des conflits, des balises ET obsolètes et de toute suite renvoyée.
- Limitez les lots et les volumes de demandes ; confirmez les indications de taille/tarif de service applicables.
- Réduisez les données sensibles dans les enregistrements, les profils, les pièces jointes, les journaux et les demandes d’assistance.

### Enregistrement et reprise d’un document d’état d’application

1. Utilisez l&#39;agent approuvé, l&#39;IRI absolu de l&#39;activité, l&#39;enregistrement facultatif et le mappage d&#39;UUID d&#39;état distinct.
2. Créez l’état JSON initial avec PUT ; GET le même contexte/UUID et vérifiez le corps.
3. Avant de reprendre une expérience externe, effectuez un GET du document enregistré et laissez l’application interpréter la balise de position de reprise et les réponses enregistrées.
4. Utilisez POST pour les modifications, y compris les objets/tableaux imbriqués complets lorsqu’ils doivent être conservés. GET pour confirmer les valeurs enregistrées.
5. Conserver les données conformément à la stratégie de l’application. Utilisez le mot de DELETE d&#39;un seul document ou d&#39;une collection uniquement après approbation explicite de cette portée.

Le stockage par l’état est indépendant de la fin de l’apprentissage. Conservez le workflow de relevé pour les grades/achèvement et le workflow d&#39;état pour les données enregistrées de votre application. Consultez les [instructions d&#39;état complètes](#state).

## FAQ

**La publication d’un verbe terminé complète-t-elle un cours ALM ?**
Non. Utilisez l&#39;IRI du module mappé prévu, l&#39;élève inscrit, l&#39;inscription/l&#39;instance de cours et le résultat approprié. Le résultat du module et les exigences d’achèvement du cours sont différents. Une instruction d&#39;information stockée n&#39;établit pas l&#39;achèvement du cours.

**Pourquoi une déclaration d&#39;achèvement a-t-elle réussi mais le module n&#39;a pas été mis à jour pour un élève avec deux inscriptions ?**
ALM n&#39;a pas pu choisir une instance de cours. Lorsqu&#39;un élève dispose d&#39;une inscription principale et d&#39;une inscription supplémentaire au cours, ALM n&#39;en choisit pas une pour vous : il stocke l&#39;instruction et laisse le résultat du module inchangé. Envoyez l&#39;extension numérique `courseInstanceId` dans `object.definition.extensions`. Voir [Élèves avec plusieurs inscriptions à un cours](#learners-with-more-than-one-enrollment-in-a-course).

**Puis-je ajouter `attributes` ou un objet `extensions` de niveau supérieur ?**
N’utilisez pas d’enveloppe v2 `attributes` et n’inventez pas d’emplacement d’extension personnalisée de niveau supérieur. Utilisez les propriétés d&#39;instruction natives et `object.definition.extensions`, `result.extensions` ou `context.extensions`.

**Est-ce que `min: 30` attribue la note de passage à 30 ?**
Non. Il s’agit de la limite inférieure du score brut. Indiquez le résultat réel de réussite/d&#39;échec via `result.success` et assurez la cohérence du score avec la stratégie de plateforme externe.

**La valeur 0,77 est-elle calculée automatiquement à partir de la valeur 70 brute ?**
Non. Il s’agit du score normalisé fourni. Pour un pourcentage ordinaire, il représente 77 %. Conservez-le uniquement s’il correspond à la politique de notation du fournisseur ; utilisez 0,70 si le résultat souhaité est simplement de 70 %.

**Puis-je ignorer la durée, le contexte ou la définition d’activité ?**
Oui, lorsque ces propriétés facultatives ne sont pas pertinentes. Veillez à ce que l’acteur/le verbe/l’objet principal reste valide et que le résultat soit adapté au workflow du module. Ne remplacez pas des propriétés inconnues par des valeurs nulles ou de fausses valeurs. L’ajout de durée peut affecter le temps d’apprentissage de module accumulé.

**Les champs de progression ou de compétence personnalisés modifient-ils la progression ALM ou attribuent-ils une compétence ?**
Pas seulement parce qu&#39;une clé est nommée progression ou compétence. Vos extensions personnalisées sont des données descriptives, sauf si une instruction ALM configurée explicitement prise en charge s’applique. Ne devinez pas l&#39;IRI d&#39;une extension réservée et ne l&#39;utilisez pas pour ignorer l&#39;inscription ou les autorisations.

**Un IRI d&#39;activité est-il identique à son URL de lancement ou à son ID de cours ALM ?**
Pas nécessairement. Copiez l&#39;IRI du module enregistré, comparez-le avec l&#39;emplacement de ressource v2 correct et conservez-le exactement. L’URL de lancement, l’ID de cours et l’ID de ressource composite ont des finalités différentes.

**Où puis-je obtenir les ID d’agent, de verbe, de déclaration, de profil et d’enregistrement ?**
Utilisez [la table identifiant](#where-each-identifier-comes-from). L’identité de l’agent provient de la boîte aux lettres enregistrée, l’identité verbale du vocabulaire convenu, les ID de déclaration de la création/récupération et les UUID de profil/d’enregistrement du workflow d’application/d’enregistrement correspondant. Tous les identifiants ne disposent pas d’un point de terminaison d’émission ALM.

**Puis-je utiliser l’accès administrateur pour lire ou modifier chaque ressource d’élève ?**
Ne présumez pas cela. Chaque opération a sa propre limite et les autorisations OAuth sont distinctes des rôles de compte. Les profils d&#39;agent, les profils d&#39;activité et les instructions ont des règles d&#39;identité différentes. Utilisez le tableau de rôles par opération et testez le workflow exact.

**Pourquoi fonctionne-t-il si le GET des instructions échoue ?**
À propos de la fonctionnalité de version des rapports. Il ne vérifie pas l’octroi xAPI requis par les demandes protégées. Vérifiez l’autorisation de l’application et le jeton de rôle approuvé avant de tester les écritures.

**Le PUT de profil et le POST fonctionnent-ils comme les API de remplacement et de fusion génériques ?**
Utilisez le comportement ALM documenté : `application/json` exact effectue une fusion de niveau supérieur superficielle pour les deux. PUT prend en charge la condition requise pour la création/mise à jour protégée ; POST n’applique pas la condition ETag fournie. D’autres types MIME utilisent le comportement de remplacement brut.

**Pourquoi l’UUID de mon profil est-il manquant mais le GET renvoyé est-il de 200 ?**
Un profil manquant individuel peut renvoyer un corps vide réussi. Utilisez la forme de réponse de liste/document et n’analysez pas aveuglément le contenu vide. Le DELETE d&#39;un UUID valide manquant peut être un 204 no-op.

**Puis-je ajouter include à xAPI ou en conserver davantage en tant que curseur de synchronisation ?**
Aucune fonctionnalité d’inclusion de ressources associées v2 n’est fournie ici. `more` est une suite basée sur un décalage et non un point de contrôle de synchronisation durable. Utilisez le flux de découverte v2 distinct pour les ressources ALM associées.

**Annuler l&#39;annulation de l&#39;achèvement d&#39;un module ou télécharger un certificat ?**
Non. L’annulation concerne le dossier d’apprentissage. Une pièce jointe ou StatementRef n’est pas un badge ALM, une assertion bakée ou un téléchargement de certificat émis automatiquement. Utilisez le workflow ALM approuvé approprié pour ces résultats.

**Où l’administrateur peut-il télécharger le rapport ?**
Ouvrez **Rapports > Rapports Excel > rapport d&#39;activité xAPI**. Les administrateurs d’intégration peuvent également utiliser le workflow de rapport xAPI FTP/Box pris en charge pour la planification en aval.

**L’état est-il requis pour terminer un module ALM xAPI ?**
Non. L’état stocke les données d’application telles que les signets et les réponses. Le processus d’achèvement utilise le module mappé Résultat de l’instruction et les exigences du cours.

**Comment mettre à jour un document d’état lorsque le PUT renvoie la valeur 409 ?**
Utilisez le POST pour le document d&#39;état connu après avoir vérifié son UUID et son mappage d&#39;identité. PUT crée un nouveau document et ne devient pas une mise à jour lorsqu’un en-tête ETag est fourni. Ne choisissez pas un nouvel UUID simplement pour éviter un conflit si vous aviez l&#39;intention de mettre à jour l&#39;état enregistré existant.

**Puis-je utiliser un signet comme ID d’état ou réutiliser un UUID à chaque tentative ?**
Les demandes d’état ALM nécessitent un UUID. Générez un UUID distinct pour chaque document indépendant et conservez le mappage Activité/Agent/Inscription. L&#39;enregistrement est un filtre de liste ; ce n&#39;est pas une garantie qu&#39;une seule lecture d&#39;UUID vérifie cette association.

**Un DELETE d’état sans stateId signifie-t-il que rien ne se passera ?**
Non. L&#39;omission ou la vidage de stateId sélectionne la suppression de la collection pour l&#39;agent/l&#39;activité, éventuellement restreinte par l&#39;inscription. Confirmez d’abord la liste correspondante et l’approbation de suppression explicite. L’omission de l’enregistrement élargit cette collection à tous les enregistrements.

## Ressources supplémentaires

- [Configuration et rapports xAPI ALM](https://experienceleague.adobe.com/fr/docs/learning-manager/using/admin/xapi).
- [Concepts d&#39;état et de profil d&#39;activité](https://xapi.com/blog/deep-dive-state-activity/), avec les règles d&#39;UUID/de mise à jour d&#39;état spécifiques à ALM expliquées dans ce guide.
- [Manuel du développeur ALM](https://experienceleague.adobe.com/fr/docs/learning-manager/using/integration/developer-manual), pour l’enregistrement de l’application et la famille d’API v2 distincte.
- [xAPI.com](https://xapi.com/) et [Présentation du développeur](https://xapi.com/developer-overview/).
- [Instructions 101](https://xapi.com/statements-101/).
- [Définitions d&#39;activité](https://xapi.com/deep-dive-activity/).
- [Objets d&#39;instruction](https://xapi.com/blog/deep-dive-object/).
- [Champs de résultats](https://xapi.com/blog/deep-dive-result/).
- [Champs de contexte](https://xapi.com/blog/deep-dive-context/).
- [Conception d&#39;extension](https://xapi.com/blog/deep-dive-extensions/).
- [Métadonnées de la pièce jointe](https://xapi.com/blog/deep-dive-attachments/).
- [Spécification ADL xAPI](https://github.com/adlnet/xAPI-Spec), pour la spécification de données et de communication xAPI 1.0.3 applicable.
- Références régionales de l&#39;API xAPI : [US](https://learningmanager.adobe.com/docs/primeapi/xapi/), [UE](https://learningmanagereu.adobe.com/docs/primeapi/xapi/), [APAC](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/), [France](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/).
