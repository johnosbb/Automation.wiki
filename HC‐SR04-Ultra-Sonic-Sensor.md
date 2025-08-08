# HC-SR04

![image](https://github.com/user-attachments/assets/fbe69793-e559-46c0-aa6c-569cce6d08dd)

| Operating Voltage | 5V DC |
|-- | --|
|Operating Current | 15mA |
|Operating Frequency | 40KHz |
|Min Range | 2cm / 1 inch |
|Max Range | 400cm / 13 feet |
|Accuracy | 3mm |
|Measuring Angle | <15° |
|Dimension | 45 x 20 x 15mm |

![image](https://github.com/user-attachments/assets/f22c1c9f-2a62-4547-9384-48f18c1f42f4)


```C
*/
// defines pins numbers
const int trigPin = 9;
const int echoPin = 10;
// defines variables
long duration;
int distance;
void setup() {
  pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
  pinMode(echoPin, INPUT); // Sets the echoPin as an Input
  Serial.begin(9600); // Starts the serial communication
}
void loop() {
  // Clears the trigPin
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  // Sets the trigPin on HIGH state for 10 micro seconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  // Reads the echoPin, returns the sound wave travel time in microseconds
  duration = pulseIn(echoPin, HIGH);
  // Calculating the distance
  distance = duration * 0.034 / 2;
  // Prints the distance on the Serial Monitor
  Serial.print("Distance: ");
  Serial.println(distance);
}
```


## Using the NewPing Library

```C
#include <NewPing.h>

#define TRIGGER_PIN  9
#define ECHO_PIN     10
#define MAX_DISTANCE 400 // Maximum distance we want to measure (in centimeters).


NewPing sonar(TRIGGER_PIN, ECHO_PIN, MAX_DISTANCE); // NewPing setup of pins and maximum distance.

void setup() {
  Serial.begin(9600);
}

void loop() {
  delay(50);                    // Wait 50ms between pings (about 20 pings/sec). 29ms should be the shortest delay between pings.

  int distance = sonar.ping_cm(); // Send ping, get distance in cm and print result (0 = outside set distance range)

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println("cm");
}
```

<img width="1126" height="505" alt="image" src="https://github.com/user-attachments/assets/9de180c6-6495-4cb5-b00a-a324442c6c24" />

<img width="1430" height="705" alt="image" src="https://github.com/user-attachments/assets/5d2b37b9-c06a-4797-b75a-2ba511962693" />

