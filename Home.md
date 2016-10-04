# TOOLS NRF
 We need GNU toolchain arm-none-eabi-gcc, make, nrf5x SDK (examples and api), inside SDK/components/toolchain/gcc a file with the path of toolchain (file makefile.posix) and export gcc.../bin to execute this compiler from everywhere.
* export path toolchain,  mergehex, nrfjprog (this two files going from SDK) in my case there are in Escritorio
   export PATH=$PATH:/home/toli/Escritorio/mergehex      export PATH=$PATH:/home/toli/Escritorio/nrfjprog
* file Makefile.posix with version correct of toolchain and path.
* export path 
* Do a example: going to SDK example and choose a example into a SDK s130 o S132 example (nrf51 or 52 respect) and go to the make--> this execute and create a build.
