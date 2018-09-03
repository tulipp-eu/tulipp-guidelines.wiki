# Review of Guideline #22

## Formatting

| Item | Outcome |
| ---  | ---     |
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
Yes. The guideline is relevant for software developers which design application being accelerated in hardware and toolchain designer who want to automate these steps.

## Is the expertise required to write the guideline correctly specified?
No, it is missing. I would propose HW/SW designers, but because these two categories of experts are not available, i suggest **Application developers**.

## Are the keywords well selected?
No. The guideline is mainly about writing well structured code (C,C++ or SystemC) keeping HLS in mind. Thus, the keywords should also include "**HLS**" , "**C**", "**C++**" and "**SystemC**". Feel free to add other keywords.

## Are parts of the guideline too generic or too specific?
It is a little bit too generic. The link to the TULIPP toolchain should be made more clear. Maybe, put some examples to the guideline.

Also the title of this guideline is too generic. Suggestions: Writing well structured code for Hardware keeping HLS in mind.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
The guideline does not refer to the handbook or the deliverable.

There should at least be a reference of this guideline in chapter 5 (D1.3) while it deals several time with HLS programming. If D1.3 include a section about code optimization, it would also be a right place to refer the handbook.

## Does the guideline specify the work done in the project that can benefit from the guideline?
No, but it should. Their could be a link to the toolchain (STHEM). How it is useful for the toolchain developers?
## Other comments

1. **Guideline advice**: It is short, and that is good. For the first reading, I asked myself what compute intensive functions are meant. Clarify which functions are used.

2. **Insights that led to the guideline**: The insights section is good. I would keep it the way it is, but I would also add some information to explain why the rewriting was needed.

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**: This part is well written. The reader get some sorted recommendation for writing code increasing the possibility that the code will be HLS compatible.

4. **Instantiation of the recommended implementation method in the reference platform**: Missing.

5. **Evaluation of the guideline in reference applications**: Missing.

6. **References**: Please add here Xilinx User Guide UG902 and cite it in the Recommended implementation section.

Check out the other Guidelines and add them to  the related guidelines:
* 32 [[Ensure Dataflow for FPGAs by using HLS Inline Subfunctions]]
* 34 [[Avoid using heavy libraries while writing source code for embedded systems]]
* 35 [[Start from a pure C version of the application code before to optimize it for your embedded system]]
## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 03/09/2018: guideline reviewed. 