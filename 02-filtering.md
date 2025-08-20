# Chapter 2 – Filtering

Filter first; PID later. Filtering improves the **signal** PID sees.

## 2.1 Low-Pass Filters (LPF1/LPF2)
- **More filtering (lower Hz):** cooler servos, less noise; slower response.
- **Less filtering (higher Hz):** sharper response; risk of buzz/heating.
**Interaction with D:** D hears noise; higher D often needs well-placed LPF.

## 2.2 RPM Filter & Harmonics
- RPM filter **always on** at fundamental.
- Enable harmonics only if needed — each notch adds latency.

## 2.3 Fixed Notch
For persistent mechanical lines (gears, etc.). Prefer narrow and centered bands.

## 2.4 “Filter OK” Signals
Cool servos after 1–2 min, no audible/visible buzz, smooth response without excessive lag.

---
**See also:** [PID Gains](03-pid.md) · [Advanced Features](05-advanced.md) · [Symptom Diagnosis](09-diagnosis.md)
