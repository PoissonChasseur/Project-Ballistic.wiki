Welcome to the Project-Ballistic wiki!

The project is constructed in some part (for the moment, we are in part 1 & 2):

#1) Simulation in MATLAB:
The objective is to have very high precision in the calculation to have a mathematical reference to compare the 
software in other languages (like C, C++, VHDL, Python, ...) with the simulation to find bug and trouble in the 
calculation. MATLAB has been choosing due to the facility to do mathematical programming and because it's very
easy to have graphical to see the value of the array in 4D (x, y, z, time).

#2) Transfer of MATLAB to C/C++:
The implementation will be into a Raspberry Pi or/and an Arduino and C/C++ is very faster than Python, so we need to
transfer the code of the simulation in MATLAB in C/C++ to correct error of transfer and error in code before it's
go into a Raspberry Pi or/and an Arduino when it's only calculation.

#3) Electrical Piece to build the robot:
Before we program the Raspberry Pi or/and Arduino, we need to know what we will also need to build the robot. 
Mathematical are the base of the robot, but we also need have captor to get information about the environment
and to have motor and others electrical pieces to control to be able to shoot the projectile to the target. 

#4) Programming the Raspberry Pi or/and Arduino:
When the mathematical code of the simulator is completed in C/C++, we will transfer it to the Raspberry Pi or/and
Arduino and program the code to have the information of the different captor. We will also need to program the code
to be able to control the electrical pieces to be able to shoot the projectile to the target.

#5) Build the electrical circuit:
During the progression of the Raspberry Pi or/and Arduino, we will also build the electrical circuit to control and use
all the electrical pieces correctly.

#6) Physical construction:
When all the programming and the electrical things are finish, we know the space use by the electrical circuit and we can figure out how to build the necessary to project the different projectile (because the robot will only use the system
we give to him to use it to shoot to the target).

#7) Bonus things:
The robot can get very more things during the progression or at the end like camera to know the distance, control at distance of the robot, move the robot, ....
