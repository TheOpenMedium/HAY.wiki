> In case of problem through the installation, open an issue!

* [Previous Article](https://github.com/TheOpenMedium/HAY/wiki/Installation-on-Linux-English)

# Manual Installation
## 1. Installing the web server
> Warning!!! The given paths can be different!!! Verify the existence of the folder, if it's not the right one, change the path in the commands (In my researches I've found "apache2-default" and others, I've also seen cases where there is no folders, if it's your case, it's /var/www).

### In the Ubuntu case
I've placed Ubuntu apart, because it's really easy!

    # apt-get update
    # apt-get install lamp-server^ zip php-xml php-mbstring php-gd
    # systemctl start mysqld.service && mysql_secure_installation # Not obligatory, but preferred for security reasons!
    # systemctl start php-fpm.service
    # systemctl restart httpd.service

> If `systemctl start mysqld.service` didn't work, try `systemctl start mariadb.service`.

Great 😄! Your path is /var/www/html !
### Debians distributions
> This was not tested, and I'm not sure if it's working, please confirm it in the issues !

Execute these commands !

    # apt-get update
    # apt-get install apache2 php mariadb-server libapache2-mod-php php-mysql php-mbstring php-gd # MariaDB is a Free fork of MySQL after this last one was buy by Oracle, it's 99% compatible with MySQL
    # systemctl start mysqld.service && mysql_secure_installation # Not obligatory, but preferred for security reasons!
    # systemctl start php-fpm.service
    # systemctl restart httpd.service

> If `systemctl start mysqld.service` didn't work, try `systemctl start mariadb.service`.

Great 😄! Your path is /var/www/html !
### RedHats distributions
> Warning! If your PC's name is "localhost" change his name with this command `# hostnamectl set-hostname <pc_name>`

    # dnf install httpd-manual mariadb-server php-common php-cli php-fpm php php-embedded php-mysqlnd php-pdo php-json php-xml php-mbstring php-gd
    # systemctl start mysqld.service && mysql_secure_installation # Not obligatory, but preferred for security reasons!
    # systemctl start php-fpm.service
    # systemctl restart httpd.service

> If `systemctl start mysqld.service` didn't work, try `systemctl start mariadb.service`.

Great 😄! Your path is /var/www/html !
### Slackwares distributions
> This section is empty, we didn't find an official documentation of Slackware, if you now how to install the web server yourself, do it and it will be nice to help us complete this section! Else, we advice you to install Xampp or to find a tutorial!

### Other distributions
Please refer to the official documentation of your distribution, if it doesn't exist, search tutorials or open an issue, we'll try to help you!
## 2. Installing Composer
Great, we have installed the web server! Now, you just have to install a little program for dependencies! Go [here](https://getcomposer.org/download/) and follow the instructions by copying the lines in your terminal!

Then add this command:

    # mv composer.phar /usr/bin/composer

You can also install composer with your distribution's package manager, which I advise!
## 3. Installing Git
If you're using GitHub, you surely use Git, but, in doubt, I'll learn you how to install Git! You just have to execute the command that correspond to your distribution [here](https://git-scm.com/download/linux)! Isn't easy?
> Note that you have to be in super user to execute most commands!

## 4. Download the project
Copy these commands :

    $ cd /<directory>/ # Change <directory> with your path!
    $ git clone https://github.com/TheOpenMedium/HAY.git

That's all 😄!
## 5. Installing the dependencies
Now, we'll use composer to install dependencies by executing this:

    $ cd /<directory>/HAY/
    $ composer install

This will take a moment, but after that, Symfony is ready to use, to launch Symfony Server, write this... Why, are you looking to me like that? Why did we make all that to use a Symfony server? For a simple reason, installing PHP, MariaDB (or MySQL if you want) and Apache easily! But using a Symfony server is better! Great, Execute this now:

    $ cd /<directory>/HAY/
    $ php bin/console server:run

Great, if you have no error, Symfony work! For stopping it, do `ctrl + c`. Else, open an issue, we'll help you!

> You can also go to [localhost:8000/](http://localhost:8000/) to see the project, but you'll have a beautiful exception! Why? Because, we didn't have configured Symfony yet, we'll see that now!

## 6. Tips
> Add your tips by opening an issue 👍!

### Launch the web server when the computer starts
> Tested only on Ubuntu and Fedora, but normally, it's the same UNIX commands, then it will not cause problems. Please confirm it by opening an issue to delete this message.

Execute these commands:

    # systemctl enable httpd.service # Can also be apache2.service or www-data.service
    # systemctl enable mariadb.service # Or mysql.service if your using MySQL like in the case of Ubuntu

That's all!
### Creating a shortcut in start menu
To do that, go to `/usr/share/applications` and create a new file with the `.desktop` extension and edit it to copy these lines:

    [Desktop Entry]
    Categories=Network;Development;
    Exec=php /<directory>/HAY/bin/console server:run
    Path=/<directory>/HAY/
    Icon=/<directory>/HAY/public/ressources/HAYlogo.png
    Terminal=false
    Type=Application
    Name=HAY
    Comment=HAY Project

> Modify \<directory\> by your path!

Go now to your start menu to launch it like an application, and surprise! There's a HAY "application" that launch the Symfony web server! Note: HAY is in the submenus "Internet" / "Network" and "Programming" / "Development".
* [Following Article](https://github.com/TheOpenMedium/HAY/wiki/Configuration-English)