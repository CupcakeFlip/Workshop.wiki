# Sprint 2

***

## Verb/noun analyse
Rød farve er navneord, og gul farve er udsagnsord.
![billede](https://github.com/CupcakeFlip/Workshop/assets/70489875/56425b3b-2171-495c-888c-d281d97f758b)



***
## CRC-Kort

| Class name: Buildings| |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| Responsibilities:<br>- Adding buildings to the system.<br>- Removing buildings from the system.<br>- Create a list of buildings and their associated sensors and actuators. | Collaborators:<br>- Sensors<br>- Actuator |

| Class name: Main                                                                                                                  |                               |
|-----------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| Responsibilities:<br>- Display list of buildings and their sensors and actuators<br>- Display a specific buildings sensor values  | Collaborators:<br>- Buildings |


| Class name: Sensors                                                                                                                                                                                                                                                                                           |                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| Responsibilities:<br>- Adding sensors to an associated building<br>- Removing sensors from an associated building.<br>- Get-method to have a list of values from the sensors.<br>- Create a list that associates a sensor with its respective building.<br>- Differentiate between temperature or CO2-values. | Collaborators:<br>- Buildings |


| Class name: Actuator                                                                                                                                                                                                                                                                                                                                         |                               |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| Responsibilities:<br>- Adding actuators to an associated building.<br>- Removing actuators from an associated building.<br>- Get-method to have a list of values from the actuators.<br>- Set-method that can change the values of the actuator for the corresponding building.<br>- Create a list that associates an actuator with its respective building. | Collaborators:<br>- Buildings |