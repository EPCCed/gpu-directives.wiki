**Basic Functionality**

- Parallelisation over SMs ( teams )
- Parallelisation over warps ( parallel )
- Data Transfers ( map directives )
- ```#pragma omp declare```

**Advanced Topics**

- Custom mappers
   - mapping of a class containing pointers
- Custom memory allocators
  - Memory allocations allocation per thread ( firstprivate) and on shared memory (cgroup )
- Different streams
  - overlapping memory transfer and computation or lots of small kernels which are difficult to merge
- Interoperability
  - retrieving and associating device pointers with map directives
  - interop functionality (?) , 5.1 OpenMP standard
- Async gpu programming
  - Tasking and dependencies

**Performance**
- Occupancy
- Memory bandwith ( global/shared ), roofline plot
- Coalesced access ( global memory )
- Bank Conflicts ( global memory )