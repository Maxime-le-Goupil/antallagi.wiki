# Welcome to the Antallagi wiki!

## Wiki in English
    Deployment Under linux: install a web server with apache and php:

    `sudo apt-get update sudo apt-get upgrade sudo apt-get install apache2 php5`
    If the package is not found try installing the php version of your distribution (php7)

    `sudo apt-get install mysql-server`
    Enter a password for the database

    `sudo apt-get install php5-mysql`
    If the package is not found try installing the php version of your distribution (php-mysql)

    `sudo apt-get install phpmyadmin`
    Select apache2 as the server to configure (make "space" to select) and enter your mysql password.

    Log in to the phpmyadmin space: http://localhost/phpmyadmin/ if the server runs on your own machine or http://ip-of-the-server/phpmyadmin/ if it runs on another computer (vps, ...). Enter your password that you have already configured. The default identifier is root.

    Create a new database with the name antallagi. Import the three tables: corrector.sql, correction.sql, etudiant.sql into the antallagi database. These files are located in the sql folder. Then create a new user: with the permissions SELECT, INSERT, and UPDATE

    Open the files:
         * check.php,
         * check-correcteur.php,
         * register.php,
         * register-correcteur-process.php,
         * /espace-client/al-correct-list.php,
         * /espace-client/es-correct-list.php,
         * /espace-client/en-correct-list.php,
         * /espace-client/fr-correct-list.php,
         * /espace-client/main.php,
         * /espace-client/noter.php,
         * /espace-client/see-correction.php,
         * /espace-client/submit-en.php,
         * /espace-correcteur/corriger.php,
         * /espace-correcteur/main.php,
         * /espace-correcteur/refuse.php
         * /espace-correcteur/submit-correction.php

    Locate the line $ bdd = new PDO ('mysql: host = localhost; dbname = antallagi; charset = utf8'; 'root'; 'root');     Replace the first root with the username of your user and the second with the password. Place all project files and files except /sql in the /var/www/html/ folder on your server.

    Open your browser and go to http://localhost or http://ip-of-your-server. The site should be displayed.

## Wiki en Français

1. Déploiement
    Sous linux: installez un server web avec apache et php:

    > > > > > `sudo apt-get update` `sudo apt-get upgrade` `sudo apt-get install apache2 php5`

    Si le paquet n'est pas trouvé essayez d'installer la version de php de votre distribution (php7)

    > > > > > `sudo apt-get install mysql-server`

    Entrez un mot de passe pour la base de données

    > > > > > `sudo apt-get install php5-mysql`

    Si le paquet n'est pas trouvé essayez d'installer la version de php de votre distribution (php-mysql)

    > > > > > `sudo apt-get install phpmyadmin`

    Sélectionnez apache2 comme serveur à configurer (faire "espace" pour sélectionner) et rentrez votre mot de passe mysql.

    Connectez vous à l'espace phpmyadmin : http://localhost/phpmyadmin/ si le serveur tourne sur votre propre machine ou http://ip-du-serveur/phpmyadmin/ si il tourne sur un autre ordinateur (vps, réseau local, ...). Entrez votre mot de passe que vous avez déjà configuré. L'identifiant par défaut est root.

    Créez une nouvelle base de données avec le nom antallagi.
    Importez les trois tables : correcteur.sql, correction.sql, etudiant.sql dans la base de données antallagi. Ces fichiers se trouvent dans le dossier sql. Puis créez un nouvel utilisateur: avec les permissions SELECT, INSERT, et UPDATE

    ouvrez les fichiers:

         * check.php,
         * check-correcteur.php,
         * register.php,
         * register-correcteur-process.php,
         * /espace-client/al-correct-list.php,
         * /espace-client/es-correct-list.php,
         * /espace-client/en-correct-list.php,
         * /espace-client/fr-correct-list.php,
         * /espace-client/main.php,
         * /espace-client/noter.php,
         * /espace-client/see-correction.php,
         * /espace-client/submit-en.php,
         * /espace-correcteur/corriger.php,
         * /espace-correcteur/main.php,
         * /espace-correcteur/refuse.php
         * /espace-correcteur/submit-correction.php

     Repérez la ligne `$bdd = new PDO('mysql:host=localhost;dbname=antallagi;charset=utf8', 'root', 'root');`
     Remplacez le premier root avec le nom d'utilisateur de votre utilisateur et le second par le mot de passe.
     Placez tous les dossiers et fichiers du projet sauf /sql dans le dossier /var/www/html/ de votre serveur.

    Ouvrez votre navigateur et allez sur http://localhost ou http://ip-de-votre-server. Le site devrait s'afficher.