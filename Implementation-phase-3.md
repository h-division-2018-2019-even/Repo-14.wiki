# Excavation system

## 1) 3 D Model 

![Screenshot (40)](https://user-images.githubusercontent.com/46970618/56440914-ae7fa580-6308-11e9-9ff5-1a8f71347b19.png)

                                     ###  Final 3 D model of the product.  


## 2) Flowchart 

![Untitled Diagram (4)](https://user-images.githubusercontent.com/46970618/56473513-ee21cb00-6489-11e9-902f-00172e36620a.jpg)

                                  ### Flowchart For Excavation   
![Untitled Diagram (5)](https://user-images.githubusercontent.com/46970618/56473518-fa0d8d00-6489-11e9-8ec2-6e38d057d180.jpg)

                                  ###  Final flowchart comprising all the subsystems  
 

## 3) Circuit Design 


![Screenshot (36)](https://user-images.githubusercontent.com/46970618/56441312-4a5de100-630a-11e9-8b95-4c0dffffbfad.png)

                                              ### Final Circuit Design 



# Bot Functioning code ( Code written Arduino IDE ) 

   #include <Servo.h>

Servo myservo;              // create servo object to control a servo



Servo ms;                  // twelve servo objects can be created on most boards

int pos = 0;                           // variable to store the servo position



int incomingByte = 0;                    // for incoming serial data



int Sensor= A0;



int o_p;



int trigPin=53;



int echoPin=52;



int duration;




int distance;










const int ledPin =  LED_BUILTIN;







int ledState = LOW; 




void setup() 


{



  Serial.begin(9600);
  



myservo.attach(9); 
  


ms.attach(10);                   // attaches the servo on pin 10 to the servo object
  


myservo.write(90);
  


ms.write(90); 
  


pinMode(ledPin, OUTPUT);
    


pinMode(trigPin,OUTPUT);                    //ultra
    


pinMode(echoPin,INPUT);                      //ultra
    

pinMode(22,OUTPUT);                         //motor right
   


 pinMode(23,OUTPUT);                         //motor right


    pinMode(6,OUTPUT);                         //motor left 



    pinMode(7,OUTPUT);                          //motor left



    pinMode(5,OUTPUT);                            //base



    pinMode(4,OUTPUT);                           //base
}



void loop() 

{


  o_p=analogRead(Sensor);


  o_p=map(o_p,550,0,0,100);


  if(o_p>70)
  {


  ledState = HIGH;


  digitalWrite(ledPin, ledState);

  }

  else

  {

  ledState = LOW;

  digitalWrite(ledPin, ledState);

  }
  

Serial.println(o_p);


Serial.println(distance);


  digitalWrite(trigPin,LOW);


  delay(2);


  digitalWrite(trigPin,HIGH);


  delay(2);


  digitalWrite(trigPin,LOW);


  duration=pulseIn(echoPin,HIGH);


  distance=(duration/58.2);


  if(distance<=5 && distance>0)

  {

    digitalWrite(22,LOW);


    digitalWrite(23,LOW);


    digitalWrite(6,LOW);


    digitalWrite(7,LOW);


  }


  else


  {
  
                incomingByte = Serial.read();
                Serial.print (incomingByte);
                if(incomingByte == 49){
                 Serial.println(" sent 0 Rotaing CW "); 
                 myservo.write(90); 
                }else if(incomingByte == 50){
                  Serial.println(" sent 180 Rotaing CCW "); 
                  myservo.write(70); 
                }else if(incomingByte == 51)
                {Serial.println(" sent 180 Rotaing CCW ");
                  myservo.write(95); 
                  Serial.println(" sent Stopped ");  
                }                
                else if(incomingByte == 52){
                 Serial.println(" sent 0 Rotaing CW "); 
                 ms.write(90); 
                }else if(incomingByte == 53){
                  Serial.println(" sent 180 Rotaing CCW "); 
                  ms.write(5); 
                }else if(incomingByte == 54){Serial.println(" sent 180 Rotaing CCW ");
                  ms.write(100); 
                  Serial.println(" sent Stopped ");  
                }
               else if(incomingByte == 119)
    {
      digitalWrite(22,LOW);
      digitalWrite(23,HIGH);
      digitalWrite(6,LOW);
      digitalWrite(7,HIGH);
    }
     else if(incomingByte == 115)
    {
      digitalWrite(22,HIGH);
      digitalWrite(23,LOW);
      digitalWrite(6,HIGH);
      digitalWrite(7,LOW);
    }
    else if(incomingByte == 97)
    {
      digitalWrite(22,LOW);
      digitalWrite(23,LOW);
      digitalWrite(6,LOW);
      digitalWrite(7,HIGH);
    }
    else if(incomingByte == 100)
    {
      digitalWrite(22,LOW);
      digitalWrite(23,HIGH);
      digitalWrite(6,LOW);
      digitalWrite(7,LOW); 
    }
     else if(incomingByte == 32)
  {
      

digitalWrite(22,LOW);


      digitalWrite(23,LOW);


      digitalWrite(6,LOW);


      digitalWrite(7,LOW);


      digitalWrite(4,LOW);


      digitalWrite(5,LOW);        
   }


    else if(incomingByte == 55)


    {


      digitalWrite(4,LOW);


      digitalWrite(5,HIGH);
    }


 
    else if(incomingByte == 56) 


  {
     
 digitalWrite(4,HIGH);


      digitalWrite(5,LOW);     
  }
                  
                else{
                  
                } 
  }                
}







## Bill of Material 

| S.No |  Material Used | Quantity |
|------|----------------|----------|
|  1   |  Foam Board(10 mm) |  ... |
|  2   | Metal Servo M995   |  2   |
|  3   |  Acrylic Sheet(4 mm) | ... |
| 4   | Cyanoacrylate Glue  | ... |
|  5  | Male to Male Jumper | ... | 
|   6  | Female to Male Jumper | ... |
|  7  | DC Motor (60 rpm)  |  1 |
|  8  | 2 Channel realy  |  1  |
|  9  |  Metal Sheet  | ... |
|  10  | Small L Clamps |  2 |
| 11   | bolts (2 mm)  |  1  | 


