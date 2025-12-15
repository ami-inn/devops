# 2 — What is an Operating System (OS)?

This file explains the fundamentals of operating systems: what they are, how they manage hardware and software, key responsibilities (process, memory, storage, I/O), types of OS, and a short history of Unix/Linux.

---

## 🧩 Basic definition
- An operating system (OS) is system software that manages computer hardware and software resources and provides common services for computer programs.
- The OS acts as an intermediary between users/apps and the computer hardware.

Examples from the notes:
- Hardware of a computer: CPU, memory (RAM), storage, I/O devices (keyboard, mouse, monitor).
- Apps (e.g., Chromium) don't talk to hardware directly — they use the OS which accesses CPU, memory and I/O on their behalf.

---

## 🔁 Core tasks of an OS
- **Resource allocation & management**
- **Process management**
	- A process is a small unit of a program in execution; each process has its own memory space.
	- One CPU core can execute one process at a time; the CPU switches between processes fast enough that multitasking appears concurrent.
	- Multicore CPUs (dual-core, quad-core) allow more processes to be handled truly in parallel.

---

## 🧠 Memory management
- OS allocates RAM to processes and manages memory usage.
- RAM is limited; the OS swaps memory between RAM and disk when needed.
- Memory swapping unloads inactive apps from RAM to disk and loads active apps from disk to RAM — this takes time and can slow the system.

---

## 💽 Storage & file system
- Secondary storage (HDD/SSD) persists data long-term; active data is in RAM while working.
- Saving a file (e.g., in VS Code) writes data from RAM to disk; OS manages read/write operations.
- File system management organizes files/folders hierarchically and enforces access control and permissions (e.g., user1 should not access user2 files).

---

## 🖥️ User interfaces
- GUI — graphical user interface (windows, icons, menus).
- CLI — command line interface (terminal/shell, text-based).
- Many OS provide both GUI and CLI.

---

## 🔌 I/O devices & drivers
- Input devices: keyboard, mouse, scanner, microphone.
- Output devices: monitor, printer, speakers.
- Device drivers are software components that enable the OS to communicate with hardware devices; OS includes common drivers and uses them to interact with hardware.

---

## 🔐 Security & networking
- Manages user authentication and access control.
- Protects against malware and unauthorized access.
- Provides networking capabilities and handles protocols and connections.

---

## 🗂️ Types of operating systems
- Batch OS
- Multi-user OS
- Time-sharing OS
- Distributed OS
- Network OS
- Real-time OS
- Mobile OS
- Desktop OS
- Server OS
- Embedded OS
- Virtualized OS
- Cloud OS

---

## 🧱 OS internals: kernel & application layer
- **Kernel** — the core component (loads first). It manages hardware resources, provides essential services, and runs continuously while the computer is on. Kernel subsystems include device drivers and other modules.
- **Application layer** — sits on top of the kernel. Different distributions/share different application layers (Ubuntu, Mint, CentOS, Debian) while often using the same kernel (Linux). Windows and macOS have different kernels (macOS uses Darwin).

---

## 🖧 Server operating systems
- Designed to manage network resources and provide services to multiple users (examples: Ubuntu Server, CentOS, RHEL, Windows Server).
- Features: robust security, scalability, remote management, support for server apps (web, DB servers).
- Typically no GUI and optimized for performance and reliability — used in data centers and hosting.

---

## 📜 Unix, POSIX, and Linux history
- Unix: developed in the 1970s at Bell Labs — multi-user, multitasking OS written in C and portable across hardware.
- POSIX: Portable Operating System Interface — a set of standards to maintain compatibility between OS.
- Linux: developed by Linus Torvalds in 1991; grew in parallel with Unix and is POSIX-compatible. Many OS (Linux distros, Android) use the Linux kernel. Unix source is not freely available; Linux and macOS are POSIX-compliant.

---

## 📦 Original notes (raw)
The original content is preserved below exactly as it appeared, so nothing is lost.

