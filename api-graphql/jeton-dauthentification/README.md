---
description: Comment fonctionne notre système d'authentification ?
---

# Jeton d'authentification

## Comment accéder aux jetons ?

Connectez-vous avec votre compte administrateur et cliquez sur _Voir mon profil_

<figure><img src="../../.gitbook/assets/Screenshot 2023-12-01 at 11.03.59 AM.png" alt="" width="344"><figcaption></figcaption></figure>

##

## Comment créer un jeton ?&#x20;

Cliquez sur le bouton _Créer un nouveau jeton_, puis suivez les trois étapes : nom, autorisations et sécurité.

{% hint style="warning" %}
Attention, le jeton n'est affiché qu'à la création !&#x20;
{% endhint %}

## Comment fonctionnent les jetons ?

Un jeton accède à **toutes vos démarches**, présentes et futures, ou à **certaines d'entre elles**. Dans ce second cas, la case _Inclure aussi les futurs clones de ces démarches_, cochée par défaut, y ajoute leurs clones à venir. Le jeton est en lecture seule, ou en lecture et écriture.

<!--screenshot
{
  "url": "/admin/api_tokens/autorisations",
  "date": "2026-12-01",
  "viewport": "960x900",
  "steps": ["fill:Nom du jeton:Tableau de bord", "click:Continuer", "check:certaines de mes démarches", "select:deux démarches", "check:de lire uniquement"],
  "preconditions": "Administrateur de deux démarches publiées.",
  "replaced": "Screenshot 2023-12-01 at 11.04.51 AM.png, Screenshot 2023-12-01 at 11.05.24 AM.png",
  "data_sensitivity": false
}
-->

<figure><img src="../../.gitbook/assets/api-jetons-creation-autorisations.png" alt="Étape « Autorisations » de la création d'un jeton"><figcaption><p>Un jeton limité à deux démarches et à leurs futurs clones, en lecture seule</p></figcaption></figure>

{% hint style="info" %}
Pour des raisons de sécurité, nous recommandons de limiter le jeton aux démarches nécessaires, et à la lecture seule quand elle suffit.
{% endhint %}

### Restreindre l'accès par adresse IP

Un jeton est associé à un filtrage réseau : l'API n'accepte les requêtes portant ce jeton que si elles proviennent d'une adresse IP autorisée. À la création du jeton, vous choisissez l'un des deux modes :

* **Détection automatique** : la première adresse IP qui utilise le jeton est enregistrée comme adresse autorisée.
* **Réseaux personnalisés** : vous saisissez une (ou plusieurs) adresses IP comme `205.10.1.23`, ou des plages d'adresses autorisées, au format CIDR (IPv4 ou IPv6), par exemple `192.0.2.10/32` ou `2001:db8::/32`.

Vous pouvez ajuster les plages autorisées à tout moment depuis la page d'édition du jeton. Une requête provenant d'une adresse IP non autorisée est rejetée.

{% hint style="info" %}
Tous les jetons créés à partir du 1er juillet 2026 doivent avoir une restriction par IP. Les jetons créés avant ne sont pas concernés jusqu'à leur expiration.
{% endhint %}

Pour renouveler un jeton, le partager avec vos collègues ou reprendre celui d'un collègue, voir [Gérer les jetons](gerer-les-jetons.md).

## Comment utiliser le jeton ?

Ce jeton doit être fourni dans l’en-tête HTTP `Authorization` de la requête.

&#x20;`Authorization: Bearer token=valeur_du_jeton`.

## GraphQL

<mark style="color:green;">`POST`</mark> `https://demarche.numerique.gouv.fr/api/v2/graphql`

Le point d’entrée de l’API GraphQL.

#### Headers

| Name                                            | Type   | Description                  |
| ----------------------------------------------- | ------ | ---------------------------- |
| Content-Type<mark style="color:red;">\*</mark>  | string | application/json             |
| Authorization<mark style="color:red;">\*</mark> | string | Le jeton de l’administrateur |

#### Request Body

| Name                                        | Type   | Description                 |
| ------------------------------------------- | ------ | --------------------------- |
| query<mark style="color:red;">\*</mark>     | string | La requête GraphQL          |
| variables<mark style="color:red;">\*</mark> | object | Les variables de la requête |

