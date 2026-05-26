# Lab: What Is the `/opt` Directory?

- **Series:** linux-ops-mastery — Linux Filesystem Hierarchy Standard
- **Subjects covered:** Purpose of `/opt` under FHS 3.0, the vendor-subdirectory rule (`/opt/<vendor>/<product>/`), how `/opt` differs from `/usr/local`, expected layout (`bin/`, `lib/`, `etc/`, `share/`), `PATH` and `LD_LIBRARY_PATH` implications, `ld.so.conf.d/` configuration files, install-planning for third-party software
- **Career arcs covered:** RHCSA (recognizing where vendor software belongs vs `/usr/local`), RHCE (Ansible roles that drop packaged software into `/opt/<vendor>/`), SRE (debugging "command not found" because `/opt/<vendor>/bin` is not in `PATH`), DevOps (containerizing vendor stacks that ship installers writing to `/opt`), AI/MLOps (CUDA, MATLAB, Anaconda, Vivado, NVIDIA HPC SDK all install under `/opt`)
- **Prerequisite:** Basic `ls`, `cd`, `cat`, shell on RHEL 9
- **Time Estimate:** 20 to 35 minutes
- **Difficulty arc:** Task 1 inspect · 2–3 inventory + read · 4–5 demonstrate purpose · 6 capstone audit

---

## Objective

Move from "`/opt` is the folder Anaconda puts itself in" to a precise mental model: `/opt` is the **FHS-reserved location for self-contained, third-party application packages** that ship with their own `bin/`, `lib/`, and `etc/` instead of integrating into the distribution's `/usr` hierarchy. By the end of this lab you can name the FHS rule (each vendor takes its own subdirectory), describe how `/opt` differs from `/usr/local`, recognize the `ld.so.conf.d/` and `PATH` plumbing that connects `/opt` software to the rest of the system, and lay out a clean install plan for a fictional `myapp` package.

The capstone is an exam-realistic prompt: *"Plan the directory layout for installing `acme-server` (a fictional vendor product) under `/opt`, decide which configuration files belong under `/opt/acme/server/etc` vs `/etc/opt/acme/server`, sketch the `PATH` and `ld.so.conf.d/` entries that would expose it to users, and document the cleanup procedure."*

> **Lab safety note:** Every command in this lab is **read-only** against system state. We inspect `/opt`, read related config files, and plan an install — we never actually install software, never write outside a scratch subdirectory, and never modify `PATH` or `ld.so.conf.d/` system-wide.

---

## Concept: Why `/opt` Exists

```
   ┌──────────────────────────────────────────────────────────────┐
   │  /opt — the third-party / add-on software hierarchy           │
   ├──────────────────────────────────────────────────────────────┤
   │  Permissions:  drwxr-xr-x   (mode 0755)                       │
   │  Owner:        root:root                                      │
   │  Backed by:    root filesystem (disk)                         │
   │  Lifetime:     installed software, persists across reboots    │
   │  Used by:      vendor installers, NOT distro package manager  │
   └──────────────────────────────────────────────────────────────┘

   ┌─ vendor installer ──► /opt/<vendor>/<product>/bin/   ──┐
   ┌─ vendor installer ──► /opt/<vendor>/<product>/lib/   ──┤
   ┌─ vendor installer ──► /opt/<vendor>/<product>/share/ ──┼──► /opt
   ┌─ vendor installer ──► /opt/<vendor>/<product>/etc/   ──┤
   └─ admin override ────► /etc/opt/<vendor>/<product>/  ───┘
                          (sysadmin-edited config lives in /etc/opt, NOT inside /opt itself)
```

`/opt` exists so that **vendors who ship their own self-contained stack** have a clean place to put it without colliding with the distribution. When Oracle, MATLAB, NVIDIA, or Anaconda drops a tarball that contains `bin/`, `lib/`, `share/`, and `etc/`, the FHS says: put it under `/opt/<vendor>/<product>/`. That way two competing vendors cannot overwrite each other's files, and `dnf` upgrades cannot silently break a vendor stack the admin installed by hand.

> **Why this matters:** When an exam or interview asks "where does a third-party RPM that is not part of the distro belong?", the FHS-correct answer is `/opt/<vendor>/`. When the system can run `dnf` but a vendor binary fails with "library not found", the answer is almost always a missing `/etc/ld.so.conf.d/<vendor>.conf` entry. Knowing the layout means you can plan installs that survive future package updates.

---

## 📜 Why `/opt` Exists — The Story

In the **AT&T System V era (mid-1980s)**, commercial Unix vendors started shipping large add-on products — Informix, Oracle, SAS — that did not fit cleanly into `/usr`. These products had their own `bin`, `lib`, license files, and config; merging them into `/usr/bin` created naming collisions, and putting them in `/usr/local` blurred the line between "things the admin compiled" and "things the vendor shipped." System V Release 4 invented a new top-level directory: `/opt`, short for **"optional application software packages."**

