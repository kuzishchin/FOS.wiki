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
- At Arm-M7 FOS has been tested only with ICache feature. 
- DCache has not been tested.

## Copying source files
- copy libs into the root project folder from https://github.com/kuzishchin/FosSupportLibs.git
- copy FOS into the root project folder fropm https://github.com/kuzishchin/FOS.git
- create `Initialization` folder in the root project folder
- copy `Platform` foldef into `Initialization` folder from `FosSupportLibs/Teplates`

## Adjusting platfom and compiller depended functions
There are two files in the `Initialization/Platform` folder:
- `compiler_macros.h` contains template of compiler dependent macroses. Redefine them if you need.
- `user_sl_platform.c` contains template of platfomr depended functions. Redefine them if you need.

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

## Creating user thread
Define user thread with signature `void AnyThreadName()` in `main.c` or other appropriate place
To terminate thread you just leave the thread infinity loop
```
void User_Thread()
{
   uint8_t exit = 1;   // exit flag

	while(exit)
	{
		AnyUserFunction();
		API_FOS_Sleep(1000); // user defined sleeping time in ms
	}
}
```

## Start user thread befor starting OS
- Redefine `USER_FOS_InitAndRun()` in `main.c`
- In that function call `API_FOS_CreateThreadDef` and `API_FOS_RunDesc` to create user thread
```
void USER_FOS_InitAndRun()
{
  user_desc_t thr = API_FOS_CreateThreadDef("ThreadName\0", User_Thread, 4);
  API_FOS_RunDesc(thr);
}
```

## Start user thread after staring OS
- Call `API_FOS_CreateThreadDef` and `API_FOS_RunDesc` in any user thread
- Also it is possible to create and run the thread from `main` function below the `RUN_FOS_InitAndRun()`