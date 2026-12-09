# Cybersecurity & Systems Engineering Notes

Welcome to my technical knowledge base! I am currently executing an intensive, closed-book training roadmap toward becoming job-ready for **Junior Penetration Testing / AppSec** and **Tier 1 SOC Analyst** roles by **March 2027**.

Rather than relying on passive tutorials or walkthroughs, I document core operating system mechanics, networking protocols, and offensive/defensive security principles in my own words after completing hands-on labs on [pwn.college](https://pwn.college/dojos).

> 🔒 **Academic Integrity Notice:** To respect platform policies, this repository contains **zero challenge flags, walkthroughs, or spoilers**. All documentation focuses strictly on underlying technical concepts, command mechanics, and real-world security applications.

---

## 🗺️ Repository Structure

| Directory | Focus Area | Key Topics Covered | Status |
| :--- | :--- | :--- | :--- |
| [01-linux-fundamentals](./01-linux-fundamentals) | **Linux & Shell Internals** | *Filesystem hierarchy, `$PATH` security, I/O redirection, permissions, process management* | 🟡 **In Progress** |
| `02-computing-and-scripting` | *Systems & Automation* | *Binary execution, Bash scripting, Python automation, memory & CPU basics* | ⚪ Planned |
| `03-networking-and-packets` | *Network Security* | *TCP/IP, DNS, HTTP/HTTPS, `tcpdump`, Wireshark packet inspection, traffic manipulation* | ⚪ Planned |
| `04-web-application-security` | *AppSec & Web Hacking* | *Cross-Site Scripting (XSS), SQL Injection, broken access control, Burp Suite workflows* | ⚪ Planned |
| `05-soc-and-forensics` | *Blue Team & Forensics* | *Host artifact triage, log parsing, SIEM alert analysis, incident investigation* | ⚪ Planned |
| `06-frontend-security-bridge` | *Full-Stack Web Mechanics* | *DOM manipulation, REST APIs, browser storage, authentication tokens* | ⚪ Planned |

---
### Linux Fundamentals Notes

* [Shell Basics & Filesystem Navigation](./01-linux-fundamentals/shell-basics-and-paths.md) — Working directories, relative vs. absolute paths, and basic shell navigation.
* [File Inspection, Filtering & Links](./01-linux-fundamentals/file-inspection-and-manipulation.md) — Reading files, inspecting commands, and understanding file manipulation and links.
* [Querying System Documentation & Help](./01-linux-fundamentals/querying-system-documentation.md) — Reading `man` pages, searching inside and across manuals (`/` and `man -k`), `--help` flags, and shell built-in `help`.

* [File Globbing & Shell Expansion](./01-linux-fundamentals/file-globbing.md) — Wildcard matching (`*`, `?`, `[...]`), path and multi-glob chaining, exclusionary character classes (`[!...]`), and CLI tab completion.

* [Pipes, Redirection, and FIFOs](./01-linux-fundamentals/pipes-redirection-and-fifos.md) — Working with `stdin`, `stdout`, `stderr`, redirection operators, pipes (`|`), process substitution, and named pipes (`mkfifo`).
  
* [Shell Variables](./01-linux-fundamentals/shell-variables.md) — Setting and quoting variables, local vs. exported (`export`) environment scope, command substitution (`$(...)`), and reading input with `read`.

* [Data Manipulation](01-linux-fundamentals/data-manipulation.md) — Base conversions, character translation/deletion (`tr`), stream slicing (`head`), and shell pipeline discipline.

---
## 🛠️ Core Toolchain & Platforms

* **Operating Systems & CLI:** Linux (Ubuntu/Kali), Bash, `grep`/`sed`/`awk`, SSH, Git
* **Security & Analysis:** Wireshark, `tcpdump`, Burp Suite, `netcat`, Python
* **Training Environments:** [pwn.college](https://pwn.college/dojos) (ASU), PortSwigger Web Security Academy, TechyJaunt

---

## 🔗 Public Profiles
* **pwn.college Hacker Profile:**  [https://pwn.college/hacker/Anarchy_0x](https://pwn.college/hacker/Anarchy_0x)
* 
* **LinkedIn:** [https://www.linkedin.com/in/John-Ikenna-Ekwem](https://www.linkedin.com/in/John-Ikenna-Ekwem)
