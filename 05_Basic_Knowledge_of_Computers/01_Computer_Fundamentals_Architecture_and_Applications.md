# 01. Computer Fundamentals, Architecture, Generations & Basic Applications

*(Syllabus 5.i & 5.ii — 30-Mark Section!)*

## 1. What is a Computer & Basic IPO Cycle
- **Computer:** An electronic programmable device that accepts raw **data** (Input), processes it into meaningful **information** (Process), stores it (Storage), and delivers results (Output).
- **Father of Computer:** **Charles Babbage** (*Analytical Engine, 1837*; *Difference Engine, 1822*).
- **First Computer Programmer:** **Ada Lovelace**.
- **Father of Modern Computer Science:** **Alan Turing**.
- **First Electronic General-Purpose Computer:** **ENIAC** (1946, Eckert & Mauchly).
- **First Commercial Computer:** **UNIVAC-I** (1951).
- **India's First Supercomputer:** **PARAM 8000** (1991, C-DAC, Vijay Bhatkar). Recent: **AIRAWAT** (AI supercomputer), **PARAM Siddhi-AI**, **Pratyush / Mihir**.
- **Basic Applications of Computers:** Education (LMS/e-learning), Healthcare (MRI/telemedicine/EMR), Banking (ATM, NEFT/RTGS/UPI, CBS), E-Commerce, Governance (e-Governance), Science & Weather forecasting, Defence, Design/CAD & **Textiles/Handlooms (CAD pattern design!)**, Entertainment, Communication.

## 2. Generations of Computers (Guaranteed 1–2 MCQs!)
| Gen | Period | Core Technology | Key Example / Feature |
|---|---|---|---|
| **1st** | 1940–1956 | **Vacuum Tubes** | ENIAC, EDVAC, UNIVAC; Machine language; Magnetic drums; huge heat |
| **2nd** | 1956–1963 | **Transistors** | IBM 1401, IBM 7094; Assembly language, COBOL, FORTRAN; Magnetic core |
| **3rd** | 1964–1971 | **Integrated Circuits (ICs)** *(Kilby & Noyce)* | IBM 360; Keyboard/monitor, multiprogramming OS |
| **4th** | 1971–Present | **Microprocessors (VLSI)** | Intel 4004 (1st microprocessor, 1971); PCs, GUIs, Internet |
| **5th** | Present & Beyond | **ULSI & Artificial Intelligence (AI)** | Parallel processing, Machine Learning, NLP, Quantum computing |

## 3. Types of Computers
- **By Purpose/Signal:** **Analog** (continuous data — thermometer, speedometer), **Digital** (discrete binary 0/1), **Hybrid** (both — ECG/ICU monitors).
- **By Size & Power:** **Supercomputer** (fastest, FLOPS — weather/nuclear) > **Mainframe** (large orgs, banking/railways) > **Minicomputer** (mid-size) > **Microcomputer** (PC, laptop, tablet, smartphone).

## 4. Von Neumann Architecture & Components of CPU
- **Von Neumann Concept (1945):** Stored-program architecture (data & instructions stored together in memory).
- **CPU (Central Processing Unit — "Brain of Computer"):**
  1. **ALU (Arithmetic Logic Unit):** Performs arithmetic (`+ − × ÷`) and logical (`< > = AND OR NOT`) operations.
  2. **CU (Control Unit):** Directs/coordinates data flow between CPU, memory, and I/O (decodes instructions; does *not* compute).
  3. **Registers:** Smallest, **fastest** memory *inside* the CPU (PC — Program Counter, IR — Instruction Register, ACC — Accumulator, MAR, MDR).
- **System Bus:** **Data Bus** (bidirectional), **Address Bus** (unidirectional), **Control Bus** (bidirectional).
- **Machine Cycle:** **Fetch → Decode → Execute → Store**.

## 5. Number Systems & Data Representation
- **Bits & Bytes:** `1 bit` (0 or 1) · `4 bits = 1 Nibble` · **`8 bits = 1 Byte`** · `1024 B = 1 KB` · `1024 KB = 1 MB` · `1024 MB = 1 GB` · `1024 GB = 1 TB` · `1024 TB = 1 PB` (Petabyte) · `EB` · `ZB` · `YB`.
- **Bases:** **Binary** (Base 2: `0–1`) · **Octal** (Base 8: `0–7`) · **Decimal** (Base 10: `0–9`) · **Hexadecimal** (Base 16: `0–9, A–F` where `A=10 ... F=15`).
- **Quick Conversions:**
  - *Decimal → Binary:* Repeatedly divide by 2, read remainders **bottom → top**! (`13₁₀ = 1101₂`).
  - *Binary → Decimal:* Multiply by $2^n$ (`1011₂ = 8+0+2+1 = 11₁₀`).
  - *Hex ↔ Binary:* 1 Hex digit = **4 Binary bits** (`F₁₆ = 1111₂`, `A₁₆ = 1010₂`).
  - *Octal ↔ Binary:* 1 Octal digit = **3 Binary bits**.
- **Character Encoding:**
  - **ASCII:** 7-bit (128 chars) / Extended 8-bit (256 chars) — `'A'=65, 'a'=97, '0'=48`.
  - **EBCDIC:** 8-bit (IBM mainframes).
  - **Unicode (UTF-8/UTF-16):** Universal standard covering **all world languages** (Devanagari, Kashmiri/Urdu, emojis, etc.).

## 6. Logic Gates & Programming Language Basics
- **Basic Gates:** `AND` (both 1 → 1), `OR` (any 1 → 1), `NOT` (inverts). **Universal Gates:** **`NAND`** and **`NOR`**! `XOR` (different inputs → 1).
- **Translators:**
  - **Assembler:** Assembly → Machine code.
  - **Compiler:** Translates **entire** high-level program at once (C, C++, Java bytecode) — fast execution.
  - **Interpreter:** Translates & executes **line-by-line** (Python, JavaScript) — easier debugging.
- **Operating System (OS) Core Functions:** Process, Memory, File, Device & Security management; User interface (CLI vs GUI). Examples: **Windows, Linux, macOS, Android, iOS, BOSS (India's Linux)**.
- **Booting:** **Cold Boot** (power on from OFF) vs **Warm Boot** (Restart / `Ctrl+Alt+Del`). **POST** (Power-On Self-Test) runs from **BIOS/UEFI** on ROM.
