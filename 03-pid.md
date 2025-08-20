# Chapter 3 – PID Gains

## 3.1 P – Proportional (stiffness)
- **Too low:** mushy, follows late.
- **Too high:** fast constant oscillation (no stick input).
**Method:** raise to first oscillation; back off ~10%.

## 3.2 I – Integral (attitude holding)
- **Too low:** won’t hold in wind; tail bounces after pirouettes.
- **Too high:** rubbery feel; slow to return to center.
**Test:** wind hover and fast pirouettes.

## 3.3 D – Derivative (overshoot braking)
- **Too low:** overshoot at stops.
- **Too high:** short tremor at stop; servo heat.
**Interactions:** LPF1↔D; P↔D raised together to sweet spot.

---
**See also:** [Filtering](02-filtering.md) · [Feedforward & Boost](04-feedforward-boost.md) · [Final Validation](06-validation.md)
