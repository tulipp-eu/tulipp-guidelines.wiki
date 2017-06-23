# Guideline advice 

Save implementation time by delegating customizations to the hardware vendor
 
# Category of the guideline  

Component selection, embedded hardware design

# Insights that led to the guideline 

Novice designers decide to implement missing hardware features on their own.
However, custom hardware implementation is a difficult process that requires extensive testing and careful interfacing.
Even the best hardware designers require several design-test iterations before they sign-off.
Novice designers presumably will take longer.

The root problem here is overlooking the possibility to use the hardware vendor to make customizations.
Vendors are often perceived as unwilling and too expensive for customizations. Experience says the opposite is true. Vendors do make custom changes, often at an affordable price point if they can reuse existing designs.
  
# Recommended implementation method of the guideline along with a solid motivation for the recommendation  

If a hardware does not have required features, talk to your vendor before starting to implement the missing features on your own. If the vendor's terms for customization are reasonable, delegate implementation of the missing features to the vendor. 

# Instantiation of the recommended implementation method in the reference platform  

We delegated modification X to the hardware component Y in the TULIPP reference platform Z to vendor V.
 
# Evaluation of the guideline in reference applications

TODO: It is unclear how to evaluate this guideline. Perhaps a case-study of DIY Vs. vendor customization.
