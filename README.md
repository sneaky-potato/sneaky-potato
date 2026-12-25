# Hello there 👋

(But where's the `higher ground` XD)

## About Me

- I like working with computers, particularly programming languages, runtimes and operating systems.
- I have a Bachelor of Technology degree in Computer Science and Engineering from IIT Kharagpur (batch of [2024](https://cse.iitkgp.ac.in/~ashwanikk/)).
- I want to contribute to open source more and more.
- Technical notes and experiments: https://sneaky-potato.github.io

---

## Engineering philosophy

I focus on:
- Correctness under failure
- Removing unnecessary work from common paths
- API discipline at system boundaries (kernel/userspace, client/server)

---

## Currently exploring

- Custom schedulers with eBPF and sched_ext
- TC/XDP classifier design
- Scriptable networking paths

## Contributions to Open Source

**[Lua In Kernel](http://www.lua.inf.puc-rio.br) - Kernel Adjacent Lua Runtime**

Under Lua In Kernel project, I am mostly involved with
[Lunatik](https://github.com/luainkernel/lunatik). Lunatik is a framework which
lets you write Linux kernel extensions in Lua instead of C, lowering the
barrier to experimenting with kernel internals.

I was a contributor to Lunatik in [GSoC
2026](https://sneaky-potato.github.io/oss/gsoc-lunatik). Since the project
completion I have been contributing regularly to co-maintain Lunatik and
[luaebpf](https://github.com/luainkernel/luaebpf). Some early notable
contributions include:

- Added support for non-shared objects within shared classes, bypassing unnecessary object locking [#434](https://github.com/luainkernel/lunatik/pull/434)
- Eliminated index-based method dispatch by eagerly wrapping class methods at initialization, reducing allocations in hot paths [#410](https://github.com/luainkernel/lunatik/pull/410)
- Add common eBPF helper and migrate XDP [#685](https://github.com/luainkernel/lunatik/pull/685)
- Centralize common ebpf helpers [#716](https://github.com/luainkernel/lunatik/pull/716)
- A binding for Linux Traffic Control (`tc`) [#713](https://github.com/luainkernel/lunatik/pull/713) and its demo script [#717](https://github.com/luainkernel/lunatik/pull/717)
- A binding for Linux Extensible Scheduler (`sched_ext`) [#749](https://github.com/luainkernel/lunatik/pull/749) and its demo script [#2553](https://github.com/luainkernel/lunatik/pull/2553)

**[Etcd](https://etcd.io/) - Distributed Key-Value Store (CNCF)**

Contributions across robustness testing, authentication, client behavior, and server internals:

- Improved client-server authentication for client managed JWTs [#20747](https://github.com/etcd-io/etcd/pull/20747), [#20802](https://github.com/etcd-io/etcd/pull/20802)
- Removed duplicate delete/compact operations in robustness tests, reducing linearization cost [#20877](https://github.com/etcd-io/etcd/pull/20877), [#21043](https://github.com/etcd-io/etcd/pull/21043)

**[Trivy](https://trivy.dev/latest/) - Security Scanner**

- Fixed Java dependency analysis by excluding development dependencies from Gradle lockfile [#8803](https://github.com/aquasecurity/trivy/pull/8803)
- Updated documentation to clarify handling of development dependencies in Gradle lockfiles [#8830](https://github.com/aquasecurity/trivy/pull/8830)
- Added support for parsing `bun.lock` files to improve Node.js ecosystem coverage [#8851](https://github.com/aquasecurity/trivy/pull/8851)
- Implemented vulnerability analysis for Bun lockfiles in Node.js projects [#8897](https://github.com/aquasecurity/trivy/pull/8897)

**[Git](https://git-scm.com) - Version Control System**
- t9812: modernize test path helpers [580d865](https://git.kernel.org/pub/scm/git/git.git/commit/?id=580d86576a349f9a64652bb0707984d7fb5d6e54)

---

## Weekly stats

I like to track my time, [Wakatime](http://wakatime.com/) and this awesome
[action](https://github.com/athul/waka-readme) allows me to do that
automatically. Although this data is not very correct in the current times of
AI assisted coding.


<!--START_SECTION:waka-->

```txt
From: 17 December 2026 - To: 24 December 2026

conf             1 hr 6 mins           █████████▒░░░░░░░░░░░░░░░   37.02 %
C                20 mins               ███░░░░░░░░░░░░░░░░░░░░░░   11.53 %
Lua              20 mins               ██▓░░░░░░░░░░░░░░░░░░░░░░   11.19 %
Raw token data   13 mins               ██░░░░░░░░░░░░░░░░░░░░░░░   07.56 %
directory        12 mins               █▓░░░░░░░░░░░░░░░░░░░░░░░   06.74 %
```

<!--END_SECTION:waka-->

---

