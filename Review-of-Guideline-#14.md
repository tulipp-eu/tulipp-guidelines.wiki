# Review of Guideline #14

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?

Yes.

## Is the expertise required to write the guideline correctly specified?

Yes.

## Are the keywords well selected?

Yes. I added FPGA since the guideline is FPGA-specific.

## Are parts of the guideline too generic or too specific?

The insight is generic, and the implementation method is specific for the TULIPP Starter Kit. So, it pretty much hits the mark -- well done!

The guideline is imprecise since the insight seems to indicate that the goal of fusing the accelerators is to avoid communication through main memory (which will be detrimental to performance). The guideline advice does not clearly explain this and I was mislead to think that the problem was FPGA-internal buffers that was the problem. This is easy to fix -- simply state that the overhead is memory bandwidth in explicitly in the advice.

Also, it does not make sense to specify the magnitude of fusing (i.e., "Fuse as much as possible"). It is sufficient to state that the developer needs to avoid that accelerators communicate through memory. Presumably, the limiting factor is the amount of buffering available. If you have sufficient space to buffer the intermediate data, the guideline advice will work. Otherwise, you must go to memory and the guideline does not apply. 

Finally, the title needs to change. I'm suggesting "Streaming accelerators should use on-chip resources for communication"

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?

No. It should be referenced within the application chapters when they discuss streaming implementations with more than one accelerator stage.

## Does the guideline specify the work done in the project that can benefit from the guideline?

## Other comments

1. **Guideline advice**: Improve precision. See above.

2. **Insights that led to the guideline**: Improve precision. See above.

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**: OK. Clearly reference the components of the Starter Kit that you are leveraging.

4. **Instantiation of the recommended implementation method in the reference platform**: Too short. What is the Image Processing Library (IPL)? Which functions in the IPL are relevant? Adding an example would be very nice if you can simplify it enough so that it is readable.

5. **Evaluation of the guideline in reference applications**: Needs to be added. Select some results from the IPL that show the benefit of fusing.

6. **References**: OK.

## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 15/08/2018: Guideline reviewed. 