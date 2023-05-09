int red = 9;
int yellow = 8;
int green = 7;
#include <LiquidCrystal.h>
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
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
  lcd.print("Walk!");
}
void loop(){
changeLights();

delay(15000);
for (int i = 10; i != 0; i --){
lcd.setCursor(8, 1);
if (i == 10){
lcd.print(i);
}else{
lcd.setCursor(9, 1);
lcd.print(" ");
lcd.setCursor(8, 1);
lcd.print(i);
}
if (i == 1){
lcd.setCursor(8, 1);
lcd.print(" ");
}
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

  
  https://mail.google.com/mail/u/0?ui=2&ik=44d202b264&attid=0.1&permmsgid=msg-a:r-2089150570592777246&th=18800ddcf7ac0f3f&view=fimg&fur=ip&sz=s0-l75-ft&attbid=ANGjdJ8ljfJkQJ_gTbgTc8hXUd9ZCi7ViYIQZQf00S1PwIaJ6ub_3rwr917bbUxHdY4hznbxeUPWVNn3lGaL1PXSxMcUJpxJrcJU0NnrrZg7dcXcMwJ7vNJUqC0VzxI&disp=emb&realattid=18800ddc573b369af241
}
