## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 43 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Magnus Peterson, Synective |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice



## Insights that led to the guideline

TDMA stands for Time Division Multiple Access.
It schedules access from software tasks to a hardware resource during slots of time.
The utilization time of a hardware resource is thus divided into slots.
Each task is given a set of slots through a sequence that repeats periodically.

The time slots allows time isolation between tasks. Each task can get the feeling it is executing alone on the system while when it executes, there is no other concurrent task running.

This way of building system simplifies the integration while the system is then turned into a composable architecture.
Since each task is isolated from the others, the properties of that task (in particular execution time) will not change when other tasks are added and integrated.

This way of scheduling is largely used in real-time operating systems as it allows the implementation of hard real-time constraints.
The task is only allowed to execute on its time-slots and is preempted when its time is out.

One drawback of this method is the potential to lose CPU time with empty slots.
This comes when a task does not have anything to process during its time-slot.
Since the time-slot allocation is static (for real-time reasons) and defined at design-time, there is no possibility to use that empty slot to execute another task.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

The operating system of the Tulipp project allows TDMA scheduling.
(To be checked with Antonio: is that true? and how?)

## Instantiation of the recommended implementation method in the reference platform

(To be checked with Antonio: was it used in any use case of Tulipp?)

## Evaluation of the guideline in reference applications


## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2343)  

## Related guidelines

