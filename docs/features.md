# AuthentID — Features

A detailed look at what the platform does. (Marketing documentation — no
implementation details.)

## Chip-Sourced Reference Photo

The photo AuthentID matches against is read directly from the electronic ID
card's secure chip — not the printed image on the card surface. The printed
surface can be reprinted or altered; the chip image is protected by digital
signatures and is far harder to tamper with.

## Passive Authentication

Before any data from the chip is trusted, AuthentID verifies it was digitally
signed by a legitimate national document-signing authority. The signature
chain is validated against a store of trusted country signing certificates
and revocation lists.

## Chip & Active Authentication

A genuine chip can prove it is genuine. AuthentID runs cryptographic
challenge-response checks (Chip Authentication and Active Authentication) that
confirm the chip is the original silicon issued with the document — not a
copied or emulated clone.

## Secure Messaging

All communication with the chip happens over an encrypted, integrity-protected
channel. Session keys are derived per session, so the exchange cannot be
trivially intercepted or replayed.

## Live Face Matching

A deep-learning detector finds faces in the live camera feed in real time. Each
detected face is encoded into a 128-dimension representation and compared to
the trusted chip photo using a distance metric.

## Confidence Scoring

Every comparison produces a similarity score, not just a binary result. An
operator can see how strong a match is and apply their own threshold for
borderline cases.

## Document Integrity & Expiry Checks

AuthentID cross-checks the document's data groups for consistency and flags
documents whose machine-readable zone shows an expired validity date.

## Standards-Based Foundation

The document layer is built around the ICAO 9303 eMRTD specification — the
international standard behind e-passports and modern electronic ID cards — so
the approach is interoperable across compliant documents.
