# objtools-ng

These tools were originally designed as part of a research project on industrial control systems (ICS), the Internet of Things (IoT) and Operational Technology (OT). A drop-in replacement for readelf, objcopy, and objdump that utilises the Capstone disassembly framework. The project then grew into a collection of tools for malware and binary analysis supporting x86, x86-64, ARM, ARM Thumb, AARCH64, MIPS and RISC-V architectures.

This suite of tools was inspired by a problem I encountered while comparing two subtly different executables that were compiled from the same source code. Also, having binaries built with different cross-compilers raises the question of which flavour of readelf or objdump to use? After I reached 12 and started thinking about a simple solution that could be automated and didn't require a $ 7,000-a-year software license.

These problems are solved by:

1. The **Heuristic Assembly Language Analysis Engine (HALAE)**, which converts x86-64, ARM, MIPS or RISC-V assembly language into an Intermediate Language (IL) for comparison and analysis.
2. Scripts to deploy **REMnux: A Linux Toolkit for Malware Analysis** and upgrade it with my favourite tools that I use for vulnerability security research and malware analysis.
3. Scripts and tools to automate **Privilege Escalation**.
4. Scripts and tools to automate **Firmware Analysis**.
5. Scripts and tools to automate **Malware Analysis**.
6. Scripts and plugins to automate **Network Analysis**.
7. Manuals **REMnux Handbook**, **IoT Handbook** and **IoT Workbook**.

![WELCOME](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/objtools-image.png)

**z0mb13w4r** is a script that installs REMnux on top of Ubuntu 24.04 LTS Server, then installs a collection of my favourite tools which I use for vulnerability security research and malware analsis. [READ MORE...](INSTALL.md)

**binwalk3, sasquatch & sasquatch-v4be** are open-source command-line tools used to scan binary files - especially firmware images, compressed data, executable code, and file systems - and to extract them.

**blobwalker-ng.sh** is a script for quickly analysing an unknown binary's characteristics.

**check-duplicates.sh**  is a script that analyses directories for duplicate files.

**checksec-ng.sh** is a security inspection script that checks binary mitigations, running processes, and kernel hardening settings (such as RELRO, Stack Canaries, NX, PIE, FORTIFY_SOURCE, and CFI).

**convert-ng** is a Swiss Army Knife for manipulating data in complex ways using operations, xor, addition, subtraction, logical shifts and rotations, base32, base58, base64, base85 and vigeneree cipher. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng)

**coredump-ng** displays information about ELF core dumps.

**detect-ng** is a tool for file and compiler identification supporting signature-based and heuristic analysis. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/detect%E2%80%90ng)

**enumerate-ng.sh** is a script inspired by rebootuser’s LinEnum for enumeration and privilege escalation, and enhanced to be used with both devices and firmware images. This information is useful for hardening devices or for understanding how an adversary obtained persistence, privilege escalation, or lateral movement.

**firmwalker-ng.sh** is a script inspired by Craig Smith's no longer supported firmwalker script, which is an automated bash script developed for security researchers and pentesters to search and analyse extracted Linux-based IoT firmware file systems for potential vulnerabilities and sensitive data.

**objcopy-ng** copies the contents of an object file to another using the GNU BFD Library to readand write the object files. It can write the destination object file in a format different from the source object files.

**objdump-ng** displays information about one or more object files. This information is useful to malware researchers and binary analysis, as this utility is lightweight compared to many commercial applications (x86, ARM, AARCH64, MIPS and RISC-V). [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/objdump%E2%80%90ng)

**objdwarf-ng** displays the dwarf information about one or more ELF format object files in standard and enhanced formats. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/objdwarf%E2%80%90ng)

**objhash-ng** generates hashes of ELF format object files for malware detection and digital forensics. The utility is supports fuzz-hashing and context-triggered piecewise hashing. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng)

**readelf-ng** displays information about one or more ELF format object files. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng)

**readpe-ng** displays information about one or more PE format object files. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/readpe%E2%80%90ng)

**strings-ng** is a script that is used to print the sequences of printable characters in files. To search for possible privilege escalation, lateral movement, binary execution and data exfiltration methods.

**tshark-iocs.sh** is a script for checking a pcap file for indicators of compromise and network analysis.

**yara-rules-ng** is a bash script that was inspired by the REMnux yara-rules script. This script can be used to scan against a collection of open-source YARA rules, including Yara-Rules Project, Yara-Forge and my collection of YARA rules. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/yara%E2%80%90rules%E2%80%90ng)

### Builds ###

Download the latest [release](https://github.com/z0mb13w4r/objtools/releases).

### How to build ###

See the [BUILD.md](BUILD.md) for detailed instructions.

### How to install ###

See the [INSTALL.md](INSTALL.md) for detailed instructions.

### Support & Sponsorship ###

If you find this project useful and would like to keep it maintained, with new features and a regular release cycle or want to support my research. Then, you can sponsor me or you can buy me a coffee at [PayPal](https://www.paypal.com/donate/?business=K2AR9UNGSZ4Q8&no_recurring=0&item_name=Thank+you+for+finding+this+project+useful+and+supporting+my+research.&currency_code=GBP). I will be really thankful for anything, even if it is a coffee, because that helps me a lot to know that you care:)

If you require a service contract that includes: email support, technical help, support tickets, prioritised bug fixes with immediate release. Drop me an email: enquiries@uber-techie.co.uk

### Dependencies ###

https://github.com/capstone-engine/capstone - BSD license

https://github.com/ssdeep-project/ssdeep - GPL-2.0 license

https://github.com/davea42/libdwarf-code - LGPL license

https://github.com/packing-box/peid - GPL-3.0 license

https://github.com/refirmlabs/binwalk - MIT License

### License ###

objtools-ng is published under the MIT license.

