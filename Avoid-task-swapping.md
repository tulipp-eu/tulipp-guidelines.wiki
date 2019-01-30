## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 42 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Bjorn Gottschall, NTNU |
| Guideline Audience (Category) | OS designers, Application developers |
| Guideline Expertise (Category) | OS designers, Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice

If you need to execute several tasks in parallel, you have to control their scheduling to avoid to spend too much CPU time in the swapping mechanism.

## Insights that led to the guideline

Multi-tasking is the ability for a platform (hardware components and operating system) to deal with several concurrent tasks in parallel.
Even though your platform can handle multi-tasking, running several tasks or applications in parallel, the actual fact is that the tasks are concurrent and using the same resources.

On a mono-core processor, the tasks are actually executed interlaced, one at a time sharing the processor-time. Changing from one task to another is called task-swapping. It is done by the operating system that schedules the tasks execution on the processor. 

Swapping from one task to another requires the operating system to save the context of the current task in order to idle it and restore the context of the next task in schedule to be able to continue its execution.
The saving / restore mechanism requires many memory-copy operations and is time consuming.
When too many tasks have to be scheduled and / or when the tasks are swapped too often, then a tremendous time is spent in the swapping operation and lost for effective computation.

On multi-core processor, the operating system usually hides the cores to the users and manages the mapping and scheduling of tasks. It is however usually possible to configure these operating systems to manually attach each process (or task) on a defined core to avoid task-swapping. 

On many-core processors, the operating system often see the cores as separate mono-core processors and allow the users to map their tasks on each core.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Write the application to control the tasks yourself or chose operating systems with scheduling policies that will avoid task swapping or that allows you to fine-tune the scheduling of your tasks.

While task-swapping already causes a performance issue while it takes CPU time for internal scheduling, it is a hazardous for real-time application as tasks will fail to meet the deadlines because their execution time budget will be reduced. Therefore, real-time application should always have a strong scheduling mechanism and the users should be able to configure the scheduling policy.

## Instantiation of the recommended implementation method in the reference platform

The Maestro operating system of Hipperos developed in Tulipp allows the user to define his own scheduling policies.
The tool chain developed by NTNU helps the user to define the right mapping and scheduling for the application to run efficiently.

## Evaluation of the guideline in reference applications

Such a mechanism allows tasks to be segregated over time and never execute at the same time on the same processor. This removes the need for the operating system to swap the tasks. The swapping being defined at design time.

On the medical use case the application is hard real-time continuously taking X-ray images to produce a video stream that allows the surgeon to see inside the body of a patient during surgery.
The picture is taken by sending radiation through the body of a patient.
Regulation law says that you cannot send radiation to a human if it is not for a purpose.
The purpose of the device is to take X-ray images.
So each photo that went through the patient must be used to deliver a picture for the medical staff.
Therefore, it is not allowed to lose any frame.

This constraint have been given to the operating system to schedule the tasks. The operating system allows the user to define the tasks periodicity and their deadlines. For the medical application we defined a the periodicity equal to the frame rate and the deadline equal to the maximum allowed latency of 70ms.
With this configuration we know the system are always deliver the result on time.
If, for some reason, the task would last more than the given 70ms, then we would be informed by the operating system and we could investigate that particular case, which most likely would be resulting from a bug in the task itself. 

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2342)  

## Related guidelines
none
