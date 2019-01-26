<br>
<br>

## Base Examples

Base Examples for using ESP-DASH. I highly suggest you to see the examples provided in Library to see how it works. It's pretty much self-explanatory. You basically create a AsyncWebServer Instance and pass it to ESPDash (`ESPDash.init();`) for further handling. 

#### For ESP8266:
```
#include <Arduino.h>
#include <ESP8266WiFi.h>
#include <ESPAsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <ESPDash.h>

AsyncWebServer server(80);

const char* ssid = ""; // Your WiFi SSID
const char* password = ""; // Your WiFi Password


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
    
    server.begin();
}

void loop() {

}

```


#### For ESP32:

```

#include <Arduino.h>
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <ESPDash.h>

AsyncWebServer server(80);

const char* ssid = ""; // Your WiFi SSID
const char* password = ""; // Your WiFi Password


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
    
    server.begin();
}

void loop() {

}

```

<br>

## How to add Cards?

All Cards have `ID` and `NAME` fields. You should make sure that ID of every Card is unique and you should also store the ID to call future methods.

<br>

#### Number Card:

`ESPDash.addNumberCard(const char* id, const char* name, int value);`  
* id -> Unique ID for your Card
* name -> Name which you want to display on dashboard
* value -> Value of Card (int)

<br>

#### Temperature Card:

`ESPDash.addTemperatureCard(const char* id, const char* name, int type, int value);`  
* id -> Unique ID for your Card
* name -> Name which you want to display on dashboard
* type -> Type of Temperature Card [`0` - °C, `1` - °F, `2` - K, `3` - °R, `4` - °De, `5` - °N]
* value -> Value of Card (int)

<br>

#### Humidity Card:

`ESPDash.addHumidityCard(const char* id, const char* name, int value);`  
* id -> Unique ID for your Card
* name -> Name which you want to display on dashboard
* value -> Value of Card (int) [ `0` to `100`]

<br>

#### Status Card:

`ESPDash.addStatusCard(const char* id, const char* name, int value);`  
* id -> Unique ID for your Card
* name -> Name which you want to display on dashboard
* value -> Value of Card (int) [ `0` - cross, `1` - tick, `2` - warning, `3` - paused]

<br>

#### Button Card:

`ESPDash.addButtonCard(const char* id, const char* name);`  
* id -> Unique ID for your Card
* name -> Name which you want to display on dashboard

<br>

#### Line Chart:
`ESPDash.addLineChart(const char* id, const char* name, int[] x_axis, int x_axis_size, const char* y_axis_name, int[] y_axis, int y_axis_size);`

* id -> Unique ID for your Card
* name -> Name which you want to display on dashboard
* x_axis -> Can be a String or Integer Array -> Size (length of Array) should be same as of Y Axis
* x_axis_size -> Length of x_axis Array
* y_axis_name -> Name of Y Axis Data
* y_axis -> Integer Only Array for Y Axis on Line Chart
* y_axis_size -> Size of y_axis array

<br>
<br>