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
Use Hardware in the loop (HIL) testing with early prototypes rather than waiting for a fully integrated piece of hardware, meaning the computing hardware platform integrated with the sensors and actuators in the end product.

## Insights that led to the guideline
The emc2 board embeds an embedded processor and a lot of interfaces.
If the developer connects all the sensors and actuators and tries to develop his application with all the constraints of that equipment, he will face a high difficulty as it will be very difficult to understand what is going wrong and to track the bugs.  
As an example, in order to make a drone _flyable_ several steps are necessary. But in order to test a collision avoidance algorithm, you need to have a flying drone as you need to have closed loop tests.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
If you use a drone simulation to test your algorithms you can do this in parallel with the integration work and save time. This also gives you the advantage of a higher testing density as your are not limited to the Weather or risks of drone crashes.

## Instantiation of the recommended implementation method in the reference platform
The reference platform ease the HIL methodology because the interfaces we selected allows the hardware to be inserted in other systems.
Among other, the HDMI and Ethernet interfaces are standards that opens the platform to the workstation or other equipments that use the same widely used standards. The collection of standards for embedded image processing of the Tulipp reference platform makes it easy to develop and test applications.  
Connecting you embedded device to a simulation environment provides the device with the necessary stimuli and allows you to test the results on the workstation. 
You can connect the sensors to the workstation to test that your algorithm works, develop it with your development tool chain and get the expected results. You can record the input from the sensors and inject this as a stimuli to the embedded device, collecting the results and comparing the results with the expected ones.  
Using this methodology, you can develop the algorithm piece by piece and integrate it with the hardware at each step which is easier than doing a full integration of an application at once while it allows you to see bugs or adjust you code to the embedded constraints of the target.   
This guideline would fit in D1.3, Chapter 6.1 (Generic development process).

## Evaluation of the guideline in reference applications
The method described in this guideline has been used during the development of the drone use case of the Tulipp project by Fraunhofer.
We connected the board to a workstation with HDMI output. We used the PC HDMI output as a camera and connect it to the board. The output of the board was connected to a screen to check the results.
Connecting the drone to a simulator allowed to test the algorithms without having to make the drone actually fly and removed the risk to crash.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2316)  

## Related guidelines
none  
