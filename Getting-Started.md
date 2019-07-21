To get started with compiling the engine there is a setup script file provided. It is called simply, `setup`. 

Unfortunately, some of our dependencies rely on [`cmake`](https://cmake.org), please insure that you have it installed if you're needing to configure [`glfw`](https://github.com/glfw/glfw) or [`openal-soft`](https://github.com/kcat/openal-soft) for your system.

[Unix System Install](#setting-up-on-a-unix-based-machine)  
[Windows Install](#setting-up-on-a-windows-based-machine)  

## <span id="unix_build">Setting up on a Unix based Machine</span>  
Before compiling, you'll want to insure that you have the following libraries available on your system:
* `GL` (OpenGL)
* `GLU` (OpenGL Utilities)
* `Xi`
* `Xrandr`
* `Xxf86vm`
* `Xinerama`
* `Xcursor`  

_To double check these dependencies, you can look at the_ `LINKER_FLAGS` _line in the_ [Makefile](https://github.com/tek256/engine/blob/master/Makefile#L12). _They should be clearly labelled!_

You can just run the following commands once you have the dependencies and most all of the engine's build will be complete:  
`chmod +x unix_setup`  
`./unix_setup`  
The setup script will download and compile GLFW and OpenAL-Soft at specific checkouts to insure stability. 
After the setup script is completed, you should be able to simply run `make` and get the executable and library installed.  
**Note:** For now the repository will not include `install` function until it is at an appropriate state.

## <span id="win_build">Setting up on a Windows based Machine</span>  
Written by: markwhi

### Assumptions

This guide assumes you're building on a Windows 10 desktop and have the ability to run Powershell with administrative privileges.

### Prerequisites

* MinGW ([Graphical Installer](https://osdn.net/projects/mingw/downloads/68260/mingw-get-setup.exe))
  * This guide assumes MinGW is installed at `C:\MinGW`
  * In the installer, make sure *also install support for the graphical user interface* is selected, and for convenience also select at least one of *in the start menu* and/or *on the desktop*. ([Example](https://i.imgur.com/og5hlU9.png))
  * Once installed, the MinGW Installation Manager will start. With *Basic Setup* selected on the left, mark the following packages for installation (click the box, choose *Mark for installation*) and then choose *Apply Changes* from the *Installation* menu ([Example](https://i.imgur.com/ycLqDzW.png)):
    * mingw-developer-toolkit-bin
    * mingw32-base-bin
    * mingw32-gcc-g++-bin (required to build openal-soft)
    * msys-base-bin
* CMake ([32-bit](https://github.com/Kitware/CMake/releases/download/v3.15.0/cmake-3.15.0-win32-x86.msi), [64-bit](https://github.com/Kitware/CMake/releases/download/v3.15.0/cmake-3.15.0-win64-x64.msi))
  * This guide assumes CMake is installed at `C:\Program Files\CMake`
* A git command line client ([Installer](https://git-scm.com/download/win)) available on the path

### Setting up dependencies
 This script WILL NOT RUN unless your Execution Policy is set to 
 "Unrestricted" which allows your system to run PowerShell scripts that 
 aren't signed.  If you get an UnauthorizedAccess exception when trying
 to run this script, do the following:
 
 1) Open `Powershell` as an **Administrator** (left as an exercise to the reader)
 2) Type: `Set-ExecutionPolicy Unrestricted`
 3) The system will give you a warning. Read it, and if you understand and 
      accept select `Y`.
 4) Close your PowerShell session and re-open a new Powershell Administrator
      session.
 5) Run the win-setup.ps1 script from the top of the engine source: & .\win-setup.ps1
 6) Optional: Repeat steps 1-4 but change "Unrestricted" to "Restricted" if 
      you'd like to restore your Execution Policy to the default setting.

This sets up the path for the following sections. Change the following directories if you didn't install the prerequisites in the expected directories. (See Prerequisites)

### Acquiring and Building

* Open a Powershell with Administrative privileges
* Check out the engine (this guide assumes the code will live in `C:\Code\engine`)
  * `c:`
  * `cd \Code`
  * `git clone https://github.com/tek256/engine`
  * `cd engine`
* *READ* the prerequisites & Setting up dependencies section and follow the directions there to build the dependencies and set up your path correctly.
* Once your dependencies are built and your path is set up, you can build the engine by typing: `mingw32-make`