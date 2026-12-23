<p align="center">
  <img src="banner.png" alt="Rui Costa: systems, networks and security" width="100%" />
</p>

I'm a **software developer in Lisbon** with a strong interest in **security**, looking for a junior role in **backend, systems or application security**.

I like knowing what happens under the hood: how a shell turns text into running processes, where memory goes and when it comes back. Knowing how a system works is also how you see where it breaks, and that's what pulled me towards security.

- **Development:** C and Bash on Linux at the core, plus complete applications in Java and Python/Django
- **Security:** traffic analysis with Wireshark and an email spoofing exercise in my networking courses, and a homelab where I segment, firewall and harden my own network
- **Education:** systems programming at **42 Lisbon**, where other students review every project and I have to defend my code, and Computer Science and Business Management at **Iscte** (in progress)
- **Before this:** several years in technology sales, most recently at **Lenovo**, so I'm used to explaining technical things to people who aren't technical

**Next up:** an application security review of my own web app, Pizzaria Marquês.

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" height="40" alt="c logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" height="40" alt="cplusplus logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="40" alt="java logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="python logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/django/44B78B" height="40" alt="django logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" height="40" alt="bash logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="docker logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="git logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/wireshark" height="40" alt="wireshark logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/proxmox" height="40" alt="proxmox logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/tailscale/808080" height="40" alt="tailscale logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/cloudflare" height="40" alt="cloudflare logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/debian/debian-original.svg" height="40" alt="debian logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/archlinux/archlinux-original.svg" height="40" alt="arch logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fedora/fedora-original.svg" height="40" alt="fedora logo"  />
  <img width="12" />
</div>


## Featured projects

### 🍕 [Pizzaria Marquês](https://github.com/RuiSlayer/pizzariaMarques): a full-stack e-commerce application
An end-to-end online ordering platform with a documented architecture.
- **Django MVC** backend with server-rendered templates (DTL)
- **Architecture documented** with high-level design diagrams in Mermaid
- **Maps integration** with OpenStreetMap for delivery locations
- **Deployment:** Docker Compose with gunicorn and PostgreSQL, published over HTTPS through a Cloudflare Tunnel without opening any ports
- **Security:** order totals computed server-side, a non-root app container, checked image uploads, and HTTPS-only session and CSRF cookies
- **Responsive frontend** built with Bootstrap 5, in Portuguese and English

`Python` `Django` `PostgreSQL` `Docker` `Cloudflare Tunnel` `Bootstrap` `OpenStreetMap`

---

### 🐚 [miniShell](https://github.com/RuiSlayer/miniShell): a UNIX shell in C, modeled after Bash
A working command interpreter built from scratch on POSIX APIs.
- **Process management:** `fork`, `execve`, `waitpid`, exit-status propagation
- **File descriptors and I/O:** pipes, input/output redirection, stream handling between processes
- **Signal handling:** interactive behavior for `Ctrl-C`, `Ctrl-\` and `Ctrl-D`, like Bash
- **Memory management:** manual allocation across the whole parse → execute lifecycle, without leaks

`C` `POSIX` `Unix processes` `Signals`

---

### 🍝 [Philosophers](https://github.com/RuiSlayer/Philosophers): the dining philosophers problem in C
A concurrency simulation where every philosopher is a thread competing for shared forks.
- **Threads:** one `pthread` per philosopher, plus a monitor thread that watches for starvation
- **Synchronization:** a mutex per fork and mutex-protected shared state, so there are no data races
- **Deadlock avoidance:** even and odd philosophers pick up their forks in opposite order
- **Timing and output:** death reported within 10 ms, and a shared lock so log lines never overlap
- **Debugging:** data races tracked down with ThreadSanitizer (`-fsanitize=thread`)

`C` `pthreads` `Mutexes` `Concurrency`

---

### 🧩 [Sokoban](https://github.com/RuiSlayer/Sokoban): a Java puzzle game remake
A desktop game with its own 2D rendering, built to practice solid object-oriented design.
- **OOP:** inheritance, polymorphism, encapsulation and abstraction across the game's object model
- **Design patterns:** Singleton, Observer, event-driven architecture
- **Persistence:** level-file parsing and per-level leaderboards saved to disk

`Java 17` `Swing` `Gradle` `OOP` `Design patterns`

## Homelab

Proud owner of a homelab: a **mini PC running Proxmox** and a **router running custom firmware**, both managed by me. It's where I practice securing a network I actually own, and where I break, fix and self-host things just to see how they work.

- **Network segmentation:** VLANs that keep lab, personal and untrusted devices apart
- **Firewall:** my own rules on the router, controlling what each network can reach
- **Remote access:** Tailscale instead of opening ports to the internet
- **DNS filtering:** blocking ads, trackers and known malicious domains for the whole network
- **Hardening:** SSH key authentication, no root login, unprivileged containers, regular updates
- **Monitoring:** logs and service monitoring, so I notice when something changes
- **Backups:** scheduled backups and snapshots of containers and VMs
