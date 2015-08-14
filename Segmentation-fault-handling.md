All the PLT/GOT call entries/exit are logged by the rtld auditor. However, not all transactions between code modules use the PLT/GOT calling mechanism. Especially code that make use of direct code pointers. 

The following code can be inserted into audit.c for handling segmentation fault. The enforcement code based on the security principle formulated by the security engineer has to be inserted in the place where "Enforcement code goes here ..." is mentioned. 

```c
void sighandler(int signum)
{
    printf("Process %d got signal %d\n", getpid(), signum);
    signal(signum, SIG_DFL);
  // Enforcement code goes here ...
}
```

// Insert this along with main section. 

 ```c
signal(SIGSEGV, sighandler); 
```

But it is highly recommended that such code snippet can lead to unexpected errors or faults in the working of the whole system. Also, there are chances that new attacks similar to Sigreturn oriented programming could be mounted as a new attack. Signals assume that they are the only instance of their implementation within a process. Thus audit library should avoid using such interfaces, as doing so can inadvertently alter the behavior of the application.
