# Automated Disk Cleanup Tool

A Python-based file cleanup automation tool that recursively scans a directory, detects duplicate files using MD5 checksums, and removes duplicate copies while preserving one original file.

---

## 1. Features

* Recursive directory scanning
* MD5 checksum-based duplicate detection
* Groups files with identical content
* Automatically removes duplicate files
* Preserves one copy from each duplicate group
* Reports the total number of deleted files

---

## 2. Tech Stack

* Python
* hashlib
* os

---

## 3. How It Works

```text
Input Directory
      ↓
Recursive File Scan
      ↓
Read File Content
      ↓
Calculate MD5 Checksum
      ↓
Group Files by Checksum
      ↓
Identify Duplicate Groups
      ↓
Keep One Original
      ↓
Delete Duplicate Copies
      ↓
Display Deletion Count
```

---

## 4. Project Structure

```text
automated-disk-cleanup-tool/
│
├── DirectoryCheckSumDeleteFinal.py
├── README.md
├── .gitignore
└── requirements.txt
```

---

## 5. Core Functions

### CalculateCheckSum(FileName)

Calculates the MD5 checksum of a file by reading its contents in binary mode and processing the data in chunks.

**Input:** File path
**Returns:** MD5 checksum

### FindDuplicate(DirectoryName)

Recursively scans the specified directory using `os.walk()`, calculates checksums for files, and groups files having the same checksum.

**Input:** Directory path
**Returns:** Dictionary containing checksum-to-file mappings

### DeleteDuplicate(DirectoryName)

Identifies duplicate file groups, preserves the first file in each group, and deletes the remaining copies.

**Input:** Directory path
**Output:** Total number of deleted files

---

## 6. Installation

```bash
git clone https://github.com/pss-aditya/automated-disk-cleanup-tool.git
cd automated-disk-cleanup-tool
```

No external packages are required.

---

## 7. Usage

Update the directory name in the script:

```python
Data = DeleteDuplicate("Test")
```

Then run:

```bash
python DirectoryCheckSumDeleteFinal.py
```

---

## 8. Example

```text
Duplicate Group
├── file1.txt        ← Keep
├── file1_copy.txt   ← Delete
└── file1_backup.txt ← Delete

Total Deleted Files are : 2
```

---

## 9. How Duplicate Detection Works

Files are grouped using their MD5 checksum:

```text
Checksum
   ↓
File A ──────┐
File B ──────┼── Same checksum → Duplicate group
File C ──────┘
```

Files with the same checksum are treated as duplicate candidates.

---

## 10. Limitations

* Uses MD5 for content-based duplicate detection.
* Keeps the first encountered file and deletes the remaining copies.
* No graphical interface.
* No recovery/undo mechanism after deletion.

---

## 11. License

This project is available for educational purposes.
