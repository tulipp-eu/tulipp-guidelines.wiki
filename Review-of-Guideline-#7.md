# Review of Guideline #7

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
Yes
## Is the expertise required to write the guideline correctly specified?
Not specified
## Are the keywords well selected?
Yes
## Are parts of the guideline too generic or too specific?

The recommended implementation method is quite generic, but almost trivial: "The user should always take in consideration the different approaches a new family of FPGAs or a new part have when interfacing I/O.". The rest of "Recommended implementation method..." are mostly explanations that SW can only detect some HW errors, but not all - it is also right. If TULIPP could propose any generic solution of the described problem (at least for a part), it would be great.
 
## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?

The guideline refers to the chapter 4 of D1.2 & D1.3 (especially 4.5 and 4.7), but only part of component types (FPGA). Maybe we should add a new part 4.8 Upgrading components or somewhat like it if we have more suitable guidelines?

## Does the guideline specify the work done in the project that can benefit from the guideline?

The guideline specifies the work done in the project, but only one situiation/HW is described (upgrading FPGA). If we could refer to other accelerators (GPU), it would be better.

## Other comments

1. **Guideline advice**:

2. **Insights that led to the guideline**: 

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:

I'm not sure if it is really "solid motivation". On the one hand HW damage prevention is very important, on the other hand we can also write that the board should not be bent too much or soldered with not too hot soldering iron...

4. **Instantiation of the recommended implementation method in the reference platform**:

A very concrete situation is described - upgrading from Z7015 to Z7030.

5. **Evaluation of the guideline in reference applications**:

Not described
 
6. **References**: 

There are no references in the guideline. Probably references to descriptions some TULIPP components could be referenced. 


## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 23/08/2018: guideline reviewed. 