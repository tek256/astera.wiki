### About
Astera is an in-development game library. The goal is to show how to make games and game engines work with lower level languages. Currently most of the major systems are up and running, but others are in development. Astera aims to rely on as few dependencies as possible. Using as low level of dependencies at official release as possible.  

Within the wiki, you'll find examples & explanations of how systems work. 

### Building
Please note that at this stage, the library is not at a stable release candidate. You can try automated building by either running `unix_build` or `win_setup.ps1` in your operating system's terminal emulator. If you have GLFW & OpenAL-Soft installed locally, you can simply run the Makefile, i.e `make` or `mingw32-make` for Windows systems.

  For more information see the relevant [wiki page](https://github.com/tek256/astera/wiki/Building)  
### Dependencies
[GLFW](https://github.com/glfw/glfw), [OpenAL-Soft](https://github.com/kcat/openal-soft), [STB](https://github.com/nothings/stb/)  Image, Truetype, & Vorbis, [ZIP](https://github.com/kuba--/zip), and [GLAD](https://github.com/Dav1dde/glad).

### Target Platforms
```
-Linux (distro-agnostic)
-Windows XP, 7, 10+
-Mac OSX (versions that support OpenGL 3.3)
-BSD (Free, Net, Open)
```


These are some potential future targets:
```
-Android
-Nintendo Switch
-iOS
-Raspberry Pi (0,3B+) - Linux/BSD
```

### License
The Unlicense
```This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <http://unlicense.org>```