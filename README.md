# Sunnypilot - Mazda Older Models Enabled (Comma 3/3X)

[![Donate](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://www.paypal.com/donate?token=ubAD4dCjM1llqsrk_MR7SrP78LA0GfSSGVuK0foctabN0tDg1_BSr_7QZb97pcwo0N4T0ESO16SpSm5X)

This branch enables **full steering support** for older Mazda models that are normally restricted to dashcam-only mode in stock sunnypilot.

Based on [sunnypilot](https://github.com/sunnypilot/sunnypilot) with Mazda improvements ported from [Jafaral's openpilot branches](https://github.com/Jafaral/openpilot).

---

## Which Mazdas Benefit Most?

These models were **previously blocked from steering** and now have full openpilot functionality:

| Model | Years | Status |
|-------|-------|--------|
| **Mazda CX-9** | 2016-2020 | **NOW ENABLED** |
| **Mazda CX-5** | 2017-2021 | **NOW ENABLED** |
| **Mazda 3** | 2017-2018 | **NOW ENABLED** |
| **Mazda 6** | 2017-2020 | **NOW ENABLED** |

Models that already worked (also benefit from TJA improvements):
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

### Lockout Timing by Model

| Model | Lockout Timeout | Weights Needed? |
|-------|-----------------|-----------------|
| CX-9 2016-2020 | ~30 seconds | **YES** |
| CX-5 2017-2021 | 5-10 seconds | **YES** |
| Mazda 3 2017-2018 | 5-10 seconds | **YES** |
| Mazda 6 2017-2020 | 5-10 seconds | **YES** |
| CX-9 2021+ | None | No |
| CX-5 2022+ | None | No |

---

## Installation

### Fresh Install on Comma 3/3X

1. Power on your Comma device
2. When prompted for software, select **Custom Software**
3. Enter one of these URLs:

**Option A - Shane's Fork Installer (Recommended):**
```
https://smiskol.com/fork/number1pete/mazda-older-models-enabled-comma-3
```

**Option B - Comma's Installer:**
```
https://installer.comma.ai/number1pete/mazda-older-models-enabled-comma-3
```

Both URLs work with Comma 3/3X and will clone this branch automatically.

### Switch Existing Sunnypilot Install

SSH into your Comma and run:
```bash
cd /data/openpilot
git remote add custom https://github.com/number1pete/sunnypilot.git
git fetch custom
git checkout custom/mazda-older-models-enabled-comma-3
sudo reboot
```

### Clean Install via SSH
```bash
cd /data
rm -rf openpilot
git clone -b mazda-older-models-enabled-comma-3 https://github.com/number1pete/sunnypilot.git openpilot
sudo reboot
```

---

## What's Changed from Stock Sunnypilot

### 1. Steering Enabled for All Mazdas
- Removed dashcam-only restriction for older models
- All Gen1 Mazdas can now use openpilot steering

### 2. Improved Lockout Detection
- Uses the actual `HANDS_OFF_5_SECONDS` CAN signal from the car
- Proper model-specific handling (2021+ models have no lockout)
- Much better engage/disengage behavior

### 3. Traffic Jam Assist (TJA) Support
- Communicates lateral assist state to the car's instrument cluster
- Improved stop-and-go behavior in traffic
- Better visual feedback on dash

### 4. Safety Parameter Added
- `STEER_ERROR_MAX = 350` for proper torque limiting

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

## Support This Project

If this branch helped you get openpilot working on your Mazda, consider buying me a coffee!

[![Donate](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://www.paypal.com/donate?token=ubAD4dCjM1llqsrk_MR7SrP78LA0GfSSGVuK0foctabN0tDg1_BSr_7QZb97pcwo0N4T0ESO16SpSm5X)

[**Click Here to Donate via PayPal**](https://www.paypal.com/donate?token=ubAD4dCjM1llqsrk_MR7SrP78LA0GfSSGVuK0foctabN0tDg1_BSr_7QZb97pcwo0N4T0ESO16SpSm5X)

---

## Credits

- **[Jafaral (Jafar Al-Gharaibeh)](https://github.com/Jafaral)** - Original Mazda port maintainer, author of the mazda-c3 and mazda-tja improvements
- **[Sunnypilot Team](https://github.com/sunnypilot/sunnypilot)** - Base software
- **[Comma.ai](https://comma.ai)** - Openpilot and hardware

---

## Tested On

- **2019 Mazda CX-9** with **Comma 3X** - Working great!

If you test on another Mazda model, let us know!

---

## Troubleshooting

### Car shows "dashcam mode" or no steering
- Make sure you installed from this branch, not stock sunnypilot
- Check that the car is recognized as a Mazda in settings

### Steering keeps disengaging
- **You need steering wheel weights!** Gen1 Mazdas have lockout protection
- The car disables steering assist if it doesn't feel driver input

### "Hands on wheel" warning won't stop
- Adjust your steering wheel weights for more consistent torque
- Make sure weights aren't slipping

### Car not recognized
- Your Mazda should be automatically fingerprinted
- If not, you may need to add your car's firmware to fingerprints.py

---

## References

- [Jafaral's Mazda Setup Guide](https://medium.com/@to.jafar/how-to-setup-openpilot-on-mazda-3eb54c62fdc5)
- [Comma Mazda Wiki](https://github.com/commaai/openpilot/wiki/Mazda)
- [Sunnypilot Discord](https://discord.gg/sunnypilot)
- [Sunnypilot Community Forum](https://community.sunnypilot.ai/)

---

## Disclaimer

**Use at your own risk.** Always keep your hands on the wheel and maintain attention while driving. These modifications are not officially supported by comma.ai or sunnypilot. Steering wheel weights are required for Gen1 Mazdas and you are responsible for ensuring your setup is safe and legal in your jurisdiction.

---

## Licensing

This branch is released under the MIT license, inheriting from openpilot and sunnypilot.

Any user of this software shall indemnify and hold harmless Comma.ai, Inc. and its directors, officers, employees, agents, stockholders, affiliates, subcontractors and customers from and against all allegations, claims, actions, suits, demands, damages, liabilities, obligations, losses, settlements, judgments, costs and expenses (including without limitation attorneys' fees and costs) which arise out of, relate to or result from any use of this software by user.

**THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT. YOU ARE RESPONSIBLE FOR COMPLYING WITH LOCAL LAWS AND REGULATIONS. NO WARRANTY EXPRESSED OR IMPLIED.**
