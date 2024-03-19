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