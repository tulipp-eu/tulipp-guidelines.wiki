# Review of Guideline #30

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?

This doesn't seem to be very relevant for OS designers, as the guideline discusses using one application (GStreamer) instead of another (an RSTP implementation) for transporting the video. Though both use underlying OS features, this choice is to be made by someone in charge of the whole application-level software solution.

## Is the expertise required to write the guideline correctly specified?

It's missing.

## Are the keywords well selected?

Yes.

## Are parts of the guideline too generic or too specific?

It's difficult to tell because I'm not sure what the problem is and what is recommended.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?

No.

## Does the guideline specify the work done in the project that can benefit from the guideline?

It seems that applying the guideline would result in a lower latency for the medical use case.

## Other comments

1. **Guideline advice**:

This sounds more like a title. I don't know what is the problem, what are the possible alternatives, what is the recommended choice and why.

2. **Insights that led to the guideline**: 

This needs to be more specific.

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:

The description of the problem lacks context. It's not clear what sort of medium is used to transport the video (ethernet?). It's not obvious what makes OpenCV structures not appropriate for RTSP transport. The description of the current RTSP solution and the proposed one using GStreamer lack details to better understand what makes the second one better. It's surprising to see RTSP, MJPEG and GStreamer being considered alternatives to each other when on the surface these things don't have the same interface and don't serve the same purpose.

4. **Instantiation of the recommended implementation method in the reference platform**:

This seems to contradict the previous section, my understanding of the solution is probably incorrect. Is OpenVX the recommended solution?

5. **Evaluation of the guideline in reference applications**:

Missing.

6. **References**: 


## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 02/10/2018: guideline reviewed. 
3. 29/01/2019: update