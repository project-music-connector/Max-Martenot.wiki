# Circuit diagram
![Max-Martenot.png](https://raw.githubusercontent.com/project-music-connector/Max-Martenot/master/Hardware/Max-Martenot.png)

# Switches
Switches control the sound oscillation generated. Digital I/O pins on the Arduino will read the switch value.

* Code: `pinMode(switchPin, INPUT_PULLUP);`
* Circuit: GND-->Switch-->D I/O
* Part: http://a.co/1H6hefE (Mini toggle switch)

# LEDs
LEDs indicate whether the switch is on or off.

* Code: 
```Arduino
   if (digitalRead(switch1)) {
    digitalWrite(led1,HIGH);
   } else {
    digitalWrite(led1,LOW);
   }
```
* Circuit: D I/O-->LED-->GND