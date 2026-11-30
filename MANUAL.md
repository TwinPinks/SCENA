# SCENA

**TWIN PINKS SCENA** is a stereo processor for VCV Rack. It turns two or three
related signals into stereo: the axes of TRAEKT and TRAEKT X, OUT and AUX on
Plaits, ODD and EVEN on Rings, the two halves of a filter bank. A signal on C
sets the centre; WIDTH spreads what the other inputs add around it.

## Ports

| Port | Function |
|---|---|
| **A** | First side input; left channel when C is empty |
| **B** | Second side input; right channel when C is empty |
| **C** | Centre input. A cable here switches SCENA to C/S mode |
| **L** | Left output |
| **R** | Right output |

All inputs are polyphonic. The outputs carry as many channels as the input with
the most channels.

## Controls

| Control | Range | Function |
|---|---|---|
| **WIDTH** | 0–100 % | Stereo width; default 100 % |
| **Ø** (above A and above B) | on / off | Flips the polarity of that input before any processing; lit when on |
| **L/R**, **C/S** LEDs | — | Show the active mode |

## Modes

The mode follows the cables; there is no switch.

### C/S — a cable in C

The signal on C is the centre and goes to both outputs at equal level (−3 dB
in each channel, the same level as a single signal panned to the centre).

From each side input SCENA subtracts whatever repeats C, at any level and in
either polarity. Only the remainder spreads, and WIDTH sets how much of it you
hear. If A carries a copy of C, there is nothing to spread and the sound stays
in the middle at any WIDTH.

* **One side input (A or B):** the remainder is added to the left and
  subtracted from the right (mirrored for B). Summed to mono, it cancels out
  completely and only C remains.
* **A and B:** the remainder of A goes to the left, the remainder of B to the
  right.
* **No side input:** C alone, in the centre.

### L/R — C empty

* **A and B:** a classic stereo pair. WIDTH 0 % is mono, 100 % is the original
  stereo.
* **A or B alone:** the signal is panned at constant power, from the centre at
  0 % to its own side at 100 %.

## Why not plain Mid/Side

Patch the same oscillator into a Mid/Side decoder twice, once as Mid and once as
Side, and turn the width up: the signal cancels on the right and you hear it entirely on the left. Two
related signals do the same more gently. What they share adds up on one side and
cancels on the other, and the image drifts off centre as the width opens. In
C/S mode SCENA removes the centre from the sides before they reach the outputs,
so opening WIDTH widens the sound without pulling it to one side.

## Patch ideas

* **Three axes of TRAEKT.** X to C, Y to A, Z to B. At 0 % you hear X in the
  centre; opening WIDTH brings in what Y and Z add on each side.
* **Parallel distortion.** Dry signal to C, distorted copy to A. WIDTH spreads
  what the distortion added; bypass the distortion and the width disappears.
* **Reverb and delay.** Dry signal to C, effect return to A. The dry part of the
  return is removed: the attack stays in the centre, the reflections and tail
  open to the sides.

## Patches and presets

Rack patches and module presets save WIDTH and the state of both Ø buttons.

---

© TWIN PINKS. Concept and development by Stepan Chernov.
