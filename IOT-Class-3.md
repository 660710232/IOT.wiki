```c
int pin[] = {BCM0, BCM1, BCM2, BCM3, BCM4, BCM5, BCM6, BCM7, BCM8, BCM9};
int size = 10;
int timeDelay[] = {200,180,160,140,120,100,80,60,40,20};
#include "TFT_eSPI.h"
TFT_eSPI tft;
int countRec = 0 ; // นับจำนวนสี่เหลี่ยม
int maxRec = 10; // จำนวนสี่เหลี่ยมสูงสุด
void setup() {
  // put your setup code here, to run once:
  pinMode(WIO_5S_LEFT, INPUT_PULLUP);
  pinMode(WIO_5S_RIGHT, INPUT_PULLUP);
  for(int i=0 ; i < size ; i++){
    pinMode(pin[i], OUTPUT);
  }

  tft.begin();
  tft.setRotation(3);
  tft.fillScreen(TFT_BLUE);
  // พื้นที่สีเหลืองข้างบน
  tft.fillRoundRect(0,0,319,45,0,TFT_YELLOW);
  tft.setTextSize(2);
  tft.setTextColor(TFT_RED);
  tft.drawString("WioIOdemo V.2.0", 60, 14);
  // พื้นที่สีเหลืองข้างล่าง
  tft.fillRoundRect(0,200,319,39,0,TFT_YELLOW);
  tft.setTextSize(2);
  tft.setTextColor(TFT_BLUE);
  tft.drawString("by Pongsatorn Phantawong", 20, 215);
}

void loop() {
  // put your main code here, to run repeatedly:
      if (digitalRead(WIO_5S_LEFT) == LOW) {
        // tft.drawString("Left",0 ,120);
        if(countRec >= 0){
          int x = 35 + countRec * 25;
          int y = 60;
          tft.fillRoundRect(x,y,20,125,0,TFT_BLUE);
          if (countRec == 1) {
            countRec = 1;
          }else{
            countRec-=1;  
          }
          delay(200);
        }
      }else if (digitalRead(WIO_5S_RIGHT) == LOW){
        // tft.drawString("Right",0 ,120);
        if(countRec < maxRec){
          int x = 35 + countRec * 25;
          int y = 60;
          tft.fillRoundRect(x,y,20,125,0,TFT_WHITE);
          countRec+=1;
          delay(200);
        }
      }
    if(countRec != 0){
      for(int i=0 ; i < size ; i++){
        digitalWrite(pin[i], 1);
        delay(timeDelay[countRec-1]);
        digitalWrite(pin[i], 0);
      }

      for(int i=size-2 ; i > 0 ; i--){
        digitalWrite(pin[i], 1);
        delay(timeDelay[countRec-1]);
        digitalWrite(pin[i], 0);
      }
    }
}

```