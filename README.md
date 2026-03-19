# 📦 SCP (Secure Copy) - Complete Guide

## 📌 What is SCP?

**SCP (Secure Copy)** is a command used to transfer files between:
- Local machine ↔ Remote server (EC2)
- Remote server ↔ Local machine
- Server ↔ Server

It works over **SSH (secure connection)**.

---

# 🔐 Basic Syntax

```bash
scp [options] <source> <destination>
```

---

# 🔑 Important Option

| Option | Meaning |
|-------|--------|
| `-i` | Identity file (.pem key for EC2) |
| `-r` | Recursive (for folders) |

---

# 🚀 1. Upload File (Local → EC2)

```bash
scp -i aamer.pem file.txt ubuntu@<EC2-IP>:/home/ubuntu/
```

---

# 📁 2. Upload Folder

```bash
scp -i aamer.pem -r folder_name ubuntu@<EC2-IP>:/home/ubuntu/
```

---

# 📥 3. Download File (EC2 → Local)

```bash
scp -i aamer.pem ubuntu@<EC2-IP>:/home/ubuntu/file.txt .
```

---

# 📁 4. Download Folder

```bash
scp -i aamer.pem -r ubuntu@<EC2-IP>:/home/ubuntu/folder_name .
```

---

# 🧠 Important Rules

### 1️⃣ Always run SCP from where file exists

| Scenario | Run command from |
|----------|----------------|
| Upload | Local machine |
| Download | Local machine |

---

### 2️⃣ Username depends on AMI

| AMI | Username |
|-----|----------|
| Ubuntu | `ubuntu` |
| Amazon Linux | `ec2-user` |

---

### 3️⃣ File vs Folder

- File → normal command  
- Folder → use `-r`

---

# ⚠️ Common Errors & Fixes

## ❌ Not a regular file
👉 Use `-r` if it is a folder

## ❌ File not found
👉 Check file name and extension

## ❌ Permission denied
👉 Check username and `.pem` file

---

# 🔧 Operations Inside EC2

## Copy file
```bash
cp file.txt copy.txt
```

## Copy folder
```bash
cp -r folder folder_backup
```

## Rename / Move
```bash
mv file.txt newfile.txt
mv file.txt folder/
```

## Delete file
```bash
rm file.txt
```

## Delete folder
```bash
rm -r folder
```

---

# 📂 Useful Commands

## List files
```bash
ls
```

## Detailed list
```bash
ls -l
```

## View file
```bash
cat file.txt
```

## Edit file
```bash
nano file.txt
```

---

# ✏️ Save File (Nano)

CTRL + O → Save  
Enter → Confirm  
CTRL + X → Exit  

---

# 🔐 Important Step

```bash
chmod 400 aamer.pem
```

---

# 🔄 Full Flow

## Upload
```bash
scp -i aamer.pem file.txt ubuntu@IP:/home/ubuntu/
```

## SSH
```bash
ssh -i aamer.pem ubuntu@IP
```

## Work
```bash
ls
cat file.txt
```

## Download
```bash
scp -i aamer.pem ubuntu@IP:/home/ubuntu/file.txt .
```

---

# 🧠 Summary

👉 scp = transfer between machines  
👉 cp/mv/rm = inside server operations  
