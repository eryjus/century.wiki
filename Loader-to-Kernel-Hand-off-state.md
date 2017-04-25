# What is the expected state when the loader hands off control to the kernel?

Well, this will depend on the architecture, but in short the goal is to get the processor into its native mode and set it up completely.  Some processors (x86_64) cannot access certain information and cannot do certain things once the native mode has been attained.  Therefore, the loader will be responsible for collecting all this information into a specific location to be used by the kernel once it has been loaded.

The overall objective is to have common code running at the kernel, with drivers being architecture-specific.  As an example, the 80x86 CPU family will use hardware ports to access a UART while the RPi2B will use memory mapped I/O to access its UART.  Much of the initialization the loader performs will be architecture-specific in order to allow for this common kernel design.  This objective might drive an exo-kernel implementation.

***

## GDT/IDT/Interrupt handler initialization

Complete all the initialization required for internal processor table structure initialization.

***

## MMU Initialization

The MMU will be initialized.  Paging structures will be recursively mapped (rpi2b??) in the last page frame.  All available frames will be set into an ordered linked list by physical address.  The head of this list will be provided to the kernel.

***

## Hardware enumeration

All the hardware will be enumerated into a comprehensive device tree.  This device tree will hold all the information required to identify the driver necessary to drive the hardware.  The address of this tree will be provided to the kernel.

***

## Load a boot ram disk

A boot ram disk will be loaded by multiboot/multiboot2 that contains all the drivers necessary to establish disk access and mount the root file system properly.

***

## Load early drivers on the kernel's behalf

Using the ram disk, load the early drivers on the kernel's behalf, and hand the structures to the kernel.

***

More to come, I'm sure.