# Lab Assignment 6: Step-by-Step Solution Guide

## Overview
This guide walks through securing an ESP32 with Secure Boot V2 (RSA-3072) and Flash Encryption (AES-256) in Development Mode.

---

## Phase 1: Environment Setup

### Step 1.1: Initialize the Project
```bash
# Navigate to your working directory
cd ~/Documents/iot6

# Copy the hello_world template
cp -r $IDF_PATH/examples/get-started/hello_world ./secure_gateway

# Enter the project directory
cd secure_gateway
```

### Step 1.2: Verify ESP-IDF Installation
```bash
# Verify ESP-IDF is properly installed
idf.py --version

# Your serial port will typically be:
# macOS: /dev/tty.usbserial-* or /dev/tty.SLAB_USBtoUART
# Find it using:
ls -la /dev/tty.*
```

---

## Phase 2: Cryptographic Key Generation

### Step 2.1: Generate the Secure Boot Signing Key
```bash
# Generate RSA-3072 private key for Secure Boot V2
espsecure.py generate_signing_key --version 2 secure_boot_signing_key.pem

# Verify the key was created
ls -la secure_boot_signing_key.pem
```

**Critical:** Back up this key to a safe location. If lost, you'll need to regenerate everything.

---

## Phase 3: Hardware Security Configuration (menuconfig)

### Step 3.1: Open the Configuration Menu
```bash
idf.py menuconfig
```

### Step 3.2: Navigate Security Features (In Order)

**Menu Path:** `Security features`

#### 3.2.1: Enable Secure Boot
1. Navigate to: **Security features → Enable hardware Secure Boot in bootloader**
2. Press `Enter` to select it (should show `[*]`)
3. Keep the default **Secure Boot V2**
4. For **App Signing Scheme**, select **RSA-3072**

#### 3.2.2: Configure Signing Key Path
1. Still in **Security features**, look for: **Secure Boot signing key**
2. Enter the path: `secure_boot_signing_key.pem`
3. Ensure **Sign binaries during build** is enabled `[*]`

#### 3.2.3: Enable Flash Encryption
1. Navigate to: **Security features → Enable flash encryption on boot**
2. Press `Enter` to select it (should show `[*]`)
3. For **Flash encryption mode**, select **Development** (NOT Release!)
   - This allows JTAG/UART access after encryption
   - Keys are generated on first boot

### Step 3.3: Save and Exit
- Press `Q` to save and exit
- Confirm save when prompted

---

## Phase 4: Build and Flash

### Step 4.1: Clean Build (Recommended)
```bash
# Clean previous builds
idf.py fullclean

# Build the firmware (will automatically sign with your key)
idf.py build
```

**Expected Output:**
```
Secure boot signing key: secure_boot_signing_key.pem
Signing firmware image...
```

### Step 4.2: Flash to Device
```bash
# Replace YOUR_SERIAL_PORT with your actual port (e.g., /dev/tty.usbserial-123ABC)
idf.py -p /dev/YOUR_SERIAL_PORT flash monitor

# Example for macOS:
# idf.py -p /dev/tty.SLAB_USBtoUART flash monitor
```

---

## Phase 5: Boot Verification

### Step 5.1: Watch the Boot Logs
When the device boots for the first time, watch the serial monitor carefully for these messages:

**Critical Indicators to Look For:**
```
rst:0x1 (POWERON_RESET)
...
[Security] Secure boot V2 is enabled
Generating new flash encryption key...
[Security] Flash encryption enabled in DEVELOPMENT mode
Erasing partition...
Encrypting...
[boot] Secure boot verification succeeded
```

**Screenshot Tip:** Copy the entire boot log starting from `rst:0x1` through successful app start for your deliverable.

---

## Phase 6: Verify Flash Encryption is Active

### Step 6.1: Read Encrypted Flash Memory
```bash
# While the device is still running, open a new terminal

# Read a portion of the flash (application partition)
esptool.py -p /dev/YOUR_SERIAL_PORT read_flash 0x10000 0x1000 encrypted_dump.bin

# Replace 0x10000 (offset) and 0x1000 (size) if needed
```

