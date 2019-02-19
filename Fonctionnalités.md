# Régler en temps réel la température de l’eau

Il faut que la température de l’eau puisse constamment rester dans l’intervalle de température défini. Pour cela, il faut pouvoir activer un radiateur de manière automatique pour rehausser la température de l’eau. Si l’eau est trop chaude, il suffira d’attendre. 

Le chauffage doit pouvoir être lancé manuellement à l’aide d’un bouton sur l’écran.  
Si la température reste hors de l’intervalle trop longtemps, le dispositif doit alerter l’utilisateur à l’aide d’un mail.

# Nourrir les poissons

Il y a deux modes pour nourrir les poissons, le mode manuel et le mode automatique. 

Le mode manuel consiste en un bouton sur l’écran tactile permettant de distribuer une dose de nourriture.

Le mode automatique permet de nourrir de manière régulière les poissons avec une dose de nourriture préréglé. Ce mode peut être activer ou désactiver à l’aide d’un bouton.

Le système mécanique permettant la distribution de la nourriture sera constitué d’un bac à nourriture. 

# Utilisation d’un agenda pour les taches récurrentes

Certaines tâches qui doivent être faites par l’utilisateur de manières régulières et périodique doivent être écrites sur un agenda électronique. De cette manière, l’utilisateur saura quand est-ce qu’il devra faire tel action.

# Analyse de l’environnement de l’aquarium

Nous souhaitons que l’utilisateur de l’aquarium puisse, à tout moment, avoir des informations sur l’environnement de l’aquarium. Les informations à récupérer seront les suivantes :
* Température de l’eau
* Turbidité
* pH

Ces données seront récupérées de manières périodiques et analysées. Ces informations seront disponibles sous forme de graphiques sur l’écran tactile. Ces graphiques permettront d’avoir un historique d’au moins 1 mois des variations de ces variables.

Si une des variables n’est pas dans l’intervalle défini par l’utilisateur, alors le dispositif va notifier l’utilisateur à l’aide d’un des systèmes de notification suivant :
* Google Calendar
* SMS

# Configuration par un Smartphone Android

le SSID et Mot De Passe peuvent être configurer via Bluetooth à l'aide d'une application mobile. Nous avons eu recours au projet de M. Brendan Myers (https://github.com/brendan-myers/rpi3-wifi-conf)

