# v1.0.8 build 16 22.09.2026 api-1.1.1

# v1.0.7 build 14 08.06.2026 api-1.1
* There may be an error with function ERROR_PLEASE_IMPLEMENT_THE_CALLBACK(); see Hot fix from 19.08.2026 [here](https://github.com/kuzishchin/FOS/wiki/Hotfixes)

# v1.0.6 build 08 28.04.2026 api-1
* There may be an error with function ERROR_PLEASE_IMPLEMENT_THE_CALLBACK(); see Hot fix from 19.08.2026 [here](https://github.com/kuzishchin/FOS/wiki/Hotfixes)

# v1.0.5 build 07 03.04.2026 api-1
* It is impossible to set user descriptor when call `API_FOS_ErrorSet` manually. 
* There is might be leakof memory while unsuccessful creating queue32.
* There may be an error with function ERROR_PLEASE_IMPLEMENT_THE_CALLBACK(); see Hot fix from 19.08.2026 [here](https://github.com/kuzishchin/FOS/wiki/Hotfixes)

# v1.0.4 build 03 18.03.2026 api-1
* It is impossible to create queue32 with user descriptor above 255.
* It is impossible to set user descriptor when call `API_FOS_ErrorSet` manually. 
* There is might be leakof memory while unsuccessful creating queue32.
* There may be an error with function ERROR_PLEASE_IMPLEMENT_THE_CALLBACK(); see Hot fix from 19.08.2026 [here](https://github.com/kuzishchin/FOS/wiki/Hotfixes)

# v1.0.3 build 02 03.03.2026 api-1
* Method IsThreadAlive always returns OK on static allocated threads.
* It is impossible to create queue32 with user descriptor above 255.
* It is impossible to set user descriptor when call `API_FOS_ErrorSet` manually. 
* There is might be leakof memory while unsuccessful creating queue32.

# v1.0.2 build 03 06.02.2026 api-1
* Acquiring the counting semaphore by the thread that will be deleating lead to blank release in the case of releasing that semaphore.
* Acquiring the binary semaphore by the thread that will be deleating lead to blank release in the case of releasing that semaphore.
* Method IsThreadAlive always returns OK on static allocated threads.
* It is impossible to create queue32 with user descriptor above 255.
* It is impossible to set user descriptor when call `API_FOS_ErrorSet` manually. 
* There is might be leakof memory while unsuccessful creating queue32.

# v0.14 build 04.04.2024
* Not work with optimization at GCC compiller
* Acquiring the binary semaphore by the thread that will be deleating lead to blank release in the case of releasing that semaphore.
* Method IsThreadAlive always returns OK on static allocated threads.
* It is impossible to set user descriptor when call `API_FOS_ErrorSet` manually. 

# v0.13 build 18.03.2024
* Not work with optimization at GCC compiller
* Acquiring the binary semaphore by the thread that will be deleating lead to blank release in the case of releasing that semaphore.
* It is impossible to set user descriptor when call `API_FOS_ErrorSet` manually. 