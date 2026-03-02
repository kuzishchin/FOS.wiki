```mermaid
graph TD;
   A[USER_FOS_MainLoopProc Entry] ==> B[Garbage collection];
   B ==> C[Heap checking];
   C ==> D[Terminating thread procedure];
   D ==> E[Kernel stack debug];
   E ==> F[Handle states of all the threads];
   F ==> G[Handle states of all the semaphores];
   G ==> H[Thread scheduler];
   H ==> I[Context switch to user thread] ==> M[Uset thread];
   M ==> J[Context switch to kernel mode by timer or API];
   J ==> K[USER_FOS_MainLoopProc Exit]
```

