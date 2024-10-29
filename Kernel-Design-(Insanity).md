# UPDATE (Oct. 28th, 2024)
reduceOS' kernel sucks, so I'm rewriting it here: [Hexahedron](https://github.com/sasdallas/Hexahedron)
This page likely WON'T be updated when I finish (because I'll forget). A branch of the old reduceOS kernel, its bugs, and what needs to be fix will be available when completed, however.

# Kernel Design
This page discusses reduceOS' kernel design, how it's structured, what parts are ~~stolen~~ good, what parts need to be fixed, etc.

It might not be useful to take this as an OSdev tutorial, but if you're trying to learn a more complex problem I would love to have my information on it help you out, but do keep in mind - I'm not too experienced, and some info might be wrong. If you're trying to copy reduceOS' or whatever the implementation was sourced from exactly with adaptations, you might want to read up on this.

I'll try to go through all the hacks and such that were implemented, how things work, etc.

I hope this is a useful resource.

## Basic Design
**This page was last updated on September 3rd, 2024. Please check the kernel version before using this code.**\
The reduceOS kernel is designed to be "modular", that was its purpose. Swap a few features there, change applications here, etc.

The kernel itself is slowly shifting to a more architecture independent style, starting with `x86_64` support, but that won't be for a while. Let's discuss some of the basic parts:

**Filesystem**\
The kernel uses a filesystem structure that is like 1/2 POSIX compliant. The devices are mapped into the /device/ directory instead of the /dev/ (however I will probably add a symlink).

/usr/ is present, and /bin/ is too. But some directories can be modified. reduceOS is not geared towards POSIX compatibility, or UNIX similarity. That's not how I envisioned my OS.

That being said, I will add compatibility features as needed. Porting software is crucial!

**Processes**\
We use signals with Newlib, and these signals are 100% Linux compliant, for the most part. The signals sent will match exactly, but as the signals system is untested and in beta, they might not work.

Otherwise, applications do not depend on the process scheduler. If you're curious about inner workings, check out the page of it.

**Memory Management**\
reduceOS uses a physical and virtual memory allocator that are both probably garbage, but they'll work. Regions of memory can be initialized or deinitialized to mark them as allocatable, and the PMM uses the classic bitset design popularized by BrokenThorn Entertainment (*see why fact checkers say this false*)

The internal heap allocator used by the kernel is called liballoc, it is open source and free. You can find a hosted copy of it [here](https://github.com/blanham/liballoc/tree/master).

The allocator C processes use is Newlib specific, but it relies on `sbrk` which, for us, works like so:
1. `sbrk()` tricks the process into having a bigger heap space
2. When the process tries to write to that heap space, it will cause a page fault. Page faults triggered by processes are caught by a good OS kernel and the process is sent a SIGSEGV signal to show it segfaulted. But in this case, reduceOS recognizes that the process is writing to a protected page and automatically maps more stack and returns.

How does it return from a page fault? Dunno. Userspace is weird!

 

**Graphics**\
Surprisingly, the graphics implementation in reduceOS is (for the most part) abstractized. The terminal driver needs work though, specifically in calling exposed functions by the graphics handler and not relying on modes.

The terminal/console driver that is shown on startup is handled by one of my favorite files in reduceOS, `terminal.c`. This file has been with us since VGA text mode and is still chugging!

Graphics itself is usually pretty hands off to reduceOS, and besides some specific functions like `terminalUpdateTopBarKernel` which relies on the terminal driver itself, it's usually pretty good.

VESA itself, on the other hand, isn't that great. It does have a system that allows reduceOS to boot (albeit stretched) on a normal PC by trying to find any good modes, but is pretty hardwired and hardcoded.

I would like to try to support a GRUB-passed framebuffer, but unfortunately, the days are not today.

**Modules**
Go read the README file.

**ELF**
Read the OSdev wiki