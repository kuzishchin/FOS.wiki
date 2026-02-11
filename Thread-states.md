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