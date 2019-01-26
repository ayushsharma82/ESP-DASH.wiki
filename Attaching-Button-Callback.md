In ESP-DASH, We have a button card where user input is sent back to your microcontroller. This happens in the form of a callback function.

#### To Create a callback function:

Create a function in your section

```
void btnCallback(const char* id){
  Serial.println("Button pressed on Dash, ID - "+String(id));
}
```

There what we have done here is that we have created a function which has a variable `id` which will represent the ID of button which was clicked on Dashboard. but we are not finished yet... To Complete this, we have to reference this `btnCallback` function which we just created to ESPDash. (You don't need to create multiple functions for different buttons, All buttons will invoke this function with their respective ID)

#### To reference the Function:

Add this line of code under `ESPDash.init` in your code.

`ESPDash.attachButtonClick(btnCallback);`


##### That's all!

This will reference your so created function with ESPDash for further callbacks.

Now, to test this here is the full example code:


##### For ESP8266:

```
#include <Arduino.h>
#include <ESP8266WiFi.h>
#include <ESPAsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <ESPDash.h>

AsyncWebServer server(80);

const char* ssid = ""; // Your WiFi SSID
const char* password = ""; // Your WiFi Password


void btnCallback(const char* id){
  Serial.println("Button pressed on Dash, ID - "+String(id));
}


void setup() {
    Serial.begin(115200);
    WiFi.mode(WIFI_STA);
    WiFi.begin(ssid, password);
    if (WiFi.waitForConnectResult() != WL_CONNECTED) {
        Serial.printf("WiFi Failed!\n");
        return;
    }
    Serial.print("IP Address: ");
    Serial.println(WiFi.localIP());
    
    ESPDash.init(server);   // Initiate ESPDash and attach your Async webserver instance
    ESPDash.attachButtonClick(btnCallback);
    // Add Respective Cards
    ESPDash.addButtonCard("btn1", "Button 1");
    ESPDash.addButtonCard("btn2", "Button 2");
    
    server.begin();
}

void loop() {

}

```


##### For ESP32:

```
#include <Arduino.h>
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <ESPDash.h>

AsyncWebServer server(80);

const char* ssid = ""; // Your WiFi SSID
const char* password = ""; // Your WiFi Password


void btnCallback(const char* id){
  Serial.println("Button pressed on Dash, ID - "+String(id));
}


void setup() {
    Serial.begin(115200);
    WiFi.mode(WIFI_STA);
    WiFi.begin(ssid, password);
    if (WiFi.waitForConnectResult() != WL_CONNECTED) {
        Serial.printf("WiFi Failed!\n");
        return;
    }
    Serial.print("IP Address: ");
    Serial.println(WiFi.localIP());
    
    ESPDash.init(server);   // Initiate ESPDash and attach your Async webserver instance
    ESPDash.attachButtonClick(btnCallback);
    // Add Respective Cards
    ESPDash.addButtonCard("btn1", "Button 1");
    ESPDash.addButtonCard("btn2", "Button 2");
    
    server.begin();
}

void loop() {

}

```