The **Filesystem Hierarchy Standard** ratified the convention in 1994 and refined it in subsequent revisions. The rule is precise:

- A package installed under `/opt` MUST live inside its own subdirectory, named after the **vendor's LANANA-registered name** (or the product itself for popular vendors). Example: `/opt/oracle/`, `/opt/google/chrome/`, `/opt/nvidia/cuda-12.3/`.
- Inside that subdirectory, the vendor MAY use whatever layout they want, but the convention is `bin/`, `lib/`, `share/`, and `etc/`.
- **System-administrator-edited configuration files** for an `/opt` package belong under `/etc/opt/<vendor>/<product>/`, NOT inside `/opt` itself. This is so that you can wipe and re-install `/opt/<vendor>/<product>/` without losing your local config.
- Variable data (logs, spool, state) belongs under `/var/opt/<vendor>/<product>/`.

This is the distinction with `/usr/local`: `/usr/local` is for **things the local administrator compiled and installed** (`./configure && make && sudo make install`); `/opt` is for **things a third-party vendor shipped pre-built**. In practice, both are "outside the distro package manager," but the **provenance** is different — and on a tightly-managed system, that distinction tells you who is responsible when something breaks.

RHEL 9 ships with `/opt` essentially empty on a minimal install. Software like Google Chrome, NVIDIA CUDA, JetBrains IDEs, MATLAB, Vivado, Anaconda, and most enterprise Java app servers (Tomcat from upstream, WebLogic, JBoss EAP) install themselves there by default.

> **The point of the story:** `/opt` is the **vendor lane** of the filesystem. The distro lives in `/usr`. The admin's compiles live in `/usr/local`. Vendors live in `/opt`. Variable state and admin config for `/opt` packages spill over into `/var/opt` and `/etc/opt`. Memorize this three-way distinction.

---

## 👪 The `/opt` Family — Who Lives There

`/opt` does not stand alone — its proper use depends on three sibling directories under `/etc` and `/var`.

### The three-directory rule for an `/opt` package

| Path | Contents | Owned by |
|---|---|---|
| `/opt/<vendor>/<product>/` | Binaries, libraries, vendor-shipped config and data | Vendor installer |
| `/etc/opt/<vendor>/<product>/` | Admin-edited configuration overrides | Sysadmin |
| `/var/opt/<vendor>/<product>/` | Logs, spool, runtime state | The service running as the product |

### How `/opt` differs from `/usr/local`

| Aspect | `/opt` | `/usr/local` |
|---|---|---|
| Who installs | Third-party vendor | Local administrator |
| How installed | Vendor's own installer / tarball / RPM in `/opt/<vendor>` | `./configure && make && sudo make install`, custom RPM |
| Per-product subdir | **Required** — `/opt/<vendor>/<product>/` | Optional — files often go directly into `/usr/local/bin/` |
| Distro upgrades touch it? | No | No |
| FHS allows multiple versions side-by-side? | Yes (`/opt/nvidia/cuda-12.3/`, `/opt/nvidia/cuda-13.0/`) | Rarely |

### Plumbing that connects `/opt` software to the system

| File | Role |
|---|---|
| `/etc/profile.d/<vendor>.sh` | Adds `/opt/<vendor>/<product>/bin` to `PATH` for every login |
| `/etc/ld.so.conf.d/<vendor>.conf` | Adds `/opt/<vendor>/<product>/lib` to the dynamic linker search path |
| `/etc/systemd/system/<unit>.service` | systemd unit pointing at `/opt/<vendor>/<product>/bin/<exe>` |
| `/etc/opt/<vendor>/<product>/<file>.conf` | Admin-managed configuration |
| `ldconfig -p` | Lists what the dynamic linker can currently find |

> **The point of the family tree:** `/opt` software is **isolated** by design — your job is to **expose** the pieces the system needs to see (binaries via `PATH`, libraries via `ld.so.conf.d/`, services via systemd units, configuration via `/etc/opt/`). Forget any of those, and the install is silently broken.

---

## 🔬 The Anatomy of an `/opt` Install — In One Diagram

```
$ ls -l /opt
total 0
drwxr-xr-x. 3 root root 18 May 26 13:00 google
drwxr-xr-x. 4 root root 32 May 26 13:00 nvidia

$ tree -L 3 /opt
/opt
├── google
│   └── chrome
│       ├── bin
│       ├── lib
│       └── share
└── nvidia
    └── cuda-12.3
        ├── bin
        ├── lib64
        ├── include
        └── share

         /opt/<vendor>/<product>/
         │      │        │
         │      │        └─ Product subdirectory — version-specific name OK (cuda-12.3)
         │      └─ Vendor subdirectory — required by FHS, never put files directly in /opt
         └─ The FHS-reserved third-party hierarchy

Plumbing (NOT inside /opt itself):
  /etc/profile.d/cuda.sh        ──► export PATH=/opt/nvidia/cuda-12.3/bin:$PATH
  /etc/ld.so.conf.d/cuda.conf   ──► /opt/nvidia/cuda-12.3/lib64
  /etc/opt/nvidia/cuda/...      ──► admin-edited config
  /var/opt/nvidia/cuda/log/...  ──► runtime logs
```

