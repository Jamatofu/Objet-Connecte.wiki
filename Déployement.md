# Déployement de la solution

**Note : ** Il serait préférable de faire le déployement sur un environnement Linux

**1.** Cloner le dépot à l'aide la commande suivante

`git clone https://github.com/Jamatofu/Objet-Connecte.git`

**2.** Déplacez vous dans le dossier créé. Exécutez le script suivant :

`python choose_node_red.py server`

Ce script va lancer une instance _node-red_ contenant les différents appels aux API externes

**3.** Copiez le script Python et le dossier NR_raspberry sur votre Raspberry. Assurez-vous d'avoir _node-red_ d'installé.Exécutez la commande suivante : 

`python choose_node_red.py rasp`

Ce script lance une instance _node-red_ s'occupant de récolter les données des capteurs et de les renvoyer à l'orchestrateur à l'aide du protocole MQTT.

**4.** A l'aide de _pip_, installez les paquets Python suivant : 
* flask
* flask_cors

**5.** Exécutez la commande suivante dans le dossier _ihm_ :

`export FLASK_APP=main.py; flask run`

**6.** Lancer à l'aide d'un navigateur la page web _http://127.0.0.1:5000/<idRasp>_ avec _idRasp_ ,l'id lié à la Raspberry