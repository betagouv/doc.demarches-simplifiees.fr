---
description: Tous les appels sont authentifiés et doivent fournir un jeton valide.
---

# Accréditation

## Qui peut avoir un jeton ?

Les **jetons d'API sont accessibles aux usagers ayant un compte administrateur** sur **demarche.numerique.gouv.fr**. Le jeton d'un administrateur ne donne un accès à l'API qu'aux démarches de ce compte administrateur (voir même qu'à une liste limitée de ces démarches).

Deux options s'offrent à vous :&#x20;

* Vous et votre administration n'avez jamais utilisé **demarche.numerique.gouv.fr** ? Vous devez faire une demande de **compte administrateur** en remplissant le formulaire suivant : [https://demarche.numerique.gouv.fr/commencer/inscription-admin-demarche-numerique](https://demarche.numerique.gouv.fr/commencer/inscription-admin-demarche-numerique) (ça demande une validation humaine hiérarchique, qui peut prendre plusieurs jours ou semaines).&#x20;
* Votre administration a déjà un **compte administrateur** sur **demarche.numerique.gouv.fr** ? Demandez à l'un des administrateurs de la démarche pour lesquels vous allez réaliser l'intégration de l'API de vous ajouter en tant qu'administrateur sur la démarche afin de récupérer un token.

Vous êtes prestataire ? Vous n'avez pas besoin de compte administrateur : l'administrateur de la démarche peut vous fournir un jeton de test (voir [Gérer les jetons](jeton-dauthentification/gerer-les-jetons.md)).

{% hint style="info" %}
Utilisez votre **compte nominatif**, jamais un compte partagé. En cas de départ, un jeton se transmet à un collègue ou se duplique : voir [Gérer les jetons](jeton-dauthentification/gerer-les-jetons.md).
{% endhint %}

