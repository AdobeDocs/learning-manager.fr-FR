---
description: Explique comment les administrateurs peuvent publier des pages d'apprentissage et des catalogues publics pour les visiteurs anonymes, y compris les fonctionnalités principales, les widgets pris en charge, les conditions préalables (Connecteur d'accès aux données de formation), les limitations et des conseils pour la configuration, l'évolutivité et la migration à partir de la page d'accueil héritée sans connexion.
jcr-language: en_us
title: Configuration et gestion des pages non connectées
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2946'
ht-degree: 4%
---

# Formation hors connexion dans Adobe Learning Manager

L’expérience hors connexion dans Adobe Learning Manager permet aux organisations de rendre leur contenu de formation et leurs pages de portail accessibles aux visiteurs sans qu’ils aient à se connecter. Cela aide les organisations à atteindre des publics externes, à promouvoir des programmes de formation et à fournir aux apprenants potentiels, aux clients et aux partenaires un accès à des ressources d&#39;apprentissage accessibles au public.

Les administrateurs peuvent créer et personnaliser des pages destinées au public via une interface de glisser-déposer. Ils peuvent présenter des cours, des parcours d’apprentissage, des catégories et du contenu promotionnel à l’aide des widgets pris en charge. Les options de marque et de localisation aident les organisations à adapter l’expérience d’apprentissage à l’identité de leur marque et aux exigences de leur public.

Les visiteurs peuvent parcourir les catalogues publics, rechercher et filtrer du contenu d’apprentissage et afficher des pages de présentation pour les cours, les parcours d’apprentissage et les certifications.

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

La page Catalogue public sous Paramètres permet aux administrateurs de sélectionner les catalogues accessibles au public et de gérer la façon dont les moteurs de recherche et les assistants IA découvrent les pages d&#39;apprentissage publiques. Les administrateurs peuvent également configurer les métadonnées de page et la livraison de données pour des expériences d’apprentissage personnalisées ou sans tête.

>[!NOTE]
>
> Les fonctionnalités du catalogue public sous les paramètres de l’administrateur remplacent le connecteur d’accès aux données de formation (TDA) précédemment disponible dans l’administrateur de l’intégration. Pour les clients existants, les configurations sont conservées et les catalogues précédemment activés sont automatiquement sélectionnés dans les paramètres du catalogue public.

## Cas d’utilisation réels de l’expérience hors connexion

- **Marketing et sensibilisation** : les organisations peuvent promouvoir leurs programmes de formation auprès de publics externes, tels que les clients potentiels, les partenaires ou les candidats à un emploi, en rendant les catalogues de cours et les détails du programme accessibles au public.
- **Portails de formation d’entreprise** : les entreprises peuvent fournir un portail public pour les informations de conformité ou d’intégration, ce qui permet aux nouveaux embauchés ou sous-traitants de voir quelle formation est disponible avant de recevoir des informations d’identification.
- **Pages de destination des événements ou des campagnes** : les organisations qui mènent des campagnes d’apprentissage ou des événements peuvent créer des pages publiques dédiées pour mettre en évidence les cours, calendriers ou ressources en vedette, ce qui augmente la visibilité et l’engagement.
- **Découvrabilité de la recherche et de l’IA** : rendez les pages d’apprentissage publiques détectables par les moteurs de recherche et les assistants d’IA pris en charge.
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## Concepts clés de l’expérience hors connexion

L’expérience hors connexion vous permet de présenter publiquement le contenu d’apprentissage et les pages du portail, permettant ainsi aux visiteurs de parcourir le site sans se connecter.

