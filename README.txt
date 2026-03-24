*******************************************************************************
*                                                                             *
* JSON LIBRARY                                                                *
* Version: 1.0                                                                *
* Developed by: Carmelo Maiolino                                              *
* Release: March 2026                                                         *
* Environment: AmigaOS / Amiblitz 3                                           *
*                                                                             *
* Blog: https://cmaiolino.wordpress.com/                                      *
* Repository: https://github.com/appnjoy/JSON-Library                         *
*                                                                             *
*******************************************************************************

1. OVERVIEW
-----------
A lightweight, fast, and memory-efficient JSON parser and generator 
specifically optimized for Motorola 68000 CPUs and Amiga hardware. 
It uses a parallel-array architecture to handle data without the 
overhead of complex object-oriented structures.

2. FILES IN THIS PACKAGE
------------------------
- JSON_Lib_v1.0.ab3           : Main source code / include for Amiblitz.
- Examples		      : Lots of examples covering all the JSON lib capabilities
- Documentation.txt           : Detailed technical manual (Functions & Constants).
- README.txt                  : This file.
- COPYING.txt                 : GNU License

3. QUICK START (AMIBLITZ EXAMPLE)
---------------------------------
; -- Initialize for A500 profile --
JSON_Setup{16, 32}

; -- Parse a string --
root = JSON_Parse{"{ 'app': 'Amiga', 'ver': 1.0 }"}

; -- Read data --
If root <> -1
    app_name$ = JSON_String${JSON_ObjFind{root, "app"}}
    Print "Welcome to " + app_name$
End If

; -- Cleanup --
JSON_Free{}

4. HARDWARE PROFILES
--------------------
- Amiga 500 (1MB): Use JSON_Setup{16, 32}
- Amiga 1200 (2MB): Use JSON_Setup{32, 64}
- Amiga 4000 (Fast): Use JSON_Setup{128, 256}

5. LICENSE & SUPPORT
--------------------
This library is provided "as-is". Free for use in both freeware and 
commercial Amiga projects. Please credit the author in your documentation.

For bugs or suggestions, visit https://github.com/appnjoy/JSON-Library
*******************************************************************************