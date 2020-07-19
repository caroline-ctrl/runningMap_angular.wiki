# DESCRIPTION
Le component ORS assure la communication avec l'api d'[OpenRouteService](https://openrouteservice.org/). Cette api permet de générer un itinéraire en choisissant le mode de locomation. Elle permet également de faire des calculs isochrones, mettre en avant des points d'interets ou la pente du parcours.

## Création du component et de son service
Pour créer le component ors :     
`
npm generate component ors
`    

Ainsi vous créez un component qui comprend : 
* un fichier css
* un fichier html
* un fichier ts
* un fichier spec.ts

Ensuite, pour pouvoir lancer des requêtes sur l'api, il est nécessaire de générer un service    
`
npm generate service ors/ors
`

## Le service
### Requête POST
Pour utiliser le service, il faut importer le HttpClient et le HttpHeaders
```js
import { HttpClient, HttpHeaders } from '@angular/common/http';
```

Si vous souhaitez lancer des requêtes en POST, l'api d'OpenRouteService demande de passer la clef d'api dans le header. Il faut le positionner juste après les "import"
```js
const httpOptions = {
  headers: new HttpHeaders({
    'Content-Type':  'application/json',
    'Authorization': 'your_key_api'
  })
};
```

puis passer la constante httpOptions au sein de la requete POST
```js
return this.http.post(this.URL_API_ORS + '/v2/matrix/' + locomotion, data,  httpOptions);
```

### Requête GET
Rien de particulier en se qui concerne les requetes GET. Il suffit de suivre les indications de la doc de l'api ORS