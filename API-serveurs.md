# Serveur "Docker"

## Interface

* **`/chart/<sensor>/<interval>`**	<br/>	<br />	
**Description :** Renvoie les données d'un certain capteur sur un intervale de temps choisie
* idUser : l'id de l'utilisateur
* sensor : le capteur dont on veut les valeurs
* interval : day/week/month/year

## Aquarium

* **`/environment/<fish>`** <br /> <br />
**Description :** Change l'environnement de l'aquarium pour l'adapter à l'espèce de poisson donnée
* fish : espèce du poisson

<br/> <br/>

* **`/sensor/<sensor>`** <br /> <br />	
**Description :** Sauvegarde la valeur d'un capteur de l'aquarium
* idUser : l'id de l'utilisateur
* sensor : le type de capteur
* time	: date de la mesure. Format (AAAA-MM-JJ hh:mm:ss)

<br/> <br/>

* **`/light`** <br /> <br />
**Description :** Règle la couleur de la lampe d'un utilisateur
* idUser : l'id de l'utilisateur
* red : code 8 bits du rouge de la lampe
* blue : code 8 bits du bleu de la lampe
* green : code 8 bits du vert de la lampe

<br/> <br/>

* **`/light`** <br /> <br />
**Description :** Renvoie une page permettant de sélectionner une couleur RGB
* idUser : l'id de l'utilisateur

<br/> <br/>

* **`/notify/<problem>`** <br /> <br />
**Description :** Permet de notifier (mail|SMS) l'utilisateur d'un comportement inhabituel dans l'aquarium
* idUser: l'id de l'utilisateur
* message:	le message du problème

##  Connection

* **`/connection`** <br /> <br />
**Description :** Permet de se connecter à cet aquarium 
* idAquarium	: identidiant de l'aquarium