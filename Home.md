# Tezea chantier front web : mode d'utilisation

***

## prérequis et installation

Tout d'abord, il faut avoir npm installer sur sa machine (Vous pouvez suivre ce lien : https://lesbricodeurs.fr/articles/Comment-installer-npm-proprement/)

Pour installer angular et angular material il faut en premier lieu se déplacer à la racine du projet.
Ensuite il faut utiliser npm pour installer angular cli et angular material: 
```
npm install @angular/cli

npm install @angular/material
```
## Lancement du projet

Pour lancer le front il faut utiliser la commande suivante : 
```
npm start 
```

qui lancera ng serve --proxy-config avec le bon fichier de configuration.
Ensuite le client web est accessible par défault le port 4200. Le port peut être changé avec
``` 
"defaults": {
    "serve": {
      "port": [nouveau port]
    }
  }
```
Dans angular-cli.json