````
what is operating system
hardware of computer
cpu memory storage I/0 devices

An operating system (OS) is system software that manages computer hardware and software resources and provides common services for computer programs. The OS acts as an intermediary between users and the computer hardware.
if you want to use chromium browser on your computer
it access cpu memory to processs the data 
mouse and keyboard to take input from user

app dont know how to talk to hardware directly
apps cant installed directly on hardware
os is installed on hardware
apps are installed on os
os manages hardware resources for apps
os is the intermediary between hardware and apps
translator between hardware and apps
isolates the contents of different apps

tasks of an os
resource allocation and management
process management
process -= a small unit of a program in execution , each process has own memory space
1 cpu means 1 process at a time
1cpu can process only 1 task at a time
cpu switches between processes very fast that we dont notice
multitasking - multiple processes running at the same time
dual core cpu - 2 cpu cores
quad core cpu - 4 cpu cores
more cores means more processes can be handled at the same time

memory management
os allocates memory to different processes
ram = random access memory
every app nees some data to run
os allocates ram to different apps
os manages memory usage
ram is limited to computer
os swaps memory between applications
one app becomes inaactive new one gets resources'
slow down the computer if too many apps are running

memory swapping
unload inactive apps from ram to disk
load active apps from disk to ram
that process is called memory swapping it takes some time as well

storage management
secondary storage - hard disk ssd
persisting the data long term
ex u use vs code to write code
you save the code to disk
active data is in ram
when u save code its written to disk
os manages reading writing data to disk
we can save files folders on disk

file system management
os manages files and folders on disk
organizes data in hierarchical structure
provides access control and permissions
ex user1 should not access user2 files
os enforces these permissions
user interface management
os provides user interface to interact with system
gui - graphical user interface
windows icons menus
cli - command line interface
text based interface
terminal shell
os provides both gui and cli interfaces

management of i/o devices
i/o devices - input output devices
input - keyboard mouse scanner microphone
output - monitor printer speakers
os manages communication between i/o devices and apps
device drivers - software components that allow os to communicate with hardware devices
os includes device drivers for common hardware
os uses drivers to interact with hardware
types of operating systems

security and networking
manages user authentication and access control
protects against malware and unauthorized access
provides networking capabilities for communication between devices
handles network protocols and connections

types of operating systems
batch operating systems
multi user operating systems
time sharing operating systems
distributed operating systems
network operating systems
real time operating systems
mobile operating systems
desktop operating systems
server operating systems
embedded operating systems
virtualized operating systems
cloud operating systems 


how an os made
kernel - core component of os
this part load first 
heart of os
manages hardware resources
provides essential services to other parts of os
different os have different kernels
device drivers - software modules that allow os to communicate with hardware devices
kernal start the process for app
allocates resources to app
kernal is a program that runs at all times when computer is on
consist of device drivers and other modules

application layer
top of kernel
ubuntu os mint centos debian differnt application layer but same kernel linux kernel
windows application layer differnt from linux application layer
android also based on linux kernel
linux kernel is widely used in many os
macos and ios are based on darwin kernel

server operating systems
designed to manage network resources and provide services to multiple users
examples - ubuntu server, centos, red hat enterprise linux (rhel), windows server
features - robust security, scalability, remote management, support for server applications (web servers, database servers)
used in data centers, web hosting, enterprise environments
more lightweight than desktop os
no gui
optimized for performance and reliability
componetns hardware - linux kernel  - android - userapps  
each os has different application layer but same linux kernel
linux and windows and server distributions
client os gui and io devices
server os no gui optimized for performance

unix 
codebase for many modern os
developed in 1970s at bell labs
multi user multitasking os
developed in c programming language
portable across different hardware platforms
influenced development of linux and bsd
to keep them compatible with unix standards
posix standards - portable operating system interface
set of standards for maintaining compatibility between os
linux wall developed in parellel with unix
created by linus torvalds in 1991
no source code of unix is not freely available
both linx and macos both posix compliant
````
