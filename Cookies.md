## Installation de la librairie
La librairie est installée par cette commande :    
`
npm install ngx-cookie-service
`

## Création d'un cookie
Ensuite dans le code, pour créer un cookie, il faut noter se code : 
```js
this.cookieService.set('pseudo', this.connectedPseudo, 1, '', '', false, 'Lax');
```

* pseudo correspond au nom du cookie
* this.connectedPseudo correspond au pseudo renseigné dans le formulaire lors de l'inscription ou de la connexion.
* 1 correspond au nombre de jour durant lequel sera stocké le cookie
* false et lax, en developpement, il faut mettre secure en false et sameSite en Lax car sinon ca va bloquer. Ensuite en production on passe secure en true et sameSite en Strict.

## Récupération du contenu d'un cookie
Pour récupérer le contenu d'un cookie :  
```js
this.cookieService.get('pseudo')
```

## Suppression d'un cookie
Soit on souhaite supprimer un cookie en particuilier : 
```js
this.cookieService.delete('pseudo');
```

soit on souhaite supprimer tous les cookies :    
```js
this.cookieService.deleteAll();
````