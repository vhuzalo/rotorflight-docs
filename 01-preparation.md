# Chapter 1 – Preparation

## 1.1 Mechanics
Hardware issues appear as noise to the controller and mislead PID tuning.
- Balanced main/tail blades; correct tracking.
- Smooth, slop-free links; smooth tail slider.
- Bearings without play/noise; straight shafts.
- Healthy gears and mesh; rigid frame.
**Warnings:** servos heating in light flight, audible buzz, vibration scaling with RPM.

## 1.2 Governor / RPM
Tune governor **before** PID. Unstable RPM creates false symptoms.
- Choose distinct headspeeds (e.g., 1900/2100/2300).
- Verify flat RPM in logs.

## 1.3 Preset & Profiles
- Start from RotorFlight presets (heli class).
- Keep **Profile A (Safe)** and **Profile B (Tuning)**.

## 1.4 Field & Discipline
- Open field, first flights at 2–3 m.
- One change at a time; log value, weather, RPM and feel.

---
**See also:** [Filtering](02-filtering.md) · [Chronological Procedure](08-procedure.md) · [Safety](07-safety.md)
