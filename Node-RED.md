# Wetterstation Node-RED Flow

Dies ist ein Projekt, das die Daten der Wetterstation von Tinkerforge verarbeitet, abspeichert und darstellt.

## Ablauf

Der Ablauf sieht wie folgt aus:

[[https://github.com/tethys/Tinkerforge_outdoor_weather_bricklet/blob/master/Node-RED-Wetterstation-Flow_1.png|alt=Ablauf]]

Die Daten werden via Funk an das Bricklet gesendet. Von dort per Kabel an das Master Brick und über USB an den Brickdaemon (brickd). Der MQTT-Proxy ermöglicht es dem Broker Mosquitto über das MQTT-Protokoll zu kommunizieren. Der Proxy ist ein Pythonskript, das im Hintergrund ausgeführt wird. Mosquitto ist ebenso im Hintergrund als Daemon tätig. 
Die einzelnen Programme bzw. Dateien sind im Readme aufgeführt.

## Flows

[[https://github.com/tethys/Tinkerforge_outdoor_weather_bricklet/blob/master/Bilder/Screenshot_2018-10-19%20Node-RED(1).png|alt=Flows]]

Momentan besteht das ganze aus 4 Flows. Im ersten werden die Daten von Mosquitto per _sub abonniert und empfangen. Dann werden sie in ein JSON-Objekt umgewandelt und als Live-Daten im Dashboard angezeigt. Danach werden sie wieder zu einem msg.payload zusammengeführt und minütlich in einer Tabelle (adaten) als JSONB in der Node-RED PostgreSQL-Datenbank abgespeichert. Der DB-Node gibt einen leeren Array als Input aus, der drei Trigger (5 Minuten, 1 Stund und 1 Tag) auslöst. Diese berechnen von adaten die durchschnittlichen Werte sowie Maxima und Minima aus. Diese werden ebenso als JSONB in den Tabellen _5min, _1h und _1d abgespeichert. Aus diesen Tabellen werden die Daten für die einzelnen Diagramme abgefragt und formatiert. Das Löschen von alten Datensätzen in adaten muss ich noch implementieren. Auf diese Weise werden nicht all zu viele Daten abgespeichert und das Darstellen der Diagramme wird beschleunigt, weil nicht Tausende Datenpunkte dargestellt werden müssen. Die Diagramme sind im letzten Flow.

Der Flow "METAR" empfängt die Daten vom Flughafen Basel-Mulhhouse.

Via API (HTTP-GET) werden im Flow "Sonne" die täglichen Zeiten vom Sonnenauf- und untergang und weiteren Daten empfangen und im Dashboard angezeigt. 

## PostgreSQL

[[https://github.com/tethys/Tinkerforge_outdoor_weather_bricklet/blob/master/Screenshot_2018-10-16%20pgAdmin%204.png]]

Hier ist die Datenbank sowie die einzelnen Tabellen dargestellt.

## Diagramme

Die Diagramme sind in 1h, 24h, 1 Woche sowie 1 Monat unterteilt. 
Man kann sowohl die die Linien- und Balkendiagramme betrachten. Bei den Balkendiagrammen werden die Minima, Maxima, Durchschnitt und der letzte Wert angezeigt (oben rechts). 
Die Daten für diese Diagramme werden entweder aus der DB geholt oder aus den Live-Werten. Die Werte der Balkendiagramme werden in einem JSON-File im ./Node-RED Verzeichnis abgespeichert, damit sie bei einem Deploy nicht verloren gehen. 
Ein Spezialfall stellt der Niederschlag dar. Das Bricklet gibt nur die Summe aus. D.h. wenn es gestern geregnet hat, verändert sich dieser Wert nicht und man könnte meinen, dass es permanent regnet, obwohl das nicht der Fall ist. Deshalb habe ich eine Schleife eingebaut, die den aktuellen Wert mit dem Wert vor einer Minute aus der DB subtrahiert. Die Schleife ist im Subflow "Daten" oben rechts zu sehen. Dieser Subflow gibt die einzelnen Werte aus. Im Prinzip besteht er aus den ersten Nodes des ersten Flows. Ich habe sie der Einfachheit in einem Subflow abgespeichert, damit die Daten einfacher weiter bearbeitet werden können.

[[https://github.com/tethys/Tinkerforge_outdoor_weather_bricklet/blob/master/Bilder/Screenshot_2018-10-19%20Node-RED.png]]