- **Configurer le catalogue public :** Activez le catalogue public à partir de **Paramètres > Catalogue public** et sélectionnez les catalogues que vous souhaitez rendre accessibles au public.
- **Personnaliser les pages accessibles au public :** créez des pages et des menus, ajoutez des widgets pris en charge, configurez l&#39;image de marque et la localisation, et prévisualisez les expériences de connexion et hors connexion. La visibilité du widget s’adapte en fonction du statut de connexion du visiteur.
- **Activer la découverte de contenu d&#39;apprentissage :** permet aux visiteurs de parcourir les catalogues publics, de rechercher et de filtrer le contenu d&#39;apprentissage et d&#39;afficher des pages de présentation pour les cours, les parcours d&#39;apprentissage et les certifications sans se connecter.
- **Configurer la recherche et la découvrabilité de l&#39;IA :** contrôlez la façon dont les moteurs de recherche et les assistants d&#39;IA découvrent les pages d&#39;apprentissage publiques. Configurez les métadonnées des objets d’apprentissage individuels et par défaut pour prendre en charge la découvrabilité.
- **Configurer la remise des données :** gérez les domaines et points de terminaison de service autorisés pour des expériences d’apprentissage personnalisées ou sans interface utilisateur. <!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## Expérience hors connexion dans ALM natif

### Conditions préalables pour l’expérience hors connexion

Avant de configurer l’expérience hors connexion dans Adobe Learning Manager, vérifiez les points suivants :

- Vous disposez d’un accès administrateur à Adobe Learning Manager.
- Les catalogues que vous souhaitez rendre accessibles aux visiteurs non connectés sont configurés en tant que catalogues publics.
- Votre compte Adobe Learning Manager est configuré avec un domaine personnalisé si vous souhaitez activer la découvrabilité publique par le biais des moteurs de recherche et des assistants IA.

### Ce que les visiteurs peuvent faire sans se connecter

Selon la configuration du catalogue public, les visiteurs peuvent :

- Parcourir les catalogues publics et filtrer les objets d’apprentissage disponibles.
- Recherchez du contenu d’apprentissage accessible au public.
- Affichez les pages de présentation pour les cours, les parcours d’apprentissage et les certifications.
- Explorez le contenu promotionnel, les bannières et les widgets pris en charge sur les pages publiques.
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- Les visiteurs doivent se connecter pour s&#39;inscrire aux objets d&#39;apprentissage ou accéder aux fonctionnalités qui nécessitent un utilisateur authentifié.

### Éléments non disponibles sans connexion

Sur un site non connecté, les visiteurs ne peuvent pas accéder aux fonctionnalités ou au contenu qui nécessitent l’authentification de l’utilisateur. Ils ne peuvent pas s’inscrire à des formations, commencer ou suivre des cours, ni accéder à des widgets personnalisés tels que Mon apprentissage, Calendrier, Conformité, Tableau des scores ou Apprentissage par les réseaux sociaux. Ces widgets dépendent de données spécifiques à l’utilisateur et ne sont disponibles qu’après la connexion.

### Widgets pris en charge en mode hors connexion

En mode non connecté, seuls les widgets qui ne nécessitent pas de données spécifiques à l’utilisateur sont pris en charge. Il s’agit notamment :

- le widget Catégories, qui affiche les catégories de formation disponibles.
- Widget Cours et parcours, qui affiche les cours et parcours d’apprentissage du catalogue public.
- Zone de contenu, pour ajouter du texte statique, des images ou du contenu promotionnel.
- widget de HTML, pour l’incorporation de contenu de HTML personnalisé.
- Widget Iframe, pour afficher des sites externes, des vidéos ou des outils dans la page.
- Les widgets qui nécessitent un contexte utilisateur, tels que Mon apprentissage, Calendrier, Conformité, Tableau des scores et Apprentissage par les réseaux sociaux, ne sont pas disponibles en mode non connecté.

Les widgets qui nécessitent un contexte utilisateur, tels que Mon apprentissage, Calendrier, Conformité, Tableau des scores et Apprentissage par les réseaux sociaux, ne sont pas disponibles en mode non connecté.

### Lancer les options de la page d’accueil

Sur la page d&#39;accueil de Adobe Learning Manager, sélectionnez **Identité visuelle**. Ensuite, dans le volet de gauche, sélectionnez Page d’accueil non connectée.

