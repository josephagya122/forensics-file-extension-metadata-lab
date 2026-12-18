# Practical Lab 4: File Extension & Metadata

> **Author:** Joseph Agyapong (`C11/26/ACIS/17354`)\
> **Environment:** Kali Linux (Oracle VirtualBox VM), user `joseph`\
> **Evidence Image:** `NTFS.001` (`262,694,912` bytes)\
> **Verified MD5 Hash:** `fa7eecd50a691ab3245653ae91b762b2`\
> **Submission Note:** Screenshots and raw evidence captures are maintained in a separate submission file.

---

## GitHub Repository Suggestions & Short Description

### Suggested Repository Names

* `digital-forensics-lab4-metadata`
* `forensics-file-extension-metadata-lab`
* `ntfs-metadata-timestamp-analysis-lab4`
* `kali-evidence-search-metadata-lab`

### Short Description (GitHub "About" Box)

> Read-only NTFS disk image acquisition, MD5 integrity verification, recursive `find` searches, `stat` metadata inspection, and MAC timestamp forensics in Kali Linux.

---

## Overview

This repository documents **Practical Lab 4: File Extension & Metadata**, covering forensic evidence preservation, automated file discovery, metadata verification, and MAC timestamp behavior (`atime`, `mtime`, `ctime`, and `Birth`). All disk-image inspection steps were performed in read-only mode to preserve evidentiary integrity, while timestamp experiments were conducted in a writable workspace (`~/searchLab`).

---

## Repository Structure

```text
.
├── README.md                        # Mark-ready lab documentation and findings
└── (external submission)
    ├── practical_lab_4_report.pdf   # Formal report (no embedded screenshots)
    └── lab4_evidence_screenshots.pdf# Numbered screenshots (Evidence 1–7)
```

---

## Lab Workflow & Findings

### Part 1: Evidence Acquisition, Integrity & Read-Only Mounting

1. Created working directory `~/searchLab` and downloaded `NTFS.001` (`262,694,912` bytes).
2. Verified integrity with `md5sum NTFS.001` $\rightarrow$ `fa7eecd50a691ab3245653ae91b762b2`.
3. Inspected partition layout with `file NTFS.001` (DOS/MBR boot sector; partition 1 starting at sector `128`).
4. Attached read-only loop device:

   ```bash
   sudo losetup --partscan --find --show --read-only NTFS.001
   ```

   Mapped to `/dev/loop0` with partition `/dev/loop0p1` (verified via `lsblk /dev/loop0`).
5. Mounted read-only to `/mnt/ntfs_usb` (`sudo mount -o ro /dev/loop0p1 /mnt/ntfs_usb`) and listed structure with `tree /mnt/ntfs_usb` (`forTeaching`, `HelloNTFS.docx`, `System Volume Information`; 14 files across the volume).

### Part 2: Searching by Name, Extension, Wildcard & Regex

| Search Type | Command | Observed Output | Forensic Note |
| :--- | :--- | :--- | :--- |
| Case-insensitive name | `find . -iname hash.TXT` | `./forTeaching/hash.txt` | Ignores extension casing |
| Regular `.txt` files | `find . -type f -name "*.txt"` | `./forTeaching/hash.txt`, `./forTeaching/pdfM57-Jean-hash.txt` | Case-sensitive; skips `crack_word_lab.TXT` |
| Wildcard pattern | `find . -type f -name "*123*"` | `encrypted_file_123abc_2013_v.docx`, `how_to_crack_pwd_123.pdf`, `how_to_crack_pwd_abc123.pdf` | Matches substring anywhere in filename |
| Regex pattern | `find . -type f -regextype egrep -regex ".*[0-9]+\..*"` | `how_to_crack_pwd_123.pdf`, `how_to_crack_pwd_abc123.pdf` | Matches digits immediately before extension |

### Part 3: Metadata Searches & `stat` Verification

| Check | Command | Observed Output | Notes |
| :--- | :--- | :--- | :--- |
| Permissions | `find ./forTeaching -type f -perm 777 -print` | All 11 files in `./forTeaching` | NTFS mount permission mapping |
| Size filter | `find . -type f -size +100k` | `how_to_crack_pwd_123.pdf`, `how_to_crack_pwd_abc123.pdf`, `nps-2008-jean_outlook.pst`, `office2john.py` | Files larger than 100 KB |
| Recent modification | `find . -type f -mmin -60` | *(empty / no matches)* | Expected; image files predate window |
| Metadata inspection | `stat ./forTeaching/hash.txt` | Size `194`, Inode `43`, `0755/-rwxr-xr-x`, `Access` `2018-10-08 14:13:24 -0400`, `Modify` `2018-10-02 11:30:00 -0400`, `Change` `2018-10-02 11:31:48 -0400` | Confirms historical timestamps |

### Part 4: Writable Timestamp Experiment (`testTimeStamp.txt`)

Inode `3145853` (`joseph`, `0664/-rw-rw-r--`, baseline `Birth` `2026-12-18 04:25:15 -0500`):

| Step | Action | Size | `atime` (Access) | `mtime` (Modify) | `ctime` (Change) | Observation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Create file | 12 B | `04:25:15` | `04:25:15` | `04:25:15` | Initial creation baseline |
| 2 | Append content | 67 B | `04:25:15` | `04:36:51` | `04:36:51` | Content edit updates `mtime` and `ctime` (extra pasted tokens accounted for size) |
| 3 | `chmod 664` | 67 B | `04:25:15` | `04:36:51` | `04:37:31` | Metadata-only change updates `ctime` |
| 4 | `cat` read | 67 B | `04:40:18` | `04:36:51` | `04:37:31` | Read updated `atime` in this run |

### Part 5: Timestamp Reliability & Corroboration

Filesystem timestamps alone cannot prove when an event occurred because they can be manipulated or shifted unintentionally:

* **Clock manipulation:** Adjusting system time (e.g., `sudo date -s`).
* **Direct forging:** Overwriting MAC times with `touch -t`.
* **Timestamp cloning:** Copying reference times via `touch -r`.
* **Routine operations:** Copies, moves, or backups altering metadata.

**Independent corroboration sources:** System/authentication logs (`auth.log`, `syslog`, Windows Event Logs), browser download history, email headers, and network packet captures (PCAPs).

### Cleanup & Preservation

```bash
sudo umount /mnt/ntfs_usb
sudo losetup -d /dev/loop0
lsblk /dev/loop0
```

Cleanup succeeded with no remaining active loop block device for `/dev/loop0`.
