# Guideline advice  
Use an external constant voltage reference device for the ADC instead of the internal reference based on positive supply voltage (VDD)
 
# Category of the guideline, keywords
- ADC
- measurement

# Audience of the guideline
- HW designers

# Author and guideline responsible
- Asbjørn Djupdal (NTNU)

# Guideline reviewers
- Graeme Parker (SUN)

# Insights that led to the guideline  

Positive supply voltage drifts with temperature and varies with load.

# Recommended implementation method of the guideline along with a solid motivation for the recommendation 

Use constant voltage reference chips such as LM385 or LT1009.
 
# Instantiation of the recommended implementation method in the reference platform  

Lynsyn, the power measurement board, part of the power measurement utility (STHEM), uses LT1009 as a constant 2.5V reference.

# Evaluation of the guideline in reference applications

TODO.

# References