![options de page d’accueil](assets/non-logged-in-homepage.png)

*Sélectionnez l&#39;option Page d&#39;accueil non connectée*

### Ajouter une bannière

Ajoutez une bannière pour n’importe quelle annonce marketing ou présentez le sujet tendance du jour. Sélectionnez **Ajouter une bannière**.

![bannière](assets/add-banner-image.png)

*Ajouter une bannière*

Accédez à l’emplacement de l’image à utiliser comme bannière. Fournissez ensuite un lien sous forme de bouton d’action sur l’image de bannière.

### Ajouter des catégories

Ce composant peut être utilisé pour filtrer le catalogue par balises, compétences et catalogue. Cette section contient un en-tête et une description pour chaque catégorie. Après avoir cliqué, l’utilisateur est redirigé vers la page du catalogue avec les filtres appliqués.

Sélectionnez **[!UICONTROL Ajouter une catégorie]**. Saisissez ensuite les détails de la catégorie.

![ajouter une catégorie](assets/add-category.png)

*Ajouter les catégories*

Enregistrez la catégorie. La catégorie est ajoutée à la section.

### Ajouter un catalogue

Ajoutez un catalogue pour les utilisateurs non connectés afin qu’ils puissent parcourir toutes les formations sur la plateforme.

![ajouter un catalogue](assets/add-catalog.png)

*Ajouter un catalogue*

Toutes les formations exportées seront présentes.

## Activation du catalogue public dans Adobe Learning Manager {#activate-public-catalog}

Les paramètres du **catalogue public** remplacent le connecteur TDA précédemment disponible dans l&#39;**administrateur d&#39;intégration**, qui était nécessaire pour rendre le contenu d&#39;apprentissage accessible aux visiteurs non connectés. Vous pouvez désormais gérer l&#39;accès public au contenu d&#39;apprentissage directement à partir de **Paramètres** > **Catalogue public** sans configurer de connecteur séparé.

>[!NOTE]
>
> Depuis la version de décembre 2026, le connecteur TDA n&#39;est plus disponible dans **l&#39;administrateur d&#39;intégration**. Pour les clients existants, les configurations sont conservées et les catalogues précédemment activés sont automatiquement sélectionnés dans les paramètres **Catalogue public**.

Avant l&#39;activation, la page **Catalogue public** affiche une bannière avec un bouton **Activer le catalogue public**. Les paramètres sous la bannière restent indisponibles jusqu’à ce que vous activiez le catalogue public. Une fois activé, vous pouvez configurer l&#39;accès au catalogue, la recherche et la découvrabilité de l&#39;IA <!--content playback -->, les métadonnées de la page de présentation et la remise des données.

Pour activer le **catalogue public** :

1. Connectez-vous à Adobe Learning Manager en tant qu&#39;**administrateur**.

