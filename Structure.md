# Structure
We now give a detailed breakdown of the directory structure found in the project repository which is important for the purpose of development.

* **tsan** - TSan top directory (drop into the LLVM Compiler RT directory before building)
     * **rtl** - TSan runtime library
          * **ufo** - UFO online program tracing library
* **ufo-predict** - java project which implements the offline trace analysis

