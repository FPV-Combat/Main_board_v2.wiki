
![FPV_COMBAT_LOGO2](https://github.com/FPV-Combat/Main_board_v2/assets/95625836/70aa5d0e-5394-4a31-9565-565307199ba1)

To make most of FPV Combat system, it is recommended to use combat OSD (Pins: MSP for digital and OSD for analog).  
With OSD you can see your lives, ammo, score, easily configure different settings via menu.

_Note: another way to configure FPV Combat board settings is via [Gadget](https://github.com/ysoldak/fpvc-gadget)._

## Analog OSD

Font (character map) in analog case is flashed to onboard OSD chip and can't be changed.

## Digital OSD

In digital case, OSD is implemented via MSP DisplayPort extension.  
As of now, FPV Combat system supports: WTFOS, Walksnail and HDZero.  
Support for DJI Goggles 2 and Integra may come later.

You need FPV Combat board V2.6 (HW2.6) for Digital OSD to work (only this board has dedicated MSP pins).

Basic Digital OSD works out-of-the-box. We are limited to letters and numbers in this case, no nice icons are displayed.  
Nicer OSD with colourful icons, shooting traces, etc can be enabled in INTERFACE submenu.

Fonts are handled differently on different digital FPV video systems.
- WTFOS (rooted DJI V1/V2 goggles) uses set of .bin files;
- Walksnail uses "tall" `36x27648` .png files;
- HDZero uses `576x1728` .bmp files.

We created [digital-fonts-tools](https://github.com/ysoldak/digital-font-tools) to help with digital fonts handling and conversion. The tools can be used to inject FPV Combat icons into any digital font, please see [FPVCombat example](https://github.com/ysoldak/digital-font-tools/tree/master/examples/FPVCombat) in linked repository.

We opted to have two sets of combat icons: Short and Full.  
Consequently, two versions of fonts can be generated.  

FPV Combat firmware expects our icons are situated in the end of the font address space, to minimise impact on existing characters.
Short version of the combat font overwrites last three rows of original font. Full version occupies more space.

Download example fonts for your system from the link above and choose which one to use in your goggles (Walksnail, HDZero) or by placing respective files in the root of SD card in WTFOS case.

Note: For Walksnail, custom fonts must be placed in "userfont" directory on SD card!

In FPV Combat OSD menu you can then choose which icons combat firmware shall try to use: Short or Full.

Short version of FPV Combat font does not overwrite any characters, even in INAV case! So you can use the same combat font with non-combat models what use BetaFlight, INAV, etc OSD w/o need to switch font in your goggles! Full font does overwrites some minor INAV characters.

Since digital fonts are basically images, feel free to edit our example font for your taste. Make nicer icons, bundle them in your font version and share with the community!

<table>
<tr>
 <th>Short FPV Combat font, limited set of icons overlayed on SneakyFPV font</th>
 <th>Full FPV Combat font, full set of icons overlayed on SneakyFPV font</th>
</tr>
<tr>
 <td><img src="https://github.com/FPV-Combat/Main_board_v2/assets/1061565/26e53a46-452b-4840-9147-a4d9f212471d"/></td>
 <td><img src="https://github.com/FPV-Combat/Main_board_v2/assets/1061565/6579eefb-9530-4190-833b-b5eafaa0f405"/></td>
</tr>
</table>
