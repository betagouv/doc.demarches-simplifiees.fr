---
description: Renouveler, dupliquer, transmettre un jeton, et garder l'accès à l'API quand l'équipe change.
---

# Gérer les jetons

Un jeton appartient à l'administrateur qui l'a créé. Il n'accède qu'aux démarches que cet administrateur administre, et ce qu'il modifie l'est en son nom.

## Vos jetons dans le profil

<!--screenshot
{
  "url": "/profil",
  "date": "2026-12-01",
  "viewport": "960x900",
  "preconditions": "Administrateur avec trois jetons (un sur deux démarches qui suit les clones, un sur toutes les démarches expirant sous 12 jours, un sur une démarche de test) ; un collègue co-administrateur d'une de ces démarches avec son propre jeton. Pastilles numérotées ajoutées avant la capture.",
  "data_sensitivity": false
}
-->

<figure><img src="../../.gitbook/assets/api-jetons-profil.png" alt="Section des jetons du profil : tableau « Mes jetons », puis « Jetons d'autres administrateurs sur vos démarches »"><figcaption></figcaption></figure>

1. **Portée** : les démarches auxquelles le jeton accède et les adresses IP autorisées.
2. **Validité** : la date d'expiration et le dernier appel à l'API.
3. **Actions** : modifier, dupliquer ou supprimer le jeton.
4. **Les jetons de vos collègues** qui accèdent à vos démarches. Vous ne pouvez pas les modifier, mais vous pouvez les dupliquer.

## Ce qui change l'accès d'un jeton

| Situation                                   | Effet sur le jeton                                                                                                                                                                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vous clonez une démarche                    | Le jeton accède à la nouvelle démarche s'il porte sur toutes vos démarches, ou si « Inclure aussi les futurs clones » est activé. De même pour les jetons de vos collègues, si vous laissez cochée la case « Administrateurs ». |
| Un administrateur est retiré d'une démarche | Ses jetons n'y accèdent plus, immédiatement.                                                                                                                                                                              |
| Il est ajouté de nouveau                    | Un jeton sur toutes ses démarches y accède de nouveau. Un jeton limité à certaines démarches, non : il faut rajouter la démarche au jeton.                                                                                 |
| Le jeton expire bientôt                     | Un e-mail prévient son propriétaire et jusqu'à 5 autres administrateurs de ses démarches : un mois, une semaine et un jour avant, selon la durée du jeton.                                                                 |

## Dupliquer ou transmettre

|                                | Dupliquer                                                                | Transmettre                                                                       |
| ------------------------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| Qui peut le faire              | Le propriétaire, ou un administrateur d'une des démarches du jeton        | Le propriétaire, au profit d'un administrateur de toutes les démarches du jeton, qui accepte |
| Secret                         | Nouveau                                                                  | Inchangé                                                                          |
| Dans vos intégrations de l'API | Remplacer le jeton                                                       | Rien à changer                                                                    |
| Démarches                      | Celles du jeton ; pour le jeton d'un collègue, vos démarches en commun   | Celles du jeton                                                                   |
| Jeton d'origine                | Reste en place jusqu'à sa suppression ou son expiration                  | Passe au nouveau propriétaire                                                     |

Un jeton « toutes les démarches » repris par un collègue, par copie ou par transmission, devient une liste de démarches, qui suit leurs futurs clones.

<!--screenshot
{
  "url": "/admin/api_tokens/:id/edit",
  "date": "2026-12-01",
  "viewport": "960x900",
  "preconditions": "Jeton sur deux démarches, avec un co-administrateur de ces deux démarches. Capture des deux derniers blocs de la page. Pastilles numérotées ajoutées avant la capture.",
  "data_sensitivity": false
}
-->

<figure><img src="../../.gitbook/assets/api-jetons-modifier.png" alt="Page Modifier d'un jeton : démarches autorisées, interrupteur des futurs clones, bloc Transmission"><figcaption><p>La page Modifier d'un jeton</p></figcaption></figure>

