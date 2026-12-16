---
title: "Java 28 - Overview"
date: 2026-09-13
draft: false
tags: ["Java", "Java 28"]
series: ["Java 28"]
series_order: 10
cover:
  image: "/images/java28-series.png"
  alt: "Java 28"
---

## Java 28 is due to be launched in March 2027, containing these 12 JEPs.

- [**JEP 401 Value Objects**](/posts/jep-401-value-objects-preview/)   
The very release of Project Valhalla deliverables, focussing on value class, i.e. classes without identify.     


- **[JEP535 Shenandoha GC: Generation by Default](/posts/jep535-shenandoha-generational-by-default/)**   
The Shenandoha Garbage Collector now uses the generational approach already know from other GCs like G1.      


- **[JEP539 Strict Field initialization in the JVM](/posts/jep-539-strict-field-initialization-in-the-jvm-preview/)**   
Strictly-initialized fields must be initialized before they are read, offering stronger integrity guarantees.     


- **[JEP504 Simple JSON API](/posts/jep-540-simple-json-api)**   
Exactly what the title says, a simple JSON API.   


- **[JEP541 Deprecate the macOS/x64 Port for Removal](/posts/jep-541-deprecate-the-macos/x64-port-for-removal/)**   
Depricate the macOS Port so it can be removed in a future release.     


- **[JEP 542 PEM Encodings of Cryptographic Objects](/posts/jep-542-pem-encodings-of-cryptographic-objects/)**   
Another round of reviews for the PEM Encodings of Cryptographic Objects API. Nothing has changed from [the version in Java 27](/posts/java-27-jep-538-pem-encodings-of-cryptographic-objects-third-preview/).     


- **[JEP 543 Structured Concurrency](/posts/jep-543-structured-concurrency/)**   
The final preview of Structured Concurrency before it becomes a permantent feature.   


- **JEP 544 Ahead-of-Time Code Complication**   
Another feature of Project Leyden to speed up start-up times.   


- **JEP 545 Faster Starup and Warmup with ZGC**   
Changes to the ZGC garbage collector   


- **JEP 546 Adaptive Heap Sizing for ZGC**   
Changes to how the ZGC garbage collector handles heap sizing.   


- **JEP547 Lazy Constants (4th preview)**   
True JVM constants that have flexible initialization times, thus improving start up times    


- **JEP458 Vector API (13th incubation)**   
API for vector calculations, still in incubator.






