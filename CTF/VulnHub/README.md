# DC-1 VulnHub Machine – Penetration Testing Walkthrough

A simplified, step‑by‑step walkthrough of exploiting the DC-1 vulnerable machine (VulnHub).  
**Goal:** Gain web admin access → execute code → reverse shell → privilege escalation → `root`.

---

## 🖥️ Environment
| Role | IP | OS / Service |
|------|----|--------------|
| **Attacker (Kali)** | `192.168.75.128` | Kali Linux |
| **Target (DC-1)** | `192.168.75.129` | Debian 7, Apache 2.2.22, PHP 5.4, Drupal 7.x |

**Objective:** `www-data` → `root`

---

## 🔑 Key Concepts (Simplified)

| Term | Meaning | Why it matters in this lab |
|------|----------|----------------------------|
| `www-data` | Default Linux user that runs web servers (Apache/Nginx). | Exploiting the web app drops you here. Limited permissions, need privilege escalation. |
| `SUID` (Set User ID) | A file permission that lets a binary run with its **owner’s** privileges (usually `root`). | If a SUID binary is misconfigured, `www-data` can execute it to gain root. |
| `sudo` Misconfiguration | `sudo` allows authorized users to run programs as another user (typically `root`). | `sudo -l` revealed `www-data` could run `sudo -s` **without a password** → instant root. |
| Reverse Shell | Target machine initiates a connection back to the attacker, delivering an interactive terminal. | Bypasses web UI limits and gives a stable command session. |
| PTY (Pseudo‑Terminal) | Full‑featured terminal supporting job control, arrows, and background processes. | Basic netcat shells are “broken”; `pty.spawn()` upgrades them to a usable terminal. |

---

## 🛠️ Step‑by‑Step Exploitation

### ✅ Step 1: Initial Access (Drupalgeddon / CVE‑2014‑3704)
The Drupal site has a known SQL injection vulnerability in the password reset module. A Python script injects a new admin account directly into the database.

```bash
# Generate new admin credentials
python3 drupalgeddon.py -t http://192.168.75.129/ -u testadmin -p testpass
