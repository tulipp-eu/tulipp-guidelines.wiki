# Review of Guideline #3

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
Yes, assuming "System architect" is used as a category for other guidelines. 
## Is the expertise required to write the guideline correctly specified?
It says "TBD", presumably "To Be Decided?" In that case, no. Hardware/Power related question.
## Are the keywords well selected?
I would add something related to "consideration", as the guideline points out a consideration to be taken for when a system is ready-to-use.
## Are parts of the guideline too generic or too specific?
I think that the guideline applies to SDRAM-based FPGAs, which is a detail well specified later on, but it's not too specific to be at the Guideline advice level.
## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
No. It fits in chapter 6 (Meeting embedded image processing application requirements with high productivity), or chapter 7.1 (The hardware platform choice). Depends on how this topic is approached.
## Does the guideline specify the work done in the project that can benefit from the guideline?
No, the current work (measurement tools) has been designed and used due to guidelines like this one.
## Other comments

1. **Guideline advice**:
-
2. **Insights that led to the guideline**: 
-
3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:
-
4. **Instantiation of the recommended implementation method in the reference platform**:
In here, previous to clarifying the fact that not all vendors provide power measurement capabilities, maybe it'd help to clarify that some vendors actually base their products on this statement. Microsemi, for example, designs FPGAs which are flash-based, and one of their claims is low power usage and avoiding configuration consumptions. Maybe changing "Not all vendors" by "Not all the SDRAM-based FPGA based board vendors" would help.
5. **Evaluation of the guideline in reference applications**:
-
6. **References**: 
-

## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 30/08/2018: guideline reviewed. 