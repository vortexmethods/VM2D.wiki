If the system has the CUDA Toolkit installed during the operation of cmake, the program will be automatically configured for graphic cards using (with NVidia CUDA technology).

When performing calculations on a node with several video cards installed, by default all calculations will be performed on the device with index # 0. To avoid this, you need to open the source file 

     src/VM2D/Gpu2D/Gpu2D.cpp 

read the comments written in it and comment out the desired line. 

**At the moment, we recommend to perform the calculation in such a way that each task is associated with one video card. (MPI parallelization within the task is not currently fully debugged).**

If CUDA Toolkit is installed, but you want to perform calculations on the central processors without using the GPUs, then in file

     CMakeLists.txt 

file you need to comment out the line

     add_definitions(-DUSE_CUDA)

adding a '#' sign in front of it to get

     #add_definitions(-DUSE_CUDA)
