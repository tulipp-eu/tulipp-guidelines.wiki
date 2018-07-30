## Guideline Information 
| Item | Value | 
| --- | --- | 
| Guideline Number | 12 |
| Guideline Responsible (Name, Affiliation) | Magnus Jahre, NTNU |
| Guideline Reviewer (Name, Affiliation) | Michael Grinberg, Fraunhofer |
| Guideline Audience (Category) | Application developers |
| Guideline Expertise (Category) | TBD |
| Guideline Keywords (Category) | Component selection, embedded hardware design |

## Guideline advice 

Save implementation time by delegating customizations to the hardware vendor
 
## Insights that led to the guideline 

Designers can decide to implement missing hardware features on their own.
However, custom hardware implementation is a surprisingly difficult and time consuming process since it requires careful component selection, future-proof interfacing, and extensive testing.

The root problem here is overlooking the possibility to use the hardware vendor to make customizations.
Vendors are often perceived as too expensive to approach for customizations. Experience says the opposite is true. Vendors do make custom changes, often at an affordable price point if they can reuse existing designs. At least, vendors can confirm if the required customization is a good idea at all and suggest alternatives.
  
## Recommended implementation method of the guideline along with a solid motivation for the recommendation  

If a hardware does not have required features, talk to your vendor before starting to implement the missing features on your own. If the vendor's terms for customization are reasonable, delegate implementation of the missing features to the vendor. 

## Instantiation of the recommended implementation method in the reference platform  

We delegated modification X to the hardware component Y in the TULIPP reference platform Z to vendor V.

Set 1:

- X = Precision shunt resistors on PS and PL power lines
- Y = UltraScale+ MPSoC SoM
- Z = TULIPP-PI1
- V = Trenz Electronics

Set 2:

- X = 1Msps ADC modules for sampling current drawn by PS and PL
- Y = UltraScale+ MPSoC SoM
- Z = TULIPP-PI1
- V = Trenz Electronics
 
 
## Evaluation of the guideline in reference applications

TODO: It is unclear how to evaluate this guideline. Perhaps a case-study of DIY Vs. vendor customization.

## References
[Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2312)  

## Related guidelines
none  
