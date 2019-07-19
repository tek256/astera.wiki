To get started with compiling the engine there is a setup script file provided. It is called simply, `setup`. 

Unfortunately, some of our dependencies rely on `cmake`, please insure that you have it installed if you're needing to configure `glfw` or `openal-soft` for your system.

## Setting up on a Unix based Machine:  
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
`chmod +x setup`  
`./setup unix`  
The setup script will download and install GLFW and OpenAL-Soft at specific checkouts to insure stability. 
After the setup script is completed, you should be able to simply run `make` and get the executable and library installed.  
**Note:** For now the repository will not include `install` function until it is at an appropriate state.


## Setting up on a Windows based Machine:  
There are a few options for setup on Windows. Since the unix shell isn't natively installed, the `setup` file won't work out of the box.  
To work around this you can either use Windows Subsystem for Linux and follow the Unix setup, or issue the following commands in powershell as an **administrator**:  
```
git clone https://github.com/kcat/openal-soft
cd openal-soft
git checkout 6761218e51699f46bf25c377e65b3e9ea5e434b9
cmake -G "MinGW Makefiles" 
mingw32-make
mingw32-make install

cd ..
git clone https://github.com/glfw/glfw
cd glfw
git checkout b0796109629931b6fa6e449c15a177845256a407
cmake -G "MinGW Makefiles"
mingw32-make
mingw32-make install
```   
**Note:** This setup is written for the MinGW compiler suite on Windows currently. More ways of compiling will be added later!