> **Reading rule:** Files **inside** `/opt/<vendor>/<product>/` are vendor-owned. Files that integrate that vendor's software with the rest of the system live in `/etc/profile.d/`, `/etc/ld.so.conf.d/`, `/etc/opt/`, `/var/opt/`, and systemd unit directories. Never edit anything inside `/opt/<vendor>/<product>/etc/` — copy it to `/etc/opt/` first.

---

## 📚 `/opt` Reference Table

| Task | Command | Notes |
|---|---|---|
| Inspect top of `/opt` | `ls -la /opt` | Often empty on minimal RHEL |
| Show ownership and mode | `stat -c '%n %a %A %U %G' /opt` | Should be `0755 drwxr-xr-x root root` |
| Find vendor binaries | `find /opt -maxdepth 4 -type f -name '*' -executable 2>/dev/null \| head` | Survey what exists |
| List `PATH` additions for `/opt` | `grep -rEn '/opt/' /etc/profile.d/ 2>/dev/null` | Where vendors hook into login shells |
| List linker configs for `/opt` | `grep -rEn '/opt/' /etc/ld.so.conf.d/ 2>/dev/null` | Where vendors hook into the dynamic linker |
| List systemd units pointing at `/opt` | `grep -rEn 'ExecStart=.*/opt/' /etc/systemd /usr/lib/systemd 2>/dev/null` | Services running out of `/opt` |
| Inspect dynamic-linker cache | `ldconfig -p \| grep /opt` | What `ld.so` already knows about |
| Sketch an install plan | use a Markdown table | See Task 6 |
| Read admin config | `ls -la /etc/opt/ /var/opt/ 2>/dev/null` | Sibling locations |
| Search for vendor names | `find /opt -maxdepth 1 -mindepth 1 -type d` | One line per vendor |

> **Rule one of `/opt`:** Every file under `/opt` belongs to a **vendor subdirectory**. Files at the top level of `/opt` (other than vendor directories) are an FHS violation.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | Filesystem layout questions test knowledge of `/opt` vs `/usr/local` vs `/srv` — easy points for those who memorize the FHS. |
| **RHCE candidate** | Ansible roles for vendor stacks need to lay out `/opt/<vendor>/<product>/`, drop `/etc/profile.d/<vendor>.sh`, and `lineinfile` into `ld.so.conf.d/`. |
| **SRE / Platform** | "Command not found" after a vendor install is almost always a missing `PATH` snippet in `/etc/profile.d/`. |
| **DevOps** | Vendor installers that bake themselves into `/opt` need careful container layering — copy `/opt/<vendor>/` and the matching `/etc/profile.d/` snippet. |
| **AI / MLOps** | CUDA, cuDNN, NCCL, Vivado, MATLAB all install under `/opt`. Managing multiple CUDA versions side-by-side is a daily skill. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **inspect → inventory → demonstrate → plan** habit for `/opt`.

---

### Task 1 — Inspect `/opt` and confirm its FHS posture

**Purpose:** Confirm `/opt` exists at the expected mode and ownership, and accept that it is typically **empty** on a minimal RHEL 9 install.

```bash
ls -ld /opt
stat -c '%n %a %A %U %G' /opt
ls -la /opt
findmnt /opt 2>/dev/null || echo "/opt is on the root filesystem"
```

**Human-Readable Breakdown:** Show the directory's own metadata, then list its contents (usually empty), then check whether `/opt` is its own mount point (sometimes it is on dedicated infrastructure that pre-allocates disk for vendor packages).

**Reading it left to right:** `ls -ld` is the directory's own entry, not its contents. `stat -c` formats fields. `ls -la` lists contents including hidden entries. `findmnt /opt` returns success only if `/opt` is a mount point — minimal RHEL usually puts it on `/`.

**The story:** On a freshly installed RHEL 9, `/opt` is empty and that is **correct**. The FHS does not require any content there — it only **reserves the location** for third-party software. The directory must exist; what is inside is up to the admin.

**Expected output:**

```text
drwxr-xr-x. 2 root root 6 May 26 13:00 /opt
/opt 755 drwxr-xr-x root root
total 0
drwxr-xr-x.  2 root root   6 May 26 13:00 .
dr-xr-xr-x. 17 root root 224 May 26 13:00 ..
/opt is on the root filesystem
```

**Switches**

