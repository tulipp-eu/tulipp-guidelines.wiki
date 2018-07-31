# Review of Guideline #5

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?

Yes. The guideline is relevant for people that make high-level architecture decisions (i.e., system architects) and people tasked with realising specified hardware functions (i.e., hardware designers).

## Is the expertise required to write the guideline correctly specified?

Yes. Hardware design expertise is necessary.

## Are the keywords well selected?

No. The guideline is mainly about IP core selection. If a using particular IP core is a requirement, it will also limt the choice of computing platform. Thus, the keywords should be "IP core selection" and "Platform selection". Feel free to add other keywords.

The current keyword "Critical component selection" is OK, but imprecise. The guideline does not provide insights regarding CPU selection.

## Are parts of the guideline too generic or too specific?

The guideline gives a nice overview of how to choose IP cores. ASIC design is hardly covered and seems of little relevance to both the key message of the guideline and TULIPP. I suggest that the guideline is renamed to something along the lines of "IP core selection for FPGA-based image processing platforms" and that the discussion of ASICs is removed.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?

No. It should refer to Chapter 3 for the hardware overview and Chapter 2 for the particular challenges of embedded image processing (i.e., stringent power/performance demands and low time-to-market requires component reuse through IP cores).

## Does the guideline specify the work done in the project that can benefit from the guideline?

Not really. The instantiation and evaluation sections are vague and need to be improved. See below for more detailed suggestions.

## Other comments

1. **Guideline advice**: Remove the discussion of CPU inside the FPGA as it is typically unnecessary when we have hard CPUs on chip. Also, remove the discussion of ASICs. The key advice is to carefully select IP cores to minimise development time.

2. **Insights that led to the guideline**: The first paragraph is good, but the second paragraph is imprecise. In particular, the statement "we have a CPU integrated into the FPGA" is incorrect. The Zynqs contain hard ARM cores and an FPGA fabric on the same chip. I suggest to remove the second paragraph since it is off message.

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**: This section is good.

4. **Instantiation of the recommended implementation method in the reference platform**: Too vague. A list of steps to take to search for IP cores and evaluate their usefulness should be added.

5. **Evaluation of the guideline in reference applications**: Too vague. Which IP cores did we use in the starter kit? What did we use them for? How did they perform? What did we learn?

6. **References and related guidelines**: The author needs to check for related guideline and add links to them.

## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 31/97/2018: Guideline reviewed.