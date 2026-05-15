# AuthentID — Verification Flow

A high-level view of how a verification runs. (Marketing documentation — no
implementation details.)

```mermaid
flowchart TD
    subgraph Document
        A[Electronic ID card in reader]
        B[Open encrypted secure channel<br/>BAC session keys]
        C[Read data files<br/>MRZ - facial image - security objects]
    end

    subgraph Trust checks
        D[Passive Authentication<br/>data signed by trusted authority]
        E[Chip / Active Authentication<br/>chip is genuine, not cloned]
        F[Document integrity & expiry checks]
    end

    subgraph Biometrics
        G[Live camera feed]
        H[Face detection]
        I[128-dimension face encoding]
    end

    A --> B --> C --> D --> E --> F
    F --> J[Trusted reference photo<br/>released from chip]
    G --> H --> I
    J --> K[Compare faces - euclidean distance]
    I --> K
    K --> L[Result: match / no-match<br/>with confidence score]
```

## Stages

1. **Document** — the card is read over an encrypted secure-messaging channel;
   the machine-readable zone, facial image, and security objects are
   retrieved.
2. **Trust checks** — the chip's data is verified as authority-signed (Passive
   Authentication), the chip is verified as genuine (Chip / Active
   Authentication), and the document is checked for integrity and expiry.
3. **Biometrics** — faces in the live camera feed are detected and encoded.
4. **Decision** — only after the trust checks pass is the chip photo used; it
   is compared to the live face and a match result with a confidence score is
   produced.

The key principle: **the reference photo is released only after the document
proves itself.**