{% tabs %}
{% tab title="200 Réponse GraphQL" %}
```json
{
    "data": {
    	"demarche": {
    	    "id": "UHJvY2VkdXJlLTYyNTE1",
	    "dossiers": {
	    	"nodes": [
		    {
		        "id": "RG9zc2llci05Mzk5MTkw",
		        "demandeur": {
			    "civilite": "M",
			    "nom": "Franklin",
			    "prenom": "Benjamin"
			}
		    },
	            {
			"id": "RG9zc2llci05NjQzMDIz",
			"demandeur": {
			    "civilite": "Mme",
		            "nom": "Curie",
			    "prenom": "Marie"
			}
		    },
		    {
			"id": "RG9zc2llci0xMzI2Njg1NQ==",
                        "demandeur": {
                            "civilite": "M",
			    "nom": "Pasteur",
			    "prenom": "Louis"
			}
		    }
		]
	    }
        }
    }
}
```
{% endtab %}
{% endtabs %}

### Exemple de requête

#### Pour tester que tout fonctionne bien

Pour tester l’API, le plus simple est d’effectuer une requête [curl](https://fr.wikipedia.org/wiki/CURL) telle que ci dessous. Le principe est le même avec un autre client HTTP : remplacez **votre\_token** et **votre\_numero\_de\_demarche** par les valeurs souhaitez, et n’oubliez pas de préciser le **content-type** qui est toujours `application/json` **:**

```shell
curl 'https://demarche.numerique.gouv.fr/api/v2/graphql' \
    --header 'Authorization: Bearer <votre_token>' \
    --header 'Content-Type: application/json' \
    --data '{ "query": "query getDemarche($demarcheNumber: Int!) { demarche(number: $demarcheNumber) { id dossiers { nodes { id demandeur { ... on PersonnePhysique { civilite nom prenom } ... on PersonneMorale { siret } } } } } }", "variables": { "demarcheNumber": <votre_numero_de_demarche> } }'
```

Vous devriez alors obtenir des informations en sortie. S’il y a des dossiers dans votre démarche, cette requête vous donne les noms des demandeurs. Si la démarche s’adresse à des entreprises, vous aurez le numéro SIRET des demandeurs.

{% hint style="info" %}
Exemple si mon jeton est `A9Knc34tP==` avec le numéro de démarche `12345`:&#x20;
{% endhint %}

```sh
curl 'https://demarche.numerique.gouv.fr/api/v2/graphql' \
    --header 'Authorization: Bearer A9Knc34tP==' \
    --header 'Content-Type: application/json' \
    --data '{ "query": "query getDemarche($demarcheNumber: Int!) { demarche(number: $demarcheNumber) { id dossiers { nodes { id demandeur { ... on PersonnePhysique { civilite nom prenom } ... on PersonneMorale { siret } } } } } }", "variables": { "demarcheNumber": 12345 } }'
```

Voici la réponse de l'API pour cette requête :

```json
{
    "data": {
    	"demarche": {
    	    "id": "UHJvY2VkdXJlLTYyNTE1",
	    "dossiers": {
	    	"nodes": [
		    {
		        "id": "RG9zc2llci05Mzk5MTkw",
		        "demandeur": {
			    "civilite": "M",
			    "nom": "Franklin",
			    "prenom": "Benjamin"
			}
		    },
	            {
			"id": "RG9zc2llci05NjQzMDIz",
			"demandeur": {
			    "civilite": "Mme",
		            "nom": "Curie",
			    "prenom": "Marie"
			}
		    },
		    {
			"id": "RG9zc2llci0xMzI2Njg1NQ==",
                        "demandeur": {
                            "civilite": "M",
			    "nom": "Pasteur",
			    "prenom": "Louis"
			}
		    }
		]
	    }
        }
    }
}
```



{% hint style="warning" %}
Si vous obtenez une erreur, vérifiez que :&#x20;

* chaque paramètre `header` est correct
* il n'y a pas d'espace ou de guillemet en trop ou en moins&#x20;
* les majuscules et miniscules sont respectées
* l'url, le jeton et le numéro de démarche sont corrects
* lisez le message d'erreur et consultez nos pages [Problèmes fréquents d'authentification](problemes-frequents.md) et [la gestion d'erreur](../gestion-des-erreurs.md)
{% endhint %}
