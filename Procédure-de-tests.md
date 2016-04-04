# Procédure de tests

On suppose que les machines virtuelles permettant de hoster l'application sont déjà créées.
En cas de problème avec Kitematic il est possible de faire les opérations suivantes pour créer les machines :

* Installer Docker et ouvrir un PowerShell
* Supprimer la machine « default » si elle est déjà créée : docker-machine.exe rm default
* Créer la machine docker : docker-machine.exe create --virtualbox-no-vtx-check --driver virtualbox default
* Les opérations suivantes seront à refaire à chaque fois qu’on démarre un PowerShell :
* * docker-machine.exe env default
* * docker-machine.exe env default | Invoke-Expression
* * docker-compose.exe up
* A ce moment-là tous les serveurs créés vont démarrer (mail, web, postgres, etc.)
* Ouvrir un nouveau Powershell et faire les opérations suivantes :
** docker-machine.exe env default
** docker-machine.exe env default | Invoke-Expression
** docker.exe exec –it ror_web_1 /bin/bash


1. Installation de l'application

git clone https://github.com/HE-Arc/LocationMateriel.git
rake db:create
rake db:migrate
rake db:setup

L'application est installé avec la base de données créées et deux articles insérés (générés à partir de db/seeds.rb)

2. Démarrer l'application

Faites les opérations suivantes :
* Connectez-vous à la machine virtuel à l'aide de la commande "docker.exe exec –it [nom_machine]_web_1 /bin/bash"
* Utiliser le compte ruby pour éviter de faire des dégâts avec root : "su ruby"
* Dirigez-vous dans le dossier /usr/src/app
* Exécuter la commande : rails s --bind=0.0.0.0 (eq. : rails s -b 0.0.0.0), ceci démarrera le serveur virtuelle et vous pourrez accéder à votre machine à l'adresse : 192.168.99.100:3000
* Enjoy :+1: 

3. Installation GEM

Si vous voulez installer de nouvelles gem dans le fichier Gemfile, assurez-vous d'utiliser la commande : bundle install. Autrement vous aurez des erreurs lors du lancement de votre serveur.