## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 10 |
| Guideline Responsible (Name, Affiliation) | Asbjørn Djupdal, NTNU |
| Guideline Reviewer (Name, Affiliation) | Antonio Paolillo, HIPPEROS |
| Guideline Audience (Category) | Toolchain designers |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | Toolchain |

## Guideline advice

Automate as much as practically possible with scripts. 

## Insights that led to the guideline  

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

While GUI IDEs are convenient for certain operations and for certain
stages of the tool learning process, sometimes productivity can be
enhanced by switching partially or fully to command line tools and
scripting languages.  Most development tools, such as Xilinx SDSoC,
can be completely controlled from the command line and scripted with
TCL.  Time should be spent to learn these capabilities. 

Examples of operations suited for scripts:

1. Repetitive and/or error prone operations.  Example: Regression
testing a new build on the HW platform, when interactive debugging
capabilities are not needed.

2. Complex operations where the steps are unlikely to be remembered to
the next time it is required.  Example: Running an experiment on the
board and creating reports from program runs

3. Using the toolchain on systems where a GUI is impossible or
impractical.  Example: The toolchain is installed on a build server
and the network connection to the developer desktop is too slow for
comfortably forwarding the GUI. 

## Instantiation of the recommended implementation method in the reference platform  

Makefiles, deployment and debugging scripts are supplied for all
example programs. 

## Evaluation of the guideline in reference applications

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2310)  

## Related guidelines
none  

