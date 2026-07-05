# HyperOS Ports for Xiaomi 13 Lite (ziyi)
 
Custom HyperOS/MIUI ports and Android modding tools for the Xiaomi 13 Lite (codename **ziyi**) — a device with no official global ROM support. Maintained since April 2025, distributed through my Telegram channel [Berloga](https://t.me/brezyck) and [brizz.uz](https://brizz.uz).
 
> **Why this exists:** Xiaomi's official update support for the 13 Lite is limited — the device never officially received the newest HyperOS/Android versions. These ports (adapted from CN donor builds) give owners a clean, debloated, up-to-date system with everything working: camera, NFC, banking apps and all.
 
---
 
## 📦 Releases
 
| Build | Android | Highlights |
|---|---|---|
| **Smooth HyperOS 3 by brizz** | 16 | Custom optimized build — my most refined release |
| **HyperOS 3.0.7.0** | 16 | Leica Camera 6, 90 Hz in all apps, custom TSK profiles for RAM management, launcher smoothness edits, integrity fix |
| **HyperOS 3.0.2.0** | 16 | Debloated, overlays fixed, camera + NFC working, root via KernelSU Next / SukiSU Ultra |
| **HyperOS 3.0** | 15 | First Android 15-based port for ziyi |
| **HyperOS 2.0.4.0 (CN → Global-friendly)** | 15 | Camera fully working, debloated, performance tweaks |
 
Each release ships with one-click Windows install scripts (fastboot `.bat` flashing with data format) so non-technical users can install without touching the command line.
 
## 🔧 What the work actually involves
 
- **Port bring-up:** adapting HyperOS builds from donor devices (**Xiaomi 13, Xiaomi 12 Lite, Xiaomi 15**) to ziyi — firmware, vbmeta handling, overlay fixes. Each donor has different hardware, so every port means fixing what breaks: camera stack, display overlays, sensors
- **Cross-OEM experiment:** attempted a **ColorOS port** (Oppo's OS) to ziyi — unsuccessful, but digging through a completely foreign OEM's system taught me more about Android's vendor/system separation than any working port did
- **Camera:** getting the full camera stack working, including porting the **Leica Camera 6 app from the Xiaomi 15 Ultra** as a universal APK (124 MB standalone port)
- **Play Integrity fixes** so banking apps and Google services pass on an unlocked, modified device
- **NFC bring-up** with root solutions (KernelSU Next, SukiSU Ultra)
- **Debloating & performance:** removing CN bloatware, custom TSK profiles for RAM management, launcher smoothness edits, 90 Hz unlocked in all apps
- **Magisk modules:** wrote a signature-verification disabler for HyperOS 2.0.4.0 and a theme-reset fix module (`chmod 731` permissions fix)
- **User support:** installation guides, bug tracking through channel comments and PMs, iterative updates based on user reports
## 📊 Reach
 
- Release posts reach **300–580+ views** each within the community
- Active user base reporting bugs and requesting features — releases are updated regularly based on feedback
- All builds hosted and documented at [t.me/brezyck](https://t.me/brezyck) (release archive) and [brizz.uz](https://brizz.uz)
## 🤝 Credits
 
Some builds were done in collaboration with [@wannqn](https://t.me/wannqn) — huge thanks. Collaboration is how the ROM scene works: shared device trees, shared fixes, faster progress for everyone.
 
## 🛠 Stack & tools
 
`fastboot` · `OrangeFox Recovery` · `Magisk` · `KernelSU Next` · `SukiSU Ultra` · APK porting · Android overlays · Windows batch install scripts
 
---
 
*I'm Brizzy — CS student from Tashkent, Uzbekistan. I learn by shipping: pick a device nobody supports, make it work, give it to real users.*
 
