# ProtoCentral MAX30001 ECG and Respiration/Bio-Impedance Breakout Board

![Protocentral MAX30001 breakout v3, angled view](assets/protocentral-max30001-breakout-v3-angle.jpg)

If you dont already have one, you can buy [ProtoCentral MAX30001 ECG and Respiration/Bio-Impedance Breakout Board here.](https://protocentral.com/product/protocentral-max30001/)


MAX30001 is a single-lead ECG monitoring IC which has built-in R-R detection and several other features that make it perfect for a wearable single-lead ECG application.  

Several new features on this chip make it ideal for wearable applications. First is the low power consumption - just 85 uW of power and can work from 1.1 V onwards ! Also of interest is the fact that it can work with only two chest electrodes without the need for a third right-leg drive (DRL) electrode.

The best feature of this chip though is the built-in R-R detection algorithm which can measure the time between successive peaks of the QRS complex of the ECG. This means that heart-computation comes right out of the box without any microcontroller-side code requirement. Heart-rate computation just got a lot easier !!

# Hardware revisions

| Revision | How to identify | Design files |
|---|---|---|
| v3 (current) | Silkscreen `v3`, `11/26`; green tinyECG Stamp module on a black board | [Schematic (PDF)](hardware/v3/brk_max30001_v3_schematic.pdf), [BOM (PDF)](hardware/v3/brk_max30001_v3_bom.pdf), [KiCad files and Gerbers](hardware/v3) |
| v2.1 | Silkscreen `v2`, `03/24`; regulator U4 marked `1N8` | [Schematic (PDF)](hardware/v2.1/pc_max30001_brk_v2.1_schematic.pdf), [BOM](hardware/v2.1/pc_max30001_brk_v2.1_bom.csv), [KiCad schematic](hardware/v2.1) |
| v1.0 | Silkscreen `03/22` | [Eagle files and PDF schematic](hardware) |

v3 carries the MAX30001 on a tinyECG Stamp module. It keeps the header order of v2.1 and works with the same Arduino library. The board is 32.4 x 29.4 mm (v2.1: 32.0 x 26.0 mm) with three M2 mounting holes.

v2.1 uses the v2 PCB, with a 1.8 V regulator (U4, TCR2EF18) supplying the MAX30001.

# Features

* MAX30001 single channel integrated front-end (AFE) chip
* Single-lead ECG monitoring ( three electrodes, optional right leg drive)
* Capable of measuring respiration
* Clinical-Grade ECG and BioZ AFE with High Resolution
* Inbuilt R-R detection and Pace detection
* Flexibility for 2 or 3 electrode measurements
* ADC Resolution is 18 bits 
* High DC Offset range of ±650mV(excellent tolerance to motion artifacts)
* Onboard 1.8 V regulators (v2.1 and v3)
* Onboard logic level translators for Arduino interface.


# What's included

* ProtoCentral MAX30001 ECG and Respiration/Bio-Impedance Breakout Board
* Straight pin headers
* Electrode cable with three snap leads and a 3.5 mm plug
* 10x disposable ECG stick-on electrodes

# Repository Contents

* **/software** - Arduino library and example sketches.
* **/hardware** - v3 KiCad files, Gerbers, schematic PDF and BOM in [hardware/v3](hardware/v3); v2.1 KiCad schematic, PDF and BOM in [hardware/v2.1](hardware/v2.1); v1.0 Eagle design files

# Wiring the board to your Arduino

If you have bought the breakout the connection with the Arduino board is as follows:

| v3 label | v2.1 label | Arduino Uno | Pin function |
|---|---|---|---|
| GND | GND | GND | Ground (two pins) |
| VCC | VCC | 5V | Supply, 3.3 V to 5 V. Also sets the logic level, so use the host's logic voltage |
| INT2B | INT2 | Not connected | Interrupt 2 |
| INTB | INT1 | D2 | Interrupt 1 |
| PACE | FCLK | Not connected | Pace output (AOUT), not a clock input. Leave unconnected |
| CSB | CSB | D7 | SPI chip select |
| SCK | SCK | D13 | SPI clock |
| MOSI | MOSI | D11 | SPI data in |
| MISO | MISO | D12 | SPI data out |

# Running the Arduino Sketch

If you have correctly installed the libraries, the example sketeches should now be available from within Arduino.

Install **ProtoCentral MAX30001** from the Arduino Library Manager, or get it from [protocentral_max30001_arduino_library](https://github.com/Protocentral/protocentral_max30001_arduino_library). Then open **File > Examples > ProtoCentral MAX30001**.

# Using the ProtoCentral OpenView GUI

The GUI for visualizing the ECG and Respiration as well as parameters like Heart rate and Respiration rate is written in Processing, based on Java and is cross-compilable across platforms.


Java 8 is required on all platforms for running the processing-based GUI application. You can download Java for your platform from the [Official Java website](https://www.java.com/en/download/).

You can download and install [ProtoCentral OpenView from here](https://github.com/Protocentral/protocentral_openview).

Once you have opened OpenView, make sure to select "MAX30001 breakout" under the "Board" dropdown. 


# Connecting the ECG Electrodes

The kit includes an electrode cable with three snap leads. Plug it into the 3.5 mm jack on the board: tip is RA, ring is LA and sleeve is RL.

The other side of the electrode connector would connect to snap-on electrodes attached to the body. For testing purposes, you can use an ECG simulator to provide inputs to the board.

*Warning:
When connecting the electodes to the body, it is safer to disconnect the mains power source to the Arduino. For example, if  you are using the Arduino along with a laptop, disconnecting the battery charger from the laptop would be a safe option.*

# Placing the Electrodes on the body

![Wearing the Electrode](assets/body.png)


License Information
===================

![License](license_mark.svg)

This product is open source! Both, our hardware and software are open source and licensed under the following licenses:

Hardware
---------

**All hardware is released under the [CERN-OHL-P v2](https://ohwr.org/cern_ohl_p_v2.txt)** license.

Copyright CERN 2020.

This source describes Open Hardware and is licensed under the CERN-OHL-P v2.

You may redistribute and modify this documentation and make products
using it under the terms of the CERN-OHL-P v2 (https:/cern.ch/cern-ohl).
This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED
WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY
AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-P v2
for applicable conditions

Software
--------

**All software is released under the MIT License(http://opensource.org/licenses/MIT).**

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Documentation
-------------
**All documentation is released under [Creative Commons Share-alike 4.0 International](http://creativecommons.org/licenses/by-sa/4.0/).**
![CC-BY-SA-4.0](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)

You are free to:

* Share — copy and redistribute the material in any medium or format
* Adapt — remix, transform, and build upon the material for any purpose, even commercially.
The licensor cannot revoke these freedoms as long as you follow the license terms.

Under the following terms:

* Attribution — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
* ShareAlike — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

Please check [*LICENSE.md*](LICENSE.md) for detailed license descriptions.
