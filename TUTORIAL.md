# How the code works

This repo is a collection of 14 separate, independent IoT mini-projects for ESP32/ESP8266, each from its own YouTube video. Most follow the same two patterns: either a **Blynk** project (reads a sensor, pushes the value to the Blynk cloud app over WiFi) or a **standalone web server** (the ESP32/ESP8266 hosts its own webpage, no cloud account needed). A couple use WhatsApp alerts via the CallMeBot API instead.

> ⚠️ **Security note:** several of these sketches have the author's real WiFi password and Blynk auth token hard-coded at the top of the file (not placeholders). If you reuse this code, **replace those with your own WiFi credentials and your own free Blynk auth token** (get one from the Blynk app when you create a new device) — don't keep someone else's real password/token in code you upload or share.

## 1. ESP32 Webserver Relay Control
No cloud service — the ESP32 itself hosts a tiny webpage (`WebServer` library) with a single ON/OFF button that toggles a relay on pin 5. Clicking the button fires an AJAX request to `/toggle`, which flips `relayState`, drives the relay pin, and returns the new state as plain text so the button's color/label updates without reloading the page.

## 2. Arduino_ESP32_CAM
Turns an ESP32-CAM into a live video page (`AsyncWebServer` + `AsyncWebSocket`): the camera captures JPEG frames (`esp_camera_fb_get()`) and streams each one over a WebSocket to any connected browser, which displays them as an `<img>` using `URL.createObjectURL()` — essentially a simple MJPEG-over-WebSocket viewer. A slider on the page also lets you set an LED flashlight's brightness via `ledcWrite()` and a `/controlFlashlight?value=` request. Built here for a "Fish Feeding Boat" camera view; runs its own WiFi access point (`WiFi.softAP`) rather than joining your home network.

## 3. Current Sensor with ESP32 and Blynk (ACS712)
Reads an ACS712 AC current sensor and averages 100 samples (`ACS.mA_AC()`) per reading for a stable value, subtracts a `calibration_factor` to zero out sensor noise, and pushes the result (in mA) to Blynk virtual pin V0.

## 4. DS18B20 Temperature Sensor with Blynk
A OneWire DS18B20 digital temperature sensor is polled every 500ms via a `BlynkTimer`, converting Celsius to Fahrenheit and sending both to Blynk (V0/V1).

## 5. IoT Based Energy Meter using ESP32
Combines an ACS712 current sensor and a ZMPT101B AC voltage sensor to compute real power (`watt = voltage × current`) and accumulate energy use over time into kWh, which is **saved to EEPROM** every loop (`EEPROM.writeFloat`) so the running total survives a power cycle/reboot. Also drives a 16×2 I2C LCD showing live voltage/current/power/units, and syncs 4 Blynk virtual pins (V0–V3).

## 6. IoT Based Patient Health Monitor
Combines three sensors on one ESP32: a MAX30100 pulse oximeter (heart rate + SpO2, read continuously in `loop()` and reported once a second), a DS18B20 for body temperature, and a DHT11 for ambient room temperature (both read every 3 seconds via `BlynkTimer`). All four values go to separate Blynk virtual pins.

## 7. IoT Weather Station (ESP32 / ESP8266 variants)
Each board runs its own WiFi access point (`WiFi.softAP`) and a small built-in webpage showing live DHT11 temperature/humidity, with a friendly text comment ("Stay hydrated", "dress warm", etc.) chosen by simple `if` thresholds on the temperature. No Blynk/cloud needed — you connect your phone directly to the ESP's own WiFi network and open its IP in a browser.

## 8. IoT Weight Sensor with Blynk (HX711 load cell)
Reads a load cell via an HX711 amplifier. `calibration_factor` scales the raw reading into kilograms — the comments describe the standard HX711 calibration process (tare with no weight, then adjust the factor against a known weight until the displayed value matches). Sends the weight to two Blynk virtual pins continuously.

## 9. Pulse Oximeter MAX30100 using ESP32 and Blynk
Same MAX30100 heart-rate/SpO2 sensor as project 6, but standalone, and also shown live on an attached SSD1306 OLED screen (large font) in addition to being pushed to Blynk.

## 10. Soil Moisture Monitor (Smart Irrigation)
Reads an analog soil moisture sensor and maps the raw ADC reading (0–4095) to a 0–100% scale (inverted, since these sensors read *lower* resistance/value in wetter soil), sending it to a Blynk gauge once a second — the basis for an automatic plant-watering system (the actual pump/relay trigger logic isn't wired up in this sketch, just the moisture readout).

## 11. Water Level Monitor
Uses an ultrasonic distance sensor (trig/echo pins) to measure the empty space above the water in a tank, then converts that into a fill percentage: `percentage = ((tankDepth - distance) / tankDepth) × 100`, clamped to 0–100 and sent to Blynk once a second. `tankDepth` (in cm) must be set to your own tank's actual depth.

## 12. LED Control with WhatsApp Message
Uses the `ThingESP` library/app (not Blynk) so a LED can be switched on/off by typing `"on"`/`"off"`/`"led status"` as a chat message from the ThingESP app (which can itself be driven via WhatsApp-style chat commands). `HandleResponse()` is the callback that matches the incoming text command, and the LED's last state is saved to EEPROM so it's restored correctly after a reboot.

## 13. Send Fire Alert in WhatsApp using ESP32
Watches a digital fire/flame sensor pin; when it goes HIGH, sounds a buzzer and calls `sendAlert()`, which — exactly like the `Fire-Fighting-Robot-with-WhatsApp-Alert` repo — builds a CallMeBot WhatsApp API URL (`https://api.callmebot.com/whatsapp.php?phone=...&apikey=...&text=...`) and does an HTTP POST to it. Sends one "system ready" message on boot, and a repeated "Fire Detected" alert for as long as the sensor stays triggered.

## 14. DHT11 Blynk ESP8266
A DHT11 temperature/humidity sensor on a NodeMCU (ESP8266), displayed on a 16×2 I2C LCD and also pushed to Blynk every 2 seconds (V0 = temperature, V1 = humidity).

## General setup notes for any of these
1. Install the libraries the specific sketch includes (`BlynkSimpleEsp32`/`BlynkSimpleEsp8266`, `DHT`, `OneWire` + `DallasTemperature`, `HX711`, `ACS712`, `ZMPT101B`, `MAX30100_PulseOximeter`, `LiquidCrystal_I2C`, `ThingESP`, `UrlEncode`, as needed).
2. Replace the WiFi `ssid`/`pass` with your own network.
3. For any Blynk project, create your own device in the Blynk app and replace `BLYNK_TEMPLATE_ID` / `BLYNK_TEMPLATE_NAME` / `BLYNK_AUTH_TOKEN` with the ones it gives you.
4. For the WhatsApp alert projects, get your own CallMeBot API key by messaging their bot once on WhatsApp (see callmebot.com).
