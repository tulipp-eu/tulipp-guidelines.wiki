# Review of Guideline #15

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
It was not, but I fixed it. The guideline seems to be about about implementation choices (e.g., High Level Synthesis (HLS) vs. an implementation in a Hardware Description Language (HDL). Thus, it is relevant to the tool-chain as the tools must provide both options. However, the choice of implementation method is even more relevant to the Application developers and the System architects.

## Is the expertise required to write the guideline correctly specified?
No, but I fixed it. The necessary expertise is within hardware design.

## Are the keywords well selected?
No, but I fixed those as well.

## Are parts of the guideline too generic or too specific?
The guideline is in general too generic, and it is imprecise to the extent that borderlines being incorrect. It is not true that an HDL-implementation is superior to an HLS-implementation in all cases (see [1] for a counter example). In my experience, SDSoC is quite efficient when dealing with compute-kernels while it can be tricky to get it to perform on tasks that require low-level memory request scheduling. In general, we want to use HLS for productivity, but this advantage is lost if we are not able to configure the HLS tool and application in a way that generates an implementation which performs well enough.

The guideline needs to focus on a specific case where we compare an SDSoC implementation with an RTL implementation for a subsystem within TULIPP. This should then be contrasted with the findings by Cong et al. [1] to avoid becoming too specific.

The title is also not precise. From the contents, it seems that the guideline deals with HDL vs. HLS. Thus, a better title may be "Will using High-Level Synthesis be sufficient to reach my performance requirements?".

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?

It should be referenced in the tool-chain chapter as an example of a case were using HLS may or may not (depending on the outcome of the analysis) be the recommended approach.

## Does the guideline specify the work done in the project that can benefit from the guideline?

No. It also does not specify how the insights were obtained.

## Other comments

1. **Guideline advice**: Needs much higher precision. See above.

2. **Insights that led to the guideline**: The current insights are not insights. This insight is that sometimes you can use HLS and achieve sufficient performance. In other cases, you have to provide an RTL-implementation to reach the required performance. Note that I use performance in the general sense -- it can be execution time, frame rate, power dissipation, energy consumption, etc. depending on the application.

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**: This part is much better since it states that the best choice is application-dependent, but still needs to improve. The insights should be about in which cases do we need a HDL for performance and which cases can we use HLS.

4. **Instantiation of the recommended implementation method in the reference platform**: This is easy. It depends on the application whether an HLS or RTL implementation is superior, so the tools need to support both.

5. **Evaluation of the guideline in reference applications**: Here, a comparison between an HLS and an RTL implementation should be performed (choose something simple that is relevant to TULIPP) and it should be contrasted with the findings by Cong et al. [1].

6. **References**: 

[1] J. Cong, B. Liu, S. Neuendorffer, J. Noguera, K. Vissers, and Z. Zhang, [“High-Level Synthesis for FPGAs: From Prototyping to Deployment,” ](http://www.ecs.umass.edu/ece/labs/vlsicad/ece667/reading/hls-survey.pdf) IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, vol. 30, no. 4, pp. 473–491, 2011

## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 08/08/2018: Guideline reviewed. 