# Review of Guideline #2

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | No, but I updated it!, so... Yes! |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
Yes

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

## Is the expertise required to write the guideline correctly specified?
> **Note: Only the categories listed above are allowed**

Yes, well assigned.
The guideline expertise is obvious for this one.

## Are the keywords well selected?
> Keywords are one of the following (only the name of the category should appear):
> * **Component selection:** The guidelines is dealing with the choice of a component. 
> The component can be hardware (e.g. a chip, an interface...) or software (e.g. an OS, a library, an API...) or both (e.g. a protocol)

No. It was `Choice of (Real-Time) Operating System`, and I changed it into `Component selection`.
To this end, I started with creating a list of keywords. 
So we currently have only one keyword but it will grow as we review guidelines.

## Are parts of the guideline too generic or too specific?
> **Note: If too specific, also check and add advices : how the guideline could be extended?**
> **Note: If too generic, then it is meaningless. Give hints : how to improve the impact?**
1. The guideline is a bit too generic. It does not help me choosing the OS. It explains a bit what should the requirements be in order to select an OS, but it keeps the reader in expectation of a real method to select the OS. E.g. why would I choose HipperOS ([link](http://www.hipperos.com/)) rather than FreeRTOS ([link](https://www.freertos.org/))? or FastOS ([link](https://crd.lbl.gov/departments/computer-science/CLaSS/research/fastos/))? or PikeOS ([link](https://www.sysgo.com/products/pikeos-hypervisor/rtos-technology/))? or Integrity ([link](https://www.ghs.com/RTOSLeader.html))?
2. There must be a clear view of the choices for the users. What OS they can use? What are the benefit from each of them?
* The guideline should exhibit a **methodology** that helps in the OS selection.
* The **application domain** should be taken into account while it will require libraries that might be already ported to a given operating system.
* The **type of supported hardware** is very important too.
* The **ease of porting from Linux** to the operating system (i.e. the OS APIs) must also be explained.
* The **memory footprints**: this is linked with the supported hardware. Smaller memory size restricts the number of OS one can use.
* The **latency**: this is linked with the application. The capability to guaranty latencies and/or real-time deadlines can be critical for some applications, e.g. in real-time medical imaging.
* **European Solution**: This is also to be taken into consideration because it can allow faster interaction with European partners but also it removes ITAR or other American controls.
3. Figures must be given in the deliverable to characterize the available operating systems. The guideline should describe how to use the figures in order to select the OS. 
I feel confident that HipperOS has that kind of information because it is critical for the company to be able to convince customers that the OS is better than the others.
4. The recommendations are too generic. Concrete examples should be given to clearly explain what to do. For instance in the second paragraph: `If your design needs a high degree of reliability`, what is meant with high degree of reliability? If relevant, one could refer to safety integrity level (SIL) or DO-178B and/or explain how to determine the degree of reliability. In the guideline text it is not clear if we really mean reliability or safety.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
> If no, what parts of D1.2/D1.3 should it refer to.
> You must evaluate and give a clear answer to help the guideline author to create a link with the handbook.

The guideline definitely refers to the chapter 4 of D1.2 & D1.3.
1. Both the chapter and the guideline must be extended.
Refer to the comments above.
2. The book must include the list of the main competitor OS. A short list is given in this review. It might be updated.

## Does the guideline specify the work done in the project that can benefit from the guideline?
> If no, do you have any suggestions on how the project can benefit from these insights?

YES!

This guideline is a keystone of the project because it explains how to select a crucial component: the operating system.
Because of this crucial status, it must be updated together with the handbook to give the user a consistent information.
The methodology should be explained in the book. The guideline should explain how to use the methodology with examples, following that methodology with one or more of the Tulipp use cases.

## Other comments

1. There are not reference in the guideline. Obvious references must be done to the deliverables, handbook. The website of the operating systems must also be given.
