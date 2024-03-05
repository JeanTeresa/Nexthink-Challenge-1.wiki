# Memory and CPU usage
![image](https://github.com/JeanTeresa/Nexthink-Challenge-1/blob/main/Applies%20to%20platform%20Windows.png)

Slower devices usually lack two basic system resources: **main memory** and **CPU processing power**. Monitoring the use of these resources is key to evaluating both the efficiency of individual devices and the impact of device efficiency on employee experience. 

Nexthink Infinity measures memory and processing power according to  **field** and **aggregate** values. The resulting metrics provide insight into the resource consumption of devices and applications across your organization, allowing you to identify those that are particularly resource-hungry. 

### Terms of interest
* Collector
* Engine
* Field
* Object

## Memory usage
The process for reporting memory use is the following:
1. Collector takes samples of how much memory is being used by every running process over a 30-second period. 
1. Collector calculates the average of these samples over a 5-minute interval and sends this average to Engine. In other words, every five minutes, Collector sends Engine the average of 10 samples. 

Nexthink provides the following fields and aggregates to measure memory usage:

TABLE HERE

### Keep in mind.
The following factors may contribute to uncertainty in reported memory use:
* Speed of memory allocation: If a process allocates and frees memory very quickly, Collector may miss some peaks of memory consumption that occur between sampling. However, as memory issues are typically due to sustained high consumption (rather than short-lived allocations), for efficient applications, this uncertainty tends to be negligible. 
* Process creation: Nexthink quantifies memory per process before this data is aggregated into a single execution. In the case where a single binary spawns several identical processes, total memory consumption will be higher than that of the processes in isolation. 

The process creation scenario can be observed when comparing two well-known web browsers: Chrome and Firefox. While Chrome creates a new process for every tab opened in the browser, Firefox uses a single process for all tabs. Therefore, Firefox will typically report a higher average memory usage than Chrome for similar use cases when multiple tabs are open. This is because Chrome reports the memory use per process, before these are aggregated in Engine.

### Related articles:
Optimizing memory use and device performance.

## CPU usage
The process for reporting Device Performance CPU usage is the following:
Collector takes samples of the CPU usage level of all running processes every 30 seconds. This load is measured as a percentage value from 0 to 100.
Every minute, Collector reports both samples to Engine.
In Engine, samples are aggregated into 5-minute periods and 15-minute time buckets
Note: Devices with multiple logistical processors can have a CPU load of more than 100%. For instance, a device with 12 logical processors would have a maximum CPU load capacity of 1200%.


The process for reporting Execution Events CPU time is the following:
Once a process has been created, Collector takes samples every 30 seconds.
Every 5 minutes (once 10 samples have been collected) the data is reported to Engine. 
When a process terminates, data is also reported. 


POTENTIAL IMAGE HERE


Nexthink provides the following fields and aggregates to measure CPU usage and execution events:

TABLE HERE

Note: device total CPU load samples are intended to alert operators to overall high CPU levels in devices, regardless of which processes they are running. 
### Keep in mind:
Unlike memory usage, Collector reports samples to Engine without averaging the values first. This is to provide more specific data regarding peaks in CPU usage. Nevertheless, as the moment of sampling may not coincide with the maximum instantaneous CPU load, there is a degree of uncertainty in the data reported for this resource. 

### Related articles:
Optimizing CPU load and device performance.

