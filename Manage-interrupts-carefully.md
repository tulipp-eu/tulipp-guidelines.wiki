## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 41 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | TBD, TBD |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | OS designers, Application developers |
| Guideline Keywords (Category) | optimisation |

## Guideline advice



## Insights that led to the guideline

Real-time applications have to receive data and process it at the same pace.
Generally the sensor delivers an interrupt when data is available.
While the interrupt allows the processing system real-time reaction to the incoming data, the management of this interrupt can lead to very poor performance when done with no care.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

A very poor way to manage interrupt would be to call the processing function from the interrupt because it then prevent the system from being able to manage any new interrupt.
The full processing must be done outside of the interrupt. The interrupt must be as short as possible, taking care of the buffer management by updating its status.

Do not forget that the processor will need to save registers or swap context while entering an interrupt. So, another impact of having too much code in the interrupt is the necessity to save a lot of registers, which takes a long time, each time the processor enters anew the interrupt management code.

The programmers generally allocate a circular buffer in the global memory to receive the sensor data.
The depth of this circular buffers must be computed according to the data flow to overcome potential 

This often turns into 


## Instantiation of the recommended implementation method in the reference platform



## Evaluation of the guideline in reference applications



## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2341)  

## Related guidelines

