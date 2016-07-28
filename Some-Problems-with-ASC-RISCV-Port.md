## Current Environment
* linux distribution: Poky Linux
* simulator: runqemu

## Problems With Linux Distribution
* kernel image is not complete
* most header files can be added to the kernel image
* source code can be added to the kernel image
* some libraries are not built in the kernel image (example: libgsl and libcrypto)
* two options to make these libraries available in the kernel image:
1. build them inside the simulator: must fetch the source code offline and port it into the simulator then build, because there is no network support on the simulator; moreover, building inside the simulator will probably not work because a lot of features are missing from the kernel image (tried building libgmp inside the simulator; did not work)
2. build them outside the simulator: must build offline then add the built library to the kernel image; this requires using the riscv toolchain that is on kd, which triggers questions regarding problems with cross compilation

### Problems With Cross Compilation
* not sure whether the riscv toolchain on kd and the riscv toolchain inside the simulator are matching releases
* the riscv toolchain on kd is configured to fetch and use header files that have some differences from the header files inside the simulator (example: the specification of user_regs_struct gprs is different offset-wise)

### Problems With Compiling Inside the Simulator
* libssv can be built inside the simulator
* libasc cannot be built inside the simulator because lex and yacc are not available in the kernel image; lex and yacc are necessary to build the 'maps' directory inside ASC
* also, compiling inside the simulator is very slow
* only solution right now is to cross compile offline and port the built libraries into the simulator

## Problems With the Simulator
* pretty slow
* crashes frequently
* only one text editor available, vi, and it crashes frequently as well
* so most editing needs to be done offline, recipe<sup>1</sup> versions must be upgraded, the kernel image rebuilt, and the simulator rebooted
* too many stats are recorded with every kernel image build and every simulator run; they must be fetched and deleted frequently (not a big issue)




_1. recipes are the method by which one can add source code, header files, executables, etc.. to the linux poky distribution; each package that needs to be added must have a corresponding recipe_