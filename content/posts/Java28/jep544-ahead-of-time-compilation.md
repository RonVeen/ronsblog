---
title: "JEP 544: Ahead-of-Time Code Compilation"
date: "2026-12-16"
draft: false
tags: ["Java", "Java 28", "JEP", "Project Leyden", "HotSpot"]
series: ["Java 28"]
series_order: 90
cover:
   image: "/images/jep544-ahead-of-time-compilation.png"
   alt: "JEP 544: Ahead-of-Time Code Compilation"
description: "How Project Leyden shifts C1 and C2 native code compilation into training runs in Java 28, giving you instant startup without sacrificing JIT agility."
---

Think about moving into a brand-new apartment. In a traditional JVM startup, you arrive at the front door with boxes of flat-pack furniture, an Allen wrench, and a flashlight. Before you can cook dinner or sit on the couch, you have to unpack every box, read the instructions, assemble the bed frame, and bolt the table together from scratch. Every single time you restart the container, you tear the furniture down and rebuild it all over again.

Static native compilation (like GraalVM Native Image) takes the opposite extreme: it welds all your furniture into concrete before you leave the warehouse. You move in instantly, sure, but the moment you want to rearrange the living room because your traffic patterns changed, you are stuck with a jackhammer.

In Java 28, **JEP 544 (Ahead-of-Time Code Compilation)** delivers Project Leyden's biggest milestone yet. Instead of choosing between slow dynamic warmup and rigid static binaries, HotSpot now lets you assemble your optimized C1 and C2 machine code during a training run, pack it neatly into the `.aot` cache, and load it directly into memory on startup, while keeping the full power of the JIT compiler ready if your production workload shifts.

## How the HotSpot compiler actually reaches peak speed

To appreciate what JEP 544 changes, you first need to look at the three distinct phases every HotSpot JVM passes through when running your application:

<figure style="margin: 2rem 0;">
<svg viewBox="0 0 860 310" xmlns="http://www.w3.org/2000/svg" style="width: 100%; height: auto; border-radius: 12px; background: #0f172a; border: 1px solid #334155; font-family: system-ui, -apple-system, sans-serif;">
  <line x1="70" y1="245" x2="820" y2="245" stroke="#475569" stroke-width="2"/>
  <line x1="70" y1="35" x2="70" y2="245" stroke="#475569" stroke-width="2"/>
  <line x1="270" y1="35" x2="270" y2="245" stroke="#334155" stroke-width="1.5" stroke-dasharray="6,6"/>
  <line x1="530" y1="35" x2="530" y2="245" stroke="#334155" stroke-width="1.5" stroke-dasharray="6,6"/>
  <line x1="690" y1="35" x2="690" y2="245" stroke="#334155" stroke-width="1.5" stroke-dasharray="6,6"/>
  <text x="170" y="28" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">1. STARTUP</text>
  <text x="400" y="28" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">2. WARMUP</text>
  <text x="610" y="28" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">3. PEAK</text>
  <text x="755" y="28" fill="#f87171" font-size="13" font-weight="700" text-anchor="middle">4. WORKLOAD SHIFT</text>
  <path d="M 70 235 C 140 230, 200 215, 270 185 C 350 150, 440 70, 530 62 L 690 62 L 715 145 C 745 115, 775 68, 815 62" fill="none" stroke="#94a3b8" stroke-width="3" stroke-dasharray="6,4"/>
  <path d="M 70 115 C 120 85, 190 68, 270 64 L 690 62 L 715 145 C 745 115, 775 68, 815 62" fill="none" stroke="#34d399" stroke-width="4"/>
  <rect x="85" y="185" width="170" height="44" rx="6" fill="#1e293b" stroke="#475569"/>
  <text x="170" y="204" fill="#e2e8f0" font-size="11" font-weight="600" text-anchor="middle">Interpreter + Basic C1</text>
  <text x="170" y="220" fill="#94a3b8" font-size="10" text-anchor="middle">Class loading &amp; basic counts</text>
  <rect x="305" y="125" width="190" height="44" rx="6" fill="#1e293b" stroke="#fbbf24"/>
  <text x="400" y="144" fill="#fbbf24" font-size="11" font-weight="600" text-anchor="middle">Instrumented C1 -&gt; C2</text>
  <text x="400" y="160" fill="#cbd5e1" font-size="10" text-anchor="middle">Type profiling &amp; heavy optimization</text>
  <rect x="90" y="45" width="185" height="36" rx="6" fill="#064e3b" stroke="#34d399"/>
  <text x="182" y="67" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">JEP 544: Instant AOT Code</text>
  <rect x="698" y="155" width="116" height="44" rx="6" fill="#450a0a" stroke="#f87171"/>
  <text x="756" y="174" fill="#fca5a5" font-size="11" font-weight="700" text-anchor="middle">Deoptimize</text>
  <text x="756" y="189" fill="#fecaca" font-size="10" text-anchor="middle">&amp; Re-JIT via C2</text>
  <text x="445" y="275" fill="#94a3b8" font-size="12" font-weight="600" text-anchor="middle">Execution Time</text>
  <text x="26" y="140" fill="#94a3b8" font-size="12" font-weight="600" text-anchor="middle" transform="rotate(-90 26 140)">Throughput / Speed</text>
  <line x1="90" y1="292" x2="125" y2="292" stroke="#94a3b8" stroke-width="3" stroke-dasharray="6,4"/>
  <text x="133" y="296" fill="#cbd5e1" font-size="11">Classic HotSpot (Interpreter -&gt; C1 -&gt; C2)</text>
  <line x1="420" y1="292" x2="455" y2="292" stroke="#34d399" stroke-width="4"/>
  <text x="463" y="296" fill="#34d399" font-size="11" font-weight="600">JDK 28 with JEP 544 AOT Code Cache</text>
