In order to run the program, you need to put to the “build” (or some other) folder files with a description of the tasks and different switches (these files are in the “run” folder):

     “problems” 
     “switchers”
     “mechanics”
     “defaults”

In the “problems” file, the running tasks should be listed. 

Examples of running tasks can be found in folder 
     
     “tutorials” 

For the first time, try to run a simulation of the flow around a stationary circular cylinder: for this, you need to copy 

     “circle200”

folder from the `“tutorials”` folder to the `“build”` folder and make sure that the name of this task is written in the `“problems”` file.

The `“circle200”` folder contains the `“passport”` file with the task description. 
A detailed description of `“passport”`, `“problems”` and other files can be found in the attached paper “The VM2D Open Source Code for Incompressible Flow Simulation by Using Meshless Lagrangian Vortex Methods on CPU and GPU” (starting from page 88).

The program is launched from the folder in which the description of the solved tasks is stored by executing the command

     VM2D

(if necessary, writing the full path to the compiled executable binary file; this path can be specified in the "PATH" system variable).

After the task calculation starts, `“timestat”` file with time statistics of the calculation, `“forces-airfoil-0”` and `“forces-airfoil-0.csv”` files (with information about the hydrodynamic forces acting on the airfoil) will appear in the task folder `“circle200”`. Also, `“snapshots”` folder will be created, where the `“*.vtk”` files that contain vortex wakes will be stored (with the save step `“saveVTK”` from passport). These files can be opened using `Paraview`. In addition, a `“velPres”` folder will be created, where the files containing information about the value of the velocity field at the points that are set at `“pointsVP”` will be written.
