# SCENA

**TWIN PINKS SCENA** turns related signals into stereo in VCV Rack.
Patch the sound you want in the centre to C. Feed related signals into A
and B, then turn up WIDTH to bring them into the stereo image.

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

### C/S — a cable in C

C feeds both outputs equally (−3 dB per channel before output compensation).
At zero WIDTH you hear C alone.

Set Side HPF to Off and patch the same oscillator to C and A. Even at full WIDTH, the sound
stays in the centre. Now turn down the signal going to C while leaving A
alone. You’ll hear the oscillator gradually spread to the sides.

SCENA estimates how much of C is present in each side input, including
inverted copies. It subtracts a scaled copy of C from each input and sends
the remainder to the sides. WIDTH sets the level of that remainder.

The estimate follows level changes with an 80 ms time constant. A soft knee
starts at a gain of 1.1 in either polarity and limits the subtraction to
1.3 times the level of C.

* **A alone** sends the remainder to the left and an inverted copy to the
  right. **B alone** reverses the two.
* **A and B together** send their remainders to the left and right respectively.

### L/R — C empty

* **A and B** form a stereo pair. WIDTH runs from mono to full stereo.
* **A or B alone** turns WIDTH into a constant-power pan control, from the
  centre to the connected side.

## Context menu

* **Side HPF** filters the side signal at 24 dB/oct. Choose Off, 60, 120
  (default), 180, 240 or 300 Hz.
* **Side HPF lows** applies in C/S mode. Send the filtered-out lows to the
  centre (default) or discard them. In L/R mode, the filter narrows the
  stereo image at low frequencies.
* **Output compensation** reduces the output level as WIDTH increases.
  At full width, choose 0, −1.5, −3 (default) or −6 dB. Compensation is
  inactive at zero width and with a single input.

Each output passes signals up to ±10 V unchanged. Above that level, soft
saturation limits the output to ±11.7 V.

## Patch ideas

* **Three axes of TRAEKT.** X to C, Y to A, Z to B. At zero WIDTH you hear X in
  the centre. As you open WIDTH, what Y and Z add appears on each side.
* **Two outputs.** Try OUT and AUX on Plaits or ODD and EVEN on Rings.
  Patch one to C and the other to A, then swap them to hear how the centre changes.
* **One VCO, two waveforms.** Sine or triangle to C, saw or square from the same
  VCO to A. Open WIDTH and listen to which harmonics spread to the sides.
* **Parallel distortion.** Dry to C, distorted copy to A. Open WIDTH, then bypass
  the distortion: the width disappears, and the sound returns to the centre.
* **Reverb and delay.** Patch the dry signal to C and the effect return to A,
  or a stereo return to A and B. Open WIDTH to bring in the echoes or reverb tail.
* **Mono bass.** Patch a stereo pair to A and B, leave C empty and set WIDTH
  to full. Set Output compensation to 0 dB. Raise the Side HPF cutoff until
  the bass sits in the centre.
* **Polarity check.** With A and B connected and C empty, turn WIDTH to zero.
  Toggle Ø on one input and listen for cancellation before opening WIDTH again.

---

Audio examples and details: [twinpinksmusic.com/scena-vcv](https://twinpinksmusic.com/scena-vcv)

© TWIN PINKS.
