Using this tool to audit dynamic linker in Solaris for building a runtime dynamic library access checker. 

The main idea behind using this linker auditing tool is to observe processes at runtime with the goal of enforcing security policies based on dynamic library calls made by a running process. This linker auditor is operated at same privilege level as the monitored process. This is an advantage from security point of view to avoid higher risks. 

![](file:///C:/Users/xx015h/Pictures/Screenshots/working.jpg)