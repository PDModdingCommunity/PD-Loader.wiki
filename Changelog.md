## 2.5 series

### PD Loader 2.5 (26/02/2021)
* [AMD GPU compatibility](AMD+GPU+Compatibility)
* NVIDIA Ampere GPU compatibility
* Lag compensation
* DualSense and other [controllers](3%29+Usage%2C+Modules+%28Costumes%29%2C+Troubleshooting#controllers://) are now supported natively
* New launcher design with light and dark modes and Windows 10 Acrylic Blur
* Patches can be turned on and off like plugins
* More graphics settings, including toon force on/off and reflection/refraction resolution
* Disabling FREE PLAY now requires "credits" (by default, the "coin" key is F10)
* Options to sing missed notes, force FT or old PDA animations, and customize the size of the hands
* Easier to use and update (PD Loader will no longer overwrite your databank and settings)
* Quick Start
* Option to launch divahook.bat (if using segatools, remember to disable Quick Start)
* Bug fixes

#### PD Loader 2.5.3 (04/09/2021)
* Manually selecting Ampere should work now
* Hand scale 0 is ignored
* Launcher title bar now says 2.5.3


### PD Loader 2.6b (25/09/2021)
* Fully fix hand size
* Gamma control (set to 125 for console-like graphics/contrast)
* Fix coin key
* Configurable toon shader key
* Configurable rumble intensity
* 1-ms-precise lag compensation slider
* divahook.bat/start.bat cannot be launched if Quick Start is enabled
* Improved Options tab
* GPU driver and game version detection

#### PD Loader 2.6.4 (30/09/2021)
* PV Customization: master toggle; limited hand size range (10,000 - 1,000,000)
* Fix typo in Credits
* PD Loader version shown in-game
* Reflect/Refract set to 512x256 skips patching altogether
* Quick Start disabled by default (to prevent waiting a few seconds for the game to start the first time it's run, especially on low-end systems)

#### PD Loader 2.6.5a (22/10/2021)
* Quick Start disabled when upgrading from 2.0
* [Launcher] Fixed custom patches not being detected by some versions of Wine (which seem not to interpret the '?' wildcard correctly)
* Fixed custom reflection and refraction not being applied when either width or height is the default value
* macOS resource forks are now ignored and not mistaken for plugins and patches
* Fixed the 3 per-PV checkboxes in PlayerData in the Launcher
* DivaMovie is now enabled by default, but automatically disables itself when unnecessary (to prevent black frames/backgrounds when playing movie/hybrid PVs) unless "Force Hybrid Decoding" is checked
* r2: Updated mount data verification file
* r3: Launcher PlayerData skin spinbox hotfix
* r4: Changed Notabug references to GitHub



## 3.0 series
TBA