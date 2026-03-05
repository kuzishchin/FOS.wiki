# Greneral information
## Compiler memory
- There are two compiler allocation part: **compiler stack** and **compiler heap**.
- The **compiler stack** of the ISR routine which is pointed hardware main stack pointer (MSP).
- The **compiler heap** is not used by OS.
## Dynamic system and user memory
- There are three arrays for dynamic system and user memory organization: **kernel stack**, **kernel heap** and **threads heap**.
- The **kernel stack** contains the stack of the main loop which is pointed hardware program stack pointer (PSP) after its activation.
- The **kernel heap** contains all dynamically allocated operating system objects.
- The **threads heap** contains **thread local memory** of each thread and **buffers of file writer objects**. The **thread local memory** contains the **thread\`s local stack** and the **thread\`s local heap**.
## Thread local memory
- The **thread\`s local stack** contains the OS thread stack.
- The **thread\`s local heap** contains all variables dynamically allocated from the thread via API. (This feature is awaiting and now not allowed).

# Memory using
- The **compiler stack** should be large enough for all ISR routine. The size of **4 kbytes** is good choice for using many IRQ procedures. It is adjusted up in the compiler setups.
- The **kernel stack** should be large enough for all main loop function. The size of **2 kbytes** is good choice for any cases. It is adjusted up in the OS setups [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h).
- The **kernel heap** stores all the dynamically allocated OS such a semaphore, thread, file writer and atc. The size is **4 kbytes** is good for start value which can be adjusted as needed farter. It is adjusted up in the OS setups [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h).
- The **threads heap** stores **thread local memory** (local thread heap and local thread stack) and buffer for file writers. The size is 32 kbytes is good for start value which can be adjusted as needed farter. It is adjusted up in the OS setups [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h).

# Thread memory region
- Local thread stack contains the OS thread stack. It`s size is 1 kbite by default. Default value can be adjusted in the OS setups [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h). It is possible redefine the stack size while creatin user thread via API.
- Local thread heap contains all variables dynamically allocated from the thread via API. (This feature is awaiting and now not allowed).