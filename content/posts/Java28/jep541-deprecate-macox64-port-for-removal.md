---
title: "JEP 541: Deprecate the macOS/x64 Port for Removal"
date: "2026-11-25"
draft: false
tags: ["Java", "Java 28", "JEP", "macOS"]
series: ["Java 28"]
series_order: 80
cover:
  image: "/images/jep541-deprecate-macox64-port-for-removal.png"
  alt: "JEP 541: Deprecate the macOS/x64 Port for Removal"
description: "Intel Macs are officially on the clock in Java 28. Here is what JEP 541 changes for OpenJDK builds, CI/CD pipelines, and Apple Silicon developers still running x64 binaries under Rosetta."
---

Every hardware migration has that awkward phase where the old machine still boots, still compiles your code, and still sits quietly in a corner of your CI/CD pipeline, right up until the day the toolchain maintainers decide they are done paying the maintenance tax.

For Intel-based Macs, that day arrives in Java 28. **JEP 541** officially deprecates the `macOS/x64` port for removal. It is a small JEP on paper (marked Effort S and Duration S), with zero impact on the Java language or standard library APIs. If you build OpenJDK from source, ship desktop Java apps to macOS users, or maintain GitHub Actions workflows on macOS runners, though, this is your formal heads-up.

## Why the OpenJDK team is pulling the plug

Apple kicked off its transition from Intel x64 to Apple Silicon (AArch64) back in 2020, and Apple itself has been steadily winding down x64 support across recent macOS releases. From the OpenJDK side, keeping a platform port alive is far more than just flipping a compiler target flag. It means maintaining platform-specific HotSpot assembly, signal handling, memory barriers, build toolchains, and continuous integration hardware.

According to the JEP, Oracle engineers are stopping active maintenance on the `macOS/x64` port as of JDK 27. By the time JDK 28 lands, keeping `macOS/x64` as a first-class, supported target would mean holding up mainline OpenJDK development every time an x64-specific macOS build break or test failure pops up. Rather than letting a legacy architecture slow down everyone else, JEP 541 puts the port on the deprecation track so it can be cleanly removed in a future release.

Unless a group of credible OpenJDK contributors steps forward to adopt and maintain the port (just like community teams maintain ports for AIX, s390x, and RISC-V), `macOS/x64` is heading for the exit.

## What actually changes in JDK 28

If you are downloading pre-built binaries from your favorite vendor, you will notice that `macOS/x64` builds are either disappearing or flagged as unsupported. If you build OpenJDK yourself on an Intel Mac (or cross-compile for x64 on Apple Silicon), the build system now stops you at the door.

Running `./configure` on `macOS/x64` fails immediately with a clear error:

```bash
$ bash ./configure
...
checking compilation type... native
configure: error: The macOS/x64 port is deprecated and may be removed in a future release. Use --enable-deprecated-ports to suppress this error.
configure exiting with result code 1

```

If you genuinely need to attempt a build anyway, you have to opt into the danger zone explicitly with `--enable-deprecated-ports`:

```bash
$ bash ./configure --enable-deprecated-ports
...
checking compilation type... native
configure: WARNING: The macOS/x64 port is deprecated and may be removed in a future release.
...
Build performance summary:
- Cores to use:   32
- Memory limit:   96601 MB

The following warnings were produced. Repeated here for convenience:
WARNING: The macOS/x64 port is deprecated and may be removed in a future release.

```

Notice the fine print in the JEP: even with `--enable-deprecated-ports`, there is **no guarantee that the port will compile, let alone pass tests or run reliably**. On top of that, `macOS/x64` is disabled by default in the OpenJDK repository's GitHub Actions workflows, meaning mainline commits are no longer gated on Intel Mac green builds.

## Three places this will bite you in real life

Even if you upgraded to an M-series MacBook years ago, x64 artifacts have a sneaky habit of lingering in developer setups and build pipelines. Check these three spots before JDK 28 arrives:

1. **Silently running x64 JDKs via Rosetta 2:** This happens more often than you think. A developer migrates their old laptop via Time Machine or copies an old SDKMAN/Homebrew shell profile onto a brand-new Apple Silicon Mac, and suddenly they are running an `x64` JDK through Rosetta 2 translation without realizing it. Run `java -XshowSettings:properties -version 2>&1 | grep os.arch` on your machine right now. If it prints `x86_64` instead of `aarch64`, clean up your JDK installations before JDK 28 drops support.
2. **Hardcoded Intel runners in CI/CD:** Check your `.github/workflows/*.yml` files for `runs-on: macos-13` or explicit Intel runner labels paired with `actions/setup-java` targeting Java 28. When upstream vendors stop publishing `x64` macOS tarballs for JDK 28, those matrix jobs will fail during JDK resolution. Move your macOS CI jobs onto ARM64 runners (`macos-14`, `macos-15`, or `macos-latest`).
3. **Desktop Java apps bundled with `jpackage`:** If you distribute a Swing or JavaFX desktop application as a `.dmg` or `.pkg` with an embedded runtime, you will no longer be able to bundle a `macOS/x64` JDK 28 runtime for older Intel Mac users. Your choices are to keep legacy Intel builds pinned to an LTS release like JDK 21 or JDK 25, or move your macOS distribution exclusively to `aarch64`.

## The bigger picture

Every few releases, OpenJDK prunes an architecture whose hardware era has passed. We saw it with 32-bit Windows (`JEP 479` and `JEP 503`), Solaris and SPARC (`JEP 381`), and now Intel Macs (`JEP 541`). Dropping dead weight from HotSpot and the build system is exactly what frees up engineering bandwidth for the foundational features landing elsewhere in JDK 28, like Value Objects (`JEP 401`) and Ahead-of-Time Code Compilation (`JEP 544`).

If you are still daily-driving an Intel Mac for Java development, consider JDK 28 your official countdown timer.

---

Want me to export this to a `jep-541-deprecate-macos-x64.md` file, or are we ready to roll straight into **JEP 542: PEM Encodings of Cryptographic Objects**?