1. Ajouter ou retirer des démarches.
2. Inclure d'office les futurs clones de ces démarches.
3. Transmettre le jeton. La personne choisie accepte ou refuse depuis son profil.

## Questions fréquentes

<details>

<summary>Le propriétaire d'un jeton quitte le service</summary>

Avant son départ, il le transmet depuis la page **Modifier** du jeton : **Transmettre ce jeton**. Si son successeur n'administre pas toutes les démarches du jeton, l'écran indique celles qui manquent : ajoutez-le d'abord comme administrateur de ces démarches.

</details>

<details>

<summary>Il est déjà parti, ou absent alors que son jeton expire</summary>

Dans votre profil, sous « Jetons d'autres administrateurs sur vos démarches », cliquez sur **Dupliquer** : la copie est à votre nom et porte sur vos démarches communes. Remplacez le jeton par sa copie dans vos intégrations de l'API. S'il a quitté le service, retirez-le ensuite des démarches : son jeton n'y accédera plus.

</details>

<details>

<summary>Renouveler un jeton</summary>

La date d'expiration ne se prolonge pas. **Dupliquer** crée un jeton aux mêmes réglages, avec un nouveau secret et une nouvelle date ; vous pouvez aussi y changer ses droits. Remplacez l'ancien jeton dans vos intégrations de l'API, puis supprimez-le.

</details>

<details>

<summary>Le secret est perdu, ou a pu être divulgué</summary>

Le secret n'est affiché qu'à la création. Dupliquez le jeton, utilisez la copie dans vos intégrations de l'API, puis supprimez l'original. Faites de même quand une personne qui connaissait le secret quitte l'équipe.

</details>

<details>

<summary>Un jeton doit accéder à une nouvelle démarche</summary>

Depuis la page **Modifier** du jeton : **Ajouter** pour une démarche existante, **Inclure aussi les futurs clones** pour que les prochains clones de ses démarches s'y ajoutent d'eux-mêmes.

</details>

<details>

<summary>Une intégration ne fonctionne plus après le retrait d'un administrateur</summary>

Ses jetons n'accèdent plus à la démarche. Avant de retirer quelqu'un, consultez la page **Administrateurs** de la démarche : elle indique, pour chacun, les jetons qui y accèdent et leur dernier appel.

<!--screenshot
{
  "url": "/admin/procedures/:procedure_id/administrateurs",
  "date": "2026-12-01",
  "viewport": "960x900",
  "preconditions": "Démarche avec trois administrateurs, dont deux ont des jetons qui y accèdent. Pastille numérotée ajoutée avant la capture.",
  "data_sensitivity": false
}
-->

<figure><img src="../../.gitbook/assets/api-jetons-administrateurs-demarche.png" alt="Liste des administrateurs d'une démarche, avec sous chaque adresse les jetons qui accèdent à la démarche"><figcaption></figcaption></figure>

</details>

<details>

<summary>Un prestataire doit développer une intégration</summary>

Il n'a pas besoin de compte administrateur. Clonez vos démarches pour en faire des copies de test, créez un jeton limité à ces copies, puis communiquez-lui le secret par un canal sûr. Pour la mise en production, créez un autre jeton sur les vraies démarches.

</details>

<details>

<summary>Notre compte administrateur était partagé</summary>

Avec ProConnect, chaque administrateur se connecte avec son propre compte. Les jetons de l'ancien compte partagé restent sur celui de la première personne passée par ProConnect : elle peut les transmettre à ses collègues, qui peuvent aussi les dupliquer depuis leur profil.

</details>

## Bonnes pratiques

* **Un compte par personne**, jamais de compte partagé : un jeton se transmet ou se duplique.
* **Au moins deux administrateurs** sur chaque démarche utilisée par l'API, pour que quelqu'un puisse reprendre ses jetons.
* **Un jeton par intégration**, nommé d'après elle (« SI subventions — prod »).
* **Le strict nécessaire** : les démarches utiles, la lecture seule si elle suffit, les adresses IP du serveur.
* **Supprimez les jetons qui ne servent plus**, par exemple quand leur dernier appel est ancien.
