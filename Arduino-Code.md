#include <ESP32Servo.h>

Servo mg996r;

// -------- PIN DEFINITIONS --------
#define IR_SENSOR_PIN 32
#define SERVO_PIN 25

// L298N Motor A (30 RPM)
#define IN1 27
#define IN2 14

// L298N Motor B (Toy DC Motor)
#define IN3 12
#define IN4 13

bool motorsRunning = false;

void setup() {
  Serial.begin(115200);

  pinMode(IR_SENSOR_PIN, INPUT);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  // Attach servo (ESP32Servo library)
  mg996r.setPeriodHertz(50);             // Standard servo frequency
  mg996r.attach(SERVO_PIN, 500, 2400);   // Min & Max pulse width

  stopMotors();
  mg996r.write(90);  // Servo stop for continuous rotation
}

void loop() {
  int irState = digitalRead(IR_SENSOR_PIN);

  // Object detected (LOW)
  if (irState == LOW && !motorsRunning) {
    motorsRunning = true;
    Serial.println("Object detected!");

    runMotors();
    rotateServoContinuously();

    delay(10000);  // Run motors for 10 seconds

    stopMotors();
    mg996r.write(90);  // Stop servo

    motorsRunning = false;
    Serial.println("Motors stopped");
  }
}

// -------- FUNCTIONS --------
void runMotors() {
  // Motor A
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  // Motor B
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void stopMotors() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void rotateServoContinuously() {
  // For continuous rotation servo:
  // 0 = full speed one direction
  // 90 = stop
  // 180 = full speed opposite direction

  mg996r.write(0);       // Start rotating
  delay(2000);            // 0 → 180 in ~2 sec
  mg996r.write(180);     // Rotate opposite
  delay(2000);            // 180 → 0 in ~2 sec
  mg996r.write(90);      // Stop
}