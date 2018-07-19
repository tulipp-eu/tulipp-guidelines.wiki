# Review of Guideline #19

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | No, but I updated it!, so... Yes! |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?

The current specified audience is **System architect**.
Since we are dealing with power domains and MPSoC, I would think that this advice is first indented for FPGA programmers (i.e. **HW designers**).
It might be helpful though for System architects but only for them to know that this is possible. Only **HW designers** will have to actually deal with it and implement the power management on the device. So, they have to know it exists and how to manage it.

So, I would say the following:

| Item | Value | 
| --- | --- | 
| Guideline Audience (Category) | HW designers, System architect |


## Is the expertise required to write the guideline correctly specified?

The required expertise is currently not specified and should definitely be **HW designers**.

So, I would say the following:

| Item | Value | 
| --- | --- | 
| Guideline Expertise (Category) | HW designers |

## Are the keywords well selected?

I think it is better to have the final goal as a keyword.
What we want is to improve the power efficiency of our platform.
Therefore I created the keyword **Power efficiency** and I recommend this one to replace the two previous ones (power optimization, power measurement) that are means to achieve the final goal.

| Item | Value | 
| --- | --- | 
| Guideline Keywords (Category) | Power efficiency |

## Are parts of the guideline too generic or too specific?
> **Note: If too specific, also check and add advices : how the guideline could be extended?**
> **Note: If too generic, then it is meaningless. Give hints : how to improve the impact?**

The guideline is at the same time too generic and too specific.

**Too specific** because it only speaks about MPSoC while this technology must also exists in other devices. MPSoC should only be cited as an example.

**Too generic** because it does not say much about the technic. We barely understand what we have to do. There is a reference document but does not explain what are the impact on the application and the system.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
> If no, what parts of D1.2/D1.3 should it refer to.
> You must evaluate and give a clear answer to help the guideline author to create a link with the handbook.

The main topic of Tulipp is to improve power efficiency of image processing application.
Power management has impact on all the parts of the platform and this guideline deals with the hardware part of it.
This guideline is then in line with the project topic and the reference platform book (and so with D1.2 & D1.3).

This gives one advice in the chip selection (D1.3, chapter 3: _Hardware platform_; part 3.4: _System on Chip_): **Select chips that allows power isolation**. So different parts of the chip can run with different voltage levels and can even be switched off to save power.

There will be an advice also in D1.3, with a new part that should deal with  **Power efficient hardware** and explains how to integrate a chip with power optimization capabilities into a platform (other HW, OS, toolchain) and how an application can benefit from it. 

The story should explain that:
* the features in the chip must be supported by the board and the interfaces with other components. External communication means including external memories must be able to handle the fact one component can be switched off and on. This is not obvious while it can create deadlocks or data loss.
* the hardware power management features must be supported by the operating system. There can be two ways to support it. 
    1. The OS knows what to switch on or off and when because it knows the scheduling and the resources required by the application at anytime during its execution. In this case there could only be some application profiles to be defined which will be stored as a set of data parameters used by power management services of the OS. 
    2. the OS does not have means to know what the application wants. In that case, the OS must exhibit the hardware features through and API that offers power management services. The application programmer will then have to understand the underlying impact of changing the power parameters of a specific hardware part. 

There must also be a part in D1.3 chap 4 _Operating system & Libraries_ to explain how to deal with hardware power management features.

It is also to be decided by the author if it would be worth explaining how the hardware power management features can be managed by the toolchain. May be the toolchain only knows the operating system API? Maybe the toolchain has to know more of the hardware capabilities? 

## Does the guideline specify the work done in the project that can benefit from the guideline?
> If no, do you have any suggestions on how the project can benefit from these insights?



## Other comments

1. **Guideline advice**:


2. **Insights that led to the guideline**: 


3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:


4. **Instantiation of the recommended implementation method in the reference platform**:


5. **Evaluation of the guideline in reference applications**:


6. **References**: 


## Track changes:
1. 19/07/2018: guideline reviewed. Format updated according to template.