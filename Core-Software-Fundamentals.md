# Programming Languages
## C/C++ Translation to Machine Code

* Pointers, memory access, data/structure layout, etc
* C++ VTables
  * General implementations under the hood
  * [The virtual table – Learn C++ (learncpp.com)](https://www.learncpp.com/cpp-tutorial/the-virtual-table)

## Safety Proven Languages
* C and C++ has been the most popular languages for embedded and low level applications for a while since:
  * The language is meant to be platform agnostic
  * Code directly translates to machine code (as opposed to high level language intermediate bytecode)
  * Allows for fine control of the software stack, design, CPU, etc
* However, because of the open-endedness of control given to developers, it is much more prone to bugs, and thus, security vulnerabilities.
* More modern languages have been emerging to tackle removing the most common and critical of vulnerabilities since the language is secure, by design, with things like garbage collection, length constrained array buffers, etc.
  * Rust (most upcoming and popular amongst security driven embedded projects)
  * Ada
  * Lua

# CPU fundamentals

## System/OS fundamentals

* Context Switching
  * Thread context
  * Thread scheduling
  * [CPU Scheduling in Operating Systems - Geeks for Geeks](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems)
  * [Preemptive and Non-Preemptive Scheduling - Geeks for Geeks](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems)
  * [Process Table and Process Control Block (PCB) - Geeks for Geeks](https://www.geeksforgeeks.org/process-table-and-process-control-block-pcb)
* Synchronization (atomic operations, mutex, semaphore, etc)
* [Operating Systems - Geeks for Geeks](https://www.geeksforgeeks.org/operating-systems)
* [Computer Organization and Architecture Tutorials - Geeks for Geeks](https://www.geeksforgeeks.org/computer-organization-and-architecture-tutorials)

## Memory Paging

* Page Tables
  * Switching application contexts changes what page table entries are active/valid
  * [Page Table - Wikipedia](https://en.wikipedia.org/wiki/Page_table)
  * [Virtual Memory in Operating System - Geeks for Geeks](https://www.geeksforgeeks.org/virtual-memory-in-operating-system)
  * [Paging in Operating System - Geeks for Geeks](https://www.geeksforgeeks.org/paging-in-operating-system)
  * [Page Table Entries in Page Table - Geeks for Geeks](https://www.geeksforgeeks.org/page-table-entries-in-page-table)
  * [Memory Allocation Techniques | Mapping Virtual Addresses to Physical Addresses - Geeks for Geeks](https://www.geeksforgeeks.org/memory-allocation-techniques-mapping-virtual-addresses-to-physical-addresses)
* Security Features
  * ASLR: [Address Space Layout Randomization - Wikipedia](https://en.wikipedia.org/wiki/Address_space_layout_randomization)
  * "No Execute" permission: [NX Bit - Wikipedia](https://en.wikipedia.org/wiki/NX_bit)
    * Known on Windows as DEP
  * Page Table Entry locking: HW or SW enforced protection to prevent unintended external modifications.

## Assembly

* Basic understanding of assembly design
  * Calling conventions (stack owner, argument passing)
  * Prolog, epilog (stack manipulation, return address)
  * Local variables/stack access
  * Registers/flags
  * Standard/common control flows
  * Common optimization techniques
    * Control flow optimizations
    * Integer bit tricks/data manipulation optimizations
  * Execution context switching
    * Thread switching
    * Interrupt processing
* RISC vs CISC architectures
* RISCV - Used in a lot of custom/proprietary controllers/sub systems
* ARM - Used for a lot of public/consumer IoT products
* X86/64 - Home/business computers
* Instruction pipelines
  * [Instruction pipelining - Wikipedia](https://en.wikipedia.org/wiki/Instruction_pipelining)
  * [Out-of-order execution - Wikipedia](https://en.wikipedia.org/wiki/Out-of-order_execution)

## Interrupts

* Software interrupts
  * Intentially triggered interrupts (BREAK, INT, signal, etc)
  * Exceptions/faults
  * syscalls
    * Common design patterns of passing arguments to syscalls
  * [Introduction of System Call - Geeks for Geeks](https://www.geeksforgeeks.org/introduction-of-system-call)
* Hardware interrupts
  * [Programmable interrupt controller - Wikipedia](https://en.wikipedia.org/wiki/Programmable_interrupt_controller)
* Privilege Levels
  * Processing an interrupt causes a context switch into matching or higher privileged level to process the interrupt
  * X86 Protection Rings
  * ARM Exception Levels (EL)
  * RISCV Privilege Modes
  * Assign privilege levels to appropriate software layers\
    Example:
    * Most privileged
      * TPM, Security Module, etc
      * Ring/EL 0, Machine Mode
    * 2nd privileged
      * Hypervisor
      * Ring/EL 1/0, Supervisor/Machine Mode
    * 3rd privileged
      * Kernel
      * Ring/EL 2/1, Supervisor Mode
    * 4th privileged
      * Micro/user driver, system service
      * (If available/applicable) Ring/EL 3/2
    * Least privileged
      * User space
      * Ring/EL 4/3, User Mode
* Interrupt Service Routine (ISR)
  * [Interrupt Handler - Wikipedia](https://en.wikipedia.org/wiki/Interrupt_handler)
* CPU ISR/exception/trap table/vector
* Maskable vs unmaskable interrupt
* [Interrupt request (PC architecture) - Wikipedia](https://en.wikipedia.org/wiki/Interrupt_request_(PC_architecture))
* [Privileged and Non-Privileged Instructions in Operating System - Geeks for Geeks](https://www.geeksforgeeks.org/privileged-and-non-privileged-instructions-in-operating-system)
* [Dual Mode Operations in OS - Geeks for Geeks](https://www.geeksforgeeks.org/dual-mode-operations-os)

## Inter Process Communication (IPC) designs

* Pipes, shared memory, message boxes, etc
* [Inter Process Communication (IPC) - Geeks for Geeks](https://www.geeksforgeeks.org/inter-process-communication-ipc)
* [Methods in Interprocess Communication - Geeks for Geeks](https://www.geeksforgeeks.org/methods-in-interprocess-communication)
* [IPC Through Shared Memory - Geeks for Geeks](https://www.geeksforgeeks.org/ipc-shared-memory)
* [IPC using Message Queues - Geeks for Geeks](https://www.geeksforgeeks.org/ipc-using-message-queues)

## Secure System Software Layers

* What they do/contain, how they provide security, etc

## Security Modules

* TPM, HSM, ARM TrustZone, etc
* [Trusted Platform Module Technology Overview (Windows) - Windows security | Microsoft Docs](https://docs.microsoft.com/en-us/windows/security/information-protection/tpm/trusted-platform-module-overview)
* [Trusted Platform Module - Wikipedia](https://en.wikipedia.org/wiki/Trusted_Platform_Module)
* [Hardware Security Module - Wikipedia](https://en.wikipedia.org/wiki/Hardware_security_module)
* [Trusted Execution Environments and Arm TrustZone | Azeria Labs (azeria-labs.com)](https://azeria-labs.com/trusted-execution-environments-tee-and-trustzone)
* [Arm TrustZone explained (microcontrollertips.com)](https://www.microcontrollertips.com/embedded-security-brief-arm-trustzone-explained)

## Main Memory Encryption
* Modern CPU's on Cloud infrastructure have HW extensions to securely isolate VM's from the Hypervisor with an integrated crypto engine on main memory I/O.
* After the HV configures and deploys the VM, the VM becomes a black box to the HV such that the HV can only see the encrypted bytes of the VM memory.
* [AMD SEV (PDF)](https://www.amd.com/content/dam/amd/en/documents/epyc-business-docs/solution-briefs/amd-secure-encrypted-virtualization-solution-brief.pdf)
* [Intel SGX vs TDX](https://www.canarybit.eu/intel-sgx-vs-tdx-what-is-the-difference/)

## Hypervisor

* Multi OS system
  * For consumer/IoT devices, it isolates a vulnerable user OS from a trusted, higher privileged system OS
  * In a cloud environment, it isolates separate customer’s OS’ from each other
* [Hypervisor - Geeks for Geeks](https://www.geeksforgeeks.org/hypervisor)
  * Type 1 HV: bare metal.  Better VM isolation but less support for peripherals, cross VM communication, etc.
  * Type 2 HV: Container inside a host OS.  Better support for host to container communication, peripherals, etc.  But not as good isolation and more risk of container breakout to host.

## Kernel

* Microkernel vs Monolithic
* [Microkernel in Operating Systems - Geeks for Geeks](https://www.geeksforgeeks.org/microkernel-in-operating-systems)
* [Monolithic Kernel and key differences from Microkernel - Geeks for Geeks](https://www.geeksforgeeks.org/monolithic-kernel-and-key-differences-from-microkernel)

## OS/User Mode

* RTOS vs standard OS
* [Real Time Operating System (RTOS) - Geeks for Geeks](https://www.geeksforgeeks.org/real-time-operating-system-rtos)
* [RTOS vs OS - Ask Any Difference](https://askanydifference.com/difference-between-rtos-and-os-with-table)
* Benefits vs Cons

## Containers

* A container is a method used for cloud application deployment that isn’t as secure/isolated as compared to using a VM.
* A container application runs as a normal application within a host OS alongside other deployed container applications.
Container applications are configured with a set of versioned support libraries that make it run in a constantly defined environment, regardless of the host OS.
* Popular modern host OS’ have containerization support that help with security and isolation, such as a sandbox environment (isolated view of files, system resources, etc) and fine-grained permissions (accessible socket ports, files, system resources, etc).
* Because it runs in the context of a shared host OS, any vulnerable or malicious container application can put the system at risk of compromising the host and all other containers, resources, etc.  If the host OS provides containerization features, this would require using an exploit to break out of the container sandbox to gain system level access (“container/sandbox escape”).
* Security can be comparable to a Type 2 hypervisor where the hypervisor runs in the host OS.  The main difference is that containers will interact with the host OS kernel while applications in a VM will interact with the hosted VM kernel.  Container Escape is comparable to VM Escape.

# System Boot, Drivers

## Registers

* How to use/access them, etc
* [Memory-mapped I/O - Wikipedia](https://en.wikipedia.org/wiki/Memory-mapped_I/O)
* [Memory Mapped IO and Isolated IO - Geeks for Geeks](https://www.geeksforgeeks.org/memory-mapped-i-o-and-isolated-i-o)

## Driver Development

* Drivers communicate with controllers via registers (MMIO) and interrupts
* Users (or microkernel drivers) communicate with drivers via syscalls and/or IPC
* [Getting started with Windows drivers - Windows drivers | Microsoft Docs](https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted)
* [Linux Device Drivers, Third Edition (LWN.net)](https://lwn.net/Kernel/LDD3)
* [Linux Device Drivers: Tutorial for Linux Driver Development (apriorit.com)](https://www.apriorit.com/dev-blog/195-simple-driver-for-linux-os)

## Bootstrapping

* General understanding of the process
* BootROM vs BootLoader vs platform/OS packages
  * [Introduction of Basic Input Output System (BIOS) - Geeks for Geeks](https://www.geeksforgeeks.org/introduction-of-basic-input-output-system-bios)
  * [UEFI (Unified Extensible Firmware Interface) and how is it different from BIOS - Geeks for Geeks](https://www.geeksforgeeks.org/uefiunified-extensible-firmware-interface-and-how-is-it-different-from-bios)
  * [Board support package (BSP) - Wikipedia](https://en.wikipedia.org/wiki/Board_support_package)

## I/O, Direct Memory Access (DMA)

* [I/O Interface (Interrupt and DMA Mode) - Geeks for Geeks](https://www.geeksforgeeks.org/io-interface-interrupt-dma-mode)

## Common Bus Protocols

* Basic familiarity
* UART
* I<sup>2</sup>C
* JTAG
* SPI

## Common Driver Stacks

* Basic familiarity
* USB
* Network
* Bluetooth