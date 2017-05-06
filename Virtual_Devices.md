Virtual Devices
===
This page will introduce a new kind of modules introduced into gem5-NVP, virtual devices. Virtual devices are devices, 
and it is introduced into the project for the reason that in most times, NV-processor works with external devices. We 
need to simulate such behaviors. The document will first tell the motivation to develop virtual devices, and then present 
the concepts involved in virtual devices. It will also give some instructions on how to config virtual devices and use 
them in your own code. Finally there will be some hints for developers to make virtual devices more comprehensive and 
easy-to-use.

# Introduction
### What is Virtual Devices?
Virtual Devices are devices, just as all the SimObjects in the folder "src/dev". They can interact with the CPU via 
cross bars. They are MemObjects, and have their own memory address range for the cpu to send information to them and 
receive information from them. However, they have three aspects that are different from nromal gem5 devices.

First, they do not do real tasks. Normal devices handle such real tasks, such as sending packages to network, displaying 
characters on the screen, write files into hard disk, etc, while virtual devices "pretend" that they are doing tasks but 
do not actually do anything. They are abstract devices that only simulate common behavior of all real devices.

Second, virtual devices can work in Syscall Emulation (SE) mode in gem5. There are no normal devices in SE mode, and most
tasks that need help from external environment is done via system calls which are directly sent to host OS. However, the 
CPU can directly load/save values from the virtual device's addr range.

Third, virtual devices have methods to deal with energy-aware systems. That is achieved because they do not do actual 
tasks and are easy to model when it comes to energy events such as power-on and power-off.

### Why is Virtual Devices Useful and Important?
Gem5 already has a large varieties of devices, from PCI devices to keyboard and mouse, so why do we need virtual devices?
There are some reasons for that, and among all of them, the most important reason is that normal devices are too difficult 
to use in simple scenarios.

In gem5, normal devices can only be used in Full System (FS) mode.
# Concepts

# Usage
### How to Config Virtual Devices
### How to Access Virtual Devices in Your Own Code
### Example

# Development
### Work Flow
### Some Ways to Improve Virtual Device