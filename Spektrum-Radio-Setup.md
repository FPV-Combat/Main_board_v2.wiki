# Spektrum NX / iX Radio setup

This configuration will put the trigger switch on the trainer/bind button (I) and allows using the Left Trim (L Trim) button to access the menu. I used channel 5 (Gear) for trigger as my plane is only 4 channel but you can use whatever channel you want. 

## Create a Logical Switch

Function List -> Logical Switch Setup

 **Switch:** Logical SW 1
 **Switch 1:** Switch I
 **Switch 2:** LTrimD

|           | **POS 0** | **POS 1** | **POS 2** |
| --------- | --------- | --------- | --------- |
| **POS 0** | 0         | 1         | 2         |
| **POS 1** | 1         | 3         | 1         |

## Assign A Channel to the Logical Switch

System Setup -> Channel Assign

| Ch/Prt | Output | Input | F-Rate/Res. |
| ------ | ------ | ----- | ----------- |
| 5 Ger: | Gear   | -L1-  | 22ms/2048   |

## Reverse the Trigger Channel

Function List -> Servo Setup -> Reverse

**GEAR**: Reverse

## Set the Logical Switch Positions

Function List -> Digital Switch Setup

**Switch:** Logical Sw 1

| Position | Rate  | Note                            |
| -------- | ----- | ------------------------------- |
| POS 0:   | -51%  | Menu Up / Back                  |
| POS 1:   | 30%   | Neutral (LED at 90% brightness) |
| POS 2:   | -125% | Menu Down / Enter               |
| POS 3:   | -125% | Fire Guns                       |

## Disable L-Trim trim function

This disables the trim beep and adjustment when clicking the trim button.

System Setup -> Trim Setup

| Channel      | Trim Step  | Trim Type     |
| ------------ | ---------- | ------------- |
| Left Trimer: | 0          | Common Norm.  |

## Bind Model 
From here, setup your model as you would normally.
