> En cas de problème pendant l'installation, ouvrez une issue !
* [Article Précédent](https://github.com/ProjectOM/HAY/wiki/Installation-sur-Linux-Fran%C3%A7ais)
# Installation avec Xampp
## 1. Installer Xampp
### Télécharger Xampp
Nous allons commencer par installer le serveur web (nous installons Apache ici, si vous voulez installer un autre serveur web, suivez l'installation manuelle), rendez-vous donc [ici](https://www.apachefriends.org/fr/download.html) et choisissez la version la plus récente de Xampp (attention, la version la plus récente à l'heure où j'écris ces lignes est situé en bas de la liste, regardez donc bien le numéro de la version) !
### Installer Xampp
Vous vous trouvez donc avec un fichier .run, curieuse extension, n'est-ce pas ? Pour lancer l'installateur, ouvrez le terminal de votre distribution / environnement graphique et tapez ceci :

    $ cd # Chemin du dossier où se trouve le fichier .run
    $ sudo ./xampp-linux-x64-XXX-0-installer.run # Remplacez XXX par votre version de Xampp

Puis, installez Xampp, en spécifiant quoi et où installer, je vous recommande de tout installer et de laisser le chemin d'installation par défaut !
### Lancer Xampp
C'est bien que de l'installer, manque plus que de le lancer ! Pour ça rien de plus facile :

    $ /opt/lampp/lampp start
> Notez que si vous n'avez pas utilisé le chemin par défaut, modifiez /opt/lampp/ par votre chemin !

> Utilisez la commande "stop"... pour stopper le fonctionnement !

Maintenant, si vous allez à l'adresse [localhost/](http://localhost/) une page d'accueil devrais s'afficher, cela veut dire que l'installation est réussi, sinon, il y a eu un problème, ouvrez donc une issue dans notre projet ! On vous aidera, promis !
## 2. Installer Composer
Enfin, nous avons installé le serveur web ! Maintenant, il faut juste installer un petit programme de gestion de dépendances ! Allez [ici](https://getcomposer.org/download/) et suivez les instructions à la lettre en copiant les lignes dans votre terminal !
## 3. Installer Git
Je me doute que si vous utilisez GitHub, vous utilisez sûrement Git, mais bon, au doute, je vous apprend à installer Git ! Il vous faut juste lancer la commande correspondante à votre distribution [ici](https://git-scm.com/download/linux) ! C'est facile, hein ?
> Notez qu'il faut être en super utilisateur dans la plupart des distribution pour exécuter les commandes !
## 4. Installer Symfony
## 5. Ajouter le projet
## 6. Quelques astuces sympatiques