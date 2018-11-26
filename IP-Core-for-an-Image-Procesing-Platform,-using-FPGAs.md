## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 5 |
| Guideline Responsible (Name, Affiliation) |Flemming Christensen, Sundance |
| Guideline Reviewer (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Audience (Category) | HW designers, System architect |
| Guideline Expertise (Category) | HW designers |
| Guideline Keywords (Category) | IP Cores; Platform selection; OpenVX; OpenCL; MathWorks, LabVIEW-FPGA; HLS; 'C-to-VHDL'|

## Guideline advice

The choice of an FPGA for an Image Processing system has benefits in terms of flexible Input/Output, as can implement the any camera standard found in Table 1 of the TULIPP [D1.1 Reference Platform](http://tulipp.eu/wp-content/uploads/2016/12/D1.1_Reference_Platform_v1_20161215.pdf) - page 35.
 
An FPGA can also provide pre/-post processing on images. It’s actually possible to add 32-bit and/or 64-bit CPUs inside a bare-bone FPGA and that typically comes as an IP-Core, but it uses a lot of the FPGA resources. 

This is a route to take if your aim to develop a system for eventual volume production, as then possible to create an “Application-Specific-Integrated-Circuit” [ASIC]

## Insights that led to the guideline

If you have chosen an FPGA (Zynq SoC) like the TULIPP "Starter Kit", you should check what IP cores are available and take them into account in your toolchain and development environment.

In the examples and Use-Cases for TULIPP, we have an ARM-CPU integrated into the FPGA by default, so the IP Cores we refer to here will be for the FPGA fabric.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

The biggest problem will be to find a suitable IP-Core, so below are suggestions only:
* In ‘software-land’, then it’s possible to find lots of algorithms and subroutines for even the most demanding image processing applications and many are included in textbooks and free. Publisher, like [Wiley](https://www.wiley.com/en-gb/General+%26+Introductory+Electrical+%26+Electronics+Engineering/Image+and+Video+Processing-c-EEJ1), has more than 50 titles on the subject of image processing and the [OpenCV](http://opencv.org/) community has thousands of programs that are BSD licensed and free.   
* What about ‘hardware-land’?  Well, not many, as highly specialized. The best place is [OpenCores](https://opencores.org/).  This site has 300000+ registered users. The free IP-Cores are typical hardware specific interfaces, rather than Image Processing specific, so restricted and limited use for the TULIPP Starter Kit.	
* The handful of FPGA vendors that sells devices to the open market have their own IP-Cores and you can find them on their respective websites, but they are always locked to the specific vendor and sometimes even to specific devices. Seldom comes with sources, hence can't be enhanced or reduced. They are typical also free, like this example from [Xilinx](https://www.xilinx.com/products/intellectual-property/ef-di-vid-img-ip-pack.html), so difficult to complain. Never seems to support the latest vendor specific tool-chain, hence not very useful.
* Independent vendor IP-Cores, like [BarcoSilix'](https://www.altera.com/solutions/partners/partner-profile/barco-silex.html) are more expensive, but comes with support and typical also portable to next generation of FPGA. 
Options are for 'closed' IP that is sold per use/chip/system, as modern FPGA has unique ID option or full sources and unlimited usage. These IP vendors typical support cross semiconductor cores and also offers Verilog options to enable ASIC implementation
* One important step in the development of algorithms for FPGAs is the move by vendors towards “C-to-VHDL” in different ways and routes. It’s possible to get a software algorithm in either OpenCL, OpenGL, C or C++ (and more options coming) and convert it to target FPGA fabric. This is what TULIPP uses for the tool-chain and enables porting of current applications that can be tested on a CPU and moved to FPGA.
* The high-level Model programming of FPGA is also possible, but expensive. Tools like MathWork's [Simulink](https://uk.mathworks.com/solutions/fpga-design.html) [vendor agnostic] and NI's [LabVIEW](http://www.ni.com/labview/fpga/) FPGA [vendor specific] can create executable code that can be ported to the FPGA found on TULIPP Starter Kit.

## Instantiation of the recommended implementation method in the reference platform

A good and short read is [TULIPP Platform Concept ](http://tulipp.eu/tulipp-platform-concept/) for an overview of a process to select an IP-Core. In terms of priority of approach, then it depends on budget, timescales and personal preference, but selecting an independent vendor to support your development is the most efficient and highly recommended. Plenty of vendors are available. 

## Evaluation of the guideline in reference applications

Some of the TULIPP "Starter Kit" will contain a few examples of IP-Cores that has been selected or developed to support our Use-Cases and these have been shared on [Hackaday IP ](https://hackaday.io/) and the [Medical](tulipp.eu/medical-x-ray-imaging)/[ADAS](tulipp.eu/advanced-driver-assistance) uses the [HDMI Out](https://hackaday.io/project/28240-zynq-ultrascale-hdmi-out) IP-Core and the [UAV](http://tulipp.eu/surveillance-and-rescue-uavs/) Use-Case also uses the [Camera IP](https://hackaday.io/project/27372-cameralink-on-the-zynq-based-tulipp-platform) to get video stream from a camera. One of the TULIPP "Starter Kit", called ["AGRI"](https://www.slideshare.net/SundanceDotCom/tulipp-starter-kit-agri) has a number of IP-Cores that are shared with the community

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%235)  

## Related guidelines
none  