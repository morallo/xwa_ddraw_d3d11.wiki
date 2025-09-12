# Requirements

## Simhub (https://www.simhubdash.com/)
This is the application you can use to drive different hardware based on game parameters/telemetry. It can be used for:
  - Bass Shakers
  - Rumble motors (like the ones in controllers)
  - Dashboards (in graphical overlays, dedicated monitors, or on external phone/tablet screens)
  - Custom USB devices (Arduino)
  - Motion Simulators
  - Wind simulators
It comes with certain built-in effects based on standar telemetry parameters from supported games, mostly racing simulators. But it also supports creating your own custom effects with Javascript or their own NCalc language.

Just download it from the official page and install it. The Free version is enough.

## SimHubUDPConnector (https://github.com/Dasde/SimHubUDPConnector)

X-Wing Alliance is not supported by default in SimHub, so we need to somehow make it read and understand the data from XWA.

Luckily, there is this nice plugin for it that will...
  - Listen for UDP telemetry
  - Parse any JSON data (flat (key,value) format)
  - Expose it as a SimHub property to be used in custom effects.

Download the [latest release](https://github.com/Dasde/SimHubUDPConnector/releases) and copy the plugin DLL into the SimHub root folder.