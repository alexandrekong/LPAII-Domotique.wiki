## encodeur rotatif KY040 :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/encodeurRotatif.png)

## Cablage :

    CLK => Pin 3
    DT  => Pin 2
    SW  => Pin 4
    Vcc => + 5V
    Gnd => Gnd

## Programme teste :

Le programme ci-dessous récupere la position de l'encodeur par interrutpion et le stocke dans une variable 'encoderPosCount'. En fonction du sens de rotation de l'encodeur le programme incrémente ou décrémente le compteur de position. La gestion de l'appuie se fait par fonction, dans un premier temps on lit l'état du bouton et on le compare à l'état precédent de ce même bouton s'il est different cela signifie qu'il y a eu un front. Pour éviter les rebonds la solution utiliser dans ce cas est par logiciel à chaque interruption on provoque une temporisation durant cette temporisation tous les interruption son ignorer.

lien : https://github.com/alexandrekong/LPAII-Domotique/blob/master/Programme/encodeur_rotatif/encodeur_rotatif.ino