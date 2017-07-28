The Crowtail- Light Sensor module incorporates a light dependent resistor(LDR), is a commonly used sensor in a wide variety of applications from DIY projects to industrial automation. Typically, the resistance of the LDR or Photo resistor will decrease when the ambient light intensity increase. This means that the output signal from this module will be HIGH in bright light, and LOW in the dark.

![](https://www.elecrow.com/wiki/images/thumb/1/16/Crowtail-_Light_Sensor.JPG/400px-Crowtail-_Light_Sensor.JPG)

Feature:

Easy to use light sensor module.

Resistance decrease as luminance increase.

Specification:

Follow these simple steps to build a Crowtail circuit using the light sensor:
1.Hardware Connection

![](https://www.elecrow.com/wiki/images/thumb/6/67/Lightcontrol.jpg/600px-Lightcontrol.jpg)

2.Upload the following sample sketch to make the LED turn ON and OFF based on input from the light sensor:

const int light=A0;
const int ledPin=5;
int sensorValue = 0;
const int thresholdvalue=100; //The threshold for which the LED should turn on. 
void setup()
{
 pinMode(ledPin,OUTPUT);  //Set the LED on Digital 5 as an OUTPUT
 Serial.begin(9600);     //Start the Serial connection
}
void loop()
{
  sensorValue = analogRead(light);
  if(sensorValue<thresholdvalue)
 {
   digitalWrite(ledPin,HIGH);
 }
 else
 {
 digitalWrite(ledPin,LOW);
 }
  Serial.print("light sensor = " );
 Serial.println(sensorValue); 
 delay(500);
}

3. When the light value lower than 100, the LED will lights up:

![](https://www.elecrow.com/wiki/images/thumb/5/50/Light_Sensor_result1.jpg/600px-Light_Sensor_result1.jpg)

![](https://www.elecrow.com/wiki/images/thumb/8/88/Light_Sensor_result2.jpg/600px-Light_Sensor_result2.jpg)




