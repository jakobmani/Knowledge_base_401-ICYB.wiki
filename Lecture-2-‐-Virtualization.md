# What is Virtualization?
- “Virtualization (abbreviated v12n) is a series of technologies that allows dividing of physical computing resources into a series of virtual machines, operating systems, processes or containers”
- **Key idea:** Abstracting physical resources, allowing them to be shared or replicated in software.
- **Analogy:** Think of a large apartment building (physical server) divided into many individual apartments (virtual machines), each with its own utilities and inhabitants, but sharing the same underlying structure.

## Why virtualize? - Doing more with less, more flexibility
- **Resource Use:** Run many virtual machines on one physical computer to use hardware more efficiently.
- **Cost Savings:** Reduce the need for extra hardware, electricity, and cooling.
- **Flexibility:** Quickly create, change, or remove systems without waiting for new physical machines.
- **Isolation & Security:** Each virtual machine is separated, so problems in one don’t affect the others.
- **Disaster Recovery:** Virtual machines are easy to back up and restore, making recovery faster.

## Common use of virtualization today
- **Server Consolidation:** Run many virtual servers on one physical machine to save space and hardware.
- **Dev & Test Environments:** Quickly create isolated VMs for testing without touching the main system.
- **Cloud Computing (IaaS):** The tech behind services like AWS, Azure, and Google Cloud that let you rent virtual machines.
- **Desktop Virtualization:** Access a virtual desktop from any device (VDI).
- **Disaster Recovery:** Easily back up and restore full systems if something goes wrong.
- **Legacy App Support:** Run old operating systems or apps that need special hardware.
- **Security Sandboxing:** Safely run risky apps or browse the web in an isolated VM.

# Terminology

## Who is who in the virtual world?
- **Host Machine / OS:** The real physical computer and its operating system.
- **Guest Machine / OS (Virtual Machine):** A simulated computer that runs on the host, with its own fake CPU, RAM, disk, and OS.
- **Hypervisor (VMM):** The software that creates and manages virtual machines and sits between them and the real hardware.

## Types of Hypervisors
- **Type 1 Hypervisor (Bare-Metal):** Runs directly on the hardware with no host OS underneath.
  - Pros: Fast, secure, used in data centers.
  - Examples: VMware ESXi, Hyper-V, KVM.
- **Type 2 Hypervisor (Hosted):** Runs as a normal app on top of an existing OS.
  - Pros: Easy to set up, great for desktop use.
  - Examples: VirtualBox, VMware Workstation.

# Virtualization Methods

## Full Virtualization
- The hypervisor completely simulates the hardware.
- The guest OS doesn’t know it’s virtualized and runs normally.

## Paravirtualization
- The guest OS knows it’s running in a virtual environment.
- It communicates with the hypervisor using special calls for better performance.

## Hardware-Assisted Virtualization
- Uses CPU features (Intel VT-x, AMD-V) to make virtualization faster and more efficient.

## OS-Level Virtualization (Containers)
- Containers share the host OS kernel but have isolated user space.
- Great for running apps separately without full VMs.

## Emulation
- Simulates a completely different computer system.
- Allows running software built for another CPU type (e.g., ARM on x86).

# Full Virtualization

## How it works
- Hypervisor fakes all hardware, so the guest OS thinks it’s running on a real machine.

## Hardware Assistance
- Modern CPUs help speed this up with virtualization instructions.

## Pros
- Guest OS runs unmodified.
- Strong isolation between VMs.
- Can run different OS types.
- Good performance with hardware help.

## Cons
- Slower if hardware support is missing.
- Uses more CPU and RAM than lighter methods.
- Needs CPU support for best performance.

# Paravirtualization

## How it works
- The guest OS is modified to “know” it’s virtualized and talks directly to the hypervisor.

## Key idea
- Cooperation between guest OS and hypervisor = better speed.

## Pros
- Lower overhead and better performance than pure full virtualization.
- Uses system resources more efficiently.

## Cons
- Guest OS must be modified → not all OSes support this.
- More complex to set up.

# OS-Level Virtualization (Containers)

## How it works
- Containers share the host OS kernel but have isolated processes, file systems, and networking.

## Key idea
- Isolate applications, not whole operating systems.

## Pros
- Very fast startup and very lightweight.
- Great resource usage (no separate OS inside each container).
- Portable: “build once, run anywhere.”
- Ideal for microservices and CI/CD.

## Cons
- Less isolation than full VMs (shared kernel).
- All containers must use the same OS kernel.

