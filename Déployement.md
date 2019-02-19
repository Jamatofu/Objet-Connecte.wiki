# Déployement du service IHM

**Note :** Il serait préférable de faire le déployement sur un environnement Linux. Utilisation de Docker

**1.** Cloner le dépot à l'aide la commande suivante

`git clone https://github.com/Jamatofu/Objet-Connecte.git`

**2.** Déplacez vous dans le dossier /ihmService. Exécutez le script suivant :

`docker build -t ihmService:latest .`

Ce script crée une image Docker du service IHM.

**3.** Lancer l'image dans un container. Le service sera accessible sur le port 5000 de la machine hôte. 

`docker run -d -p 5000:5000 ihmService`

**4.** Lancer à l'aide d'un navigateur la page web _http://IP8MACHINE:5000/(idRasp)_ avec _idRasp_ ,l'id lié à la Raspberry