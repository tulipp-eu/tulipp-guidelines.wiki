## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 17 |
| Guideline Responsible (Name, Affiliation) | Sebastian Monka, Aleksej Buller, Fraunhofer IOSB|
| Guideline Reviewer (Name, Affiliation) | Paul Rodriguez, HIPPEROS |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | UAV control, serial I/O, UART |

## Guideline advice
The most important step for getting the EMC2 Board to work with an UAV is to establish a connection. There are different ways to do this:

## Insights that led to the guideline
The TULIPP platform provides an environment for low power and high performance image processing. Especially users in the field of robotics can benefit from environments like this. Therefore it is really important to offer help for easy implementation of I/O ports.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

## Instantiation of the recommended implementation method in the reference platform
---
## Access the UAV through the Serial Port

### Setting up in Vivado
First of all you need to build a new Hardware Platform in Vivado where you define all your in/- and outputs. The Zynq 7030 uses different MIO Ports which can be made „external“ by changing to EMIO in Vivado.
- By double clicking the "Zynq Processing System Block" you can make for example the UART1 Port EMIO. Right click on the UART1 Port in the Block Diagram and you can select "make external".
- In this step you decide which output you prefer. You can use the UART as an RS232 output or you can choose an 1.8V TTL output. Unfortunately 3.3V is not possible because of the dependency to a High Performance Bank on the FPGA. These banks only support up to 1.8V on the Zynq 7030.
- Next you define the constraints by hand or you use the I/O Planning section after the synthesis to define the ports of the newly generated outputs with the help of Vivado. Run the implementation and generate the bitstream. To use the new hardware design you need to export the .hdf file including the bitstream.

### Building the distribution with Petalinux
Petalinux is a tool which is based on „Yocto“ where you can fastly generate your own distribution for testing your hardware. Please be aware that this distribution is not fully recommended by TULIPP but since HIPPEROS is still in development it can be a good alternative for testing. Informations about how to setup a Petalinux Environment and how to use Petalinux can be found inside the [Xilinx Documentations](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_2/ug1157-petalinux-tools-command-line-guide.pdf).
- At first create a new project and get the hardware description file from Vivado to synchronize with the EMC2 Board. When this had been done the project can be configured.
- Include the libraries you want to use from the Petalinux „Filesystem Package“. - After doing that you can build your project. Petalinux creates different files which you need to combine into an BOOT.bin file and an image.ub file. These files need to be included into the BOOT folder of the sd card.

### Generation of an executable file
To compile your Application you need to use Xilinx SDSoc or SDK.
- Create a new Application project and choose linux as the platform you want
- You need to select the stage folder in the Petalinux build which contains the rootfs of the new system
- You are able to compile your main, if your program depends on libraries or files you need to define them inside the build configurations.

### Executing an Application
Place the 3 files in the Boot Folder of the sd card and power on the EMC2. While flashing the FPGA the green LED should light half a second and then turn of. If this is not the case probably there is something wrong with the generated bootfiles in Petalinux or Vivado.
- Connect the EMC2 Board with the UART0 to USB connector and establish a serial connection. In linux the board can be found on the /dev/ttyUSB0 port and uses a baudrate of 115200.
- mount the sd card and execute the application.

### Comments:
- Since 2017 we use for our image processing TE0820 module with Xilinx Zynq Ultrascale+ MPSoC. The petalinux on this board does not work without special settings, therefor for exact information take a look in the Trenz Electronik Wiki: https://wiki.trenz-electronic.de/display/PD/TE0820+SDSoC
- Activation of the serial interface is similar to Zynq-7030
- We use Sundance EMC2-DP-V2 Revision 1 carrier board with TE0820-02-03EG-1EA module
- Link to SDSoC Environment Platform Development Guide: https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_4/ug1146-sdsoc-platform-development.pdf
## UAV Control
Unmanned aerial vehicle
## Evaluation of the guideline in reference applications
Will be added in the future.

## References
EMC2-DP Board: https://www.sundance.technology/som-cariers/pc104-boards/emc2-dp/
FMC-CL Dual camera link LPC FMC: 
https://www.sundance.technology/system-on-modules-som/fmc-modules/io-modules/fmc-cl/
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2317)  

## Related guidelines
none  
