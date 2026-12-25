# 04. PDF, Internet, Computer Networks, Protocols & E-mail

*(Syllabus 5.v — 30-Mark Section!)*

## 1. **PDF (Portable Document Format)**
- **Developer:** **Adobe Systems** (1993; John Warnock — *Camelot Project*); became open ISO standard (**ISO 32000-1** in 2008).
- **Purpose:** Preserves exact fonts, images, formatting & layout identically across OS/devices/printers.
- **Key Features:** Vector + raster support, embedded fonts, hyperlinks, bookmarks, digital signatures, password encryption (open password vs permissions password), PDF/A (long-term archiving), fillable forms.
- **Common Readers/Tools:** Adobe Acrobat Reader, Foxit, Chrome/Edge built-in viewer, LibreOffice Draw (export to PDF built into MS Office too!).

## 2. Networking Basics & Topologies
- **Network Types (by Area):** **PAN** (Personal — Bluetooth, ~10 m) < **LAN** (Local — building/office, Ethernet/Wi-Fi) < **MAN** (Metropolitan — city) < **WAN** (Wide — global; **Internet = largest WAN!**). **VPN** = Virtual Private Network (encrypted tunnel).
- **Topologies:**
  - **Star** (central Hub/Switch — most common LAN; single node fail OK, hub fail kills all)
  - **Bus** (single backbone cable; terminator ends)
  - **Ring** (closed loop; Token passing)
  - **Mesh** (every node linked to others — highest redundancy/cost)
  - **Tree** (hierarchical) · **Hybrid** (mixed)
- **Networking Devices:**
  - **Hub** (Layer 1 — broadcasts blindly) · **Repeater** (amplifies signal)
  - **Switch** (Layer 2 — smart, forwards using **MAC address**!) · **Bridge** (connects two LAN segments)
  - **Router** (Layer 3 — routes packets across different networks using **IP address**!)
  - **Modem** (*Modulator-Demodulator* — digital ↔ analog) · **Gateway** (connects dissimilar protocol networks) · **NIC** (Network Interface Card — holds unique **48-bit MAC address**).
- **Transmission Media:** *Guided (wired):* Twisted Pair (UTP/STP, Cat5e/6), Coaxial, **Optical Fibre** (fastest, light, total internal reflection, EMI immune). *Unguided (wireless):* Radio, Microwave, Infrared, Satellite, Wi-Fi (IEEE 802.11), Bluetooth (IEEE 802.15).

## 3. OSI Model (7 Layers) & TCP/IP Model (4 Layers)
*Mnemonic (Bottom → Top): "**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way"*
1. **Physical** (bits, cables, hub)
2. **Data Link** (frames, MAC address, switch)
3. **Network** (packets, **IP address**, router)
4. **Transport** (segments, **TCP** reliable vs **UDP** fast)
5. **Session** (dialog/session control)
6. **Presentation** (encryption, compression, ASCII/JPEG)
7. **Application** (HTTP, HTTPS, FTP, SMTP, DNS)

## 4. Internet Essentials, IP Addressing & Key Protocols (Port Numbers!)
- **History:** **ARPANET** (1969, US DoD) → TCP/IP (1983, Vint Cerf & Bob Kahn — *"Fathers of Internet"*) → **WWW** (1989–91, **Tim Berners-Lee** at CERN!). **Internet in India:** VSNL launched public internet on **Aug 15, 1995**.
- **URL:** Uniform Resource Locator (`https://www.jkssb.nic.in/Pdf/file.pdf` → protocol + domain + path).
- **DNS:** Domain Name System (*"Phonebook of Internet"* — translates `jkssb.nic.in` → IP address!).
- **IP Addresses:**
  - **IPv4:** **32-bit** (4 octets `0–255`, dotted decimal, e.g., `192.168.1.1`; ~4.3 billion addresses).
  - **IPv6:** **128-bit** (8 hex groups separated by colons; virtually unlimited addresses!).
- **Must-Memorize Protocols & Ports:**
  | Protocol | Full Form | Port | Use |
  |---|---|---|---|
  | **HTTP** | Hypertext Transfer Protocol | **80** | Web pages (unencrypted) |
  | **HTTPS** | HTTP Secure (TLS/SSL) | **443** | Encrypted secure web |
  | **FTP** | File Transfer Protocol | **20/21** | Upload/download files |
  | **SMTP** | Simple Mail Transfer Protocol | **25 / 587** | **SEND** e-mails! |
  | **POP3** | Post Office Protocol v3 | **110** | **RECEIVE** e-mails (downloads & removes) |
  | **IMAP** | Internet Message Access Protocol | **143 / 993** | **RECEIVE** e-mails (syncs across devices!) |
  | **DNS** | Domain Name System | **53** | Domain → IP |
  | **SSH / Telnet** | Secure Shell / Remote Login | **22 / 23** | Remote terminal (SSH encrypted) |
  | **DHCP** | Dynamic Host Config Protocol | **67/68** | Auto-assigns IP address |
- **Web Browsers** (Chrome, Firefox, Edge, Safari) vs **Search Engines** (Google, Bing, DuckDuckGo, Yahoo). **Cookies** (small text files storing session/preferences). **Cache** (speeds repeat loading). **Incognito** (doesn't save local history/cookies, still visible to ISP!).

## 5. **E-mail** (Electronic Mail)
- **Inventor:** **Ray Tomlinson** (1971 — introduced the **`@`** symbol!). *(Sabeer Bhatia co-founded Hotmail.)*
- **Address Format:** `username@domain.extension` (e.g., `candidate@gmail.com`). No spaces allowed; max 1 `@` symbol.
- **Header Fields:**
  - **`To:`** Primary recipient(s)
  - **`CC:` (Carbon Copy):** Visible to ALL recipients
  - **`BCC:` (Blind Carbon Copy):** **HIDDEN** from all other recipients! *(Classic JKSSB MCQ!)*
  - **`Subject:`** Brief topic line
- **Folders:** **Inbox**, **Sent**, **Drafts** (saved unsent), **Spam/Junk**, **Trash/Bin** (usually auto-purged after 30 days), **Archive**.
- **Attachment Limit:** Gmail **25 MB** direct (larger via Google Drive/cloud link); executable files (`.exe`, `.bat`) blocked for security!
- **Netiquette / Security:** Avoid **Reply All** unnecessarily; never click suspicious links or open unknown attachments (**phishing**!).
