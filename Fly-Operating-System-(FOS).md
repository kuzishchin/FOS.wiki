### General Information
Fly Operating System (FOS) is a Real Time Operating System (RTOS) for Arm based MCU-controlled robotic systems. Current version features support for ARM Cortex-M4 and Cortex-M7 cores.

### OS features:
- FOS uses hardware PSP for core stack and threads stack;
- To switch context to thread it is needed to call OS function in Main loop;
- If thread yeld, contect swithes to Main loop again, so there is no any Main loop lock;
- It is easy to include FOS into large and difficult project without drastically changing in it;