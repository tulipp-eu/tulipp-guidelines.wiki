## Guideline Information
| Item | Value |
| --- | --- |
| Guideline Number | 23 |
| Guideline Responsible (Name, Affiliation) | Boitumelo Ruf, Fraunhofer |
| Guideline Reviewer (Name, Affiliation) | Paul Rodriguez, HIPPEROS |
| Guideline Audience (Category) | Application developers, Toolchain designers |
| Guideline Expertise (Category) | Application developers, Toolchain designers |
| Guideline Keywords (Category) | code optimization, GPGPU, FPGA, HLS |

## Guideline advice
Use loops instead of recursive function calls when aiming to optimize code for parallel programming on appropriate hardware such as GPU or FPGA.

## Insights that led to the guideline  
A key-aspect of the SGM algorithm is the aggregation along concentric paths which centre in the currently processed pixel. In [[[1]|Remove-recursion-when-aiming-to-parallelize-code#References]] a recursive path traversal is proposed. Yet, recursive function calls are very inefficient when it comes to running on parallel hardware. Moreover APIs such as CUDA, OpenCL or Vivado HLS do not support recursive function calls.

## Recommended implementation method of the guideline along with a solid motivation for the recommendation  
Hence, instead of implementing recursive function calls use loops instead. This requires temporary buffers or variables to store the parameters which are passed to the recursive function between consecutive loop iterations.

E.g.:
```
// tail-recursive
int factorial (int n, int acc = 1)
{
  if (n == 1)
    return acc;
  else
    return factorial(n - 1, acc * n);
}

// iterative
int factorial (int n)
{
  int acc = 1;
  for (; n > 1; --n)
    acc *= n;
  return acc;
}
```

Strategies on how to convert recursive functions to loops are found <a href="https://stackoverflow.com/questions/159590/way-to-go-from-recursion-to-iteration">here</a>.

## Instantiation of the recommended implementation method in the reference platform  
Such a conversion is instantiated in optimizing the SGM algorithm for parallel hardware as part of the UAV use case. The recursive path traversal of the aggregation is replaced by iterative strategy.

Each path direction is implemented as a separate loop going from one image border to the other. For each pixel along the path the aggregated costs are stored in a separate cost volume. This allows a parallelization of the path traversals as all paths are independently operating on constrained subsets of data.

See UAV use case code for more details.

## Evaluation of the guideline in reference applications
As APIs such as CUDA, OpenCL or Vivado HLS do not support recursive function calls, this guideline was only evaluated w.r.t. to the reference implementation. The reference implementation was run single-threaded on the CPU.

The removal of recursion in the path traversal leads to an increase of performance by a factor of 10.

## References
<a name="Hirschmueller2008">[1]</a> Hrischmueller, H., "Stereo Processing by Semi-Global Matching and Mutual Information",
Transactions on Pattern Analysis and Machine Intelligence (TPAMI), IEEE, vol. 30, pp. 328-341, 2008.

[Guideline Review](https://github.com/tulipp-eu/tulipp-guidelines/wiki/Review-of-Guideline-%2323)  

## Related guidelines
[[How to optimize sgm for GPGPU|How-to-optimize-sgm-for-GPGPU]]
