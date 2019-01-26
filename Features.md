## What can ESP-DASH do?

With V2 of ESP-DASH, The focus of library was shifted from 'being in control of everything' to a 'UI only' Library, which means that ESP-DASH now doesn't control WiFi and OTA Updates for your microcontroller. It can now provide:

#### Real-time Updates
Whenever you change value of any card on your microcontroller via `ESPDash.update****()` command, It sends a update event to all dashboards connected to it via Websocket. Which in return updates relevant card in real-time.
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/lineChart.gif" width="350px">


#### Number Cards
Library has a Number Card to display integer values.
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/numberCard.gif" width="250px">

#### Temperature Card of 6 Types
Library includes 6 Types of Temperature Cards which provide different symbols according to your use case.
Currently it contains: `°C [Celsius]` - `°F [Fahrenheit]` - `K [Kelvin]` - `°R [Rakine]` - `°De [Delisle]` - `°N [Newton]`
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/temperatureCard.gif" width="250px">

#### Humidity Cards
It has Humidity Card which value can be 0 to 100. `%` is automatically added.
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/humidityCard.gif" width="250px">

#### Status Card of 4 Types
It has Status Card which can show different status of your code. Currently 4 types are included - `false`, `true`, `warning`, `paused`
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/statusCard.gif" width="250px">

#### Button Card for User Input
It contains a tactile UI Button which can be used to provide some user input and make your code work according to that specific button's ID.
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/buttonCard.png" width="250px">

#### Line Charts
Version 2 contains graphing support and Line chart is added for a good start. More graphs will be added with time.
<br>
<br>
<img src="https://github.com/ayushsharma82/ESP-DASH/blob/master/docs/img/lineChart.gif" width="250px">

