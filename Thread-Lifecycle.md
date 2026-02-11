```mermaid
graph TD;
   A[FOS__THREAD_NO_INIT] == initialization during creation==> B[FOS__THREAD_INIT];
   B == registration during creation==> C[FOS__THREAD_READY_TO_RUN];
   C == run ==>D[FOS__THREAD_RUN];
   D == termination action ==> E[FOS__THREAD_TERMINATING];
   C == termination action ==> E[FOS__THREAD_TERMINATING];
   E == trminating process ==> F[FOS__THREAD_TERMINATED];
```