# Review of Guideline #32

## Formatting

| Item | Outcome |
| --- | --- | 
| Guideline complies with the [[Guideline-Template]] | No, but I updated it!, so... Yes! |
| Name of guideline responsible with affiliation is clearly stated | Yes |

## Is the audience of the guideline correctly specified?

The current specified audience is **System architect**.

Even though this is dealing with hardware (i.e. VHDL) and software, I would still recommend to target **Application developers** as this inlining choice is what they will face when implementing the application on the Tulipp hardware instance (a.k.a the Tulipp hardware platform).

I would also add **Toolchain designers** as they have to understand what they can do to optimize the code without breaking performance.

So, I would say the following:

| Item | Value | 
| --- | --- | 
| Guideline Audience (Category) | Toolchain designers, Application developers |


## Is the expertise required to write the guideline correctly specified?

The required expertise is currently not specified.
I realize that we miss two categories of experts: 
* the hardware developers: the one that can develop VHDL code and know how to deal with synthesis, mapping, routing and timing issues. These people are now the one that have evolved to understand how to write "C" code optimized for hardware, in order to use High-Level-Synthesis tools (HLS).
* the software developers: Here I mean "embedded" software developers. The one that can develop code that runs just fine on low-sized-memory system and that knows about scratch pad memories, interrupts, real-time, assembly code and how to optimize the source code to do the same thing ten times faster.

We are not going to re-define the categories. According to the definitions of our expertise categories, I would recommend **Application developers**. 

So, I would say the following:

| Item | Value | 
| --- | --- | 
| Guideline Expertise (Category) | Application developers |

## Are the keywords well selected?

YES. This guideline is about how to optimize the source code on a Zynq in order to execute better without breaking the pipeline.

| Item | Value | 
| --- | --- | 
| Guideline Keywords (Category) | Code Optimization |

## Are parts of the guideline too generic or too specific?
> **Note: If too specific, also check and add advices : how the guideline could be extended?**
> **Note: If too generic, then it is meaningless. Give hints : how to improve the impact?**

The guideline is specific because it deals with HSL on Xilinx targets.
But it is generic enough because the explanation is true for any Xilinx target on which we use HSL.

## Does the guideline explicitly refer to the handbook? To which part of the deliverable is it relevant (e.g., chapter of D1.2/D1.3)?
> If no, what parts of D1.2/D1.3 should it refer to.
> You must evaluate and give a clear answer to help the guideline author to create a link with the handbook.

The guideline does not refer to the handbook.

There should at least be a reference of this guideline in chapter 5 while it deals several time with HLS programming. 
If D1.3 include a section about code optimization, it would also be a right place to refer the handbook; optimization is, however, currently also covered by chapter 5.

## Other comments

1. **Guideline advice**:
Is short but I would state that it deals with FPGA, may be even Xilinx FPGA.
When I first read the guideline, I only understood we speak about FPGA when I came to read the Recommended implementation method. We might also state that in the title, replacing _"Ensure Dataflow by using Inline Subfunctions"_ by _"Ensure Dataflow in **FPGA** by using **HLS** Inline Subfunctions"_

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