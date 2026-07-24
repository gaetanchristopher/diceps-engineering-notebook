_Chapter 2 - Microcontrollers and ESP32

_Objective - After reading this chapter I should be able to understnad why Diceps wants to integrate the ESP32 microcontroller into their platform

_Big Picture
A microcontroller is like a computer build ont a single chip. Microcontrollers are usually used to interact with the real world like for reading temperature sensor, controlling a motor, blinking LEDs, driving a robot

Inside a Microcontroller we can find : CPU, RAM, Flash Memory, Timers, GPIO, SPI, I2C, UART, ADC, Interrupt cntroller

_Why do we need it ?
Imagine you want to read sensors data you could do it with a laptop or any compuetr but you would use too much power where a microcontroller is more efficient in this way.

_Examples
....
They are use everywhere

_How it is related to Diceps?
Diceps uses many microcontrollers working together, each ESP32 solves a part of the mathematical problem and they behave like one distributed computer 

_Formal definition
We already have the genral Idea
-------------------------------------
_Chapter2.2_
CPU Vs Microprocessor Vs Microcontroller

_Learning Objective
After this section I will be able to explain the difference between the components.
 understand why microprocessors  are use in embedded systems 
 Explain why Diceps uses ESP32-C6 Microcontrollers

 _Big Picture 
 A CPU is the part of the computer that performs calculations and executes instructions 

 A Microprocessor is a CPU packaged as a chip but still requires external components 

 A Microcontroller goes one step further by intgerating the CPU, memory, and hardware peripherals onto a single chip

 _Why does this exist ? 
 Imagine you try to build a gaming computer and a oven. Ecah of them have different functionalities.
 A gaming computer has to do a billion of operations but the oven needs to do a lot less than that.

 Using an Intel Core 9 on an oven would be totallly crazy by example.

 _Formal Definitions (Not really necessary here)

 _Internal Architecture 
 1) CPU: Performs calculations, executes instructions, makes decisions
 2) Memory:
    a. Flash memory : Stores the program permanently even if power is removed
    b. RAM : Temporary working memory. Stores variables, buffers, stacks etc

3) Peripherals: Allows the MCU to interact with the outside world 
Ex : GPIO, SPI, UART, CAN, I2C, ADC, Timers, PWM

_How is it related by Diceps?
Each ESP32-C6 is a microcontroller that has its own processor, RAM memory etc. They all act as independent computing node, they communicate over the network and collectively form an lsingmachine

_Examples (No need here)

_Questions

1.Why are microcontrollers commonly used in embedded systems?

Answer:
Because they are inexpensive, energy-efficient, compact, and include built-in peripherals for interacting directly with hardware.

2.Why is Diceps built using microcontrollers instead of desktop processors?

Answer:
Because the project studies distributed computing architectures. Each ESP32-C6 functions as an independent computing node, allowing researchers to investigate synchronization, communication protocols, latency, and scalability in a realistic, low-cost hardware platform.

_Questions for the project leader
1) Were other microcontrollers considered before selecting the ESP32-C6?
2) Which ESP32-C6 hardware features were the most important for Diceps?
3) Do you expect future versions of Diceps to use different hardware platforms?

-------------------------------------

_Chapter 2.3_Why ESP32-C6

1. Low Cost
The board is low price. If the lab wants 100 nodes the cost remains reasonable and a distributed architecture needs a lot of nodes

2. RISC-V Processor
The ESP32-C6 uses the open RISC-V architecture. Why? 
Modern
Open standard
growing ecosystem
good for research
easier to study computer architecture

3. Built-in Wireless
It includes Wi-Fi, Bluetooth LE, IEEE 802.15.4(This one is importnat because it supports Zigbee one of the technologies of the project)

4. Enough Computing Power
It doesn't need to train chatGpt just to compute spin updates, communicate, synchronize, repeat

5. Rich communication interfaces
Built-in hardware: 
SPI
UART
I2C
CAN/TWAI
-------------------------------------
_Chapter 2.4_ ESP-IDF (Espressif IoT Development Framework)


After completing this chapter, I should be able to:
Explain what ESP-IDF is.
Understand why ESP-IDF exists.
Explain why developers use ESP-IDF instead of programming the ESP32 directly.
Describe how ESP-IDF helps the Diceps project.

_Big Picture

The ESP32-C6 is a powerful microcontroller capable of performing many different tasks such as communicating over Wi-Fi, sending data through SPI, reading sensors, controlling motors, and running multiple programs simultaneously.

However, the ESP32 itself is only the hardware.

To actually program it, developers need software that knows how to communicate with every piece of hardware inside the chip.ESP-IDF is the official software development framework created by Espressif, the company that manufactures the ESP32 family.

You can think of ESP-IDF as a giant toolbox that contains everything needed to program an ESP32 efficiently.
Without ESP-IDF, programmers would have to manually control every hardware component inside the microcontroller, making development extremely difficult.

_Why Does This Exist?

Imagine you buy a brand-new car.Technically, you could control every individual component yourself:
1. engine timing
2. brakes
3. fuel injection
4. steering electronics
That would be incredibly complicated.

