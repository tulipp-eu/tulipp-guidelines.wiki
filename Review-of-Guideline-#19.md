# Review of Guideline #19

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | No, but I updated it!, so... Yes! |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
> Audience is at least one of (only the name of the category should appear):
> * **HW designers:** Dealing with the design of the hardware platform, the components choices and 
> the interfaces according to system requirements.  
> * **OS designers:** Dealing with the operating system design and development facing the need to 
> bring standard APIs for applications and making the OS work on the hardware platform while 
> bringing the application the means to efficiently control the hardware behaviour. 
> * **Toolchain designers:** Dealing with the application developers. They must bring a 
> comprehensive tool that allows the application designer to efficiently map the application on 
> the hardware. 
> * **Application developers:** Knowing the algorithms behind an application and having the ability to 
> develop the code on the chosen hardware. They understand the complete stack and can make 
> use of the tool to develop faster the application.
> * **System architects:** Dealing with the whole system definition from the definition of the 
> constraints that comes from the final product, having in mind the targeted price of the solution 
> and able to understand integration issues that come with any choice from the other four 
> groups. 
> 
> **Note: Stating audiences outside of these groups is not allowed**

The current specified audience is **System architect**.
Since we are dealing with power domains and MPSoC, I would think that this advice is first indented for FPGA programmers (i.e. **HW designers**).
It might be helpful though for System architects but only for them to know that this is possible. Only **HW designers** will have to actually deal with it and implement the power management on the device. So, they have to know it exists and how to manage it.

So, I would say the following:

| Item | Value | 
| --- | --- | 
| Guideline Audience (Category) | HW designers, System architect |


## Is the expertise required to write the guideline correctly specified?
> **Note: Only the categories listed above are allowed**  

The required expertise is currently not specified and should definitely be **HW designers**.

So, I would say the following:

| Item | Value | 
| --- | --- | 
| Guideline Expertise (Category) | HW designers |

## Are the keywords well selected?
> Keywords are one of the following (only the name of the category should appear):
> * **Component selection:** The guideline is dealing with the choice of a component. 
> The component can be hardware (e.g. a chip, an interface...) or software (e.g. an OS, a library, an API...) or both (e.g. a protocol)



## Are parts of the guideline too generic or too specific?
> **Note: If too specific, also check and add advices : how the guideline could be extended?**
> **Note: If too generic, then it is meaningless. Give hints : how to improve the impact?**


## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
> If no, what parts of D1.2/D1.3 should it refer to.
> You must evaluate and give a clear answer to help the guideline author to create a link with the handbook.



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