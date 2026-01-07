#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// Pins for Raspberry Pi Pico
#define SOURCE_PIN 5       // GP5
#define SENSE_PIN 26       // GP26 (ADC0)
#define BUZZER_PIN 8       // GP8

float readRawVoltage() {
  digitalWrite(SOURCE_PIN, HIGH);
  delay(10);
  int adc = analogRead(SENSE_PIN);
  digitalWrite(SOURCE_PIN, LOW);
  return (adc * 3.3) / 65535.0; // Pico ADC is 12-bit (0-65535) and 3.3V reference
}

void showSplash() {
  display.clearDisplay();
  display.setTextColor(WHITE);
  display.setTextSize(2);
  display.setCursor(28, 24);
  display.println("SKYLAB");
  display.display();
  delay(2000);
}

void setup() {
  pinMode(SOURCE_PIN, OUTPUT);
  digitalWrite(SOURCE_PIN, LOW);

  pinMode(BUZZER_PIN, OUTPUT);  // Set buzzer pin

  // Initialize I2C for Pico
  Wire.begin(); // uses default SDA = GP0, SCL = GP1

  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  showSplash();
}

void loop() {
  float raw = readRawVoltage();
  float gr = raw;

  display.clearDisplay();
  display.setTextColor(WHITE);

  // -------- GR VALUE --------
  display.setTextSize(2);
  display.setCursor(10, 8);

  if (raw > 4.5) {
    gr = 0.000;
  }

  display.print("GR ");
  display.print(gr, 3);

  // -------- STATUS --------
  display.setTextSize(2);
  display.setCursor(22, 36);

  // SHORT detect and beep
  if (raw > 4.5) {
    display.println("----");   // no probe
    digitalWrite(BUZZER_PIN, LOW);
  }
  else if (raw < 0.05) {
    display.println("SHORT");
    digitalWrite(BUZZER_PIN, HIGH);   // beep
    delay(200);                        // beep duration
    digitalWrite(BUZZER_PIN, LOW);     // turn off
  }
  else if (raw > 1.2) {
    display.println("OL");
    digitalWrite(BUZZER_PIN, LOW);
  }
  else {
    display.println("OK");
    digitalWrite(BUZZER_PIN, LOW);
  }

  display.display();
  delay(300);
}
