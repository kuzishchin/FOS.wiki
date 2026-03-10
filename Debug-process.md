# Debug of the heap
- Heap is a linked list with CRC node head protection.
- It is possible to debug of using heaps by standard debugging procedure.
- For the kernel heap debugging the variable `kernel_heap.dbg` defined in the [fos_heap.c](https://github.com/kuzishchin/FOS/blob/main/src/Mem/fos_heap.c) should be found via watch viewer.
- For the threads heap debugging the variable `threads_heap.dbg` defined in the [fos_heap.c](https://github.com/kuzishchin/FOS/blob/main/src/Mem/fos_heap.c) should be found via watch viewer.
- The sturucture of the heap is below
```
// heap debug
typedef struct
{
	dmem_heap_dbg_note_t free;   // free parts
	dmem_heap_dbg_note_t alloc;  // allocated parts

	uint32_t heap_size_bytes;    // heap size, bytes
	float    alloc_p;            // allocated space in %
	float    free_p;             // free space in %

	uint16_t addres_err_part;    // addres of the part withc is damage

} dmem_heap_dbg_t;

// heap part debug
typedef struct
{
	uint16_t parts_cnt;           // part counter
	uint32_t min_size_bytes;      // size of the smaller part, byte
	uint32_t max_size_bytes;      // size of the biggest part, byte
	uint32_t all_parts_bytes;     // sizer all of parts, bytes

} dmem_heap_dbg_note_t;
```
- Good point is to adjust heap size to have`alloc_p` is between from 10% to 75%.
- If kernel heap damage is detected, the `API_FOS_ErrorSet` is called with code `FOS_ERROR_KERNEL_HEAP` and string `Wrong CRC in kernel heap`.
- If threads heap damage is detected, the `API_FOS_ErrorSet` is called with code `FOS_ERROR_THREADS_HEAP` and string `Wrong CRC in kernel heap`.
- The addres of the damaged note can be found in the variable `addres_err_part` in the heap debug.
- Protection infinity loop is performed into the `API_FOS_ErrorSet` function.
- Heap checking is performd every free/malloc operation or by timer with period `FOS_HEAP_CHECK_PERIOD_MS` defined in the [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h)

# Debug of the stack
- Kernel stack and thread local stack of all the threads have watermark level.
- All watermarks levels are chacked by timer with period `FOS_STACK_CHECK_PERIOD_MS` defined in the [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h)
- Also here the `FOS_ERROR_STACK_WML` is defined in the [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h)
- If the stack watermark level of any threads becomes above the `FOS_ERROR_STACK_WML` the `API_FOS_ErrorSet` function is performed with code `FOS_ERROR_THREADS_STACK` and string `Thread stack overflow`
- If the kernel stack watermark level becomes above the `FOS_ERROR_STACK_WML` the `API_FOS_ErrorSet` function is performed with code `FOS_ERROR_KERNEL_STACK` and string `Kernel stack overflow`
- The default `FOS_ERROR_STACK_WML` is 80%. While debugging the good point is to decrease the `FOS_ERROR_STACK_WML` till to 40-60% and check if no overflow error is occured. Do not forget before release to return this variable to it`s default value (80%).
- Also it is possible to check the stack watermark levels manually.
- The structure of the stack checking is below
```
// stack debug
typedef struct
{
	uint32_t low_sp;                    // low stack addres
	uint32_t high_sp;                   // upper stack addres
	uint32_t stack_size;                // stack size

	uint32_t stack_watermark;           // stack watermark addres
	uint32_t max_stack_usage_b;         // stack usage in bytes
	float max_stack_usage_p;            // stack usage in %

	uint32_t ts;                        // timestamp

	stack_err_cbk_t stack_err_cbk;      // error callback

} fos_thread_dbg_t;
```
- For the kernel stack debugging the variable `fos.sys_stack_dbg` defined in the [user_fos.c](https://github.com/kuzishchin/FOS/blob/main/src/Kernel/user_fos.c) should be found via watch viewer
- For the thread local stack the variable `fos.var.thread_desc_list[].dbg` defined in the [user_fos.c](https://github.com/kuzishchin/FOS/blob/main/src/Kernel/user_fos.c) should be found via watch viewer

# API_FOS_ErrorSet checking
- If `API_FOS_ErrorSet` is called, the **error code** and **error string** are placed into the error struct and then the protection infinity loop is performed.
- The error structure is below
```
// error description
typedef struct
{
	uint32_t    err_code;             // fos_err_enum or user code
	user_desc_t user_desc;            // user descriptor of the thread where the API_FOS_ErrorSet is called
	char *ext_str_ptr;
	char str[FOS_MAX_STR_ERR_LEN];    // error string

} fos_err_t;

// standard intercepted errors
typedef enum
{
	FOS_ERROR_KERNEL_HEAP = 1,
	FOS_ERROR_THREADS_HEAP,
	FOS_ERROR_THREADS_STACK,
	FOS_ERROR_KERNEL_STACK,

} fos_err_enum;
```
- For the error debug the variable `fos.var.error` defined in the [user_fos.c](https://github.com/kuzishchin/FOS/blob/main/src/Kernel/user_fos.c) should be found via watch viewer.

# Thread active time debug
- For the thread active time debug `fos.sheduler.dbg` defined in the [user_fos.c](https://github.com/kuzishchin/FOS/blob/main/src/Kernel/user_fos.c) should be found via watch viewer.
- The thread active time debug struct is below
```
// sheduler debug
typedef struct
{
	uint32_t thr_active_per_1s[FOS_MAX_THR_CNT];// thread list active time in ms per 1 sec 

	uint32_t iddle_time_ms_per_1s;              // iddle time in ms per 1 sec
	uint32_t all_thr_time_ms_per_1s;            // all active thread time in ms per 1 sec
	uint32_t sys_time_ms_per_1s;                // time in main loop and ISRs in ms per 1 sec

} fos_scheduler_dbg_t;
```