## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 17 |
| Guideline Responsible (Name, Affiliation) | Sebastian Monka, Aleksej Buller, Fraunhofer IOSB|
| Guideline Reviewer (Name, Affiliation) | Paul Rodriguez, HIPPEROS |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | HW designers, System architect |
| Guideline Keywords (Category) | UAV control, serial I/O, UART |

## Guideline advice
The most important step for getting the EMC2 Board to work with an UAV is to establish a connection. 
There are different steps to be achieved in order to get a proper running platform that can be used to develop the application and well connected to the development environment to get the best possible development experience.

## Insights that led to the guideline
The TULIPP platform provides an environment for low power and high performance image processing. Especially users in the field of robotics can benefit from environments like this. Therefore it is important to describe the implementation of I/O ports through the whole stack of hardware and tools.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
This guideline exhibits the need for standards to interconnect the hardware parts one to another but also to benefit from opensource software on top of well defined and widely used interfaces.

## Instantiation of the recommended implementation method in the reference platform
This guideline is illustrated through the development of the UAV use case

### Setting up in Vivado
First of all a Hardware Platform has to be built in Vivado where all the in/- and outputs are defined. 
The Zynq 7030 uses different MIO Ports which can be made „external“ by changing to EMIO in Vivado.
- By double clicking the "Zynq Processing System Block" you can make for example the UART1 Port EMIO. Right click on the UART1 Port in the Block Diagram and you can select "make external".
- In this step you decide which output you prefer. You can use the UART as an RS232 output or you can choose an 1.8V TTL output. Unfortunately 3.3V is not possible because of the dependency to a High Performance Bank on the FPGA. These banks only support up to 1.8V on the Zynq 7030.
- Next you define the constraints by hand or you use the I/O Planning section after the synthesis to define the ports of the newly generated outputs with the help of Vivado. Run the implementation and generate the bitstream. To use the new hardware design you need to export the .hdf file including the bitstream.

### Building the distribution with Petalinux
Petalinux is a tool which is based on „Yocto“ where you can fastly generate your own linux distribution for testing your hardware. 
Please be aware that this distribution is not fully recommended for the UAV use case as it is not a real-time OS and will therefore not guaranty the deadline of the executed tasks. However, this operating system is widely used on the Zynq platform and it is valuable to describe it here. Note that the HIPPEROS operating system developed in Tulipp is also integrated in the SDSoC environment of Xilinx and will offer the same IO services as Petalinux.

Informations about how to setup a Petalinux Environment and how to use Petalinux can be found inside the [Xilinx Documentations](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_2/ug1157-petalinux-tools-command-line-guide.pdf).
- At first create a new project and get the hardware description file from Vivado to synchronize with the EMC2 Board. When this had been done the project can be configured.
- Include the libraries you want to use from the Petalinux „Filesystem Package“. 
- After doing that the project can be built. Petalinux creates different files which need to be combined into a BOOT.bin file and an image.ub file. These files need to be included into the BOOT folder of the SD-card that is connected to the Zynq and that contains the bootloader, the operating system and the applications. The SD-card can be used as a data storage device for the application.

### Generation of an executable file
To compile your Application you need to use Xilinx SDSoc or SDK.
- Create a new Application project and choose linux as the platform you want
- You need to select the stage folder in the Petalinux build which contains the rootfs of the new system
- You are able to compile your main, if your program depends on libraries or files you need to define them inside the build configurations.

### Executing an Application
Place the 3 files in the Boot Folder of the SD-card and power on the EMC2. While flashing the FPGA the green LED should light half a second and then turn off. If this is not the case probably there is something wrong with the generated boot files in Petalinux or Vivado.
- unmount the SD-card from the workstation
- plug it on the target board and switch the board on.
- Connect the EMC2 Board with the UART0 to USB connector and establish a serial connection. In Linux the board can be found on the /dev/ttyUSB0 port and uses a baud rate of 115200. Note that depending on the workstation hardware and the Linux distribution, the USB might appear as another device name. To check that name, use "dmesg -w" command. When the USB is connected to the workstation, Linux puts a message that indicated that a new device is connected and gives the name of that device. 

### UAV Control
Our UAV is equipped with a Pixhawk 4 autopilot. This flight controller is an open source autopilot. The APM / Pixhawk platform is extremely flexible in terms of functionality as well as in hardware enhancements, firmware, and add-on software (for various OS) developed by a large developer community. With APM it is possible to control any kind of model, the most important variants are APM: Copter for Multicopter, APM: Tarpaulin for Surface Models and APM: Rover for Vehicles (also suitable for boats). Incidentally, the old names are ArduCopter, ArduPlane and ArduRover [6].

Our drone "speaks" MAVLink (messaging protocol).

To communicate with the Tulipp-Drone, an intermediary (translator) is needed. The Tulipp Platform transfers the image coordinates of the obstacle via USB (/dev/ttyUSB0) to the mediator. The mediator reads the current position of the UAV (GPS) via the autopilot (GPS-Sensor), calculates new waypoints (3D coordinates), encodes them in new Mavlink matches and sends Mavlink-Messages to the drone via a UART (/dev/ttyAMA0).

A role of the mediator takes over a Raspberry Pi [8], single-board computer. The conversion algorithms are programmed in Python [9][10].

The autopilot is configured via Mission Planner [11] for communication with Raspberry Pi via the telemetry interface.

## Evaluation of the guideline in reference applications
This method was used to develop the UAV use case in the Tulipp project. It exhibits the basic interfaces required for the software stack used on top of the hardware platform.

### Tulipp-Platform renewal, change to new FPGA
Since mid-2017 we are implementing our algorithms for obstacle detection using a stereo camera system on a new Tulipp platform with MPSoC module with Xilinx Zynq UltraScale + ZU3EG-1E from TRENZ-Electronic (TE0820) [4] on the carrier board EMC2-DV of Sundance Technology [1]. The hardware implementation on the FPGA has been adjusted accordingly in Vivado. Our stereo camera system is based on the hardware worked out for us by Synective Labs (Block Diagram). To process the two video streams on the FPGA, a Cameralink frame grabber FMC board [2] is used. An operating system (e.g. Hipperos or petalinux) on our board is currently not installed. Our algorithms have been implemented with SDSoC in C/C++ [5]. The FPGA runs in standalone mode. Activation of the serial interface is similar to Zynq-7030. 

## References
[1] EMC2-DP Board: https://www.sundance.technology/som-cariers/pc104-boards/emc2-dp/

[2] FMC-CL Dual camera link LPC FMC: 
 https://www.sundance.technology/system-on-modules-som/fmc-modules/io-modules/fmc-cl/

[3] PCI-104 Power Supply: https://www.sundance.com/product-range/sundance-products/pc104/smt1024/

[4] TRENZ TE0820 : https://wiki.trenz-electronic.de/display/PD/TE0820+SDSoC

[5] Link to SDSoC Environment Platform Development Guide: https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_4/ug1146-sdsoc-platform-development.pdf

[6] Ardupilot: http://ardupilot.org/copter/index.html

[7] MAVLink Protocol: https://mavlink.io/en/

[8] Raspberry Pi: https://www.raspberrypi.org/

[9] Pymavlink Libraries: https://mavlink.io/en/mavgen_python/

[10] Python: https://www.python.org/

[11] Mission Planner: http://ardupilot.org/planner/


[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2317)  

## Related guidelines
none  
