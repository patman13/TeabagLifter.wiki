# Funktionsweise

Mit dem Taster wird die Spannungsversorgung des Arduino mittels des Power Switch eingeschaltet und der Arm wird abgesenkt.
Nach Ablauf der über das Poti eingestellten Zeit fährt der Arm wieder hoch und es wird ein Signalton ausgegeben.  Der Arduino schaltet sich über den Power Switch aus.
Im Ruhezustand verbraucht das Gerät sehr wenig Strom (siehe Datenblatt des Power Switch).

[[/images/Teekasten.mov]] 


# Hardware

## Benötigte Teile

* Arduini Mini Pro
* Pololu Power Switch
* Poti
* Drehknopf
* Taster
* Summer
* Batteriehalter 4xAAA
* Gehäuse


## Teilenummern

| Teil  | Pollin Name  | Pollin Bestellnummer  |
|---|---|---|
| Poti | Omeg Potentiometer PC20BU, 1 kΩ, linear  |   | 
| Drehknopf  | Drehknopf, 38x19mm, 0...10 Skala  |   |
| Batteriehalter | Batteriehalter, 4x Mignon, Clipanschluss  |   |
| Druckknopfanschluss | Druckknopfanschluss |   |
| Gehäuse | Kunststoffgehäuse 0021-002-043  |   | 


## Schaltplan

[[/images/circuit.jpg]] 

Connection Board

[[/images/connection_board.jpg]] 

## Pinbelegung Arduino Mini Pro

[[/images/ArduinoProMini_Front_3v3.jpg]] 

(C) Arduino [Creative Commons Attribution ShareAlike 3.0]

[Arduino Mini Pro Pinout](http://i.stack.imgur.com/oOtkU.png)


## Pinbelegung Pololu Power Switch

[[/images/pololu_power_switch.jpg]] 

[Pololu Power Switch](https://www.pololu.com/product/2808)