Instead, the manufacturer provides a steering wheel, pedals, and a dashboard so you can drive the car without worrying about every internal mechanism.ESP-IDF works exactly the same way.

Instead of forcing programmers to control every hardware register manually, ESP-IDF provides simple functions that make the hardware much easier to use.

For example, instead of writing hundreds of lines of low-level code to activate Wi-Fi, you simply call an ESP-IDF function.The framework handles all of the difficult hardware operations behind the scenes.

_Formal Definition

ESP-IDF (Espressif IoT Development Framework) is the official Software Development Kit (SDK) for ESP32 microcontrollers.It provides libraries, drivers, development tools, debugging utilities, and operating system support that allow programmers to build embedded applications efficiently.ESP-IDF is written primarily in C and C++ and serves as the standard development environment for ESP32-based systems.

_Internal Architecture

ESP-IDF contains many software components that work together.

1. Hardware Drivers
Drivers allow software to communicate with the hardware peripherals inside the ESP32.
Examples include:
GPIO
SPI
I²C
UART
ADC
PWM
Timers

Instead of manipulating hardware registers directly, developers simply call driver functions.

2. Communication Libraries
ESP-IDF already includes software for communication technologies such as:
Wi-Fi
Bluetooth LE
IEEE 802.15.4
TCP/IP Networking
HTTP
MQTT

These libraries save developers thousands of lines of code.

3. FreeRTOS
ESP-IDF already includes the FreeRTOS operating system.This allows the ESP32 to execute multiple tasks simultaneously.Instead of writing one enormous program, developers divide the application into several independent tasks.

4. Development Tools
ESP-IDF also provides:
compiler
debugger
build system
flashing tools
monitoring tools
project management utilities

These tools make software development much easier.

_How Is It Related to Diceps?

Every ESP32-C6 node inside the Diceps platform is programmed using ESP-IDF.
The framework allows each microcontroller to:

communicate with neighboring nodes
transmit and receive packets
configure timers
access communication peripherals
execute FreeRTOS tasks
control hardware efficiently

Rather than spending months developing low-level hardware software, the researchers can focus on the distributed Ising algorithm itself.In other words, ESP-IDF provides the software foundation upon which the entire Diceps firmware is built.

_Example

Suppose the Diceps firmware wants to send information through SPI.
Without ESP-IDF, the programmer would need to:

1. configure SPI registers
2. initialize clocks
3. configure interrupts
4. allocate memory buffers
5. handle transmission errors
6. synchronize the hardware

With ESP-IDF, most of this complexity is hidden behind a few library functions.This allows engineers to focus on solving engineering problems rather than hardware details.

_Questions
1. What is ESP-IDF?

Answer:
ESP-IDF is the official software development framework created by Espressif for programming ESP32 microcontrollers.

2. Why is ESP-IDF important?

Answer:
It provides ready-to-use software libraries that simplify hardware programming and allow developers to build embedded applications much faster.

3. Does ESP-IDF replace C or C++?

Answer:
No.
Developers still write their programs in C or C++.ESP-IDF simply provides the software libraries and tools needed to control the ESP32 hardware.

4. Why does Diceps use ESP-IDF?

Answer:
Diceps uses ESP-IDF because it provides reliable drivers, networking libraries, FreeRTOS integration, and hardware abstraction, allowing researchers to focus on distributed computing instead of low-level hardware programming.

_Questions for the Project Leader
1. Which ESP-IDF modules are used the most in Diceps?
2. Have you customized any part of ESP-IDF for this project?
3. Which ESP-IDF feature has been the most useful during development?
4. Have you encountered any limitations of ESP-IDF while building Diceps?
5. Would another framework have been a realistic alternative, or was ESP-IDF the obvious choice?

_Personal Reflection

Before this chapter, I thought ESP-IDF was simply software used to program an ESP32. I now understand that it is much more than that. It is a complete development framework that provides hardware drivers, networking libraries, debugging tools, and an operating system, making it possible to build complex embedded systems without programming every hardware component manually. For Diceps, ESP-IDF serves as the software foundation that allows the researchers to concentrate on distributed computation instead of low-level hardware details.

-------------------------------------

_Chapter 2.5_ FreeRTOS

After completing this chapter, I should be able to:
1. Explain what FreeRTOS is.
2. Understand why FreeRTOS exists.
3. Explain how multitasking works on a microcontroller.
4. Describe how FreeRTOS helps the Diceps project.
5. Understand why an operating system is useful even on a small embedded device.

_Big Picture

A microcontroller like the ESP32 often needs to perform many different jobs at nearly the same time.

For example, it may need to:
1. Receive data from another ESP32.
2. Perform mathematical calculations.
3. Send results back over the network.
4. Monitor timers.
5. Check communication errors.
6. Control hardware peripherals.

If the ESP32 tried to execute every task one after another inside one giant program, some important operations could be delayed. This would reduce the performance of the system and could even cause communication failures.FreeRTOS solves this problem by organizing the program into multiple independent tasks. It rapidly switches between these tasks so that they appear to run simultaneously, allowing the ESP32 to react quickly while efficiently managing all of its responsibilities.

