# General Information
Fly Operating System (FOS) is a Real Time Operating System (RTOS) for Arm based MCU-controlled robotic systems. Current version features support for ARM Cortex-M4 and Cortex-M7 cores.

# OS features
- FOS uses hardware PSP for core stack and threads stack;
- To switch context to thread it is needed to call OS function in Main loop;
- If thread yeld, contect swithes to Main loop again, so there is no any Main loop lock;
- It is easy to include FOS into large and difficult project without drastically changing in it;

# Support information
## FOS supports follow MCU cores:
- ARM Cortex-M4 with FPU;
- ARM Cortex-M7 with FPU (ICache can be Enabled);

## FOS supports follow compillers:
- IAR ARM v8.22.1.15700 (with maximum speed optimization exept "Common subexpression elimination" and "Instruction scheduling");
- GCC v7-2018-q2-update (with optimization -O3);
- GCC 10.3-2021.10 (with optimization -O3);

# System requirements
## Minimum system requirements
- Free flash size: 16 kbytes
- Free SRAM size: kernel variables = 2 kbytes, kernel stack = 2 kbytes, kernel heap = 2 kbytes, threads heap = 10 kbytes  => Total = 16 kbytes

## Recommended system requirements
- Free flash size: 32 kbytes
- Free SRAM size: kernel variables = 2 kbytes, kernel stack = 2 kbytes, kernel heap = 4 kbytes, threads heap = 24 kbytes  => Total = 32 kbytes

## Default system requirements
- Free flash size: 32 kbytes
- Free SRAM size: kernel variables = 2 kbytes, kernel stack = 2 kbytes, kernel heap = 4 kbytes, threads heap = 32 kbytes  => Total = 40 kbytes

# Test information
OS has been tested with follow MCUs:
- STM32H745ZIT6 dual core at NUCLEO-H745ZI board (two separeted FOS at M7 and M4 cores);
- STM32H743ZIT6 at NUCLEO-H743ZI board;
- STM32F722RET6 at custom board;
- STM32F401CCU6 at BlackPill board;