2. Sélectionnez **Paramètres** dans le volet de navigation de gauche.

   ![Navigation dans les paramètres de l&#39;administrateur](./assets/administrator-settings-navigation.png)

3. Sélectionnez **Catalogue public**.

   La page **Catalogue public** s&#39;ouvre.

   ![Page des paramètres du catalogue public](./assets/public-catalog-settings-page.png)

4. Sélectionnez **Activer le catalogue public**.

   La fenêtre contextuelle **Activer le catalogue public** s&#39;affiche.

   >[!NOTE]
   > 
   > L’activation du catalogue public pour un compte est irréversible.

   ![Activer la confirmation du catalogue public](./assets/activate-public-catalog-confirmation.png)

5. Sélectionnez **Continuer**.

   Un message de confirmation s&#39;affiche indiquant que le **catalogue public** a été activé. Vous pouvez désormais configurer les paramètres du **catalogue public**.

   ![Activation du catalogue public réussie](./assets/public-catalog-activation-success.png)

La page **Catalogue public** affiche également les paramètres de connecteur **Accès aux données de formation (TDA)** précédemment disponibles dans l&#39;**administrateur d&#39;intégration**, y compris les domaines et les URL de service autorisés dans la section **Remise des données**. Voir [Remise des données](#update-training-data-access-integrations-for-public-catalog) pour plus d&#39;informations.

## Sélectionner des catalogues accessibles au public

Choisissez les catalogues que les visiteurs peuvent parcourir. Seuls les objets d&#39;apprentissage de ces catalogues apparaissent publiquement et sont disponibles pour les moteurs de recherche et les assistants IA. Seuls les catalogues activés sont éligibles pour les expériences hors connexion.

Pour activer l’accès au catalogue :

1. Sélectionnez **Modifier les catalogues** dans **Accès au catalogue**.

   La boîte de dialogue **Sélectionner les catalogues publics** s&#39;affiche.

   ![Boîte de dialogue Sélectionner les catalogues publics](./assets/select-public-catalogs-dialog.png)

2. Utilisez les options suivantes pour sélectionner les catalogues que vous souhaitez rendre publics :

   | Option | Description |
   | --- | --- |
   | Rechercher dans les catalogues | Rechercher un catalogue spécifique par nom. |
   | Rendre tous les catalogues publics | Rendre tous les catalogues activés publics. Tous les catalogues ajoutés ou activés ultérieurement sont automatiquement rendus publics. |
   | Tout sélectionner | Sélectionnez tous les catalogues actuellement répertoriés dans la boîte de dialogue. |
   | Sélectionner des catalogues individuels | Cochez les cases en regard des catalogues que vous souhaitez rendre publics. <br> **Remarque** : pour les nouveaux comptes, tous les catalogues sont désélectionnés par défaut. Pour les comptes existants, les catalogues précédemment activés sont sélectionnés automatiquement. |

3. Sélectionnez **Appliquer**.

   Les objets d&#39;apprentissage des catalogues sélectionnés apparaissent sur le site public.

   ![Résumé de la sélection du catalogue public](./assets/public-catalog-selection-summary.png)

4. Sélectionnez **Enregistrer**.

## Configuration de la découverte de cours publics

Les paramètres de recherche et de découverte de l’IA s’appliquent aux académies hébergées par Adobe Learning Manager également appelées académies natives et nécessitent un domaine personnalisé. Les académies sans tête gèrent le rendu et l’analyse horizontale sur leur propre front-end et utilisent les métadonnées fournies par Adobe Learning Manager via l’API publique.

Adobe Learning Manager peut rendre vos pages de cours publics pour les cours, les parcours d’apprentissage et les certifications détectables par les moteurs de recherche et les assistants IA. En tant qu&#39;administrateur, vous choisissez quels analyseurs de liens peuvent accéder à vos pages publiques et quels titres et descriptions ils affichent.

### À propos de la découverte de cours publics

Les moteurs de recherche et les assistants d’IA utilisent des programmes automatisés, appelés robots d’indexation, pour lire les pages web. Adobe Learning Manager vous permet d’autoriser ou de bloquer deux groupes d’analyseurs de liens pour les catalogues que vous avez rendus publics. Pour chaque cours public, Adobe Learning Manager génère un méta-titre à partir du titre du cours, une méta-description à partir de la brève description et des données structurées.

Lors de la visite d’un analyseur de liens, Adobe Learning Manager affiche une version prérendue de la page qui inclut le titre, la description, les détails du cours et la liste des modules. Adobe Learning Manager génère également un plan de site et un fichier robots.txt pour chaque académie, en fonction de vos paramètres. Le plan du site répertorie uniquement les cours des catalogues sélectionnés et utilise des URL lisibles qui incluent le titre du cours.

Les analyseurs de liens voient uniquement ce qu’un visiteur peut voir sans se connecter. L&#39;autorisation d&#39;un robot ne garantit pas qu&#39;un moteur de recherche ou un assistant d&#39;IA indexe, classe ou cite vos pages.

>[!NOTE]
> 
> Lorsque la **découvrabilité publique** est activée, les analyseurs de liens IA peuvent lire les métadonnées du cours telles que le titre, la description, l&#39;ID du cours, le type d&#39;apprentissage, la durée, les compétences et les informations d&#39;achèvement. Les analyseurs ne reçoivent pas le contenu du module.

Pour permettre la découvrabilité publique :

1. Activez la **découvrabilité publique**.

   Les options **Analyseurs de liens autorisés** et **Métadonnées de page par défaut** s&#39;affichent.

   >[!NOTE]
   > 
   > Vous ne pouvez activer la visibilité publique que pour les comptes dotés d’un domaine personnalisé.

   ![Paramètres de découvrabilité publique](./assets/public-discoverability-settings.png)

2. Sélectionnez un ou les deux types d&#39;analyseurs de liens parmi les **analyseurs de liens autorisés** :

   1. **Analyseurs de liens de recherche** : permet aux moteurs de recherche tels que Googlebot, Bingbot et autres analyseurs de liens de recherche de découvrir des pages de cours publics.

   2. **Analyseurs de liens IA** : permet aux assistants IA tels que OAI-SearchBot, Claude-SearchBot, PerplexityBot et d&#39;autres de découvrir et de référencer des cours publics.

   >[!NOTE]
   > 
   > Adobe Learning Manager met à jour le fichier **robots.txt** en fonction de la sélection de votre robot. Lorsque la **découvrabilité publique** est désactivée, les pages publiques restent accessibles par le biais de liens directs, mais les analyseurs de liens régis par ces paramètres ne peuvent pas y accéder.

3. Saisissez les informations suivantes dans les **métadonnées de page par défaut** :

   1. **Méta-titre** : saisissez le titre qui apparaît comme titre dans les résultats de recherche. Vous pouvez saisir jusqu’à 60 caractères.

   2. **Méta-description** : entrez la description qui apparaît sous le titre dans les résultats de recherche. Vous pouvez saisir jusqu’à 160 caractères.

      Adobe Learning Manager utilise ces métadonnées pour les pages de catalogue et de recherche, ainsi que pour les objets d&#39;apprentissage sans métadonnées générées ou spécifiées par l&#39;auteur.

4. Sélectionnez **Enregistrer**.

### Contrôler les métadonnées des objets d’apprentissage individuels

La section **Métadonnées de la page de présentation** vous permet de configurer des métadonnées, telles que les méta-titres et les méta-descriptions, pour des objets d&#39;apprentissage individuels. Vous pouvez choisir que Adobe Learning Manager génère automatiquement des métadonnées ou autoriser les auteurs à fournir des métadonnées pour chaque cours, parcours d’apprentissage et certification.

Pour configurer les métadonnées de la page Présentation :

1. Si la découvrabilité publique est activée, activez les **métadonnées par objet d&#39;apprentissage** pour utiliser des métadonnées individuelles pour les cours, les parcours d&#39;apprentissage et les certifications. Si cette option est désactivée, toutes les pages de présentation utilisent les métadonnées de page par défaut.

   **Remarque :** Adobe Learning Manager génère automatiquement des données structurées (JSON-LD) quel que soit le paramètre de métadonnées. Les métadonnées sont disponibles via des API publiques pour les académies hébergées par l’Adobe et sans tête.

   ![Paramètres de métadonnées de la page de présentation](./assets/overview-page-metadata-settings.png)

2. Sélectionnez l’une des options suivantes :

   | **Option** | **Description** |
   |----|----|
   | **Génération automatique pour chaque objet d’apprentissage** | Learning Manager écrit les métadonnées de chaque cours, parcours d’apprentissage et certification à partir de son contenu. |
   | **Les auteurs remplissent chaque objet d’apprentissage** | Les auteurs écrivent le méta-titre et la méta-description. |

   >[!NOTE]
   > 
   > Adobe Learning Manager génère automatiquement des données structurées (JSON-LD), que les métadonnées de page soient générées automatiquement ou saisies manuellement par l’auteur. Cela ajoute le JSON-LD à la section d&#39;en-tête de HTML de la page pour aider les moteurs de recherche et d&#39;autres analyseurs de liens à comprendre le contenu et la structure des pages d&#39;apprentissage publiques.
   >
   > Les auteurs peuvent fournir des métadonnées, telles que le titre et la description des métadonnées, lorsque l’administrateur active l’option, mais ils n’ont pas besoin de créer JSON-LD manuellement.

3. Sélectionnez **Enregistrer**.

   >[!NOTE]
   > 
   > Les modifications apportées au titre du cours, à la description du cours, au méta-titre ou à la méta-description apparaissent sur le site hors connexion en 10 à 15 minutes environ.

## Mise à jour des intégrations Training Data Access pour le catalogue public

La section **Livraison de données** vous permet de configurer les points de terminaison de service et les domaines autorisés pour livrer et rechercher du contenu d&#39;apprentissage public via un frontal personnalisé ou sans interface utilisateur.

Si vous avez déjà utilisé le connecteur TDA (Training Data Access) pour fournir du contenu d&#39;apprentissage via un site sans en-tête ou une expérience non connectée, Adobe Learning Manager détermine désormais les catalogues auxquels exposer en fonction des paramètres **Catalogue public**. Vérifiez vos catalogues, domaines autorisés et points de terminaison de service sélectionnés pour vous assurer que votre expérience d’apprentissage public existante continue de fonctionner.

### Vérification des catalogues pour votre intégration

La section **Remise des données** fournit les points d&#39;entrée d&#39;extraction et de recherche requis pour remettre et rechercher du contenu de catalogue public sur un frontal personnalisé ou sans tête. Adobe Learning Manager génère automatiquement ces points de terminaison lorsque vous activez le **catalogue public**. Utilisez les points de terminaison générés pour configurer votre intégration.

Effectuez ces étapes pour chaque catalogue utilisé par votre expérience publique :

1. Entrez les domaines dans **Autoriser les domaines répertoriés** sous **Points de terminaison**. **Autoriser les domaines répertoriés** spécifie les domaines autorisés à appeler les points de terminaison. Ce champ est requis pour les fronts personnalisés ou sans tête. Sinon, elle est facultative.

   ![Paramètres des points d&#39;entrée de remise des données](./assets/data-delivery-endpoints-settings.png)

2. Sélectionnez **Copier** pour copier les URL de service que vous souhaitez utiliser :

   1. **URL du service de récupération de données** : point de terminaison CDN qui fournit du contenu et des ressources de formation à votre front-end.

   2. **URL du service de recherche** : point de terminaison qui permet la recherche et le filtrage sur votre catalogue public.

3. Sélectionnez **Enregistrer**.

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### Comprendre quand les modifications apparaissent sur le site public

Les modifications apportées aux objets d&#39;apprentissage, aux catalogues et aux paramètres du catalogue public dans Adobe Learning Manager peuvent prendre un certain temps avant d&#39;apparaître sur le site public. Le tableau suivant indique le délai prévu pour l’entrée en vigueur de chaque modification.

| **Action** | **Traitement des modifications** | **Heure d&#39;apparition** |
|----|----|----|
| Création, mise à jour ou suppression d’un objet d’apprentissage | La synchronisation s&#39;exécute toutes les 15 minutes, suivie de 1 à 5 minutes de traitement. | 15 à 20 minutes |
| Ajout ou suppression d’un objet d’apprentissage d’un catalogue | La synchronisation s&#39;exécute toutes les 15 minutes, suivie de 1 à 5 minutes de traitement. | 15 à 20 minutes |
| Ajoutez ou supprimez des catalogues sous **Paramètres** > **Catalogue public** > **Modifier les catalogues** | La synchronisation s&#39;exécute toutes les 30 minutes, suivie de 5 à 30 minutes de traitement. Prévoyez jusqu’à un jour pour que les modifications s’affichent. | Jusqu’à 1 jour |
| Activation ou désactivation de la découvrabilité publique | Les modifications sont appliquées une fois par jour. | Jusqu’à 1 jour |

## Utilisation du contenu du catalogue public sur les sites AEM

Découvrez comment rendre des objets d’apprentissage et des modules de cours disponibles pour les visiteurs anonymes sur les sites Adobe Experience Manager (AEM) à l’aide de la fonction Catalogue public de Adobe Learning Manager.

Adobe Learning Manager étend la fonctionnalité Catalogue public aux expériences d’apprentissage AEM prises en charge. Les visiteurs anonymes peuvent découvrir des objets d’apprentissage associés aux catalogues publics. <!-- and access eligible course modules that authors have enabled for public consumption. -->

### Visibilité du catalogue public

AEM respecte la configuration du catalogue public dans Adobe Learning Manager. Dans le cadre des expériences d’apprentissage AEM :

- Seuls les catalogues configurés comme publics sont disponibles pour les visiteurs anonymes.
- Les visiteurs anonymes peuvent uniquement consulter les cours et les parcours d’apprentissage associés aux catalogues publics.
- Les objets d&#39;apprentissage qui ne sont pas associés à un catalogue public ne sont pas affichés aux visiteurs qui ne se sont pas connectés.

Les administrateurs peuvent gérer la visibilité du catalogue public en accédant à **Paramètres** > **Catalogue public** dans Adobe Learning Manager.

>[!NOTE]
>
> Seuls les objets d&#39;apprentissage associés aux catalogues publics sont disponibles pour les visiteurs anonymes dans les expériences d&#39;apprentissage AEM prises en charge.

### Accès au contenu de formation sur les sites AEM

Les visiteurs anonymes peuvent parcourir les catalogues publics et afficher les détails des objets d’apprentissage associés sans se connecter à Adobe Learning Manager.

Dans la page des objets d’apprentissage d’AEM :

- Les visiteurs peuvent afficher les détails des objets d’apprentissage et les modules disponibles sans se connecter.
- Les visiteurs doivent se connecter pour lancer des modules et accéder au contenu d’apprentissage.

Les organisations peuvent rendre les informations sur les objets d’apprentissage accessibles au public tout en limitant l’accès au contenu d’apprentissage aux élèves connectés.

>[!NOTE]
>
> Rendre un catalogue public permet aux visiteurs de découvrir les objets d’apprentissage associés, mais n’accorde pas l’accès au contenu d’apprentissage sous-jacent.

## Foire aux questions

+++ Pourquoi les modifications apportées aux objets d’apprentissage ne sont-elles pas immédiatement répercutées sur le site public ?

Les modifications apportées aux objets d&#39;apprentissage et à leurs métadonnées associées peuvent prendre un certain temps avant d&#39;apparaître dans l&#39;expérience hors connexion. Les mises à jour sont répercutées en 10 à 15 minutes environ, par rapport au cycle d’exportation quotidien précédent.

Si les modifications récentes ne sont pas visibles sur le site public, les administrateurs et les auteurs doivent autoriser la fin du processus de synchronisation avant de procéder à une nouvelle vérification.

>[!NOTE]
>
>L’intervalle de synchronisation de 10 à 15 minutes a été observé pendant la démonstration de la fonctionnalité. Reportez-vous au contrat SLA (Service Level Agreement) de synchronisation Adobe Learning Manager publié pour connaître la période de production prise en charge.

+++

+++ Pourquoi un administrateur ne peut-il pas activer l&#39;accès de l&#39;analyseur de liens ?

L&#39;accès des analyseurs de liens pour la découvrabilité publique nécessite que le compte Adobe Learning Manager utilise un domaine personnalisé. L&#39;administrateur doit vérifier qu&#39;un domaine personnalisé est configuré pour le compte avant d&#39;activer l&#39;accès de l&#39;analyseur de liens.

+++
