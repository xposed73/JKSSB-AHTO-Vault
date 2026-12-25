# 02. Hardware, Software, Memory Hierarchy, I/O Devices & Open-Source Technologies

*(Syllabus 5.iii & 5.iv — 30-Mark Section!)*

## 1. Memory Hierarchy (Fastest/Smallest → Slowest/Largest)
`CPU Registers` → `Cache Memory (L1/L2/L3 — SRAM)` → `Primary Memory (RAM — DRAM / ROM)` → `Secondary Storage (SSD / HDD)` → `Tertiary / Optical / Tape`

| Memory Type | Volatile? | Key Features |
|---|---|---|
| **Registers** | Yes | Inside CPU; fastest access |
| **Cache** | Yes | Bridges CPU–RAM speed gap; built with **SRAM** (no refresh needed) |
| **RAM** | **YES** (data lost on power off!) | **Main/Primary read-write memory**; **DRAM** (needs constant refresh; cheaper, larger) vs **SRAM** (faster, expensive) |
| **ROM** | **NO** (Non-volatile!) | Stores firmware / **BIOS**; **PROM** (write once), **EPROM** (UV light erase), **EEPROM** (electrical erase — used in Flash/BIOS) |
| **Virtual Memory** | Disk space | Part of HDD/SSD used as extension of RAM (*Paging / Swapping*) |
| **Flash / SSD** | NO | Solid-state NAND flash; NO moving parts; much faster than HDD |
| **HDD (Hard Disk)** | NO | Magnetic spinning platters; tracks & sectors; RPM speed |
| **Optical Discs** | NO | **CD** (~700 MB), **DVD** (~4.7 GB single / 8.5 GB dual), **Blu-ray** (25–50 GB) |

## 2. Input Devices (Feed Data INTO Computer)
- **Keyboard:** Standard QWERTY (101–108 keys); Modifier keys (`Ctrl, Alt, Shift`), Toggle keys (`Caps Lock, Num Lock, Scroll Lock`), Function keys (`F1–F12`).
- **Pointing Devices:** **Mouse** (optical/laser/ball), **Trackball**, **Touchpad**, **Joystick**, **Light Pen**, **Stylus**, **Touchscreen** *(note: touchscreen is **BOTH Input & Output!**)*.
- **Scanning & Recognition Devices:**
  - **Scanner** (flatbed/sheetfed) · **OCR** (Optical Character Recognition — scanned text → editable text)
  - **OMR** (Optical Mark Recognition — **grades JKSSB bubble sheets!**)
  - **MICR** (Magnetic Ink Character Recognition — **bank cheques!**)
  - **BCR** (Barcode Reader) · **QR Code Scanner** · **Biometric Scanner** (fingerprint/iris)
- **Audio/Video Input:** **Microphone**, **Webcam**, **Digital Camera**, **MIDI keyboard**.

## 3. Output Devices (Present Processed Info)
- **Soft Copy Output:**
  - **Monitors / VDU:** CRT (bulky, old), LCD, **LED**, **OLED**. Measured diagonally; quality by **Resolution** (pixels), **Refresh Rate (Hz)**.
  - **Projector** · **Speakers / Headphones** *(Plotter/Printer = Hard Copy!)*.
- **Hard Copy Output:**
  - **Impact Printers** *(physical strike; noisy; cheap; carbon copies)*: **Dot Matrix Printer (DMP)**, **Daisy Wheel**, **Line/Drum Printer**.
  - **Non-Impact Printers** *(no strike; quiet; fast; high quality)*: **Inkjet Printer** (liquid ink spray), **Laser Printer** (toner powder + heat drum, **ppm** speed), **Thermal Printer** (heat-sensitive paper — **ATMs & POS receipts!**), **3D Printer** (additive manufacturing).
  - **Plotter:** Vector graphics/large architectural CAD blueprints, maps.
- **Ports & Connectors:** **USB** (Type-A, Type-C), **HDMI** (audio+video HD), **VGA** (analog video only, 15-pin), **Ethernet/RJ-45** (LAN), **Audio 3.5 mm**, **Bluetooth/Wi-Fi** (wireless).

## 4. Hardware vs Software
- **Hardware:** Physical, tangible parts (CPU, RAM, keyboard, motherboard, SMPS power supply).
- **Software:** Set of instructions/programs (intangible). Three main types:
  1. **System Software:** OS (Windows, Linux), Device Drivers, Utility Software (Antivirus, Disk Defragmenter, Backup, WinZip), Language Translators.
  2. **Application Software:** General-purpose (MS Word, Excel, Chrome, Photoshop) & Custom/Specific (Railway booking, Payroll, School ERP).
  3. **Firmware:** Software permanently embedded on hardware ROM (BIOS, router firmware).
- **Middleware:** Bridges OS/database and distributed applications.

## 5. **Open-Source Technologies** *(Explicitly Named in Syllabus!)*
- **Definition:** Software whose **source code is publicly available** to inspect, modify, enhance, and redistribute under an open-source license (**GPL, MIT, Apache, BSD**).
- **Key Difference:**
  - **Open-Source / FOSS** (*Free and Open-Source Software*): *Free* = freedom ("free as in speech"), source code open. **Examples:** **Linux**, **Ubuntu**, **BOSS Linux**, **LibreOffice**, **Mozilla Firefox**, **GIMP**, **Blender**, **VLC**, **Python**, **MySQL/PostgreSQL**, **Apache**, **WordPress**, **Android (AOSP)**.
  - **Proprietary / Closed-Source:** Source code hidden; commercial license restricts modification. **Examples:** Windows, macOS, MS Office, Adobe Photoshop, Oracle DB.
  - **Freeware:** Free to use, **source code NOT open** (e.g., Skype, old Adobe Reader, Google Chrome).
  - **Shareware:** Free trial for limited time/features, then pay (e.g., WinRAR, trial antivirus).
- **Advantages:** Zero/low license cost, high security (*many eyes review code*), transparency, no vendor lock-in, community innovation, **ideal for government/e-Governance** (India actively promotes Open Source Policy!).
- **Key Organizations:** **FSF** (Free Software Foundation — Richard Stallman, GNU), **OSI** (Open Source Initiative), **GitHub/GitLab** (code collaboration).
