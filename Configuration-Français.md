* [Article Précédent](https://github.com/TheOpenMedium/HAY/wiki/Installation-Fran%C3%A7ais)

> Cet article est encore à l'état d'ébauche, il sera enrichi au fil du temps et de l'évolution de HAY

# Configuration
HOURRA ! Vous êtes sur le point de pouvoir utiliser HAY sur votre PC ! Génial, non ? Il faut juste configurer quelques petites choses, allons-y !

## 1. Configurer l'accès à la base de donnée
Pour cela, allez dans le dossier où HAY est installé, puis, ouvrez le fichier appelé ".env".

Vous trouverez cette ligne :

    DATABASE_URL=mysql://db_user:db_password@127.0.0.1:3306/db_name

Nous allons faire quelques modification dans cette ligne, car cette ligne est d'une importance CAPITALE ! Elle va vous permettre d'accéder à la base de donnée que vous avez installé. Laissez-moi vous expliquer à quoi sert chaque partie de cette ligne.

### `db_user`
Cette suite de caractère indique en quel utilisateur vous allez vous connecter, car, oui, vous pouvez vous y connecter avec plusieurs utilisateurs différents qui auront des niveaux d'accès différents. Mais, HAY a besoin d'être omnipotent, donc vous devrez vous connecter avec l'utilisateur administrateur qui s'appelle `root`. Donc, modifiez `db_user` par `root`.

### `db_password`
Cette suite de caractère vous demande votre mot de passe. Si, vous n'avez pas mis de mot de passe (avec l'installation manuelle) ou que vous avez installé avec Xampp, supprimez cette séquence de caractère et les deux points `:` qui la précède. Si vous avez installé avec Mamp, remplacez cette séquence par `root`. Sinon, remplacez par votre mot de passe.

### `127.0.0.1:3306`
`127.0.0.1` veut dire... `localhost`... Oui, oui, celui de votre serveur web 😄 ! Et `3306` est un port spécial de `localhost` qui va vous permettre d'accéder à la base de donnée. Vous pouvez essayez d'aller à [http://localhost:3306/](http://localhost:3306/), mais ça vous affichera une suite de caractère incompréhensible. Ne touchez pas à cette ligne.

### `db_name`
Cette ligne désigne le nom de la base de donnée. Nous vous conseillons de la modifier par `hay`. Vous pouvez aussi mettre le nom que vous voulez, cela ne modifiera pas le comportement de HAY. Faites juste attention à ne pas mettre le même nom qu'une autre base de donnée si vous en avez déjà créée une.

### Création de la base de donnée
Vous n'avez qu'à exécuter cette ligne :

    <php_directory>/php[.exe] <directory>/HAY/bin/console doctrine:database:create

> Si vous êtes sous Windows, enlevez les crochets, sinon, supprimez `[.exe]`.

> Modifiez `<php_directory>` par le chemin vers php, si vous avez choisi l'installation manuelle avec Linux, enlevez 
> `<php_directory>` et le slash qui suis. Si vous utilisez Xampp, c'est dans le dossier `php` qui se situe dans le 
> dossier de Xampp. Pour Mamp sur macOS, c'est `/Applications/MAMP/bin/php/phpx.x.x/bin/`, modifiez `phpx.x.x` par votre 
> version de php, par exemple `php7.2.1`.

> Modifiez `<directory>` par le chemin vers le dossier de HAY.

Voilà ! Si vous avez ça qui s'affiche, c'est que ça marche !

    Created database `hay` for connection named default

## 2. Schématiser la base de donnée
Vous n'avez qu'à exécuter cette ligne :

    <php_directory>/php[.exe] <directory>/HAY/bin/console doctrine:migrations:migrate

> Faites comme tout à l'heure !

Voilà, HAY marche ! Allez voir à [http://localhost:8000/](http://localhost:8000/) (N’oubliez pas de lancer HAY avant !) !

* [Article Suivant](https://github.com/TheOpenMedium/HAY/wiki/Accueil-Fran%C3%A7ais)