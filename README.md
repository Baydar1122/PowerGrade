# PowerGrade

**Software lies. Physics doesn't.**

PowerGrade is one box that tests a complete solar system — panel I-V curve plus battery EIS fingerprint — and issues a QR System Passport, protecting solar buyers from fraud.

- Panels labelled 580W that deliver much less
- "New" batteries that are used cells with reset counters

## Live app

https://powergrade-app.ai.studio/

## How it works

- **Panel side:** sweeps the I-V curve to estimate true watts, degradation and hidden faults
- **Battery side:** ESP32-S3 with AD9833 signal generation, Howland current source and INA226 measurement for an impedance / EIS health fingerprint
- **Output:** one QR System Passport — real watts, battery health, grade and fair price

## Team

DevTech Labs — Baidar Bakht (Zyphr Labs), Muhammad Hamza, Hisham and Hannan.
Built for GDG DevFest IST and the Hult Prize.

## Status

Working prototype: battery module wired and field-tested with a solar panel at IST.