# Emulation

## How it works
- Fully simulates another system’s hardware (often another CPU type).
- Guest instructions are translated for the host.

## Key idea
- Run software designed for completely different hardware.

## Pros
- Can run software for incompatible architectures (e.g., ARM on x86).
- Guest OS doesn’t need modification.
- Good for old/legacy software or retro games.

## Cons
- Very slow compared to virtualization.
- Heavy CPU usage.
- Used only when virtualization can’t work because the architectures differ.
- Not practical for cloud or large-scale server use.

# Security Issues

## Virtualization Security: A New Layer of Risk
- Virtualization hides the real hardware, which introduces new ways attackers can break in.
- Many VMs or containers share the same physical machine.
- If one system gets hacked, the impact can spread to all others on the same host.
- Knowing these risks is important to keep virtual environments secure.

## Common Virtualization Security Challenges
- **VM/Container Escape:** When an attacker breaks out of a VM/container and gains access to the host, the worst-case scenario.
- **Hypervisor Vulnerabilities:** Bugs in the hypervisor can affect all VMs since it controls everything.
- **Resource Exhaustion (DoS):** One VM uses too many resources (CPU/RAM), slowing down or starving others.
- **Management Plane Attacks:** Hacking the management tools gives full control over all VMs.
- **Insecure Images/Templates:** Using unsafe VM images can introduce vulnerabilities immediately.

# Security by Method

## Full Virtualization (Bare-Metal Hypervisors)
e.g., VMware ESXi, Hyper-V (Type 1)

**Architecture:** Runs directly on hardware; VMs are fully isolated.

**Key Risks:** Hypervisor bugs, VM escape.

### Pros
- Strong isolation between VMs.
- Smaller attack surface (hypervisor is minimal).
- Each VM can run any OS.

### Cons
- One hypervisor bug impacts every VM.
- Management tools become high-value attack targets.

## Full Virtualization (Hosted Hypervisors)
e.g., VirtualBox, VMware Workstation (Type 2)

**Architecture:** Hypervisor runs as a program on top of a host OS.

**Key Risks:** Host OS vulnerabilities, VM escape, flaws in the hypervisor app.

### Pros
- Good isolation between VMs.
- Can use host OS security tools (antivirus, firewall).

### Cons
- Larger attack surface (host OS + hypervisor).
- Host OS bugs affect all VMs.
- Worse isolation than Type 1.

## OS-Level Virtualization (Containers)
e.g., Docker, Kubernetes

**Architecture:** Containers share the host kernel.

**Key Risks:** Shared kernel exploits, container escape, insecure container images.

### Pros
- Very small attack surface per container.
- Fast updates and deployment.
- Lightweight and efficient.

### Cons
- Weaker isolation (shared kernel = single point of failure).
- A kernel exploit affects all containers.
- Relies heavily on secure, trusted images.

## Emulation

**Architecture:** Emulates an entire different hardware system.

**Key Risks:** Slow performance, emulator software vulnerabilities.

### Pros
- Strong isolation from the host because everything is translated.
- Run software built for totally different hardware (e.g., old/legacy systems).

### Cons
- Very slow compared to virtualization.
- Not good for secure, multi-tenant environments.
- If the emulator has a bug, the guest may exploit it.

# What is the “best” (most secure) method?

## 1. Physical Hardware
- Best isolation, but not efficient.

## 2. Full Virtualization (Type 1)
- Highest isolation of all methods.
- Best for cloud and multi-tenant setups.
- Very small attack surface.

## 3. Full Virtualization (Type 2)
- Less secure because it depends on the host OS.
- Larger attack surface.

## 4. OS-Level Virtualization (Containers)
- Lowest isolation because all containers share the same kernel.
- Needs strong host security and trusted images.

## 5. Emulation
- Mostly for special cases, not general infrastructure.
- Too slow for most production use.

# Mitigating Virtualization Security Risks
- **Patch Management:** Keep hypervisors, hosts, VMs, and containers updated.
- **Secure Configuration:**
  - Use least privilege.
  - Turn off unused features/ports.
  - Use strong access controls.
- **Network Segmentation:** Separate management networks, guest networks, and host networks.
- **Secure Images/Templates:** Use trusted images and scan them for vulnerabilities.
- **Monitoring & Logging:** Watch for strange activity, escapes, or resource abuse.
- **Guest Hardening:** Apply good security settings inside each VM/container.
- **Hypervisor/Host Hardening:** Follow vendor best practices and remove unnecessary software.