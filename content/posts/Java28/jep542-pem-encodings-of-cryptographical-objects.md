---
title: "JEP 542: PEM Encodings of Cryptographic Objects"
date: "2026-12-09"
draft: false
tags: ["Java", "Java 28", "JEP", "Security"]
series: ["Java 28"]
series_order: 70
cover:
   image: "/images/jep542-pem-encodings-of-cryptographical-objects.png"
   alt: "JEP 542: PEM Encodings of Cryptographic Objects"
description: "After three previews across JDK 25 to 27, Java's native PEM encoding and decoding API graduates to final status in JDK 28 without further changes."
---

When I wrote about [JEP 538 in the Java 27 series](/posts/java-27-jep-538-pem-encodings-of-cryptographic-objects-third-preview/), the PEM API had already reached that rare stage where the design was solid and the team was mostly sanding down rough edges. The only real question left was when OpenJDK would stop tweaking it and ship the final version.

In Java 28, **JEP 542** answers that question. After three preview rounds across JDK 25 (JEP 470), JDK 26 (JEP 524), and JDK 27 (JEP 538), the PEM API graduates to a permanent, standard feature in `java.security` without a single API change from the third preview. No `--enable-preview` flags, no BouncyCastle dependency for basic key handling, and no custom Base64 header-stripping utilities buried in a shared library.

## What is now permanent in `java.security`

For over two decades, Java gave you rich cryptographic types (`PublicKey`, `PrivateKey`, `X509Certificate`, `X509CRL`) alongside `java.util.Base64`, yet left you to bridge the gap to RFC 7468 PEM text yourself. JEP 542 locks in four core building blocks to close that gap permanently:

* **`BinaryEncodable`:** A sealed marker interface implemented by the standard cryptographic objects that carry binary encodings (`AsymmetricKey`, `KeyPair`, `X509Certificate`, `X509CRL`, `EncryptedPrivateKeyInfo`, `PKCS8EncodedKeySpec`, `X509EncodedKeySpec`, and `PEM`).
* **`PEMEncoder`:** An immutable, thread-safe encoder obtained via `PEMEncoder.of()`. It serializes any `BinaryEncodable` into PEM text as a `String` or ISO-8859-1 `byte[]`, and supports password-based private key encryption via `withEncryption(char[])`.
* **`PEMDecoder`:** An immutable, thread-safe decoder obtained via `PEMDecoder.of()`. It parses PEM text into the matching `BinaryEncodable` subtype, decrypts encrypted private keys via `withDecryption(char[])`, and lets you target a specific `java.security.Provider` via `withFactoriesOf(Provider)`.
* **`PEM` and `CryptoException`:** `PEM` acts as a general container for unrecognized PEM types (like PKCS#10 certificate signing requests) or leading metadata before the `-----BEGIN` header, while `CryptoException` gives you an unchecked runtime exception for unrecoverable cryptographic failures.

## Putting the final API to work

Because JEP 542 is final in JDK 28, you can compile and run standard PEM round-trips straight out of the box. Here is a complete, runnable example generating an elliptic curve key pair, exporting both an unencrypted public key and a password-protected private key, and reading them back:
> The example is downloadable from my [Java 28 repo on Github](https://github.com/RonVeen/Java-28)
```java
import java.security.BinaryEncodable;
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.PEM;
import java.security.PEMDecoder;
import java.security.PEMEncoder;
import java.security.cert.X509Certificate;
import java.security.interfaces.ECPrivateKey;
import java.security.interfaces.ECPublicKey;
import java.security.spec.ECGenParameterSpec;
import javax.crypto.EncryptedPrivateKeyInfo;

public class PemFinalDemo {

    public static void main(String[] args) throws Exception {
        // 1. Generate a standard EC key pair
        KeyPairGenerator kpg = KeyPairGenerator.getInstance("EC");
        kpg.initialize(new ECGenParameterSpec("secp256r1"));
        KeyPair keyPair = kpg.generateKeyPair();

        char[] passphrase = "changeit-in-production".toCharArray();

        // 2. Encode public key and encrypted private key to PEM strings
        PEMEncoder encoder = PEMEncoder.of();
        String publicPem = encoder.encodeToString(keyPair.getPublic());
        String encryptedPrivatePem = encoder.withEncryption(passphrase)
                                            .encodeToString(keyPair.getPrivate());

        System.out.println(publicPem);
        System.out.println(encryptedPrivatePem);

        // 3. Decode directly when you already know the target type
        PEMDecoder decoder = PEMDecoder.of();
        ECPublicKey restoredPublic = decoder.decode(publicPem, ECPublicKey.class);
        ECPrivateKey restoredPrivate = decoder.withDecryption(passphrase)
                                              .decode(encryptedPrivatePem, ECPrivateKey.class);

        System.out.println("Restored algorithm: " + restoredPublic.getAlgorithm()
                + " / private format: " + restoredPrivate.getFormat());

        // 4. Or use pattern matching when inspecting unknown PEM payloads
        BinaryEncodable unknown = decoder.decode(encryptedPrivatePem);
        String summary = switch (unknown) {
            case ECPublicKey pub -> "Unencrypted EC public key";
            case ECPrivateKey priv -> "Unencrypted EC private key";
            case EncryptedPrivateKeyInfo epki -> "Encrypted private key (" + epki.getAlgName() + ")";
            case X509Certificate cert -> "X.509 cert: " + cert.getSubjectX500Principal();
            case PEM raw -> "Unmapped PEM type: " + raw.type();
            default -> "Other binary-encodable object";
        };

        System.out.println("Inspection result: " + summary);
    }
}
```

## Two subtle details worth remembering in production

Even though the API is small, two design decisions in JEP 542 will save you from surprises when you wire this into real services:

1. **You still need a `default` branch when switching on `BinaryEncodable`:** Even though `BinaryEncodable` is a sealed interface, the JDK intentionally includes a non-public permitted implementation class in the hierarchy. That forces every `switch` expression over a decoded `BinaryEncodable` to include a `default` (or `case BinaryEncodable`) arm, guaranteeing that existing compiled code will not break with an unexpected `MatchException` if future JDK releases add support for new cryptographic types.
2. **Decoding an encrypted key without a password does not fail:** If you pass an encrypted private key to `PEMDecoder.of().decode(pem)` without calling `.withDecryption(password)`, the decoder does not throw an exception. Instead, it hands you back an `EncryptedPrivateKeyInfo` instance, which you can inspect or decrypt later using its new `.getKey(password)` or `.getKeyPair(password)` methods.

## The bottom line

With JEP 542 finalized in Java 28, one of the oldest missing pieces in the JDK's security toolbox is officially solved. If you still have custom regexes stripping `-----BEGIN PRIVATE KEY-----` headers in your repositories, JDK 28 is your excuse to delete them for good.
