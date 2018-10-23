# Serveur "Docker"

## Interface

`/chart/<sensor>/<interval>`	<br/>	<br />	
**Description : ** Renvoie les données d'un certain capteur sur un intervale de temps choisie
* idUser : l'id de l'utilisateur
* sensor : le capteur dont on veut les valeurs
* interval : day/week/month/year

## Aquarium

* `/environment/<fish>` <br /> <br />
**Description :** Change l'environnement de l'aquarium pour l'adapter à l'espèce de poisson donnée
* fish : espèce du poisson

`/sensor/<sensor>` <br /> <br />	
**Description :** Sauvegarde la valeur d'un capteur de l'aquarium
	@param idUser : l'id de l'utilisateur
	@param sensor : le type de capteur
	@param time	: date de la mesure. Format (AAAA-MM-JJ hh:mm:ss)

/light			- Régle la couleur de la lampe d'un utilisateur
	@param idUser : l'id de l'utilisateur
	@param red : code 8 bits du rouge de la lampe
	@param blue : code 8 bits du bleu de la lampe
	@param green : code 8 bits du vert de la lampe

/light		- Renvoie une page permettant de sélectionner une couleur RGB
	@param idUser : l'id de l'utilisateur

/notify/<problem>			- Permet de notifier (mail|SMS) l'utilisateur d'un comportement inhabituel dans l'aquarium
	@param idUser: l'id de l'utilisateur
	@param message:	le message du problème

@@@@ Connection

/connection		-		Permet de se connecter à cet aquarium 
	@param idAquarium	: identidiant de l'aquarium