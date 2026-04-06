# Linux — CLI Foundations & Security Challenges

<div align="center">

![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Security](https://img.shields.io/badge/CTF-OverTheWire-black?style=for-the-badge)
![SSH](https://img.shields.io/badge/SSH-Key_Auth-blue?style=for-the-badge)

**Linux command line proficiency demonstrated through reference documentation and solved CTF security challenges covering permissions, cron jobs, SSH keys, Git, and network services.**

</div>

---

## CTF Walkthroughs — OverTheWire Bandit

> OverTheWire Bandit is a wargame that tests real Linux CLI skills — each level requires you to find a password using nothing but the command line. These walkthroughs cover 30 levels across file permissions, binary inspection, encoding, compression, SSH, networking, and Git.

| Levels | Key skills |
|--------|-----------|
| [Levels 1–10](projects/OverTheWireBandit1-10.md) | File navigation, hidden files, `find`, `grep`, `strings`, `uniq`, pipes |
| [Levels 11–20](projects/OverTheWireBandit11-20.md) | Base64, ROT13, multi-layer decompression, SSH keys, `netcat`, OpenSSL, `nmap`, `diff`, setuid binaries |
| [Levels 21–30](projects/OverTheWireBandit21-30.md) | Local listeners, cron jobs, writing cron scripts, brute forcing, restricted shell escape, Git history |

### Skills demonstrated across all 30 levels

- **File system mastery** — `find`, `file`, `strings`, hidden files, special filenames
- **Text processing** — `grep`, `sort`, `uniq`, pipes, redirects
- **Encoding & crypto** — Base64, ROT13
- **Compression** — gzip, bzip2, tar, multi-layer extraction
- **SSH** — key-based auth, agent forwarding, inline SSH commands
- **Networking** — `netcat`, `nmap`, OpenSSL TLS connections
- **Cron jobs** — reading, understanding, and writing cron scripts
- **Git** — clone, log, branch, history inspection
- **Security** — setuid binaries, restricted shell escapes, privilege escalation patterns

---

## Reference Guide

📖 [Linux Reference Guide](linux-reference.md) — command-line operations used in production DevOps environments.

| Topic | Commands |
|-------|---------|
| Navigation | `ls`, `pwd`, `cd` |
| File operations | `touch`, `echo`, `cat`, `cp`, `mv`, `rm`, `mkdir` |
| Content viewing | `head`, `tail`, `grep` |
| Vim | insert mode, save/quit, force quit |
| Users & groups | `useradd`, `passwd`, `usermod`, `groupadd`, `gpasswd` |
| Permissions | `chmod` (symbolic), `chown`, `chgrp` |
| Environment | `export`, `$PATH`, `.zshrc`/`.bashrc` sourcing |
| Shell scripts | shebang, `chmod +x`, variables |
| Aliases & history | `alias`, `Ctrl+R`, `!` |

---

## Repository Structure

```
linux/
├── README.md                          ← you are here
├── linux-reference.md                 ← reference guide
└── projects/
    ├── OverTheWireBandit1-10.md       ← Levels 1–10 walkthrough
    ├── OverTheWireBandit11-20.md      ← Levels 11–20 walkthrough
    └── OverTheWireBandit21-30.md      ← Levels 21–30 walkthrough
```

---

<div align="center">

Built by [Zain Raza Jafri](https://linkedin.com/in/zainjafri4) · [GitHub](https://github.com/zainjafri4)

</div>
