# High-Level Statistics
* MemTotal: Total usable ram (i.e. physical ram minus a few reserved bits and the kernel binary code)
* MemFree: Is sum of LowFree+HighFree (overall stat)
* MemShared: 0; is here for compat reasons but always zero.
* Buffers: Memory in buffer cache. mostly useless as metric nowadays
* Cached: Memory in the pagecache (diskcache) minus SwapCache
* SwapCache: Memory that once was swapped out, is swapped back in but still also is in the swapfile (if memory is needed it doesn't need to be swapped out AGAIN because it is already in the swapfile. This saves I/O)

# Detailed Level Statistics
## VM Statistics

VM splits the cache pages into "active" and "inactive" memory. The idea is that if you need memory and some cache needs to be sacrificed for that, you take it from inactive since that's expected to be not used. The vm checks what is used on a regular basis and moves stuff around.

When you use memory, the CPU sets a bit in the pagetable and the VM checks that bit occasionally, and based on that, it can move pages back to active. And within active there's an order of "longest ago not used" (roughly, it's a little more complex in reality). The longest-ago used ones can get moved to inactive. Inactive is split into two in the kernel. Some have it three.

* Active: Memory that has been used more recently and usually not reclaimed unless absolutely necessary.
Inact_dirty: Dirty means "might need writing to disk or swap." Takes more work to free. Examples might be files that have not been written to yet. They aren't written to memory too soon in order to keep the I/O down. For instance, if you're writing logs, it might be better to wait until you have a complete log ready before sending it to disk.
* Inact_clean: Assumed to be easily freeable. The kernel will try to keep some clean stuff around always to have a bit of breathing room.
* Inact_target: Just a goal metric the kernel uses for making sure there are enough inactive pages around. When exceeded, the kernel will not do work to move pages from active to inactive. A page can also get inactive in a few other ways, e.g. if you do a long sequential I/O, the kernel assumes you're not going to use that memory and makes it inactive preventively. So you can get more inactive pages than the target because the kernel marks some cache as "more likely to be never used" and lets it cheat in the "last used" order.
Memory Statistics
* HighTotal: is the total amount of memory in the high region. Highmem is all memory above (approx) 860MB of physical RAM. Kernel uses indirect tricks to access the high memory region. Data cache can go in this memory region.
* LowTotal: The total amount of non-highmem memory.
* LowFree: The amount of free memory of the low memory region. This is the memory the kernel can address directly. All 

* kernel datastructures need to go into low memory.
* SwapTotal: Total amount of physical swap memory.
* SwapFree: Total amount of swap memory free.
* Committed_AS: An estimate of how much RAM you would need to make a 99.99% guarantee that there never is OOM (out of memory) for this workload. Normally the kernel will overcommit memory. That means, say you do a 1GB malloc, nothing happens, really. Only when you start USING that malloc memory you will get real memory on demand, and just as much as you use. So you sort of take a mortgage and hope the bank doesn't go bust. Other cases might include when you mmap a file that's shared only when you write to it and you get a private copy of that data. While it normally is shared between processes. The Committed_AS is a guesstimate of how much RAM/swap you would need worst-case.


# Linux Training
## Cross development toolchains
Pre-compiled toolchains 
Toolchain generation tools 
* Crosstool-ng :Crosstool-NG is a versatile (cross) toolchain generator. It supports many architectures and components and has a simple yet powerful menuconfig-style interface. crosstool-NG is really targeted at building toolchains, and only toolchains. It is then up to you to use it the way you want.
* Buildroot 
Installing a pre-compiled toolchain 

## The Linux Boot 
* Booting Linux using u-boot 
* ROM boot loader initialises essential hardware
* It locates the (First Stage Boot Loader) FSBL, copies it to ram and then passes control to it. 
* Second Stage Boot Loader (SSBL) is copied to ram, FSBL then passes control to the second stage boot loader. (By 'Passes Control' we mean previous program ceases to exit, i.e. not a call from the first stage)
* The second stage Boot Loader (normally uboot) will decompress the kernel and device tree and load into ram and then start the kernel and pass it the boot arguments.
* The kernel parses the passed parameters, looks for the root file system, mounts that file system and then launches the init system (pid 0).

