**Functionality**

- Parallelisation over SMs ( teams )
- Parallelisation over warps ( parallel )
- Data Transfers ( map directives )

** Advanced Topics **
- Custom mappers
- Custom memory allocators
  - Memory allocations allocation per thread ( firstprivate) and on shared memory (cgroup )
- Different streams
  - overlapping memory transfer and computation or lots of small kernels which are difficult to merge
- Asynchroneous gpu programming
  - Tasking and dependencies

**Performance**
- Occupancy 
- Memory bandwith ( global/shared ), roofline plot
- Coalesced access ( global memory )
- Bank Conflicts ( global memory )