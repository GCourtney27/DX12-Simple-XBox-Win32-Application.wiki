## Source_Code Project (Low level)
This project contains all of the rendering and platform independent code but does not compile to anything. It is only referenced by other projects that wish to compile from it. `Build_Win32` project, for example, defines the `PLATFORM_WIN32` macro and will compile the source code to run with Win32 specific code. This same idea applies to the `Build_UWP` project which defines `PLATFORM_UWP` and compiles UWP specific code.

## Build_UWP / Build_Win32 Projects (Mid level)
Defines the macros listed above and compiles the code into either a UWP .lib or  Win32 .lib file. These libs are then referenced by their respective `Application_*` projects.

## Application_UWP / Application_Win32 Projects (High level abstraction)
These projects actually produce .exe files that run on their target platforms.

