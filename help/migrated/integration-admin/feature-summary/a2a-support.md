---
description: Connectez vos propres assistants IA et outils d’agent directement aux fonctionnalités d’assistant d’élève de Adobe Learning Manager à l’aide du protocole ouvert Agent2Agent (A2A).
jcr-language: en_us
title: Prise en charge A2A
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Prise en charge d’Agent2Agent (A2A) pour Adobe Learning Manager

Adobe Learning Manager expose un agent d&#39;assistant d&#39;élève, `almLearnerAssistant`, via le protocole A2A ouvert. Tout client compatible A2A (y compris vos propres agents personnalisés ou les assistants IA tiers pris en charge) peut découvrir ses fonctionnalités et l’appeler directement, à l’aide des informations d’identification OAuth Adobe Learning Manager existantes de votre organisation.

L’agent peut répondre aux questions d’apprentissage ancrées dans le catalogue de votre entreprise, créer des parcours d’apprentissage personnalisés pour plusieurs cours et guider les élèves dans l’utilisation de Adobe Learning Manager, le tout via une interface standard identifiable.

## Qu&#39;est-ce que l&#39;A2A et pourquoi est-ce important ici ?

Agent2Agent (A2A) est un protocole ouvert, indépendant des fournisseurs, qui permet aux agents d’IA indépendants de découvrir les capacités des autres et de communiquer directement, sans travail d’intégration point à point personnalisé. Au lieu de créer un connecteur sur mesure pour chaque assistant AI utilisé par votre entreprise, vous l’intégrez une fois par rapport au protocole A2A, et tout client compatible A2A peut ensuite parler à l’assistant d’élève de Adobe Learning Manager.

Cela signifie que les propres initiatives d’IA de votre organisation (assistants internes, plateformes d’orchestration d’agents ou outils tiers pris en charge) peuvent offrir une aide liée à l’apprentissage à votre personnel sans quitter les outils qu’il utilise déjà.

## Ce que peut faire votre intégration

La carte d’agent public de Adobe Learning Manager fait la promotion de trois compétences distinctes. Chacun correspond à une capacité spécialisée derrière les scènes, mais vous est exposé en tant qu&#39;agent unique et cohérent.


### Q&amp;R sur l’apprentissage

**answer_assistant**

Répond à des questions d’apprentissage factuelles, conceptuelles et spécifiques au contenu, en s’appuyant sur le catalogue Adobe Learning Manager de votre organisation (cours, certifications, plans d’apprentissage et assistances à la tâche). Peut résumer un élément spécifique ou comparer deux éléments côte à côte.

« Quelle est la différence entre le cours Agile Foundations et la certification Scrum Master ? »

### Parcours d’apprentissage personnalisés

**learning_path_assistant**

Exécute une conversation guidée pour comprendre l’objectif, le rôle cible ou le manque de compétences d’un élève, et produit un parcours d’apprentissage multicours enregistré et structuré, et pas seulement une réponse unique.

« Me préparer pour un rôle de responsable produit »

### Conseils Pratiques

**assistant_de_connaissances**

Conseils étape par étape pour utiliser Adobe Learning Manager lui-même en tant qu’élève : inscription aux cours, suivi de la progression, badges et certificats. Source : documentation officielle de l&#39;Experience League.

« Comment m’inscrire à un cours dans Adobe Learning Manager ? »

## Prise en main

1. Découvrir la carte de l’agent

   Récupérez la carte d&#39;agent publique non authentifiée à partir du chemin de découverte bien connu de votre domaine Adobe Learning Manager. Il indique à votre client A2A le nom de l&#39;agent, ses compétences, les versions de protocole prises en charge, le point de terminaison et la méthode d&#39;authentification.

   `<your-alm-domain>` est l’hôte Adobe Learning Manager auquel votre organisation se connecte, par exemple `learningmanager.adobe.com` ou un hôte régional tel que `learningmanagereu.adobe.com`. Utilisez le même hôte pour l’API de recherche et récupérez le point de terminaison A2A à partir de la carte plutôt que de le créer vous-même.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Authentifiez-vous avec votre jeton OAuth Adobe Learning Manager

   Chaque appel après la découverte nécessite un jeton d&#39;accès Adobe Learning Manager valide dans l&#39;en-tête `Authorization`. Le jeton doit être émis *pour l&#39;élève* au nom duquel l&#39;agent agira. Si votre organisation n’a pas encore d’intégration avec émission de jeton, consultez [Obtention d’un jeton d’accès d’élève](#obtain-token).

   ```
   Authorization: oauth <your-access-token>
   ```

3. Envoyer un message

   POST une requête JSON-RPC vers l&#39;URL de la carte d&#39;agent `supportedInterfaces`. L&#39;exemple suivant utilise A2A 1.0 (`SendMessage`). Utilisez `SendStreamingMessage` avec `Accept: text/event-stream` pour recevoir la réponse de manière incrémentielle. Les clients A2A 0.3 hérités peuvent continuer à utiliser `message/send` / `message/stream`.

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. Lisez la réponse et poursuivez la conversation

   Rejoignez le texte de l&#39;agent dans l&#39;ordre, affichez les citations et envoyez des suivis avec le `contextId` renvoyé (et le `taskId` lorsque l&#39;agent attend une entrée).

