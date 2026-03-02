```mermaid
graph TD;
   A[FOS__THREAD_SUSPEND] --run via API--> B[FOS__THREAD_READY];
   B == picked by sheduler ==> C[FOS__THREAD_RUNNING];
   C == context switching event ==> B;
   B -- terminating event --> A;
   C -- terminating event --> A;
   C == blocking event ==> D[FOS__THREAD_BLOCKED];
   D == releasing event ==> B;
   D -- terminating event --> A;
```
- Thread has FOS_THREAD_SUSPEND state only if it`s mode is not FOS_THREAD_RUN.
- Thread has FOS__THREAD_READY or FOS__THREAD_RUNNING or FOS__THREAD_BLOCKED states only if it`s mode is FOS_THREAD_RUN.
- Only one thread can has FOS__THREAD_RUNNING state. This thread is performed at the MCU core that time.
- All threads with FOS _THREAD_READY states are waiting for its turn at the scheduler.
- All threads with FOS _THREAD_BLOCKED states are waiting for its unblocking events.