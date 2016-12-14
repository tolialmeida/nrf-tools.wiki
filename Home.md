# TOOLS NRF
 We need GNU toolchain arm-none-eabi-gcc, make, nrf5x SDK (examples and api), inside SDK/components/toolchain/gcc a file with the path of toolchain (file makefile.posix) and export gcc.../bin to execute this compiler from everywhere.

You must also go down Jlink from segger ( I down JLink_linux x64 rpm)
* export path toolchain,  mergehex, nrfjprog (this two files going from SDK) in my case there are in Escritorio
   export PATH=$PATH:/home/toli/Escritorio/mergehex    and   export PATH=$PATH:/home/toli/Escritorio/nrfjprog
* file Makefile.posix with version correct of toolchain and path. 
* Do a example: going to SDK example and choose a example into a SDK s130 o S132 example (nrf51 or 52 respect) and go to the make--> this execute and create a build. for example I going to examples/ble_peripheral/ble_app_cts_c/pca10028/s130/armgcc (I have plataform pca10028 (nrf51)). Here there is a make--> execute it, this make a _build folder.
* Now  you need upload to the plataform, there are diferents and easy ways, peharps this is complex but this work: 
 this is my script that uses command from mergehex and nrfjprog:

echo $1
mergehex -m s130_nrf51_2.0.0_softdevice.hex $1 -o salida
nrfjprog --recover -f NRF51
nrfjprog --program salida --verify --chiperase -f NRF51
nrfjprog --rbp ALL -f NRF51
nrfjprog -r -f NRF51
exit

* This produce file object s130 softdevice and $1 param = hex produce from make nrf51422_xxac_s130.hex, this is in _build  folder
* need put into _build s130_nrf51_2.0.0_softdevice.hex,  now execute (su or sudo)./namescript.sh nrf51422_xxac_s130.hex 