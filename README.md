# Electric Toothbrush Converter

**By:** Teerth Patel, Engineering student, University of Saskatchewan
**Tools:** Onshape (CAD and drawings), 3D printing in PLA, phyphox (vibration testing), multimeter, Soldering iron and Hot glue gun (Simple wire connections)

A 3D-printed, battery-powered handle that turns a standard manual toothbrush into a vibrating electric one. I designed, printed and assembled four versions, then measured the final one.

<img src="ETC%20Media/ETC%20%28Final%20with%20everything%29.jpeg" alt="Final converter with a manual toothbrush installed" width="420">

**Final version (Version 4) results**

| Measurement | Result |
|---|---|
| Average vibration frequency | 294 Hz (about 17,660 RPM) |
| Target range | 8,000 to 20,000 RPM, **met** |
| Motor current | 30 mA |
| Power source | 3 x AAA (4.5 V nominal) |
| Case size | About 42 x 27 x 105 mm |

The brush head vibrates well, but the design has clear weaknesses in noise, vibration isolation and grip comfort. These are covered in the [Design Review](#design-review).

## Demo

Version 4 switching on, running and switching off. The sound was amplified so the motor can be heard.


https://github.com/user-attachments/assets/60412f55-5d1f-4ce2-b221-8d5423d492f4



## Contents

- [Problem Statement](#problem-statement)
- [Requirements and Results](#requirements-and-results)
- [Concept Selection](#concept-selection)
- [Design](#design)
- [Testing](#testing)
- [Iterations](#iterations)
- [Design Review](#design-review)
- [Lessons Learned](#lessons-learned)
- [Photos](#photos)
- [Repository Structure](#repository-structure)

## Problem Statement

Commercial electric toothbrushes are often expensive and use proprietary brush heads. This project investigated whether a removable handle could convert a standard manual toothbrush into a high-frequency vibrating one using a small DC motor.

The main challenge was transferring vibration from the motor to the brush head without losing it to the case and the user's hand.

## Requirements and Results

| Requirement | Target | Version 4 result | Status |
|---|---|---|---|
| Vibration speed | 8,000 to 20,000 RPM | 17,660 RPM average | Met |
| Power source | 3 x AAA in series | 3 x AAA, replaceable | Met |
| Handheld size | Compact and comfortable | Fits in one hand, but uncomfortable when brushing the top teeth | Partly met |
| Brush compatibility | Replaceable manual toothbrush | Holds the test brush, but the brush can turn. Other brushes were not tested | Partly met |
| Vibration level | Safe and comfortable | Not measured. By feel, similar to Philips Sonicare 4100. Safety was not tested | Partly met |

## Concept Selection

I considered two ways to move the brush:

| Concept | How it works | Advantages | Disadvantages |
|---|---|---|---|
| **Vibration motor (selected)** | An off-centre mass on the motor shaft creates vibration | Few moving parts, compact, easy to prototype | Vibration spreads in every direction, including into the case |
| Crank-driven oscillation | A crank converts motor rotation into a back-and-forth motion | Controlled brush movement | More parts, tighter tolerances, more wear |

I chose the vibration motor because it was simpler, smaller and had fewer ways to fail. That suited an early prototype where the main goal was to produce noticeable vibration at the brush head.

## Design

### How it works

The vibration motor presses into one end of a printed link bar, and the toothbrush clips into the other end. When the motor runs, the link bar carries the vibration to the brush.

<img src="ETC%20Media/ETC%20%28Simple%20vibration%20mechanism%29.jpeg" alt="Toothbrush and motor joined by the link bar" width="420">

### Printed parts

| Part | Purpose |
|---|---|
| Main body | Holds the brush, batteries, motor and link bar. A hinged hatch opens to insert the brush |
| Back lid | Gives access to the batteries, motor and wiring, and holds the switch |
| Link bar | Connects the motor to the toothbrush. See the [dimensioned link bar drawing](Drawings/ETC-V4-01%20Link%20Bar.pdf). |


All parts were printed in PLA. The motor is held by a press fit.

### Electronics

| Component | Details |
|---|---|
| Motor | 7 x 25 mm DC coreless vibration motor, rated 3 V (1 to 6 V range), 16,000 ± 2,000 RPM, 70 mA maximum rated current |
| Batteries | 3 x AAA in series, 4.5 V nominal |
| Switch | Slide switch in series with the motor |

<img src="Electrical%20Diagram/ETC%20%28Electrical%20Diagram%29.png" alt="Circuit diagram with batteries, switch and motor in series" width="300">

The motor runs directly from the batteries through the switch. The supply is above the motor's 3 V rating but within its 1 to 6 V operating range. Small metal contacts inside the main body connect to the battery terminals, so the batteries can be replaced.

## Testing

### Vibration frequency

I recorded the sound of the running converter with a phone and used the Audio Spectrum tool in the [phyphox](https://phyphox.org/) app to find the strongest frequency. An off-centre mass produces one vibration cycle per motor turn, so frequency converts directly to motor speed:


RPM = 60 * frequency (Hz)

| Trial | Frequency (Hz) | Speed (RPM) |
|---|---|---|
| 1 | 304 | 18,240 |
| 2 | 292 | 17,520 |
| 3 | 287 | 17,220 |
| **Average** | **294** | **17,660** |

The sample standard deviation was 8.7 Hz, or about 520 RPM. All three trials were inside the target range.

The frequency dropped in each trial. Falling battery voltage or motor warm-up could explain this, but three trials are not enough to confirm a cause.

### Current and battery life

The motor drew **30 mA**, which is below its 70 mA maximum rated current. Using the nominal battery voltage, the power is:

P = VI = 4.5 V * 0.030 A = 0.135 W

Assuming a typical alkaline AAA capacity of 1,000 mAh, the estimated run time is:

t = 1000 mAh / 30 mA ≈ 33 hours

That is over a year of brushing at four minutes per day. This is a calculated estimate, not a tested result, and real run time would likely be shorter as the battery voltage drops.

### Test limitations

- Frequency came from sound, so it shows motor speed but not how strongly the brush head moves.
- Battery voltage was not recorded during the trials.
- Vibration at the case and the brush head was compared by feel only.
- The brush was not tested under brushing pressure while measuring.

## Iterations

| Version | Main changes | Result |
|---|---|---|
| Initial test | Motor, link bar and brush only, no case | Strong vibration at the brush head, which proved the concept |
| Version 1 | First full case | Parts interfered, lid clips broke, link bar and battery did not fit |
| Version 2 | Larger case, new lid, wider brush hole and battery contact | Lid clips broke again, hatch and link bar still too tight |
| Version 3 | Thicker lid, more hatch and link bar clearance | Link bar could not be installed, and the main body vibrated too much |
| Version 4 | Shorter walls around the link bar, small pillars to reduce contact | First version where all parts fit. The brush head vibrated at an average of 294 Hz, but the case was still noisy and also vibrated |

The full record is in the [iteration log](testing/iteration-log.md).

## Design Review

I stopped at Version 4 because it met the main goal of vibrating a manual toothbrush at the target speed. If I redesigned it, these are the problems I would fix:

| Problem | Likely cause | Proposed improvement |
|---|---|---|
| The case is noisy and vibrates with the brush | The link bar sits on a rigid 4.0 mm post with only about 0.1 mm of clearance around it, so vibration passes into the case and the parts can rattle | Add a soft TPU or silicone bushing at the post and leave at least 1.5 mm of clearance elsewhere |
| The brush turns during use | The clip is only 3 mm tall, so it has little grip against twisting | Use a longer clamp, about 25 to 30 mm, with a soft liner that fits different brushes |
| The switch dampens the motor | The switch is too large for the space and touches the motor | Use a smaller switch and move it away from the motor |
| The case is uncomfortable for the top teeth | The body is about 42 x 27 mm with a boxy shape, and the brush sits off-centre | Use two AAA batteries, a slimmer rounded body and a more central brush |
| Water could reach the electronics | The link bar opening joins the brush cavity to the motor and battery space | Add a flexible seal around the opening and a drain hole in the brush cavity |

**The most important fix is isolating the link bar.** It affects noise, comfort and how much vibration reaches the brush head.

If I repeated the testing, I would also use an accelerometer on the case and the brush head to measure how much vibration each one receives.

## Lessons Learned

1. **Having space for a part does not mean it can be assembled.** In Version 3 there was room for the link bar in its final position, but the walls around it blocked it from getting there. I have now become more cognizant about the assembly path as well as the final fit.
2. **Printed parts need planned clearance.** Tight fits caused problems with the link bar, hatch, brush hole and batteries. Printing a small test piece first would have been faster than reprinting the whole case.
3. **Thin printed clips break easily.** The lid clips failed in both Version 1 and Version 2. A clip needs enough thickness, room to flex and a suitable print direction.
4. **Vibration travels through every rigid connection.** The link bar carried vibration to the brush, but its mount carried it into the case too. Isolation should be part of the design from the beginning.
5. **Choose components before finalizing the case.** The switch was too large for the space and ended up touching the motor.
6. **Measure early.** I judged the first versions by feel. Measuring speed and vibration for every version would have shown which changes actually helped.
7. **The manufacturing process shapes the design.** The hatch and main body are printed together as a print-in-place hinge, so the hinge needs no pin or assembly. This only works because 3D printing can build two interlocked parts with a gap between them. Injection moulding or machining would need separate parts and a hinge pin, so the hinge would have to be redesigned.

## Photos

| Main body with back lid | Main body |
|---|---|
| <img src="ETC%20Media/ETC%20%28Main%20body%20with%20Back%20lid%29.jpeg" alt="Closed main body with the back lid fitted" width="360"> | <img src="ETC%20Media/ETC%20%28Main%20body%29.jpeg" alt="Main body with the hatch open" width="360"> |

| Wiring, view 1 | Wiring, view 2 |
|---|---|
| <img src="ETC%20Media/ETC%20%28Inside%20case%20with%20electrical%201%29.jpeg" alt="Inside of the case showing the wiring" width="360"> | <img src="ETC%20Media/ETC%20%28Inside%20case%20with%20electrical%202%29.jpeg" alt="Second view of the wiring inside the case" width="360"> |

| Vibration mechanism, front | Vibration mechanism, back |
|---|---|
| <img src="ETC%20Media/ETC%20%28Vibration%20mechanism%20focus%20front%29.jpeg" alt="Brush and link bar in the main body from the front" width="360"> | <img src="ETC%20Media/ETC%20%28Vibration%20mechanism%20focus%20back%29.jpeg" alt="Motor and link bar in the main body from the back" width="360"> |

## Repository Structure

| Folder | Contents |
|---|---|
| `Version 1` to `Version 4` | STL files for the main body, back lid and link bar. `Version 4` also has STEP files |
| `Electrical Diagram` | Circuit diagram |
| `ETC Media` | Photos of the final version |
| `testing` | Iteration log and test results |
| `Drawings` | Dimensioned drawing of the Version 4 link bar (PDF) |

## License

See [LICENSE](LICENSE).