</svg>
<figcaption style="text-align: center; font-size: 0.9rem; color: #64748b; margin-top: 0.5rem;">HotSpot's execution lifecycle: how JEP 544 bypasses cold interpretation while preserving dynamic deoptimization.</figcaption>
</figure>

1. **Startup (Interpreter + C1):** When your `main` method launches, HotSpot loads, links, and initializes classes on demand. Everything starts in the bytecode interpreter, which is portable and safe, yet slow. While interpreting, the JVM counts method invocations and loop iterations. Once a method crosses an initial threshold, the fast **C1 compiler** compiles it into modestly optimized native code with extra profiling instrumentation baked in.
2. **Warmup (Rich Profiling + C2):** As your service starts handling real traffic, class loading tapers off and those instrumented C1 methods gather deep runtime telemetry: exact object types seen at call sites, branch probabilities, and null-check patterns. Armed with statistically solid profiles, the **C2 compiler** steps in and generates aggressive, uninstrumented machine code for your hottest code paths. All that profiling and compilation steals CPU cycles and RAM right when your container is trying to serve its first requests.
3. **Peak Performance (and Dynamic Agility):** Once hot methods are compiled by C2, the JIT compilers go quiet and your application runs at full speed. Crucially, if your traffic pattern changes later (say a new request type hits an endpoint that used to take a single monomorphic fast path), HotSpot can **deoptimize** the old C2 code, drop back to the interpreter to gather fresh profiles, and **reoptimize** for the new reality.

## Project Leyden's step-by-step AOT progression

