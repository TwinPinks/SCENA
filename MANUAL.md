# SCENA

**TWIN PINKS SCENA** is a stereo processor for VCV Rack. It turns two or three
related signals into stereo. It was built for the axes of TRAEKT and TRAEKT X,
but it works just as well with other pairs of outputs: OUT and AUX on Plaits,
ODD and EVEN on Rings, or two sections of a filter bank. A signal on C sets the
centre; WIDTH spreads what the other inputs add around it.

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

SCENA subtracts from each side input whatever repeats C, even if it is
quieter, louder or inverted. Only the remainder spreads, and WIDTH sets how much
of it you hear. Patch the same oscillator into C and A, and WIDTH has nothing to
spread: the sound stays in the middle. Now run the signal going to A through
distortion or a wavefolder. Open WIDTH: the original tone stays in the centre,
and the character of the processing opens to the sides.

* **One side input:** with A alone, its remainder is added on the left and
  subtracted on the right; with B, the other way round. Sum to mono and only C
  remains.
* **A and B:** the remainder of A goes to the left, the remainder of B to the
  right.
* **No side input:** C alone, in the centre.

### L/R — C empty

* **A and B:** a classic stereo pair. WIDTH 0 % is mono, 100 % is the original
  stereo.
* **A or B alone:** the signal is panned at constant power, from the centre at
  0 % to its own side at 100 %.

## Why not plain Mid/Side

When a Mid/Side decoder gets the same signal on both inputs, at full width it
cancels on the right, and you hear it entirely on the left. Two related signals
do the same thing more gently: what they share adds up on one side and cancels
on the other. The skew is smaller, but it stays, and the image moves off centre
as you open the width. In C/S mode SCENA removes the centre from the sides
before they reach the outputs, so opening WIDTH widens the sound without
pulling it to one side.

SCENA adds no psychoacoustic widening: no delays, no phase shifts, no separate
EQ for each channel. It works with the difference that already exists between
your signals. If two inputs are identical, there is nothing to spread.

## Context menu

* **Side HPF.** A high-pass filter on the side signal only: Off, 60, 120, 180,
  240 or 300 Hz, 24 dB/oct, 120 Hz by default. Low frequencies spread across
  the channels make the bass unstable, so the filter keeps them out of the
  sides.
* **Side HPF lows.** In L/R mode the filter makes the bass mono: below the
  cutoff the left and right channels carry the same low end, above it the
  stereo is unchanged. In C/S mode the lows removed by the filter can go back
  to the centre (default) or be removed. Sent to the centre, the bass stays in
  the mix and stays mono.
* **Output compensation.** Opening WIDTH makes the sound louder. This sets how
  much the output is lowered at full WIDTH: 0, −1.5, −3 or −6 dB, −3 dB by
  default. The correction follows the WIDTH knob: at zero there is none, at
  full width the selected amount applies.

## Patch ideas

* **Three axes of TRAEKT.** X to C, Y to A, Z to B. At zero WIDTH you hear X in
  the centre. As you open WIDTH, what Y and Z add appears on each side.
* **Two outputs.** On modules like Plaits or Rings, choose which output carries
  the main sound and patch it into C. The other one goes to A and gives the
  sound its space.
* **One VCO, two waveforms.** Sine or triangle to C, saw or square from the same
  VCO to A. Open WIDTH and listen to which harmonics spread to the sides.
* **Parallel distortion.** Dry to C, distorted copy to A. Open WIDTH, then bypass
  the distortion: the width disappears, and the sound returns to the centre.
* **Reverb and delay.** Dry to C, effect return to A, or a stereo return to A and B. The dry part of the return
  is removed. The attack stays in the centre, and the reflections and tail open
  to the sides.
* **Mono bass for a stereo source.** Patch a stereo signal into A and B, leave C
  empty, set WIDTH to full, Output compensation to 0 dB, and choose the Side HPF
  cutoff. The stereo image stays as it was, and everything below the cutoff is
  mono.
* **Polarity check.** Patch two signals into A and B, leave C empty and turn WIDTH to zero to hear them summed to mono. Toggle Ø on one input: the setting that sounds louder is the one where the two signals cancel each other least. Keep it, then open WIDTH.

## Patches and presets

Rack patches and module presets save WIDTH, the state of both Ø buttons and the
context menu settings.

---

© TWIN PINKS. Concept and development by Stepan Chernov.
