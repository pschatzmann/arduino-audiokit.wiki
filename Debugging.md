The AudioKit has JTAG pins that can be used for debugging.
I recommend the following settings: OFF, OFF, OFF, ON, ON

- IO13 must be linked to MTCK
- IO15 must be linked to MTDO

![Debugger](https://www.google.com/url?sa=i&url=https%3A%2F%2Fmedium.com%2F%40manuel.bl%2Flow-cost-esp32-in-circuit-debugging-dbbee39e508b&psig=AOvVaw1QGJ5w88WvtzR0ISwi5xW3&ust=1667728922556000&source=images&cd=vfe&ved=0CA0QjRxqFwoTCJCN1sPklvsCFQAAAAAdAAAAABAH)


You need to add the following connections to the Debugger


ESP32 Pin | JTAG
-- | --
 MTDO (GPIO15) | TDO
 MTCK (GPIO13) | TCK
 MTDI (GPIO12) | TDI
 MTMS (GPIO14) | TMS
 GND           | GND

