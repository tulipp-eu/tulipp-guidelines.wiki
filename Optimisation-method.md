## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 40 |
| Guideline Responsible (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Reviewer (Name, Affiliation) | Boitumelo Ruf, FHG |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | Application developers |
| Guideline Keywords (Category) | Code optimisation strategy |

## Guideline advice

Define and use metrics before any optimisation and focus on the most impacting parts of your application first. Be ready to also define error margins for your reference output data.

## Insights that led to the guideline

When you port an application on a target and optimise if to get higher performance you often face a dilemma: "what part of the code to start with?".

Since the first implementation of the application if often developed on a desktop PC and written with high abstraction level languages, it is difficult to figure out what part of this code is the most demanding for resources (memory, CPU time...).

Optimisation is a risky and time consuming activity.
The main risk is to produce a code that will not produce the very same results as the reference one.
Changing the operations to optimise a computation might change the computation noise and change the final values of the data.

Since the optimisation process will require time, starting optimising the source code without any clue on metrics, performance indicators you want to optimise and their initial values is very like finding a way with no GPS or map.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

The first recommendation is to define margins on the output reference test data.
Too often, the processing is validated by a bit to bit comparison of the output results while the really important fact is to still get a meaningful result.
This allows the developers to modify the application code and to check that they achieved their goal by getting correct meaningful results within the error margins.

The second recommendation is to define the performance indicators that are required for the implementation of the application. It could be the used memory resources, the CPU time spent in functions, the latency of a computation or the power-consumption of the whole application.
Whatever is meaningful for the application must be measured.
The initial value of each indicator must be known and have to be monitored throughout the whole optimisation process.
The initial value is firstly used to help the developers figure out the parts of the code that need to be optimised in priority because of the high proportion of their impact on the indicators versus the total impact of the application.
Proceed function by function, starting from the most impacting one.

## Instantiation of the recommended implementation method in the reference platform

For the reference platform we developed means from the tool chain, through the operating system and down to the hardware to be able to get measurement from the application.
The platform allows the application developer to put tags in the code that will allow an identification of the part of the application that has to be measured.
The consortium also developed a board to measure the power consumption.
The measurements from this board can be synchronised with the tags which allows an identification of the most power demanding parts of the application.

## Evaluation of the guideline in reference applications

Each use case defined Key Performance Indicators (KPIs) at the very beginning of the project.
The KPIs were measured on the first implementation of the application and are monitored during the development.
For the medical use case we used 2 main KPIs:
- the processing latency of an image: because surgeons need to have a short latency when they move their hands they must see what they do on the screen.
- the power-consumption: because the final product is embedded in a closed cabinet and can only evacuate a limited part of the heat.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2340)  

## Related guidelines
1. [Adjust Your Algorithm to the Underlying Architecture](Adjust-Your-Algorithm-to-the-Underlying-Architecture)