JEP 544 did not appear out of thin air. Project Leyden has been systematically shifting HotSpot's startup and warmup chores out of production and into an earlier **training run**, storing each layer of work inside a single `.aot` cache file:

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; margin: 2rem 0;">
  <div style="background: #0f172a; border: 1px solid #334155; border-top: 4px solid #38bdf8; border-radius: 10px; padding: 1.25rem; color: #f8fafc;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #38bdf8; text-transform: uppercase; letter-spacing: 0.05em;">JDK 24  |  JEP 483</div>
    <div style="font-size: 1.15rem; font-weight: 700; margin: 0.35rem 0 0.6rem 0;">AOT Class Loading &amp; Linking</div>
    <p style="font-size: 0.92rem; color: #cbd5e1; margin: 0 0 0.8rem 0;">Captures parsed, verified, and linked class metadata during a training run so production JVMs skip disk scanning and bytecode verification.</p>
    <div style="font-size: 0.82rem; font-weight: 600; color: #38bdf8;">Target: Startup Time</div>
  </div>

  <div style="background: #0f172a; border: 1px solid #334155; border-top: 4px solid #fbbf24; border-radius: 10px; padding: 1.25rem; color: #f8fafc;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #fbbf24; text-transform: uppercase; letter-spacing: 0.05em;">JDK 25  |  JEP 515</div>
    <div style="font-size: 1.15rem; font-weight: 700; margin: 0.35rem 0 0.6rem 0;">AOT Method Profiling</div>
    <p style="font-size: 0.92rem; color: #cbd5e1; margin: 0 0 0.8rem 0;">Stores method invocation counts and object type profiles in the AOT cache, letting C2 compile hot paths immediately without waiting to collect fresh telemetry.</p>
    <div style="font-size: 0.82rem; font-weight: 600; color: #fbbf24;">Target: Warmup Time</div>
  </div>

  <div style="background: #0f172a; border: 1px solid #334155; border-top: 4px solid #34d399; border-radius: 10px; padding: 1.25rem; color: #f8fafc;">
    <div style="font-size: 0.8rem; font-weight: 700; color: #34d399; text-transform: uppercase; letter-spacing: 0.05em;">JDK 28  |  JEP 544</div>
    <div style="font-size: 1.15rem; font-weight: 700; margin: 0.35rem 0 0.6rem 0;">AOT Code Compilation</div>
    <p style="font-size: 0.92rem; color: #cbd5e1; margin: 0 0 0.8rem 0;">Persists the actual C1 and C2 compiled native machine code directly in the AOT cache for instant execution on startup, with full JIT fallback.</p>
    <div style="font-size: 0.82rem; font-weight: 600; color: #34d399;">Target: Startup + Peak Speed</div>
  </div>
</div>

*(Alongside these three headline JEPs, JDK 25 also delivered JEP 514 to streamline the single-step `-XX:AOTCacheOutput` command-line workflow so you do not have to manually juggle separate record and create steps unless you want to inspect the intermediate configuration.)*

## What is genuinely different in JEP 544

JEP 515 in JDK 25 gave the C2 compiler a head start by handing it pre-recorded profiling data, yet your production container still had to burn CPU cycles running C1 and C2 compilations every time a pod booted up.

**JEP 544 eliminates that compilation tax.** When you run your training workload with `-XX:AOTCacheOutput=app.aot`, HotSpot now saves the generated C1 and C2 native machine code directly inside `app.aot` alongside the linked classes and method profiles. When production starts with `-XX:AOTCache=app.aot`, HotSpot maps that pre-compiled native code straight into its code cache and executes it immediately.

On OpenJDK's two-core microservice benchmarks (simulating constrained Kubernetes pods where JIT compiler threads fight application threads for CPU), adding AOT code pushes startup time reductions from **50 to 70%** (with class linking and profiles alone) up to **65 to 80%**, while reaching steady-state throughput in a fraction of the iterations.

### How HotSpot solves the "uninitialized class" problem

Compiling native code ahead of time introduces a subtle JVM invariant problem: in a production run, classes might be initialized in a slightly different order than they were during training.

* **Dual C2 code versions:** If a method accesses a static field or calls a static method on another class, the JVM must guarantee that target class's static initializer has executed. When JEP 544 compiles such a method with C2 ahead of time, it actually emits **two versions**: a guarded "slow" version containing initialization checks, and an unguarded "fast" version with those checks stripped out. HotSpot executes the slow version at first and transparently swaps to the fast version once all referenced classes are initialized.
* **Runtime constants stay dynamic:** If a `static final` field holds a value computed at runtime (like a startup timestamp or environment variable), JIT compilation can inline that value as a hard constant because the class is already initialized. Because AOT compilation happens before production initialization, C2 emits a standard memory load instead, keeping your application behavior 100% faithful to Java semantics.

## Production constraints you need to respect

Because `app.aot` now contains raw machine instructions rather than platform-independent bytecode, JEP 544 enforces two strict hardware and runtime rules in production:

