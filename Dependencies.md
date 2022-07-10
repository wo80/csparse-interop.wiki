## Intel MKL

[Intel's oneAPI Math Kernel Library](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html) is distributed under the [Intel Simplified Software License](https://software.intel.com/sites/landingpage/pintool/intel-simplified-software-license.txt), also see [license FAQ](https://software.intel.com/en-us/mkl/license-faq). If you don't need the complete development package and just want to use the shared libraries, Nuget packages are available here: [intelmkl.redist.win-x64](https://www.nuget.org/packages/intelmkl.redist.win-x64/), [intelopenmp.redist.win](https://www.nuget.org/packages/intelopenmp.redist.win/)

The MKL solvers in this project depend on the following shared libraries (considering the MKL oneAPI x64 release 2022):

`libiomp5md.dll, mkl_core.2.dll, mkl_def.2.dll, mkl_intel_thread.2.dll, mkl_rt.2.dll, mkl_sequential.2.dll`
