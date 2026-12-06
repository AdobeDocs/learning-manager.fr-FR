---
title: Gestion des métadonnées de recherche pour les objets d’apprentissage
description: Modifiez les méta-titres et les méta-descriptions pour contrôler la façon dont les cours, les parcours d’apprentissage et les certifications apparaissent dans les moteurs de recherche et les assistants IA dans Adobe Learning Manager.
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# Gestion des métadonnées de recherche pour les objets d’apprentissage

Adobe Learning Manager permet aux auteurs de gérer les métadonnées pour les cours, les parcours d’apprentissage et les certifications afin d’améliorer leur découvrabilité via les moteurs de recherche et les assistants IA. Cela aide les futurs élèves à découvrir des opportunités d’apprentissage pertinentes.

En tant qu’auteur, vous pouvez gérer les méta-titres et les méta-descriptions des objets d’apprentissage pour contrôler l’affichage de leurs informations dans les résultats de recherche.

>[!NOTE]
> 
> Les objets d&#39;apprentissage sont détectables publiquement uniquement lorsqu&#39;un administrateur active le catalogue public et rend publics leurs catalogues associés. La modification des métadonnées personnalisées nécessite une configuration administrateur. La recherche et la découverte par IA sont disponibles uniquement pour les comptes avec un domaine personnalisé.

## Modifier les métadonnées de recherche et d’IA pour les objets d’apprentissage

Lorsque l’administrateur active la génération automatique de métadonnées, Adobe Learning Manager génère automatiquement des métadonnées pour les cours, les parcours d’apprentissage et les certifications, y compris le titre, la description et les données structurées des métadonnées. Les moteurs de recherche et les assistants AI utilisent ces informations pour découvrir et afficher les détails des objets d&#39;apprentissage. Ils ne reçoivent pas le contenu du module.

La page **Rechercher et métadonnées d&#39;IA** est disponible uniquement pour les cours, les parcours d&#39;apprentissage et les certifications publiés lorsqu&#39;un administrateur active **les auteurs pour chaque objet d&#39;apprentissage** dans les paramètres **Catalogue public**. Si cette option est désactivée, Adobe Learning Manager utilise les métadonnées générées automatiquement.

Les auteurs peuvent fournir un titre et une description méta pour les cours, les parcours d’apprentissage et les certifications. Les valeurs par défaut sont les suivantes :

- **Méta-titre** : utilise le titre de l&#39;objet d&#39;apprentissage.

- **Méta-description** : utilise la brève description de l&#39;objet d&#39;apprentissage.

Pour personnaliser les métadonnées d&#39;un cours publié :

1. Accédez à la page **Catalogue de cours**.

2. Ouvrez le cours pour lequel vous souhaitez modifier les métadonnées.

   ![Page de métadonnées de recherche de cours](./assets/course-search-metadata-page.png)

3. Sélectionnez **Rechercher dans les métadonnées**.

   La page **Rechercher des métadonnées** du cours s&#39;ouvre avec les détails suivants :

   1. **Méta-titre** : affiche le titre de l&#39;objet d&#39;apprentissage.

   2. **Méta-description** : affiche la brève description de l&#39;objet d&#39;apprentissage.

4. Sélectionnez **Modifier**.

   ![Modifier les métadonnées de recherche de cours](./assets/edit-course-search-metadata.png)

5. Saisissez un **méta-titre** et une **méta-description** pour le cours.

6. Sélectionnez **Enregistrer**.

   Les moteurs de recherche et les assistants IA utilisent des valeurs personnalisées au lieu des valeurs générées automatiquement pour les champs que vous modifiez. Si vous personnalisez uniquement le méta-titre ou la méta-description, l’autre champ conserve sa valeur générée automatiquement.

### Foire aux questions

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ Pourquoi un auteur ne peut-il pas ajouter ou modifier des métadonnées de recherche ?

Les options de modification du méta-titre et de la méta-description ne sont disponibles qu’après la publication de l’objet d’apprentissage. L’auteur doit publier l’objet d’apprentissage avant d’ajouter ou de modifier ses métadonnées de recherche.

+++