| Token | Meaning |
|---|---|
| `ls -l` | Long listing |
| `ls -d` | Show the directory itself |
| `ls -a` | Include hidden entries |
| `stat -c FORMAT` | Custom output fields |
| `findmnt PATH` | Look up the mount that covers PATH |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/opt` does not exist | Severe filesystem damage — restore from backup or rescue media |
| `/opt` is mode `0777` | Reset with `chmod 0755 /opt` as root and audit who changed it |
| `/opt` is full | Often a dedicated mount — `df -h /opt`, then prune old versions |

---

### Task 2 — Read the FHS rules for `/opt` subdirectories

**Purpose:** Inventory any existing vendor packages, then articulate the **vendor-subdirectory rule** in your own words, ready for an interview answer.

```bash
ls -la /opt
find /opt -maxdepth 1 -mindepth 1 -type d 2>/dev/null
find /opt -maxdepth 2 -mindepth 2 -type d 2>/dev/null | head
echo "FHS rule: every package under /opt MUST live under /opt/<vendor>/ — never directly in /opt."
```

**Human-Readable Breakdown:** List `/opt`, enumerate the first-level vendor directories, then the second-level product directories, then state the rule out loud (literally print it) so you have rehearsed the phrasing.

**Reading it left to right:** `find -maxdepth 1 -mindepth 1 -type d` lists immediate subdirectories. `-maxdepth 2 -mindepth 2` lists exactly two-level-deep entries — the product directories. The final `echo` is the FHS-conformant explanation you give in an interview.

**The story:** The vendor-subdirectory rule is the **most testable fact about `/opt`**. When you say "every vendor gets its own subdirectory under `/opt`, never put files at the top," you have answered 80% of `/opt` questions on any exam or interview.

**Expected output:**

```text
total 0
drwxr-xr-x.  4 root root  35 May 26 12:55 .
dr-xr-xr-x. 17 root root 224 May 26 12:55 ..
drwxr-xr-x.  3 root root  18 May 26 12:55 google
drwxr-xr-x.  4 root root  32 May 26 12:55 nvidia
/opt/google
/opt/nvidia
/opt/google/chrome
/opt/nvidia/cuda-12.3
/opt/nvidia/cuda-13.0
FHS rule: every package under /opt MUST live under /opt/<vendor>/ — never directly in /opt.
```

**Switches**

| Token | Meaning |
|---|---|
| `find -maxdepth N` | Recurse no deeper than N levels |
| `find -mindepth N` | Skip entries shallower than N levels |
| `find -type d` | Match directories only |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/opt` has files at the top (e.g. `/opt/myapp`) | FHS violation — move it to `/opt/<vendor>/myapp` |
| Two vendors share a subdir (e.g. `/opt/shared`) | Split — each vendor must have its own |
| Versioned dirs missing | Vendors that ship multiple versions should use `/opt/<vendor>/<product>-<version>/` |

---

### Task 3 — Compare `/opt` vs `/usr/local`

**Purpose:** Demonstrate the **provenance distinction** between vendor software (`/opt`) and locally-built software (`/usr/local`) by listing both and articulating who owns what.

```bash
ls -la /opt /usr/local
echo "--- /opt = third-party vendor packages (each in its own subdir) ---"
ls -1 /opt 2>/dev/null
echo "--- /usr/local = locally compiled or installed by admin ---"
ls -1 /usr/local 2>/dev/null
echo "Rule of thumb: did a VENDOR's installer write it? -> /opt. Did the ADMIN compile it? -> /usr/local."
```

**Human-Readable Breakdown:** Show both directories side by side with `ls -la`, then list just the names, then print the rule. Both directories are "outside the distro," but they are populated by different actors.

**Reading it left to right:** `/usr/local` ships pre-populated by RHEL with `bin/`, `etc/`, `games/`, `include/`, `lib/`, `lib64/`, `libexec/`, `sbin/`, `share/`, `src/` — empty stubs ready for the admin's compiles. `/opt` is empty until a vendor populates it. The final `echo` is the rule a senior engineer states when asked.

**The story:** `/usr/local` is a **mirror** of `/usr` for admin-compiled software — anything you build from source with default `./configure` lands in `/usr/local/bin`, `/usr/local/lib`, etc. `/opt` is **isolated** — each vendor gets its own sandbox. The two are siblings in role but very different in structure.

**Expected output:**

```text
/opt:
total 0
drwxr-xr-x.  2 root root   6 May 26 13:00 .
dr-xr-xr-x. 17 root root 224 May 26 13:00 ..

/usr/local:
total 0
drwxr-xr-x. 12 root root 134 May 26 13:00 .
drwxr-xr-x. 13 root root 169 May 26 13:00 ..
drwxr-xr-x.  2 root root   6 May 26 13:00 bin
drwxr-xr-x.  2 root root   6 May 26 13:00 etc
drwxr-xr-x.  2 root root   6 May 26 13:00 games
drwxr-xr-x.  2 root root   6 May 26 13:00 include
drwxr-xr-x.  3 root root  17 May 26 13:00 lib
drwxr-xr-x.  2 root root   6 May 26 13:00 lib64
drwxr-xr-x.  2 root root   6 May 26 13:00 libexec
drwxr-xr-x.  2 root root   6 May 26 13:00 sbin
drwxr-xr-x.  4 root root  31 May 26 13:00 share
drwxr-xr-x.  2 root root   6 May 26 13:00 src
--- /opt = third-party vendor packages (each in its own subdir) ---
--- /usr/local = locally compiled or installed by admin ---
bin
etc
games
include
lib
lib64
libexec
sbin
share
src
Rule of thumb: did a VENDOR's installer write it? -> /opt. Did the ADMIN compile it? -> /usr/local.
```

