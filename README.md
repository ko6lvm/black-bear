# black bear
black bear is an ESP32-based CAN scanner for your car. 

<image src="img/blender/front.png" width=500>

black bear REV1.2

### Purpose
black bear is for diagnosing and pulling information from any car, such as information and faults about the powertrain, steering rack, and more. It is too complicated to get into on a README like this; more information can be found on pages like [OBDSolutions](https://www.obdsol.com/knowledgebase/on-board-diagnostics/what-data-is-available-from-obd/), [SAE J1979](https://legacy.sae.org/standards/), and the [OBD-II PIDs Wikipedia page](https://en.wikipedia.org/wiki/OBD-II_PIDs).  

Why was this made? All the OBD-II wireless scanners are expensive or low-quality, so I made my own, open-source version.

### Connection
black bear connects to your car's OBD-II port found on every passenger vehicle made after 1996 in the United States. More about OBD-II can be found [here](https://en.wikipedia.org/wiki/On-board_diagnostics#:~:text=OBD%2DII).

## PCB
### Specs
The PCB is designed with JLCPCB standards in mind:
* 2-layer PCB, 1.6mm, FR4, Green
* OSP, HASL, or ENIG coating

Additionally, assembly can be done by JLCPCB PCBA, with the following constraints:
* ESP32 assembly requires Standard PCBA, and not Economic PCBA
* OBD-II port (THT) is not readily available on LCSC/JLCPCB Parts, so you'll have to do that yourself.

### Files

* CPL/BOM files for JLCPCB PCBA is under `pcb/`, marked `_eco.csv` for economic PCBA and `_standard.csv` for standard PCBA.
* Gerber ZIP for both Economic and Standard is at `pcb/gerbers.zip`.
* KiCAD 10 project files are at `pcb/`, as `bear.kicad_pcb`, `bear.kicad_prl`, `bear.kicad_pro`, and `bear.kicad_sch`.
* KiCAD 10 library files are at `pcb/lib/`.

### Images
<image src="img/pcb.png" width=500>
<image src="img/pcb-editor.png" width=700>

## Schematic
### Images
<image src="img/schematic.png" width=700>

## Case

### Specs
Only use PETG, ABS, or ASA. PLA will deform in a hot car.  
M3 screws are to be used. There are two options of the top case tray, one for self-tap M3 screws, and one for M3 screws with heatset inserts.

### Files
Full assembly file is in [Onshape (only has imports and assemblies)](https://cad.onshape.com/documents/0f60f5a748864e0e3fc43e3c/w/c455050c46e4b983e933fd74/e/c384c96416b41964d5c2a77d).  

STEPs and STLs for printing are available under `cad/`.


### Images
<image src="img/blender/exploded.png" width=700>
<details>
<summary>More Renders</summary>
<image src="img/blender/front.png" width=700>
<image src="img/blender/bottom.png" width=700>
<image src="img/blender/macro.png" width=700>
<image src="img/blender/open.png" width=700>
</details>

<details>
<summary>Case Trays (collapsable as multiple images)</summary>
<image src="img/top-heatset.png" width=700>
<image src="img/bottom.png" width=700>
</details>

## Firmware
black bear is not supplied with firmware made specifically for black bear, as there are open-source options that are community-tested and support multiple apps/host software.  [meatpiHQ/wican-fw](https://github.com/meatpihq/wican-fw) is recommended; it supports `elm327` (required for black bear's CAN setup) as well as `slcand` and `gvret` for the host software.

### wican-fw setup
```bash
bash ./fw/edit-wican.sh
cd fw/wican-fw

# Only needed on the very first build
idf.py set-target esp32s3

idf.py -p /dev/ttyACM0 build flash
```

## Usage
1. Flash the ESP32 using the script provided above, through the USB-C port. To enter flash mode, you must hold B (BOOT), tap R (RESET), then release B (BOOT).
2. Connect to your car using the OBD-II port.
3. Connect via Wifi or BLE. Wifi will be a hotspot named `black bear <MAC>` with the password `@blackbear#` by default. Configure through the web portal at `black-bear-<id>.local`. BLE will be named `black bear <last 4 hex>`.
4. To see data, use `elm327` with mobile or desktop OBD-II scanner apps. 
 
More information regarding firmware is at the wican-fw repo linked above.

## BoM
Also available at `generic-bom.csv`. Costs may vary.  
Fallen (Hack Club) reviewers check `bom.csv`.

| Designator | Qty | Value | Description | Package | Manufacturer | MPN | LCSC | Each $ | Total $ | Link |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| `U1` | 2 | `ESP32-S3-WROOM-1-N8` | ESP32-S3 Wi-Fi + BLE MCU (8MB Flash) | Module | Espressif Systems | `ESP32-S3-WROOM-1-N8` | `C2913198` | $4.9100 | $9.8200 | [LCSC](https://www.lcsc.com/product-detail/C2913198.html) |
| `U2` | 4 | `SN65HVD230` | 3.3V CAN Transceiver (1 Mbps) | SOIC-8 | Texas Instruments | `SN65HVD230DR` | `C12084` | $0.5724 | $2.2896 | [LCSC](https://www.lcsc.com/product-detail/C12084.html) |
| `U3` | 5 | `AP2112K-3.3` | 3.3V 600mA LDO Regulator (LCSC MOQ 5) | SOT-23-5 | Diodes Incorporated | `AP2112K-3.3TRG1` | `C51118` | $0.1685 | $0.8425 | [LCSC](https://www.lcsc.com/product-detail/C51118.html) |
| `U4` | 4 | `AP63205WU` | 3.8-32V to 5V 2A Buck Converter | TSOT-23-6 | Diodes Incorporated | `AP63205WU-7` | `C2071056` | $0.4675 | $1.8700 | [LCSC](https://www.lcsc.com/product-detail/C2071056.html) |
| `D1` | 5 | `NUP2105L` | Dual 24V CAN ESD/TVS Diode (LCSC MOQ 5) | SOT-23 | onsemi | `NUP2105LT1G` | `C14486` | $0.0809 | $0.4045 | [LCSC](https://www.lcsc.com/product-detail/C14486.html) |
| `D2, D3, D4` | 50 | `1N5819WS` | 40V 1A Schottky Diode (LCSC MOQ 50) | SOD-323 | Guangdong Hottech | `1N5819WS` | `C191023` | $0.0115 | $0.5750 | [LCSC](https://www.lcsc.com/product-detail/C191023.html) |
| `D5` | 10 | `SMBJ18A` | 18V 600W Unidirectional TVS Diode (LCSC MOQ 10) | SMB (DO-214AA) | Jingdao Microelectronics | `SMBJ18A` | `C353379` | $0.0412 | $0.4120 | [LCSC](https://www.lcsc.com/product-detail/C353379.html) |
| `F1` | 20 | `500mA` | 30V 500mA Resettable PTC Fuse (LCSC MOQ 20) | 1812 | Jinrui | `JK-MSMD050-30` | `C369168` | $0.0317 | $0.6340 | [LCSC](https://www.lcsc.com/product-detail/C369168.html) |
| `L1` | 5 | `4.7uH` | 4.7uH 6A Shielded Power Inductor (LCSC MOQ 5) | 7.3x6.6mm | cjiang | `FXL0630-4R7-M` | `C167220` | $0.1695 | $0.8475 | [LCSC](https://www.lcsc.com/product-detail/C167220.html) |
| `J2` | 5 | `TYPE-C-31-M-12` | USB 2.0 Type-C Receptacle (16P LCSC MOQ 5) | SMD+THT | Korean Hroparts Elec | `TYPE-C-31-M-12` | `C165948` | $0.1737 | $0.8685 | [LCSC](https://www.lcsc.com/product-detail/C165948.html) |
| `SW1, SW2` | 40 | `GT-TZ084B-H015-L1` | Tactile Pushbutton Switch BOOT/RESET (LCSC MOQ 40) | 5.2x5.2mm | G-Switch | `GT-TZ084B-H015-L1` | `C29780122` | $0.0099 | $0.3960 | [LCSC](https://www.lcsc.com/product-detail/C29780122.html) |
| `R1` | 100 | `100R` | 100 Ohm 1% Resistor (LCSC MOQ 100) | 0603 | UNI-ROYAL | `0603WAF1000T5E` | `C22775` | $0.0017 | $0.1700 | [LCSC](https://www.lcsc.com/product-detail/C22775.html) |
| `R2, R3` | 100 | `0R` | 0 Ohm Jumper (100+ tier; MOQ 50) | 0603 | UNI-ROYAL | `0603WAF0000T5E` | `C21189` | $0.0021 | $0.2100 | [LCSC](https://www.lcsc.com/product-detail/C21189.html) |
| `R4, R9` | 100 | `10k` | 10 kOhm 1% Resistor (LCSC MOQ 100) | 0603 | UNI-ROYAL | `0603WAF1002T5E` | `C25804` | $0.0017 | $0.1700 | [LCSC](https://www.lcsc.com/product-detail/C25804.html) |
| `R5, R6` | 100 | `5.1k` | 5.1 kOhm 1% Resistor (LCSC MOQ 100) | 0603 | UNI-ROYAL | `0603WAF5101T5E` | `C23186` | $0.0015 | $0.1500 | [LCSC](https://www.lcsc.com/product-detail/C23186.html) |
| `R7` | 100 | `100k` | 100 kOhm 1% Resistor (LCSC MOQ 100) | 0603 | UNI-ROYAL | `0603WAF1003T5E` | `C25803` | $0.0030 | $0.3000 | [LCSC](https://www.lcsc.com/product-detail/C25803.html) |
| `R8` | 100 | `16k` | 16 kOhm 1% Resistor (100+ tier) | 0603 | UNI-ROYAL | `0603WAF1602T5E` | `C4210` | $0.0016 | $0.1600 | [LCSC](https://www.lcsc.com/product-detail/C4210.html) |
| `C4, C9, C10, C13, C14, C15, C17` | 100 | `100nF` | 100nF 50V X7R Capacitor (LCSC MOQ 100) | 0603 | Yageo | `CC0603KRX7R9BB104` | `C14663` | $0.0052 | $0.5200 | [LCSC](https://www.lcsc.com/product-detail/C14663.html) |
| `C5` | 50 | `1uF` | 1uF 50V X5R Capacitor (LCSC MOQ 50) | 0603 | Samsung Electro-Mechanics | `CL10A105KB8NNNC` | `C15849` | $0.0147 | $0.7350 | [LCSC](https://www.lcsc.com/product-detail/C15849.html) |
| `C6, C7, C16` | 20 | `10uF` | 10uF 25V X5R Capacitor (LCSC MOQ 20) | 0805 | Samsung Electro-Mechanics | `CL21A106KAYNNNE` | `C15850` | $0.0310 | $0.6200 | [LCSC](https://www.lcsc.com/product-detail/C15850.html) |
| `C8` | 20 | `10uF` | 10uF 50V X5R Capacitor (LCSC MOQ 20) | 1206 | Samsung Electro-Mechanics | `CL31A106KBHNNNE` | `C13585` | $0.0619 | $1.2380 | [LCSC](https://www.lcsc.com/product-detail/C13585.html) |
| `C11, C12` | 10 | `22uF` | 22uF 16V X5R Capacitor (LCSC MOQ 10) | 0805 | Samsung Electro-Mechanics | `CL21A226MOQNNNE` | `C98190` | $0.0449 | $0.4490 | [LCSC](https://www.lcsc.com/product-detail/C98190.html) |
| `J1` | 1 | `CCBDM20` | OBD-II 16-Pin Male Right-Angle (Hand-Solder) | THT | Generic | `CCBDM20` | — | $15.1100 | $15.1100 | [eBay](https://www.ebay.com/itm/307150583236?_trksid=p4375194.c102726.m162918) |
| `PCB` | 5 | `1.6mm` | Green, HASL (Bare PCB, Self-Assemble) | JLCPCB | JLCPCB | `PCB` | `PCB` | $0.8000 | $4.0000 | [JLCPCB](https://jlcpcb.com) |
| `Stencil` | 1 | `Standard` | Solder Paste Stencil (Self-Assemble) | JLCPCB | JLCPCB | `Stencil` | `Stencil` | $10.0000 | $10.0000 | [JLCPCB](https://jlcpcb.com) |
| `Shipping (JLCPCB)` | 1 | `Standard` | JLCPCB Bare PCB + Stencil Shipping | JLCPCB | JLCPCB | `Shipping` | `Shipping` | $10.0000 | $10.0000 | [JLCPCB](https://jlcpcb.com) |
| `Shipping (LCSC)` | 1 | `Standard` | LCSC Parts Shipping | LCSC | LCSC | `Shipping` | `Shipping` | $10.0000 | $10.0000 | [LCSC](https://www.lcsc.com) |
| `Tax` | 1 | `Tax` | Sales Tax (10%) | SCCo 10% | SCCo | `TAX` | `TAX` | $7.2792 | $7.2792 | [CDTFA](https://cdtfa.ca.gov/taxes-and-fees/rates.aspx) |

Note: `J1` (the OBD-II port) is not usually available from Macchina, so an alternative from other sites such as [this one from eBay](https://www.ebay.com/itm/307150583236) for ~$15 will work as well.

## Standards
black bear observes SAE J1962, SAE J1979, ISO 15765, and ISO 14229 standards.  

## Disclaimer
> [!WARNING]
> THE BLACK BEAR HARDWARE DESIGNS, SCHEMATICS, PCB FILES, GERBERS, CAD MODELS, BILL OF MATERIALS, DOCUMENTATION, AND FIRMWARE CONFIGURATIONS (COLLECTIVELY, THE "PROJECT MATERIALS") ARE PROVIDED ON AN "AS IS" AND "AS AVAILABLE" BASIS, WITHOUT WARRANTY OF ANY KIND, EXPRESS, IMPLIED, OR STATUTORY, INCLUDING BUT NOT LIMITED TO THE IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT, OR REGULATORY, SAFETY, OR AUTOMOTIVE COMPLIANCE.
>
> TO THE FULLEST EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT SHALL THE AUTHOR(S) OR CONTRIBUTOR(S) BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, OR ANY LOSS OF DATA, USE, GOODWILL, PROFITS, OR OTHER INTANGIBLE OR TANGIBLE LOSSES, RESULTING FROM (A) YOUR FABRICATION, ASSEMBLY, MODIFICATION, OR USE OF OR INABILITY TO USE THE PROJECT MATERIALS; (B) ANY PROPERTY DAMAGE OR PERSONAL INJURY; OR (C) ANY THIRD-PARTY FIRMWARE, SOFTWARE, OR COMPONENTS USED IN CONNECTION WITH THIS PROJECT, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.