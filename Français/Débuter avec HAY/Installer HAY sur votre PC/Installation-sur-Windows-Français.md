> En cas de problème pendant l'installation, ouvrez une issue !

* [Article Précédent](https://github.com/TheOpenMedium/HAY/wiki/Installation-Fran%C3%A7ais)

# Installation sur Windows
## 1. Installer Xampp
### Télécharger Xampp
On va commencer par installer Xampp, c'est une sorte de logiciel 3 en 1 (un peu comme le shampoing 😜) qui vous installe Apache, PHP et MySQL qui sont tout les logiciels dont nous avons besoin pour "émuler" un serveur web sur un ordinateur, pour que vous puissiez accéder à une partie de vos fichiers comme si vous accédez un site web (seul vous pouvez y accéder bien évidemment) ! Commençons par le télécharger [ici](https://www.apachefriends.org/download.html), faites bien attention à bien prendre la dernière version (à l'heure où j'écris ce wiki, il est situé en bas de la liste).
### Installer Xampp
Pour ça, lancez l'installateur ! Puis, suivez les étapes, je vous conseille au passage de laisser le chemin par défaut pour suivre ce cours sans encombre (le chemin par défaut est normalement "C:\xampp").
> PS: Vous n'avez besoin d'installer que les composants "Apache", "MySQL" et "PHP", tout les autres sont superflus, je vous conseille néanmoins d'installer "phpMyAdmin" pour vous permettre d'accéder à votre base de donnée facilement !

### Lancer Xampp
Pour cela, c'est très simple, lancez l'application et appuyer sur le bouton "start" pour les modules suivant : "Apache" et "MySQL" ! Voilà ! Pour vérifier votre installation, c'est [ici](http://localhost/) ! Si vous avez un problème, nous vous aiderons avec plaisir dans les issues !
### La FAP (Foire aux problèmes... Bah à quoi vous pensiez 😏 ?)
* "Error: Apache shutdown unexpectedly." lors du premier lancement

Alors, ça va vous paraître... surprenant... mais... c'est la faute de... SKYPE ! Vous ne vous y attendiez pas hein 😛 ! La version ancienne de Skype permettait de modifier ça... mais c'est plus le cas. Pour résoudre ce problème, ça va être un poil compliqué :

Dans le menu de Xampp, allez dans Apache --> Config --> Apache (httpd.conf).

Enfin, trouvez ces lignes :

    Listen 80

    ServerName localhost:80

Pour les modifiez en, respectivement, ceci :

    Listen 8080

    ServerName localhost:8080

Dans le menu de Xampp, allez dans Apache --> Config --> Apache (httpd-ssl.conf).

Enfin, trouvez ces lignes :

    Listen 443

    <VirtualHost _default_:443>

    ServerName localhost:443

La dernière ligne peut-être différente, mais vous devrez trouver au moins "ServerName" & ":443".

Pour les modifiez en, respectivement, ceci :

    Listen 4433

    <VirtualHost _default_:4433>

    ServerName localhost:4433

Même si la dernière ligne était différente, modifiez là comme je vous l'ai donné.


Voilà, ça devrait marcher ! Pfiouh ! Mais vous devrez utiliser l'adresse localhost:8080 à la place de localhost tout court...

## 2. Installer Composer
Bien ! Maintenant, on va installer Composer, pour ça, téléchargez-le [ici](https://getcomposer.org/download/) ! Puis suivez les étapes de l'installateur, nous vous déconseillons de choisir le "Developer mode" et pour l'étape "Choose the command-line PHP you want to use:", appuyez sur le bouton "Browse" et rendez-vous à ce chemin de votre ordinateur :

    C:\xampp\php\php.exe

> Si vous avez choisi un chemin différent pour l'installation de Xampp, remplacez "C:\xampp\" par votre chemin d'installation !

> Si ce chemin vous est déjà proposé, alors vous n'avez rien à faire 😜 !

> Si vous avez déjà PHP installé par un autre moyen... SURTOUT ne choisissez pas ce PHP, car si la version en question est trop datée, eh bah, ça ne marchera pas ! Si votre version est à jour, c'est à vos risques et périls !

Pour le proxy, faites ce qui vous chante, mais c'est inutile pour un utilisateur lambda.

Voilà, Composer est installé, pour le vérifier, ouvrez l'Invite de commandes en appuyant sur votre touche "Windows" puis en tapant "cmd", ensuite, écrivez "composer" si vous avez ça qui s'affiche :

> 'composer' n’est pas reconnu en tant que commande interne
> ou externe, un programme exécutable ou un fichier de commandes.

Alors, vous n'avez pas réussi, sinon, si vous avez une longue liste de commandes... alors, bingo 😄 !
## 3. Installer Git
Ehh... devinez quoi ! ON VA DEVOIR TÉLÉCHARGER UN TRUC ! OUAIS ! C'est [ici](https://git-scm.com/download/win) (sauf si vous avez déjà git... ce qui est probable) ! Ce que vous venez de télécharger c'est Git, sur ce quoi ce site web est basé. C'est une sorte d'application qui permet à plusieurs personnes de travailler sur un projet et à d'autre de pouvoir l'utiliser sans gêner les autres... Génial, non ?

Bon, bah vous savez comment on installe une application. Je vous conseille de ne rien cocher quand on vous en donne l'occasion, puis de laisser tout le reste par défaut, sauf quand on vous dit "Configuring the terminal emulator to use with Git Bash" où je vous conseille de choisir "Use Windows' default console window" !

Voilà, Git est installé, pour le vérifier, ouvrez l'Invite de commandes (pensez à le redémarrer si il est déjà ouvert) en appuyant sur votre touche "Windows" puis en tapant "cmd", ensuite, écrivez "git" si vous avez ça qui s'affiche :

> 'git' n’est pas reconnu en tant que commande interne
> ou externe, un programme exécutable ou un fichier de commandes.

Alors, vous n'avez pas réussi, si non, si vous avez une longue liste de commandes... alors, bingo 😄 !
## 4. Télécharger le projet
Pour ça, ouvrez votre l'Invite de commandes en appuyant sur votre touche "Windows" puis en tapant "cmd". Enfin, copiez ces commandes :

    cd C:\xampp/htdocs/ # Changer C:\xampp par votre chemin si vous n'avez pas utilisé celui par défaut !
    git clone https://github.com/TheOpenMedium/HAY.git

C'est tout 😄 !
## 5. Installer les dépendances
Maintenant, on vas utiliser Composer pour installer les dépendances en écrivant ceci dans le terminal :

    cd C:\xampp/htdocs/HAY/
    composer install

Ça devrait prendre un peut de temps, mais après ça Symfony est près à être utilisez, pour lancer le serveur Symfony, écrivez ceci... Pourquoi, vous me regardez comme ça ? Pourquoi on a fait tout ça si c'est pour lancer un serveur Symfony ? Pour une raison simple, installer PHP, MySQL et Apache facilement pardi ! Mais utiliser un serveur Symfony est quand même préférable ! Bon, tapez maintenant ceci dans le terminal :

    cd C:\xampp/php/
    php.exe ../htdocs/HAY/bin/console server:run

Bien, si vous n'avez aucune erreur, Symfony marche ! Pour l'arrêter tapez `ctrl + c`. Sinon, ouvrez une issue, on vous aidera !

> Vous pouvez aussi aller maintenant à [localhost:8000/](http://localhost:8000/) pour voir le projet, mais vous devriez tomber sur une magnifique exception en explorant un peu ! Pourquoi ? Parce que, nous avons toujours pas configuré Symfony, on va voir ça maintenant !

* [Article Suivant](https://github.com/TheOpenMedium/HAY/wiki/Configuration-Fran%C3%A7ais)
