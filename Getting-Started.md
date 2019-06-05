# OVERVIEW

This getting started page will help guide you through the Multi-Rotor-on-FPGA repository, as well as guide you through the process of synthesizing the HLS IP Cores used in this design, creating a custom Vivado block design with the IP Cores, synthesizing the Vivado block design to generate a bit stream, and loading the bit stream as an overlay on the PYNQ-Z1 board using Jupyter Notebooks. All HLS IP has been created with Vivado version 2018.2 on a Windows 10 based operating system.

#### X8 Flight Controller Vivado Block Design

![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/Pictures/X8_flight_controller_block_design.jpg)

# Repository

This X8 Multirotor repository contains two (2) main folders: "test_projects" directory containing various generated bit streams, test block designs, and test Jupyter Notebooks for the IP cores while they are/were being worked on, and "X8_multirotor_Master" which contains the generated bit streams of a completed X8 block design and the HLS IP Cores source files/projects. The individual HLS IP Cores are in the subdirectory "ip" for easy access and integration into a Vivado block design. The subdirectory "Notebooks" contains .ipynb files (Jupyter Notebooks) that are used in the [Jupyter Notebooks application](https://jupyter.org/) to initialize and interact with the overlays on the PYNQ-Z1 board.

# Prerequisites

This tutorial and follow on pats of this project require Vivado Design Suite v2018.2. This includes the HLx application (Vivado block designs) and the HLS application (HLS IP Cores). Before proceeding with this tutorial, ensure Vivado Design Suite is installed on your machine correctly, the webpack (free) version is sufficient for use with the ZYNQ-7000 series devices.

# Creating and Synthesizing an HLS IP Core using the X8 Multirotor repository

The subdirectory "ip" contains functional HLS project files that can be opened directly in Vivado HLS. Alternatively a new HLS project can be generated and the source files added to the project individually. The tutorial below uses the "Flight_Main" IP core as an example, however all IP cores will follow the same procedures.

##### Opening HLS project files
* Open Vivado HLS 2018.2 and open the Flight Main project:
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/open_proj.jpg)

* Once the pre-existing HLS project is open, you can navigate through the source files (flightMain.cpp, flightMain.hpp) and test bench files (main.cpp) as desired. Because this project has been previously generated, a solution already exists and the project settings have been preconfigured.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/navigate_project.jpg)

* Now that the pre-existing project is open, you can run a C Simulation for debug with the test bench and to check for syntax errors (compiler errors) in the code. The C simulation can be ran with or without the debugger. The debugger will allow you to set break points and step through the code line by line to find/fix errors.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/c_sim.jpg)

* After the C simulation is ran and passes, you can then run the C Synthesis to prepare the HLS project for IP generation. The C Synthesis will run the design against the hardware constraints established to check for errors. Once this is complete a synthesis report will be generated outlining the details of the design (core speed, resource utilization, etc.). This feature of the tool can be used to optimize the design by changing the implementation and re-running the synthesis to compare to previous iterations if desired.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/c_syth.jpg)

* After the C synthesis is ran and passes, and you are satisfied with the performance of the design. The IP design can be exported as an RTL (register transfer level) to be imported into the Vivado block design. You can choose from VHDL or Verilog for the source file code types for the RTL export. We use VHDL in this design as our preference. Once the RTL export is complete, the IP core generation is completed and you can move to additional IP cores or move into the Vivado block design.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/export_RTL.jpg)
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/export_RTL_dialog.jpg)

##### Creating HLS project from scratch and using X8 source files
* Open Vivado HLS 2018.2 and create a new project. This project can be created in a directory of your choosing, just make sure you know where that directory is so that you may find your project later. The name of the project can be of your choosing, it should be fitting for the IP however so that you can easily navigate to the design later. Once the name and directory are populated, click next to move through the New Project tool.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/hls_new_proj.jpg)

* For this tutorial, we are going to skip the "Add/Remove Files" for the "Design Files" and the "TestBench Files" for now. Click next until you arrive at the "Solution Configuration" window. Here you will provide the target clock rate (for our design we are using a 100 MHz FPGA clock, period of 10 ns) and we are targeting the ZYNQ-7020 on the PYNQ-Z1 (xc7z020clg400-1). You should leave the name of the solution as default "solution1" as all future solutions will follow this same convention. Once this is completed you can click "finish" to open the project.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/hls_soln_config.jpg)

* Now that we have a new project, we need to add the source files and the test bench so that we can run the C simulation and C synthesis as detailed above in "Opening HLS project files". MY preference is to add the source files and test bench files from the Explorer window, this places the files in the root directory of the project rather than one level up from the root (this happens when you create files during initial project setup that we skipped over). You will need to create three (3) source files for this example project, two "source" files and one "testBench" files. To do so you can right click on either "source" or testBench" and click "New File". We will name the two source files "flightMain.cpp" and "FlightMain.hpp" and the testBench file "main.cpp" as shown below.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/create_src.jpg)
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/create_src_2.jpg)

* Once the source files and test bench files are established, we need to then copy the code from the X8 HLS IP core source files into our newly created files. This can be done by opening the X8 source files and simply copy, paste, save in HLS. You must ensure that all of the appropriate include files are present before running a C simulation or synthesis, for each of our IP cores we utilize the "x8_common.hpp" include file for common #include items.

* Once you have the source code saved into your project source files, we need to configure the project for simulation and synthesis. For this we will go to "Project Settings" under the "Project" menu. The settings for the project should be as shown below, and we will need to add our "top function" from the source files we created previously. If you do not have the source files as shown in the images below, go back and repeat the adding source files step. To add the top function, in the "Synthesis Settings" window you will clicj "Browse" and select the main function of the design. For this example you should see "flightmain" as the top function as shown below. Once you have these settings completed click OK.
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/proj_setting.jpg)
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/pro_set_gen.jpg)
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/proj_set_sim.jpg)
![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/HLS_tutorial/proj_set_synth.jpg)

* If you followed all of the steps above correctly, you should now be able to simulate, synthesize, and export the RTL IP for your block design.


# Creating a Vivado Block Design and Generating a Bitstream

I will add this later...



# Additional Notes

* **Written by:** Aaron Coffman
* **Modified by:**