## Carte d&#39;agent, compétences et carte étendue

La carte de l&#39;agent à `/.well-known/agent-card.json` est publique et ne nécessite pas de jeton. Mettez-le en cache, mais actualisez-le périodiquement ou chaque fois qu&#39;un point d&#39;entrée publié cesse de fonctionner, de sorte que les modifications du point d&#39;entrée et de la capacité ne nécessitent pas de version client. Ignorez les champs que vous ne reconnaissez pas.

| Champ | Ce qu’il contient |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | Une entrée par version de protocole, chacune avec `url`, `protocolBinding` (`JSONRPC`) et `protocolVersion` (`1.0` et `0.3`). Les deux entrées pointent actuellement vers la même URL ; choisissez celle qui correspond à la version de votre client. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. Les notifications Push ne sont pas publiées. |
| `defaultInputModes` | `text/plain`, `application/json` (JSON est utilisé pour les [références d’objet d’apprentissage](#entities)) |
| `defaultOutputModes` | `text/plain` (les données structurées telles que les citations sont fournies en tant que parties de données JSON) |
| `securitySchemes` / `securityRequirements` | Authentification HTTP `bearer` avec le jeton d&#39;accès Adobe Learning Manager — voir [Authentification](#auth). Le schéma contient également `bearerFormat: "JWT"` ; les jetons d’accès Adobe Learning Manager sont des chaînes **opaques, pas des JWT**. Ne les décodez pas et ne les validez donc pas en tant que JWT. |
| `skills[]` | Les trois compétences ci-dessous, chacune avec `id`, `name`, `description`, `tags` et `examples`. La carte étendue répertorie les compétences activées pour le compte de l’élève connecté. |

| ID de compétence | Nom | Utilisez-le pour |
| --- | --- | --- |
| `answer_assistant` | Aide intuitive | Questions d’apprentissage ancrées dans votre catalogue ; recherche de contenu par sujet, compétence ou rôle ; résumé d’un objet d’apprentissage ou comparaison de plusieurs. |
| `learning_path_assistant` | Assistant Parcours d’apprentissage | Conversation à plusieurs volets qui crée un parcours d’apprentissage personnalisé et multicours vers un objectif ou un rôle. |
| `knowledge_assistant` | Assistant de gestion des connaissances | Comment utiliser Adobe Learning Manager *en tant qu’élève* (inscription, progression, badges, certificats, navigation), avec l’aide d’une source Experience League. Non destiné aux tâches d’administrateur, d’auteur ou de responsable. |

**Vous ne choisissez pas la compétence.** Chaque demande va au même point de terminaison. L’agent lit le dernier message de l’élève et l’historique des conversations, puis l’achemine vers la fonctionnalité appropriée. Transférez les mots de l’élève exactement tels qu’ils ont été saisis. N’ajoutez pas d’instructions de routage telles que « envoyer cela à l’assistant du parcours d’apprentissage ».

### Carte publique ou carte étendue (authentifiée)

Comme `capabilities.extendedAgentCard` est `true`, un client authentifié peut appeler `GetExtendedAgentCard` (A2A 1.0) sur le point de terminaison de l&#39;agent avec le jeton de l&#39;élève :

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | Carte publique | Carte étendue |
| --- | --- | --- |
| Comment l’obtenir | `GET /.well-known/agent-card.json`, aucun jeton | `GetExtendedAgentCard` avec le jeton d’accès de l’élève |
| Compétences répertoriées | Description générique des tâches de l’assistant de l’élève | Seules les fonctionnalités activées pour le compte de l’élève |
| Utilisez-le pour | Découverte avant connexion | Choix des fonctionnalités à proposer une fois l’élève connecté |

La compétence `id`, `name`, `description`, `tags` et `examples` dans la carte étendue peut différer de la carte publique et peut différer d&#39;un compte à l&#39;autre. C&#39;est ce qui est attendu. Après l’authentification, utilisez la carte étendue et ne codez pas en dur les identifiants de compétence de la carte publique. Les compétences sont informatives dans les deux sens : les demandes vont toujours au même point de terminaison et l&#39;agent fait le routage.

## Authentification {#auth}

| Propriété | Valeur |
| --- | --- |
| En-tête | `Authorization: oauth <access-token>` (recommandé). `Authorization: Bearer <access-token>` est également accepté, correspondant au schéma de support HTTP annoncé dans la carte de l&#39;agent. |
| Type de jeton | Jeton d&#39;accès **élève** (contexte utilisateur) pour la personne qui utilise l&#39;assistant. L’agent répond en tant qu’élève, en utilisant la visibilité de son catalogue, ses inscriptions et ses parcours d’apprentissage enregistrés. |
| Format du jeton | Chaîne opaque. Considérez-le comme secret et n&#39;essayez pas de l&#39;analyser (le conseil `bearerFormat: "JWT"` de la carte d&#39;agent ne s&#39;applique pas). |
| Source du jeton | Une application OAuth Adobe Learning Manager dans votre compte — voir [Obtenir un jeton d’accès d’élève](#obtain-token) |
| Qui est l&#39;appelant ? | Le compte et l’élève sont **pris** uniquement à partir du jeton d’accès. Aucun compte ni identifiant utilisateur n’est nécessaire dans les en-têtes ou dans le corps de la demande, et ceux qui sont envoyés sont ignorés. |
| Découverte | `/.well-known/agent-card.json` n&#39;a pas besoin de jeton. |

**Gestion des jetons expirés.** Les échecs d&#39;authentification retournent **HTTP 401**, et non une erreur JSON-RPC. Le corps de la réponse dépend de la raison pour laquelle le jeton a été rejeté :

| Situation | 401 corps |
| --- | --- |
| Aucun en-tête `Authorization` ou une valeur qui n&#39;est pas un jeton correctement formé | Page d&#39;erreur de HTML (`Content-Type: text/html`) |
| Jeton correctement formé qui a expiré, est révoqué ou est inconnu | JSON (`Content-Type: application/json`), par exemple `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

Il en va de même pour les demandes de diffusion en continu : le 401 est renvoyé en tant que réponse HTTP normale, et non en tant qu’événement de flux. Basez votre logique sur le seul code d’état : sur n’importe quel 401, actualisez ou obtenez à nouveau le jeton, puis renouvelez la demande une fois. Si la nouvelle tentative renvoie également 401, arrêtez et demandez à l’élève de se reconnecter. L&#39;actualisation ne permet pas de corriger une erreur 401 causée par un en-tête manquant ou mal formé. Vérifiez donc comment l&#39;en-tête est créé. N&#39;analysez pas le corps ou ne dépendez pas de ses champs et ne vous fiez pas à la présence d&#39;un en-tête `WWW-Authenticate`.

Ne copiez pas les cookies du navigateur, les informations d’identification de la session du navigateur ou d’autres en-têtes générés par le navigateur dans une intégration A2A, n’enregistrez jamais de jetons en code dur et n’écrivez jamais de jetons dans les journaux, ni ne les placez dans des URL. Lorsqu’un élève se déconnecte ou change de compte, effacez toute carte étendue mise en cache et l’état de la conversation pour lui.

### Obtention d’un jeton d’accès d’élève {#obtain-token}

Le point d’entrée A2A utilise le flux de code d’autorisation Adobe Learning Manager OAuth 2.0 standard. Toutes les URL OAuth utilisent la même `<your-alm-domain>` que la carte de l&#39;agent. Pour plus d&#39;informations, consultez le [Manuel du développeur](https://experienceleague.adobe.com/fr/docs/learning-manager/using/integration/developer-manual).

1. **Enregistrer une application.** Un administrateur d&#39;intégration crée une application dans Adobe Learning Manager (*L&#39;administrateur d&#39;intégration → les applications → s&#39;enregistrer*) avec votre URL de redirection et les portées `learner:read` et `learner:write`. `learner:write` est nécessaire pour les actions qui modifient les données de l’élève, telles que l’enregistrement d’un parcours d’apprentissage personnalisé. Notez `client_id` et `client_secret`.
2. **Envoyer l’élève pour qu’il se connecte.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   Une fois connecté, l’élève est redirigé vers `redirect_uri` avec un `code`. Vérifiez que `state` correspond.
3. **Exchange du code pour les jetons** (côté serveur) :

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   La réponse contient `access_token`, `refresh_token` et `expires_in` (secondes). Stockez le jeton d’actualisation en toute sécurité pour cet élève.
4. **Actualiser avant ou à l&#39;expiration** (et sur tout HTTP 401 de l&#39;agent) :

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   Utilisez `expires_in` de la réponse pour planifier la prochaine actualisation au lieu de supposer une durée de vie fixe. Si l’actualisation échoue, renvoyez l’élève via une nouvelle connexion.

Gardez `client_secret` et actualisez les jetons sur votre serveur. Pour les tests rapides uniquement, un administrateur d’intégration peut générer un jeton d’élève de courte durée à partir des *ressources du développeur → des jetons d’accès pour les tests et le développement*. N’utilisez pas ces jetons en production.

## Versions de protocole (1.0 et 0.3)

Le même point de terminaison dessert les deux versions. La version est choisie par l&#39;en-tête de demande `A2A-Version` : envoyer `A2A-Version: 1.0` pour A2A 1.0 ; les demandes sans en-tête ou avec `A2A-Version: 0.3` sont traitées comme A2A 0.3. Utilisez une version cohérente dans une conversation. Les nouvelles intégrations doivent utiliser la version 1.0. La prise en charge de la version 0.3 est fournie à des fins de compatibilité et pourra être supprimée dans une version ultérieure.

| Concept | A2A 1.0 recommandé | A2A 0.3 (hérité) |
| --- | --- | --- |
| En-tête de version | `A2A-Version: 1.0` | omettre |
| Envoyer (blocage) | `SendMessage` | `message/send` |
| Envoyer (diffusion en continu) | `SendStreamingMessage` | `message/stream` |
| Obtenir/annuler une tâche | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| Rôle d’utilisateur | `"role": "ROLE_USER"` | `"role": "user"` |
| Partie de texte | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| Partie de données JSON | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| Enveloppe d’événement de flux | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| États des tâches | `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, ... | `working`, `input-required`, `completed`, ... |
| Réponse hors diffusion en continu | Tâche dans `result.task` | Tâche directement dans `result`, avec `"kind": "task"` ; les messages portent `"kind": "message"` |
| Carte d&#39;agent étendu | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| Fin de tour | Mise à jour d&#39;état dont l&#39;état est `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` ou `TASK_STATE_REJECTED` ; le flux se ferme ensuite | Mise à jour du statut avec `"final": true` |

Le reste de cette page affiche des exemples A2A 1.0 ; appliquez le mappage ci-dessus pour 0.3.

## Envoi de demandes

### Demande de diffusion en continu

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### Demande de non-diffusion en continu

Utilisez `"method": "SendMessage"` et `Accept: application/json`. L&#39;appel revient une fois le virage terminé. Les réponses prennent généralement de 5 à 30 secondes, vous devez donc définir un délai d’attente client d’au moins 120 secondes.

### Champs de demande

| Champ | Obligatoire | Notes |
| --- | --- | --- |
| `id` | Oui | ID de requête JSON-RPC. Nouvelle valeur pour chaque demande. |
| `message.messageId` | Oui | Nouvelle valeur unique pour chaque tour. |
| `message.role` | Oui | `ROLE_USER` |
| `message.parts` | Oui | Une partie de texte avec le message de l’élève, plus une partie de données JSON facultative pour les références d’objet d’apprentissage. Les autres types de pièces (fichiers, images, octets bruts) sont rejetés. |
| `message.contextId` | Non | Omettre au premier tour — l&#39;agent en crée un et le retourne. Envoyez-le lors de chaque suivi. |
| `message.taskId` | Non | Envoyez-le pour répondre à une tâche en attente d&#39;entrée (`INPUT_REQUIRED`). N&#39;envoyez jamais l&#39;ID d&#39;une tâche terminée. |
| `configuration` | Non | Configuration de requête A2A 1.0 facultative. `historyLength` limite le `history` renvoyé (`0` ne renvoie aucun). `returnImmediately: true` fait revenir `SendMessage` immédiatement avec une tâche `TASK_STATE_WORKING`, que vous interrogez ensuite avec `GetTask`. `acceptedOutputModes` est ignoré (la sortie est toujours du texte plus des parties de données JSON). Le champ 0.3 `blocking` n&#39;a aucun effet sur les demandes 1.0. |

## Conversations, tâches et états des tâches

Le travail est traité comme **tâches** (`taskId`) dans une **conversation** (`contextId`). Une conversation peut contenir de nombreuses tâches, et une tâche peut s&#39;étendre sur plusieurs tours en attendant d&#39;être saisie. Les deux ID sont renvoyés dans le premier événement d&#39;une réponse en flux continu et dans `result.task` pour une réponse sans flux continu.

| État | Signification | Ce que le client doit faire |
| --- | --- | --- |
| `TASK_STATE_WORKING` | La réponse est en cours de génération. | Continue à lire le ruisseau. |
| `TASK_STATE_COMPLETED` | Le tour est joué. | Montrez la réponse. Pour un suivi, envoyez un nouveau message avec les mêmes `contextId` et **no** `taskId`. |
| `TASK_STATE_INPUT_REQUIRED` | L’agent a demandé quelque chose à l’élève et attend (ce qui est typique dans les conversations du parcours d’apprentissage). | Affichez la question. Envoyez la réponse de l’élève avec le même `contextId` **et** le même `taskId`. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | Le tour s&#39;est terminé sans réponse. | Affichez une erreur et laissez l’élève réessayer. |
| Autres états (par exemple `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | Actuellement inutilisé par cet agent. | S’il est reçu, traitez-le comme la fin du virage et affichez une erreur. |

Les suivis qui incluent uniquement `contextId` conservent l&#39;historique des conversations, mais commencent une nouvelle tâche. `TASK_STATE_COMPLETED` est la fin d&#39;un tour, pas nécessairement la fin d&#39;une conversation à plusieurs tours.

Vous pouvez récupérer une tâche plus tard avec `GetTask` (`{"id": "<taskId>"}`), qui renvoie la tâche avec son `history` complet et son `artifacts`. Ajoutez `"historyLength": 0` si vous n&#39;avez besoin que de l&#39;état actuel : `history` est alors vide ou absent. Annuler une tâche en cours d&#39;exécution avec `CancelTask` (`{"id": "<taskId>"}`) ; elle renvoie la tâche avec `TASK_STATE_CANCELED`.

**La forme de réponse diffère selon la méthode.** `GetTask` et `CancelTask` renvoient la tâche *directement* dans `result`. `SendMessage` l&#39;enchaîne dans `result.task` :

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

Pour créer la réponse à partir d&#39;un résultat `GetTask` (par exemple après `returnImmediately: true`), reportez-vous à Lecture des réponses de non-diffusion en continu.

## Lecture des réponses en flux continu

La réponse est Événements envoyés par le serveur. Chaque événement est une ligne commençant par `data:` contenant une réponse JSON-RPC ; les événements sont séparés par une ligne vide. Les événements peuvent utiliser `\r\n` fins de ligne — gérer à la fois `\n\n` et `\r\n\r\n` comme séparateurs. Les lectures réseau peuvent diviser ou combiner des événements, de sorte que le buffer s’effectue jusqu’à ce qu’un événement complet soit arrivé, puis analyse son fichier JSON.

Dans l&#39;exemple abrégé ci-dessous, les événements longs sont enveloppés et `…` marque le contenu omis pour plus de lisibilité. Sur le câble, chaque événement est une seule ligne `data:` contenant le fichier JSON complet.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### Création du texte de la réponse

1. Chaque message `statusUpdate` comporte une petite **partie** de la réponse (quelques mots). Ajoutez les `text` pièces dans l&#39;ordre d&#39;arrivée.
2. **Ignorer le texte et les mots de cadre structurés dans les messages dont `metadata.isFullResponse` est `true`.** À la fin d&#39;un tour, l&#39;agent envoie à nouveau une copie consolidée de la réponse ; l&#39;ajout de cette copie montrerait la réponse deux fois. (La copie peut également être vide.)
3. **Toujours fusionner les artefacts `citations`, y compris ceux avec `isFullResponse: true`,** clés par numéro de marqueur. La copie consolidée répète les citations que vous possédez peut-être déjà et la fusion par clé supprime les doublons. Certaines réponses remettent des citations *uniquement* dans la copie consolidée. Si vous l&#39;ignorez, vous les perdrez. Voir [Citations](#structured).
4. Certaines mises à jour d&#39;état ont un `message` vide — ignorez-les.
5. Les parties de données avec `"type": "reasoning"` sont des notes de progression sur l&#39;activité de l&#39;agent. Affichez `text` comme indicateur de progression ou ignorez-les ; ils ne font pas partie de la réponse. Exemple : `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`. `reasoningType` est fourni à titre d&#39;information et de nouvelles valeurs peuvent apparaître.
6. Le virage se termine par une mise à jour d&#39;état dans l&#39;un des états de fin de virage répertoriés dans les versions de protocole ; le flux se ferme ensuite.

## Lecture des réponses de non-diffusion

`SendMessage` renvoie `result.task` une fois le tour terminé (abrégé ; les champs tels que `messageId` et `artifactId` sont omis et `…` marque un contenu omis) :

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

La réponse est **pas** dans `status.message`. Générez-le de la même manière que pour la diffusion en continu : joignez les parties `text` des entrées `ROLE_AGENT` dans `history` dans l&#39;ordre, en ignorant les entrées avec `metadata.isFullResponse: true` et les entrées vides (`history` peut contenir des objets `{}` nus sans `role` ou `parts`). Lire les citations de l&#39;artefact **toutes les** `citations`, en les fusionnant par numéro de citation. Dans les réponses sans diffusion en continu, les artefacts de citation contiennent généralement tous `isFullResponse: true`. Par conséquent, **ne les ignorez pas**, sinon la réponse n&#39;aura pas de sources.

**Tâches à tours multiples.** Lorsque vous répondez à une tâche en attente d&#39;entrée (même `taskId`), le `history` retourné contient toujours les messages de l&#39;agent des tours précédents de cette tâche. Les messages propres à l’élève ne sont pas inclus. Pour afficher uniquement la nouvelle réponse, rappelez-vous combien d&#39;entrées `history` la réponse précédente pour cette tâche avait, et ne traitez que les entrées situées après cette position.

## Citations et données structurées

### Citations

Le texte de la réponse contient des marqueurs tels que `[^1]` ou `[^8][^9]`. Chaque marqueur est résolu par un artefact nommé `citations`. Sa partie de données mappe le numéro de marqueur à un **tableau** de sources (un marqueur peut faire référence à plusieurs sources). Lors de la diffusion en continu, une citation apparaît généralement deux fois : une fois en tant que réponse en flux continu et une fois de plus dans la copie consolidée (`isFullResponse: true`). Dans les réponses sans diffusion en continu, elle peut apparaître *uniquement* dans la copie consolidée. Traitez toujours chaque artefact `citations` indépendamment de `isFullResponse`, en fonction du numéro de marqueur. Les doublons sont donc réduits et rien n&#39;est perdu.

Les champs sources dépendent de ce sur quoi la réponse est basée :

| Type de réponse | Champs sources | Affichage |
| --- | --- | --- |
| Contenu du catalogue (cours, programmes d’apprentissage, certifications, assistances à la tâche) | `lo_id`, `lo_type`, `lo_name` | Afficher `lo_name`. Pour plus de détails, appelez `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` (par exemple `course:1234567`). Notez que `lo_id` est une chaîne numérique (par exemple `"1234567"`), tandis que les références d&#39;entité utilisent la forme préfixée. |
| Conseils pratiques (Experience League) | `document_name`, `document_url`, `url`, `document_id` | Afficher `document_name` ; lien vers `document_url` (secours `url`). L&#39;un ou l&#39;autre peut être `null` — afficher le nom sans lien. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

Les parties de données de citation peuvent ou non porter `"mediaType": "application/json"` ; identifiez-les par le nom de l&#39;artefact `citations`, et non par `mediaType`. Traitez tous les autres champs d’une citation comme internes et ne les affichez pas.

### Cadres structurés

Outre le texte et les citations, l’agent peut envoyer des cadres structurés sous forme de parties de données JSON dans un message d’état ou sous forme d’artefacts nommés. Effectuez l&#39;envoi sur l&#39;artefact `name` ou sur `data.type` et conservez le texte et les mots de cadre dans l&#39;ordre dans lequel ils arrivent. Ignorez les types non reconnus. Les mots de cadre sont également répétés dans la copie `isFullResponse: true` consolidée à la fin d&#39;un tour ; ignorer cette copie, comme pour le texte, évite de les afficher deux fois. (Les citations sont l’exception, voir ci-dessus.)

| Type | Où | Objectif |
| --- | --- | --- |
| `citations` | nom de l’artefact | Sources des marqueurs de réponses (ci-dessus) |
| `reasoning` | partie de données dans le message d&#39;état | Notes de progression (facultatif à afficher) : `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | partie de données dans le message d&#39;état | Rubriques proposées pour un parcours d’apprentissage, que l’élève doit confirmer ou modifier |
| `LEARNING_PATH` | partie de données dans le message d&#39;état | Le parcours d’apprentissage généré |
| `PERSONALIZED_PATH_SAVED` | partie de données dans le message d&#39;état | Confirmation de l’enregistrement d’un chemin |

## Poser des questions sur un objet d’apprentissage spécifique

Pour résumer, interroger ou comparer des objets d’apprentissage spécifiques, identifiez-les d’abord avec l’API de recherche Adobe Learning Manager, puis référencez-les dans le message avec les balises d’emplacement `{1}`, `{2}`, ... et une partie de données JSON qui définit chaque balise d’emplacement.

### &#x200B;1. Recherche de l’objet d’apprentissage

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

Seul `query` est requis et `include=model.instances` est nécessaire pour obtenir `instanceId`. Les autres paramètres sont des paramètres suggérés pour un sélecteur orienté vers l&#39;élève : `filter.loTypes`/`filter.snippetTypes` restreignent les résultats aux types d&#39;objets d&#39;apprentissage pris en charge et à leurs noms, `autoCompleteMode` et `matchType=phrase` ajustent la correspondance pour le type anticipé, et `persistSearchHistory=false` conserve ces recherches hors de l&#39;historique de recherche de l&#39;élève.

| Champ d’entité | Choisir dans la réponse de recherche | Exemple |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` (secours `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Introduction à l’analyse des données |
| `instanceId` | Recherchez l&#39;entrée `included[]` avec `type: "learningObject"` et le même `id` que `loId`. Ses valeurs `relationships.instances.data[].id` identifient ses instances. Recherchez ces ID parmi les entrées `included[]` avec `type: "learningObjectInstance"` et préférez celle avec `isDefault: true` et `state: "Active"`. Recommandé mais facultatif : s&#39;il n&#39;existe pas d&#39;instance active par défaut, utilisez une instance active ou omettez `instanceId` ; l&#39;agent répond toujours à partir de l&#39;objet d&#39;apprentissage. | `course:1234567_7654321` |

### &#x200B;2. Référencez-le dans le message

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

Chaque espace réservé du texte doit avoir une clé correspondante dans `entities`. Autres exemples : « Quels sont les prérequis pour {1} ? », « Qu&#39;est-ce que j&#39;apprendrai après avoir terminé {1} ? », « Expliquez le sujet de {1}. », « Créez un plan de révision basé sur {1}. »

### &#x200B;3. Comparer deux objets d’apprentissage

Utilisez une clé par objet d’apprentissage dans la même partie de données :

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## Conversations personnalisées sur le parcours d’apprentissage

Commencez par un message normal tel que « Créer un parcours d’apprentissage personnalisé pour m’aider à devenir ingénieur en données ». Aucun paramètre spécial n&#39;est nécessaire. La conversation se déroule ensuite en plusieurs tours :

1. **Découverte des objectifs** : l’agent pose des questions sur le rôle, l’objectif, le calendrier, l’heure hebdomadaire et l’expérience antérieure de l’élève. Le tour se termine dans `INPUT_REQUIRED`.
2. **Confirmation de rubrique** : l’agent envoie un `TOPIC_TREE_CARD` ; l’élève le confirme ou demande des modifications.
3. **Vérification de compétence** : l’élève peut répondre à un court quiz, décrire une expérience antérieure ou ignorer.
4. **Révision du chemin** : l&#39;agent envoie un `LEARNING_PATH`, généralement entre un texte d&#39;introduction et une invite d&#39;enregistrement/d&#39;ajustement. L’élève peut poser des questions, ajouter/supprimer/remplacer/réorganiser des cours ou modifier l’objectif.
5. **Enregistrer** — « Enregistrer ce parcours d’apprentissage ». renvoie `PERSONALIZED_PATH_SAVED`. Si l&#39;enregistrement échoue (aucun contenu utilisable, limite de chemin d&#39;accès enregistré atteinte, service indisponible), l&#39;agent explique pourquoi dans le texte : affichez-le.

Pour chaque réponse de l&#39;élève : envoyez-la au même point de terminaison, réutilisez le `contextId` (et le `taskId` tant que l&#39;état est `INPUT_REQUIRED`), utilisez de nouvelles valeurs `id`/`messageId` et transférez les mots de l&#39;élève sans les réécrire.

L&#39;élève type répond au cours de la conversation : « Je suis actuellement ingénieur logiciel et je peux passer cinq heures par semaine. », « Je connais déjà le Python et le SQL de base. », « Ces sujets sont corrects. Continuer. », « Remplacez le deuxième cours par un cours axé sur Apache Spark. », « Enregistrez ce parcours d’apprentissage. »

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

Les cours en dehors du catalogue peuvent avoir un `null` `courseID` et inclure `externalUrl`, `externalProvider` et `channel`.

## Diagnostics : `respondingEntity`

Les messages et les artefacts de l&#39;agent portent `metadata.respondingEntity`, un tableau nommant la capacité interne qui a produit la réponse. Il est utile dans les tests d&#39;intégration et la télémétrie pour confirmer qu&#39;une question a été acheminée comme prévu.

| Valeur affichée | Requête type |
| --- | --- |
| `yukonGenAiAgent` (les artefacts de citation peuvent afficher `yukon_genai_agent`) | Questions sur le contenu d&#39;apprentissage ; recherche de cours, de certifications, de plans d&#39;apprentissage ou d&#39;assistances à la tâche par sujet, compétence ou rôle ; synthèse ou comparaison d&#39;objets d&#39;apprentissage ; questions envoyées avec `entities` |
| `knowledgeAgent` | Questions pratiques sur l’utilisation de Adobe Learning Manager |
| `plpAgent` | Conversations sur le parcours d’apprentissage |
| `orchestratoragent` | Salutations et questions générales « que pouvez-vous faire » auxquelles on a répondu directement |

Considérez-le uniquement comme un diagnostic : les valeurs peuvent changer et leur orthographe peut varier entre les événements dans la même réponse (par exemple `yukonGenAiAgent` sur les messages mais `yukon_genai_agent` sur les artefacts de citation, ou `knowledgeAgent` et `knowledgeagent`), alors normalisez-le avant de le comparer (minuscules et supprimez `_`). Elle peut être absente (ne rejetez pas une réponse par ailleurs valide pour cette raison), et ne doit jamais être utilisée pour l&#39;autorisation ou pour acheminer des demandes du côté du client.

## Erreurs {#errors}

Les erreurs de protocole sont renvoyées en tant qu&#39;objet JSON-RPC `error` avec **HTTP 200**. Lorsque `error.data` contient une entrée `google.rpc.ErrorInfo`, son `reason` est un code stable et lisible par la machine. Préférez-le au texte du message.

Cela s&#39;applique également à `SendStreamingMessage` : si la demande est rejetée (par exemple, des paramètres non valides ou un message envoyé à une tâche terminée), la réponse est une erreur JSON-RPC unique avec `Content-Type: application/json`, et non un flux d&#39;événements. Vérifiez la réponse `Content-Type` avant de l&#39;analyser en tant qu&#39;événements envoyés par le serveur.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| Code | Cause | Lorsqu&#39;un |
| --- | --- | --- |
| HTTP 401 | — | Jeton manquant, mal formé, expiré ou inconnu. Le corps est HTML pour un jeton manquant ou mal formé et JSON pour un jeton expiré ou inconnu (voir [Authentification](#auth)). Utiliser le code d’état uniquement : vérifiez que l’en-tête est présent et correctement formé, actualisez le jeton et réessayez une fois ; s’il échoue à nouveau, demandez à l’élève de se connecter. |
| HTTP 429 | — | Trop de demandes. Si un en-tête `Retry-After` est présent, patientez jusque-là ; sinon, reculez de manière exponentielle. N’essayez pas à nouveau en boucle fermée. |
| `-32601` | — | Nom de méthode inconnu (vérifiez les noms de méthode pour votre version de protocole). |
| `-32602` | `INVALID_PARAMS` | Demande non valide, par exemple `message` manquant. Les détails du champ se trouvent dans `error.data`. |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` pour une tâche inconnue. |
| `-32002` | `TASK_NOT_CANCELABLE` | Annulation d&#39;une tâche déjà terminée. |
| `-32004` | `UNSUPPORTED_OPERATION` | Envoi d’un message à une tâche terminée (par exemple, réutilisation de `taskId` d’un tour terminé). Envoyez le suivi uniquement avec `contextId`. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | Type de pièce non pris en charge, par exemple un fichier ou une partie image. |
| `-32009` | `VERSION_NOT_SUPPORTED` | En-tête `A2A-Version` défini sur une version autre que `1.0` ou `0.3`, ou sur une méthode 1.0 uniquement (telle que `GetExtendedAgentCard`) appelée 0.3. |

Les codes ci-dessus s’appliquent aux demandes A2A 1.0. Les demandes A2A 0.3 peuvent recevoir un `-32603` générique pour certains de ces cas (par exemple, l&#39;annulation d&#39;une tâche terminée).

Si l’agent lui-même ne peut pas répondre (par exemple, un service dépendant est temporairement indisponible), il répond généralement par un message explicatif plutôt que par une erreur ; affichez-le à l’élève.

## Limites et fonctionnalités non prises en charge

| Rubrique | Détails |
| --- | --- |
| Limitation de débit | Les demandes sont limitées par tarif par élève. Les limites exactes ne sont pas publiées et peuvent changer. Concevez pour un seul élève interactif (une demande à la fois, en attente de chaque réponse) et gérez HTTP 429 comme décrit dans [Erreurs](#errors). |
| Temps de réponse | En général, 5 à 30 secondes ; les étapes du parcours d’apprentissage peuvent prendre plus de temps. Utilisez un délai d’expiration client d’au moins 120 secondes. |
| Entrée | Texte et parties de données JSON pour les références d’objets d’apprentissage. Les parties de fichier, d’image et d’octets bruts ne sont pas prises en charge. |
| Transport | JSON-RPC sur HTTPS uniquement. Les liaisons REST et gRPC ne sont pas proposées. |
| Notifications push | Non pris en charge. Utilisez la diffusion en continu ou `GetTask` pour vérifier une tâche ultérieurement. |
| Portée | Cas d’utilisation de l’élève uniquement. Les conseils pratiques couvrent l’utilisation de Adobe Learning Manager en tant qu’élève, et non en tant qu’administrateur, auteur ou responsable de tâches. |

## Protocole et références techniques

| Capacité | Détails |
| --- | --- |
| Agent public | `almLearnerAssistant` |
| Versions de protocole | A2A 1.0 (current, `A2A-Version: 1.0`). Les anciens appels de style 0.3 sont également acceptés pour la compatibilité avec les anciens clients A2A. |
| Transport | JSON-RPC 2.0 sur HTTPS |
| Méthodes (1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| Streaming | Pris en charge via `SendStreamingMessage` (1.0) ou `message/stream` (0.3) : les réponses sont envoyées de manière incrémentielle au fur et à mesure de leur génération |
| Format d’entrée | `text/plain`, `application/json` |
| Format de sortie | `text/plain`, avec des données structurées dans des parties de données et des artefacts JSON |
| Authentification | Jeton d’accès OAuth Adobe Learning Manager (`Authorization: oauth <token>`) |
| Fournisseur | Adobe |

## Liste de contrôle de mise en œuvre client

1. Récupérez `/.well-known/agent-card.json` et utilisez le point de terminaison dans `supportedInterfaces` pour votre version de protocole ; ne codez pas en dur. Une fois connecté, appelez `GetExtendedAgentCard` pour voir les fonctionnalités activées pour le compte de l’élève.
2. Envoyer `Authorization: oauth <token>` ; sur HTTP 401, actualisez le jeton et réessayez une fois, puis demandez à l’élève de se connecter. N’enregistrez jamais de jetons de code dur ou de journal, ne placez jamais ces derniers dans des URL et ne copiez jamais les cookies du navigateur.
3. Envoyez `A2A-Version: 1.0` et utilisez des noms de méthode et un format de message 1.0 (ou 0.3 de manière cohérente).
4. Générez un nouveau `id` et un nouveau `messageId` pour chaque demande.
5. Omettez `contextId` lors du premier tour ; réutilisez celui retourné pour les suivis. Ajoutez `taskId` uniquement lors de la réponse à `INPUT_REQUIRED`.
6. Analysez chaque événement SSE `data:` indépendamment ; acceptez `\r\n` fins de ligne.
7. Ajoutez des éléments de texte de réponse dans l&#39;ordre et ignorez le texte et les cadres avec `isFullResponse: true`.
8. Résolvez `[^n]` marqueurs via **tous les** artefacts `citations` (y compris `isFullResponse: true`), en les indexant par numéro de marqueur ; prenez en charge les citations d’objets d’apprentissage et de documents.
9. Utilisez un jeton d’accès d’élève de votre application OAuth, actualisez-le avec le jeton d’actualisation et traitez-le comme opaque (pas comme JWT).
10. Lire la tâche de `result.task` pour `SendMessage`, mais directement de `result` pour `GetTask`/`CancelTask`.
11. Envoyer des cadres structurés par nom d&#39;artefact ou `data.type` ; conserver leur ordre ; ignorer les types inconnus.
12. Considérez `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` et `TASK_STATE_REJECTED` comme la fin d&#39;un tour (0.3: `"final": true`).
13. Gérer les erreurs par ErrorInfo `reason` lorsqu&#39;il est présent, sinon par `error.code` ; désactiver sur HTTP 429 ; utiliser un délai d&#39;expiration d&#39;au moins 120 secondes.
14. Transférez les mots de l’élève sans les modifier ; n’ajoutez pas d’instructions de routage ou de routage côté client.
15. Utilisez `respondingEntity` uniquement à des fins de diagnostic.

## Clients basés sur navigateur

Le point de terminaison A2A ne prend pas en charge les demandes d’origine croisée (CORS) provenant de pages Web. Appelez-le à partir de votre serveur ou d’un autre composant principal et conservez les jetons d’accès côté serveur plutôt que dans le code du navigateur.

Pour toute question concernant votre intégration, contactez l’équipe chargée de votre compte Adobe Learning Manager.
