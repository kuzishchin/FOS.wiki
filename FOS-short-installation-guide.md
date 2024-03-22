# Common information about FOS installation

## Installation prepear

### It is needed to have:
- PCB with ARM Cotrex-M4 or M7 Cotrex-based MCU with JTAG/SWD debugging interface
- Appropriate debugging tool for selected MCU
- PC with installed compiler

## Adjusting MCU's peripheral

### Timer setup
- To switch context the any of peripheral timer in upcount mode is used
- One timer tick must be equal strongly one microsecond
- Timer counting period must be at least 100 microsecond (1000 microsecond is recommended)
- Enable interrupt by update event is necessary
- It is recommended to switch on the timer in oneplus mode

### NVIC setup
- The PendSV must be switched on with the lowest priority level. Call PendSV from any active interrupt routin leeds to corrupt system
- The SVC call should have the the next priority level after PendSV
- The interrupt timer handler should have the highest priority level as possible

### ARM Core setup
- It is strongly recommended to switch off I cache and D cache in the core

## Copying source files
- copy libs into the root project folder from https://github.com/kuzishchin/FosSupportLibs.git
- copy FOS into the root project folder fropm https://github.com/kuzishchin/FOS.git
- create `Initialization` folder in the root project folder
- copy `Platform` foldef into `Initialization` folder from `FosSupportLibs/Teplates`

## Adjusting platfom and compiller depended functions
There are two files in the `Initialization/Platform` folder:
- `compiler_macros.h` contains template of compiler dependent macroses. Redefine them if you need.
- `user_sl_platform.c` contains template of platfomr depended functions. Redefine them.

## OS setup
There is `fos_conf.h` file in the `FOS\src` folder. This file contains all OS configurations.
- comment `#define FOS_USE_FATFS` line if you do not have FatFs driver. See more information below.
- adjust heap size for threads in the define `FOS_THREADS_HEAP_SIZE`. Rrecomended minimus size is 0x4000. See more information below.

## Compiller setup
### Include to the project next source locations:
- `FosSupportLibs/src`
- `Initialization`
- `FOS/src`

## To run OS
- Add `fos_run.h` into `main.c`
```
#include "Run/fos_run.h"
```
- Define user function which is called by timer IRQ handler and place `RUN_FOS_TimHandler()` into it
- Call `RUN_FOS_ACTIVATE_PSP_MACRO` in the very beginning of the 'main'
```
int main(void)
{
 RUN_FOS_ACTIVATE_PSP_MACRO

...
```
- Call `RUN_FOS_InitAndRun()` before entering the main loop and `RUN_FOS_MainLoopProc()` in the main loop
```
...
  RUN_FOS_InitAndRun();

  while (1)
  {
	  RUN_FOS_MainLoopProc();
...
  }
...
```
