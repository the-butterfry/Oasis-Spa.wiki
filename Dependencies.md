_**Oasis Spa**_ uses very little in the way of extra modification beyond normal Web/MySQL requirements. Based on Raspberry Pi Jessie, the following is a list of dependencies.

## Packages Needed<br />
Bringing IoT features to control Relays/Switches/Lights/Pumps/Heater/Anything MQTT
*  [Mosquitto Broker](https://github.com/eclipse/mosquitto) + Pub / Sub
*  [Hallonlarm](https://github.com/hemtjanst/hallonlarm)
     * Forwards GPIO events to MQTT
     * Listens to MQTT topics and sets GPIO states
*  Apache 2
*  PHP5 
*  MySQL Database 
*  PhpMyAdmin
*  WiringPi for GPIO Control


## Installation Overview<br />
There are two ways to install Oasis Spa controller
*  **[An Existing Raspberry Pi or fresh Jessie install](https://github.com/the-butterfry/Oasis-Spa/wiki/Fresh-Install-Method)**
   * Install dependencies
   * Clone web package and copy into web dir
*  **[Install a full Jessie image with Oasis Spa fully configured](https://github.com/the-butterfry/Oasis-Spa/wiki/Image-Install-Method) **
