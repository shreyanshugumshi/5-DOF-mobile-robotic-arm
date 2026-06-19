# 5-DOF-mobile-robotic-arm

#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();

// ================= SERVO SETTINGS =================
#define SERVOMIN 110
#define SERVOMAX 530

// ================= JOYSTICKS =================
#define JOY1_X A0
#define JOY1_Y A1
#define JOY1_SW 2

#define JOY2_X A2
#define JOY2_Y A3
#define JOY2_SW 3

// ================= SERVO CHANNELS =================
#define SHOULDER_SERVO 1
#define ELBOW_SERVO 2
#define WRIST_SERVO 3
#define GRIPPER_SERVO 5

// ================= MOTOR PINS (L298N) =================
#define IN1 8
#define IN2 9
#define IN3 10
#define IN4 11
#define ENA 5
#define ENB 6

// ================= SERVO ANGLES =================
float shoulderAngle = 90;
float elbowAngle = 90;
float wristAngle = 90;
float gripperAngle = 90;

// ================= FUNCTIONS =================
int angleToPulse(int angle) {
  return map(angle, 0, 180, SERVOMIN, SERVOMAX);
}

// -------- MOTOR CONTROL --------
void forward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void backward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void left() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void right() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void stopCar() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

// ================= SETUP =================
void setup() {
  Serial.begin(9600);  // Bluetooth (HC-05)

  pwm.begin();
  pwm.setPWMFreq(50);

  pinMode(JOY1_SW, INPUT_PULLUP);
  pinMode(JOY2_SW, INPUT_PULLUP);

  // Motor pins
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  analogWrite(ENA, 200); // speed
  analogWrite(ENB, 200);

  stopCar();
}

// ================= LOOP =================
void loop() {

  // ===== BLUETOOTH CAR CONTROL =====
  if (Serial.available()) {
    char cmd = Serial.read();

    if (cmd == 'F') forward();
    else if (cmd == 'B') backward();
    else if (cmd == 'L') left();
    else if (cmd == 'R') right();
    else if (cmd == 'S') stopCar();
  }

  // ===== JOYSTICK ARM CONTROL =====
  int j1x = analogRead(JOY1_X);
  int j1y = analogRead(JOY1_Y);
  int j2x = analogRead(JOY2_X);
  int j2y = analogRead(JOY2_Y);

  int targetShoulder = map(j1x, 0, 1023, 20, 160);
  int targetElbow = map(j1y, 0, 1023, 30, 150);
  int targetWrist = map(j2x, 0, 1023, 20, 160);
  int targetGripper = map(j2y, 0, 1023, 40, 140);

  // Smooth motion (low-pass filter)
  shoulderAngle = 0.8 * shoulderAngle + 0.2 * targetShoulder;
  elbowAngle = 0.8 * elbowAngle + 0.2 * targetElbow;
  wristAngle = 0.8 * wristAngle + 0.2 * targetWrist;
  gripperAngle = 0.8 * gripperAngle + 0.2 * targetGripper;

  // Home position
  if (digitalRead(JOY1_SW) == LOW) {
    shoulderAngle = 90;
    elbowAngle = 90;
  }

  // Quick grip
  if (digitalRead(JOY2_SW) == LOW) {
    gripperAngle = 60;
  }

  // Send to servos
  pwm.setPWM(SHOULDER_SERVO, 0, angleToPulse(shoulderAngle));
  pwm.setPWM(ELBOW_SERVO, 0, angleToPulse(elbowAngle));
  pwm.setPWM(WRIST_SERVO, 0, angleToPulse(wristAngle));
  pwm.setPWM(GRIPPER_SERVO, 0, angleToPulse(gripperAngle));

  delay(20);
}