**Switches**

| Token | Meaning |
|---|---|
| `ls -1` | One entry per line |
| `ls -la` | Long listing including hidden entries |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `/usr/local` has vendor product (e.g. `/usr/local/chrome`) | Misplaced — should be `/opt/google/chrome` |
| Self-compiled program in `/opt/local` | Misplaced — should be `/usr/local/<name>` |
| Both directories full of identical names | Two competing installs — pick one and remove the other |

---

### Task 4 — Real-world examples and reading vendor layouts

**Purpose:** Survey common vendor stacks that install under `/opt` and recognize the **`bin / lib / share / etc`** layout the FHS suggests.

```bash
for vendor in /opt/*/; do
  [ -d "$vendor" ] || continue
  echo "=== $vendor ==="
  ls -la "$vendor" 2>/dev/null
  for product in "${vendor}"*/; do
    [ -d "$product" ] || continue
    echo "--- $product ---"
    ls -1 "$product" 2>/dev/null
  done
done
echo
echo "Common vendors that ship into /opt on Linux:"
printf '  %s\n' "google/chrome" "nvidia/cuda-<ver>" "anaconda3" "MATLAB" "Xilinx/Vivado" "JetBrains/idea" "rh/scl" "puppetlabs"
```

**Human-Readable Breakdown:** Walk each vendor directory and each product directory under it, listing the canonical `bin/`, `lib/`, `share/`, `etc/` subdirectories. Then print a cheatsheet of well-known vendor installs you will encounter on RHEL servers.

**Reading it left to right:** The `for` loop iterates over `/opt/<vendor>/`, prints each, and then iterates over its product subdirectories. The trailing `printf` is the recognition list — when you see those names, expect a full FHS-style layout inside.

**The story:** Vendors that follow FHS make sysadmin life easy: `bin/` is what you add to `PATH`, `lib/` (or `lib64/`) is what you add to `ld.so.conf.d/`, `share/` is read-only data, `etc/` is the vendor's default config (which you copy to `/etc/opt/<vendor>/<product>/` before editing). Vendors that violate FHS — flat tarballs that explode binaries directly into `/opt/myapp/` — are the source of "command not found" tickets.

**Expected output:**

```text
=== /opt/google/ ===
total 0
drwxr-xr-x. 3 root root  18 May 26 13:00 .
drwxr-xr-x. 4 root root  35 May 26 13:00 ..
drwxr-xr-x. 5 root root 117 May 26 13:00 chrome
--- /opt/google/chrome/ ---
chrome
chrome-management-policy-schemas
chrome-sandbox
chrome_crashpad_handler
icudtl.dat
libffmpeg.so
locales
product_logo_256.png
resources
...
=== /opt/nvidia/ ===
total 0
drwxr-xr-x. 4 root root  32 May 26 13:00 .
drwxr-xr-x. 4 root root  35 May 26 13:00 ..
drwxr-xr-x. 8 root root 144 May 26 13:00 cuda-12.3
drwxr-xr-x. 8 root root 144 May 26 13:00 cuda-13.0
--- /opt/nvidia/cuda-12.3/ ---
bin
include
lib64
libnvvp
nsight-compute-2024.1.0
nsight-systems-2024.1.1
nvvm
share
src

Common vendors that ship into /opt on Linux:
  google/chrome
  nvidia/cuda-<ver>
  anaconda3
  MATLAB
  Xilinx/Vivado
  JetBrains/idea
  rh/scl
  puppetlabs
```

**Switches**

| Token | Meaning |
|---|---|
| `for X in PATTERN; do ... done` | Iterate over matching paths |
| `[ -d "$x" ]` | Test that `$x` is a directory |
| `printf '  %s\n'` | One indented entry per line |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Loop prints nothing | `/opt` is empty — that is normal on minimal RHEL |
| `chrome-sandbox` missing setuid | Vendor installer didn't run — re-run the RPM/installer |
| CUDA dir has no `lib64` | Wrong product variant (e.g. NVHPC vs CUDA toolkit) |

---

### Task 5 — `PATH` and `ld.so.conf.d/` implications

**Purpose:** Survey the **system glue** that exposes `/opt`-installed software to login shells (`PATH`) and to the dynamic linker (`ld.so.conf.d/`).

