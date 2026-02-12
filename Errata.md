# v1.0.2 build 03 06.02.2026 api-1
* Acquiring the counting semaphore by the thread that will be deleating lead to blank release in the case of releasing that semaphore.