<figure style="margin: 2rem 0;">
<svg viewBox="0 0 860 190" xmlns="http://www.w3.org/2000/svg" style="width: 100%; height: auto; border-radius: 12px; background: #0f172a; border: 1px solid #334155; font-family: system-ui, -apple-system, sans-serif;">
  <rect x="30" y="30" width="230" height="130" rx="8" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="145" y="60" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">TRAINING ENVIRONMENT</text>
  <text x="145" y="88" fill="#f8fafc" font-size="12" text-anchor="middle">1. CPU Arch + Vector Features</text>
  <text x="145" y="108" fill="#94a3b8" font-size="11" text-anchor="middle">(e.g., x64 + AVX-512 or AArch64)</text>
  <text x="145" y="132" fill="#f8fafc" font-size="12" text-anchor="middle">2. Active Garbage Collector</text>
  <text x="145" y="149" fill="#94a3b8" font-size="11" text-anchor="middle">(G1, ZGC, Shenandoah, Parallel)</text>

  <line x1="270" y1="95" x2="345" y2="95" stroke="#fbbf24" stroke-width="2.5"/>
  <polygon points="345,90 355,95 345,100" fill="#fbbf24"/>
  <text x="312" y="82" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">app.aot</text>

  <rect x="365" y="30" width="210" height="130" rx="8" fill="#1e293b" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="470" y="60" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">PRODUCTION GATE</text>
  <text x="470" y="90" fill="#e2e8f0" font-size="12" text-anchor="middle">Same CPU feature set?</text>
  <text x="470" y="114" fill="#e2e8f0" font-size="12" text-anchor="middle">Same GC barrier model?</text>
  <text x="470" y="142" fill="#94a3b8" font-size="10" text-anchor="middle">Validated automatically at boot</text>

  <!-- Match Branch -->
  <line x1="585" y1="68" x2="640" y2="68" stroke="#34d399" stroke-width="2"/>
  <polygon points="640,64 648,68 640,72" fill="#34d399"/>
  <rect x="655" y="32" width="175" height="60" rx="6" fill="#064e3b" stroke="#34d399"/>
  <text x="742" y="56" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">MATCH: Load AOT Code</text>
  <text x="742" y="75" fill="#d1fae5" font-size="10" text-anchor="middle">Instant native C1/C2 execution</text>

  <!-- Mismatch Branch -->
  <line x1="585" y1="125" x2="640" y2="125" stroke="#f87171" stroke-width="2"/>
  <polygon points="640,121 648,125 640,129" fill="#f87171"/>
  <rect x="655" y="102" width="175" height="60" rx="6" fill="#450a0a" stroke="#f87171"/>
  <text x="742" y="125" fill="#fca5a5" font-size="12" font-weight="700" text-anchor="middle">MISMATCH: Safe Fallback</text>
  <text x="742" y="144" fill="#fecaca" font-size="10" text-anchor="middle">Keeps classes/profiles; re-JITs</text>
</svg>
<figcaption style="text-align: center; font-size: 0.9rem; color: #64748b; margin-top: 0.5rem;">How HotSpot validates CPU vector features and garbage collector read/write barriers before loading cached machine code.</figcaption>
</figure>

* **Identical CPU architecture and instruction features:** Currently supported on **x64** and **AArch64**, the production CPU must support the exact same instruction set extensions as the training machine. If you build `app.aot` on an x64 build agent with AVX-512 instructions and deploy it to an older node without AVX-512, HotSpot rejects the cached native code.
* **Identical garbage collector:** Compiled native code embeds GC-specific read and write barriers (for instance, ZGC colored pointers or Shenandoah's Brooks pointers and card tables). If you train with G1 and run production with `-XX:+UseShenandoahGC`, the AOT native code cannot be used.

When either constraint fails, your application does not crash (unless you explicitly pass `-XX:AOTMode=required` to enforce strict CI/CD checks). Instead, HotSpot logs a warning, skips the cached machine code, still reuses the cached classes and profiling data from JEP 483 and JEP 515, and compiles fresh JIT code normally.

## The best of both worlds

With JEP 544 landing in Java 28, Project Leyden fulfills its core promise without forcing you into closed-world static compilation compromises. You keep full reflection, dynamic class loading, and runtime deoptimization, while your containers boot straight into C2-optimized native code from millisecond one.

## What next for Project Leyden
I believe that with JEP 544 the team has reached a significant milestone. If you can get startup improvments of this magnitude and are able to keep the JVM optimizations alive, there is little reason to look for alternatives like GraalVM.   

Still, there is more to come in the future. Things like
* Relaxing the CPU lock-in: As mentioned above, using AVX-512 instruction or not can be a deal breaker, especially on Kubernetes clusters with diverse hardware.
* With compiled now being added to the aot cache, it rapidly grows in size. Expect future JEPs to include controls for budgetting and pruning.
* Now classes, profiles and compiled code are included in the aot cache, the next frontier will be add data, especially pre-computed object graphs and static final initialization state.
* Supporting different architectures, beyond the currently support x64 and AArch64.