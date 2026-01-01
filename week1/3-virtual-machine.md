

virtual machine

what is a virtual machine?
A virtual machine (VM) is a software emulation of a physical computer that runs an operating system and applications just like a real computer.
It allows multiple operating systems to run on a single physical machine by abstracting the hardware resources.

with vitualization
no seperate physical hardware needed for each os
multiple os can run on same physical hardware
better resource utilization
isolation between different os instances
easy to create, delete, and manage os instances

hypervisor
A hypervisor, also known as a virtual machine monitor (VMM), is software that creates and manages virtual machines.
It sits between the physical hardware and the virtual machines, allocating resources and ensuring isolation.
hypervisors out there
vitual box oracle vmware open source
virtualbox takes hardware resources from host os and allocates them to guest os
create virtual cpu,virtural ram virtual disk for each virtual machine
you can only give resoruces that are available on host os
hardware resources are shared between host and guest os
virtual machiens are completely isolated from each other meaning if one crashes others are unaffected

benefits of vm
learn and experiment with different os
you dont need to buy separate hardware for each os also dont endanger host os
test app on different os

type 1 vs type 2 hypervisor
type 1 hypervisor runs directly on physical hardware
also called bare metal hypervisor
more efficient better performance
used in data centers cloud computing
examples - vmware esxi microsoft hyper-v xen
use for servers data centers cloud computing

type 2 hypervisor runs on top of host os
easier to set up and use
less efficient due to additional layer
examples - virtualbox vmware workstation parallels desktop
use for personal use development testing
cloud platforms and virtualization


what are the benefits for companies using virtualization ?
cost savings - reduced need for physical hardware lowers capital and operational expenses
scalability - easily scale resources up or down based on demand
disaster recovery - quick recovery from hardware failures or disasters through VM snapshots and backups
testing and development - create isolated environments for testing new software without affecting production systems
legacy application support - run older applications on modern hardware by virtualizing outdated operating systems
improved resource utilization - better use of hardware resources by running multiple VMs on a single physical server
flexibility - easily move VMs between physical hosts for load balancing and maintenance
abstraction of the os from hardware - easier management and deployment of applications across different environments
without virtualization companies would need to maintain separate physical servers for each application or service leading to higher costs and complexity
os is tightly coupled with hardware
virtualization decouples os from hardware allowing greater flexibility and efficiency in it operations
with virtualization  os as a portable file that can be easily moved copied and managed across different physical machines
you can have backup of entire os including applications and data as a single file
secure very easily
portable
not dependent on specific hardware

install virtual box hypervisor
setup ubuntu vm on virtual box

goal is to learn linux
virtualbox is best vm tool for windows users to learn linux
needs more hardware resources
if you are on mac use utm app or parallels desktop for m1 macs

first download virtual box from oracle website
install virtual box
download ubuntu iso from ubuntu website
create new vm in virtual box
allocate hardware resources to vm
attach ubuntu iso to vm
start vm and install ubuntu os
after installation remove iso from vm settings
start using ubuntu vm on virtual box

linux file systems