```bash
grep -rEn '/opt/' /etc/profile.d/ 2>/dev/null || echo "No /opt entries in /etc/profile.d/"
ls /etc/ld.so.conf.d/
grep -rEn '/opt/' /etc/ld.so.conf.d/ 2>/dev/null || echo "No /opt entries in /etc/ld.so.conf.d/"
ldconfig -p | grep -E '/opt/' | head -n 10 || echo "No /opt libraries currently in linker cache"
echo "$PATH" | tr ':' '\n' | grep '^/opt' || echo "No /opt entries currently in PATH"
```

**Human-Readable Breakdown:** Search the four places `/opt` software typically hooks into the system — login shell `PATH` (`/etc/profile.d/`), dynamic linker (`/etc/ld.so.conf.d/`), the compiled linker cache (`ldconfig -p`), and the live `PATH` of the current shell.

**Reading it left to right:** `grep -rEn` recursively greps with line numbers. `ldconfig -p` prints what the dynamic linker can find without crawling the filesystem. The final `echo "$PATH" | tr ':' '\n'` splits `PATH` into one entry per line so you can scan for `/opt`.

**The story:** When a vendor binary fails with `command not found` or `error while loading shared libraries`, the answer is in one of these four places. A working vendor install needs **one snippet** in `/etc/profile.d/` (adding `bin` to `PATH`), **one snippet** in `/etc/ld.so.conf.d/` (adding `lib`/`lib64` to the linker), and a `ldconfig` rebuild. Without those, `/opt/<vendor>/<product>/bin/foo` is invisible to non-absolute-path callers.

**Expected output:**

```text
/etc/profile.d/cuda.sh:2:export PATH=/opt/nvidia/cuda-12.3/bin:$PATH
chromium-browser.conf
cuda.conf
dyninst-x86_64.conf
kernel-5.14.0-503.40.1.el9_5.x86_64.conf
libiscsi-x86_64.conf
mariadb-x86_64.conf
qt-x86_64.conf
/etc/ld.so.conf.d/cuda.conf:1:/opt/nvidia/cuda-12.3/lib64
        libcudart.so.12 (libc6,x86-64) => /opt/nvidia/cuda-12.3/lib64/libcudart.so.12
        libcublas.so.12 (libc6,x86-64) => /opt/nvidia/cuda-12.3/lib64/libcublas.so.12
        libcufft.so.11 (libc6,x86-64) => /opt/nvidia/cuda-12.3/lib64/libcufft.so.11
/opt/nvidia/cuda-12.3/bin
```

**Switches**

| Token | Meaning |
|---|---|
| `grep -r` | Recursive grep |
| `grep -E` | Extended regex |
| `grep -n` | Show line numbers |
| `ldconfig -p` | Print linker cache contents |
| `tr ':' '\n'` | Split `PATH` into one entry per line |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Empty `grep` for `/opt` | No vendor packages hooked into system — install or fix integration |
| `cuda.conf` exists but libs not in cache | Run `ldconfig` to refresh |
| `PATH` does not contain `/opt/<vendor>/bin` | `/etc/profile.d/<vendor>.sh` missing — write it and re-login |
| `/etc/ld.so.conf.d/<vendor>.conf` ignored | Confirm it ends in `.conf`, not `.txt` |

---

### Task 6 — Capstone: plan a sane `/opt/acme/server` install layout

**Task statement:** *"You receive a tarball `acme-server-1.4.0.tar.gz` from a third-party vendor named Acme. Plan a complete install layout: the directory tree under `/opt`, the system glue that exposes the binary on `PATH`, the dynamic linker hook, the location of admin-managed config under `/etc/opt`, the runtime state directory under `/var/opt`, and the cleanup procedure for removing the install completely."*

**Purpose:** Execute a full install plan on paper, following FHS, so that when you do the install for real you can be reviewed and audited.

```bash
cat <<'PLAN'
==============================================================
Install Plan: acme-server 1.4.0 on RHEL 9
==============================================================

1. Vendor sandbox
   /opt/acme/server-1.4.0/
       ├── bin/acme-server
       ├── lib64/libacme-core.so.1
       ├── share/acme/{templates,locale}
       └── etc/acme-server.conf   <-- vendor default (DO NOT EDIT)

2. Symlink for "current"
   /opt/acme/server -> server-1.4.0/   (admin-managed symlink for upgrades)

3. PATH integration
   /etc/profile.d/acme.sh:
       export PATH=/opt/acme/server/bin:$PATH

4. Dynamic linker integration
   /etc/ld.so.conf.d/acme.conf:
       /opt/acme/server/lib64
   followed by: sudo ldconfig

5. Admin-edited configuration
   /etc/opt/acme/server/acme-server.conf
   (copy from /opt/acme/server/etc/acme-server.conf, then edit)

6. Runtime state and logs
   /var/opt/acme/server/
       ├── log/   (owned by acme:acme)
       └── spool/ (owned by acme:acme)

7. systemd unit
   /etc/systemd/system/acme-server.service
       [Service]
       ExecStart=/opt/acme/server/bin/acme-server --config /etc/opt/acme/server/acme-server.conf
       User=acme
       Group=acme
       StateDirectory=/var/opt/acme/server

8. Cleanup procedure (uninstall)
   systemctl disable --now acme-server
   rm -rf /opt/acme/                                  # vendor files
   rm -f  /etc/profile.d/acme.sh
   rm -f  /etc/ld.so.conf.d/acme.conf
   rm -rf /etc/opt/acme /var/opt/acme
   rm -f  /etc/systemd/system/acme-server.service
   ldconfig
==============================================================
PLAN
```

