**Basic Functionality**

- Parallelisation over SMs ( teams )
- Parallelisation over warps ( parallel )
- Data Transfers ( map directives )
- ```#pragma omp declare```

**Advanced Topics**

- Custom mappers
   - mapping of a class containing pointers
- Custom memory allocators
  - Memory allocations allocation per thread ( firstprivate) and on shared memory (pteam )
  - Pinned memory allocation on CPU
  - shared memory usage hint to the compiler
- Different streams
  - overlapping memory transfer and computation or lots of small kernels which are difficult to merge
  - can use OpenMP tasking
- Interoperability
  - retrieving and associating device pointers with map directives
  - interop ( OpenMP 5.1) not yet implemented by compilers
- Async gpu programming
  - Tasking and dependencies

**Performance**
- OPenMP generic( CPU ) mode
- Occupancy
- Memory bandwith ( global/shared ), roofline plot
- Coalesced access ( global memory )
- Bank Conflicts ( shared memory )