## Linux kernel parameters 
See [here](https://www.kernel.org/doc/html/v4.14/admin-guide/kernel-parameters.html) for details
### The Linux startup sequence 
#### The SystemV initialization system 

## Booting Linux through the network using TFTP and NFS 
* Set up a TFTP server
* * sudo apt-get update && sudo apt-get install xinetd tftpd tftp
* * Create file `/etc/xinetd.d/tftp' with the following contents:

Create file `/etc/xinetd.d/tftp' with the following contents:

service tftp  
{  
     protocol = udp  
     port = 69  
     socket_type = dgram  
     wait = yes  
     user = nobody  
     server = /usr/sbin/in.tftpd  
     server_args = /tftpboot  
     disable = no  
}  
 
* Create directory `/tftpboot/' (this matches the `server-args' above) and set its permissions:
* $ sudo mkdir /tftpboot/
* $ sudo chmod -R 777 /tftpboot/
* $ sudo chown -R nobody /tftpboot/
* Restart the `xinetd' service:
* $ sudo service xinetd restart
* In uboot
* * set serverip <host_pc_ip_address>
* * saveenv
* * Next modify U-Boot's boot command to boot via TFTP:
* * set origbootcmd "$bootcmd"
* * set bootcmd "dhcp: tftp ${kernel_addr} ${serverip}:Image; tftp ${fdt_addr} ${serverip}:yourdevicetree.dtb; booti ${kernel_addr} - ${fdt_addr}"
* * saveenv

## Booting from NFS
* Beaglebone example
* setenv ipaddr 192.168.0.250
* setenv serverip 192.168.0.251
* tftpboot 0x80F80000 am335x-boneblack.dtb
* tftpboot 0x80007FC0 uImage-BBB
* setenv bootargs console=ttyO0,115200n8 root=/dev/nfs rw nfsroot=192.168.0.251:/home/cpeacock/export/rootfs ip=192.168.0.250:::::eth0
* bootm 0x80007FC0 - 0x80F80000


### Other examples
* bootargs = "earlycon console=ttyPS0,115200 init_call_debug ignore_loglevel debug debug_locks_verbose=1 root=/dev/nfs nfsroot=192.168.10.xxx:/home/xxxxxx/NFS_MOUNT_POINT,tcp ip=192.168.10.xx rw vt.global_cursor_default=0 modprobe.blacklist=bad_driver sched_debug mminit_loglevel=4 loglevel=8 clk_ignore_unused";
        stdout-path = "serial0:115200n8";


## Creating the embedded Linux kernel
* Downloading stable source code 
* Getting a tarball 
* Using GIT 
* Configuring the kernel 
* Compiling the kernel and its modules 
* Modules delivered in-tree 
* Out-of-tree modules 

## Installing the kernel and the modules 
* Configuring and compiling a target kernel for a target board, raspberry Pi example 
* * cp arch/arm/configs/bcmrpi_cutdown_defconfig .config
* * Then configure the kernel build
* * make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabi- oldconfig
* * Optional: Customise the build using menuconfig
* * make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabi- menuconfig
* * Then run the compilation
* * make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabi- -k
* Questions: How are modules named


## Linux kernel programming and debugging
### Development in the Linux kernel 
* Memory allocation 
* * The Buddy allocation system is an algorithm in which a larger memory block is divided into small parts to satisfy the request. This algorithm is used to give best fit. The two smaller parts of block are of equal size and called as buddies. In the same manner one of the two buddies will further divide into smaller parts until the request is fulfilled. Benefit of this technique is that the two buddies can combine to form the block of larger size according to the memory request.
* * * coalescing is defined as how quickly adjacent buddies can be combined to form larger segments this is known as coalescing. For example, when the kernel releases the C1 unit it was allocated, the system can coalesce C1 and C2 into a 64kb segment. This segment B1 can in turn be coalesced with its buddy B2 to form a 128kb segment. Ultimately we can end up with the original 256kb segment.
* * Slab Allocation is a second strategy for allocating kernel memory is known as slab allocation. It eliminates fragmentation caused by allocations and deallocations. This method is used to retain allocated memory that contains a data object of a certain type for reuse upon subsequent allocations of objects of the same type. In slab allocation memory chunks suitable to fit data objects of certain type or size are preallocated. Cache does not free the space immediately after use although it keeps track of data which are required frequently so that whenever request is made the data will be reached very fast. Two terms required are associated with this method:
* * * Slab – A slab is made up of one or more physically contiguous pages. The slab is the actual container of data associated with objects of the specific kind of the containing cache.
* * * Cache – Cache represents a small amount of very fast memory. A cache consists of one or more slabs. There is a single cache for each unique kernel data structure.
* Free page management 
* Normal memory allocation 
* Virtual memory allocation 
* Huge allocations 

Linked lists 
Debug tools 
Exercise: Writing the "hello world" kernel module 
Exercise: Adding a driver to kernel sources and configuration menu 
Exercise: Using module parameters 
Exercise: Writing interdependent modules using memory allocations, reference counting and linked lists 


Second Day 
Kernel multi-tasking 2.5 hours 
Task handling 
Concurrent programming 
Kernel threads 
High Resolution Timers 
Exercise: Fixing race conditions in the previous lab with mutexes 

Linux Kernel Tracing and Profiling 2.5 hours 
The Kernel tracing infrastructure 
o Tracepoints 
o The ftrace function tracer 
o Kprobes 
o Event tracers 
Debugging the kernel using traces 
Exercise: Analyze kernel behavior using static and dynamic traces 
Performance monitoring in the Linux kernel 
o Perfcounters 
o Perf events 
Exercise: Use perf to analyse kernel and program performances 

Introduction to Linux drivers 2 hours 
Accessing the device driver from user space 
Driver registration 
Exercise: Step by step implementation of a character driver: •driver registration (major/minor reservation) and device special file creation (/dev) 

Third Day 
Driver installation and device access 2 hours 
Kernel structures used by drivers 
Opening and closing devices 
Exercise: Step by step implementation of a character driver: •Implementing open and release 
Driver I/O functions 2.5 hours 
Data transfers 
Controlling the device 
Mapping device memory 
Exercise: Step by step implementation of a character driver: 
•Implementing read and write •Implementing ioctl •Implementing mmap 
Synchronous and asynchronous requests 2.5 hours                  

Task synchronization 
o Sleeping in the kernel 
o Wait Queues 
Synchronous request 
Asynchronous requests 
Exercise: implementation of a pipe-like driver: •implementing waiting and waking •adding non-blocking, asynchronous and multiplexed operations (O_NONBLOCK, SIGIO, poll/select) 

Fourth Day 
Input/Output and interrupts 2 hours 
Memory-mapped registers 
Interrupts 
Gpios 
Exercise: Polling gpio driver with raw register access 
Exercise: Interrupt-based gpio driver with raw register access 
Exercise: gpio driver using the gpiolib 
Busses 2.5 hours 
The Platform bus 
o Device declaration using the device tree 
o Driver registration 
The PCI bus 
o I/O Ports and I/O Memory 
o PCI configuration space 
o Driver registration 
o Initializing a PCI device (enabling the device, accessing the resources) 
Exercise: implementing a platform driver 
Linux Driver Model 2.5 hours 
Linux Driver Model Architecture 
o Overview 
o Classes 
o Busses 
Hot plug management 
o Plugging devices 
o Removing devices 
Writing udev rules 
Exercise: Writing a custom class driver 
Exercise: Writing a misc driver 

Fifth Day 
DMA 2 hours 
Direct Memory Access 
o DMA scenarios 
o Buffer access 
DMA programming 
o Bus master DMA 
o Slave DMA 
Memory barriers 
USB Drivers 4 hours 
The USB bus 
o USB devices 
o USB descriptors 
o USB endpoints 
o USB requests 
User view of the USB bus and devices 
USB device drivers 
o Hotplug 
o Communicating with devices through URBs 
Exercice: Writing a basic usb device driver using URBs 
Exercice: Writing an usb device driver using synchronous request management 
Embedded file systems 1 hour 
Storage interfaces 
o Block devices 
o MTD 
Flash memories and Linux MTDs 
o NOR flashes 
o NAND flashes 
o ONENAND flashes 
The various flash file system formats 
o JFFS2, YAFFS2, UBIFS 
Flashing the file system 
Exercise: Building JFFS2, YAFFS2 or UBIFS file systems

