# Open Nexus OS  

Most operating systems inherit decades of legacy.  
We chose a different path: to start fresh.  

**Open Nexus OS** is an open-source operating system built on a Rust-based Redox microkernel, designed to break down ecosystem barriers.  
One OS. Many devices. Across an open ecosystem.  

---

## Why It Matters  

- **Microkernel in Rust** – security and performance by design  
- **Adaptive interface** – the same OS across desktop, mobile, and beyond  
- **Modular architecture** – every service independent, every layer open  
- **Open hardware first** – with RISC-V as the foundation for sovereignty  
- **Business-friendly** – Apache 2.0 license, open to everyone  

This is not another Linux distribution.  
It is a rethink of what an OS can be.  

---

## Current Status

We have moved beyond the proof-of-concept milestone.  
The foundation is built and working:

**Kernel & Core Architecture:**
- NEURON microkernel with capability-based security
- Kernel IPC and capability transfer model
- Process-per-service isolation
- QEMU RISC-V bring-up with OpenSBI
- Host-first testing methodology

**Core Services:**
- Service manager (samgrd)
- Bundle manager (bundlemgrd)
- Process spawner (execd)
- Policy engine (policyd)
- Virtual filesystem (vfsd)
- Package filesystem (packagefsd)

**UI Foundation:**
- Window manager and compositor (windowd)
- Basic rendering abstraction
- SystemUI with launcher and control center

**Developer Experience:**
- Containerized build environment
- Deterministic testing and CI gates
- Clear project structure and documentation

The foundations are solid. The next step is to expand the system modules and build the developer ecosystem.

---

## Get Involved  

This project is open from day one — for developers, designers, testers, and visionaries.  

- [Contributing Guide](Contributing)  
- [Community Discussions](https://github.com/orgs/open-nexus-OS/discussions)  
- Discord community (see website for invite)  
- Or write directly: **jenning@open-nexus-os.io**  

---

## License  

Open Nexus OS is released under **Apache 2.0** – open for individuals, startups, and enterprises.  

---

## Website  

[https://open-nexus.netlify.app/](https://open-nexus.netlify.app/)  

---

> *The people who are crazy enough to think they can change the world are the ones who do.*  
