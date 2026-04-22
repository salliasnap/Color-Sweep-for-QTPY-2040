# Color-Sweep-for-QTPY-2040
Another Color Sweep

#include <Adafruit_NeoPixel.h>

const int NUM_PIXELS = 20;
const int DATA_PIN = A0;  // QT Py RP2040: A0 = GPIO 26
const bool SWEEP_FORWARD = true;

const int SWEEP_LENGTH = 6;
const int GAP_LENGTH = 6;
const int TRANSITION_LENGTH = 6;
const uint8_t MAX_BRIGHTNESS = 100;
const int SWEEP_SPEED = 120;
const int GAMMA = 1;

// QT Py RP2040 is 3.3V logic — NEO_GRB + NEO_KHZ800 is correct for standard NeoPixels
Adafruit_NeoPixel strip(NUM_PIXELS, DATA_PIN, NEO_GRB + NEO_KHZ800);

const float START_H = 150.0;   // cyan
const float END_H   = 200.0;   // magenta
const float SATURATION = 1.0;
const float VALUE = 1.0;

int sweepOffset = 0;

uint32_t hsvToRgb(float h, float s, float v) {
  float c = v * s;
  float x = c * (1 - fabs(fmod(h / 60.0, 2) - 1));
  float m = v - c;
  float r, g, b;

  if (h < 60)       { r = c; g = x; b = 0; }
  else if (h < 120) { r = x; g = c; b = 0; }
  else if (h < 180) { r = 0; g = c; b = x; }
  else if (h < 240) { r = 0; g = x; b = c; }
  else if (h < 300) { r = x; g = 0; b = c; }
  else              { r = c; g = 0; b = x; }

  return strip.Color(
    (uint8_t)((r + m) * 255),
    (uint8_t)((g + m) * 255),
    (uint8_t)((b + m) * 255)
  );
}

void setup() {
  strip.begin();
  strip.clear();
  strip.show();
}

void loop() {
  strip.clear();

  int patternLength = SWEEP_LENGTH + GAP_LENGTH;

  for (int i = 0; i < NUM_PIXELS; i++) {
    int physicalIndex = SWEEP_FORWARD ? i : (NUM_PIXELS - 1 - i);

    int relativePos = (physicalIndex - sweepOffset) % patternLength;
    if (relativePos < 0) relativePos += patternLength;

    if (relativePos < SWEEP_LENGTH) {
      float tColor = (SWEEP_LENGTH > 1) ? (float)relativePos / (SWEEP_LENGTH - 1) : 0.0;

      float delta = END_H - START_H;
      if (fabs(delta) > 180) {
        if (delta > 0) delta -= 360;
        else delta += 360;
      }

      float h = START_H + delta * tColor;
      if (h < 0) h += 360;
      if (h >= 360) h -= 360;

      float brightness = MAX_BRIGHTNESS;

      if (relativePos < TRANSITION_LENGTH) {
        float t = (float)relativePos / TRANSITION_LENGTH;
        float eased = 0.5 * (1.0 - cos(t * PI));
        brightness *= pow(eased, GAMMA);
      }
      else if (relativePos >= SWEEP_LENGTH - TRANSITION_LENGTH) {
        float t = (float)(SWEEP_LENGTH - 1 - relativePos) / TRANSITION_LENGTH;
        if (t < 0) t = 0;
        float eased = 0.5 * (1.0 - cos(t * PI));
        brightness *= pow(eased, GAMMA);
      }

      uint32_t color = hsvToRgb(h, SATURATION, VALUE * brightness / 255.0);
      strip.setPixelColor(i, color);
    }
  }

  strip.show();
  sweepOffset = (sweepOffset + 1) % patternLength;
  delay(SWEEP_SPEED);
}

// if you want to have a word with the idiot that made this code: @dammitsallia on instagram
