# OVERVIEW

This getting started page will help guide you through the Multi-Rotor-on-FPGA repository, as well as guide you through the process of synthesizing the HLS IP Cores used in this design, creating a custom Vivado block design with the IP Cores, synthesizing the Vivado block design to generate a bit stream, and loading the bit stream as an overlay on the PYNQ-Z1 board using Jupyter Notebooks. All HLS IP has been created with Vivado version 2018.2 on a Windows 10 based operating system.

# Repository

This X8 Multirotor repository contains two (2) main folders: "test_projects" directory containing various generated bit streams, test block designs, and test Jupyter Notebooks for the IP cores while they are/were being worked on, and "X8_multirotor_Master" which contains the generated bit streams of a completed X8 block design and the HLS IP Cores source files/projects. The individual HLS IP Cores are in the subdirectory "ip" for easy access and integration into a Vivado block design. The subdirectory "Notebooks" contains .ipynb files (Jupyter Notebooks) that are used in the [Jupyter Notebooks application](https://jupyter.org/) to initialize and interact with the overlays on the PYNQ-Z1 board.

# Prerequisites

This tutorial and follow on pats of this project require Vivado Design Suite v2018.2. This includes the HLx application (Vivado block designs) and the HLS application (HLS IP Cores). Before proceeding with this tutorial, ensure Vivado Design Suite is installed on your machine correctly, the webpack (free) version is sufficient for use with the ZYNQ-7000 series devices.

# Creating and Synthesizing an HLS IP Core using the X8 Multirotor repository

The subdirectory "ip" contains functional HLS project files that can be opened directly in Vivado HLS. Alternatively a new HLS project can be generated and the source files added to the project individually. The tutorial below uses the "Flight_Main" IP core as an example, however all IP cores will follow the same procedures.

##### Opening HLS project files
* Open Vivado HLS 2018.2 and open the Flight Main project:
insert pic here

* Once the pre-existing HLS project is open, you can navigate through the source files (flightMain.cpp, flightMain.hpp) and test bench files (main.cpp) as desired. Because this project has been previously generated, a solution already exists and the project settings have been preconfigured.
 

# Creating a Vivado Block Design and Generating a Bitstream




# Additional Notes

* **Written by:** Aaron Coffman
* **Modified by:**