## Installation

### Method 1: compile from source

**xcbasic64** is written in D, using the DUB package manager.

1. Install DUB
2. Clone this repository
3. Enter `dub build` to compile from source
4. The executable will be in the project root.

### Method 2: use a pre-built binary

There are pre-built binaries in the `dist/` directory of this repo (currently for Windows and Linux).

## Usage

Since version 1.0, the DASM executable is included in the project and XC-BASIC sources can be compiled to machine code using a single command.

Usage in Windows:

	xcb.bat source.bas target.prg
	
Usage in Linux:

	./xcb source.bas target.prg
	
That's all you have to use in most of the cases. However, you can still use the binaries in the `bin/` directory to see and debug the intermediate assembly listing.

The command line usage of the binarry is:

	xcbasic64 source.bas > target.asm
	
You can omit the output redirection if you just want to see the result on the screen.

The target then can be compiled using DASM:

	dasm target.asm
	
Or using a singe lline command:

	xcbasic64 source.bas > target.asm && dasm target.asm