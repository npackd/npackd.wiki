# Introduction #

There are three types of C++/C packages:
  * source code
  * development libraries with .a and .obj files compiled to a particular platform with a particular compiler
  * binary only with .dll files

## Source code ##

Please use the suffix `-source` for source code libraries.
Example: quazip-source

## Development libraries ##

A development library in C++ normally contain `.h` files in the `include` directory and `.a` and `.dll` files in the `bin` directory. The suffix `-dev` should also be used for complete development environments for programs to simplify initial setup including all the dependent libraries and necessary tools (compilers, profilers, etc.). The development libraries should form a tree of dependencies with other development libraries.

The created binaries are compiler and platform dependent. Please use the `-dev-<platform>-<compiler and its version>-<build options>` suffix for the name of the development library.

Please use the values from the following lists to create such suffixes (in this order):

Platforms:
  * x86\_64 - 64 bit binaries in MinGW-w64
  * i686 - 32 bit binaries in MinGW or MinGW-w64
  * win32 - 32 bit binaries in Visual C++
  * amd64 - 64 bit binaries in Visual C++
  * ia32 - 32 bit binaries in Intel Composer
  * intel64 - 64 bit binaries in Intel Composer
  * other suffixes as defined by different compilers

Although this should not change anything for most of the end-users CPUs, it is important to understand that i686 may not be the same as win32 or ia32. Each compiler supports its own set of CPU architectures and may not fully support everything supported by a specific Windows version.

Compilers:
  * mingw32 - MinGW
  * w64_dw2_posix - MinGW-w64, DW2, Posix threads
  * w64_dw2_win - MinGW-w64, DW2, Windows threads
  * w64_sjlj_posix - MinGW-w64, SJLJ, Posix threads
  * w64_sjlj_win - MinGW-w64, SJLJ, Windows threads
  * vc - Visual Studio 98 (VC6)
  * sdk - Windows SDK C++ compiler

Compiler versions examples:
  * w64_4.9.2 - MinGW-w64 4.9.2
  * vc_7 - Visual Studio 2002
  * vc_7.1 - Visual Studio 2003
  * vc_8 - Visual Studio 2005
  * vc_9 - Visual Studio 2008
  * vc_10- Visual Studio 2010
  * vc_11- Visual Studio 2012
  * vc_12- Visual Studio 2013
  * sdk_7 - Windows SDK 7.0 C++ compiler
  * sdk_7.1 - Windows SDK 7.1 C++ compiler

A build option should be specified in form <option>_<value>. For yes/no options
the value should be omitted. The options should appear in alphabetical order. If the amount of options does not allow to put them all in the package name, 
consider describing the list of options in the package description and create 
a new option name that would combine other options.

Example: qt-dev-i686-w64_4.9.2-opengl_desktop-opensource-qt_freetype- -qt_sql_sqlite-release-static-style_windows
  
Standard names for compiler specific options:
  * Visual C++ specific: "mt" - causes your application to use the multi-threaded and DLL-specific version of the run-time library
  * Visual C++ specific: "md" - causes your application to use the multi-threaded, static version of the run-time library
  * Visual C++ specific: see http://msdn.microsoft.com/en-us/library/2kzt1wy3(v=vs.110).aspx

Different set of compiler or linker options:
  * release - release build (default, can be omitted)
  * debug - debug build

Static or dynamic library loading:
  * static - static build
  * dynamic - dynamic loading libraries (default, can be omitted)

Example: qt-dev-i686-w64-debug-static

The package should contain a directory "src" with the sources, the directory
"include" with headers and "lib" where the library code should be placed. The
library should have the standard name expected by the compiler.

Example for MinGW (prefix "lib" and extension ".a"): "lib\libz.a"

## Binaries ##

The packages with binaries (only .dll files, no .o or .lib) should be named simply as the library. It is also possible to use the simple suffix `64` for 64-bit binaries as in program packages.

Example: qt-i686-debug
Example 2: qt64
