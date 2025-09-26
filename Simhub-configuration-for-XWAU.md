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

Download the [latest release](https://github.com/Dasde/SimHubUDPConnector/releases) and copy the `DaZD.UDPConnector.dll` file from the `SimHub Plugin` into the SimHub root folder.

When you run SimHub for the first time after this, it will show a `New plugin detected` dialog where you can enable it.

# X-Wing Alliance configuration

The telemetry is currently provided by the `Hook_XWACockpitLook`.
You need a special version modified to provide the right format, currently in this branch:
https://github.com/morallo/Hook_XWACockpitLook/tree/simhub_telemetry

Pull Request is pending merge into the main branch:
https://github.com/Prof-Butts/Hook_XWACockpitLook/pull/24

Then, you need to add this to the `CockpitLook.cfg`:
```
UDP_telemetry_enabled = 1
UDP_telemetry_port = 20777
UDP_telemetry_server = 127.0.0.1
UDP_telemetry_format = JSON
UDP_telemetry_sparse = 0
```

# SimHub configuration

## Configuring the game
Once the SimHubUDPConnector plugin is enabled, it will start listening as soon as you start SimHub.

Since XWA is not supported natively by Simhub, we need to create a Custom Game profile:

1. Click on the Settings menu at the bottom left
2. Go to the `Custom Games` tab and click on `Create new custom game`
3. Input the information like this:
<img width="1200" height="1099" alt="image" src="https://github.com/user-attachments/assets/fbcad398-3ec5-4e88-acd3-bfd64cb542d6" />
4. Go back to Home and choose the newly created game profile, and click on `Activate` to make sure SimHub is listening. You should see the `Running` message.
<img width="1022" height="396" alt="image" src="https://github.com/user-attachments/assets/7894657e-026d-4b83-a5ec-3e1ad0d2138d" />

## Visualizing the properties

If you now start XWA, you will see that the properties are available in the `Available properties` tab in Simhub. You can filter by **`xwa`**
This is very useful for debugging, but not the most convenient for visualization.
I will try to create an overlay/dashboard to display/graph the values in real time in the game.

## Configure a ShakeIt Profile

Once the properties are available in SimHub, we need to create a profile to translate them into effects.
I have created one profile with.
The frequencies and volumes of each effect are only provided as an example. You should tune it to your setup (especially frequencies) and to your liking.

To use it, download [this .siprofile file](https://gist.githubusercontent.com/morallo/c98fd1b2143a5c0c774f4b5fdf5a2d76/raw/1828f89a24019bc60f6fc5829cdfb976c17b9942/X-Wing%2520Alliance%2520Upgrade%2520-%2520X-Wing%2520Alliance%2520-%2520m0rgg.siprofile) and Import it into SimHub, from the `Profiles manager` in the ShakeIt tab.

<img width="567" height="238" alt="image" src="https://github.com/user-attachments/assets/a7c248f5-cbb4-4913-8d99-4aeeacddc1b0" />

<img width="400" height="52" alt="image" src="https://github.com/user-attachments/assets/8ff24ae2-8c6d-4b9c-b98c-0843a8c609c1" />

Don't forget to configure your output to send the signal to the bass shakers!

# References

## Documentation

https://github.com/SHWotever/SimHub/wiki/Shake-It-for-bass-shakers
https://github.com/SHWotever/SimHub/wiki/ShakeIt-V3-Effects-configuration/76829a6d87b6ba1be4d4ec79dbe9b039104b4365

## Discussion

https://www.overtake.gg/threads/tactile-immersion-general-discussion-hardware-software.137631/
https://www.overtake.gg/threads/simhub-shakeit-bass-shakers-custom-4-corner-tire-slip.198455/page-4
https://www.overtake.gg/threads/new-tactile-hardware-2023-2024.266698/
https://www.overtake.gg/threads/simhub-shakeit-bass-shakers-custom-4-corner-tire-slip.198455/
https://forum.reizastudios.com/threads/simhub-shakeit-bass-shakers-settings-sharing.24325/
https://www.overtake.gg/downloads/simhub-shakeit-tactile-effects-multilayer-rpm.40504/
https://www.overtake.gg/threads/dayton-audio-daex32ep-thruster-vs-tt25-puck.198850/








 