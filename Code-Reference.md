### Setup

`void init(AsyncWebServer& server);` 

Takes a valid AsyncWebServer Instance and sets routes & Websocket for communication.

<br>

`void disableStats();`

Disables Stats Page and Reboot on dashboard.

<br>

### Adding Cards


##### Number Card

`void addNumberCard(const char* _id, const char* _name);`

Adds Number Card with Default Value of `0`

<br>

`void addNumberCard(const char* _id, const char* _name, int _value);`

Adds Number Card with custom value.

<br>

##### Temperature Card

`void addTemperatureCard(const char* _id, const char* _name, int _type);`

Adds Temperature Card with custom Type and default value of `0`.

##### Types:
* `0` - °C [Celsius] 
* `1` - °F [Fahrenheit]
* `2` - K [Kelvin]
* `3` - °R [Rakine] 
* `4` - °De [Delisle]
* `5` - °N [Newton]


<br>

`void addTemperatureCard(const char* _id, const char* _name, int _type, int _value);`

Adds Temperature Card with custom Type and custom Value.

<br>

##### Humidity Card

`void addHumidityCard(const char* _id, const char* _name);`

Adds Humidity Card with default value of `0`.

<br>

`void addHumidityCard(const char* _id, const char* _name, int _value);`

Adds Humidity Card with custom value.

<br>

##### Status Card

`void addStatusCard(const char* _id, const char* _name);`

Adds Status Card with default type.

<br>

`void addStatusCard(const char* _id, const char* _name, int _type);`

Adds Status Card with custom type.

##### Types:
* `0` - false 
* `1` - true
* `2` - warning
* `3` - paused

<br>

`void addStatusCard(const char* _id, const char* _name, bool _type);`

Adds Status Card with Boolean type, which means value would be parsed as `false` -> `0` and `true` -> `1`.

<br>

##### Button Card

`void addButtonCard(const char* _id, const char* _name);`

Adds a Button on dashboard with provided ID.

<br>

##### Line Chart

```
void addLineChart(const char* _id, const char* _name, int _x_axis_value[], int _x_axis_size, const char* _y_axis_name, int _y_axis_value[], int _y_axis_size);
```

Adds a Line Chart with custom Integer X Axis and Integer Y Axis.

<br>

```
void addLineChart(const char* _id, const char* _name, String _x_axis_value[], int _x_axis_size, const char* _y_axis_name, int _y_axis_value[], int _y_axis_size);
```

Adds a Line chart with custom String X Axis and Integer Y Axis.

