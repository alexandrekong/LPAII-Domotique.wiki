Welcome to the LPAII-Domotique wiki!
# Projet : mini robot suiveur de ligne

## Cahier des charges :
-	Testes des différents éléments
-	Fonctionnement du robot suivant une direction 
-	Fonctionnement robot avec commande Bluetooth
-	Scan infrarouge (détection d’obstacle)


## Matériel disponible :
- 3 US + support à placer à l’avant
- 2 servo + support tourelle à placer sur la plateforme
- 1 boussole GY271
- 1 arduino nano à tester
- 1 arduino uno
- 1 capteur infrarouge 4x4 (température)
- 1 bouton rotatif + LCD nokia5110


## Objectifs atteint :
-	Testes de :
 
        Arduino Uno       => OK
        Capteur IR        => OK
        Hacheur           => OK
        Encodeur rotatif  => OK
        Ecran LCD         => OK
        Capteur ultrason  => NON
        Servo moteur      => NON
        Boussole          => NON

-	Fonctionnement du robot suivant une direction :

        Contrôle de la vitesse et le sens du moteur 	=> OK

-	Scan infrarouge :

        Détection d’obstacle  => OK

-	Fonctionnement robot avec commande Bluetooth

## Synoptique :

![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/synoptique.png)

Le microcontrôleur gère la partie traitement.

Le capteur infrarouge envoie au microcontrôleur une valeur analogique en fonction de cette valeur le micro en déduira-s’il y à détection d’obstacle.

L’afficheur LCD affiche le menu afin de configurer la vitesse et le sens de rotation des moteurs.

La boussole indique la position du robot dans l’espace.

Le hacheur délivre une tension au moteur en fonction du signal pwm envoyé par le micro
L’encodeur permet le réglage manuel de la vitesse et du sens de rotation.

