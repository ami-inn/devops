# 3 — Virtual Machines & Virtualization

This document covers virtual machines (VMs), hypervisors, benefits of virtualization for companies, setup instructions for VirtualBox with Ubuntu, and an introduction to the Linux file system.

---

## 💻 What is a Virtual Machine?

A virtual machine (VM) is a software emulation of a physical computer that runs an operating system and applications just like a real computer. It allows multiple operating systems to run on a single physical machine by abstracting the hardware resources.

### Benefits of virtualization
- No separate physical hardware needed for each OS
- Multiple OS can run on the same physical hardware
- Better resource utilization
- Isolation between different OS instances
- Easy to create, delete, and manage OS instances

### Personal use benefits
- Learn and experiment with different operating systems
- No need to buy separate hardware for each OS
- Test applications on different OS without endangering the host OS

---

## 🔧 Hypervisors

A hypervisor, also known as a virtual machine monitor (VMM), is software that creates and manages virtual machines. It sits between the physical hardware and the virtual machines, allocating resources and ensuring isolation.

### How hypervisors work
- VirtualBox takes hardware resources from the host OS and allocates them to the guest OS
- Creates virtual CPU, virtual RAM, and virtual disk for each virtual machine
- You can only allocate resources that are available on the host OS
- Hardware resources are shared between host and guest OS
- Virtual machines are completely isolated from each other — if one crashes, others are unaffected

### Type 1 Hypervisor (Bare Metal)
- Runs directly on physical hardware
- More efficient with better performance
- Used in data centers and cloud computing
- **Examples**: VMware ESXi, Microsoft Hyper-V, Xen
- **Use cases**: Servers, data centers, cloud computing

### Type 2 Hypervisor (Hosted)
- Runs on top of a host OS
- Easier to set up and use
- Less efficient due to additional OS layer
- **Examples**: VirtualBox, VMware Workstation, Parallels Desktop
- **Use cases**: Personal use, development, testing

---

## 🏢 Business Benefits of Virtualization

### Key advantages for companies
- **Cost savings** — Reduced need for physical hardware lowers capital and operational expenses
- **Scalability** — Easily scale resources up or down based on demand
- **Disaster recovery** — Quick recovery from hardware failures or disasters through VM snapshots and backups
- **Testing and development** — Create isolated environments for testing new software without affecting production systems
- **Legacy application support** — Run older applications on modern hardware by virtualizing outdated operating systems
- **Improved resource utilization** — Better use of hardware resources by running multiple VMs on a single physical server
- **Flexibility** — Easily move VMs between physical hosts for load balancing and maintenance
- **Hardware abstraction** — OS is decoupled from hardware, allowing easier management and deployment

### Before vs. After virtualization
- **Without virtualization**: Companies need separate physical servers for each application or service, leading to higher costs and complexity. OS is tightly coupled with hardware.
- **With virtualization**: OS becomes a portable file that can be easily moved, copied, and managed across different physical machines. Enables backups of entire OS (including applications and data) as a single file. More secure, portable, and not dependent on specific hardware.

---

## ⚙️ Setting Up VirtualBox with Ubuntu

### Goal
Learn Linux using virtualization tools.

### Recommended tools
- **Windows users**: VirtualBox (best VM tool for learning Linux)
- **Mac users (M1/M2)**: UTM app or Parallels Desktop
- **Note**: VirtualBox needs more hardware resources

### Installation steps
1. Download VirtualBox from the Oracle website
2. Install VirtualBox on your system
3. Download Ubuntu ISO from the Ubuntu website
4. Create a new VM in VirtualBox
5. Allocate hardware resources to the VM (CPU, RAM, disk)
6. Attach the Ubuntu ISO to the VM
7. Start the VM and install Ubuntu OS
8. After installation, remove the ISO from VM settings
9. Start using your Ubuntu VM on VirtualBox

---

## 📁 Linux File System

### Structure overview
Linux uses a hierarchical tree structure with a single root directory.

### Windows vs. Linux
- **Windows**: No single root directory; each drive has its own root (C:\, D:\, etc.)
- **Linux**: Everything starts from a single root directory `/`

### Important directories
- `/` — Root directory (top of the hierarchy)
- `/home` — User home directories
- `/bin` — Essential command binaries
- `/sbin` — System binaries
- `/usr` — User programs and data
- `/usr/local` — Locally installed software
- `/lib` — Shared libraries and modules
- `/var` — Variable data files
/opt - optional software packages third party apps 
/etc - system configuration files
/tmp - temporary files
/dev - device files like hard drives printers mouse keyboard
/boot - boot loader files   never touch unless you know what you are doing
/proc - process and kernel information
/mnt - mount points for external devices for temporary mounting
/media - mount points for removable media
swap partition - used for virtual memory
used when physical ram is full
improves system performance
not part of file system hierarchy

