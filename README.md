# Linux Unit – CSE111

This document summarizes the **Linux Unit** of **CSE111: Orientation to Computing – I**.  
It introduces Linux fundamentals, directory structures, file systems, and practical shell commands.

---

## Learning Outcomes

By the end of this unit, you should be able to:

- Understand the role of Linux as an operating system  
- Compare Linux and Windows in terms of design and functionality  
- Navigate the Linux file system hierarchy  
- Execute basic and intermediate shell commands  
- Manage files, directories, and permissions  
- Work with processes, users, and groups  
- Apply Linux skills to practical computing tasks  

---

## Linux File System Hierarchy

The Linux file system is structured as a tree starting at the root `/`.

```

/
├── bin    → Essential user binaries
├── boot   → Boot loader files
├── dev    → Device files
├── etc    → System configuration files
├── home   → User home directories
│   ├── user1
│   └── user2
├── lib    → Shared libraries
├── tmp    → Temporary files
├── usr    → User programs and data
└── var    → Variable data (logs, spool files)

```

---

## Common Linux Commands

### File and Directory Management
```bash
pwd             # Print working directory
ls -l           # List files with details
cd /path        # Change directory
mkdir test      # Create new directory
rm file         # Remove file
rmdir dir       # Remove empty directory
```

### File Operations

```bash
cat file.txt        # View file contents
cp file1 file2      # Copy file
mv old new          # Rename or move file
touch newfile.txt   # Create empty file
nano file.txt       # Edit file
```

### Permissions

```bash
ls -l                   # Show permissions
chmod 755 file.sh       # Change permissions
chown user file.txt     # Change ownership
```

### Process Management

```bash
ps aux          # List processes
top             # Monitor processes
kill 1234       # Kill process with PID 1234
```

---

## Linux vs Windows – Quick Comparison

| Feature           | Linux                  | Windows          |
| ----------------- | ---------------------- | ---------------- |
| Kernel Type       | Monolithic             | Hybrid           |
| File System       | ext4, xfs, btrfs, etc. | NTFS, FAT32      |
| Command Interface | Shell (Bash, Zsh)      | CMD / PowerShell |
| Security          | User/Group permissions | ACL-based        |
| Open Source       | Yes                    | No               |

---

## Practice Exercises

1. Create a directory `cse111/linux` and navigate into it.
2. Create a text file `notes.txt`, write “Hello Linux” inside, and display its contents.
3. Change permissions of the file so that only the owner can read and write.
4. Use `ps` to find your shell’s PID, then terminate it with `kill`.
5. Compare `ls -l` output before and after changing permissions with `chmod`.

---

## Recommended Books

* *Operating System Concepts* – Abraham Silberschatz, Peter B. Galvin, Greg Gagne
* *UNIX and Linux System Administration Handbook* – Evi Nemeth et al.
* *Modern Operating Systems* – Andrew S. Tanenbaum

---

## Summary

Linux is a powerful open-source operating system widely used in servers, development, and embedded systems.
Mastering Linux basics provides strong foundations in computing, scripting, and system administration.

---
