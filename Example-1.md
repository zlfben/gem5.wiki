Example: Simulating a System with Two-Threshold Energy State Machine
===

This page will introduce an example on how to simulate a non-volatile system with a two-threshold energy state machine using gem5-NVP. To get the example more simple, we will use AtomicSimpleCPU as the cpu model, and ignore how the back-up module restore the value in the memory system. THU-1010n is the real-world prototype of such system. We will begin by introducing THU-1010n first.

# Introduction to THU-1010n

THU-1010n is a single-cycle non-volatile MCU prototype fabricated using .13um CMOS-ferroelectric hybrid process. It has 8KB SRAM as memory together with a 1607-bit FeFF non-volatile storage to ensure critical data can be stored in case of lacking power. Below is some properties of THU-1010n.

In this simulation, we assume that the micro processor works at 1MHz with a 160uW active power. At that frequency, the MCU uses 7 cycles to store data and fall into sleep mode, and uses 3 cycles to wake up from sleep.

# Creating Two-Threshold Energy State Machine

# Implementing the Actions Taken When State Has Changed

# Changing Simulating Scripts

# Run Simulation
