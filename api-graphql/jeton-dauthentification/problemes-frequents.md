# Problèmes fréquents

## Je n'arrive pas à requêter l'API avec mon jeton (token)

Si l'API vous répond :

{% code overflow="wrap" %}
```json
{
  "data": null,
  "errors": [
    {
      "message": "An object of type Demarche was hidden due to permissions",
      "locations": [
        {
          "line": 33,
          "column": 5
        }
      ],
      "path": [
        "demarche"
      ],
      "extensions": {
        "code": "unauthorized"
      }
    }
  ]
}
```
{% endcode %}

Vous devez vérifier que :&#x20;

* vous envoyez bien le token (sans espace à l'intérieur du jeton, probablement avec des `==` à la fin)
* le token est envoyé par un header et respecte la syntaxe `--header 'Authorization: Bearer <votre_token>'`
* le format demandé est de type `--header 'Content-Type: application/json'`
* vérifiez les guillements, apostrophes, les espaces, majuscules et miniscules
* le token a accès à la démarche (vous pouvez uniquement requêter les données des démarches de votre compte administrateur, et pour lesquelles le jeton a été autorisé). Si le propriétaire du jeton a été retiré des administrateurs de la démarche, le jeton n'y accède plus
* le jeton n'a pas expiré (colonne _Validité_ de votre profil)
* si vous avez perdu votre jeton, dupliquez-le depuis votre profil : voir [Gérer les jetons](gerer-les-jetons.md)

Consultez également [notre documentation sur les erreurs](../gestion-des-erreurs.md) si vous obtenez une autre erreur.
