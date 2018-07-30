## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 29 |
| Guideline Responsible (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Reviewer (Name, Affiliation) | Flemming Christensen, Sundance |
| Guideline Audience (Category) | System architect |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | Device selection |

## Guideline advice

Use metrics from the EMVA1288 standard to compare cameras

## Insights that led to the guideline  

Selecting a camera that matches application requirements is a crucial first step. Mismatched cameras can complicate the processing pipeline and increase power consumption. Camera selection is a tiring and error-prone process since camera vendors use custom metrics that are difficult to compare even for experts. It literally a camera jungle out there! 
   
## Recommended implementation method of the guideline along with a solid motivation for the recommendation

Use EMVA1288 metrics in datasheets to compare cameras. Avoid vendors that supply cameras without EMVA1288 or other standard comparison metrics.

[Here](https://en.wikipedia.org/wiki/EMVA1288) is more information about EMVA1288.  
 
## Instantiation of the recommended implementation method in the reference platform  

We selected camera A for TULIPP platform Z after comparing cameras A, B, C, D, E, and F using EMVA1288 metrics M, N, O, P, Q, and R.
 
## Evaluation of the guideline in reference applications

Performance and power consumption degraded by X and Y respectively when we choose a bad camera B for application M.
The best camera in terms of performance and power for M is A.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2329)  

## Related guidelines
none  
