## Teste du hacheur
![](https://github.com/alexandrekong/LPAII-Domotique/blob/master/hacheur.png)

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
        #define pwm 0 // rapporte cyclique valeur de 0 a 255
        
        int pinPwm1 = 5;
        int pinPwm2 = 6;
        int pinIN1 = A0;
        int pinIN2 = A1;
        int pinIN3 = A2;
        int pinIN4 = A3;
        
        void avancer() {
          analogWrite(pinPwm1, pwm);
          digitalWrite(pinIN1,HIGH);
          digitalWrite(pinIN2,LOW);
          analogWrite(pinPwm2, pwm);
          digitalWrite(pinIN3,HIGH);
          digitalWrite(pinIN4,LOW);
          delay(1);
        }
        
        void reculer() {
          analogWrite(pinPwm1, pwm);
          digitalWrite(pinIN1,LOW);
          digitalWrite(pinIN2,HIGH);
          analogWrite(pinPwm2, pwm);
          digitalWrite(pinIN3,LOW);
          digitalWrite(pinIN4,HIGH);
          delay(1);
        }
        
        void setup() {
          pinMode (pinPwm1, OUTPUT);
          pinMode (pinIN1, OUTPUT);
          pinMode (pinIN2, OUTPUT);
          pinMode (pinPwm2, OUTPUT);
          pinMode (pinIN3, OUTPUT);
          pinMode (pinIN4, OUTPUT);
        
        }
        
        void loop() {
          // put your main code here, to run repeatedly:
          //avancer();
          reculer();
        }
Le programme ci-dessus envoie un signbal pwm ici regler a 0%

## Relever des différent signal pwm :
### Signal a 25% :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/master/pwm25.png)
### Signal a 50% :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/master/pwm50.png)
### Signal a 100% :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/master/pwm100.png)