For compilation, you must have installed:
* cross-platform free and open-source software tool [`cmake`](https://cmake.org/) for managing the build process using a compiler-independent method; 
* a `C++` compiler that supports [`OpenMP`](https://en.wikipedia.org/wiki/OpenMP) technology and the `C++11` standard; the `VM2D` can be built by using at least the following compilers: `g++`, `icpc`, `clang`, `MSVC`;
* [`MPI`](https://en.wikipedia.org/wiki/Message_Passing_Interface) implementation (for Windows [`Microsoft MPI`](https://github.com/Microsoft/Microsoft-MPI) is suitable);
* [`Eigen`](http://eigen.tuxfamily.org) library (optional, source codes of `Eigen ver. 3.3.90` are in the "include" folder);
* if there is in your system Nvidia GPU that supports [CUDA](https://en.wikipedia.org/wiki/CUDA) technology, the [`CUDA Toolkit`](https://developer.nvidia.com/cuda-toolkit) is required to use it.

You also need [`ParaView`](https://www.paraview.org/) to visualize the results of simulations.
