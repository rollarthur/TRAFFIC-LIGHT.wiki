int red = 9;
int yellow = 8;
int green = 7;
#include <LiquidCrystal.h>
const int rs = 12, en = 11, d4 = 2, d5 = 3, d6 = 4, d7 = 5;
LiquidCrystal lcd( rs, en, d4, d5, d6, d7);
void setup(){
pinMode(red, OUTPUT);
pinMode(yellow, OUTPUT);
pinMode(green, OUTPUT);
lcd.begin(16, 2);

lcd.print(" Circuit Digest!");
  
delay(2000);

for (int positionCounter = 0; positionCounter < 16; positionCounter++) {
lcd.scrollDisplayRight();
delay(150);
}
 lcd.clear();
  lcd.setCursor(6, 0);
  lcd.print("Count!");
}
void loop(){
changeLights();

delay(15000);
for (int i = 0; i < 10; i ++){
lcd.setCursor(8, 1);
lcd.print(i);
    delay(1000);
}
}

void changeLights(){

digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
delay(3000);

digitalWrite(yellow, LOW);
digitalWrite(red, HIGH);
delay(5000);

digitalWrite(red, LOW);
digitalWrite(green, HIGH);
delay(3000);

https://mail.google.com/mail/u/0?ui=2&ik=44d202b264&attid=0.1&permmsgid=msg-f:1765423459469035700&th=18800b4863cb08b4&view=fimg&fur=ip&sz=s0-l75-ft&attbid=ANGjdJ81jTvaQvEHpTwaz0TlcwCSrkMkK_952OfbspFZvGAeOeARBwaNSIM6ggxCK2rWaVEAvUnqDEgFz3HhuXvmRQL2cCm1GdrsfqyRUH1Mn-Wt3Jb0VUsod9IcUI0&disp=emb&realattid=18800b430f3b8af10331
