```mermaid
graph TD;
   V[Creation thread via API] == allocate memory for thread stack, heap and object ==> A
   A[FOS__THREAD_NO_INIT] == initialization during creation ==> B[FOS__THREAD_INIT];
   B == registration during creation ==> C[FOS__THREAD_READY_TO_RUN];
   C == run via API ==>D[FOS__THREAD_RUN];
   D == termination action ==> E[FOS__THREAD_TERMINATING];
   C == termination action ==> E[FOS__THREAD_TERMINATING];
   E == trminating process: join process activated, unlink ==> F[FOS__THREAD_TERMINATED];
   F ==> H{is thread static?} ==> G[Yes];
   G == deleate thread stack, heap and object ==> I[DELEATED]
   H ==> J[No] ==> K[NOT DELEATED]
```
- After creating of the thread by API it`s mode is FOS__THREAD_READY_TO_RUN.
- Created thread can be run by API and it`s mode changes to the FOS__THREAD_RUN.
- Threads can be terminated by API or if they leave its main function.
- Threads with dynamic allocation will be deleted from heap after terminating, while one with static allocation does`t.