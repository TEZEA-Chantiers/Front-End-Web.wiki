## Prérequis et installation

Il est recommandé d'utiliser npm 6 (https://github.com/angular/angular-cli/issues/19957).

Tout d'abord, il faut avoir npm installer sur sa machine, vous pouvez suivre ce lien : https://lesbricodeurs.fr/articles/Comment-installer-npm-proprement/

Pour installer `angular` et `angular material` il faut en premier lieu **se déplacer à la racine du projet**.
Ensuite il faut utiliser npm : 
```
npm install @angular/cli

npm install @angular/material

npm install --save @angular-material-components/file-input
```
## Lancement du projet

Pour lancer le front il faut utiliser la commande suivante :
```
npm start 
```

qui lancera `ng serve --proxy-config` avec le bon fichier de configuration.
Ensuite le client web est accessible par défaut sur le port `4200`. Le port peut être changé avec :
``` 
"defaults": {
    "serve": {
      "port": [nouveau port]
    }
  }
```
Dans le fichier `angular-cli.json`

