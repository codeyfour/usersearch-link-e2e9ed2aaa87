---
title: Can you trust Signal because it's open source?
description: Why being able to read Signal's code isn't enough on its own, and how Signal, WhatsApp and Telegram compare.
tags:
  - security
  - privacy
  - cryptography
  - encryption
  - messaging
---

# Can you trust Signal because it's open source?

No. Being able to read the code is a real advantage, but on its own it doesn't stop Signal being subverted. What actually protects you is the design, plus a few specific checks that link the published code to what runs on your phone.

## What open code doesn't guarantee

- **The binary may not match the source.** You run what the App Store or Play Store delivers, not what's on GitHub. Signal's Android builds are reproducible, so you can compile the source yourself and check it byte-for-byte against the APK. That only helps if somebody actually does it, and for the specific build you installed. iOS is harder, because Apple encrypts and re-signs apps, so reproducing the build isn't really practical there.
- **Updates can be targeted.** A tampered update could go to one person rather than everyone, and the public would never see it. Reproducible builds only catch this if the targeted person checks their own copy.
- **You can't see what the server runs.** The server code is published, but nothing proves it's what runs in production. Signal also stopped publishing server code for about a year around 2020–21. This matters less than you'd expect, because end-to-end encryption means the server shouldn't need to be trusted with message content. That design, not the published code, is the real protection.
- **"Many eyes" is a weak guarantee.** Heartbleed sat in OpenSSL, which is open source and very widely used, for about two years. Code being visible doesn't mean anyone competent has read the right part of it. The real assurance comes from formal analysis of the Signal Protocol and professional audits, not from the fact that the code is public.
- **Dependencies and toolchains.** Signal pulls in libraries, build tools and compilers. Ken Thompson's [Reflections on Trusting Trust](https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf) is the classic argument here: if the compiler is compromised, auditing the source tells you nothing.
- **The endpoint.** This is the biggest one in practice. Spyware like Pegasus doesn't break Signal's encryption. It compromises the phone and reads messages before they're encrypted or after they're decrypted. Your OS, your keyboard app and anything else with screen or accessibility access sit outside Signal's protection.
- **Key substitution.** If the server handed you an attacker's key, the encryption would still work perfectly, just to the wrong person. You only rule that out by comparing safety numbers in person or over a channel you trust, and most people never do.
- **Metadata.** Signal is good at keeping metadata to a minimum (sealed sender, contact discovery inside secure enclaves), but you can't confirm those protections from the source alone. The secure-enclave part relies on remote attestation, which means trusting Intel's hardware.

## What open code does give you

It makes subversion riskier and easier to detect. A backdoor in the published code could be found by anyone, and the reproducible Android builds mean a bad binary sent to everyone would probably get caught. That's a much stronger position than a closed app where you just have to take the vendor's word for it.

Open source is necessary but not sufficient. Confidence in Signal rests on several things together: a protocol that has been formally analysed, an end-to-end design so the server doesn't need trusting, reproducible builds (on Android), checking safety numbers, and a phone that hasn't been compromised. If any one of those fails, being able to read the code doesn't save you.

## Compared with WhatsApp and Telegram

They're three different trust models, and neither alternative fails mainly because of whether its code is open.

### WhatsApp: strong encryption, but you have to trust Meta

- **Encryption:** content is end-to-end encrypted by default in every chat, using the Signal Protocol. The cryptography itself is as good as Signal's.
- **Closed source:** you can't read the client code or reproduce the build, so you're trusting Meta's word plus whatever outside researchers find by reverse-engineering the app.
- **Key transparency:** Meta keeps a public, append-only log of every user's encryption keys that clients can check against, and [Cloudflare audits it](https://blog.cloudflare.com/key-transparency/) independently. That deals with key substitution better than relying on people to compare safety numbers by hand, although the check in the app still has to be started manually.
- **Metadata:** the real weakness. WhatsApp collects metadata by default: who you talk to, when, and how often. Signal deliberately collects almost none.
- **Backups:** cloud backups are only end-to-end encrypted if you turn that on. If you don't, your messages sit in iCloud or Google Drive in a form the provider can read.

### Telegram: open clients, but mostly not end-to-end encrypted

- **Encryption:** ordinary chats are not end-to-end encrypted. They're encrypted on the way to Telegram's servers, where Telegram can read them. Only Secret Chats are end-to-end, and you have to start one by hand for each conversation.
- **Groups:** group chats and channels can't be end-to-end encrypted at all.
- **Code:** the client apps are open source and Telegram claims reproducible builds, but the server is closed. Since ordinary chats are readable on the server, the code you can't see is exactly where your messages live.
- **Protocol:** it uses its own protocol, MTProto, rather than a well-studied standard. Cryptographers have long been uneasy about that, and the earlier version had real academic attacks published against it.
- **Legal pressure:** since Durov's arrest in France in 2024, Telegram has said it will hand IP addresses and phone numbers to authorities when it receives valid legal requests.

### Side by side

The order is Signal, then WhatsApp, then Telegram, and the reasons cut against the "open source equals safe" idea.

- **WhatsApp vs Telegram:** WhatsApp is closed source but its encryption is better in practice. Telegram's open clients don't help much when most messages aren't end-to-end encrypted. Strong end-to-end encryption that's on by default matters more than whether you can read the code.
- **Signal vs WhatsApp:** Signal wins less on encryption and more on two things: it collects very little metadata, and anyone can check that the app matches the published code. You're not relying on a business whose model is built on data.
- **What none of them protect against:** all three fail the same way if your phone is compromised, and that's the most common real-world attack.

For content privacy, Signal and WhatsApp are close. For who-talks-to-whom privacy, and for not having to trust a company, Signal is well ahead. Telegram is better thought of as a cloud messaging platform than a secure messenger, unless you use Secret Chats every time.

## See also

- [Cryptography](crypto.md)
- [WhatsApp key transparency](https://engineering.fb.com/2023/04/13/security/whatsapp-key-transparency/)
- [Signal reproducible builds](https://github.com/signalapp/Signal-Android/tree/main/reproducible-builds)
