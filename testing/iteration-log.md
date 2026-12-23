# Iteration Log

This log records what changed in each version, what happened when I tested it and what I fixed next. For the final results and design review, see the [README](../README.md).

## Common Setup

These details were the same for every case version unless noted.

| Item | Details |
|---|---|
| Motor | 7 x 25 mm DC coreless vibration motor, 1 to 6 V range |
| Power | 3 x AAA batteries in series (4.5 V nominal) |
| Material | PLA |
| Brush attachment | Semi-circular clip around the lower midpoint of the brush |

Each case has three printed parts:

- **Main body:** holds the toothbrush, batteries, motor and link bar, with a hinged hatch for inserting the brush
- **Back lid:** gives access to the batteries, switch and motor
- **Link bar:** connects the motor to the toothbrush

---

## Initial Mechanism Test

**Date:** March 22, 2026

**Purpose:** Check whether the motor could vibrate the brush head through a link bar before designing a case.

**Setup differences:** 5 V supply, no case, and the clip was at the midpoint of the brush.

**Observations**
- The brush head vibrated well, similar to a cheap sonic toothbrush.
- Vibration spread through the whole brush.

**Problems identified**
- Energy was lost because the whole brush vibrated. Enough still reached the brush head, so I moved on to the case.

---

## Version 1

**Date:** March 28, 2026

**Purpose:** Check that all parts and components fit in a first full case.

**Observations**
- The back lid did not attach firmly, and its clips broke because they were too thin.
- The top of the main body was difficult to print without supports.
- The switch and link bar were too close and interfered with each other.
- The link bar was too tight to install.
- The positive battery contact kept slipping out of position.
- The hatch was hard to open and close.
- The batteries were difficult to insert because there was too much material in the back.
- The brush hole was too tight.

**Next steps**
- Redesign the lid clips for more strength and clearance.
- Add a support structure for the top of the main body.
- Make the case larger so parts do not interfere.
- Widen the battery contact and brush hole.
- Redesign the hatch and remove extra material behind the batteries.

---

## Version 2

**Date:** March 30, 2026

| Change from Version 1 | Reason |
|---|---|
| Redesigned lid clips | The previous clips were weak and broke easily |
| Larger case | Components needed more room |
| Redesigned back lid | Easier link bar installation and access to components |
| Wider positive battery contact | More consistent connection |
| Redesigned hatch | Less effort to open |
| Wider brush hole | The brush was too tight |
| Material removed from the back lid | The batteries did not fit |

**Observations**
- The lid clips broke again.
- The hatch clip was still too hard to open.
- The link bar was still too tight.
- The positive battery contact was difficult to remove.

**Next steps**
- Strengthen the back lid and give the clips more clearance.
- Add clearance to the hatch clip and link bar.
- Smooth the edge of the battery contact.

---

## Version 3

**Date:** April 4, 2026

| Change from Version 2 | Reason |
|---|---|
| Thicker back lid | More strength |
| More hatch clearance | Easier to open after printing |
| More space for the link bar | It did not fit |
| Fillet on the positive battery contact | Easier to remove |

**Observations**
- The link bar could not be installed. There was room in its final position, but the surrounding walls blocked it from getting there.
- The main body vibrated noticeably.

**Next steps**
- Shorten the walls around the link bar.
- Reduce the contact area between the link bar and main body.

---

## Version 4 (Final)

**Date:** April 6, 2026

| Change from Version 3 | Reason |
|---|---|
| Shorter walls around the link bar | Allow the link bar to be installed |
| Small pillars under the link bar | Reduce contact with the main body |

**Observations**
- All parts fit in their intended positions.
- The brush head vibrated well.
- The mechanism was noisy, and the case still vibrated.
- The switch touched the motor and dampened it.
- The brush turned while brushing.
- The case was uncomfortable to hold when brushing the top teeth.

**Outcome:** Version 4 met the main goal, so I kept it as the final version. The remaining problems are covered in the [Design Review](../README.md#design-review).

---

## Version 4 Performance Test

**Date:** December 23, 2026

**Purpose:** Measure the vibration frequency and motor current of the final version.

**Method**
- Frequency: recorded the sound of the running converter with the phyphox Audio Spectrum tool and noted the peak frequency. Repeated three times.
- Current: measured the current drawn by the motor with a multimeter.

**Results**

| Trial | Frequency (Hz) | Speed (RPM) |
|---|---|---|
| 1 | 304 | 18,240 |
| 2 | 292 | 17,520 |
| 3 | 287 | 17,220 |
| **Average** | **294** | **17,660** |

| Measurement | Value |
|---|---|
| Standard deviation | 8.7 Hz (about 520 RPM) |
| Motor current | 30 mA |

**Conclusion**
- The average speed of 17,660 RPM is within the 8,000 to 20,000 RPM target.
- The current is below the motor's 70 mA maximum rated current.
- The frequency dropped slightly in each trial. Recording battery voltage and running more trials would help find the cause.
