> En cas de problème pendant l'installation, ouvrez une issue !
* [Article Précédent](https://github.com/TheOpenMedium/HAY/wiki/Installation-Fran%C3%A7ais)
# Installation sur macOS
## 1. Installer Mamp
### Télécharger Mamp
Avant d'installer, il faut télécharger, et oui ! Et pour ça on va devoir aller sur ce site web [ici](https://www.mamp.info/en/downloads/), pour installer ce qu'on appelle un serveur web. On pourrais installer tous les composants un par un, mais heureusement, des développeurs, nous on simplifié la tâche, et on créer des paquets 3 (Apache, MySQL ou MariaDB et PHP) en 1 !
### Installer Mamp
Pour l'installer... il faut lancer l'installateur ! Il vous faut commencer par lire (ou pas 😜) la licence et les conditions d'utilisations ! Puis lancer l'installation... et c'est tout !
### Configurer Mamp
Maintenant, lancez Mamp (pas Mamp Pro, c'est une version de test de quelques jours, je vous recommande donc de n'utiliser que la version standard !), puis allez dans préférence, puis dans ports, puis appuyez sur le bouton "Set Web & MySQL ports to 80 & 3306", et voilà ! Je vous conseille aussi de décocher la case dans Start/Stop "Stop servers" et de cocher "Start servers" ! Ça permettra de lancer les serveurs en lançant Mamp et de ne pas les arrêter en arrêtant Mamp !
### Lancer Mamp
Appuyez sur le bouton "Démarrer les serveurs", si vous voyez ce message en allant [ici](http://localhost/) "Index of /", c'est que ça marche ! Bravo ! Vous avez gagné un cookie !
## 2. Installer Composer
Enfin, nous avons installé le serveur web ! Maintenant, il faut juste installer un petit programme de gestion de dépendances ! Allez [ici](https://getcomposer.org/download/) et suivez les instructions à la lettre en copiant les lignes dans votre terminal !

Puis tapez cette commande :

    # mv composer.phar /usr/bin/composer # Si vous avez une erreur, faites un 'mkdir -p /usr/bin' puis répétez la commande !