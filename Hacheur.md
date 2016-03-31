## Teste du hacheur
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/hacheur.png)

## Cablage :
    ENA(signal pwm) => Pin 5
    ENB(signal pwm) => Pin 6
    IN1             => A0
    IN2             => A1
    IN3             => A3
    IN4             => A2
    OUT 1           => MOTEUR 1
    OUT 2           => MOTEUR 1
    OUT 3           => MOTEUR 2
    OUT 4           => MOTEUR 2
    + 5V            => + 5V
    + 12V           => +12V
    Gnd             => Gnd

## Programme teste :

Le programme ci-dessous envoie un signbal pwm.

reglage du pwm possible dans le #define pwm (valeur entre 0 et 255)

lien : https://github.com/alexandrekong/LPAII-Domotique/blob/master/Programme/pwm/pwm.ino

## Relever des différent signal pwm :
### Signal a 25% :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/pwm25.png)
### Signal a 50% :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/pwm50.png)
### Signal a 100% :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/pwm100.png)