# Review of Guideline #2

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | No, but I updated it!, so... Yes! |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?
I would rather think that, since this guideline goal is the selection of an operating system, the audience should be only "**System architects**".
"OS designers" should not have to follow a selection methodology because they do produce an OS, so they don't have to select anything.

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

YES!

To produce a methodology for the selection of the right operating system, I think one need to understand how an operating system is made and what are the differences between the big list of available OSes.
This can only be done if you tried once to implement a real-time operating system or if you already used several of them. I recommend to keep "**OS designers:**" expertise for this guideline.

## Are the keywords well selected?
> Keywords are one of the following (only the name of the category should appear):
> * **Component selection:** The guidelines is dealing with the choice of a component. 
> The component can be hardware (e.g. a chip, an interface...) or software (e.g. an OS, a library, an API...) or both (e.g. a protocol)

No. 

It was `Choice of (Real-Time) Operating System`, and I changed it into `Component selection`.
To this end, I started with creating a list of keywords. 
So we currently have only one keyword but it will grow as we review guidelines.

## Are parts of the guideline too generic or too specific?
> **Note: If too specific, also check and add advices : how the guideline could be extended?**
> **Note: If too generic, then it is meaningless. Give hints : how to improve the impact?**
1. The guideline is a bit too generic. It does not help me choosing the OS. It explains a bit what should the requirements be in order to select an OS, but it keeps the reader in expectation of a real method to select the OS. E.g. why would I choose HipperOS ([link](http://www.hipperos.com/)) rather than FreeRTOS ([link](https://www.freertos.org/))? or FastOS ([link](https://crd.lbl.gov/departments/computer-science/CLaSS/research/fastos/))? or PikeOS ([link](https://www.sysgo.com/products/pikeos-hypervisor/rtos-technology/))? or Integrity ([link](https://www.ghs.com/RTOSLeader.html))? or Zephyr ([link](https://www.zephyrproject.org/))?

A list of RTOS is available on Wikipedia ([here](https://en.wikipedia.org/wiki/Comparison_of_real-time_operating_systems)). This list can be used as a bootstrap for our own list of OS selection criteria.

2. There must be a clear view of the choices for the users. What OS they can use? What are the benefit from each of them?

Some information can be used or extracted from the Real-Time Operating system page on Wikipedia ([here](https://en.wikipedia.org/wiki/Real-time_operating_system)).

* The guideline should exhibit a **methodology** that helps in the OS selection.

* The **application domain** should be taken into account while it will require libraries that might be already ported to a given operating system.

* The **type of supported hardware** is very important too.

* The **ease of porting from Linux** to the operating system (i.e. the OS APIs) must also be explained.

* The **memory footprints**: this is linked with the supported hardware. Smaller memory size restricts the number of OS one can use.

* The **latency**: this is linked with the application. The capability to guaranty latencies and/or real-time deadlines can be critical for some applications, e.g. in real-time medical imaging.

* **European Solution**: This is also to be taken into consideration because it can allow faster interaction with European partners but also it removes ITAR or other American controls.

* **Price & License**: is often a important factor together with the license because it can impact what the customer can do with the operating system and impacts the final production costs. One selection criteria must be the availability of evaluation licenses.

* **Support**: for critical applications and industrial applications the support from the vendor is crucial. Or at least there must be an expert somewhere that can answer the questions. One way is to have a in-house expert that will spend time, take the knowledge and understand the OS as if he created it. Another way is to have support, either from an ecosystem or from a company that sells the OS.

3. Figures must be given in the deliverable to characterize the available operating systems. The guideline should describe how to use the figures in order to select the OS. 
I feel confident that HipperOS has that kind of information because it is critical for the company to be able to convince customers that the OS is better than the others.

4. The recommendations are too generic. Concrete examples should be given to clearly explain what to do. For instance in the second paragraph: `If your design needs a high degree of reliability`, what is meant with high degree of reliability? If relevant, one could refer to safety integrity level (SIL) ([link](https://en.wikipedia.org/wiki/Safety_integrity_level)), avionic software DO-178B ([link](https://en.wikipedia.org/wiki/DO-178B)), medical software ([link.1](https://en.wikipedia.org/wiki/Medical_software), [link.2](https://en.wikipedia.org/wiki/IEC_62304), [link.3](https://en.wikipedia.org/wiki/ISO_13485)),  and/or explain how to determine the degree of reliability. In the guideline text it is not clear if we really mean reliability or safety.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
> If no, what parts of D1.2/D1.3 should it refer to.
> You must evaluate and give a clear answer to help the guideline author to create a link with the handbook.

The guideline definitely refers to the chapter 4 of D1.2 & D1.3.
1. Both the chapter and the guideline must be extended.
Refer to the comments above.
2. The book must include the list of the main competitor OS. A short list is given in this review. It might be updated.

Proposed methodology:
1. make a clear list of the requirements (we can help the user here by giving the requirement list we used in Tulipp)
2. track the requirements down to operating system specification (we can also give the list of the specification we used in Tulipp)
3. compare the specifications list with the specification of the available OSes (the list of OSes is given in the book along with the requirements => refer to the book)
4. evaluate the specifications that are required for the application and not known from the OSes. 
At this stage, we will not evaluate ALL the possible OS. We should have selected one or two of them. Then we ask for evaluation licenses. 
5. Implement the critical parts of the application to validate the OS choice.

## Does the guideline specify the work done in the project that can benefit from the guideline?
> If no, do you have any suggestions on how the project can benefit from these insights?

YES!

This guideline is a keystone of the project because it explains how to select a crucial component: the operating system.
Because of this crucial status, it must be updated together with the handbook to give the user a consistent information.
The methodology should be explained in the book. The guideline should explain how to use the methodology with examples, following that methodology with one or more of the Tulipp use cases.

## Other comments

1. **Guideline advice**:
The advice should be short and would be to follow the methodology proposed in our handbook in order to select the RTOS that best fits the application needs.

2. **Insights that led to the guideline**: 
The current insight: 
`This recommendation is based on theoretical and experimental background information regarding real-time systems for critical applications.`

Is not actually an insight...
I propose the following:

_Former embedded application where developed "bare metal", i.e. directly on the hard. 
While this allows to directly access the hardware, it does not abstract it which lead to the need to completely redo the application when changing the hardware.
With time, libraries can be defined with the most used elements but it is still difficult to manage their consistency.
Operating systems are more and more used in the embedded application domain while it allows to abstract the hardware and capitalize from the number of application using it, which in turn makes it more and more reliable.
There are a lot of available operating systems and one can even still choose to develop the application bare metal.
However when starting the development of an embedding product, one has to select the right operating system which is a difficult task while the differences between them, the key selection factors are often not clearly exhibited.
Therefore one need key information on the available operating systems and a methodology to select the right one._

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:
This is where we explain the methodology.
This methodology will also be given in the handbook. We can have a shorter version here and refer to the book for the 
full version.

4. **Instantiation of the recommended implementation method in the reference platform**:
This is where we use the methodology to show how it is used and we end up selecting HipperOS.
Here we must take into account the application domain: image processing + Real-time + some human-life at stake.
There must be some figures to make the selection concrete and scientific.
This part will not be in the book and only in the guideline.

5. **Evaluation of the guideline in reference applications**:
This is where we must take into account the Tulipp use cases. 
Ideally, each use case should evaluate the choice. Does it fulfill all the requirements?
Each time a use case is implemented on top of HipperOS, it is evaluated.
As long as the implemented UC is fulfilling the requirements the evaluation is positive.
In case something does not meet the requirement, we must investigate the reason and explain what we can do to workaround or what should be changed (in the reference platform, the guideline, the application...).

6. **References**: 
There are not reference in the guideline. Obvious references must be done to the deliverables, handbook. The website of the operating systems must also be given.

## Track changes:
1. 18/07/2018: guideline reviewed. Made some formatting changes in the guidelines to cope with template and update the keywords and categories.