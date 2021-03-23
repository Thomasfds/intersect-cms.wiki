Installation clean :

Les prérequis : 

Une base de donnée web (mysql, mariadb) avec ces identifiants
Vos identifiants du compte ayant l’accès API
L’ip du serveur et son port

L’installation :

1- Mettre en ligne l’ensemble des fichiers du git sur votre serveur web

2 – Paramétrer le fichier preferences.php dans App (ligne 32 à 36 pour vos données concernant la base de donnée web)

3- Aller sur votre panel de base de donnée web (phpmyadmin), importé le fichier cms_database.sql

4- Importé le fichier patch_1.sql

5- Rendez-vous dans la table cms_lang, cliquer sur insérer puis insérer les données identique au screen ci-dessous

![](https://cdn.discordapp.com/attachments/805582057237119018/821423879230062644/unknown.png)

6- Ensuite aller dans cms_setting, clique sur insérer et ajouter donc les informations suivante :
* Setting : api_token
* value : #
* Default_value : #

7- Aller ensuite dans la structure de la table cms_setting, modifier les champs default_value et value en text

8- compléter les informations présente dans la table 

* api_server : http://votreip:votreport
* api_username : le nom du compte ayant les accès API
* api_password : le mot de passe hash en 256 https://emn178.github.io/online-tools/sha256.html
* base_url : l’url de votre site internet https://monsite.mondomaine/

9- Pointé le domaine de votre site vers le dossier public du CMS sur votre serveur web

10- Changer l’image SEO dans le dossier « public/assets/general/seo/seo.png » (format .png obligatoire) 

11 – Modifier les descriptions dans App/templates pour les fichiers :

* html.twig (block seo en haut de page pour tous les twig)
* playersList/player.twig
* leader.twig
* views-news.twig

12 – profiter de votre CMS pleinement fonctionnel

Fin de l’installation clean


***


Pour une mise à niveau de la version CMS à la version Rework (seulement si vous n'avez pas toucher au fichier php)

1 - Remplacer tout les fichiers par les nouveaux

2 - Répété les étapes 2 à 12 de l'installation clean