<sub>*"Essentially POWBlock allows you to very cheaply add simple, powerful, and customizable proof-of-work defense to your existing server instead of adding another bloated proxy and all of its dependencies to your stack."* - Client description</sub>

<sub>*"This looks like it should have been written in 1996. That's a compliment."* - Actual quote 🚀</sub>

<sub>*"it seems to work flawlessly so far, and the design is perfect for our edge set up."* - A site with >30 million monthly users</sub>

<sub>*"Powblock is way better than the Anubis setup that we ran last year. I mean the performance difference is unreal."* - A forum with ~11,000 members</sub>

=============

![Introduction](https://github.com/8Protons/POWBlock/blob/main/docs/powblocklogo.png)
 

**What is POWBlock:**

POWBlock is a simple, high performance proof-of-work gateway that sits behind any reverse proxy or server. Written in pure C with EPOLL, and including a separate challenge page with HTML and inline javascript, it is a self-contained program that provides high-speed, high-volume, hardware optimized proof-of-work defense as a microservice.  You point your proxy at it, it serves a tiny JavaScript challenge page that forces the client to burn CPU cycles mining a SHA-256 or SHA-512 hash with enough leading zeros, and if they succeed it hands back a cookie (POW_TOKEN) that lets them through to your main site and then redirects them where they wanted to go. 

No fancy UI, no bloated framework, no exotic runtime, no massive dependency list - just a single ~1MB drop-in binary with zero dependencies that runs on basically anything and scales linearly if you spin up multiple instances.  POWBlock can be controlled by HTTP headers injected by your proxy or server and does not require any integration with your website code to work - No embeds, no widgets, no Wordpress plugins needed.  It's built on the classic UNIX philosophy to do exactly one job, and to do it well.  It does this while using absolutely minimal system resources and presenting an absolutely minimal attack surface, and is especially designed to operate under the control of your existing stack. It is proof-of-work defense *as a composable primitive* and is the first of its kind. 

The "Jehuty" series releases are compiled for AMD64 Linux systems, preferably Debian based, and beginning with POWBlock v1.8.10 the ["Ardjet" series releases](https://github.com/8Protons/POWBlock/blob/main/docs/windows-bsd-ardjet.md) are compiled for 64-bit FreeBSD v12+ and Windows Server v2004+ as well. If you need to use POWBlock on ARM64 Linux, we recommend using the BSD build of Ardjet!

> [!TIP]
> ### 🚀 Getting Started
> Ready to deploy? [Download the latest release package](https://github.com/8Protons/POWBlock/releases) and:
> **[Read the Quick Start Guide](https://github.com/8Protons/POWBlock/blob/main/docs/quickstart.md), [check out POWBlock tips and tricks](https://github.com/8Protons/POWBlock/blob/main/docs/tips_and_tricks.md), [read up on advanced concepts](https://github.com/8Protons/POWBlock/blob/main/docs/advanced_powblock.md), [compare it against other tools](https://github.com/8Protons/POWBlock/blob/main/docs/comparisons.md) or [troubleshoot your POWBlock setup.](https://github.com/8Protons/POWBlock/blob/main/docs/troubleshooting.md)**


**How it Works:**

You put it on your server, guard it with your firewall, and run it with the options you want like POW difficulty, solve time limits, etc.  Then you add a POWBlock Controller to your reverse proxy or webserver config so that it can be used.  The controller is just some config code that makes your proxy collect the client data that POWBlock needs, generate a hash that identifies that client, compare that hash to the client's cookie, and then pass the client and their data to POWBlock if the cookie is invalid.  POWBlock does the rest.  The controller is also where you can define your custom challenge logic, whitelists and blacklists, client trust factors, URL bypasses, rate limits and so forth that are all unique to your website.  


![POWBlock Flowchart](https://github.com/8Protons/POWBlock/blob/main/docs/powblock_flow.png)

**F.A.Q:**

**Q:**  *"What does POWBlock expect of me?":*

A degree of expertise in configuring the stack that you're running. You need to have a decent understanding of how HTTP works, how cookies work, how requests work, how IP addresses and HTTP headers work, and how to reason through your own proxy or server config settings to implement what you want in your controller. Setting up POWBlock is quick and easy for an experienced admin (many basic controllers can be written and debugged from scratch in fifteen minutes), but what it is *not* is "drop-in trivial." Brainless ease-of-use is what you're trading to get the smallest size, best performance, and best DDoS defense in its class, and we do not pretend otherwise.

**Q:**  *"What proxies/servers does this work best with?":*

POWBlock is designed to run behind your existing reverse proxy as an alternate backend. Your proxy needs to be able to do just a few things to make use of it:  

1:  Read client cookies and extract their values  
2:  Compare strings, and direct traffic to different backends based on string matching  
3:  SHA-256 digest, MD5 crypto, or an equivalent basic hashing operation  
4:  Set and strip custom http headers  

Basically every reverse proxy can do these things, though you might need to install the appropriate plugins like libvmod-digest and vmod-standard for Varnish or use a small Lua script with Haproxy for example. When you consider all the little plugins, mods, addons and hacks out there, this pretty much means "every server can use POWBlock, some just do it better/easier than others."  The more power and control logic your proxy/server gives you, the better because you can use this logic to make any custom rules that you might want for your website.

**Varnish Cache** and its progenitor **Vinyl Cache** are ideal, but **Openresty** and **Haproxy** are very strong contenders as well.  **Nginx** works well when using the nginx-module-njs plugin available in most repos, and **Apache** can use it well with newer async server configurations and the right modules added.  **Pipy** is an excellent choice for small, cloud-based stacks.  These are just the ones we have personally used.

**Q:**  *"What browsers does this work best with?":*

Pretty much any browser newer than ~2014.  The default 'powchallenge.html' included with the program was developed for wide compatibility by making sure that **Pale Moon**, **Tor Browser** (on defaults) and **Cromite** were fully supported in addition to the usual **Chrome/Firefox/Brave/Opera/Safari** browser package.  Additionally, if you're using something really strange, the POWBlock server has a **-loose** mode that relaxes compatibility even more, at the cost of a small degree of security.  


**Q:**  *"How does your versioning work?":*

The first number in the version ID represents the *family.*  v1.xx is Pure Stateless, v2.xx was Stateful (token registry), and v3.xx are experimental POWBlocks using memory-hard proof-of-work schemes.  The second digit represents the *engine iteration.*  If anything causes significant changes or refactoring of the core EPOLL state machine, the second digit gets a bump, e.g. 1.7.16 became 1.8.0 when the engine was modified to ditch OpenSSL.  The third digit x.x.1 is for all refactors and changes that do not affect the core.  There's also an optional 4th digit (e.g. v1.8.8.1) that would be used in the event of emergency hotfix releases, if such is ever required.

**Q:**  *"What is the upgrade path?":*

POWBlock releases are designed to be plug-and-play with zero breaking changes. If we ever introduce a breaking change there will be very loud warnings plastered everywhere. To upgrade to a new release all you do is shut down the POWBlock service, put the new binary in place of the old one, and update the binary pathname in your init system like systemd (e.g. by changing "powblock187J-static" to "powblock188J-static" in your EXECSTART line). Optionally edit your config to take advantage of any new startup args or features that were added. Then start the service. Isn't it nice to have zero dependencies?

**Q:**  *"Proof-of-Work isn't even hard, why bother with this?":*

PoW isn't hard in concept but neither is sending an email or editing some text.  The devil is in the details - implementation, security, performance, modularity, separations of concerns and ease of use.  Using POWBlock takes all of the guesswork and "site-specific toy" aspects out of the PoW concept entirely.  Its a tiny, torture-tested, composable daemon that does all of the heavy lifting for you while still letting you own the stack.  Instead of writing/testing/debugging a hand-rolled PoW scheme in your stack's custom lang that takes resources from your backend, only works on your website, and breaks with every other update, you can use one tiny program that works anywhere without fuss and have it take the bullet for your backend if you come under attack.

**Q:**  *"Why don't you provide more pre-made controllers?":*

One of POWBlock's advantages is that, as a primitive, it doesn't create a standard attack surface for hostile clients to research and tune against.  Your custom controller is opaque to clients and stands between them and the binary, meaning that even if POWBlock is decompiled and analyzed by an attacker, trying to exploit any possible weaknesses isn't free. To facilitate this advantage, we like to present basic, minimal controllers that provide room for each site admin to build out their own logic, checks, and cookie formats. If we introduced "default advanced controllers" then those controllers would quickly become a standardized attack surface that could weaken the entire concept.

**Q:**  *"Why not just throw Anubis/etc out front instead?":*

POWBlock is ~1/60th the size of Anubis, has ~7x higher performance on an 8-core benchmark machine, gives you full customization (including challenge logic, logos, challenge page text, etc) in the free version, composes with ordinary Linux admin tools that you already have, can use any kind of logic you can put in your existing server, handles thousands of requests per second with single-digit CPU use, resists nearly all typical anti-PoW bypass methods, and keeps you in complete control of your traffic.  POWBlock scales without a load balancer, is immune to mutex thrashing, works locally or remotely, with or without a CDN, solo or clustered, bare metal or containerized, and works with roundrobin DNS and even over Tor *all right out of the box, for free.*  

Anubis and tools like it are low performance, monolithic blobs that have to middleman your whole stack and have way too many concerns to be performant or truly secure.  Other POW guard systems like the various Lua engines and server modules out there are server-specific and usually require deep manual integration with your stack, with all kinds of resource burn and configurations in multiple places that leave them brittle and difficult to adjust and maintain. They try to be all-in-one WAF solutions and suffer for it. [POWBlock does its one job as needed and otherwise stays out of your way.](https://github.com/8Protons/POWBlock/blob/main/docs/comparisons.md)

![powblock stack](https://github.com/8Protons/POWBlock/blob/main/docs/powblockstackchart.png)


**Q:**  *"But what about shared metrics, ASN lookups, user-agent checks, honeypots and all the extra fancy stuff?":*

You do them in the proxy where they belong.  POWBlock accepts *data that the proxy already has*, and returns enough data for requests and clients to be fully analyzed and tracked at the proxy layer.  Using POWBlock doesn't mean that you lost any capability in how you monitor and run your network, all it means is that the capability remains in the hands of your proxy or server and can be tallied and accessed from there. Which is right where it should be - "general purpose" servers and proxies are general purpose for a reason.  Those kinds of operations are what they are meant to do best.

**Q:**  *"How secure is it?":*

POWBlock features a custom async TCP engine that was designed from the ground up to have the minimum possible attack surface. On top of that it features HTTP/1.0-style short connections with no keepalives or multiplexing to exploit. The program includes integral client data and HTTP header sanitation, two rate limiters, multi-layer Slowloris defenses, adjustable connection caps, proxy-auth keys and PROXY v1 support for remote cluster deployments, anti-ASIC/GPU PoW cracker defenses, and advanced logging and status tracking options. Check out the TECHNICAL_README in the docs for the full details. POWBlock has been attacked by everything and the kitchen sink at one time or another, and the result is as secure as we could make it.

**Q:**  *"I don't see it's challenge URL in the docs?":*

That's because POWBlock is designed to be system agnostic, which also means *URL agnostic*.  POWBlock will happily serve challenge pages on whatever URL the client requested, and automatically.  It's another perk of serving as a backend microservice - other than basic sanitation and safety checking, POWBlock doesn't have to do anything to validate the URL.  It just sees a request, and answers with a challenge.  There is no "/.within/website" or "/.powblock-challenge/" type setup.  You do have the option to *create* one using your controller if you prefer a dedicated endpoint for some reason, but it is by no means required.

**Q:**  *"Will you support NoJS users or use stronger POW tech like Argon2, etc?":*

As of 2026, no.  We have experimented with both ideas in real-world use and we find them wanting. The requirement to merely *execute* JavaScript automatically screens out the bottom ~50% of "dumb bots" floating around the Internet today. Even the weakest anti-bot tools out there already exploit this fact. Of the bots that *can* do JS, proof-of-work with capped solve times weeds out a majority by volume. A Chinese digital lampshade running a tiny malware bot cannot solve well-configured challenges before they expire, and a very powerful bot that cracks POW solutions in microseconds can be identified and blocked precisely *because* of its speed. This leaves the real threat profile consisting of mid-tier and advanced bots who can run JS/WASM and crypto *and who are patient.* A different POW algorithm like Argon2 does not affect these threats at all, severely punishes users on old devices, and uses too many server resources to verify their proof-of-work which could turn POWBlock itself into a DDoS attack surface.

**Q:**  *"This thing stops DDoS attacks?":*

Layer 7 DDoS, AKA "request flood DDoS", yes.  Such attacks hammer your server by requesting large files and dynamic URLs at very high speed, often switching IP addresses rapidly to avoid your normal client rate limits.  POWBlock stops these because every single request hits a bottleneck at your controller's challenge logic.  No matter what URL they try to request or what IP they request it from, what they get is a <16kB HTML page that won't let them go any further without doing proof-of-work.  And that little page is served from RAM by a tiny, standalone backend that's built to handle massive request rates without eating your server or crashing itself from the load. POWBlock *absorbs* the attack, so that your origin server doesn't have to.  There are even ways to configure POWBlock together with Haproxy, specifically, that make such DDoS attacks mathematically impossible. An attacker *cannot* flood requests faster than such a stack can tank them - the server's NIC or the host's switches on a typical 10gigabit port will flood out first.

**Q:**  *"But does it scale?":*

Yup!  POWBlock broadly has two ways to scale:  Locally behind the proxy, or remotely in what we call a "powbox" configuration. Local scaling is super easy - you literally just run more POWBlocks and let them share the port. The Linux kernel will distribute client load across them fairly evenly, and you multiply your POW capacity times the number of POWBlocks you run. A "powbox" is a big dedicated server running multiple POWBlocks on different ports and protected behind a load balancer like Haproxy. These leave a couple CPU cores free to run the OS and load balancer, and dedicate the rest to POWBlocks - one per core. You can have any number of remote proxies dialing into such a server - or even make multiple powboxes and put *those* behind a big load balancer and serve the biggest network you can imagine.

**Q:**  *"What's the deal with Ardjet being 'universal'?":*

Ardjet was developed carefully to accommodate all three major OSs, just with different performance tradeoffs.  BSD Ardjet will run perfectly on Linux, for example, but why would you take a hard cap of 1000 clients over the native Linux version's default 8192?  The answer might be because your system uses MUSL and not glibc, so the regular Linux POWBlock has issues for you.  The Windows build is definitely the most constrained due to how Windows handles POSIX POLL in WSAPOLL, but the BSD build will happily run almost anywhere that's not Windows - glibc Linux like Debian, MUSL Linux like Alpine, any of the BSD OSs, and even MacOS, and it will run on any of these on both AMD64 *and* ARM64 CPUs.  Pretty cool, huh?

**Q:**  *"Why don't you use WASM or web workers like other PoW tools?":*

Two reasons:  The first is *compatibility.*  When doing a public release we wanted to make certain that the default challenge page and daemon settings would work out of the box for as many people as humanly possible.  A tuned, single-threaded JS mining loop using crypto.subtle will run basically anywhere, and fast enough for decent UX.  The second reason is that we *want* a large delta between browsers and native/GPU PoW solvers, because it makes the latter easier to detect and block.  The native solver race is one that browsers can never win, so instead of competing we cheat by turning the trophy into a landmine and then letting the bad guys hit it as fast as they please.  Nothing stops a user who is comfortable building their own cpage from using WASM, workers, or even raw JS for HTTP only sites, in fact we encourage it!  POWBlock's challenge page is eminently hackable.


**Q:**  *"Is this all just theory and hype or has this thing seen real use?"*

Our largest production server has used a POWBlock stack since early 2025.  Haproxy sits out front handling TLS termination and edge rate limiting, FOSS Varnish Cache sits behind Haproxy doing our caching/routing and running a POWBlock controller written in VCL.  A single POWBlock runs behind Varnish.  Three of these stacks are the forward nodes of a roundrobin DNS network serving a single origin that gets ~1.1 million visitors and over 100 million requests per month.  POWBlock has stopped more than 99% of all automated spam and has successfully held off request-flood DDoS attacks as large as 250,000 RPS without needing to scale.  It has been targeted with tuned traffic, hack attacks, buffer overflows, ASIC PoW cracker bots, and worse.  And it lowered our bandwidth use by nearly 35% due to blocking so many scraper bots.  We're only doing a public release *because* it has proven itself so well and development will continue as any new issues are discovered.

**Q:**  *"What other sites use it?  Most tool repos show a list."*

Those tools have an obsession with branding and recognition.  We do not.  POWBlock is designed to be trivial to customize when it comes to presentation - the challenge page, the cookie names, the logo, every artifact is easy to edit, resize, change out, or delete.  It is *very* easy for a site to use POWBlock without clients ever knowing just what program is doing the work. This is intentional, but it also limits our own ability to know who is using the free version.  Some of the bigger ones we *do* know of are:  [Mangadex](https://mangadex.org) - [8chan](https://8chan.moe) - [Blaine Parts Corporation](https://www.blaineparts.com) - [SC Digital Library](https://scmemory.org) - and all the sites in the Dev5 music network.  Plus many small forums, homelab portals, git forges, and similar self-hosted networks. Our users are awesome.

**Q:**  *"How do you get that kind of performance?"*

By designing POWBlock from day one to be hardware optimized. In addition to being completely lockless and stateless, the static binary is small enough that its entire workspace can fit comfortably inside a modern CPU's L3 cache, and the fixed buffers that it uses for I/O operations are sized to ensure that all of its process data fits within single kernel calls and minimal message packets. The result is blistering speed with zero fragmentation, where POWBlock under load can nestle itself into the CPU and process clients almost as fast as the kernel can hand them over. The ability to do this was a major reason we stuck with C long-term instead of scaling out into a larger framework, and we used its small size to our advantage. This is what it looks like right after rotating the secret keys on our main website, when every client browsing it is being PoW checked at once:
![resource use under load](https://github.com/8Protons/POWBlock/blob/main/docs/tiny-little-powblock.png)


**Q:**  *"Is this vibe coded slopware?"*

POWBlock was written by hand, using Xed, by a single programmer over a period of two and a half years.  A half-dozen other developers assisted with the early concept, bug testing, red-teaming, feature feedback, and browser UX/performance work.  Some AI was used since 2025 in the various "4am coredump analysis" sessions and general debugging work (and on making these github pages because easy markdowns), but POWBlock is 100% a human creation.
![vibe coding check, ironically by AI](https://github.com/8Protons/POWBlock/blob/main/docs/vibecheck.png)

**Q:**  *"Then where's the source code?"*

POWBlock is shareware. *Good* shareware we hope, because we only gate the optional "enterprise-level" super-nerd stuff behind a paid license and give 100% of the main features for free.  But for that reason the source code is closed and private. That being said, we're not scared of code reviews. If you're a bona fide security researcher willing to sign an NDA and publicly vouch for what you find, we can let you look at it.

**Q:**  *"How do I buy a license or just contribute to the awesome free version?"*

Reach out to us and/or drop some crypto. A license key is a flat 50 US dollars. If you buy as an individual operator, the key is valid for your lifetime for as many copies as you want, any where you want, just as long as you are the sole owner/renter of the physical servers you deploy on. Corporate/government entities need 1 license key for each US State and/or non-US country they plan to deploy it in, but can do unlimited deployments in any such place that they have a license.

Send us an email containing the following:  

Coin type used (BTC/ETH/XMR)  
Transaction Number/ID  
Your official Email address  
The website URL you're deploying for  
Whether this is a Personal or Corporate License  
If Corporate, provide the US State/Foreign Country  

and we'll check it out and send your license key right to your Email.  

| Coin | Wallet Address |
| :--- | :--- |
| **Bitcoin** | `1P1k9QcTMJ2qC4rNzy27v6J93vpWQYWHuK` |
| **Ethereum** | `0x87f7Be68863d95BA62d6408DE95506714d3Df5b0` |
| **Monero** |  `48oy9aA1Uv6em1sSA3yyCE4PN9knPSY3pj4SzkMgqQVcY6zDPwLQmng2K8GQGNKeQJC3nsKesK2RSZKQjeE6DgbMRDKDTzz` |


**Q:**  *"Isn't a pseudo-anonymous, closed source security tool paid in crypto a bit suspicious?"*

We suppose.  But we hail from a different era of the Internet where such things were once common - just shipped on floppies and paid by cash in the mail.  POWBlock was originally created as a very strong, private defense tool for ourselves and a few close friends and allied websites.  We were under no obligation to release it at all, but we decided that putting it out there as "Ethical Shareware" with a cheap license paid in crypto might be a fun side-hustle that spared us from having to make a big website and set up card payments.  Regardless of the license terms, our *informal* policy is to support its users to the best of our ability.  And indeed, most of the new features added since the release of v1.8.6 have been direct results of the needs and wants of other websites besides ours.  While we do count some *very* large websites using it as a testament to its quality (talking to you music and manga fans out there), we definitely look forward to the day someone takes enough scientific interest to do a public security review and laboratory benchmark on it.  We're quite proud of what we've made.
