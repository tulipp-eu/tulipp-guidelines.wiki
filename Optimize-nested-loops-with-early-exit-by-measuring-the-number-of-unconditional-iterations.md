## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 8 |
| Guideline Responsible (Name, Affiliation) | Magnus Peterson, Synective Labs |
| Guideline Reviewer (Name, Affiliation) | Philippe Millet, Thales |
| Guideline Audience (Category) | Application/algorithm developers |
| Guideline Expertise (Category) | Application/algorithm developers |
| Guideline Keywords (Category) | Code optimization, FPGA |

## Guideline advice
Loops with early exit that are themselves within other loops should be profiled to see if the early exit always happens after a certain number of iterations. If so, the ordering of the loops can be changed to allow for streaming those initial iterations.

## Insights that led to the guideline
The implementation of Viola-Jones in the Automotive use case is sped up by two orders of magnitude by using a Cascade. This means that after each stage in the detection, if the score is below a threshold, the detection is false and the loop exits. There are 2000 stages in total but 95% of detections exit before stage 100. However, this is not easy to implement on an FPGA. Thinking about this problem led to this insight.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation

1. Figure out the number of iterations that are always done. In the automotive use case, no detection exited before 20 stages.
2. Split the loops into two parts: early and late stages.
3. Change the loop ordering in the early stages.

Example:

```
for x from 0 to 640
    for stage from 0 to 2000
        do classifier stage
        if score below threshold then break
```

becomes

```
for stage from 0 to 20
    for x from 0 to 640
        do classifier stage

for x from 0 to 640
    for stage from 21 to 2000
        do classifier stage
        if score below threshold then break
```

The first part can be streamed in this case, and the second part can avoid much of the work.

## Instantiation of the recommended implementation method in the reference platform

This guideline is used in the classifier implementation in the automotive use-case.

## Evaluation of the guideline in reference applications

With the relation between the inner and the outer loops that the classifier implementation has, taking this guideline into consideration had significant impact on the processing speed.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%238)  

## Related guidelines
none  