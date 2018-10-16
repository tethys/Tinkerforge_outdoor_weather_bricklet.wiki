# Wetterstation Node-RED Flow

Dies ist ein Projekt, das die Daten der Wetterstation von Tinkerforge verarbeitet, abspeichert und darstellt.

Der Ablauf sieht wie folgt aus:

![](         Tinkerforge_outdoor_weather_bricklet/Node-RED-Wetterstation-Flow.png       )
![](/Users/Tethys/Documents/Node-RED-Wetterstation-Flow_1.png)

Die Daten werden via Funk an das Bricklet gesendet. Von dort per Kabel an das Master Brick und über USB an den Brickdaemon (brickd). Der MQTT-Proxy ermöglicht es dem Broker Mosquitto über das MQTT-Protokoll zu kommunizieren. Der Proxy ist ein Pythonskript, das im Hintergrund ausgeführt wird. Mosquitto ist ebenso im Hintergrund als Daemon tätig. 
Die einzelnen Programme bzw. Dateien sind im Readme aufgeführt.
