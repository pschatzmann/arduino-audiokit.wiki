The AudioKit has JTAG pins that can be used for debugging.
I recommend the following settings: OFF, OFF, OFF, ON, ON

- IO13 must be linked to MTCK
- IO15 must be linked to MTDO

![Debugger](https://miro.medium.com/max/720/1*4X6CUrGZx6GWY__Fkbucog.jpeg)


You need to add the following connections to the Debugger


ESP32 Pin | JTAG
-- | --
 MTDO (GPIO15) | TDO
 MTCK (GPIO13) | TCK
 MTDI (GPIO12) | TDI
 MTMS (GPIO14) | TMS
 GND           | GND

