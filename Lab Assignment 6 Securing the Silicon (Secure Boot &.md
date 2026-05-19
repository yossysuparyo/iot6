# Lab Assignment 6: Securing the Silicon (Secure Boot &  
# Flash Encryption)  
**Course:** Advanced IoT Architecture and Analytics  
**Week:** 6  
**Week:** 6  
**Environment:** ESP-IDF Toolchain (v5.x), local terminal  
**Target Hardware:** Physical ESP32 Development Board (ESP32-WROOM or ESP32-WROVER)  
**Prerequisites:** Install the ESP-IDF Toolchain on your local machine.  
## 1. Lab Objective  
The objective of this lab is to establish a Hardware Root of Trust. You will step away from the  
abstraction of the Arduino IDE and use the professional ESP-IDF toolchain. You will generate  
cryptographic keys, configure the bootloader to enforce Secure Boot V2 (RSA-3072), and  
enable Flash Encryption (AES-256) to ensure your firmware cannot be tampered with or  
extracted via a physical side-channel attack.  
## 2. The Enterprise Scenario  
Your company manufactures a smart medical gateway that buffers patient telemetry locally  
before pushing it to the cloud. A competitor (or a malicious actor) has stolen one of your  
gateways from a hospital.  
Their goal: Plug a serial cable into the UART port to dump the flash memory, extract your  
proprietary algorithms, and read the buffered patient data. Your goal: Ensure that when they try  
to extract the memory, all they get is cryptographically secure gibberish, and if they try to flash  
their own malicious firmware, the CPU refuses to boot.  
## ⚠ 3. THE PROFESSOR'S WARNING: eFuses and Bricking ⚠  
**Read this carefully.** ESP32 microcontrollers use microscopic hardware fuses (eFuses) to store  
cryptographic keys and security configurations. **Blowing an eFuse is a physical, irreversible**  
**action.** In a production environment (Release Mode), enabling Secure Boot permanently burns  
**action.** In a production environment (Release Mode), enabling Secure Boot permanently burns  
the keys into the chip and permanently disables the JTAG/UART download ports. If you lose  
your private key, that ESP32 becomes a permanent paperweight (bricked).  
*For this lab, we will strictly use **Development Mode**. This simulates the encryption and Secure*  
*For this lab, we will strictly use **Development Mode**. This simulates the encryption and Secure*  
*Boot process without permanently locking the download port, allowing you to reuse the board*  
*for your final project. Follow the instructions exactly.*  
## 4. Setup Instructions  
**Step A: Initialize the Project**  
Open your ESP-IDF terminal and copy the standard hello  
Open your ESP-IDF terminal and copy the standard hello  
_  
world template to a new workspace:  
Bash********Shell  
cp -r $IDF_PATH/examples/get-started/hello_world ./secure_gateway  
cd secure_gateway  
cd secure_gateway  
**Step B: Generate the Secure Boot Signing Key**  
You need an RSA-3072 private key to digitally sign your firmware. The ESP32 bootloader will  
use the corresponding public key to verify the signature before booting.  
Run the Espressif key generation tool:  
Bash  
Shell  
espsecure.py generate_signing_key --version 2  
secure_boot_signing_key.pem  
*Keep this .pem file safe. In a real company, this key is kept on a strictly air-gapped machine or*  
*inside a Hardware Security Module (HSM).*  
## 5. Configuring the Hardware Trust (menuconfig)  
We must configure the RTOS and Bootloader to enforce our security policies. Run the ESP-IDF  
configuration menu:  
Bash  
None  
idf.py menuconfig  
Navigate through the menus and set the following parameters:  
1. **Enable Secure Boot:**○  
1. **Enable Secure Boot:**○  
Navigate to: Security features -> Enable hardware Secure Boot in bootloader.  
Navigate to: Security features -> Enable hardware Secure Boot in bootloader.  
○  
Select: **Secure Boot V2**.  
Select: **Secure Boot V2**.  
○  
App Signing Scheme: **RSA-3072**.  
○  
*Crucial Step:* Set Sign binaries during build and provide the path to your  
*Crucial Step:* Set Sign binaries during build and provide the path to your  
secure  
boot  
_  
_  
signing_  
key.pem.  
key.pem.  
2. **Enable Flash Encryption:**  
○  
Navigate to: Security features -> Enable flash encryption on boot.  
Navigate to: Security features -> Enable flash encryption on boot.  
○  
Select Mode: **Development (NOT Release!)**.  
Select Mode: **Development (NOT Release!)**.  
○  
*This tells the ESP32 to generate a random AES-256 key on its very first boot,*  
*store it in its eFuses, and encrypt the entire flash memory in place.*  
3. Save and exit the menu.  
## 6. Building, Flashing, and Verification  
Now, we build the firmware, sign it, and flash it to the board.  
**1. Build and Flash:**  
Bash  
Shell  
idf.py build  
idf.py -p (YOUR_SERIAL_PORT) flash monitor  
**2. Observe the Boot Sequence:**  
When the serial monitor opens, watch the boot logs carefully. The very first boot will take slightly  
longer than normal. You are looking for the following critical events in the log:  
●  
●  
●  
●  
Secure boot V2 is enabled  
Generating new flash encryption key...  
Flash encryption enabled in DEVELOPMENT mode  
Erasing partition... Encrypting...  
**3. Test the Defense:**  
Once the device is encrypted, try to read the flash memory back to your computer using the  
esptool.py read  
esptool.py read  
_  
flash command (simulating the attacker):  
Bash********Shell  
esptool.py -p (YOUR_SERIAL_PORT) read_flash 0x10000 0x1000  
dumped_memory.bin  
If you open dumped  
If you open dumped  
_  
memory.bin in a Hex Editor, you will see it is completely unreadable,  
memory.bin in a Hex Editor, you will see it is completely unreadable,  
proving your AES-256 flash encryption is actively protecting the data at rest!  
## 7. Deliverables for Grading  
Upload the following to **eldiru** by two weeks time:  
1. **The Boot Log:** A text file containing the exact UART boot log (from rst:0x1 to the start of  
the application) showing Secure Boot and Flash Encryption successfully executing.  
2. **The Attacker's View:** A screenshot of your dumped  
2. **The Attacker's View:** A screenshot of your dumped  
_  
memory.bin opened in a Hex Editor  
memory.bin opened in a Hex Editor  
or text editor, demonstrating that the extracted data is encrypted.  
3. **Architectural Short Answer (Max 150 words):** If we configured Flash Encryption in  
**Release Mode** instead of Development Mode, the ESP32 would permanently blow the  
**Release Mode** instead of Development Mode, the ESP32 would permanently blow the  
DISABLE  
DL  
ENCRYPT and DISABLE  
ENCRYPT and DISABLE  
DL  
_  
_  
_  
_  
DECRYPT eFuses. What physical attack  
DECRYPT eFuses. What physical attack  
vector does this specific action eliminate, and why is it mandatory for enterprise  
manufacturing?  
