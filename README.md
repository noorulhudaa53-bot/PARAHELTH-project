**PARAHELTH : IoT Health Monitoring System:**



A real-time IoT-based patient health monitoring system that tracks 

vital signs and sends alerts when readings go abnormal.



**What it does:**

* Monitors Blood Pressure, Oxygen Level (SpO2), Body Temperature, 

&#x20;    Room Temperature and Humidity in real-time

* Sends live readings to Blynk mobile app via WiFi
* Buzzer alert triggers when any reading goes out of normal range
* Data displayed on both Blynk Cloud Server and mobile app



**Hardware Components:**

* ESP32 microcontroller
* MAX30100 sensor (Blood Pressure + Oxygen)
* LM35 sensor (Body Temperature)
* DHT11 sensor (Room Temperature + Humidity)
* Buzzer (alert system)
* Breadboard
* Male/Female jumper wires



**Software \& Platform:**

* &#x20;Arduino IDE
* &#x20;Blynk IoT Platform
* &#x20;Blynk Cloud Server
* &#x20;Blynk Mobile App



**How it Works:**

1\. Sensors collect patient vital signs continuously

2\. ESP32 processes the data

3\. Data sent to Blynk Cloud via WiFi

4\. Live readings visible on Blynk mobile app

5\. Buzzer triggers automatically if any reading is abnormal



**Tech Stack:**

* &#x20;C++ (Arduino)
* &#x20;ESP32
* &#x20;Blynk IoT Platform
* &#x20;WiFi connectivity

