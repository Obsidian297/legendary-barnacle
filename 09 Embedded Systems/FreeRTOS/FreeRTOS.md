Compared to other [[Operating Systems]], RTOS are designed to handle tight deadlines and scheduling to make sure certain tasks are executed at precise points of time. They also have the ability to run multiple tasks concurrently.

This is how most OS work
![[Pasted image 20250708003250.png]]

However, RTOS help us split tasks like so, avoiding lag and allowing precise timelines

![[Pasted image 20250708003326.png]]

You should consider running a super loop if your [[Embedded System]] has less computation, since implementing a scheduler wouldn't leave much resources for the microcontroller to do tasks.

You should consider using RTOS if your microcontroller has a lot of computation power.

Here are some important terms
- Task
	- A set of program instructions located in the memory
- Thread
	- A unit of CPU utilisation with its own program counter and [[Stack]]
- Process
	- An instance of a computer program


