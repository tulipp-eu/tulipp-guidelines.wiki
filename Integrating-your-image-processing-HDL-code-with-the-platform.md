## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 15 |
| Guideline Responsible (Name, Affiliation) | Fatima Kishwar, Sundance |
| Guideline Reviewer (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Audience (Category) | Toolchain designers, Application developers, System architects |
| Guideline Expertise (Category) | HW designers |
| Guideline Keywords (Category) | FPGA, System optimisation |

## Guideline advice
If you have a handcrafted HDL code that can do part of the processing, you want to integrate it with your SDSoC design in order to enhance acceleration and resource usage (well Handcrafted HDL is more resource efficient than High-Level Synthesis).
 
## Insights that led to the guideline 
Feature-based Simultaneous Localization and Mapping (SLAM) algorithm have as the first processing step the feature detection and description task. They are computationally intensive and can operate on streaming data. Thus, they are suitable for FPGAs. The availability of HDL based implementations for some functions like Harris or FAST corner detection algorithms require different methods if we want also to accelerate other part of the algorithm using SDSoC. 

## Recommended implementation method of the guideline along with a solid motivation for the recommendation 
The implementation of such a design depends on the requirement of the application. Certain applications needs as an input the processed data and the image data. In that case creating the Vivado platform require both AXI Video DMA (VDMA) for image acquisition and DMA for processed data (in the case of ORB descriptor, it would be the corner position and the binary descriptor of the corner).
 
## Instantiation of the recommended implementation method in the reference platform  
There is two kind of Cameras used in TULIPP's projects, HDMI-based and Cameralink-based Camera. The combination of EMC2 and Avnet HDMI Input/Output FMC was used in a Sobel and motion detection demo. Integrating HDL with this platform require finding-out the stream of pixels and the synchronization signals. One way to do that is using the signals out of the Avnet VHDL module fmc_imageon_hdmi_in.vhd (de, vblank, hblank and data). Note that 'vblank' and 'hblank' are different from 'vsync' and 'hsync'. 

## Evaluation of the guideline in reference applications
Yet to be done.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2315)  

## Related guidelines
none  