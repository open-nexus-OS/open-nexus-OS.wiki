# Open Nexus OS – Roadmap

A roadmap is more than a list of features.  
It is the story of how an idea becomes reality.

---

## ✅ Foundation Phase: Kernel & Core Services (2024–2025)

- [x] NEURON microkernel (capability-based, RISC-V only)
- [x] Kernel IPC and capability transfer model
- [x] Process-per-service architecture
- [x] Core services: samgrd, bundlemgrd, execd, policyd, vfsd
- [x] Host-first testing methodology
- [x] QEMU RISC-V bring-up with OpenSBI
- [x] Virtual filesystem and package filesystem
- [x] Policy engine and capability-based access control
- [x] Repository structure with modular recipes and build scripts
- [x] Containerized build environment (Podman)

**Outcome:** a working kernel, core services, and a foundation that proves the security model works.

---

## 🔨 Phase 1: UI Foundation & System Modules (2025–2026)

- [x] Window manager and compositor (windowd)
- [x] Basic rendering abstraction (CPU backend)
- [ ] Display and input services (fbdevd, inputd, hidrawd, touchd)
- [ ] Audio subsystem (audiod, mixer, ringbuffer)
- [ ] Power management (powerd, batteryd, thermald)
- [ ] Storage and content services (contentd, grantsd)
- [ ] Networking (virtionetd, netstackd)
- [ ] Sensor support (i2cd, spid, sensord)
- [ ] SystemUI with launcher and control center
- [ ] Basic package and update mechanism

**Outcome:** a minimal viable system that runs on RISC-V hardware and provides core user experience.

---

## 📲 Phase 2: Developer Experience (2026)

- [ ] Nexus DSL (declarative UI framework)
- [ ] Nexus Studio IDE integration
- [ ] Secure app sandboxing (capability manifests)
- [ ] Core SDKs and APIs for developers
- [ ] NexusGfx SDK (2D/3D rendering, GPU backends)
- [ ] Early app distribution concept
- [ ] Documentation and developer onboarding

**Outcome:** developers can build and deploy apps using modern, Rust-native tools.

---

## 🌐 Phase 3: Ecosystem & Expansion (2026–2027)

- [ ] Community-driven governance
- [ ] Accessibility and internationalization (i18n/l10n)
- [ ] Unified desktop, tablet, and mobile variants
- [ ] Extended RISC-V hardware support
- [ ] Distributed systems (DSoftBus hardening)
- [ ] Enterprise features: compliance and device management
- [ ] ML acceleration and NPU support

**Outcome:** a thriving ecosystem with apps, enterprise adoption, and cross-device capabilities.

---

## 🚀 Beyond

Open Nexus OS is a long-term bet:  
that computing should be **fast, efficient, secure by design, and free of legacy compromises**.

The roadmap will continue to evolve, shaped by contributors and partners who share this vision.