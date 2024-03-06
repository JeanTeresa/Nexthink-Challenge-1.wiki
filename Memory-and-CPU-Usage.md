# Memory and CPU usage
![Applies to platform: Windows](https://github.com/JeanTeresa/Nexthink-Challenge-1/blob/main/Applies%20to%20platform%20Windows.png)  
   
Slower devices usually lack two basic system resources: **main memory** and **CPU processing power**. Monitoring the use (or misuse) of these resources is key to evaluating both the efficiency of individual devices and the impact of device efficiency on employee experience. 

This article explains how Nexthink Infinity measures memory and processing power according to  **field** and **aggregate** values. The resulting metrics provide insight into the resource consumption of devices and applications across your organization, allowing you to identify those that are particularly resource-hungry. 

### Key terms
* [Collector](https://docs-v6.nexthink.com/V6/6.30/collector)
* [Engine](https://docs-v6.nexthink.com/V6/6.30/engine)
* Field [<sup>(1)</sup>](#footnotes)
* [Object](https://docs-v6.nexthink.com/V6/6.30/object)
* [Binary](https://docs-v6.nexthink.com/V6/6.30/binary)

## Memory usage
The process for reporting memory use is the following:
1. Collector takes samples of how much memory is being used by every running process over a 30-second period. [<sup>(2)</sup>](#footnotes)
1. Collector calculates the average of these samples over a 5-minute interval and sends this average to Engine. In other words, every five minutes, Collector sends Engine the average of 10 samples. 

**Nexthink provides the following fields and aggregates to measure memory usage:**

| Name  | Type | Applies to | Description |
| ------------- | ------------- | ------------- | ------------- |
| Average memory usage  | field  | execution  | The average memory usage of the execution before being aggregated.  | 
| Average memory usage per execution  | aggregate  | <ul><li>user</li><li>device</li><li>application</li><li>excutable</li><li>binary</li></ul> | The average memory usage of all the underlying executions divided by their cardinality (number of different independent executions). [<sup>(3)</sup>](#footnotes) |
| Average memory usage (deprecated)  | field  | binary  | The average memory usage of the underlying execution with a sampling rate of 5 minutes.  |


### Keep in mind
The following factors may contribute to uncertainty in reported memory use:
* Speed of memory allocation: If a process allocates and frees memory very quickly, Collector may miss some peaks of memory consumption that occur between sampling. However, as memory issues are typically due to sustained high consumption (rather than short-lived allocations), for efficient applications, this uncertainty tends to be negligible. 
* Process creation: Nexthink quantifies memory per process before this data is aggregated into a single execution. In the case where a single binary spawns several identical processes, total memory consumption will be higher than that of the processes in isolation. 

### Example
The process creation scenario can be observed when comparing two well-known web browsers: Chrome and Firefox. While Chrome creates a new process for every tab opened in the browser, Firefox uses a single process for all tabs. Therefore, Firefox will typically report a higher average memory usage than Chrome for similar use cases when multiple tabs are open. This is because Chrome reports the memory use per process, before these are aggregated in Engine. [<sup>(4)</sup>](#footnotes)

## CPU usage
The process for reporting **Device Performance CPU usage** is the following:
1. Collector takes samples of the CPU usage level of all running processes every 30 seconds. This load is measured as a percentage value from 0 to 100.
1. Every minute, Collector reports both samples to Engine.
1. In Engine, samples are aggregated into 5-minute periods and 15-minute time buckets

> [!NOTE]
Devices with multiple logistical processors can have a CPU load of more than 100%. For instance, a device with 12 logical processors would have a maximum CPU load capacity of 1200%.

The process for reporting **Execution Events CPU time** is the following:
1. Once a process has been created, Collector takes samples every 30 seconds.
1. Every 5 minutes (once 10 samples have been collected) the data is reported to Engine. 
1. When a process terminates, data is also reported. 

Because Execution Event sampling may occur at a different time to Device Performance CPU usage, there may be some overlap between the data for these two categories. When a process terminates, the final report for Execution Event CPU time will only represent the first five minutes of the execution. [<sup>(5)</sup>](#footnotes) 



**Nexthink provides the following fields and aggregates to measure CPU usage and execution events:**

| Name  | Type | Applies to | Description |
| ------------- | ------------- | ------------- | ------------- |
| Total CPU time  | field  | execution  | The effective utilization time of the CPU during the aggregated execution. Note that the total CPU time can exceed the total duration of the execution if the average CPU load was over 100%.  | 
| Total CPU time  | aggregate  | <ul><li>application</li></li><li>exectuable</li><li>binary</li></ul> | The sum of the total CPU time of the user/device/application/executable/binary within the scope of the selected object. [<sup>(6)</sup>](#footnotes)  |
| CPU usage  | field  | device  | The sum of the total CPU time of all executions divided by their duration within the scope of the selected object. |
| Normalized CPU usage  | field  | device  | The sum of the total CPU time of all executions divided by their duration and number of logical processors within the scope of the selected object. |
| CPU usage  | aggregate |  <ul><li>user</li><li>device</li><li>application</li><li>excutable</li><li>binary</li></ul> | The sum of the total CPU time of the user/device/application/executable/binary divided by their duration within the scope of the selected object. [<sup>(7)</sup>](#footnotes)  |
| Normalized CPU usage  | aggregate |  <ul><li>user</li><li>device</li><li>application</li><li>excutable</li><li>binary</li></ul> | The sum of the total CPU time of the user/device/application/executable/binary divided by their duration and number of logical processors within the scope of the selected object. |
| Average CPU usage (deprecated) [<sup>(8)</sup>](#footnotes)  | field | binary | Average CPU load of a binary over all logical processors, taking into account all its executions since the binary was first seen. This value does not depend on the selected time frame. |

> [!NOTE]
Device total CPU load samples are intended to alert operators to overall high CPU levels in devices, regardless of which processes they are running. 

### Keep in mind
Unlike memory usage, Collector reports samples to Engine without averaging the values first. This is to provide more specific data regarding peaks in CPU usage. Nevertheless, as the moment of sampling may not coincide with the maximum instantaneous CPU load, there is a degree of uncertainty in the data reported for this resource. 

### Related articles
* [Errors and warnings for devices and executions](https://docs.nexthink.com/platform/latest/errors-and-warnings-for-devices-and-executions)
* [Optimizing memory use and device performance](https://docs.nexthink.com/platform/latest/finder-warnings-tooltips)
* [Optimizing CPU load and device performance](https://docs.nexthink.com/platform/latest/diagnostics-high-cpu-usage)

---

### Disclaimer 
Links provided on this page are mere suggestions/examples, and may not correspond to the most relevant or up-to-date documentation.

### Footnotes
1: I was unable to find any documentation to explain "field" in the context of Nexthink Infinity software.  
2: Consult with developer: is this every 30 seconds, or over a period of 30 seconds? (I believe it is the first option, but would like to be 100% clear)  
3: Definition sourced from [Execution](https://docs-v6.nexthink.com/V6/6.30/execution) documentation.  
4: Although Firefox reports higher memory use per use case (many tabs open), from my understanding, Chrome uses more memory for the same situation. If this is correct, perhaps it's worth highlighting in the article.  
5: Consult with developer: I was unclear about the notes in the task description here. Does "last" refer to the final data report, or the previous sentence? Why would the last report represent the first five minutes of an execution? Do they mean to say the last five-minute interval?  
6: Consult: Possible inconsistency in task notes. Should "user" and "device" be added to column 3? Or deleted from column 4?  
7: The duration of what? One or several elements? Confirm whether this should be "divided by _their_ duration", "divided by _its_ duration", or "divided by _the_ duration".  
8: This appears in the "old" documentation but not in the developer's notes. Check whether it still needs to be included.   
