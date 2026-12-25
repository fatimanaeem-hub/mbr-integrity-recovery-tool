# MBR Integrity Verifier and Recovery Tool

A digital forensics tool that reads the boot sectors of a disk, checks them for tampering, and restores damaged MBR boot code from a clean image.

Digital Forensics group project, FAST NUCES Islamabad, 2026.

**Stack:** Python, Tkinter, SHA-256, ReportLab

## Features

- Reads the MBR and GPT header from disk images, including split images (`.001`, `.002`, ...)
- Reads live physical disks on Windows
- Parses the MBR partition table and GPT header fields
- Hashes the 440-byte boot code with SHA-256 and compares it to a known-good value
- Checks the GPT signature and header structure
- Restores boot code from a clean image
- Exports results as a PDF ([sample report](docs/sample_report.pdf))

## Run it

Needs Python 3.10 or later.

```bash
pip install -r requirements.txt
python main.py
```

In the window, load a disk image, then verify, corrupt, recover, or export a report.

**Work on a copy of your image.** "Corrupt MBR" and "Recover Boot Code" both write to the loaded file.

## Use it from code

```python
from core.disk_reader import read_mbr_from_image
from core.mbr_parser import extract_boot_code, parse_partition_table
from core.integrity_checker import check_mbr_integrity

mbr = read_mbr_from_image("disk.vhd")
print(parse_partition_table(mbr))
print(check_mbr_integrity({"boot_code": extract_boot_code(mbr)}))
```

## Project structure

```
core/     disk reading, MBR and GPT parsing, integrity checks, recovery
GUI/      desktop window
Report/   PDF report generator
tests/    test and demo scripts
```

The test images are about 1 GB each, so they are not included. The scripts in `tests/` expect your own images. Run them from the project root with the root on `PYTHONPATH`.

## Known limitations

- The known-good hash is fixed in `core/integrity_checker.py`. A healthy disk with different boot code will show as corrupted until you update it with `tests/generate_hash.py`.
- A disk that uses only MBR will show its GPT check as corrupted, because it has no GPT header.
- The GPT check does not verify the CRC32 checksum.
- Live disk reading works only on Windows and needs administrator rights.

Use this tool only on disks you own or have permission to examine.

## Team

Fatima Naeem, Syeda Shanzay Shah, Sarita Sangrez, Rumaisah Haroon