_Why Does This Exist?

Imagine a restaurant with only one waiter.

The waiter has to:
Take orders
Deliver food
Refill drinks
Bring the bill
Clean tables

If the waiter completely finished one customer before helping anyone else, the restaurant would become extremely slow.Instead, the waiter constantly switches between customers, giving each one attention when needed.FreeRTOS works in a very similar way.

Instead of allowing one part of the program to occupy the processor forever, it divides the application into separate tasks and continuously switches between them so every important job gets executed at the appropriate time.

_Formal Definition

FreeRTOS (Free Real-Time Operating System) is a lightweight real-time operating system designed specifically for embedded systems and microcontrollers.

It provides task scheduling, memory management, synchronization mechanisms, timers, and communication tools that allow multiple tasks to execute efficiently on limited hardware resources.

Unlike operating systems such as Windows or Linux, FreeRTOS is optimized for small devices that require fast and predictable responses.

_Internal Architecture

FreeRTOS contains several important components that work together.

1. Tasks
A task is an independent piece of code responsible for performing one specific job.

Examples:

Reading sensors
Communicating over Wi-Fi
Sending SPI packets
Running mathematical calculations
Updating LEDs

Each task behaves almost like its own small program.

2. Scheduler
The scheduler decides which task should use the CPU at any given moment.

It constantly switches between tasks so that all important operations continue making progress.

Higher-priority tasks can interrupt lower-priority tasks whenever necessary.

3. Priorities
Each task is assigned a priority.

Critical tasks receive higher priority so they execute before less important tasks.

For example:

a) High Priority

Communication
Interrupt processing
Time-critical synchronization

b) Lower Priority

Logging
Status monitoring
Display updates

4. Inter-Task Communication
Sometimes different tasks need to exchange information.

FreeRTOS provides mechanisms such as:
Queues
Semaphores
Mutexes
Event Groups

These tools allow tasks to communicate safely without corrupting shared data.

5. Software Timers

FreeRTOS also provides software timers that automatically execute specific functions after a certain amount of time.This avoids constantly checking the clock inside the main program.

_How Is It Related to Diceps?
Every ESP32-C6 node inside Diceps performs several activities simultaneously.

For example, one node may need to:
1. Receive packets from neighboring nodes.
2. Execute the Ising algorithm.
3. Update communication buffers.
4. Synchronize with the rest of the network.
5. Transmit new spin values.

Without FreeRTOS, organizing all of these responsibilities would be much more complicated.FreeRTOS allows researchers to separate these responsibilities into independent tasks that can execute efficiently while maintaining synchronization across the distributed system.In other words, FreeRTOS acts as the operating system that coordinates everything happening inside each ESP32 node.

_Example

Suppose an ESP32 is participating in the Diceps computation.

At the same time, it must:
1. Receive new spin values.
2. Compute the next iteration.
3. Send updated values.
4. Monitor communication errors.
5. Record timing information.

Without FreeRTOS, all of these operations would have to be managed manually inside one enormous loop.With FreeRTOS, each responsibility becomes its own task, and the scheduler automatically decides when each one should execute.This makes the firmware cleaner, easier to maintain, and more responsive.

_Questions
1. What is FreeRTOS?

Answer:
FreeRTOS is a lightweight real-time operating system designed for embedded systems and microcontrollers. It allows multiple tasks to execute efficiently on limited hardware.

2. Why is FreeRTOS important?

Answer:
It allows a microcontroller to perform several independent tasks while ensuring that important operations happen at the correct time.

3. Does FreeRTOS make the ESP32 faster?

Answer:
Not exactly.
FreeRTOS does not increase the processor's speed. Instead, it improves how the processor's time is organized, making the system more efficient and responsive.

4. Why does Diceps use FreeRTOS?

Answer:
Diceps requires each ESP32 to communicate, perform mathematical computations, synchronize with other nodes, and manage hardware simultaneously. FreeRTOS organizes these responsibilities into separate tasks, allowing the distributed system to operate efficiently.

5. What is the difference between Windows and FreeRTOS?

Answer:
Windows is a general-purpose operating system designed for powerful computers running many large applications.FreeRTOS is a lightweight real-time operating system designed specifically for embedded systems that require fast, predictable responses while using very little memory.

_Questions for the Project Leader
How many FreeRTOS tasks does each ESP32 node typically run?
Which task has the highest priority in Diceps?
Have you encountered any scheduling challenges while developing the platform?
Does Diceps use queues or semaphores extensively?
Would another real-time operating system have worked as well as FreeRTOS?

_Personal Reflection

Before this chapter, I thought FreeRTOS was simply software that allowed an ESP32 to run multiple programs. I now understand that it is a lightweight real-time operating system specifically designed for embedded systems. It organizes the processor's work into independent tasks, schedules them according to priority, and provides synchronization and communication mechanisms between tasks. In Diceps, FreeRTOS allows every ESP32-C6 node to perform communication, computation, synchronization, and hardware management efficiently, making the distributed platform possible.

----------------------------------