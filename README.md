# HP Spectre — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Spectre** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Spectre Pro x360 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Spectre-Hackintosh-EFI/releases/download/latest/HP-Spectre-Pro-x360-G2-EFI.7z) · [Details](https://ocboot.com/hp-spectre-pro-x360-g2-efi/) |
| **HP Spectre x360 Convertible** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Spectre-Hackintosh-EFI/releases/download/latest/HP-Spectre-x360-Convertible-EFI.7z) · [Details](https://ocboot.com/hp-spectre-x360-convertible-efi/) |

## Model Notes & BIOS Settings

Standard OpenCore BIOS settings apply (disable Secure Boot, enable AHCI for SATA, disable CSM/Legacy Boot where applicable).

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Spectre-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
