# Guideline advice
Use Hardware in the loop (HIL) testing with early prototypes rather then wait for an fully integrated hardware.

# Category of the guideline, keywords
- testing
- drones
- project management
- time management

# Audience of the guideline
- HW designers
- System architect

# Author and guideline responsible
- Sebastian Monka (FHG)

# Guideline reviewers
- Timoteo García Bertoa (SUN)

# Insights that led to the guideline
The emc2 board uses bulky power supply and is lacking of hardware interfaces like an LVTTL serial port. In order to make it _flyable_ several steps are necessary. But in order to test a collision avoidance algorithm, you need to have a flying drone as you need to have closed loop tests.

# Recommended implementation method of the guideline along with a solid motivation for the recommendation

If you use a drone simulation to test your algorithms you can do this in parallel with the integration work and save time. This also gives you the advantage of a higher testing density as your are not limited to the Weather or risks of drone crashes.

# Instantiation of the recommended implementation method in the reference platform
drone usecase HIL version

# Evaluation of the guideline in reference applications

# References