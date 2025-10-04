```c 

#include "TFT_eSPI.h"
TFT_eSPI tft;
int countRec = 0 ; // นับจำนวนสี่เหลี่ยม
int maxRec = 10; // จำนวนสี่เหลี่ยมสูงสุด
void setup() {
  // put your setup code here, to run once:
  pinMode(WIO_5S_LEFT, INPUT_PULLUP);
  pinMode(WIO_5S_RIGHT, INPUT_PULLUP);

  tft.begin();
  tft.setRotation(3);
  tft.fillScreen(TFT_BLUE);
  // พื้นที่สีเหลืองข้างบน
  tft.fillRoundRect(0,0,319,45,0,TFT_YELLOW);
  tft.setTextSize(2);
  tft.setTextColor(TFT_RED);
  tft.drawString("WioIOdemo V.1.0", 60, 14);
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
        if (countRec == 0) {
          countRec = 0;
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
}



```