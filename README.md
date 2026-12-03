# OSP2
Repository for Operating Systems @ Xavier University Project #2. 

WHO:
This project contains the work of Emelia McLeod and Aishani Mukherjee. As partners, we spent a lot of time disucssing and coding in the same room together. This was done in person, and over teams. Steps 1-3 were done fully in person together. Testing was done seperately with much conversation over text about what was being done. Step 5-7 Aishani did a lot of the heavy lifiting. Step 8-10 the same conclusion was reached seperately by both parties and implemented.
The testing was done in this README.md and was done by Aishani.

WHAT: 
The files that were changed include 
1. defs.h
2. proc.c
3. proc.h
4. user.h
5. sysproc.c
6. getpinfo.c
7. hardwork.c
8. Makefile
9. pstat.h
10. usys.pl
11. setstride.c
12. README.md

WHY:
To be honest, we are still asking this ourselves.


TEST CODE:
After running hardwork 5 & , hardwork 10 & and hardwork 20 & for 1 min: 
I got these results:
$ getpinfo
pid: 1, runtime: 38,
 stride length: 1,
 pass: 38,
pid: 2, runtime: 19,
 stride length: 1,
 pass: 19,
pid: 9, runtime: 6,
 stride length: 1,
 pass: 6,
pid: 4, runtime: 244,
 stride length: 5,
 pass: 1196,
pid: 6, runtime: 142,
 stride length: 10,
 pass: 1411,
pid: 8, runtime: 79,
 stride length: 20,
 pass: 1561,
passTotal: 4234


After running for 10 mins:
pid: 1, runtime: 27,
 stride length: 1,
 pass: 27,
pid: 2, runtime: 20,
 stride length: 1,
 pass: 20,
pid: 9, runtime: 6,
 stride length: 1,
 pass: 6,
pid: 4, runtime: 7399,
 stride length: 5,
 pass: 36971,
pid: 6, runtime: 6303,
 stride length: 10,
 pass: 63021,
pid: 8, runtime: 3690,
 stride length: 20,
 pass: 73781,
passTotal: 173824

This scheduler was testing using three versions of the hardwork program with the stride as 5, 10, and 20. We used getpinfo to monitor thier runtime and pass values. In the initial test, the processes had runtimes of 244. 142, and 79. After running for 10 mins, the runtimes increased proportionally to 7399, 6303, and 3690.
These results show that the scheduler are working as expected. The process with stride 5 received the most CPU time, followed by stride 10 and stride 20. This confirms that the processes with lower stride values receive a larger share of CPU time. The pass values also increased according to each process's stride, showing that the processor is looking at priorities properly. 
Side note: I think PID 1 and PID 2 are the init process and the shell itself, which is why their stride lengths do not change.

The setstride.c file shows that an invalid stride value shows -1, whereas a valid one shows 0 with these results:
$setstride 
setstride: 0
setstride: -1