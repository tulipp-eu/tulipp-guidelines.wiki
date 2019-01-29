# Review of Guideline #23

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | Yes |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
No, I would select "Application developers" though designers and programmers more specifically would be just as good.
I would expect "System architect" to mean architect of either the operating system or the whole software package. Neither seem relevant for this guideline.
## Is the expertise required to write the guideline correctly specified?
No, it's missing.
## Are the keywords well selected?
Yes.
## Are parts of the guideline too generic or too specific?
No. Broadly rejecting recursion may appear too generic but in the context of hardware synthesis recursion is indeed either not supported or extremely inefficient. This is an added feature of this guideline: a broad rule is easy to apply.
## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
No.
## Does the guideline specify the work done in the project that can benefit from the guideline?
Yes, the SGM algorithm which was de-recursified is mentioned.
## Other comments
1. **Guideline advice**:

2. **Insights that led to the guideline**: 

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:
The link to stackoverflow is helpful for people who might not know how to unroll recursive functions, though it would be better form to have the link *and* a copy of the most relevant answer directly in the guideline text.
In case something happens to that question, the link may die.
On the other hand, the methods described are only scratching the surface, as it can become arbitrarily tricky when you have multiple recursive calls inside the function and so on.
A good ad-hoc iterative solution to the problem is often much better in performance than a generic "recursion emulator" stack-based approach.
4. **Instantiation of the recommended implementation method in the reference platform**:
There's a typo in "image boarder".
5. **Evaluation of the guideline in reference applications**:
This part is missing.
6. **References**: 


## Track changes:
1. 30/07/2018: Made some formatting changes in the guidelines to cope with template.
2. 01/10/2018: guideline reviewed. 
3. 06/12/2018: guideline updated