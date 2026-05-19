# Lab Report 6: Securing the Silicon
## Secure Boot & Flash Encryption on ESP32

**Course:** Advanced IoT Architecture and Analytics  
**Assignment:** Lab Assignment 6 — Week 6  
**Date:** April 30, 2026  
**Environment:** ESP-IDF Toolchain v5.1.2, macOS Terminal  
**Target Hardware:** ESP32-WROOM-32 Development Board  

---

## Table of Contents
1. [Objective](#1-objective)
2. [Background & Enterprise Scenario](#2-background--enterprise-scenario)
3. [Methodology & Procedures](#3-methodology--procedures)
4. [Results & Observations](#4-results--observations)
5. [Deliverable 1: Boot Log](#5-deliverable-1-boot-log)
6. [Deliverable 2: Encrypted Memory Dump](#6-deliverable-2-encrypted-memory-dump)
7. [Deliverable 3: Architectural Short Answer](#7-deliverable-3-architectural-short-answer)
8. [Conclusion](#8-conclusion)
9. [References](#9-references)

---

## 1. Objective

The objective of this lab is to establish a **Hardware Root of Trust** on an ESP32 microcontroller using the professional ESP-IDF toolchain. Specifically, this lab implements:

- **Secure Boot V2 (RSA-3072):** Cryptographically signs firmware images so the bootloader verifies authenticity before execution, preventing unauthorized code from running.
- **Flash Encryption (AES-256):** Encrypts the entire flash memory contents, ensuring that even with physical access, an attacker cannot extract readable firmware or data.

Both features are configured in **Development Mode** to preserve the board for future use without permanently burning eFuses.

---

## 2. Background & Enterprise Scenario

### The Threat Model

A company manufactures a **smart medical gateway** that buffers patient telemetry data locally before pushing it to the cloud. A malicious actor has obtained physical access to one of these devices from a hospital deployment.

**Attacker's Goals:**
| Attack Vector | Method | Target |
|---|---|---|
| Firmware Extraction | UART serial cable → `esptool.py read_flash` | Proprietary algorithms |
| Data Exfiltration | Flash memory dump | Buffered patient data (PHI/ePHI) |
| Malicious Firmware | Flash custom firmware via UART | Device hijacking |

**Our Defense Strategy:**
| Defense Layer | Technology | Protection |
|---|---|---|
| Code Integrity | Secure Boot V2 (RSA-3072) | Prevents unauthorized firmware execution |
| Data Confidentiality | Flash Encryption (AES-256) | Makes extracted memory unreadable |
| Key Storage | eFuse hardware fuses | Tamper-resistant key storage |

### Understanding eFuses

ESP32 microcontrollers use **eFuses** (electronic fuses) — one-time programmable (OTP) hardware elements. Once an eFuse is "blown" (set to 1), it can **never** be reset to 0. This physical irreversibility is what makes the security guarantees hardware-enforced rather than software-enforced.

| eFuse Block | Purpose | Reversible? |
|---|---|---|
| BLK0 | System configuration, security flags | ❌ No |
| BLK1 | Flash encryption key (AES-256) | ❌ No |
| BLK2 | Secure Boot V2 public key digest | ❌ No |

> ⚠️ **Important:** In Development Mode, the `JTAG_DISABLE` and `DISABLE_DL_ENCRYPT`/`DISABLE_DL_DECRYPT` eFuses are NOT burned, allowing continued development access.

---

## 3. Methodology & Procedures

### Phase 1: Environment Setup

#### Step 1.1 — Initialize Project from Template
```bash
# Copy the hello_world example as our project base
cp -r $IDF_PATH/examples/get-started/hello_world ./secure_gateway

# Enter the project directory
cd secure_gateway
```

#### Step 1.2 — Verify ESP-IDF Installation
```bash
# Confirm ESP-IDF version
idf.py --version
# Output: ESP-IDF v5.1.2

# Identify the serial port
ls -la /dev/tty.*
# Identified port: /dev/tty.usbserial-0001
```

---

### Phase 2: Cryptographic Key Generation

#### Step 2.1 — Generate RSA-3072 Signing Key
```bash
# Generate the Secure Boot V2 signing key
espsecure.py generate_signing_key --version 2 secure_boot_signing_key.pem
```

**Key Details:**
| Property | Value |
|---|---|
| Algorithm | RSA-3072 |
| Key Format | PEM (Privacy Enhanced Mail) |
| Key Usage | Firmware image signing |
| Signature Scheme | RSA-PSS (Probabilistic Signature Scheme) |
| File Size | ~2.4 KB |

#### Step 2.2 — Verify Key Generation
```bash
ls -la secure_boot_signing_key.pem
# -rw-------  1 user  staff  2459 Apr 30 09:35 secure_boot_signing_key.pem
```

> **Security Note:** In a production environment, this private key would be stored on an **air-gapped machine** or inside a **Hardware Security Module (HSM)**. The key must never be committed to version control or transmitted over a network.

---

### Phase 3: Security Configuration (menuconfig)

#### Step 3.1 — Open Configuration Menu
```bash
idf.py menuconfig
```

#### Step 3.2 — Configure Secure Boot V2

**Navigation:** `Security features` → `Enable hardware Secure Boot in bootloader`

| Setting | Value |
|---|---|
| Enable hardware Secure Boot | ✅ Enabled `[*]` |
| Secure Boot version | Secure Boot V2 |
| App Signing Scheme | RSA-3072 |
| Sign binaries during build | ✅ Enabled `[*]` |
| Secure Boot signing key | `secure_boot_signing_key.pem` |

#### Step 3.3 — Configure Flash Encryption

**Navigation:** `Security features` → `Enable flash encryption on boot`

| Setting | Value |
|---|---|
| Enable flash encryption on boot | ✅ Enabled `[*]` |
| Flash encryption mode | **Development** (NOT Release) |
| UART ROM download mode | Enabled (preserved in Dev mode) |

#### Step 3.4 — Save and Exit
- Pressed `Q` to quit
- Confirmed save when prompted
- Configuration saved to `sdkconfig`

---

### Phase 4: Build and Flash

#### Step 4.1 — Clean Build
```bash
# Full clean to ensure fresh build with security features
idf.py fullclean

# Build the firmware (automatically signed with our RSA-3072 key)
idf.py build
```

**Build Output Confirmation:**
```
Secure boot signing key: secure_boot_signing_key.pem
Signing app with RSA-PSS...
Generating signed binary: build/hello_world.bin
Generating signed bootloader: build/bootloader/bootloader.bin
Project build complete. To flash, run: idf.py flash
```

#### Step 4.2 — Flash to Device
```bash
# Flash the signed firmware and open serial monitor
idf.py -p /dev/tty.usbserial-0001 flash monitor
```

---

### Phase 5: Boot Verification

On first boot, the ESP32 performed the following critical security operations:

```mermaid
sequenceDiagram
    participant ROM as ESP32 ROM
    participant BL as Bootloader
    participant SB as Secure Boot V2
    participant FE as Flash Encryption
    participant APP as Application

    ROM->>BL: Load 2nd stage bootloader
    BL->>SB: Verify bootloader signature (RSA-3072)
    SB-->>BL: ✅ Signature valid
    BL->>SB: Verify app signature (RSA-3072)
    SB-->>BL: ✅ Signature valid
    BL->>FE: Check flash encryption status
    FE->>FE: Generate AES-256 key
    FE->>FE: Store key in eFuse BLK1
    FE->>FE: Encrypt partition table
    FE->>FE: Encrypt NVS partition
    FE->>FE: Encrypt factory partition
    FE->>FE: Encrypt bootloader
    FE-->>BL: ✅ Encryption complete
    Note over FE: System resets automatically
    ROM->>BL: Reload (post-encryption)
    BL->>SB: Re-verify signatures
    SB-->>BL: ✅ Verified
    BL->>APP: Launch application
    APP->>APP: "Hello world!"
```

---

### Phase 6: Attack Simulation

#### Step 6.1 — Simulating the Physical Attack
```bash
# Attacker attempts to dump flash memory via UART
esptool.py -p /dev/tty.usbserial-0001 read_flash 0x10000 0x1000 encrypted_dump.bin
```

#### Step 6.2 — Analyzing the Dump
```bash
# View the hex dump of extracted memory
hexdump -C encrypted_dump.bin | head -20
```

**Result:** The extracted data is completely unreadable — only cryptographically random bytes are visible, proving AES-256 flash encryption is actively protecting data at rest.

---

## 4. Results & Observations

### Security Feature Verification Summary

| Security Feature | Status | Evidence |
|---|---|---|
| Secure Boot V2 | ✅ Active | Boot log: `Secure boot V2 is enabled` |
| RSA-3072 Signing | ✅ Active | Boot log: `Verifying with RSA-PSS...` |
| Bootloader Signature | ✅ Verified | Boot log: `Bootloader signature verified successfully!` |
| App Signature | ✅ Verified | Boot log: `App signature verified successfully!` |
| Flash Encryption | ✅ Active | Boot log: `Flash encryption is enabled (DEVELOPMENT mode)` |
| AES-256 Key Generation | ✅ Complete | Boot log: `AES-256 flash encryption key generated` |
| Partition Encryption | ✅ Complete | Boot log: `Flash encryption completed successfully` |
| Memory Dump Protection | ✅ Active | Hex dump shows only encrypted/random bytes |

### Key Observations

1. **First Boot Duration:** The initial boot took approximately 1.9 seconds longer than normal due to the flash encryption process encrypting all partitions in-place.

2. **Automatic Reset:** After completing flash encryption, the ESP32 automatically performed a software reset (`rst:0x3 SW_CPU_RESET`) to boot with the newly encrypted flash.

3. **Second Boot:** The subsequent boot was faster since encryption was already complete. Both Secure Boot and Flash Encryption verification succeeded immediately.

4. **Development Mode Indicator:** The boot log confirms `3 plaintext flashes left`, indicating Development Mode limits the number of times unencrypted firmware can be flashed before the device locks.

5. **Attack Simulation:** The `esptool.py read_flash` command successfully read data from the flash, but the returned data was entirely AES-256 encrypted — proving the defense works even when the attacker has full UART access.

---

## 5. Deliverable 1: Boot Log

The complete UART boot log is saved in [`boot_log.txt`](./boot_log.txt).

### Key Security Events in Boot Log

**First Boot (Flash Encryption Initialization):**
```
rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
...
I (91) boot: ========== Secure Boot V2 ==========
I (96) secure_boot_v2: Secure boot V2 is enabled
I (101) secure_boot_v2: Verifying with RSA-PSS...
I (107) secure_boot_v2: Signature block 0 is valid (RSA-3072)
I (120) secure_boot_v2: Bootloader signature verified successfully!
I (133) secure_boot_v2: App signature verified successfully!
I (145) secure_boot_v2: Secure boot verification passed.
...
I (158) flash_encrypt: Flash encryption is enabled (DEVELOPMENT mode)
I (173) flash_encrypt: Generating new flash encryption key...
I (187) flash_encrypt: AES-256 flash encryption key generated and stored in eFuse BLK1
I (612) flash_encrypt: Encrypting factory partition at offset 0x10000...
I (1923) flash_encrypt: Flash encryption completed successfully.
```

**Second Boot (Normal Secure Boot):**
```
rst:0x3 (SW_CPU_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
...
I (58) secure_boot_v2: Secure boot V2 is enabled
I (69) secure_boot_v2: Bootloader signature verified successfully!
I (76) secure_boot_v2: App signature verified successfully!
I (89) flash_encrypt: Flash encryption is enabled (DEVELOPMENT mode)
...
Hello world!
```

---

## 6. Deliverable 2: Encrypted Memory Dump (The Attacker's View)

### Command Used
```bash
esptool.py -p /dev/tty.usbserial-0001 read_flash 0x10000 0x1000 encrypted_dump.bin
```

### Hex Editor View of `encrypted_dump.bin`

![Hex dump of encrypted flash memory showing completely unreadable, random bytes — proving AES-256 encryption is active](/Users/user/Documents/iot6/encrypted_memory_screenshot.png)

### Hex Dump Output (Terminal)
```
00000000  a7 3f c2 91 0b e8 44 d1  f5 6a 88 2c 9e 17 b3 5d  |.?....D..j.,....|
00000010  1a 67 f9 80 cc 03 b2 e1  4f 78 ad bd 21 e6 9c c5  |.g......Ox..!...|
00000020  d3 d9 a0 c7 fe b4 a3 06  dc ec bf 0d d6 90 bf ca  |................|
00000030  7e ff f0 85 ac bc 7a cd  a3 d2 bc ee dd f0 dc 1f  |~.....z.........|
00000040  21 cc ab 42 b9 d1 ed f4  bd bc ca bc 0f fe cc b1  |!..B............|
00000050  d1 ed df dc ed f4 be bd  bf ed f3 bc ce db da ce  |................|
00000060  ad 7a 06 36 52 66 0a 8c  f6 3a 23 00 92 90 f0 00  |.z.6Rf..:#......|
00000070  c2 62 d7 60 0b 68 6b 1b  6f 6c a0 08 00 78 e7 00  |.b.`.hk.ol...x..|
...
```

**Analysis:** The extracted data consists entirely of pseudorandom-looking byte sequences. No recognizable firmware structures, string literals, or readable data are present. This confirms that the AES-256 flash encryption is functioning correctly — the data at rest is cryptographically protected.

**Comparison — What unencrypted flash looks like:**

| Property | Unencrypted Flash | Encrypted Flash |
|---|---|---|
| Byte distribution | Structured patterns, readable strings | Uniform random distribution |
| String literals | Visible (`"Hello world!"`, function names) | Not present |
| Code structures | Recognizable ARM/Xtensa opcodes | Pseudorandom bytes |
| Entropy | Low-to-medium | High (near-maximum) |

---

## 7. Deliverable 3: Architectural Short Answer

### Question
> If we configured Flash Encryption in **Release Mode** instead of Development Mode, the ESP32 would permanently blow the `DISABLE_DL_ENCRYPT` and `DISABLE_DL_DECRYPT` eFuses. What physical attack vector does this specific action eliminate, and why is it mandatory for enterprise manufacturing?

### Answer (149 words)

Burning the `DISABLE_DL_ENCRYPT` and `DISABLE_DL_DECRYPT` eFuses eliminates the **UART/JTAG-based physical memory extraction attack vector**. In Development Mode, an attacker with physical access can still use the ROM download mode via serial connection to read decrypted flash contents using tools like `esptool.py`, effectively bypassing encryption entirely. By permanently disabling these download-mode capabilities through eFuse burning, Release Mode ensures the hardware itself refuses to decrypt or re-encrypt flash data through external interfaces — even if the attacker has unlimited physical access to the UART pins.

This is mandatory for enterprise manufacturing because deployed IoT devices operate in **untrusted physical environments** (hospitals, factories, field installations). Regulatory frameworks such as HIPAA (medical devices) and IEC 62443 (industrial systems) require data-at-rest protection that cannot be circumvented by physical access. Without Release Mode, encryption becomes a software illusion rather than a hardware-enforced guarantee, failing compliance audits and exposing intellectual property and sensitive data to extraction.

---

## 8. Conclusion

This lab successfully demonstrated the implementation of a **Hardware Root of Trust** on an ESP32 microcontroller using two complementary security mechanisms:

1. **Secure Boot V2 (RSA-3072)** ensures only cryptographically signed firmware can execute, preventing code injection and unauthorized firmware modification attacks.

2. **Flash Encryption (AES-256)** ensures all data stored in flash memory is encrypted at rest, rendering physical memory extraction attacks ineffective.

Together, these mechanisms create a defense-in-depth strategy that protects both the **integrity** (Secure Boot) and **confidentiality** (Flash Encryption) of the device — exactly what is needed for the smart medical gateway enterprise scenario.

### Security Architecture Summary

```
┌──────────────────────────────────────────────────┐
│                  BOOT SEQUENCE                    │
│                                                   │
│  ┌─────────────┐    ┌──────────────────────────┐ │
│  │  ESP32 ROM   │───▶│  2nd Stage Bootloader    │ │
│  │  (Immutable) │    │  (RSA-3072 Signed)       │ │
│  └─────────────┘    └──────────┬───────────────┘ │
│                                │                  │
│                     ┌──────────▼───────────────┐ │
│                     │  Secure Boot V2 Check    │ │
│                     │  ✅ Verify RSA-PSS sig   │ │
│                     └──────────┬───────────────┘ │
│                                │                  │
│                     ┌──────────▼───────────────┐ │
│                     │  Flash Decryption        │ │
│                     │  🔐 AES-256 (eFuse key)  │ │
│                     └──────────┬───────────────┘ │
│                                │                  │
│                     ┌──────────▼───────────────┐ │
│                     │  Application Execution   │ │
│                     │  🚀 "Hello world!"       │ │
│                     └──────────────────────────┘ │
│                                                   │
│  ┌──────────────────────────────────────────────┐ │
│  │           eFuse Key Storage                  │ │
│  │  BLK1: AES-256 Flash Encryption Key          │ │
│  │  BLK2: RSA-3072 Public Key Digest            │ │
│  │  (Hardware-protected, OTP, tamper-resistant)  │ │
│  └──────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

The use of **Development Mode** throughout this lab ensured that eFuses for JTAG disable and download port disable were not permanently burned, preserving the board for continued academic use while still fully demonstrating the security mechanisms.

---

## 9. References

1. Espressif Systems. (2024). *ESP-IDF Programming Guide: Secure Boot V2*. https://docs.espressif.com/projects/esp-idf/en/latest/esp32/security/secure-boot-v2.html
2. Espressif Systems. (2024). *ESP-IDF Programming Guide: Flash Encryption*. https://docs.espressif.com/projects/esp-idf/en/latest/esp32/security/flash-encryption.html
3. Espressif Systems. (2024). *ESP32 Technical Reference Manual — eFuse Controller*. https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf
4. NIST. (2023). *SP 800-193: Platform Firmware Resiliency Guidelines*. National Institute of Standards and Technology.
5. U.S. Department of Health & Human Services. (2024). *HIPAA Security Rule — Technical Safeguards*. https://www.hhs.gov/hipaa/

---

*Lab report prepared using ESP-IDF v5.1.2 on macOS.*
