# POWBlock for Windows, BSD, and Other Systems (The "Ardjet" Series Releases)

Starting with the `1.8.10` release, we began keeping the Linux `EPOLL` master as the **Jehuty** series, and we started shipping separate portability builds under the **Ardjet** codename. Ardjet is the same POWBlock logic and the same header-driven contract, rebuilt so operators can run it on Windows, BSD, and more without us having to maintain four radically different codebases by hand. Because of the universal nature of Cosmo C, what we call the "BSD" build is actually a universal binary for systems other than Windows.

## `POLL` on the Ports

The main Linux POWBlock release uses `EPOLL` because it's the fastest and most natural fit for the single-threaded client loop that we've used since version `1.2`, though it does have one system-level requirement in `glibc`. This `EPOLL` engine is the master reference build where new features and bugfixes go first, because we run it on our own production sites and have a front-row seat to its needs. It supports incredibly high speed and concurrency and gives Linux POWBlock the ability to punch very far above its weight in terms of client and attack load. We consider it the gold standard.

Windows and the BSD family operating systems do not give you `EPOLL`, offering `WEPOLL` and `KQUEUE` respectively, which would require massive rewrites of our codebase to accommodate and maintain. For the Ardjet ports, we decided a better way was to switch the POWBlock event path to `POLL`. `POLL` is much older and serves as a "least common denominator" async connection syscall across every OS that we care about. It isn't as performant under high concurrency, but *POWBlock doesn't rely on concurrency for normal operations.* POWBlock talks to the proxy in HTTP/1.1, but its connection loop is actually based on the ancient HTTP/1.0 spec—clients connect, process, get a response, and are disconnected immediately so they never have a chance to pile up. Under its real-world workload (typical peaks on large sites are 5–30 concurrents, with the highest we've ever seen being 107 from a massive DDoS attack), `POLL` is more than good enough to run POWBlock even under moderate attack, and it keeps the ports easy to develop and work on.

Ardjet was developed carefully to accommodate all three major OSs, just with different performance tradeoffs. BSD Ardjet will run perfectly on Linux, for example, but why would you take a hard cap of `1000` clients over the native Linux version's default `8192`? The answer might be because your system uses `MUSL` and not `glibc`, so the regular Linux POWBlock has issues for you. The Windows build is definitely the most constrained due to how Windows handles POSIX `POLL` in `WSAPOLL`, but the BSD build will happily run almost anywhere that's not Windows—`glibc` Linux like Debian, `MUSL` Linux like Alpine, any of the BSD OSs, and even macOS—and it will run on any of these on both `AMD64` *and* `ARM64` CPUs. Pretty cool, huh?

## Cosmo C and APE

Ardjet builds are produced using Cosmopolitan Libc and the APE ("Actually Portable Executable") binary format. APE/Cosmo is an ingenious compiler system invented by Justin Tunney that envelops specially formatted C code in a compatibility wrapper with a built-in syscall translation and polyfill layer. To Linux or BSD, an APE looks and runs like a native binary, and to Windows 7 64-bit and newer, it looks and runs exactly like an `.exe` file. The APE wrapper is incredibly tiny and performant, meaning the raw code loses barely anything in terms of resources no matter which system it's running on. Even better, APEs configured for the same OS are portable between `AMD64` and `ARM64` architectures too.

* Same challenge page rules, same control headers, same cookie contract
* Same fixed buffers, rate tables, submission checks, security, and accounting
* No OpenSSL or large runtimes, consistent with the POWBlock design philosophy
* Same tiny size and hardware optimizations
* Still zero dependencies
* Ardjet is not a theorycraft build—we tested it under our prod network's full load before releasing it

## Jehuty (`glibc` Linux) vs. Ardjet (Windows / BSD / Other)

### Event Loop
* **Jehuty:** Uses `EPOLL` with `ONESHOT` rearming.
* **Ardjet:** Uses a `POLL`-based loop with `ONESHOT` emulation.

### Typical Artifact
* **Jehuty:** A static Linux ELF.
* **Ardjet:** An APE set up as a port-specific binary for Windows or BSD.

### Default Settings & Behavior
Ardjet builds ship with different default settings:
* **BSD `MAXCONNS`:** Capped at `1000` to accommodate `POLL` and BSD default file descriptor limits.
* **Windows `MAXCONNS`:** Capped at `63` to accommodate Windows kernel socket limitations (1 FD tracking 63 clients = the kernel's cap of 64).
* **Limiter Hash Table (BSD):** Half-sized (`262144` slots) to accommodate NetBSD and small ARM systems like Raspberry Pi servers.
* **Socket Scaling (BSD):** Uses OS detection to enable kernel load-balanced sockets for Linux-style linear scaling (FreeBSD 12+ only; others default to `SO_REUSEPORT` like Jehuty).
* **OS Tweaks:** Both builds incorporate minor OS-specific performance tweaks to get the most out of what we have.
* **Slowloris Protections:** Both builds ship with much tighter Slowloris protections, including faster timeouts and sweeps (`15s`) and tighter trickle detection to guard against an attacker exploiting the lower connection caps.
* **Error Logging:** Both builds add additional error logging and client errors (`HTTP 503`) to warn if close to overload. Normal client load even on large websites rarely exceeds single-digit concurrents, so this is generally adequate.
* **Dual-Stack Listen:** Uses `AF_INET6` + `IPV6_V6ONLY=0` so IPv4 should work on BSD defaults.
* **Idle CPU Protection (Windows):** Forces a `sleep(1)` when the socket is idle to prevent `WSAPOLL` from spinning the CPU.

### Paths and `-cpage`
* **Windows:** Pass an explicit `-cpage` path if Defender complains about access, and don't forget to set up the `"Start in:"` directory if using Task Scheduler.
* **Linux:** The user who runs the POWBlock process must have a proper `/home` directory to hold the APE's tmpfile.
* **BSD:** The same as Linux, the user needs a home directory.

### Signals and Service Management
* APE binaries run in the console/shell due to how they have to be read and validated by the OS. Invoke your shell to run them.
* Windows Ardjet is typically run as a console process or in Task Scheduler via a `cmd.exe` invocation.
* BSD Ardjet fits `rc` or your preferred supervisor, or `systemd` on Linux via `/bin/bash`.
* Fail2ban-style `DROP` log lines remain on `stderr` where the OS supports that pattern.
* If you don't want to call the shell, you can run the program once with the `--assimilate` flag before first use to lock it in to your OS and CPU type.
  * *Note:* It will lose all portability this way, but in return it will run natively on your system without the shell or any other workarounds.
  * This may trip antivirus warnings the first time because `--assimilate` causes the binary to modify itself.
* On Windows, either redirect logging in your run command to get useful logs, or run the program with the `-dump` arg and set up a path and permissions to a logfile.

## What Stays Identical

* Header-controlled challenge and verify
* `POW_TOKEN` / `POW_ID` cookie contract
* System logic, inside and out
* All basic security features
* Challenge page specs
* Firewall and proxy trust model (POWBlock must not be public)

## What Is Not Identical

* Event notification API (`EPOLL` vs. `POLL`)
* Binary format and how you start the process
* Some OS defaults, path conventions, and concurrent connection comfort zones
* Service management examples in this manual (`systemd` templates are `glibc` Linux only, for example)
* Logging, especially on Windows

## Troubleshooting / Gotchas

* **Windows Versions:** Windows OS prior to Win10 v2004 had bugs in its `WSAPOLL` implementation. POWBlock mitigates and logs these, but prefer late Win10 or Win11.
* **Windows Defender & `--assimilate`:** Using `--assimilate` on Windows might see Defender quarantine the whole binary, thinking it's a virus, if you don't exempt it first.
* **Linux User Directory:** If you use Ardjet on Linux with our suggested `powblock` user, the program will fail if it lacks a `/home` directory. Create a basic one with proper permissions.
* **Multi-Core Scaling:** Scaling only works out of the box on FreeBSD 12+ and Linux. Other OSs will need a load balancer and POWBlock instances on different ports.
* **Benchmarks:** Do not expect Ardjet to match every Linux benchmark. Expect the same security model and the same controller logic with solid performance.
* **Windows Logging:** Either use `-dump` or redirect `stderr` logging to a file to get useful logs—for example, using Windows Task Scheduler:
  ```bat
  cmd.exe /c ""C:\Program Files\Powblock\powblock1812-WIN64.exe" -auth Fooauthkeybar123 -license 1234567 -debug > "C:\Program Files\Powblock\log.txt" 2>&1"
  ```