**Human-Readable Breakdown:** Print a structured install plan as a heredoc. The plan separates vendor-owned files (in `/opt`) from admin-owned config (in `/etc/opt`), runtime data (in `/var/opt`), and integration glue (in `/etc/profile.d/`, `/etc/ld.so.conf.d/`, and a systemd unit). The cleanup section gives you a one-glance uninstall.

**Layer stack you built:**

```text
/opt/acme/server-1.4.0/             <- vendor binaries, libs, default config, data
/opt/acme/server                    <- symlink to current version
/etc/profile.d/acme.sh              <- adds bin/ to PATH
/etc/ld.so.conf.d/acme.conf         <- adds lib64/ to dynamic linker
/etc/opt/acme/server/...            <- admin-edited config
/var/opt/acme/server/...            <- logs, spool, runtime state
/etc/systemd/system/acme-server.service <- service definition
```

**The story:** This is the **canonical FHS install plan**. The structure is the same regardless of vendor: NVIDIA's CUDA, Anaconda, MATLAB, Vivado — they all follow this pattern (or are wrong). When asked to install vendor software on a hardened RHEL host, the answer is "follow the FHS install plan: vendor in `/opt`, admin config in `/etc/opt`, state in `/var/opt`, integration via `/etc/profile.d` and `/etc/ld.so.conf.d`."

**Expected verification output:**

```text
==============================================================
Install Plan: acme-server 1.4.0 on RHEL 9
==============================================================

1. Vendor sandbox
   /opt/acme/server-1.4.0/
       ├── bin/acme-server
       ├── lib64/libacme-core.so.1
       ├── share/acme/{templates,locale}
       └── etc/acme-server.conf   <-- vendor default (DO NOT EDIT)
...
8. Cleanup procedure (uninstall)
   systemctl disable --now acme-server
   rm -rf /opt/acme/                                  # vendor files
   rm -f  /etc/profile.d/acme.sh
   rm -f  /etc/ld.so.conf.d/acme.conf
   rm -rf /etc/opt/acme /var/opt/acme
   rm -f  /etc/systemd/system/acme-server.service
   ldconfig
==============================================================
```

**Cleanup**

```bash
echo "No state to clean — this task only printed a plan; no files were created."
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Cannot fit binaries under `/opt` | `/opt` is a small mount — add disk or mount a dedicated volume |
| `acme-server` command not found after install | `/etc/profile.d/acme.sh` missing OR shell not re-logged in |
| `error while loading shared libraries` | Forgot `ldconfig` after writing `/etc/ld.so.conf.d/acme.conf` |
| Config edits disappear on upgrade | You edited inside `/opt/acme/server/etc/` instead of `/etc/opt/acme/server/` |
| Two versions of acme installed | Use the `/opt/acme/server` symlink to switch between them |

---

## 🔍 `/opt` Decision Guide

```
Installing software on RHEL 9 — where does it go?
  │
  ├── "It's an RPM from the official distro or EPEL"
  │       └── ✅ Let dnf put it in /usr — never touch /opt
  │
  ├── "I compiled it myself from source (./configure && make install)"
  │       └── ✅ /usr/local/  (default prefix for ./configure)
  │
  ├── "A third-party vendor shipped me a tarball or installer"
  │       └── ✅ /opt/<vendor>/<product>/  (FHS rule)
  │
  ├── "I have multiple versions that must coexist (e.g. cuda-12.3 and cuda-13.0)"
  │       └── ✅ /opt/<vendor>/<product>-<version>/   + a "current" symlink
  │
  ├── "Where should admin-edited config go for an /opt package?"
  │       └── ✅ /etc/opt/<vendor>/<product>/
  │
  ├── "Where should logs and spool go for an /opt package?"
  │       └── ✅ /var/opt/<vendor>/<product>/
  │
  └── "How do users find the binary?"
          └── ✅ Drop /etc/profile.d/<vendor>.sh adding /opt/<vendor>/<product>/bin to PATH
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Inspect `/opt`, confirm mode `0755` and root ownership
- [ ] 02 Recite the vendor-subdirectory FHS rule
- [ ] 03 Compare `/opt` (vendor) vs `/usr/local` (admin-compiled)
- [ ] 04 Survey real-world vendor layouts and recognize `bin/lib/share/etc`
- [ ] 05 Find `/etc/profile.d/` and `/etc/ld.so.conf.d/` entries that wire `/opt` into the system
- [ ] 06 Capstone — write a full FHS install plan for `acme-server` under `/opt/acme/`

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Dropping files directly into `/opt/myapp` | FHS violation, harder to remove later | Always use `/opt/<vendor>/<product>/` |
| Editing config inside `/opt/<vendor>/...` | Overwritten on vendor reinstall | Copy to `/etc/opt/<vendor>/<product>/` and edit there |
| Forgetting `ldconfig` after writing `ld.so.conf.d` | `error while loading shared libraries` | Run `sudo ldconfig` |
| Forgetting `/etc/profile.d/<vendor>.sh` | `command not found` after install | Drop a shell snippet exporting `PATH` |
| Putting writable runtime state inside `/opt` | Lost on reinstall, possibly read-only mount | Use `/var/opt/<vendor>/<product>/` |
| Confusing `/opt` with `/usr/local` | Disagreement with audit | Vendor-shipped → `/opt`; admin-compiled → `/usr/local` |
| Hard-coding `/opt/<vendor>/<product>-1.4.0/` everywhere | Painful upgrade later | Use `/opt/<vendor>/<product>` symlink to current version |
| Installing in `/opt` without a vendor account | Root-owned files leak across boundaries | Create `<vendor>:<vendor>` system user and group |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize: `/opt = third-party vendor packages, each in its own subdirectory`. Be able to contrast with `/usr/local` in one sentence.

