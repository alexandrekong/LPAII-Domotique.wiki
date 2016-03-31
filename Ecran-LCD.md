## Teste écran LCD Nokia 5110 :
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/ecranLcd.png)

## Cablage :

    RST => Pin 8
    CE  => Pin 10
    DC  => Pin 7
    Din => Pin 13
    Clk => Pin 12
    Bl  => + 5V
    Vcc => + 5V
    Gnd => Gnd

## Programme teste :

Affiche 'Hello World'

Pour changer le contraste aller dans la fonction initialiser, valeur possible compris [0x00,0xff]

     LcdWrite(LCD_C, 0x21 );  // LCD Extended Commands.
     LcdWrite(LCD_C, 0xBf );  // Set LCD Vop (Contrast). 
     LcdWrite(LCD_C, 0x04 );  // Set Temp coefficent. //0x04
     LcdWrite(LCD_C, 0x14 );  // LCD bias mode 1:48. //0x13
     LcdWrite(LCD_C, 0x0C );  // LCD in normal mode.
     LcdWrite(LCD_C, 0x20 );
     LcdWrite(LCD_C, 0x0C );

programme : https://github.com/alexandrekong/LPAII-Domotique/blob/master/Programme/affiche_hello_world/affiche_hello_world.ino
