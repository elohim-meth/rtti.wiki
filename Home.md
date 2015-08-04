# About
The purpose of this library is to add simple to use run-time reflection to C++ language.

# Target compilers and OS
For now only GCC version >= 4.9.2 is supported.  
Library is tested on Linux x64 and Windows 8.  
No preprocessor is used, so it is required to manually register the classes with its properties and methods. 
There is no need to derive from some super base class.  

Rtti lib can be compiled as static or shared.  
Shared is preferred way to have all type information in one place.

# Usage
Library tries to follow natural language structure.
Meta objects organized in tree hierarchy, where root is global meta-namespace.
