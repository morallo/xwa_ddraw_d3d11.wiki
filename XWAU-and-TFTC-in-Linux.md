For a long time XWAU2025 and TFTC > 1.3 could not run properly in Linux with Wine.
Some months ago, the community found a way to make XWAU2025 run with some key components disabled (HD concourse, HD cutscenes)

Fortunately, in the summer of 2026 there have been changes from JeremyaFr and contributions from psoetens that today make it possible to run not only XWAU2025 but also TFTC 1.4 in Linux.

## Manual install process as of 2026-08-07

The end goal of the XWAU team is to make it as easy to install as in Windows, but there are still some of the required components that are not included in the official releases. Hence the process to make it work is a bit cumbersome.

1. Install XWA from Steam or GOG, so that you have a directory with the vanilla game.
1. Create a x64 wine prefix, no special dependencies needed. You can do this manually or let Lutris do it for you.
1. Optional step is to configure the wine prefix dpi to 112dpi at least for better display of XwaInstallerManager icons. 
1. Download the latest [XwaInstallerManager WIP](https://cdn.discordapp.com/attachments/1451490696983740528/1533448788566605994/XwaInstallerManager_WIP_2608021415.zip?ex=6a75ccf9&is=6a747b79&hm=0daed93f66e19c0a8a0255d5fcade094987907ddd9a7939b6483b9c2f2e87fd7&) and run it within the wine prefix.
1. Configure XwaInstallerManager settings to point to the vanilla game folder and the target folder where the mods will be installed.
1. Download the required mods from XwaInstallerManager (if you have not downloaded them beforehand into the InstallerPackages folder)
1. Launch the installation of the mods from XwaInstallerManager and let them finish.
1. Download the new [Alliance launcher release zip](https://github.com/JeremyAnsel/XwaAlliance/releases/download/v3.0.1/XwaAlliance.zip) from github and extract Alliance.exe into the XWAU2025 folder.
    - You will need to rename the existing Alliance.EXE (with capital EXE) or make sure it is overwritten with the new one (Alliance.exe)
1. Download the [WIP XwaInstallerRunner](https://cdn.discordapp.com/attachments/723650717008789665/1534290488943710268/XwaInstallerRunner_WIP_2608042156zip.zip?ex=6a76e29e&is=6a75911e&hm=7d3794b9c012c5a4739a31b70d6a0b62fb9351a64a647cf51dea787ee2085b08&) and extract the 2 files inside the XWA/XwaInstallerRunner folder (otherwise Babu Friks configurator and CraftManager won't work. 
1. Download the new [tgsmush.zip](https://raw.githubusercontent.com/JeremyAnsel/xwa_TgSmush/master/TgSmush2/zip/TgSmush.zip) from github and extract the .dll and .cfg into the XWAU2025 folder.
    - You will need to rename the existing TGSMUSH.DLL (all capitals) or make sure it is overwritten with the new one (TgSmush.dll)
1. Download the [updated golden ddraw](https://github.com/JeremyAnsel/xwa_ddraw_d3d11/releases/download/v1.3.51/xwa_ddraw_d3d11.1.3.51.zip) from github and extract the ddraw_golden.dll and XwaDDrawPlayer.exe into XWAU2025 folder.
1. Download the [updated beta/WIP effects ddraw](https://cdn.discordapp.com/attachments/731538280696381531/1526332235559735416/ddraw_effects_WIP_2607132258.zip?ex=6a76472a&is=6a74f5aa&hm=48e622eb57327516cab9976b6f878e4447b939bf8f5d1cbf1f2fe3c10698a6e9&) and extract all .dll files into XWAU2025 folder.
1. Configure the DLL overrides in the prefix (ddraw.dll and dinput.dll set as n,b)
1. Run Alliance.exe launcher with some Wine flavor (preferably with DXVK for example ProtonGE) and update the hooks (Tools Menu > XWA Hooks Updater)
1. Run the game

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
