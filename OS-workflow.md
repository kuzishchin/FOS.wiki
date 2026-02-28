```mermaid
graph TD;
   A(main entry point) == next macros must be called first ==> B[RUN_FOS_ACTIVATE_PSP_MACRO];
   B ==> C{{HAL_Init, SystemClock_Config, MX_Init, User init}};
   C == OS initialization should be after system initialization ==> D[RUN_FOS_InitAndRun];
   D <== first go to callback ==> E[USER_FOS_InitAndRun]
   D == after returning from callback ==> F(infinity main loop)
   F ==> H[RUN_FOS_MainLoopProc]
   H == first go to user threads ==> J((user threads))
   J == return from user thread ==> H
   H == after returning from user thread ==> I{{user code region}}
   I == infinity loop ==> F
```

- Just after entering the entry point the RUN_FOS_ACTIVATE_PSP_MACRO must be called. This macro activates the hardware program stack pointer (PSP) that is used by the OS for the switch context. It is strongly recommended not to call any other functions before this macro.
- At the next step all system, HAL and user initialization must be called as usual.
- After all initialization process, just befor the main infinity loop entering RUN_FOS_InitAndRun must be called. This function prepares the operating system to start.
- If USER_FOS_InitAndRun is difined by user it is avtomatically called in the end of the OS initialization process.
- If the user creating thread is needed before starting OS, it must be done in the USER_FOS_InitAndRun.
- If the user creating thread is needed after starting OS, it can be done after RUN_FOS_InitAndRun. Also it can be done into the other thread.
- Just after entering the main infinity loop the RUN_FOS_MainLoopProc should be called. This function runs the OS scheduler, pick the next thread and switch context to it.
- Back context switch to the main loop is performed by timer after the context switch time (defined in the [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h)) or API function that block the current thread.
- After RUN_FOS_InitAndRun any user function can be called. But it is strongly recommend avoid any blocking function like HAL_Delay.

```
#include "Run/fos_run.h"
........

// user defined
void USER_FOS_InitAndRun()
{
// creating user thread before starting OS is here
}

int main(void)                   // Entry point
{
 RUN_FOS_ACTIVATE_PSP_MACRO      // Call first

/*
 System, HAL and user initialization below
*/
 HAL_Init();
 SystemClock_Config();
 MX_Init();
 User_init();

 RUN_FOS_InitAndRun();           // OS initialization

// creating user thread after starting OS is here

 whilw(1)
 {
   RUN_FOS_MainLoopProc();       // OS sheduler

   /*
    User code below
   */
   ...
 }
}

...
```