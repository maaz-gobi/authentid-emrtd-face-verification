# AuthentID — Frequently Asked Questions

## General

**What is AuthentID?**
A chip-level identity-verification system. It reads the cardholder's authentic
facial image from an electronic ID card's secure chip, cryptographically
verifies that chip and its data are genuine, and matches the photo against a
live camera feed.

**Who builds it?**
Advenno — a full-stack brand-building studio. See [advenno.com](https://advenno.com).

## Documents & Standards

**What documents does it support?**
Electronic ID cards and travel documents that implement the ICAO 9303 eMRTD
chip applet — the same chip standard used by modern e-passports.

**What is the eMRTD chip?**
eMRTD stands for "electronic Machine Readable Travel Document." It is the
contactless/contact chip embedded in modern passports and eID cards that
stores the holder's data and facial image, protected by digital signatures.

**Does the card surface or the chip get checked?**
The chip. The printed photo on a card can be tampered with; AuthentID uses the
photo stored inside the chip instead.

## Security

**How does it know the chip data is real?**
Through Passive Authentication — it verifies the data on the chip was digitally
signed by a legitimate national document-signing authority, validated against
a store of trusted certificates.

**How does it know the chip itself is not cloned?**
Through Chip Authentication and Active Authentication — cryptographic
challenge-response checks that prove the chip is the genuine original.

**Is the communication with the chip protected?**
Yes. After deriving session keys, all communication runs over an encrypted,
integrity-protected secure-messaging channel.

**Does it work offline?**
The core verification runs locally against a bundled store of trusted signing
certificates and revocation lists.

## Face Matching

**What face-recognition technology is used?**
A deep-learning face detector locates faces in the camera feed, and a
128-dimension deep-metric model encodes each face for comparison.

**How is a match decided?**
The system measures the distance between the live face encoding and the chip
photo encoding. A closer distance means a higher confidence score.

**What does the confidence score represent?**
The similarity between the live face and the trusted chip photo, shown so an
operator can see *how* strong a match is — not just yes or no.

## Commercial

**Is this open source?**
No. This repository is a marketing showcase. The product is proprietary — see
the LICENSE file.

**How do I get a demo or licensing details?**
Use the contact details in the main [README](../README.md).
