Welcome to the LInux-Admin wiki!

W command : he w command shows Linux server admins who is logged into a server and what they are doing. Issue the w command without arguments to get all the information available to all users logged in, or specify a user like

0:44:06 up 95 days, 16:50,  1 user,  load average: 0.13, 0.13, 0.19
USER     TTY        LOGIN@   IDLE   JCPU   PCPU WHAT
xXXX  pts/0     10:32    6.00s  0.10s  0.07s -bash

Shell Architecture
--------------------
Shell Features
Hardware: This refers to the hardware layer of any computer system
Kernel:  This sits on top of Hardware and it interacts with the hardware. This is the core of the Operating system and acts as an interface between the user activities and the hardware. It provides the base functionality of the OS. The major functionality of the kernel includes process management, memory management, thread management, scheduling, I/O management and power management.
Shell: This is an interface between the user and the kernel. It interprets the commands from a user and executes the resulting request. Post processing the commands kernel returns back the instructions to the shell.
There are various types of command line shells in Unix: Bourne Shell, C Shell, Korn Shell, Bourne Again Shell (bash).

User: communicates with Shell through Commands.

That’s good to understand all about the architecture.

But how does Shell works?
Shell Execution StepsShell Execution Steps
As mentioned earlier the user communicates with Shell through Commands. Shell being a command interpreter translates them into the kernel understandable language. Kernel then processes the results and sends back if 
Description

Command interpreter 👍 
Shell interprets the valid user entered commands to the kernel understandable language. Shell should understand which program to be invoked in order to perform thatcommand.

Prompts 👍 

Ideally prompts are shown as “$” or “#”

Shell scripts 👍 

Uses multiple shell commands logically to create a script i.e. runs more than one commands at a time.

I/O redirection and Pipes 👍 

These features in Shell allow connecting programs together and making programs process their inputs from files.


