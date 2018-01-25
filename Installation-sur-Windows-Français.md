> En cas de problème pendant l'installation, ouvrez une issue !
* [Article Précédent](https://github.com/TheOpenMedium/HAY/wiki/Installation-Fran%C3%A7ais)
# Installation sur Windows
## 1. Installer Xampp
### Télécharger Xampp
On va commencer par installer Xampp, c'est une sorte de logiciel 3 en 1 (un peu comme le shampoing 😜) qui vous installe Apache, PHP et MySQL qui sont tout les logiciels dont nous avons besoin pour "émuler" un serveur web sur un ordinateur, pour que vous puissiez accéder à une partie de vos fichiers comme si vous accédez un site web (seul vous pouvez y accéder bien évidemment) ! Commençons par le télécharger [ici](https://www.apachefriends.org/download.html), faites bien attention à bien prendre la dernière version (à l'heure où j'écris ce wiki, il est situé en bas de la liste).
### Installer Xampp
Pour ça, lancez l'installateur ! Puis, suivez les étapes, je vous conseille au passage de laisser le chemin par défaut pour suivre ce cours sans encombre (le chemin par défaut est normalement "C:\xampp").
> PS: Vous n'avez besoin d'installer que les composants "Apache", "MySQL" et "PHP", tout les autres sont superflus, je 
> vous conseille néanmoins d'installer "phpMyAdmin" pour vous permettre de d'accéder à votre base de donnée facilement !
### Lancer Xampp
Pour cela, c'est très simple, lancez l'application et appuyer sur le bouton "start" pour les modules suivant : "Apache" et "MySQL" ! Voilà ! Pour vérifier votre installation, c'est [ici](http://localhost/) ! Si vous avez un problème, nous vous aiderons avec plaisir dans le wiki !
## 2. Installer Composer
> Attention, à partir d'ici, nous n'avons toujours pas eu le temps de tester l'installation !

Bien ! Maintenant, on va installer Composer, pour ça, téléchargez-le [ici](https://getcomposer.org/download/) ! Puis suivez les étapes de l'installateur, nous vous déconseillons de choisir le "Developer mode" et pour l'étape "Choose the command-line PHP you want to use:", appuyez sur le bouton "Browse" et rendez-vous à ce chemin de votre ordinateur :

    C:\xampp\php\php.exe

> Si vous avez choisi un chemin différent pour l'installation de Xampp, remplacez "C:\xampp\" par votre chemin 
> d'installation !
## 3. Installer Git
## 4. Télécharger le projet
Pour ça, ouvrez votre terminal en appuyant sur votre touche "Windows" puis en tapant "cmd". Enfin, copiez ces commandes :

    cd C:\xampp/htdocs/ # Changer C:\xampp par votre chemin si vous n'avez pas utilisé celui par défaut !
    git clone https://github.com/TheOpenMedium/HAY.git

C'est tout 😄 !
## 5. Installer les dépendances
Maintenant, on vas utiliser Composer pour installer les dépendances en écrivant ceci dans le terminal :

    cd C:\xampp/htdocs/HAY/
    composer install

Ça devrait prendre un peut de temps, mais après ça Symfony est près à être utilisez, pour lancer le serveur Symfony, écrivez ceci... Pourquoi, vous me regardez comme ça ? Pourquoi on a fait tout ça si c'est pour lancer un serveur Symfony ? Pour une raison simple, installer PHP, MySQL et Apache facilement pardi ! Mais utiliser un serveur Symfony est quand même préférable ! Bon, tapez maintenant ceci dans le terminal :

    cd C:\xampp/htdocs/HAY/
    ../../php/php.exe bin/console server:run

Bien, si vous n'avez aucune erreur, Symfony marche ! Pour l'arrêter tapez `ctrl + c`. Sinon, ouvrez une issue, on vous aidera !

> Vous pouvez aussi aller maintenant à [localhost:8000/](http://localhost:8000/) pour voir le projet, mais vous devriez tomber sur une magnifique exception en explorant un peu ! Pourquoi ? Parce que, nous avons toujours pas configuré Symfony, on va voir ça maintenant !
* [Article Suivant]()