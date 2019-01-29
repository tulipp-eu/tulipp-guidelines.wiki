## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 16 |
| Guideline Responsible (Name, Affiliation) | Sebastian Monka, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Timoteo García Bertoa, Sundance |
| Guideline Audience (Category) | Application developers, HW designers, System architect |
| Guideline Expertise (Category) | Application developers, HW designers, System architect |
| Guideline Keywords (Category) | testing, drones, project management, time management |

## Guideline advice
Use Hardware in the loop (HIL) testing with early prototypes rather then wait for an fully integrated hardware.

## Insights that led to the guideline
The emc2 board uses bulky power supply and is lacking of hardware interfaces like an LVTTL serial port. In order to make it _flyable_ several steps are necessary. But in order to test a collision avoidance algorithm, you need to have a flying drone as you need to have closed loop tests.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
If you use a drone simulation to test your algorithms you can do this in parallel with the integration work and save time. This also gives you the advantage of a higher testing density as your are not limited to the Weather or risks of drone crashes.

## Instantiation of the recommended implementation method in the reference platform
The reference platform ease the HIL methodology because the interfaces we selected allows the hardware to be inserted in other systems.
Among other, the HDMI and Ethernet interfaces are standards that opens the platform to the workstation or other equipments that use the same widely used standards. The collection of standards for embedded image processing of the Tulipp reference platform makes it easy to develop and test applications.

## Evaluation of the guideline in reference applications
The method described in this guideline has been used during the development of the drone application of the Tulipp project by Fraunhofer.
We connected the board to a workstation with HDMI output. We used the PC HDMI output as a camera and connect it to the board. The output of the board was connected to a screen to check the results.
Connecting the drone to a simulator allowed to test the algorithms without having to make the drone actually fly and removed the risk to crash.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2316)  

## Related guidelines
none  
