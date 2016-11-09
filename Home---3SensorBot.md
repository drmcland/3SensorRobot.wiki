Welcome to the 3SensorRobot wiki!
The Code
Please note, I left a lot of serial printing which can be removed. 
I did this to troubleshoot as I went

/*
 DRM 
 This code will use 3 sensors to find a path.
 11/6/2016

 Issue - waiting to check if the center path is clear, 
 not checking side, caused the bot to get caught 
 Changing to a polling process. 
 
 Some of the code comes from the motor shield example
 Some comes for others, but the navigation, I can take credit for.

 If you like, please share, if not, share a lesson on not what to do

 Enjoy!
 
 HC-SR04 Ping distance sensor:
 VCC to arduino 5v 
 GND to arduino GND
 Echo to Arduino pin 7 
 Trig to Arduino pin 8
 
 */
// Sensor Right
#define echoPinRight A5 // Echo Pin
#define trigPinRight A4 // Trigger Pin


// Sensor Left
#define echoPinLeft A3 // Echo Pin
#define trigPinLeft A2 // Trigger Pin


// Sensor Center
#define echoPinCenter A1 // Echo Pin
#define trigPinCenter A0 // Trigger Pin



int maximumRange = 200; // Maximum range needed
int minimumRange = 0; // Minimum range needed
long duration, distance; // Duration used to calculate distance

int leftDistance = 0; //distance while checking left
int rightDistance = 0; // distance while checking right
int centerDistance = 0; // distance while checking forward

int blk = 0;

// For Motoro Shield 
#include <seeed_pwm.h>
#include <MotorDriver.h>
MotorDriver motor;




void setup() {
 Serial.begin (9600);
 //Right Sensor
 pinMode(trigPinRight, OUTPUT);
 pinMode(echoPinRight, INPUT);

// Left Sensor
 pinMode(trigPinLeft, OUTPUT);
 pinMode(echoPinLeft, INPUT);

// Center Sensor
 pinMode(trigPinCenter, OUTPUT);
 pinMode(echoPinCenter, INPUT);

motor.begin();   //Inits the motor driver

 }
void checkDistanceRight() {
/* The following trigPin/echoPin cycle is used to determine the
 distance of the nearest object by bouncing soundwaves off of it. */ 
 analogWrite(trigPinRight, 0); 
 delayMicroseconds(2); 

 analogWrite(trigPinRight, 255);
 delayMicroseconds(10); 
 
 analogWrite(trigPinRight, 0);
 duration = pulseIn(echoPinRight, 255);
 
 //Calculate the distance (in cm) based on the speed of sound.
 distance = duration/58.2;
 
 if (distance >= maximumRange || distance <= minimumRange){
 /* Send a negative number to computer and Turn LED ON 
 to indicate "out of range" */
 // Serial.println("-1"); //DEBUG UN REMARK
 }
 else {
 /* Send the distance to the computer using Serial protocol, and
 turn LED OFF to indicate successful reading. */
 //Serial.println(distance); //DEBUG UN REMARK
 //Delay 50ms before next reading.
 rightDistance = (distance + 0);
 delay(10);
 }
}

void checkDistanceLeft() {
/* The following trigPin/echoPin cycle is used to determine the
 distance of the nearest object by bouncing soundwaves off of it. */ 
 analogWrite(trigPinLeft, 0); 
 delayMicroseconds(2); 

 analogWrite(trigPinLeft, 255);
 delayMicroseconds(10); 
 
 analogWrite(trigPinLeft, 0);
 duration = pulseIn(echoPinLeft, 255);
 
 //Calculate the distance (in cm) based on the speed of sound.
 distance = duration/58.2;
 
 if (distance >= maximumRange || distance <= minimumRange){
 /* Send a negative number to computer and Turn LED ON 
 to indicate "out of range" */
 // Serial.println("-1"); //DEBUG UN REMARK
 }
 else {
 /* Send the distance to the computer using Serial protocol, and
 turn LED OFF to indicate successful reading. */
 //Serial.println(distance); //DEBUG UN REMARK
 //Delay 50ms before next reading.
 leftDistance = (distance + 0);
 delay(10);
 }
}

void checkDistanceCenter() {
/* The following trigPin/echoPin cycle is used to determine the
 distance of the nearest object by bouncing soundwaves off of it. */ 
 analogWrite(trigPinCenter, 0); 
 delayMicroseconds(2); 

 analogWrite(trigPinCenter, 255);
 delayMicroseconds(10); 
 
 analogWrite(trigPinCenter, 0);
 duration = pulseIn(echoPinCenter, 255);
 
 //Calculate the distance (in cm) based on the speed of sound.
 distance = duration/58.2;
 
 if (distance >= maximumRange || distance <= minimumRange){
 /* Send a negative number to computer and Turn LED ON 
 to indicate "out of range" */
 // Serial.println("-1"); //DEBUG UN REMARK
 }
 else {
 /* Send the distance to the computer using Serial protocol, and
 turn LED OFF to indicate successful reading. */
 //Serial.println(distance); //DEBUG UN REMARK
 //Delay 50ms before next reading.
 centerDistance = (distance + 0);
 delay(10); //changed from 50
 }
}


void checkPath () {
  checkDistanceLeft();
//  Serial.println("Left Distance");
//  Serial.print(leftDistance);
//  Serial.println("");
  delay(10); // 10 milli second delay
  checkDistanceCenter ();
//  Serial.println("Center Distance");
//  Serial.print(centerDistance);
//  Serial.println("");
  delay (10); // 10 milli second delay
  checkDistanceRight ();
//  Serial.println("Right Distance");
//  Serial.print(rightDistance);
//  Serial.println("");
  delay (10); // 10 milli second delay
  }

 
void navigatePath () {
  if (leftDistance <= 20 && rightDistance >=20) {
      motorsRight();
      delay(10);
      checkPath();
 }
  else if (rightDistance <= 20 && leftDistance >= 20) {
      motorsLeft();
      delay(10);
      checkPath ();
 }
  if (centerDistance <= 20 && leftDistance >=20) {
    motorsLeft ();
    delay (10);
 }
    else if (centerDistance <=20 && rightDistance >=20) {
    motorsRight ();
    delay(10);
 }
    if (centerDistance <=20 && rightDistance <=20 && leftDistance <=20) {
    motorsReverse ();
    delay (10);
    checkPath ();  
 }
  else  
    {
    motorsForward ();
    delay (10);
    checkPath;
    }
  }
     
void motorsForward () {
  motor.speed(0,100);
  motor.speed(1,100);
  Serial.println ("Motors--------Forward");
  checkPath(); //last add
  //do more stuff
}

void motorsReverse (){
 motor.speed(0,-100); 
 motor.speed(1,-100); 
 Serial.println ("Motors-----Reverse"); 
 delay (1000);
 int blk = 0;
 checkPath ();
// do stuff
}

void motorsStop () {
  motor.brake(0);
  motor.brake(0);
  Serial.println ("Stop");
  //do more stuff
}

void motorsLeft () {
  motor.brake(0);
  motor.speed(1, 100);
  Serial.println ("Left Turn");
  delay(500); // travel for .5 sec....
  // do more stuff
}

void motorsRight () {
  motor.speed(0, 100);
  motor.brake(1);
  Serial.println ("Right Turn");
  delay(500); // travel for .5 sec....
  // do more stuff
}


void loop () {
    checkPath ();
    navigatePath();
    //checkpath (); //removed for performance
  }
 



