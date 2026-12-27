[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=scripts&theme=gruvbox)](https://github.com/cyclone-github/scripts)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/scripts.svg)](https://github.com/cyclone-github/scripts/issues)
[![License](https://img.shields.io/github/license/cyclone-github/scripts.svg)](LICENSE)
![Languages](https://img.shields.io/github/languages/count/cyclone-github/scripts)

# Cyclone's Scripts

A collection of Linux administration, CUDA, Go, hash cracking, security and automation scripts written by Cyclone.

The repository contains Bash, Python and PHP utilities developed to automate common tasks, install development tools, configure GPU systems, process data and check systems for known security issues.

Before running a script, review its source code and confirm that it is appropriate for your operating system and intended use.

Shell scripts can be made executable with:

```bash
chmod +x script_name.sh
```

They can then be run with:

```bash
./script_name.sh
```

Scripts that install software or modify system configuration may need to be run using `sudo` or as the root user.

## Included Scripts

| Script | Language | Description |
|---|---|---|
| [`anacron_cve-2026-159651-detect.sh`](anacron_cve-2026-159651-detect.sh) | Bash | Checks Linux systems for indicators associated with CVE-2026-159651 |
| [`check_blockchain_hash.sh`](check_blockchain_hash.sh) | Bash | Checks whether a Blockchain wallet hash was extracted correctly and converts it when necessary |
| [`crack_umbraco_hmacsha256.php`](crack_umbraco_hmacsha256.php) | PHP | Checks wordlist candidates against Umbraco HMAC-SHA256 password hashes |
| [`go_compiler.sh`](go_compiler.sh) | Bash | Cross-compiles Go applications for Linux, Windows and macOS |
| [`install_cuda.py`](install_cuda.py) | Python | Installs current NVIDIA drivers and CUDA on supported Debian systems, including Proxmox |
| [`install_cuda_proxmox.sh`](install_cuda_proxmox.sh) | Bash | Legacy CUDA installer for Proxmox 7.x and Debian 11 |
| [`install_go.sh`](install_go.sh) | Bash | Downloads and installs the latest Go release on supported Linux architectures |
| [`intro_to_go.txt`](intro_to_go.txt) | Text | Introductory instructions for installing Go, running Go source code and compiling Go applications |
| [`ip_lookup.py`](ip_lookup.py) | Python | Performs IP geolocation lookups and generates country and IP statistics |
| [`vastai_htp_setup.sh`](vastai_htp_setup.sh) | Bash | Configures a Vast.ai instance as a Hashtopolis agent |
| [`xz_cve-2024-3094-detect.sh`](xz_cve-2024-3094-detect.sh) | Bash | Checks Linux systems for indicators associated with CVE-2024-3094 |

## Script Documentation

### anacron_cve-2026-159651-detect.sh

Checks Linux systems for indicators associated with CVE-2026-159651, including installed Anacron packages, cached repository versions and known binary signatures.

Supports APT/dpkg, RPM (DNF, DNF5, YUM and Zypper), Pacman, APK and XBPS. Requires Bash and standard Linux utilities. No root privileges or repository refresh are required.

Run:

```bash
bash anacron_cve-2026-159651-detect.sh
```

Exit codes:

- `0`: No known vulnerable version or signature detected.
- `1`: Vulnerable package or binary detected.
- `2`: Incomplete or inconclusive checks.

Repository metadata may be outdated or unavailable. Unverified package builds are reported as unknown. Absence of a known signature does not rule out compromise. 

Live testing on v1.0.0:

- Debian 12 (Bookworm): PASS.
- CentOS Stream 9: PASS.
- Fedora 41 (container image): PASS, with a repository output formatting issue addressed in v1.0.1.

The v1.0.1 fix still requires a live retest on Fedora. Other package-manager paths require live distribution testing.

Reference: [Debian Security Tracker](https://security-tracker.debian.org/tracker/CVE-2026-159651).

### check_blockchain_hash.sh

Checks whether a Blockchain wallet hash needs to be converted and uses `blockchain2john.py` to convert it when necessary.

The script expects a single Blockchain wallet hash to be pasted into the terminal.

Requirements:

- Bash
- Python 2.7
- `base64`
- `xz`
- `xxd`
- Standard Linux command-line utilities

Run:

```bash
chmod +x check_blockchain_hash.sh
./check_blockchain_hash.sh
```

Follow the on-screen prompt and paste the Blockchain wallet hash you want to check.

### crack_umbraco_hmacsha256.php

Checks plaintext candidates from a wordlist against Umbraco HMAC-SHA256 password hashes.

The script is designed to process large wordlists without loading the complete wordlist into memory.

Requirements:

- PHP
- PHP Multibyte String extension

Example Debian installation:

```bash
sudo apt install php php-mbstring
```

Before running the script, edit these variables to point to the correct files:

```php
$wordlist = "wordlist/cyclone_hk_v2.txt";
$hash_file = file('tmp_hash.txt', FILE_SKIP_EMPTY_LINES | FILE_IGNORE_NEW_LINES);
```

The hash file must use the following format:

```text
salt==:hash=
```

Run:

```bash
php crack_umbraco_hmacsha256.php
```

### go_compiler.sh

An interactive Go cross-compilation script for Linux, Windows and macOS.

The script detects Go source files in the current directory, allows the user to select an application and performs formatting, dependency preparation and compilation.

Requirements:

- Bash
- Go
- UPX
- A Go source file in the current directory

Run the script from the directory containing the Go source code:

```bash
chmod +x go_compiler.sh
./go_compiler.sh
```

Review the script before running it. It contains build and module-management behavior intended for standalone Go programs and may not be appropriate for an existing multi-module project.

### install_cuda.py

Installs current NVIDIA drivers and CUDA using NVIDIA's official runfile installers.

The current script focuses on:

- Debian 12
- Debian 13
- Proxmox systems based on supported Debian releases
- CUDA 13.x and newer

The script downloads and verifies the NVIDIA driver and CUDA installers before modifying an existing installation. It can remove older runfile and APT-managed NVIDIA installations before installing the selected components.

Requirements:

- A supported Debian-based x86-64 system
- Root access
- Internet access
- A supported NVIDIA GPU
- Appropriate kernel headers and build tools

Run:

```bash
sudo python3 install_cuda.py
```

This script makes major system changes, including modifying NVIDIA driver and CUDA installations. Review the script, maintain current backups and ensure that you have console access before running it on a remote or production system.

Official NVIDIA CUDA downloads:

https://developer.nvidia.com/cuda-downloads

### install_cuda_proxmox.sh

Legacy Bash installer for NVIDIA CUDA on Proxmox 7.x systems based on Debian 11.

```bash
sudo ./install_cuda_proxmox.sh
```

This script does not support Proxmox 8.x because of incompatible package dependencies.

For current Debian and Proxmox systems, use:

- [`install_cuda.py`](install_cuda.py)

### install_go.sh

Automatically downloads and installs the latest Go release for the detected Linux architecture.

Supported architectures include:

- Linux 386
- Linux AMD64
- Linux ARMv6
- Linux ARM64

The script has been tested on Debian AMD64 and Raspberry Pi OS ARM systems.

Run:

```bash
chmod +x install_go.sh
./install_go.sh
```

If Go is already installed, the script prompts before upgrading or reinstalling it.

The script installs Go under:

```text
/usr/local/go
```

It also adds the following directory to the user's `PATH` through `.bashrc`:

```text
/usr/local/go/bin
```

Official Go installation documentation:

https://go.dev/doc/install

### intro_to_go.txt

A basic introduction to:

- Installing Go
- Confirming the installed Go version
- Initializing a Go module
- Downloading dependencies
- Running Go source code
- Compiling Go applications
- Building stripped binaries
- Cross-compiling Go applications

Documentation:

https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### ip_lookup.py

Reads a file containing IP addresses, performs IP geolocation lookups using `ipinfo.io` and generates statistics for the countries represented in the input.

The script reports:

- Total IP addresses
- Unique IP addresses
- Country totals
- Detailed information for each unique IP address

Requirements:

- Python 3
- Python `requests` package
- Internet access

Install the Python dependency:

```bash
python3 -m pip install requests
```

Run:

```bash
python3 ip_lookup.py ip_addresses.txt
```

An optional ipinfo.io API token can be provided for increased rate limits:

```bash
python3 ip_lookup.py ip_addresses.txt --api YOUR_API_TOKEN
```

Results are written to a timestamped file using the following naming format:

```text
ip_YYYYMMDD_HHMMSS.txt
```

### vastai_htp_setup.sh

Configures a new Vast.ai instance to run a Hashtopolis agent.

Before running the script, edit the following values:

```bash
HTP_SERVER="https://htp_server.com"
HTP_VOUCHER="htp_voucher"
```

Requirements:

- A Debian or Ubuntu-based Vast.ai instance
- Root access
- A working Hashtopolis server
- A valid Hashtopolis voucher

Run:

```bash
chmod +x vastai_htp_setup.sh
sudo ./vastai_htp_setup.sh
```

The script installs the required packages, updates PCI device information, downloads the Hashtopolis Python agent, creates its configuration file and starts the agent.

Do not publish a configured copy of the script containing a private Hashtopolis server address or voucher.

### xz_cve-2024-3094-detect.sh

Checks a Linux system for indicators associated with the XZ Utils backdoor identified as CVE-2024-3094.

The script checks:

- The `liblzma` library used by `sshd` or `xz`
- Known suspicious function signatures
- Installed XZ package versions
- Package information from supported Linux package managers

Supported package managers:

- `dpkg`
- `rpm`
- `pacman`

The script has been tested on:

- Debian 12 AMD64
- Ubuntu 22.04 AMD64
- Fedora 39 AMD64
- CentOS 9 AMD64
- Arch Linux AMD64

Run:

```bash
chmod +x xz_cve-2024-3094-detect.sh
./xz_cve-2024-3094-detect.sh
```

References:

- https://nvd.nist.gov/vuln/detail/CVE-2024-3094
- https://github.com/advisories/GHSA-rxwq-x6h5-x525
- https://www.openwall.com/lists/oss-security/2024/03/29/4

The script provides a local diagnostic result but should not replace vendor security guidance, package verification or a complete incident investigation.

## Security and Usage Notes

- Review scripts before running them.
- Verify that a script supports your operating system and distribution version.
- Back up important data and configuration before running installation scripts.
- Keep an active console session available when modifying GPU drivers on a remote system.
- Do not store API keys, server credentials or reusable vouchers in public files.
- Test system-modifying scripts in a non-production environment when possible.
- Only use password recovery and hash-checking scripts on systems and data you own or are authorized to test.

## License

See [LICENSE](LICENSE) for licensing information.

If you found these scripts helpful, please consider giving this repository a star!
