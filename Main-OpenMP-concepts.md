**Basic Functionality**

- Parallelisation over SMs ( teams )
- Parallelisation over warps ( parallel )
- Data Transfers ( map directives )
- ```#pragma omp declare```

**Advanced Topics**

- Custom mappers
   - mapping of a class containing pointers
- Custom memory allocators
  - Memory allocations allocation per thread ( firstprivate) vs shared variables ( may live in shared memory/global memory/local memory )
  - Pinned memory allocation on CPU
  - shared memory allocations
- Different streams
  - submit kernels from multiple threads 
  - use openmp tasking
  - main usage: overlapping memory transfers and execution or multiple small kernels which might be difficult to merge 
- Interoperability
  - retrieving and associating device pointers with map directives
  - example of using cuFFT ( or any cuda/rocm numerical library ) together with openmp

**Performance**
- OPenMP generic( CPU ) mode
- Occupancy
- Memory bandwith ( global/shared ), roofline plot
- Coalesced access ( global memory )
- Bank Conflicts ( shared memory )