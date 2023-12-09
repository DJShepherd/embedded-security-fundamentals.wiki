# Core Software Fundamentals

## C/C++ Translation to Machine Code

* Pointers, memory access, data/structure layout, etc
* C++ VTables
  * General implementations under the hood
  * [The virtual table – Learn C++ (learncpp.com)](https://www.learncpp.com/cpp-tutorial/the-virtual-table)

## CPU fundamentals

### System/OS fundamentals

* Context Switching
  * Thread context
  * Thread scheduling
  * [CPU Scheduling in Operating Systems - Geeks for Geeks](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems)
  * [Preemptive and Non-Preemptive Scheduling - Geeks for Geeks](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems)
  * [Process Table and Process Control Block (PCB) - Geeks for Geeks](https://www.geeksforgeeks.org/process-table-and-process-control-block-pcb)
* Synchronization (atomic operations, mutex, semaphore, etc)
* [Operating Systems - Geeks for Geeks](https://www.geeksforgeeks.org/operating-systems)
* [Computer Organization and Architecture Tutorials - Geeks for Geeks](https://www.geeksforgeeks.org/computer-organization-and-architecture-tutorials)

### Memory Paging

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
  * Page Table Entry locking: HW or SW enforced protection to prevent unintended external modifications.

### Assembly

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

### Interrupts

* Software interrupts
  * Intentially triggered interrupts (BREAK, INT, signal, etc)
  * Exceptions/faults
  * syscalls: [Introduction of System Call - Geeks for Geeks](https://www.geeksforgeeks.org/introduction-of-system-call)
    * Common design patterns of passing arguments to syscalls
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
* Interrupt Service Routine (ISR) (Interrupt Handler): [Interrupt Handler - Wikipedia](https://en.wikipedia.org/wiki/Interrupt_handler)
* CPU ISR/exception table
* Maskable vs unmaskable interrupt
* [Interrupt request (PC architecture) - Wikipedia](https://en.wikipedia.org/wiki/Interrupt_request_(PC_architecture))
* [Privileged and Non-Privileged Instructions in Operating System - Geeks for Geeks](https://www.geeksforgeeks.org/privileged-and-non-privileged-instructions-in-operating-system)
* [Dual Mode Operations in OS - Geeks for Geeks](https://www.geeksforgeeks.org/dual-mode-operations-os)

### Inter Process Communication (IPC) designs

* Pipes, shared memory, message boxes, etc
* [Inter Process Communication (IPC) - Geeks for Geeks](https://www.geeksforgeeks.org/inter-process-communication-ipc)
* [Methods in Interprocess Communication - Geeks for Geeks](https://www.geeksforgeeks.org/methods-in-interprocess-communication)
* [IPC Through Shared Memory - Geeks for Geeks](https://www.geeksforgeeks.org/ipc-shared-memory)
* [IPC using Message Queues - Geeks for Geeks](https://www.geeksforgeeks.org/ipc-using-message-queues)

### Secure System Software Layers

* What they do/contain, how they provide security, etc

### Security Modules

* TPM, HSM, ARM TrustZone, etc
* [Trusted Platform Module Technology Overview (Windows) - Windows security | Microsoft Docs](https://docs.microsoft.com/en-us/windows/security/information-protection/tpm/trusted-platform-module-overview)
* [Trusted Platform Module - Wikipedia](https://en.wikipedia.org/wiki/Trusted_Platform_Module)
* [Hardware Security Module - Wikipedia](https://en.wikipedia.org/wiki/Hardware_security_module)
* [Trusted Execution Environments and Arm TrustZone | Azeria Labs (azeria-labs.com)](https://azeria-labs.com/trusted-execution-environments-tee-and-trustzone)
* [Arm TrustZone explained (microcontrollertips.com)](https://www.microcontrollertips.com/embedded-security-brief-arm-trustzone-explained)

### Hypervisor

* Multi OS system
  * For consumer/IoT devices, it isolates a vulnerable user OS from a trusted, higher privileged system OS
  * In a cloud environment, it isolates separate customer’s OS’ from each other
* [Hypervisor - Geeks for Geeks](https://www.geeksforgeeks.org/hypervisor)
  * Type 1 HV: bare metal.  Better VM isolation but less support for peripherals, cross VM communication, etc.
  * Type 2 HV: Container inside a host OS.  Better support for host to container communication, peripherals, etc.  But not as good isolation and more risk of container breakout to host.

### Kernel

* Microkernel vs Monolithic
* [Microkernel in Operating Systems - Geeks for Geeks](https://www.geeksforgeeks.org/microkernel-in-operating-systems)
* [Monolithic Kernel and key differences from Microkernel - Geeks for Geeks](https://www.geeksforgeeks.org/monolithic-kernel-and-key-differences-from-microkernel)

### OS/User Mode

* RTOS vs standard OS
* [Real Time Operating System (RTOS) - Geeks for Geeks](https://www.geeksforgeeks.org/real-time-operating-system-rtos)
* [RTOS vs OS - Ask Any Difference](https://askanydifference.com/difference-between-rtos-and-os-with-table)
* Benefits vs Cons

### Containers

* A container is a method used for cloud application deployment that isn’t as secure/isolated as compared to using a VM.
* A container application runs as a normal application within a host OS alongside other deployed container applications.
Container applications are configured with a set of versioned support libraries that make it run in a constantly defined environment, regardless of the host OS.
* Popular modern host OS’ have containerization support that help with security and isolation, such as a sandbox environment (isolated view of files, system resources, etc) and fine-grained permissions (accessible socket ports, files, system resources, etc).
* Because it runs in the context of a shared host OS, any vulnerable or malicious container application can put the system at risk of compromising the host and all other containers, resources, etc.  If the host OS provides containerization features, this would require using an exploit to break out of the container sandbox to gain system level access (“container/sandbox escape”).
* Security can be comparable to a Type 2 hypervisor where the hypervisor runs in the host OS.  The main difference is that containers will interact with the host OS kernel while applications in a VM will interact with the hosted VM kernel.  Container Escape is comparable to VM Escape.

## System Boot, Drivers

### Registers

* How to use/access them, etc
* [Memory-mapped I/O - Wikipedia](https://en.wikipedia.org/wiki/Memory-mapped_I/O)
* [Memory Mapped IO and Isolated IO - Geeks for Geeks](https://www.geeksforgeeks.org/memory-mapped-i-o-and-isolated-i-o)

### Driver Development

* Drivers communicate with controllers via registers (MMIO) and interrupts
* Users (or microkernel drivers) communicate with drivers via syscalls and/or IPC
* [Getting started with Windows drivers - Windows drivers | Microsoft Docs](https://docs.microsoft.com/en-us/windows-hardware/drivers/gettingstarted)
* [Linux Device Drivers, Third Edition (LWN.net)](https://lwn.net/Kernel/LDD3)
* [Linux Device Drivers: Tutorial for Linux Driver Development (apriorit.com)](https://www.apriorit.com/dev-blog/195-simple-driver-for-linux-os)

### Bootstrapping

* General understanding of the process
* BootROM vs BootLoader vs platform/OS packages
  * [Introduction of Basic Input Output System (BIOS) - Geeks for Geeks](https://www.geeksforgeeks.org/introduction-of-basic-input-output-system-bios)
  * [UEFI (Unified Extensible Firmware Interface) and how is it different from BIOS - Geeks for Geeks](https://www.geeksforgeeks.org/uefiunified-extensible-firmware-interface-and-how-is-it-different-from-bios)
  * [Board support package (BSP) - Wikipedia](https://en.wikipedia.org/wiki/Board_support_package)

### I/O, Direct Memory Access (DMA)

* [I/O Interface (Interrupt and DMA Mode) - Geeks for Geeks](https://www.geeksforgeeks.org/io-interface-interrupt-dma-mode)

### Common Bus Protocols

* Basic familiarity
* UART
* I<sup>2</sup>C
* JTAG
* SPI

### Common Driver Stacks

* Basic familiarity
* USB
* Network
* Bluetooth

# Security and Exploitation

## Secure boot, Chain of Trust

* A secure boot architecture is a general concept with different implementations per chip vendor, platform requirements, etc based around the Chain of Trust methodology
  * Without an HSM, a physical device cannot be truly secure.  If HW cannot authenticate and control boot software, an attacker can create their own malicious boot software for the device.
* eFuse
  * Anti-rollback
  * [Efuse - Wikipedia](https://en.wikipedia.org/wiki/Efuse)
* Standard/proper crypto practices
  * Storage of secrets (eFuse, One Time Programmable memory (OTP), baked in silicon, hardware crypto engines + key store, etc)
  * Key generation practices
* Secure initialization concepts (sensitive info clearing, lockdown of dangerous devices, etc)
  * Each boot stage (BootROM, BootLoader 1, 2, etc) should clear any sensitive data that is not necessary for other stages and lock down/disable access to components/devices/HW that are not needed ASAP
* [Secure the Windows boot process - Windows security | Microsoft Docs](https://docs.microsoft.com/en-us/windows/security/information-protection/secure-the-windows-10-boot-process)
* [Secure Boot and Trusted Boot - Windows security | Microsoft Docs](https://docs.microsoft.com/en-us/windows/security/trusted-boot)
* [Secure Boot and Chain of Trust - KOAN (koansoftware.com)](https://koansoftware.com/secure-boot-and-chain-of-trust)

## Control Flow Integrity (CFI)

* [Control Flow Integrity - Wikipedia](https://en.m.wikipedia.org/wiki/Control-flow_integrity)
* Pointer signing
  * [ARM Pointer Auth - LLVM](https://lwn.net/Articles/718888)
  * [AARCH64 Pointer Auth - Linux Kernel](https://docs.kernel.org/arch/arm64/pointer-authentication.html)
* [Canaries/cookies - Wikipedia](https://en.wikipedia.org/wiki/Buffer_overflow_protection#Canaries)
* Checkpoint systems
* [Shadow stack - Wikipedia](https://en.wikipedia.org/wiki/Shadow_stack)
* Valid jump/code flow lookup tables

## Core Software Vulnerabilities

### Buffer Overflows

* Different usage/vulnerabilities that usually result from heap vs stack
* Memory massaging

### Integer Bugs

* Overflow/underflow
* Off-by-one

### ROP/JOP

* Defenses: [(Reference: CFI)](Control-Flow-Integrity-(CFI))
* [Return-oriented programming - Wikipedia](https://en.wikipedia.org/wiki/Return-oriented_programming)
* [Return-to-libc attack - Wikipedia](https://en.wikipedia.org/wiki/Return-to-libc_attack)
* [Return to libc - Geeks for Geeks](https://www.geeksforgeeks.org/information-security-return-to-libc)
* [Jump-Oriented Programming - Grades Fixer](https://gradesfixer.com/free-essay-examples/jump-oriented-programming)
* [NOP Slide](https://en.wikipedia.org/wiki/NOP_slide)

### Pointer Use After Free (UAF)

TODO...

### Type Confusion

TODO...

### Race Conditions

TODO...

### Improper Crypto Implementations

* Insecure handling of keys
* Insecure crypto operation usage

### Sensitive Information Leak

* Crypto keys/material
* Authentication credentials/passwords
* Pointer leak
  * Can lead to ASLR defeat by revealing the randomized base address, allowing attackers to create ROP/JOP chains
* DMA controllers
  * Can read/write wherever it has access to.  In other words, if the IO controller has unrestricted access (or poor restrictions), attackers can leverage it to read/leak sensitive information or inject data/code into other parts of the system.
* Insecure data
  * Unprotected/unsigned external input
    * User input
    * User files (images, documents, etc)
    * Serial bus
    * Network/socket
  * Unencrypted memory
* Indirect observations/side channels
  * Insecure compare functions (memcmp, strcmp, etc) vs const time compare
    * [Timing attack - Wikipedia](https://en.wikipedia.org/wiki/Timing_attack)
      * The Wiki example (as of writing) for constant time compare uses boolean logic to update the result\
(`result &= a == b`)\
to return a true/false statement. You can, alternatively, use bitwise operations\
(`result |= a ^ b`)\
to test equality\
(equal if `result == 0`).
* Side channel attacks/power analysis
  * Observations can be used to infer/derive crypto secrets
* Defenses:
  * CPU workload randonmness/noise
  * Internal shielding to prevent electric noise leakage
* [Youtube - RSA Power Analysis Side-Channel Attack - rhme2](https://www.youtube.com/watch?v=bFfyROX7V0s)
* [Youtube - Breaking AES with ChipWhisperer - Piece of scake (Side Channel Analysis 100)](https://www.youtube.com/watch?v=FktI4qSjzaE)
* Speculative execution attacks
  * Defenses:
    * [Retpoline: A Software Construct for Preventing Branch-Target-Injection - Google](https://support.google.com/faqs/answer/7625886)
    * [Retpoline: A Branch Target Injection Mitigation - Intel](https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/retpoline-branch-target-injection-mitigation.html)
  * [Meltdown - Wikipedia](https://en.wikipedia.org/wiki/Meltdown_(security_vulnerability))
  * [Spectre - Wikipedia](https://en.wikipedia.org/wiki/Spectre_(security_vulnerability))
  * [Row Hammer - Wikipedia](https://en.wikipedia.org/wiki/Row_hammer)
  * [Spoiler - Wikipedia](https://en.wikipedia.org/wiki/Spoiler_(security_vulnerability))
  * [Zenbleed - lock.cmpxchg8b](https://lock.cmpxchg8b.com/zenbleed.html)

## Fault Injection/"Glitching"

* Defenses
  * [(Reference: CFI)](Control-Flow-Integrity-(CFI))
  * Software read/write and compare redundancy
  * Software random delays and/or varying clock speed
  * Prefer halt/fault/infinite loop instead of NOP/NULL for padding out chunks of code/text
  * Default "closed" (locked out/unprivileged) state, reset/error out to closed/locked state
  * Phase Locked Loops (PLL's) can detect faults when it causes it to come out of locked state
  * Compare local clock to high frequency external clocks
  * Optical/Light Sensors in package can detect decapsulation
  * In-chip UVLO (undervoltage lockouts) or Brown-out Detection (BOD) circuitry
  * Turnable Replica Circuits (TRC's)
  * Dual CPU execution units and compare
* [Youtube - Hardware Power Glitch Attack (Fault Injection) - rhme2 Fiesta (FI 100)](https://www.youtube.com/watch?v=6Pf3pY3GxBM)
* [Youtube - exide: Glitching For n00bs](https://www.youtube.com/watch?v=KrcIZDLb-3Y)
* [Youtube - Implementing Practical Electrical Glitching Attacks](https://www.youtube.com/watch?v=irq-Y0LOIOc)
* [Youtube - REcon 2015 Glitching and Side Channel Analysis for All (Colin o Flynn)](https://www.youtube.com/watch?v=UnKV-0KC8ug)
* [Software-Based Fault Injection Countermeasures (Part 2/3) – NCC Group Research](https://research.nccgroup.com/2021/07/08/software-based-fault-injection-countermeasures-part-2-3)
* [Alternative Approaches for Fault Injection Countermeasures (Part 3/3) – NCC Group Research](https://research.nccgroup.com/2021/07/09/alternative-approaches-for-fault-injection-countermeasures-part-3-3)

## Additional References

* [Youtube - Guarding Against Physical Attacks: The Xbox One Story - Tony Chen, Microsoft](https://www.youtube.com/watch?v=U7VwtOrwceo)

## Reverse Engineering

* Binary reversing
  * Getting familiar with standard tools (Ghidra, IDA, Hopper, etc)
  * Techniques/tricks/tools that help with reversing like decompiler, analysis, debugging, etc
  * Obfuscation techniques
    * TODO...
* Basic board design
  * Component identification
  * Identifying chips and what their role may be
* Extracting binaries
  * Exploit => injected code => serial/com channel
  * Intercepting traffic from insecure com channel
  * Dumping flash chips

## Security Automation Tooling

* Automation tooling is not a fast fix solution.  While blindly throwing tools at software can yield some results, the best results come from consideration of threat models, high-risk software components, pros-cons of different automation tools, etc in order to precisely test the security promises and entry points of the system.
* Static analysis
* Undefined behavior sanitizer (UBSan, etc)
* Fuzzing
* Emulation

## Exploit/Rootkit Development

* Identifying potential entry points
  * Protocol/peripheral exploitation (USB, network stack, etc)
  * Custom/patched firmware
    * Running custom/unsigned FW (non-secure boot, glitching, etc)
    * Runtime patching vs persistent file patching
  * Malicious/crafted files/payloads
  * User space application/web browser vulnerabilities
    * Insecure deserialization
    * XML External Entities (XXE)
  * External web service vulnerabilities
    * XSS
    * Payloads/files from compromised services
* Chaining vulnerabilities in different software components to traverse the system/elevate privileges

## Attestation

* Attestation concepts
* Evading detections/forging attestation responses