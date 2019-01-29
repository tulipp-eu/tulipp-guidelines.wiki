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
As an example, in order to make a drone _flyable_ several steps are necessary.
After building the drone, it can be manually controlled and its flyability and stability is then tested. 
In another step, a vision system is added and pictures are sent to the pilot that can "see" what the drone sees. 
A next step adds distance computation to let the pilot see potential collision. 
The step after is to connect the vision system to a decision system that inform the pilot of potential collision. 
The very last step is to connect this decision system to the controls and let the drone decide where to go to get from a given starting point to a destination.  
In order to test a collision avoidance algorithm, a flying drone is required as closed testing loops are necessary.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation
Using a drone simulation to test algorithms can be done this in parallel with the integration work and save time. This also gives the advantage of a higher testing density as it is not limited to the Weather or risks of drone crashes.

## Instantiation of the recommended implementation method in the reference platform
The reference platform ease the HIL methodology because the interfaces we selected allows the hardware to be inserted in other systems.
Among other, the HDMI and Ethernet interfaces are standards that opens the platform to the workstation or other equipments that use the same widely used standards. The collection of standards for embedded image processing of the Tulipp reference platform makes it easy to develop and test applications.  
Connecting the embedded device to a simulation environment provides the device with the necessary stimuli and allows to test the results on the workstation. 
Connecting the sensors to the workstation to test the algorithm works allows to develop it with the development tool chain and to get the expected results. The input from the sensors can be recorded and injected as a stimuli to the embedded device. The results can be collected and compared to the expected ones.  
Using this methodology, the algorithm can be developed piece by piece and integrated with the hardware at each step which is easier than doing a full integration of an application at once while it allows to see bugs or adjust the code to the embedded constraints of the target.   
This guideline would fit in D1.3, Chapter 6.1 (Generic development process).

## Evaluation of the guideline in reference applications
The method described in this guideline has been used during the development of the drone use case of the Tulipp project by Fraunhofer.
We connected the board to a workstation with HDMI output. We used the PC HDMI output as a camera and connect it to the board. The output of the board was connected to a screen to check the results.
Connecting the drone to a simulator allowed to test the algorithms without having to make the drone actually fly and removed the risk to crash.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2316)  

## Related guidelines
none  
