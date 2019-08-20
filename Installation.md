== Supported Platforms ==
HL-Hitters has been successfully built on GNU/Linux 32-bit and Windows XP 32-bit.

More specifically, it has been built on:
* GNU/Linux: Arch Linux 32-bit, //g++// 4.6.0 and //Boost// 1.46.1, optionally //CMake// 2.8
* GNU/Linux: Ubuntu "Natty Narwhal" 11.04 32-bit, //g++// 4.5.2 and //Boost// 1.46.1, optionally //CMake// 2.8
* Windows: XP 32-bit, //Visual Studio// 9 2008, //Boost// 1.46.1 + precompiled //date_time//, //CMake// 2.8

== Building ==
For building it requires a recent C++ compiler, and the latest (as of writing) version of the Boost libraries. Of all the Boost libraries only the //date_time// compiled version is needed, other than that only header-based functionality is used.

=== GNU/Linux ===
Most GNU/Linux systems come with build tools preinstalled, but if on the target system they are not available you should install //G++// and the C++ standard library and //Boost// with the //date_time// module compiled (by default it is). 

==== Using CMake ====
You can use CMake to automatically build the project if you have it installed or have no problem installing it. To build go into the base HL-Hitters folder and create a new folder, e.g. //build//. Enter that directory and run:
{{{
#!sh

cmake ../
}}}

This will use the CMake //CMakeLists.txt// file in the base directory to create the appropriate makefiles for your system in the build directory. Then type:
{{{
#!sh

make
}}}

This should build the project. You will end up with three binaries in the //src// sub-folder (build/src).

==== Without CMake ====
The project consists mainly of header files. This means that compiling without a build system is relatively easy.

Go into the src folder and run:
{{{
#!sh

g++ -o HL-Hitters -O3 -I../lib Main.cpp
g++ -o MUE2011_Paper_Fig2 -O3 -I../lib MUE2011_Paper_Fig2.cpp
g++ -o MUE2011_Paper_Fig3 -O3 -I../lib MUE2011_Paper_Fig3.cpp
}}}

This should compile the executables. You will end up with three binaries in the folder (src).

=== Windows ===
Building on Windows is slightly more complicated. You will need Visual Studio installed (this has been tested on VS 2008). You will also need Boost installed, which consists of two parts:
* The Boost headers, which you just need to put in an accessible folder and configure Visual Studio to be able to find them
* The Boost compiled modules, of which the //date_time// module only is needed to perform accurate cross platform timing measurements. Instead of compiling all of Boost yourself (which may not be trivial) you can:
** (Easy, Big Download) Use the free //boostpro computing// [[http://www.boostpro.com/download/|Binary Installer for Visual C++]] to install all of boost. This will also configure Visual Studio for boost. 
** (Smaller Download) Get the appropriate pre-built binary library for your environment from the [[http://sourceforge.net/projects/boost/files/boost-binaries|//boost-binaries// SourceForce folder]]. Select the latest version's folder and get the zip file of the form //libboost_date_time-vc**##**-**##**-1_46_1.zip// which is appropriate for your system. Extract the //.lib// file from the archive and provide it to the linker.


==== Using CMake ====
You can use CMake to generate a Visual Studio solution to build the project. To avoid building CMake itself on Windows download the prebuilt CMake binaries from the [[http://www.cmake.org/cmake/resources/software.html|CMake website]]. Extract the binaries into a folder (e.g. cmake). To generate the Visual Studio solution, go into the base HL-Hitters folder and create a new folder, e.g. //build//. Enter that directory and run:
{{{
#!sh

../cmake/bin/cmake.exe ../
}}}

This will use the CMake //CMakeLists.txt// file in the base directory to create the Visual Studio solution in the build directory.
Open the //.sln// file in Visual Studio and build all the projects.

== Running ==

* //HL-Hitters//: The main executable. It receives a large number of arguments. Execute with //--help// to see descriptions.
* //MUE2011_Paper_Fig2//: This runs the experiments which were used to generate Figure 2 in the MUE 2011 paper. Warning: Your results may vary.
* //MUE2011_Paper_Fig3//: This runs the experiments which were used to generate Figure 3 in the MUE 2011 paper. Warning: Your results may vary.