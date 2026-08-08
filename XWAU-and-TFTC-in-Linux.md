For a long time XWAU2025 and TFTC > 1.3 could not run properly in Linux with Wine.
Some months ago, the community found a way to make XWAU2025 run with some key components disabled (HD concourse, HD cutscenes)

Fortunately, in the summer of 2026 there have been changes from JeremyaFr and contributions from psoetens that today make it possible to run not only XWAU2025 but also TFTC 1.4 in Linux.

## Manual install process as of 2026-08-07

The end goal of the XWAU team is to make it as easy to install as in Windows, but there are still some of the required components that are not included in the official releases. Hence the process to make it work is a bit cumbersome.

1. Install XWA from Steam or GOG, so that you have a directory with the vanilla game.
1. Create a x64 wine prefix. You can do this manually or let Lutris do it for you.
1. Install with winetricks the fonts:
    - Arial
    - Consolas
    - Verdana
1. Optional step is to configure the wine prefix dpi to 112dpi at least for better display of XwaInstallerManager icons. 
1. Download the latest [XwaInstallerManager WIP](https://github.com/morallo/xwa_ddraw_d3d11/releases/download/20260808_linux/XwaInstallerManager_WIP_2608021415.zip) and run it within the wine prefix.
1. Configure XwaInstallerManager settings to point to the vanilla game folder and the target folder where the mods will be installed.
1. Download the required mods from XwaInstallerManager (if you have not downloaded them beforehand into the InstallerPackages folder)
1. Launch the installation of the mods XWAU2025 1.0.0 and the 1.1.0 update from XwaInstallerManager and let them finish.
1. Download the [XWAU2025_Linux.zip](https://github.com/morallo/xwa_ddraw_d3d11/releases/download/20260808_linux/XWAU2025_Linux.zip) patch and extract it into the XWAU2025 folder.
1. Configure the DLL overrides in the prefix (ddraw.dll and dinput.dll set as n,b)
1. Run Alliance.exe launcher with some Wine flavor (preferably with DXVK, for example ProtonGE).
1. Run the game

Note: if you get a blank screen on the first run, try the Play (Skip Intro) option first to create the pilot.

If you test this, please provide feedback in [Discord](https://discordapp.com/channels/851918539496620062/1451490696983740528) and/or the [XWAU forum](https://forums.xwaupgrade.com/viewforum.php?f=10)

## Automated install with psoetens scripts

https://github.com/psoetens/xwau-linux

On top of developing and proposing fixes to some of the Linux-incompatible parts of XWAU, Peter Soetens has created a bash script that automates the installation process.

It bypasses the official XwaIntallerManager and replicates the installation. However, it uses psoetens own modified versions of some hooks and DLLs, so the XWAU team cannot ensure support in the future.

Once the changes proposed by Peter or equivalent are published as official XWAU releases, his script could be modified to use the official mod files and just automate the installation in a more Linux-native way.

## Lutris scripts

- https://lutris.net/games/star-wars-x-wing-alliance/
- https://github.com/dhollinger/lutris_installers/tree/master/Star%20Wars%3A%20X-Wing%20Alliance

Originally created by EagleDelta2 with some contributions from m0rgg, they are now deprecated. They tried to work around the previously existing incompatibilities that prevented HD videos and HD concourse to work in Wine.

They will surely be updated once the process to make it work is well established.

## Other reference documentation

Darkview has created a community document that provides some context about the current situation:

https://docs.google.com/document/d/1gWb5X2rR39GXQjlVJKZ3r9v6104iQIXndpSGlrR54ho/edit?tab=t.0

The most recent forum post discussing Linux compatibility

https://forums.xwaupgrade.com/viewtopic.php?t=14620
