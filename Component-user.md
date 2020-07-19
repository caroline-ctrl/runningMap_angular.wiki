# DESCRIPTION
Le component user assure la communication avec l'api NodeJs qui tape sur la base de données Mongodb. Ce component comprend les méthodes pour se connecter, s'inscrire, supprimer son compte, récupérer le mot de passe oublié et modifier son compte.

## Création du component, des sous component et de son service
Pour créer le component ors :     
`
npm generate component user
`    

Ainsi vous créez un component qui comprend : 
* un fichier css
* un fichier html
* un fichier ts
* un fichier spec.ts

Ensuite, pour pouvoir lancer des requêtes sur l'api, il est nécessaire de générer un service    
`
npm generate service user/user
`

Pour la creation des sous components    
exemple : 
`
npm generate component user/user-detail
`

## Le service
Le service permet d'envoyer des requêtes sur l'api nodejs créé précédemment. Bien penser a importer le modèle.    
Le nom des routes se réfère aux noms se trouvant sur l'api nodejs.