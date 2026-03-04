# Greneral information
## Compiller memory
- There are two compiller allocation part: compiller stack which is pointed hardware main stack pointer (MSP), compiller heap.
- The compiller stack of the ISQ routine which is pointed hardware main stack pointer (MSP)
- The compiller heap is not used by OS.
## Dynamic system and user memory
- There are three arrays for dynamic system and user memory organization: kernel stack, kernel heap and threads heap.
- The kernel stack contains the stack of the main loop which is pointed hardware program stack pointer (PSP) after its activation.
- The kernel heap contains all dynamically allocated operating system objects.
- The threads heap contains memory region of each thread and buffers of file writer objects. The thread memory region contains the thread\`s stack and the thread\`s local heap.
