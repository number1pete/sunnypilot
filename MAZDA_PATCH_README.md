# Sunnypilot - Mazda Older Models Enabled (Comma 3/3X)

This branch enables **full steering support** for older Mazda models that are normally restricted to dashcam-only mode in stock sunnypilot.

---

## Which Mazdas Benefit Most?

These models were **previously blocked from steering** and now have full functionality:

| Model | Years | Status |
|-------|-------|--------|
| **Mazda CX-9** | 2016-2020 | **NOW ENABLED** |
| **Mazda CX-5** | 2017-2021 | **NOW ENABLED** |
| **Mazda 3** | 2017-2018 | **NOW ENABLED** |
| **Mazda 6** | 2017-2020 | **NOW ENABLED** |

Models that already had steering (also benefit from TJA improvements):
- Mazda CX-9 2021-2023
- Mazda CX-5 2022-2025

---

## Important: Steering Wheel Weights Required

**Gen1 Mazdas (2016-2021) have a steering lockout feature** that disables LKAS if no driver torque is detected for 5-30 seconds.

**You MUST use steering wheel weights** to provide constant light torque on the steering wheel. This keeps the car's lockout system from triggering and allows openpilot to maintain steering control.

Without weights, you will experience:
- Steering disengaging every 5-30 seconds
- "Hands on wheel" warnings
- Frustrating engage/disengage cycles

Popular options:
- Weighted steering wheel covers
- Magnetic fishing weights attached to the wheel
- Commercial products designed for this purpose

**The 2021+ CX-9 and 2022+ CX-5 do NOT have this lockout and do NOT require weights.**

---

## What's Changed

This branch includes improvements ported from [Jafaral's Mazda branches](https://github.com/Jafaral/openpilot):

### 1. Steering Enabled for All Mazdas
- Removed dashcam-only restriction
- All Gen1 Mazdas can now steer

### 2. Improved Lockout Detection
- Uses the actual `HANDS_OFF_5_SECONDS` CAN signal
- Proper model-specific handling
- Better engage/disengage behavior

### 3. Traffic Jam Assist (TJA) Support
- Communicates lateral assist state to the car
- Improved stop-and-go behavior
- Better instrument cluster feedback

### 4. Safety Parameter Added
- `STEER_ERROR_MAX = 350` for torque limiting

---

## Installation

### Option 1: Fresh Install via URL
On your Comma 3/3X, enter this URL during setup:
```
https://github.com/YOUR_USERNAME/sunnypilot/tree/mazda-older-models-enabled-comma-3
```

### Option 2: Switch Existing Install
SSH into your comma and run:
```bash
cd /data/openpilot
git remote add custom https://github.com/YOUR_USERNAME/sunnypilot.git
git fetch custom
git checkout custom/mazda-older-models-enabled-comma-3
sudo reboot
```

---

## Modified Files

All changes are in `opendbc_repo/opendbc/car/mazda/`:

| File | Changes |
|------|---------|
| `interface.py` | `dashcamOnly = False` for all models |
| `values.py` | Added `STEER_ERROR_MAX = 350` |
| `carstate.py` | `HANDS_OFF_5_SECONDS` signal + model-specific handling |
| `carcontroller.py` | Improved alert logic + TJA parameters |
| `mazdacan.py` | TJA state machine for stop-and-go |

---

## Technical Details

### Steering Lockout Behavior by Model

| Model | Lockout Timeout | Weights Needed? |
|-------|-----------------|-----------------|
| CX-9 2016-2020 | ~30 seconds | **YES** |
| CX-5 2017-2021 | 5-10 seconds | **YES** |
| Mazda 3 2017-2018 | 5-10 seconds | **YES** |
| Mazda 6 2017-2020 | 5-10 seconds | **YES** |
| CX-9 2021+ | None | No |
| CX-5 2022+ | None | No |

### TJA State Machine

The Traffic Jam Assist signals communicate openpilot's state to the car:
- `TJA = 2`: Lateral not active
- `TJA = 3`: Lateral active, not steering (standstill)
- `TJA = 4`: Lateral active, steering

---

## Credits

- **Jafaral (Jafar Al-Gharaibeh)** - Original Mazda port maintainer, author of the mazda-c3 and mazda-tja branches
- **Sunnypilot Team** - Base software
- **Comma.ai** - Openpilot and hardware

---

## Disclaimer

**Use at your own risk.** Always keep your hands on the wheel and maintain attention while driving. These modifications are not officially supported. Steering wheel weights are required for Gen1 Mazdas and you are responsible for ensuring your setup is safe.

---

## References

- [Jafaral's GitHub](https://github.com/Jafaral/openpilot)
- [Jafaral's Mazda Setup Guide](https://medium.com/@to.jafar/how-to-setup-openpilot-on-mazda-3eb54c62fdc5)
- [Sunnypilot](https://github.com/sunnypilot/sunnypilot)
- [Comma.ai](https://comma.ai)
