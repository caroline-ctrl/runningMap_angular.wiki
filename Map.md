# Générer la map
## Leaflet, installation de la librairie
Pour générer la carte présente sur l'application, il faut utiliser [Leaflet](https://leafletjs.com/). C’est une librairie qui fait abstraction du type de carte qu’on souhaite utiliser. L’avantage c’est qu’on peut utiliser plusieurs services, plusieurs fournisseurs de carte.

Pour utiliser pleinement Leaflet sur Angular, installer :    
`
npm --save install leaflet @types/leaflet
`

Ensuite, dans angular.json, il faut indiquer le dossier dans lequel se trouvent les feuilles de style.    
```js
"styles": [      
        "styles.css",     
        "node_modules/leaflet/dist/leaflet.css"     
      ],
``` 

Dans tsconfig.app.json    
```js
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
    "outDir": "../out-tsc/app",
    "baseUrl": "./",
    "module": "es2015",
    "types": [
      "leaflet"
    ]
  },
  "exclude": [
    "test.ts",
    "**/*.spec.ts"
  ]
}
```

## Configuration de la carte
Une fois que le component ors a été créé, dans la page html, créez une div    
```html
<div class="map" id="map"></div>
```

Cette balise renfermera la carte. Bien penser a renseigner les dimensions de la div dans le fichier css.

Une fois le html et le css fait, il faut générer la carte. Dans le fichier ors.component.ts, pour déclarer la carte lors de l'initialisation de l'application, mettre ce code dans le ngOnInit() :     
```js
    this.mymap = L.map('map').setView([ 43.6112422, 3.8767337 ], 15);

    L.tileLayer('//{s}.tile.openstreetmap.fr/osmfr/{z}/{x}/{y}.png', {
      attribution:
        '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, <a href="https://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>',
      maxZoom: 18
    }).addTo(this.mymap);
```

Pour la carte on utilise [OpenStreetMap](http://www.openstreetmap.fr/).
