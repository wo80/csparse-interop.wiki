## Intel MKL

A free community license for Intel's Math Kernel Library is available at https://software.intel.com/en-us/performance-libraries. Also see [Intel's license FAQ](https://software.intel.com/en-us/mkl/license-faq). If you don't need the complete development package and just want to use the shared libraries, Nuget packages are available here: [intelmkl.redist.win-x64](https://www.nuget.org/packages/intelmkl.redist.win-x64/), [intelopenmp.redist.win](https://www.nuget.org/packages/intelopenmp.redist.win/)

The MKL solvers in this project depend on the following shared libraries (considering the MKL oneAPI x64 release):

`libiomp5md.dll, mkl_core.1.dll, mkl_def.1.dll, mkl_intel_thread.1.dll, mkl_rt.1.dll, mkl_sequential.1.dll`
