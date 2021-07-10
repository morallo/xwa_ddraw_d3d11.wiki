# Step 1. Install and configure required tools
## Install Windows Performance Toolkit (WPR)
The WPR is part of [Windows Assessment and Deployment kit](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install)

Download the version corresponding to your operating system and select only Windows Performance Toolkit during the install.

### Alternative: install using UIforETW
Go to the [Github project page releases](https://github.com/google/UIforETW/releases) and download the latest release of UIforETW. It will have a name similar to etwpackage1.54.zip.
Extract the contents and run etwpackage\bin\UIforETW.exe to install the necessary versions of the Windows Performance Toolkit. 
Wait for the installations to finish.

## Configure Windows Performance Recorder

### Configure the trace sampling interval
Run this command in an Administrator command line (Open Win menu, type CMD, right click and choose Run as Administrator)

`C:\> wpr -setprofint 1221`

### Load custom WPR profile for GPUView+VR events
- Open Windows Performance Recorder (WPR)
- Download the [specific profile](https://gist.github.com/morallo/c6c4671f229c6ec8b3c1cafbb45900a4) for capturing VR events (based on the profile included in GPUView)
- Add the profile in Windows Performance Recorder by clicking on `Add Profiles...`
- Select the `GPUView traces - Normal/Verbose` profile
- Select also `CPU usage` and `GPU activity` profiles
- Select Detail level: Verbose
- Select Logging mode: File

# Step 2. Capture data while the game is running
- Start the game with the desired configuration
- Alt-tab out of the game (you may need to enter the Esc menu)
- Click on `Start` in WPR
- Alt-tab back to the game
- Wait for a few seconds while interacting with the game, doing whatever causes slow-downs.
- Alt-tab back to WPR and click `Stop`

# Step 3. Upload .etl file and share it
The merged.etl file will be quite big, depending on how much time was recorded. You can upload it to Dropbox or a similar place to share with someone that can review it in GPUView.

# References
- https://randomascii.wordpress.com/2015/09/01/xperf-basics-recording-a-trace-the-ultimate-easy-way/
- https://developer.valvesoftware.com/wiki/SteamVR/Installing_GPUView
- https://developer.oculus.com/documentation/native/pc/dg-performance-tutorial/