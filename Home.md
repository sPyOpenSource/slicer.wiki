This is the a Fork of the [RepRap Host Software](https://reprap.org/wiki/DriverSoftware), which forms RepRapPro's multi-colour/multi-material slicer code.
This is a beta-release of this software: it is working, but may still contain bugs.

Licence: [GPL](https://nl.wikipedia.org/wiki/GNU_General_Public_License)


Installation
============

You need to install [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) on your computer to run this software. You will almost certainly already have this. To check, open a teminal/command-prompt window and type the command:

	$ java

or, on Windows:

	C:\> java

If you get a load of usage instructions, Java is installed.

If you haven't got Java, download the Java JDK:

	https://www.oracle.com/technetwork/java/javase/downloads/index.html


If you are running 64-bit Linux you will also have to install the Java 3D JNI library. For example, in the Ubuntu Software Centre, search for and install "libjava3d-jni".

Once you have Java installed, then download this software as a zip file: [latest](http://s55969da3.adsl.online.nl/files/slicer.zip).  To do that click on the little cloud and down-arrow above and to the left on its Github page:

	https://github.com/sPyOpenSource/slicer

which is this page if you are reading this README file on Github. You will get a file called host-master.zip.

Unzip the download anywhere you like on your computer, say in a directory called my_download.

Some versions of Windows have difficulties if there are spaces in any of the folder names in the tree where you put the download. Replace them with the underscore. For example, if you want to download into:

	C:\Some Folder\MySubFolder\My Other Folder

change the names to:

	C:\Some_Folder\MySubFolder\My_Other_Folder


To run the RepRapPro Slicer Software:

	java -jar Slicer.jar

Upgrades
========

As described here:

	https://reprap.org/wiki/RepRapPro_Slicer_Variables

when you first run this software it creates a copy in your space of all its configuration files. If you later download upgrades from Github, your configurations will not be overwritten. That way, if you make adjustments, you keep them from one upgrade to the next.

All the configuration files are placed in a directory called .reprap in your home directory on your computer (note that the initial "." in the name means that this directory is hidden - you have to enable the viewing of hidden files to see it).

If you decide you want to revert your configuration to the standard one, then rename the .reprap directory to, say, .reprap.old then run the software. It will now not find .reprap, and so it will create you a new .reprap containing copies of the standard files from your download.

One thing you may well want to preserve even if you do this is the offsets of the heads in your Tricolor RepRap that you have set - these are unique to your machine. (See here:

	https://reprap.org/wiki/RepRapPro_Multimaterials#Step_5_-_Registration

for how to set the offsets.)

These offsets will be in the file prologue.gcode in the directory .reprap.old/Mendel-0.5mm (or whatever RepRap machine you are using). Compare that file to the version in .reprap/Mendel-0.5mm (they are quite short). Edit the new file to change the G10 lines to set the offsets for your machine.

Documentation
=============

For details of how to use this software, see:

	https://reprap.org/wiki/RepRapPro_Slicer

Tutorial
========

The project is a host controller and slicer software for 3D printers. Its main purpose is to transform 3D models (represented as **STL Objects**) into machine-readable instructions by generating layers and paths. The **Slicing Orchestrator** manages this complex conversion, relying on detailed material parameters (*Extruder Attributes*) and configuration settings to ultimately send commands through the **Printer Interface** for physical execution or simulation.


## Visual Overview

```mermaid
flowchart TD
    A0["Printer Interface (Printer)
"]
    A1["Extruder and Material Attributes
"]
    A2["Slicing Orchestrator (Producer)
"]
    A3["Layer Context (LayerRules)
"]
    A4["GCode Reader and Writer
"]
    A5["STL Object (STLObject)
"]
    A6["CSG and Boolean Geometry
"]
    A7["Configuration Management
"]
    A2 -- "Controls workflow" --> A0
    A0 -- "Selects active material" --> A1
    A2 -- "Initializes layer context" --> A3
    A5 -- "Manages material linkage" --> A1
    A5 -- "Stores geometry model" --> A6
    A2 -- "Initiates geometry calculation" --> A6
    A1 -- "Retrieves configuration data" --> A7
    A4 -- "Reads operational settings" --> A7
    A0 -- "Implemented via GCode handler" --> A4
    A3 -- "References physical hardware" --> A0
```

## Chapters

1. [STL Object (STLObject)
](01_stl_object__stlobject)
2. [Configuration Management
](02_configuration_management)
3. [CSG and Boolean Geometry
](03_csg_and_geometry)
4. [Extruder and Material Attributes
](04_extruder_and_material)
5. [Slicing Orchestrator (Producer)
](05_slicing_orchestrator)
6. [Printer Interface (Printer)
](06_printer_interface__printer)
7. [Layer Context (LayerRules)
](07_layer_context__layerrules)
8. [GCode Reader and Writer
](08_gcode_reader_and_writer)

Source Code
===========

Download a copy of the [NetBeans](https://netbeans.org/) Java Development Environment:

Rename

	my_download/host-master

to

	my_download/host

To run the software in the development environment open:

	host->src->org.reprap

right click on Main.java and select

	Run as->Java Application

and the slicer should run.

You can then edit the source code and do what you like with it.
