**Disk Scheduling Algorithms Simulation in C**
This repository contains C programs that simulate and compare the performance of various disk scheduling algorithms. 
**Algorithms Implemented**
The following disk scheduling algorithms are typically included in this project: 

FCFS (First Come First Serve): Processes requests in the order they arrive.
SSTF (Shortest Seek Time First): Services the request with the minimum seek time from the current head position.
SCAN: The disk arm moves from one end of the disk to the other, servicing requests along the way, then reverses direction (also known as the Elevator Algorithm).
C-SCAN (Circular SCAN): The arm moves in one direction, servicing requests, and upon reaching the end, it immediately returns to the other end without servicing requests on the return trip.
LOOK: Similar to SCAN, but the arm only moves as far as the last request in each direction, preventing unnecessary travel to the absolute end of the disk.
C-LOOK: Similar to C-SCAN, but the arm returns from the last request in one direction to the first request in the other direction, without going to the physical ends of the disk. 

**Getting Started
Prerequisites**
You need a C compiler (like GCC) installed on your system to compile and run these programs. 
**Installation and Compilation**
Clone the repository:
bash
git clone https://github.com
cd Disk-Scheduling-Algorithms

Compile a specific algorithm: (Example for FCFS)
bash
gcc -o fcfs fcfs.c -lm

Usage
Run the compiled executable. The program will prompt you for the necessary inputs: 
The number of disk blocks/requests.
The request queue (space-separated cylinder numbers).
The initial head position.
The maximum number of cylinders (disk size).
The initial direction (if applicable for SCAN/LOOK variations). 
