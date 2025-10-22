# Fawn - HackTheBox CTF Walkthrough

## Machine Information
- **Machine Name:** Fawn
- **IP Address:** 10.129.50.100
- **Difficulty:** Very Easy
- **Operating System:** Unix/Linux

## Table of Contents
1. [Reconnaissance](#reconnaissance)
2. [Enumeration](#enumeration)
3. [Exploitation](#exploitation)
4. [Flag Capture](#flag-capture)
5. [Key Takeaways](#key-takeaways)

---

## Reconnaissance

### Initial Nmap Scan

First, I performed an Nmap scan to identify open ports and running services on the target machine.

**Command:**
```bash
nmap -sV -sC -p 21,22,80,443,445,3389 10.129.50.100
```

**Flags Explained:**
- `-sV`: Version detection - probes open ports to determine service/version info
- `-sC`: Default scripts - runs a collection of default NSE scripts for enumeration
- `-p`: Specifies ports to scan

**Results:**
```
PORT     STATE  SERVICE       VERSION
21/tcp   open   ftp           vsftpd 3.0.3
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-rw-r--r--    1 0        0              32 Jun 04  2021 flag.txt
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to ::ffff:10.10.14.15
|      Logged in as ftp
|      TYPE: ASCII
|      vsFTPd 3.0.3 - secure, fast, stable
|_End of status
22/tcp   closed ssh
80/tcp   closed http
443/tcp  closed https
445/tcp  closed microsoft-ds
3389/tcp closed ms-wbt-server
Service Info: OS: Unix
```

### Key Findings

1. **FTP Service (Port 21)**: Running vsftpd 3.0.3
2. **Anonymous Login**: Enabled on the FTP server
3. **Flag File**: A file named `flag.txt` is visible in the FTP directory
4. **Other Ports**: All other common ports (SSH, HTTP, HTTPS, SMB, RDP) are closed

---

## Enumeration

### FTP Service Analysis

The Nmap scan revealed critical information:

**Vulnerability Identified:** Anonymous FTP login is enabled

This is a significant security misconfiguration. Anonymous FTP allows anyone to connect without authentication by using "anonymous" as the username and any password (typically an email address or "anonymous").

**What is vsftpd?**
- vsftpd stands for "Very Secure FTP Daemon"
- Despite its name, misconfigurations can make it vulnerable
- Version 3.0.3 is relatively recent and not known to have critical vulnerabilities
- The issue here is the configuration, not the software itself

**File Discovered:**
- `flag.txt` (32 bytes, world-readable permissions)
- Owner: root (UID 0)
- Modified: June 04, 2021

---

## Exploitation

### Connecting to FTP

Since anonymous FTP is enabled, we can connect without valid credentials.

**Method 1: Using FTP Client**

```bash
ftp 10.129.50.100
```

When prompted:
- **Username:** `anonymous`
- **Password:** `anonymous` (or press Enter)

**Method 2: Using Non-Interactive FTP**

```bash
ftp -n 10.129.50.100 << EOF
user anonymous anonymous
ls -la
get flag.txt
bye
EOF
```

**FTP Commands Used:**
- `user anonymous anonymous`: Login with username "anonymous" and password "anonymous"
- `ls -la`: List all files with detailed information
- `get flag.txt`: Download the flag file to local machine
- `bye`: Close the FTP connection

### Directory Listing

```
drwxr-xr-x    2 0        121          4096 Jun 04  2021 .
drwxr-xr-x    2 0        121          4096 Jun 04  2021 ..
-rw-r--r--    1 0        0              32 Jun 04  2021 flag.txt
```

**Permissions Breakdown:**
- `-rw-r--r--`: Owner can read/write, group and others can only read
- First `0`: Owned by root (UID 0)
- Second `0`: Belongs to root group (GID 0)
- `32`: File size in bytes

---

## Flag Capture

### Retrieving the Flag

After downloading `flag.txt`, I read its contents:

```bash
cat flag.txt
```

**Flag:** `035db21c881520061c53e0536e44f815`

✅ **Root flag successfully captured!**

---

## Key Takeaways

### Vulnerabilities Exploited

1. **Anonymous FTP Access**: The primary vulnerability was the misconfigured FTP server allowing anonymous authentication
2. **Sensitive Data Exposure**: The root flag was stored in a world-readable location accessible via FTP

### Security Lessons

**For System Administrators:**
1. **Disable Anonymous FTP**: Unless absolutely necessary for public file sharing, anonymous FTP should be disabled
2. **Principle of Least Privilege**: Sensitive files should never be accessible without proper authentication
3. **Regular Security Audits**: Regularly review service configurations for security misconfigurations
4. **Use Secure Alternatives**: Consider SFTP (SSH File Transfer Protocol) instead of FTP for secure file transfers

**For Penetration Testers:**
1. **Start with Basic Enumeration**: Simple Nmap scans can reveal critical vulnerabilities
2. **Check Default Configurations**: Many services have insecure default settings
3. **Anonymous Access**: Always test for anonymous access on services like FTP, SMB, and databases
4. **Read NSE Script Output**: Nmap scripts often provide valuable information about misconfigurations

### Tools Used

| Tool | Purpose | Command Example |
|------|---------|-----------------|
| Nmap | Port scanning and service detection | `nmap -sV -sC -p 21 10.129.50.100` |
| FTP Client | File transfer protocol client | `ftp 10.129.50.100` |

### Attack Chain Summary

```
1. Nmap Scan → Discovered FTP on port 21
2. Identified Anonymous Login → No authentication required
3. Listed FTP Directory → Found flag.txt
4. Downloaded Flag → Retrieved root flag
5. Mission Complete → Flag captured!
```

---

## Additional Information

### What is FTP?

**File Transfer Protocol (FTP)** is a standard network protocol used for transferring files between a client and server on a computer network.

**FTP Modes:**
- **Active Mode**: Server initiates data connection to client
- **Passive Mode**: Client initiates both control and data connections

**Security Concerns:**
- FTP transmits credentials and data in **plaintext**
- Susceptible to packet sniffing and man-in-the-middle attacks
- Anonymous access can expose sensitive information

### Recommended Mitigations

1. **Disable Anonymous Access**:
   ```bash
   # In vsftpd.conf
   anonymous_enable=NO
   ```

2. **Use SFTP Instead**: Provides encryption and authentication via SSH

3. **Implement Access Controls**: Use firewall rules to restrict FTP access to specific IP addresses

4. **Enable Logging**: Monitor FTP access for suspicious activity

5. **Use Strong Authentication**: Implement strong passwords and consider certificate-based authentication

---

## Conclusion

The "Fawn" machine demonstrates a common real-world misconfiguration where FTP services are left with anonymous access enabled. This beginner-level CTF emphasizes the importance of:

- Proper service configuration
- The principle of least privilege
- Basic enumeration techniques
- Understanding file permissions

**Time to Compromise:** < 5 minutes  
**Difficulty Rating:** 1/10 (Very Easy)  
**Primary Skill Tested:** Service enumeration and basic FTP usage

---

**Date Completed:** October 22, 2025  
**Author:** Jack  
**Platform:** HackTheBox
