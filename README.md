<p align="center">
  <img src="banner.png" alt="Rui Costa: systems, networks and security" width="100%" />
</p>

**software developer in Lisbon.** I like knowing what happens under the hood: how a shell turns text into running processes, how file descriptors move data between them, where memory goes and when it comes back.

I'm training at **42 Lisbon**, a peer-to-peer school with no teachers and no lectures, and studying at **ISTA – Iscte**. At 42, every project starts from a blank file and a spec, and it only counts once other engineers have reviewed and defended it line by line. That's how I learned to work out problems on my own, read the man pages, and explain my design decisions.

My core is **C and Bash on Linux**, but I've also built and delivered complete applications in **Java** and **Python/Django**. I'm comfortable from the syscall level up to the UI.

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" height="40" alt="c logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" height="40" alt="cplusplus logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="40" alt="java logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" alt="python logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" height="40" alt="html5 logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="40" alt="javascript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" height="40" alt="css logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="40" alt="mysql logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg" height="40" alt="php logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" height="40" alt="bash logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="40" alt="docker logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" alt="git logo"  />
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
- Responsive frontend built with Bootstrap 4 and jQuery

`Python` `Django` `SQLite` `Bootstrap` `OpenStreetMap`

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

## Tech

- **Languages:** C · Bash · Java · Python · Rust (learning)
- **Systems:** POSIX APIs · processes & signals · file descriptors & I/O · memory management · concurrency
- **Web:** Django · SQLite · HTML/CSS · Bootstrap · jQuery
- **Tooling:** Linux (Debian, Fedora, Arch) · Git · Make · Gradle · GDB · Valgrind · terminal-first workflow

## Off the clock

Proud owner of a homelab: a **mini PC running Proxmox** and a **router running custom firmware**, both managed by me, where I break, fix and self-host things just to see how they work. Ask me about it, I *will* talk your ears off.
