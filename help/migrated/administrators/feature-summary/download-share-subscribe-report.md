---
jcr-language: en_us
title: Téléchargement, partage et abonnement à un rapport à l’aide de Report Builder
description: Générez des rapports, partagez-les avec d’autres administrateurs et planifiez leur livraison dans le Report Builder Adobe Learning Manager.
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 95c2bacbc78fa155a28c6ef69aa7e82db86a6f18
workflow-type: tm+mt
source-wordcount: '733'
ht-degree: 2%
---

# Téléchargement, partage et abonnement à un rapport

## Présentation

Téléchargez des rapports, partagez des rapports avec d’autres administrateurs et planifiez la remise des rapports aux utilisateurs de votre compte Adobe Learning Manager, quels que soient leurs rôles attribués.

Après avoir enregistré un rapport dans Report Builder, vous pouvez le télécharger à la demande, le partager avec d’autres administrateurs de votre compte ou planifier la remise d’e-mails récurrents aux utilisateurs et aux groupes d’utilisateurs de votre compte Adobe Learning Manager. Les destinataires d’un abonnement peuvent recevoir et télécharger des rapports, quels que soient leurs rôles attribués.

## Téléchargement d’un rapport

1. Dans l&#39;onglet **Rapports**, recherchez le rapport que vous souhaitez télécharger.
2. Sélectionnez **Télécharger**.
3. Sélectionnez **OK**.

   ![](assets/report-builder-0048.png)

   La génération du rapport s’exécute de manière asynchrone. Vous recevrez une notification dans l’application lorsque le fichier sera prêt.

4. Ouvrez la notification et téléchargez le fichier.

>[!NOTE]
>
>Si votre rapport ne contient pas de données correspondantes, par exemple, parce que les filtres ne renvoient aucun résultat, un fichier vide est toujours généré. Vous ne recevrez pas d’erreur ; le fichier téléchargé aura des en-têtes mais pas de lignes.

## Partage et abonnement à un rapport dans Report Builder

Partagez les rapports enregistrés avec d’autres administrateurs et configurez la remise programmée du courrier électronique aux utilisateurs et aux groupes d’utilisateurs dans Adobe Learning Manager.

La boîte de dialogue **Partager et s&#39;abonner** comporte deux fonctionnalités indépendantes :

* Partager : accordez à d’autres administrateurs l’accès à un rapport enregistré dans Report Builder.
* S’abonner : planifiez la remise de rapports aux utilisateurs de votre compte Adobe Learning Manager, quels que soient leurs rôles attribués.

Vous pouvez configurer le partage et les abonnements indépendamment.

## Autorisations de partage et d’abonnement aux rapports

| Capacité | Partager | S&#39;abonner |
|---|---|---|
| Objectif | Permettre l’accès à un rapport enregistré | Planification de la remise du rapport |
| Destinataires éligibles | Administrateurs | Tout utilisateur du compte ALM |
| Groupes d’utilisateurs | Soumis à une restriction de partage réservée à l’administrateur | Tous les membres reçoivent l’e-mail d’abonnement |
| Accès aux rapports | Par Report Builder | Via l’e-mail d’abonnement |
| Télécharger | Par Report Builder | Dans l’e-mail d’abonnement |
| Accouchement récurrent | Non | Quotidienne, hebdomadaire ou mensuelle |


## Partager un rapport avec d’autres administrateurs

Les administrateurs partagés peuvent afficher, dupliquer et modifier le rapport.

1. Ouvrez le rapport à partager.
2. Sélectionnez **Action** > **Partage et abonnement**.

   ![](assets/report-builder-0049.png)

3. Sous **Administrateurs avec accès partagé**, sélectionnez **Modifier**. Sélectionnez ensuite le champ **Sélectionner des utilisateurs/groupes d&#39;utilisateurs**.
4. Recherchez et sélectionnez les administrateurs ou les groupes d’utilisateurs avec lesquels vous souhaitez partager.
5. Sélectionnez **Enregistrer**.

>[!NOTE]
>
>Le partage et l’abonnement aux rapports sont des fonctionnalités distinctes. Le partage d’un rapport est limité aux administrateurs. Les utilisateurs qui reçoivent un rapport via un abonnement peuvent accéder au rapport et le télécharger à partir de l’e-mail d’abonnement, mais l’abonnement ne leur accorde pas un accès partagé au rapport dans le Report Builder. Cela empêche les utilisateurs de confondre l’accès aux rapports par e-mail avec les autorisations de partage de Report Builder.


Les administrateurs sélectionnés peuvent désormais accéder au rapport dans leur vue de Report Builder.

Créez un rapport une fois et partagez-le avec tous les administrateurs qui ont besoin des mêmes données pour leurs tâches régulières. Cela évite les rapports en double où différents administrateurs créent indépendamment des variantes du même rapport, ce qui rend plus difficile le maintien de la cohérence et le suivi de la version faisant autorité. Lorsque vous partagez un rapport, les destinataires peuvent le consulter, le dupliquer et le modifier, de sorte qu’un rapport bien configuré puisse servir de base à toutes les variantes spécifiques à l’équipe.

>[!NOTE]
>
>Les administrateurs avec un accès partagé peuvent afficher, dupliquer et modifier le rapport. Pour supprimer l&#39;accès, revenez à **Partager et s&#39;abonner** et désélectionnez l&#39;utilisateur ou le groupe d&#39;utilisateurs.

## Abonnement d’utilisateurs à un rapport

Configurez la remise par e-mail récurrente d’un rapport aux utilisateurs ou aux groupes d’utilisateurs de votre compte Adobe Learning Manager. Les destinataires d’un abonnement peuvent recevoir et télécharger des rapports, quels que soient leurs rôles attribués.

1. Ouvrez le rapport auquel vous souhaitez abonner des administrateurs.
2. Sélectionnez **Actions** **Partager et s’abonner**.
3. Sous **Administrateurs avec abonnement**, sélectionnez Modifier.
4. Sélectionnez la liste déroulante **Fréquence des e-mails**.
5. Choisir une fréquence :

   * **Envoyer quotidiennement**

   * **Envoyer toutes les semaines**

   * **Envoyer tous les mois**

6. Dans le champ **Sélectionner des utilisateurs/groupes d&#39;utilisateurs**, recherchez et sélectionnez les administrateurs ou les groupes d&#39;utilisateurs à abonner.
7. Sélectionnez **Enregistrer**.

Les destinataires reçoivent l’e-mail d’abonnement au rapport en fonction de la fréquence sélectionnée.

>[!TIP]
>
>Appliquez au moins un tri au rapport avant de configurer un abonnement. Cela garantit la cohérence de l&#39;ordre des lignes pour chaque livraison planifiée.

>[!NOTE]
>
>Les abonnements aux rapports ne sont pas réservés aux administrateurs.


* Tout utilisateur appartenant au compte Adobe Learning Manager peut recevoir un e-mail d’abonnement, quel que soit le rôle qui lui est attribué.
* Lorsque vous sélectionnez un groupe d’utilisateurs, tous les membres de ce groupe reçoivent l’e-mail d’abonnement.
* Les destinataires de l’abonnement peuvent accéder au rapport et le télécharger à partir de l’e-mail.
* La réception d’un e-mail d’abonnement n’accorde pas à l’administrateur du destinataire l’accès au Report Builder.