### Step 6.2: Verify Data is Encrypted
```bash
# View the hex dump
hexdump -C encrypted_dump.bin | head -20

# Or use a hex editor
# On macOS: open -a "Hex Fiend" encrypted_dump.bin
```

**Expected Result:** 
- Random-looking bytes (not readable firmware code)
- Proves AES-256 encryption is active
- Screenshot this for deliverable

---

## Phase 7: Prepare Deliverables

### Deliverable 1: Boot Log Text File
```bash
# Create a file named boot_log.txt containing:
# - Copy the entire serial output from rst:0x1 to successful app boot
# - Include all security initialization messages
# - Save to: secure_gateway/boot_log.txt
```

**Example Boot Log Structure:**
```
rst:0x1 (POWERON_RESET),boot:0x1f (SPI_FAST_FLASH_BOOT)
[0;31m ESP32 ROM Boot...
...
[Security] Secure Boot V2 is enabled
Generating new flash encryption key...
[Security] Flash encryption enabled in DEVELOPMENT mode
...
Hello world!
```

### Deliverable 2: Screenshot of Encrypted Memory
```bash
# Take a screenshot showing:
# 1. hexdump -C encrypted_dump.bin output (showing random bytes)
# OR
# 2. Hex editor view of encrypted_dump.bin (showing encrypted data)
# Save screenshot as: encrypted_memory_screenshot.png
```

### Deliverable 3: Architectural Analysis (150 words max)
**Question:** If we configured Flash Encryption in **Release Mode** instead of Development Mode, the ESP32 would permanently blow the DISABLE_DL_ENCRYPT and DISABLE_DL_DECRYPT eFuses. What physical attack vector does this specific action eliminate, and why is it mandatory for enterprise manufacturing?

**Answer Template:**
```
Release Mode eFuse Configuration Eliminates UART/JTAG Dump Attacks:

[Your answer here - consider these points:]
- DISABLE_DL_DECRYPT prevents the chip from decrypting flash data via debug ports
- DISABLE_DL_ENCRYPT prevents external tools from re-encrypting firmware
- This blocks direct serial/JTAG memory extraction attacks
- Once burned, even with physical access, attackers cannot:
  - Use esptool.py to read flash
  - Upload their own firmware
  - Access the decryption key
- Enterprise mandatory because: [explain manufacturing security requirements]

[Your answer: ~150 words]
```

---

## Troubleshooting

### Issue: `command not found: espsecure.py`
```bash
# Install/verify ESP-IDF tools
pip install espsecure

# Or use full path
python -m espsecure.py generate_signing_key --version 2 secure_boot_signing_key.pem
```

### Issue: Secure Boot Key Not Found During Build
- Verify path in menuconfig is correct
- Use relative path: `secure_boot_signing_key.pem`
- Ensure file is in the project root (`secure_gateway/`)

### Issue: Device Boots But Security Not Enabled
- Check menuconfig was saved (all `[*]` show enabled)
- Run `idf.py fullclean` before rebuild
- Verify signing key path is correct

### Issue: Cannot Read Flash After Encryption
- Device must be running (still booted)
- In Development Mode, UART access is preserved
- Try same command again

---

## Checklist Before Submission

- [ ] Project initialized from `hello_world` template
- [ ] `secure_boot_signing_key.pem` generated
- [ ] Menuconfig: Secure Boot V2 enabled
- [ ] Menuconfig: Flash Encryption (Development Mode) enabled
- [ ] Menuconfig: Signing key path configured
- [ ] Build completes successfully with signing
- [ ] Device boots with Secure Boot and Flash Encryption messages
- [ ] `esptool.py read_flash` returns encrypted (unreadable) data
- [ ] Boot log captured (rst:0x1 to app start)
- [ ] Screenshot of encrypted memory taken
- [ ] Architectural answer written (~150 words)
- [ ] All 3 deliverables ready for upload

---

## Next Steps
1. Execute Phase 1-2 (Setup and Key Generation)
2. Complete Phase 3 (menuconfig) - most critical
3. Execute Phase 4-5 (Build, Flash, Verify)
4. Capture Phase 6 evidence
5. Compile Phase 7 deliverables
6. Upload to eldiru

