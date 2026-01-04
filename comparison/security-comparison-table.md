# Security Comparison of Chat Applications

This table summarizes key security and privacy characteristics of modern chat applications,
based on architectural design, identity models, and documented encryption mechanisms.
The comparison includes both centralized and decentralized platforms analyzed in this study.

## Centralized Chat Applications

| Application       | Architecture | Identity Required        | End-to-End Encryption | Metadata Exposure | Message Storage |
|-------------------|--------------|--------------------------|-----------------------|-------------------|-----------------|
| Signal            | Centralized  | Phone Number             | Yes (Signal Protocol) | Minimal           | Optional (Backups) |
| WhatsApp          | Centralized  | Phone Number             | Yes (Signal Protocol) | Yes               | Optional (CloudBackups) |
| Wire              | Centralized  | Email / Username         | Yes (Modified Signal) | Minimal           | Optional |
| Google Messages   | Centralized  | Phone Number             | Yes (RCS only)        | Yes               | Yes (SMS/RCS) |
| Threema           | Centralized  | Optional (Threema ID)    | Yes (NaCl)            | Minimal           | No |
| Confide           | Centralized  | Email / Phone            | Yes (Custom E2E)      | Unclear           | No |

---

## Decentralized Chat Applications

| Application | Architecture   | Identity Required | End-to-End Encryption | Metadata Exposure | Message Storage |
|------------|----------------|-------------------|-----------------------|-------------------|-----------------|
| Jami       | Decentralized  | No                | Yes (P2P E2E)         | None              | No |
| Status     | Decentralized  | No                | Yes (Waku / Whisper)  | None              | Encrypted |
| Session    | Decentralized  | No                | Yes (Onion Routing)   | None              | Encrypted |
| Briar      | Decentralized  | No                | Yes (Local + Tor)     | None              | Local Only |
| Matrix     | Decentralized  | Optional          | Optional (Olm/Megolm) | Yes               | Server-Based |
| Tox        | Decentralized  | No                | Yes (NaCl, P2P)       | None              | No |

---

### Notes
- Metadata exposure refers to information such as contact relationships, timestamps, or routing data.
- “Optional” encryption indicates that end-to-end encryption depends on configuration or client behavior.
- This comparison focuses on security and privacy properties, not performance or user experience.
