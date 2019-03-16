Before you upload any sketch containing ESP-DASH Library, Please upload the SPIFFS files to your relevant board (ESP8266 / ESP32). Uploading SPIFFS is only necessary for the first time or when you erase SPIFFS manually. 


#### To Upload SPIFFS in ESP8266:
1. Install https://github.com/esp8266/arduino-esp8266fs-plugin/releases
2. Restart Arduino IDE
3. Open "ESP8266_SPIFFS_UPLOAD" Example and connect your ESP8266 to PC
4. Click Tools -> Flash Size: -> Select "4M (3M SPIFFS)" -- (Your Flash Chip size depends on your menufacturer of your module. Please check the flash chip size and select the relevant option according to your Module.)
5. Click - Tools -> ESP8266 Sketch Data Upload
6. Finish. You need to upload spiffs for the first time only. ( or when you erase SPIFFS again ) 


#### To Upload SPIFFS in ESP32:
1. Install https://github.com/me-no-dev/arduino-esp32fs-plugin/releases/
2. Restart Arduino IDE
3. Open this "ESP32_SPIFFS_UPLOAD" and connect your ESP32 to PC
4. Click Tools -> Flash Size: -> Select "4M (3M SPIFFS)" -- (Your Flash Chip size depends on your menufacturer of your module. Please check the flash chip size and select the relevant option according to your Module.)
5. Click - Tools -> ESP32 Sketch Data Upload
6. Finish. You need to upload spiffs for the first time. ( or when you erase SPIFFS again ) 
