# Review of Guideline #32

TO BE DONE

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
Therefore I created the keyword **Energy efficiency** and I recommend this one to replace the two previous ones (power optimization, power measurement) that are means to achieve the final goal.
I chose energy rather than power for it is not important for battery to be able to save power but more important to save energy, the power being the time derivative of the energy. 

| Item | Value | 
| --- | --- | 
| Guideline Keywords (Category) | Energy efficiency |

## Are parts of the guideline too generic or too specific?
> **Note: If too specific, also check and add advices : how the guideline could be extended?**
> **Note: If too generic, then it is meaningless. Give hints : how to improve the impact?**

The guideline is at the same time too generic and too specific.

**Too specific** because it only speaks about MPSoC while this technology must also exists in other devices. MPSoC should only be cited as an example.

**Too generic** because it does not say much about the technic. We barely understand what we have to do. There is a reference document but does not explain what are the impact on the application and the system. The guideline should go beyond just explaining the MPSoC hardware features and explain how to include power isolation in a platform and the impact on the platform and the application. The reader should understand why it is good to use it, what he has to do to use it and what are the impact on the whole platform design + application implementation. If the guideline explain that, then, it is definitely useful for both HW designer AND System architects. I still believe HW designer expertise only is required as only the impact of the hardware features on the other layers have to be exhibited in this guideline. Additional expertise (OS, Toolchain and maybe also System) will be needed to write how to deal with these impacts in the Tulipp handbook (i.e. D1.3).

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

No. There is nothing in the guideline that explain how it was used in the project to improve power efficiency.
To benefit from these insights:
1. the OS must have a clear API to manage power and schedule it according to the application needs
2. The toolchain must help / guide the application programmer to use correctly (meaning at the right place) the API to configure the chip power management features.
3. The use case owners in Tulipp should evaluate the power management HW features and OS services against their application requirements and show how much energy has been saved 

## Other comments

1. **Guideline advice**:
Is short and appealing. I would keep it as it is.

2. **Insights that led to the guideline**: 
I would write a more generic insight to explain how we come to consider power domain for our platform.
It should not only refer to MPSoC but explain that the versatility of the boards and chips have produced solution that can deliver computing performances but became, at the same time, more energy hungry because many parts are still getting power and clock while they are not used 100% of the time. Several chips vendors are now implementing power isolation features that allows the application to only switch on the required parts and can even use different voltage and frequency parameters on different parts of the chip. 
This allows energy saving and should be considered and used in energy-efficient platforms.

    For instance, Zynq UltraScale+ MPSoC has three power domains -- full-power, low-power, and PL domains....
_then explain what it means, what we can expect from this solution and why it is important for the platform_ 

3. **Recommended implementation method of the guideline along with a solid motivation for the recommendation**:
The current method is way too short.
The method must explain what will be done:
    - at HW level to integrate the device and the impact on the other devices.
    - at OS level to use the feature and/or exhibit the feature as a service through an API to the toolchain and/or the application programmers and how to schedule it against application needs.
    - at Toolchain level to guide the user in the correct use of the hardware features.
    - at the application level to make sure the user understands the impact of these features on the application execution and performances.

4. **Instantiation of the recommended implementation method in the reference platform**:
The current text does not explain what we have done concretely in the project to make use of the hardware power optimization features.

    The first thing here would be to explain that we have chosen the Zynq MPSoC because it has this HW feature.

    Then we must explain that we have chosen the HipperOS operating system because it can handle heterogeneous many-core architectures with accelerators, has a low-memory footprint AND can handle hardware power-management features. Dedicated drivers have been written for the MPSoC and the HipperOS power-management services are using these HW features. 

    The HipperOS power-management API can be used by the user, but it is preferred to make use of the toolchain that will guide the user and evaluate the impact of a given power configuration for the application execution.

5. **Evaluation of the guideline in reference applications**:
We must explain how it was used in the three use cases and display some energy or power measurement results before using the HW feature and after making use of it.

6. **References**: 
There is the Xilinx document... It could benefit from more generic or academic articles showing the technic and the benefits. Xilinx document might only show what Xilinx want to show. Or we could also get some document from other chip vendors.
We could also add the HipperOS power management API & services.

## Track changes:
1. 19/07/2018: guideline reviewed. Format updated according to template.