**RHCE candidate**
- Write an Ansible role with three tasks: `ansible.builtin.unarchive` into `/opt/<vendor>/`, `ansible.builtin.copy` for `/etc/profile.d/<vendor>.sh`, `ansible.builtin.copy` for `/etc/ld.so.conf.d/<vendor>.conf` notifying a handler to run `ldconfig`.

**SRE / Platform interview**
- "How would you ship a vendor stack to 500 nodes?" — describe the FHS-correct layout, then automate it with Ansible or a custom RPM that drops files into the standard locations.

**DevOps**
- Container builds: copy `/opt/<vendor>/<product>/` and the matching `/etc/profile.d` snippet in one `COPY` instruction; keep `/var/opt` mounted from a volume.

**AI / MLOps**
- Multi-CUDA hosts: `/opt/nvidia/cuda-12.3` and `/opt/nvidia/cuda-13.0` coexist; a `/opt/nvidia/cuda` symlink + `module load cuda/<ver>` selects the active one.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| [bin-directory](https://github.com/kelvintechnical/bin-directory) | Sibling FHS root directory — essential user binaries |
| [sbin-directory](https://github.com/kelvintechnical/sbin-directory) | Sibling FHS root directory — essential system binaries |
| [lib-directory](https://github.com/kelvintechnical/lib-directory) | Sibling FHS root directory — shared libraries for `/bin` and `/sbin` |
| [lib64-directory](https://github.com/kelvintechnical/lib64-directory) | Sibling FHS root directory — 64-bit shared libraries |
| [usr-directory](https://github.com/kelvintechnical/usr-directory) | Sibling FHS root directory — secondary hierarchy for user programs |
| [etc-directory](https://github.com/kelvintechnical/etc-directory) | Sibling FHS root directory — system-wide configuration including `/etc/opt` |
| [boot-directory](https://github.com/kelvintechnical/boot-directory) | Sibling FHS root directory — bootloader and kernel images |
| [home-directory](https://github.com/kelvintechnical/home-directory) | Sibling FHS root directory — user home directories |
| [root-directory](https://github.com/kelvintechnical/root-directory) | Sibling FHS root directory — home of the root user |
| [var-directory](https://github.com/kelvintechnical/var-directory) | Sibling FHS root directory — includes `/var/opt` for `/opt` package state |
| [tmp-directory](https://github.com/kelvintechnical/tmp-directory) | Sibling FHS root directory — world-writable temporary files |
| [srv-directory](https://github.com/kelvintechnical/srv-directory) | Sibling FHS root directory — data served by system services |
| [dev-directory](https://github.com/kelvintechnical/dev-directory) | Sibling FHS root directory — device nodes |
| [proc-directory](https://github.com/kelvintechnical/proc-directory) | Sibling FHS root directory — kernel / process virtual filesystem |
| [sys-directory](https://github.com/kelvintechnical/sys-directory) | Sibling FHS root directory — sysfs |
| [run-directory](https://github.com/kelvintechnical/run-directory) | Sibling FHS root directory — runtime data for services since boot |
| [media-directory](https://github.com/kelvintechnical/media-directory) | Sibling FHS root directory — removable media mount points |
| [mnt-directory](https://github.com/kelvintechnical/mnt-directory) | Sibling FHS root directory — temporary admin mount points |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
