> En cas de problème pendant l'installation, ouvrez une issue !
* [Article Précédent](https://github.com/ProjectOM/HAY/wiki/Installation-sur-Linux-Fran%C3%A7ais)
# Installation Manuelle
## 1. Installer le serveur web
## 2. Installer Composer
Enfin, nous avons installé le serveur web ! Maintenant, il faut juste installer un petit programme de gestion de dépendances ! Allez [ici](https://getcomposer.org/download/) et suivez les instructions à la lettre en copiant les lignes dans votre terminal !

Puis tapez cette commande :

    # sudo mv composer.phar /usr/bin/composer

Vous pouvez aussi installer composer grâce à votre gestionnaire de paquet, ce que je conseille !
## 3. Installer Git
Je me doute que si vous utilisez GitHub, vous utilisez sûrement Git, mais bon, au doute, je vous apprend à installer Git ! Il vous faut juste lancer la commande correspondante à votre distribution [ici](https://git-scm.com/download/linux) ! C'est facile, hein ?
> Notez qu'il faut être en super utilisateur dans la plupart des distribution pour exécuter les commandes !
## 4. Téléchargez le projet
Copiez ces commandes :

    $ cd /<directory>/ # Changez <directory> par votre chemin !
    $ git clone https://github.com/ProjectOM/HAY.git

C'est tout 😄 !
## 5. Installer les dépendances
Maintenant, on vas utiliser composer pour installer les dépendances en écrivant ceci :

    $ cd /<directory>/HAY/
    $ composer install

Ça devrait prendre un peut de temps, mais après ça Symfony est près à être utilisez, pour lancer le serveur Symfony, écrivez ceci... Pourquoi, vous me regardez comme ça ? Pourquoi on a fait tout ça si c'est pour lancer un serveur Symfony ? Pour une raison simple, installer PHP, MariaDB (ou MySQL si vous préférez) et Apache facilement pardi ! Mais utiliser un serveur Symfony est quand même préférable ! Bon, tapez ceci maintenant :

    $ cd /<directory>/HAY/
    $ php bin/console server:run

Bien, si vous n'avez aucune erreur, Symfony marche ! Pour l'arrêter tapez `ctrl + c` (`command + c` si vous avez un clavier Mac). Sinon, ouvrez une issue, on vous aidera !

> Vous pouvez aussi aller maintenant à [localhost:8000/](http://localhost:8000/) pour voir le projet, mais vous devriez tomber sur une magnifique exception ! Pourquoi ? Parce que, nous avons toujours pas configuré Symfony, on va voir ça maintenant !
## 6. Quelques astuces sympathiques
> Toujours en cours d'édition !
### Lancer le serveur web au démarrage
> Testé uniquement sous Fedora, mais étant donné que ce sont des commandes UNIX, ça ne devrais pas poser de problèmes. Veuillez nous le confirmer en ouvrant une issue pour supprimer ce message.

Exécutez ces commandes :

    # systemctl enable httpd.service

C'est tout !
### Vous pouvez créer un raccourcis pour lancer le serveur web !
Pour ça, allez à `usr/share/applications` et créez un nouveau fichier avec l'extension `.desktop` et éditez-le pour copier ces lignes :

    [Desktop Entry]
    Categories=Network;Development;
    Exec=php /<directory>/HAY/bin/console server:run
    Path=/<directory>/HAY/
    Icon=/<directory>/HAY/public/ressources/HAYlogo.png
    Terminal=false
    Type=Application
    Name=HAY
    Comment=HAY Project

> Modifiez <directory> par votre chemin !

Rendez-vous maintenant dans votre menu comme pour lancer une application, et surprise ! Il y a une "application" HAY qui lance le serveur web ! PS: HAY est situé dans les sous-menu "Internet" et "Programmation" / "Développement".
* [Article Suivant]()