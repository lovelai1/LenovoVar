# LenovoVar

**LenovoVar** is a UEFI application for reading and modifying SMBIOS-related data on Lenovo systems using the proprietary Lenovo variable storage protocol.

It is mostly based on reverse engineering work from:
[LenovoDMIDecryptor](https://github.com/Shmurkio/LenovoDMIDecryptor)

Original project: [Shmurkio/LenovoVar](https://github.com/Shmurkio/LenovoVar)

---

## Changes in this fork (v1.0.2)

Added a new `randomize` command that automatically generates and writes random values for `uuid`, `serialnumber`, and `mtm` in a single operation.

**What was implemented:**

- `EFI_RNG_PROTOCOL` support — uses hardware entropy source (UEFI 2.4+) when available
- `Xorshift64` PRNG — lightweight pseudo-random generator suitable for UEFI environment (no libc)
- Fallback seeding from `gRT->GetTime()` + `GetNextMonotonicCount()` if hardware RNG is unavailable
- `FormatUuidV4()` — generates RFC 4122 compliant UUID v4 (correct version/variant bits)
- `FormatSerialNumber()` — random 8–10 character alphanumeric string `[A-Z0-9]`
- `FormatMtm()` — random Machine Type Model in Lenovo format: 4 letters + 4 digits
- `RunRandomize()` — writes all three values to UEFI NVRAM via Lenovo variable protocol

---

## Features

* Read SMBIOS-related firmware entries (e.g. UUID, MTM, serial number)
* Modify selected entries directly from the UEFI shell
* **Randomize UUID, serial number, and MTM in one command** *(added in v1.0.2)*
* Command-line interface with structured options (`--key`, `--value`)
* Proper handling of binary fields such as UUID (GUID format)
* Display detailed information about the `LenovoVariableDxe` driver (`driverinfo`)
* Optional suppression of LDBG changelog writes (`--nolog`)

---

## Usage

```text
LenovoVar.efi --help
LenovoVar.efi --version

LenovoVar.efi list
LenovoVar.efi driverinfo

LenovoVar.efi get --key <name>
LenovoVar.efi set --key <name> --value <value>
LenovoVar.efi set --key <name> --value <value> --nolog

LenovoVar.efi randomize
```

---

## Commands

* `list` — List all available keys
* `get` — Read the value of a key
* `set` — Write a value to a key
* `driverinfo` — Display detailed information about the Lenovo DXE driver
* `randomize` — Generate and write random uuid, serialnumber, and mtm *(v1.0.2)*

---

## Options

* `-h`, `--help` — Show help message
* `-v`, `--version` — Show version information
* `--key <name>` — Select entry key
* `--value <value>` — Value to write
* `--nolog` — Disable LDBG changelog writes (if supported)

---

## Supported keys

* `mtm` — Machine Type Model
* `motherboardname` — Motherboard Name
* `serialnumber` — Baseboard Serial Number
* `uuid` — System UUID
* `platformid` — Baseboard Platform ID
* `ossufix` — OS Preload Suffix
* `oa3` — OA3 Key ID

---

## Showcase

### Help / Command Overview

![Help](Images/Help.png)

### Driver Information

![Driver Info](Images/DriverInfo.png)

### Changing the System UUID

![UUID Change](Images/UUID.png)

---

## Notes

* The `--nolog` option works by detouring the internal function responsible for writing LDBG change records.
* This prevents entries from being logged in the firmware changelog (if the hook succeeds).
* The `randomize` command seeds the PRNG from `EFI_RNG_PROTOCOL` first; falls back to wall-clock time + monotonic counter if hardware RNG is unavailable.

---

## Disclaimer

This project is based entirely on reverse-engineered Lenovo InsydeH2O firmware.

* There is no guarantee that it will work correctly on all Lenovo systems
* Firmware modifications always carry a risk of system instability or data loss
* Changing data sizes arbitrarily may corrupt firmware data or even brick the BIOS

**Use at your own risk.**

---

## Precompiled Binary

A precompiled binary is available on the **GitHub Releases** page.
