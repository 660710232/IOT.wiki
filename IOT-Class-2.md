```c

int pin[] = {BCM0, BCM1, BCM2, BCM3, BCM4, BCM5, BCM6, BCM7, BCM8, BCM9};
int size = 10;
void setup() {
  // put your setup code here, to run once:
  for(int i=0 ; i < size ; i++){
    pinMode(pin[i], OUTPUT);
  }
}

void loop() {
  // put your main code here, to run repeatedly:
  for(int i=0 ; i < size ; i++){
    digitalWrite(pin[i], 1);
    delay(100);
    digitalWrite(pin[i], 0);
  }

  for(int i=size-2 ; i > 0 ; i--){
    digitalWrite(pin[i], 1);
    delay(100);
    digitalWrite(pin[i], 0);
  }
}
```