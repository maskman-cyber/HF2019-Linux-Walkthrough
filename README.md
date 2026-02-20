# HF2019 Linux Walkthrough

## 📌 Overview
This report documents the security assessment of the HF2019 Linux machine.  
The objective was to identify vulnerabilities, obtain initial access, and escalate privileges to root level.

This lab demonstrates how multiple small misconfigurations can be chained together to achieve full system compromise.

---

## 🧰 Tools Used
- arp-scan  
- Nmap  
- FTP  
- WPScan  
- Metasploit Framework  
- John the Ripper  
- SSH  

---

## 🌐 1. Network Discovery

To identify the target machine within the local network, an ARP scan was performed:

```bash
arp-scan -l
```

This revealed the IP address associated with the HF2019 machine.

**Lesson Learned:**  
Always confirm the correct target IP before performing deeper enumeration.

---

## 🔍 2. Service Enumeration

A detailed Nmap scan was conducted:

```bash
nmap -sC -sV -Pn <target-ip>
```

### Flag Explanation:
- `-sC` → Runs default NSE scripts  
- `-sV` → Detects service versions  
- `-Pn` → Skips host discovery  

### Key Findings:
- Multiple open ports
- FTP service allowing anonymous login
- Web service running WordPress

Enumeration revealed that anonymous access was enabled on the FTP service.

---

## 📂 3. Anonymous FTP Access

The FTP service allowed login using anonymous credentials:

```bash
ftp <target-ip>
```

After authentication, directory contents were listed:

```bash
ls
```

During enumeration, a sensitive file was discovered:

```
wp-config.php
```

---

## 🔎 4. Credential Exposure

The `wp-config.php` file contains WordPress configuration details, including database credentials.

After downloading the file:

```bash
get wp-config.php
cat wp-config.php
```

Database credentials were found stored in plaintext.

### Security Issue:
- Anonymous FTP enabled
- Sensitive configuration file exposed
- Credentials stored in plaintext

---

## 🌐 5. WordPress Enumeration

The web application was analyzed further.

To enumerate plugins and vulnerabilities:

```bash
wpscan --url http://<target-ip> --enumerate vp
```

WPScan identified an installed plugin:

```
wp-google-maps
```

The detected version was potentially vulnerable.

---

## 🚨 6. Vulnerability Research

Public exploit databases and the Metasploit Framework were used to research the plugin.

Within Metasploit:

```bash
msfconsole
search wp_google_maps
```

A module indicating a SQL Injection vulnerability was identified.

The module was configured and executed against the target, successfully extracting user credential hashes from the WordPress database.

---

## 🔓 7. Password Hash Cracking

The extracted hash was saved locally and cracked using John the Ripper:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

The password was successfully recovered due to weak password selection.

### Why This Worked:
- SQL Injection vulnerability
- Weak password
- Use of common wordlist

---

## 🔑 8. Gaining SSH Access

Using the recovered credentials, SSH access was attempted:

```bash
ssh <username>@<target-ip>
```

Authentication was successful.

This confirmed password reuse across services — a common real-world security issue.

User-level access was obtained.

---

## 👑 9. Privilege Escalation

Sudo privileges were checked:

```bash
sudo -l
```

The user was permitted to execute commands with elevated privileges.

Using the available permissions, root access was successfully obtained.

Verification:

```bash
whoami
```

Output:

```
root
```

---

## 🚨 Risk Assessment

| Vulnerability | Impact |
|--------------|--------|
| Anonymous FTP | Information disclosure |
| Exposed wp-config.php | Credential exposure |
| SQL Injection | Database compromise |
| Weak password | Account takeover |
| Password reuse | Lateral movement |
| Excessive sudo privileges | Full system compromise |

---

## 🧠 Key Lessons Learned

- Proper enumeration is critical.
- Anonymous access should never be enabled on production systems.
- Sensitive configuration files must be restricted.
- Plugins should be regularly updated.
- Strong passwords must be enforced.
- Sudo permissions should follow the principle of least privilege.

---

## 🎯 Conclusion

The HF2019 Linux machine demonstrates how small misconfigurations can be chained together to achieve full compromise.

The attack path included:

1. Anonymous FTP access  
2. Credential exposure  
3. Exploitation of vulnerable WordPress plugin  
4. Password cracking  
5. SSH access via credential reuse  
6. Privilege escalation to root  

This lab reinforces a key cybersecurity principle:

> Minor weaknesses, when combined, can lead to critical system compromise.

---

## ⚖ Disclaimer

This write-up is for educational purposes only.  
All testing was conducted in a controlled lab environment.
