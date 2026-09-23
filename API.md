# 1. Run API
### 1.1 RUN_FOS_ACTIVATE_PSP_MACRO
- **RUN_FOS_ACTIVATE_PSP_MACRO**
- This is a macros that activate the hardware program stack (PSP)
- It must be called in the very beginning of the 'main'
- This macros prepears the hardware program stack and activate it
- After that the MCU works with two hardware stack pointers (MSP - main stack pointer) for ISR and (PSP - program stack poiner) for main loop
- See [OS workflow](https://github.com/kuzishchin/FOS/wiki/OS-workflow)
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v0.10
### 1.2 RUN_FOS_InitAndRun
- **void RUN_FOS_InitAndRun()**
- Initialization and kernel start
- It should be called before entering the main loop and after all other initialization procedures
- This function prepeare OS kernel and start it
- See [OS workflow](https://github.com/kuzishchin/FOS/wiki/OS-workflow)
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v0.10
### 1.3 RUN_FOS_MainLoopProc
- **void RUN_FOS_MainLoopProc()**
- Main loop handler
- It should be called in the begin of the main loop
- This function runs OS routine and then goes context switch to user thread. See [OS routine](https://github.com/kuzishchin/FOS/wiki/OS-routine)
- After processing this function MCU goes to user thread
- See [OS workflow](https://github.com/kuzishchin/FOS/wiki/OS-workflow)
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v0.10
### 1.4 RUN_FOS_TimHandler
- **void RUN_FOS_TimHandler()**
- Main timer handler
- Place to the main timer interrupt handler
- This function runs contect switch back to the kernel mode. See [OS routine](https://github.com/kuzishchin/FOS/wiki/OS-routine)
- See [OS workflow](https://github.com/kuzishchin/FOS/wiki/OS-workflow)
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v0.10
### 1.5 USER_FOS_InitAndRun
- **void USER_FOS_InitAndRun()**
- User defined initialization function
- User can redefine in a suitable locatio
- This function called automaticaly via weak mechanism
- See [OS workflow](https://github.com/kuzishchin/FOS/wiki/OS-workflow)
- weak function defined in the [Run/fos_run.c](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.c)
- Actual from v0.10
#  2. Threads API
## 2.1 Threads management API
### 2.1.1 API_FOS_CreateThread
- **user_desc_t API_FOS_CreateThread(fos_thread_user_init_t \*user_init)**
- Create a new thread
- Thread-safe, call from the thread or from the main loop
- **user_init** - pointer to the settings for created thread
```
// user defined thread initialization
typedef struct
{
	char            *name_ptr;              // pointer to the name of the thread
	user_thread_ep_t    user_thread_ep;     // thread entry point
	user_thread_ep_wa_t user_thread_ep_wa;  // thread entry point with arguments
	uint32_t         stack_size;            // thread stack size
	uint32_t         heap_size;             // thread heap size
	uint8_t          priority;              // thread priority (0 - the highest, 1 - lower than 0, etc.)
	fos_thr_alloc_t  alloc_type;            // thread allocation type

	void            *smem_cb;               // pointer to a memory for the control block object
	uint32_t         smem_cb_size;          // size of provided memory for control block
	void            *smem_thr;              // pointer to a memory for the stack and heap memory
	uint32_t         smem_thr_size;         // size of a memory for the stack and heap

} fos_thread_user_init_t;
```
- **Returns** the user descriptor of created thread or 'FOS_WRONG_USER_DESC' in case of an error
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 2.1.2 API_FOS_CreateThreadDef
- **user_desc_t API_FOS_CreateThreadDef(char\* name_ptr, user_thread_ep_t ep, uint8_t priority)**
- Create a new thread with default heap, stack settings and auto allocation
- Thread-safe, call from the thread or from the main loop
- **name_ptr** - pointer to the name of the thread
- **ep**       - user thread entry point
- **priority** - priority of the thread (0 - the highest, 1 - lower than 0, etc.)
- **Returns** the user descriptor of created thread or 'FOS_WRONG_USER_DESC' in case of an error
- See def heap and stack size in [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h)
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 2.1.3 API_FOS_CreateThreadDyn
- **user_desc_t API_FOS_CreateThreadDyn(char\* name_ptr, user_thread_ep_t ep, uint8_t priority)**
- Create a new thread with default heap, stack settings and dynamic allocation
- Thread-safe, call from the thread or from the main loop
- **name_ptr** - pointer to the name of the thread
- **ep**       - user thread entry point
- **priority** - priority of the thread (0 - the highest, 1 - lower than 0, etc.)
- **Returns** the user descriptor of created thread or 'FOS_WRONG_USER_DESC' in case of an error
- See def heap and stack size in fos_conf.h
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.14
### 2.1.4 API_FOS_RunDesc
- **fos_ret_t API_FOS_RunDesc(user_desc_t desc)**
- Start the thread with descriptor
- Thread-safe, call from the thread or from the main loop
- **desc** - user descriptor of the started thread
- **Returns** execution status
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 2.1.5 API_FOS_Terminate
- **fos_ret_t API_FOS_Terminate(uint8_t terminate_code)**
- Terminate the current thread. MCU returns to kernel mode.
- Thread-safe, call from the thread intended for termination
- **terminate_code** - termination code, describes the termination result (0 - successful termination, >0 - user defined any error code)
- **Returns** execution status
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 2.1.6 API_FOS_TerminateDesc
- **fos_ret_t API_FOS_TerminateDesc(user_desc_t desc, uint8_t terminate_code)**
- Terminate the thread with the specified descriptor. MCU returns to kernel mode.
- Thread-safe, call from the thread intended for termination
- **desc** - descriptor of the thread being terminated
- **terminate_code** - termination code, describes the termination result (0 - successful termination, >0 - user defined any error code)
- **Returns** execution status
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 2.1.7 API_FOS_IsThreadAlive
- **fos_ret_t API_FOS_IsThreadAlive(user_desc_t desc)**
- This method check if the thread is alive
- Thread-safe, call from the thread or from the main loop
- **desc** - descriptor of the checked thread
- **Returns** thread status
- FOS__OK - is alive
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.14
### 2.1.8a API_FOS_Join (DEPRECATED)
- **fos_ret_t API_FOS_Join(user_desc_t desc)**
- Blocking current thread till desc thread is terminated. MCU returns to kernel mode.
- Thread-safe, call from the thread
- **desc** - descriptor to the being terminated thread
- **Returns** execution status
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.14
- Deprecated from v1.0.7: arguments are changed
### 2.1.8b API_FOS_Join 
- **fos_ret_t API_FOS_Join(user_desc_t desc, uint32_t timeout_ms)**
- Blocking current thread till desc thread is terminated. MCU returns to kernel mode.
- Thread-safe, call from the thread
- **desc** - descriptor to the being terminated thread
- **timeout_ms** - timeout in ms
- **Returns** execution status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.7
### 2.1.9 API_FOS_RunDescWithArg
- **fos_ret_t API_FOS_RunDescWithArg(user_desc_t desc, uint8_t\* arg_ptr, uint32_t arg_len)**
- Start the thread with descriptor and with the argument
- Argument transfers to the thread via its local heap (via copy)
- Thread-safe, call from the thread or from the main loop
- **desc** - user descriptor of the started thread
- **arg_ptr** - pointer to argument which send to the thread via local heap
- **arg_len** - length of the argument
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.1.10 API_FOS_GetThreadArgPtr
- **uint8_t\* API_FOS_GetThreadArgPtr()**
- Get the argument in the thread
- Returns pointer to the argument witch has been transferred via **API_FOS_RunDescWithArg**
- Returned pointer witch points to the memory in the local thread heap
- Thread-safe, call from the thread where argument is needed
- **Returns** pointer to the argument
- Returns NULL if there is no argument
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.1.11 API_FOS_GetThreadArgLen
- **uint32_t API_FOS_GetThreadArgLen()**
- Get the argument length in the thread
- Returns length of the argument witch has been transferred via **API_FOS_RunDescWithArg**
- Returned length of the memory in the local thread heap witch contains the argument
- Thread-safe, call from the thread where argument is needed
- **Returns** length of the argument
- Returns 0 if there is no argument
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.1.12 API_FOS_CreateAndRunPeriodicallyThread
- **fos_ret_t API_FOS_CreateAndRunPeriodicallyThread(char\* name_ptr, user_thread_ep_t poll_func, uint8_t priority, uint32_t period_ms, uint32_t cnt, uint32_t start_delay_ms, user_desc_t \*desc)**
- Create periodically run thread
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts (it can lead to unpredictable behavior)
- **name_ptr**  - name of the thread
- **poll_func**- pointer to the polling function
- **priority**  - priority of the thread
- **period_ms** - poll period in ms, it considers the function code time (period is not dependent from code time)
- **cnt**       - poll counter (if 0, counter is disabled)
- **start_delay_ms** - delay before start in ms
- **desc**      - pointer to save user descriptor (if NULL is not used)
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.1.13 API_FOS_CreateThreadDefA
- **user_desc_t API_FOS_CreateThreadDefA(char\* name_ptr, user_thread_ep_wa_t ep_wa, uint8_t priority)**
- Create a new thread with default heap, stack settings, auto allocation and arguments
- Thread-safe, call from the thread or from the main loop
- **name_ptr** - pointer to the name of the thread
- **ep_wa**       - entry point at the function with arguments
- **priority** - priority of the thread (0 - the highest, 1 - lower than 0, etc.)
- **Returns** the user descriptor of created thread or 'FOS_WRONG_USER_DESC' in case of an error
- See def heap and stack size in [fos_conf.h](https://github.com/kuzishchin/FOS/blob/main/src/fos_conf.h)
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.6
### 2.1.14 API_FOS_CreateThreadDynA
- **user_desc_t API_FOS_CreateThreadDynA(char\* name_ptr, user_thread_ep_wa_t ep_wa, uint8_t priority)**
- Create a new thread with default heap, stack settings, dynamic allocation and arguments
- Thread-safe, call from the thread or from the main loop
- **name_ptr** - pointer to the name of the thread
- **ep_wa**       - entry point at the function with arguments
- **priority** - priority of the thread (0 - the highest, 1 - lower than 0, etc.)
- **Returns** the user descriptor of created thread or 'FOS_WRONG_USER_DESC' in case of an error
- See def heap and stack size in fos_conf.h
- See [Thread lifecycle](https://github.com/kuzishchin/FOS/wiki/Thread-lifecycle)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.6
## 2.2 Time management API
### 2.2.1a API_FOS_Yield (DEPRECATED)
- **void API_FOS_Yield()**
- Yield to another process. MCU returns to kernel mode.
- Thread-safe, call from the process that yields to another one
- See [Thread states](https://github.com/kuzishchin/FOS/wiki/Thread-states)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
- Deprecated from v1.0.7: ret code is added
### 2.2.1b API_FOS_Yield
- **fos_ret_t API_FOS_Yield()**
- Yield to another process. MCU returns to kernel mode.
- Thread-safe, call from the process that yields to another one
- **Returns** execution status
- See [Thread states](https://github.com/kuzishchin/FOS/wiki/Thread-states)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 2.2.2 API_FOS_Sleep
- **fos_ret_t API_FOS_Sleep(uint32_t time)**
- Send current process to sleep. MCU returns to kernel mode.
- Thread-safe, call from the thread that is sent to sleep
- **time** - sleep timeout in milliseconds, if 'FOS_INF_TIME' - infinite, no timeout
- **Returns** execution status
- See [Thread states](https://github.com/kuzishchin/FOS/wiki/Thread-states)
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
## 2.3 Memory management API
### 2.3.1 API_FOS_Alloc
- **void\* API_FOS_Alloc(uint32_t size_bytes)**
- Allocate memory in the local thread heap
- Thread-safe, call from the thread where it is needed to allocate memory
- **size_bytes** - memory length to allocate
- **Returns** pointer to allocated memory
- Returns NULL if an error is occured
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.3.2 API_FOS_Free
- **fos_ret_t API_FOS_Free(void\* ptr)**
- Free memory in the local thread heap
- Thread-safe, call from the thread where it is needed to release memory
- **ptr** - pointer to the memory to release
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
## 2.4 Thread notification API
### 2.4.1 API_FOS_SentNoteToThread
- **fos_ret_t API_FOS_SentNoteToThread(user_desc_t desc, fos_note_type_t type, uint32_t note)**
- Sent the note to the thread by user descriptor
- Thread-safe, call from the thread or from the main loop
- **desc** - user descriptor of the thread
- **type** - note type
- **note** - 32 flags in uint32_t to send to the thread
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
- Function has been changed at v1.0.7: the possibility calling from ISR is added
### 2.4.2 API_FOS_SentNoteToThreadFromISR (DEPRECATED)
- **fos_ret_t API_FOS_SentNoteToThreadFromISR(user_desc_t desc, fos_note_type_t type, uint32_t note)**
- Sent the note to the thread by user descriptor from ISR
- Call from interrupts only (call outside the interrupt has some limitations)
- **desc** - user descriptor of the thread
- **type** - note type
- **note** - 32 flags in uint32_t to send to the thread
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
- Deprecated from v1.0.7: function is replaced by API_FOS_SentNoteToThread
### 2.4.3 API_FOS_GetThreadNotePtr
- **fos_thr_note_t\* API_FOS_GetThreadNotePtr()**
- Get thread note pointer
- Thread-safe, call from the thread where it is needed to get the note pointer
- **Returns** note pointer that contains the flag massages
- Each thread has one mailbox for the note
- To get the pointer one must call this function in the corresponding thread
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.4.4 API_FOS_ProcSysNote
- **uint32_t API_FOS_ProcSysNote(fos_thr_note_t\* p)**
- To proceed system note place this function in while loop conditions of the thread
- Thread-safe, call from the thread where it is needed to proceed system note
- **p** - pointer to the thread note
- **Returns** 1 if there is no quit system message, otherwise 0
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.4.5 API_FOS_GetAndResetUserNote
- **uint32_t API_FOS_GetAndResetUserNote(fos_thr_note_t\* p)**
- Get user flag note as uint32_t
- Thread-safe, call from the thread where it is needed to get user note
- Returns note as uint32_t
- This function automatically reset all user flags
- **p** - pointer to the thread note
- **Returns** flag note
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 2.4.6 API_FOS_Wait
- **fos_ret_t API_FOS_Wait(uint32_t time)**
- Send current process to sleep until the note will come
- Thread-safe, call from the thread where it is needed to wait the note
-  **time** - wait timeout in milliseconds, if 'FOS_INF_TIME' - infinite, no timeout
- **Returns** - note status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.6
### 2.4.7 API_FOS_GetWaitingStatus
- **uint8_t API_FOS_GetWaitingStatus(fos_thr_note_t\* p)**
-  Get wait status
- Thread-safe, call from the thread where it is needed to know the note status
- The note status clears automatically when API_FOS_Wait is called
- The note status is set if there is any note (status yells the type of note)
- In the case of timeout the status is 0
- So it is possible to differ timeout while API_FOS_Wait
- **p** - pointer to the thread note
- **Returns** - note status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.6
## 2.5 Thread priority API
### 2.5.1 API_FOS_GetThreadPriority
- **uint8_t API_FOS_GetThreadPriority(user_desc_t ud)**
- Get thread priority
- Thread-safe, call from the thread or from the main loop
- **ud** - user descriptor of the thread which priority is returned
- **Returns** the thread priority
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.8
### 2.5.2 API_FOS_SetThreadPriority
- **fos_ret_t API_FOS_SetThreadPriority(user_desc_t ud, uint8_t priority)**
- Set thread priority
- Thread-safe, call from the thread or from the main loop
- **ud** - user descriptor of the thread which priority is set
- **priority** - priority is to set
- **Returns** execution status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.8
### 2.5.3 API_FOS_ResetThreadPriority
- **fos_ret_t API_FOS_ResetThreadPriority(user_desc_t ud)**
- Reset thread priority to the value set while created the thread
- Thread-safe, call from the thread or from the main loop
- **ud** - user descriptor of the thread which priority is reset
- **Returns** execution status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.8
# 3. Sync API
## 3.1 Binary semaphores API
### 3.1.1a API_FOS_CreateSemBinary
- **user_desc_t API_FOS_CreateSemBinary(fos_semb_state_t init_state)**
- Create a binary semaphore
- Thread-safe, call from the thread or from the main loop
- **init_state** - initial state of the semaphore
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 3.1.1b API_FOS_CreateSemBinaryExt
- **user_desc_t API_FOS_CreateSemBinaryExt(fos_semb_state_t init_state, fos_sem_attr_t\* attr)**
- Create a binary semaphore (extended)
- Thread-safe, call from the thread or from the main loop
- **init_state** - initial state of the semaphore
- **attr** - pointer to the attributes (if NULL, then no attributes is applied)
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.8
### 3.1.2 API_FOS_SemBinarySetTimeout (DEPRECATED)
- **fos_ret_t API_FOS_SemBinarySetTimeout(user_desc_t semb, uint32_t timeout_ms)**
- Set binary semaphore timeout in ms
- Thread-safe, call from the thread or from the main loop
- **semb**       - a binaty semaphore
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Deprecated from v1.0.7: timeout of the semaphore is not global now
### 3.1.3 API_FOS_DeleteSemBinary
- **fos_ret_t API_FOS_DeleteSemBinary(user_desc_t semb)**
- Delete a binary semaphore
- Thread-safe, call from the thread or from the main loop
- **semb** - a binary semaphore to be deleted
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.14
### 3.1.4a API_FOS_SemBinaryTake (DEPRECATED)
- **fos_ret_t API_FOS_SemBinaryTake(user_desc_t semb)**
- Acquire binary semaphore
- Thread-safe, call from the thread that is acquiring semaphore
- Do not call from outside the threads
- **semb** - binary semaphore user descriptor
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
- Deprecated from v1.0.7: arguments are changed
### 3.1.4b API_FOS_SemBinaryTake
- **fos_ret_t API_FOS_SemBinaryTake(user_desc_t semb, uint32_t timeout_ms)**
- Acquire binary semaphore
- Thread-safe, call from the thread, from the main loop and the ISR (main loop and ISR only in no blocking mode)
- **semb** - binary semaphore user descriptor
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 3.1.5 API_FOS_SemBinaryGive
- **fos_ret_t API_FOS_SemBinaryGive(user_desc_t semb)**
- Release binary semaphore
- Thread-safe, call from the thread, from the main loop and the ISR
- **semb** - binary semaphore user descriptor
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
- Function has been changed at v1.0.7: the possibility calling from ISR is added
### 3.1.6 API_FOS_SemBinaryGiveFromISR (DEPRECATED)
- **fos_ret_t API_FOS_SemBinaryGiveFromISR(user_desc_t semb)**
- Release binary semaphore for ISR
- Call from interrupts only
- **semb** - binary semaphore user descriptor
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Deprecated from v1.0.7: replaced by API_FOS_SemBinaryGive
## 3.2 Counting semaphores API
### 3.2.1a API_FOS_CreateSemCnt
- **user_desc_t API_FOS_CreateSemCnt(uint32_t max_cnt, uint32_t init_cnt)**
- Create a counting semaphore
- Thread-safe, call from the thread or from the main loop
- **max_cnt**  - max count
- **init_cnt** - initial state of the semaphore (if init_cnt > max_cnt Then init_cnt = max_cnt)
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
### 3.2.1b API_FOS_CreateSemCntExt
- **user_desc_t API_FOS_CreateSemCntExt(uint32_t max_cnt, uint32_t init_cnt, fos_sem_attr_t\* attr)**
- Create a counting semaphore (extended)
- Thread-safe, call from the thread or from the main loop
- **max_cnt**  - max count
- **init_cnt** - initial state of the semaphore (if init_cnt > max_cnt Then init_cnt = max_cnt)
- **attr**     - pointer to the attributes (if NULL, then no attributes is applied)
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.8
### 3.2.2 API_FOS_SemCntSetTimeout (DEPRECATED)
- **fos_ret_t API_FOS_SemCntSetTimeout(user_desc_t semc, uint32_t timeout_ms)**
- Set counting semaphore timeout in ms
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts
- **semc**       - a semaphore
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2_build_03
- Deprecated from v1.0.7: timeout of the semaphore is not global now
### 3.2.3 API_FOS_DeleteSemCnt
- **fos_ret_t API_FOS_DeleteSemCnt(user_desc_t semc)**
- Delete a counting semaphore
- Thread-safe, call from the thread or from the main loop
- **semc** - a semaphore to be deleted
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
### 3.2.4a API_FOS_SemCntTake (DEPRECTAED)
- **fos_ret_t API_FOS_SemCntTake(user_desc_t semc)**
- Acquire counting semaphore
- Thread-safe, call from the thread that is acquiring semaphore
- Do not call from outside the threads
- **semc** - binary semaphore user descriptor
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Deprecated from v1.0.7: arguments are changed
### 3.2.4b API_FOS_SemCntTake
- **fos_ret_t API_FOS_SemCntTake(user_desc_t semc, uint32_t timeout_ms)**
- Acquire counting semaphore
- Thread-safe, call from the thread that is acquiring semaphore
- **semc** - binary semaphore user descriptor
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 3.2.5a API_FOS_SemCntGive
- **fos_ret_t API_FOS_SemCntGive(user_desc_t semc)**
- Release counting semaphore
- Thread-safe, call from the thread, from the main loop and the ISR
- **semc** - binary semaphore user descriptor
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Function has been changed at v1.0.7: the possibility calling from ISR is added
### 3.2.5b API_FOS_SemCntBMGive
- **fos_ret_t API_FOS_SemCntBMGive(user_desc_t semc, uint32_t timeout_ms)**
- Release counting semaphore in blocking mode
- Thread-safe, call from the thread, from the main loop and the ISR
- **semc** - binary semaphore user descriptor
- **timeout_ms** - timeout in milliseconds, if 'FOS_INF_TIME' - infinite, no timeout, if '0' - no blocking mode
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.8
### 3.2.6 API_FOS_SemCntGiveFromISR (DEPRECATED)
- **fos_ret_t API_FOS_SemCntGiveFromISR(user_desc_t semc)**
- Release binary semaphore for ISR
- Call from interrupts only
- **semc** - binary semaphore user descriptor
- **Returns** execution status
- FOS__FAIL - if semc is wrong
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Deprecated from v1.0.7: replaced by API_FOS_SemCntGive
## 3.3 Mutex API
### 3.3.1a API_FOS_CreateMutex (DEPRECATED)
- **user_desc_t API_FOS_CreateMutex(uint32_t timeout_ms)**
- Create a simple mutex
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts (it can lead to unpredictable behavior)
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
- Deprecated from v1.0.7: arguments are changed
### 3.3.1b API_FOS_CreateMutex
- **user_desc_t API_FOS_CreateMutex(fos_mutex_attr_t \*attr)**
- Create a simple mutex
- Thread-safe, call from the thread or from the main loop
- **attr**       - attributes pointer (if NULL then default parameters are used)
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 3.3.2 API_FOS_DeleteMutex
- **fos_ret_t API_FOS_DeleteMutex(user_desc_t mutex)**
- Delete a mutex
- Thread-safe, call from the thread or from the main loop
- **mutex** - the mutex to be deleted
- Returns execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 3.3.3a API_FOS_MutexTake (DEPRECATED)
- **fos_ret_t API_FOS_MutexTake(user_desc_t mutex)**
- Acquire mutex
- Thread-safe, call from the thread that is acquiring mutex
- **mutex** - user descriptor of the mutex
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
- Deprecated from v1.0.7: arguments are changed
### 3.3.3b API_FOS_MutexTake
- **fos_ret_t API_FOS_MutexTake(user_desc_t mutex, uint32_t timeout_ms)**
- Acquire mutex
- Thread-safe, call from the thread that is acquiring mutex
- **mutex** - user descriptor of the mutex
- **timeout_ms** - timeout in milliseconds, if 'FOS_INF_TIME' - infinite, no timeout, if '0' is forbidden
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 3.3.4 API_FOS_MutexGive
- **fos_ret_t API_FOS_MutexGive(user_desc_t mutex)**
- Release mutex
- Thread-safe, call from the thread or from the main loop
- **mutex** - user descriptor of the mutex
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
## 3.4 Critical sections
### 3.4.1 API_FOS_EnterCritical
- **uint32_t API_FOS_EnterCritical()**
- Enter the critical section
- Saves and return current interrupt state and then disable it
- Use with careful
- One must use the critical section only for short time operation. Not longer than 10 us.
- For long time operation use the mutex.
- Do not use any API function except ISR API function into the critical section.
- It is allowed to use critical section recurrently
- It is allowed to use critical section into ISR
- Enters count must be equal leave counts!!!
- Return interrupt state
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
### 3.4.2 API_FOS_LeaveCritical
- **void API_FOS_LeaveCritical(uint32_t x)**
- Leave the critical section
- Restore the interrupt state
- x - state to restore
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.5
# 4. Data transfer API
## 4.1 Queue32
### 4.1.1a API_FOS_CreateQueue32 (DEPRECATED)
- **user_desc_t API_FOS_CreateQueue32(uint16_t size, fos_queue_mode_t mode, uint32_t timeout_ms)**
- Create a queue32 for uint32_t data
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts
- **size**       - max data count in uint32_t pithes
- **mode**       - queue mode
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Deprecated from v1.0.7: arguments are changed
### 4.1.1b API_FOS_CreateQueue32
- **user_desc_t API_FOS_CreateQueue32(uint16_t size, fos_queue_attr_t \*attr)**
- Create a queue32 for uint32_t data
- Thread-safe, call from the thread or from the main loop
- **attr**       - attributes pointer (if NULL then default parameters are used)
- **Returns** the user descriptor of created object or 'FOS_WRONG_USER_DESC' in case of an error
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 4.1.2 API_FOS_DeleteQueue32
- **fos_ret_t API_FOS_DeleteQueue32(user_desc_t que)**
- Delete a queue32 for uint32_t data
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts
- **que** - a queue32 to be deleted
- **Returns** execution status
- FOS__FAIL - if que is wrong or error while deleting is occurred
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
### 4.1.3a API_FOS_Queue32ReadData (DEPRECATED)
- **fos_ret_t API_FOS_Queue32ReadData(user_desc_t que, uint32_t\* data_ptr, fos_queue_sw_t blocking_mode_sw)**
- Read data from a queue32 for uint32_t data
- Thread-safe, call from the thread or from the main loop
- **que**      - a queue32
- **data_ptr** - pointer for read data
- **blocking_mode_sw** - poll or block switch, blocking mode works only in the thread and queue mode is FOS_QUEUE_MODE__POLL_AND_BLOCK
- **Returns** execution status
- FOS__FAIL - if no data is read from the queue
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2_build_03
- Deprecated from v1.0.7: arguments are changed
### 4.1.3b API_FOS_Queue32ReadData
- **fos_ret_t API_FOS_Queue32ReadData(user_desc_t que, uint32_t\* data_ptr, uint32_t timeout_ms)**
- Read data from a queue32 for uint32_t data
- Thread-safe, call from the thread, from the main loop and the ISR (main loop and ISR only in no blocking mode)
- **que**      - a queue32
- **data_ptr** - pointer for read data
- **timeout_ms** - timeout in ms, to disable set into 0 or FOS_INF_TIME
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.7
### 4.1.4a API_FOS_Queue32WriteData
- **fos_ret_t API_FOS_Queue32WriteData(user_desc_t que, uint32_t data)**
- Write data to a queue32 for uint32_t data
- Thread-safe, call from the thread, from the main loop and the ISR
- **que** - a queue32
- **data** - data do write in the queue
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Function has been changed at v1.0.7: the possibility calling from ISR is added
### 4.1.4b API_FOS_Queue32WriteDataBM
- **fos_ret_t API_FOS_Queue32WriteDataBM(user_desc_t que, uint32_t data, uint32_t timeout_ms)**
- Block mode write data to a queue32 for uint32_t data
- If the thread try to write into a full queue, it leads to block the thread
- Thread-safe, call from the thread, from the main loop and the ISR
- **que** - a queue32
- **data** - data do write in the queue
- **timeout_ms** - timeout im ms. If equal '0' then no blocking mode, if equal 'FOS_INF_TIME' then no timeout mode
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.8
### 4.1.5 API_FOS_Queue32WriteDataFromISR (DEPRECATED)
- **fos_ret_t API_FOS_Queue32WriteDataFromISR(user_desc_t que, uint32_t data)**
- Write data to a queue32 for uint32_t data from ISR
- Call from interrupts only (call outside the interrupt has some limitations)
- **que** - a queue32
- **data** - data do write in the queue
- **Returns** execution status
- FOS__FAIL - if no data is written to the queue
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v1.0.2
- Deprecated from v1.0.7: replaced by `API_FOS_Queue32WriteData`
# 5. Log API
### 5.1 API_FOS_ErrorSet
- **void API_FOS_ErrorSet(uint32_t err_code, char\* err_string)**
- Detect an error. Protection infinity loop is performed into the API_FOS_ErrorSet function.
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts
- **err_code** - error code
- **err_string** - error descriptive string
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 5.2 API_FOS_LogData
- **fos_ret_t API_FOS_LogData(char \*str, fos_log_type_t type)**
- Log data
- Thread-safe, call from the thread, from the main loop or ISR
- **str**  - string to log
- **type** - type log
- **Returns** execution status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.6
- Function has been changed at v1.0.7: the possibility calling from ISR is added
### 5.3 API_FOS_LogDataFromISR (DEPRECATED)
- **fos_ret_t API_FOS_LogDataFromISR(char \*str, fos_log_type_t type)**
- Log data from ISR
- Call from interrupts only (call outside the interrupt has some limitations)
- **str**  - string to log
- **type** - type log
- **Returns** execution status
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.6
- Deprecated from v1.0.7: replaced by `API_FOS_LogData`
### 5.4 API_FOS_GetLogWriterPtr
- **fwriter_t\* API_FOS_GetLogWriterPtr()**
- Get the file writer pointer
- Returns the file writer pointer in the thread that serves SD card and FS
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.6
### 5.5 API_FOS_GetVersion
- **char\* API_FOS_GetVersion()**
-  Get FOS version
- Defined in the [Run/fos_run.h](https://github.com/kuzishchin/FOS/blob/main/src/Run/fos_run.h)
- Actual from v1.0.6
# 6. File system API
## 6.1 General
### 6.1.1 API_File_Mount
- **file_err_t API_File_Mount(uint8_t dev_num)**
- Mount the file system
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts 
- **dev_num** - mounted device number
- **Returns execution status**
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 6.1.2 API_File_Unmount
- **file_err_t API_File_Unmount(uint8_t dev_num)**
- Unmount the file system
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts
- **dev_num** - unmounted device number
- **Returns** execution status
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
## 6.2 File writer
### 6.2.1 API_File_CreateFWriter
- **fwriter_t\* API_File_CreateFWriter(uint16_t write_buf_len)**
- Create the writer object
- Thread-safe, call from the thread or from the main loop
- Do not call from interrupts
- **write_buf_len** - written buffer size
- **Returns** the pointer to the writer object
- write_buf_len must be equel or less then FOS_FILEWR_MAX_BUF_LEN in fos_conf.h
- Defined in the [API/fos_api.h](https://github.com/kuzishchin/FOS/blob/main/src/API/fos_api.h)
- Actual from v0.10
### 6.2.2 API_FWriter_Open
- **fos_ret_t API_FWriter_Open(fwriter_t \*p, fsys_path_t \*path)**
- Open file
- Call from the owner thread
- **p**    - pointer to the writer object
- **path** - path to the file
- **Returns** execution result
- Defined in the [File/fwriter.h](https://github.com/kuzishchin/FOS/blob/main/src/File/fwriter.h)
- Actual from v0.10
### 6.2.3 API_FWriter_Close
- **fos_ret_t API_FWriter_Close(fwriter_t \*p)**
- Close file
- Call from the owner thread
- **p** - pointer to the writer object
- **Returns** execution result
- Defined in the [File/fwriter.h](https://github.com/kuzishchin/FOS/blob/main/src/File/fwriter.h)
- Actual from v0.10
### 6.2.4 API_FWriter_StartWriteTest
- **fos_ret_t API_FWriter_StartWriteTest(fwriter_t \*p)**
- Begin test writing
- Call from the owner thread
- **p** - pointer to the writer object
- **Returns** execution result
- Defined in the [File/fwriter.h](https://github.com/kuzishchin/FOS/blob/main/src/File/fwriter.h)
- Actual from v0.10
### 6.2.5 API_FWriter_Write
- **fos_ret_t API_FWriter_Write(fwriter_t \*p, uint8_t\* data, uint32_t data_len)**
- Write data
- Thread-safe. Call from any thread, main loop or interrupt
- **p** - pointer to the writer object
- **data** - pointer to the written data
- **data_len** - length of the written data
- **Returns** execution result
- Note: written data is copied in one piece
- Defined in the [File/fwriter.h](https://github.com/kuzishchin/FOS/blob/main/src/File/fwriter.h)
- Actual from v0.10
### 6.2.6 API_FWriter_FSync
- **fos_ret_t API_FWriter_FSync(fwriter_t \*p)**
- Synchronize data
- Call from the owner thread
- **p** - pointer to the writer object
- **Returns** execution result
- Defined in the [File/fwriter.h](https://github.com/kuzishchin/FOS/blob/main/src/File/fwriter.h)
- Actual from v0.10
### 6.2.7 API_FWriter_GetFileState
- **file_state_t API_FWriter_GetFileState(fwriter_t \*p)**
- Receive file state
- **p** - pointer to the writer object
- **Returns** file state
- Defined in the [File/fwriter.h](https://github.com/kuzishchin/FOS/blob/main/src/File/fwriter.h)
- Actual from v0.10


