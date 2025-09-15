+----------------+        +----------------+        +----------------+
|   Thermostat   |        |     Heater     |        |     Cooler     |
+----------------+        +----------------+        +----------------+
       |                           |                        |
       |   event: OnTemperatureChange(float temp)            |
       |---------------------------------------------------->|
       |                           |                        |
       |                           |                        |
       v                           v                        v

Case 1: temp = 25
---------------------------------------------------------------
Thermostat.ReadTemperature(25)
   |-- invokes OnTemperatureChange(25) ---> Heater.OnTemperatureChange(25)
   |                                        → "[HEATER] Heater ON"
   |
   |-- invokes OnTemperatureChange(25) ---> Cooler.OnTemperatureChange(25)
                                            → "[COOLER] Cooler OFF"

Console Output:
   [HEATER] Heater ON
   [COOLER] Cooler OFF

---------------------------------------------------------------

Case 2: temp = 35
---------------------------------------------------------------
Thermostat.ReadTemperature(35)
   |-- invokes OnTemperatureChange(35) ---> Heater.OnTemperatureChange(35)
   |                                        → "[HEATER] Heater OFF"
   |
   |-- invokes OnTemperatureChange(35) ---> Cooler.OnTemperatureChange(35)
                                            → "[COOLER] Cooler ON"

Console Output:
   [HEATER] Heater OFF
   [COOLER] Cooler ON

---------------------------------------------------------------

Case 3: Unsubscribe Cooler
---------------------------------------------------------------
thermostat.OnTemperatureChange -= cooler.OnTemperatureChange;

Thermostat.ReadTemperature(32)
   |-- invokes OnTemperatureChange(32) ---> Heater.OnTemperatureChange(32)
                                            → "[HEATER] Heater OFF"
   |
   |-- Cooler not invoked (unsubscribed)

Console Output:
   [Heater] Heater OFF
