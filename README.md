# amber

An analog circuit simulator in [sysl](https://sysl.sh), and a viewer that draws the circuit with the
voltage on every wire and the current moving through it. Named for *ēlektron*, the Greek for amber,
which is where the word "electricity" comes from.

![A square wave smoothed by a resistor and a capacitor, with the scope showing input and output](shot.png)

## The viewer

```
sysl build app
app/amber-app examples/filter.amber
```

The circuit is switched on when the window opens, every capacitor empty, and its clock runs at the
speed the file asks for. Wires are grey at ground, warming to amber as their voltage rises (and cooling
to blue below ground); yellow dots move along the wires and through the parts the way the current
flows, faster for more current. A current that alternates keeps its dots through each zero crossing:
they slow, stop and come back the other way, moving against the most that branch has carried lately,
so a small signal beside a large bias still rocks where it can be seen.

- **Click two grid points to put a voltmeter across them** — the red lead first, the black lead
  second; it reads the first point's voltage less the second's. **The scope** under the circuit draws
  what every meter has read over the last five seconds, each in its meter's colour and on a vertical
  scale of its own, as a bench oscilloscope's channels are: each trace is centred on what it read and
  fills most of the height, the legend gives its volts a division (1, 2 or 5 times a power of ten)
  and how far it swings from top to bottom (`19.7mV p-p` in, `1.32V p-p` out: a gain of 67), and a
  mark at the left edge in its colour shows where its zero is.
- **Click a switch** to flip it; click any part for the voltage across it, the current through it and
  the power it takes or delivers.
- **Click a signal generator** to open its panel beside the scope: a waveform (sine, square,
  triangle, sawtooth or dc), and sliders for its frequency (a tenth of a hertz to a megahertz, a decade to the
  same length of slider), its amplitude (a millivolt to ten volts, likewise) and its offset. A change
  reaches the circuit at once, while its clock runs: nothing restarts, and the wave carries on from
  where it was in its cycle, as a bench generator's does. `close`, or a click anywhere else, puts the
  panel away; a restart keeps its settings.
- **Click a power supply** for its panel: regulated or raw, 50 or 60 Hz mains, and sliders for its
  voltage (to 30 V), its current limit (a milliamp to five amps) and a raw supply's ripple. Beside
  the supply its reading — volts, amps, and `CV` in green or `CC` in red — shows which it is holding,
  as does the lamp between its posts.
- `space` pauses, `+` and `-` change the speed, `r` starts the circuit again the way its file
  says (from empty, or settled where it says `start settled`), `s` starts it again settled at its DC
  operating point with every capacitor already charged, `v`
  toggles the voltage beside every part, `c` clears the meters, Escape quits.
- A voltage smaller than a microvolt, the solver's own tolerance, is shown as `0V`: what is left
  across a dark LED's resistor, or at a sine's zero crossing, is the solver's rounding, not a reading.
- **A speaker is heard.** A circuit with a `speaker` plays the voltage across it through the
  computer's sound output, sampled 24,000 times a second of the circuit's time, whenever the clock runs
  at a second a second — the only speed its sound is the right pitch at; `m` mutes it. Its DC is
  taken off and its level set the way a listener would turn the knob, so a whisper of a signal and a
  9 V swing both play at a comfortable volume, and a circuit's rounding is silence. The status line
  says how many times faster than it plays the sound is being worked out, over the last second or
  so, and how many times it has run dry and stopped: `sound 9.1× real time, 0 dropouts`.
- **The circuit runs on a thread of its own**, so drawing the window never takes time from working it
  out or from the sound. Once a frame the window hands over what was clicked and turned and takes back
  where the circuit has got to (`Sim.mirror`), under a lock held only for the copy.
- **Click a push button** to tap it: closed for 10 ms of the circuit's time and let go at that very
  moment, as a finger would.
- `b` swaps the scope for **a Bode plot**: each meter's gain (in decibels, the thick line) and phase
  (the thin one) from 1 Hz to 10 MHz, for a small sine from the signal generator. It is the circuit as
  it stands — the panels' settings are the ones it uses — linearised at its operating point, so a
  transistor is its gain there. A dim line marks the generator's own frequency, and the legend gives
  each meter's gain and phase at it.

![The common-emitter amplifier's Bode plot: 36 dB from about 100 Hz up, rolling off below through its coupling capacitors](bode.png)

`--shot out.png --time 10m` runs the circuit for ten milliseconds of its own time and draws that frame
to a PNG without a window; `--meter x1,y1,x2,y2` places a meter from the command line,
`--select G1` clicks an element, so a generator's panel can be drawn too, and `--bode` draws the Bode
plot in place of the scope.

The examples: `led` (a battery, a resistor and an LED), `dimmer` (a potentiometer's knob dimming an
LED; click RV1 and turn it), `nightlight` (a photoresistor and a transistor lighting an LED when it
gets dark; click LDR1 and turn the light down), `kirchhoff` (three ammeters reading two parallel
branches and their total, 9 mA and 18 mA making 27 mA), `stairs` (a two-way light: two SPDT switches
joined by two travellers, so a click on either switch turns the LED on or off), `torch` (a battery,
a switch, an ammeter and a 12 V 5 W lamp: click S1 and watch the ammeter's inrush, ten times the
steady current, fall away as the filament heats), `flasher` (a 555 timer running free, blinking an
LED about once a second: high for 0.54 s, low for 0.47 s, put a meter on C1 to watch it swing between
3 V and 6 V), `relay` (a switch driving a transistor driving a 12 V relay, a flyback diode across
its coil: close S1 and the contact changes over, putting out the standby LED and lighting a lamp;
open it and the diode carries the coil's current until the armature drops out), `rc` (a capacitor charging when you close the switch), `filter` (a square wave smoothed), `blink` (an LED on a square wave), `ring` (a capacitor
and an inductor trading energy), `astable` (two transistors blinking two LEDs in turn, about once
a second), `cmos` (an NMOS and a PMOS inverting a switch's setting, to light an LED) and `amplifier`
(a 2N3904 common-emitter stage turning a generator's 10 mV at 1 kHz into about 660 mV, upside down;
turn the generator up past about 50 mV and the output clips), `two_stage` (two such stages coupled
through a capacitor: 2 mV in, about 1 V out the right way up, 54 dB, with a meter between the stages
showing each one's gain), `adder` (a full adder of nine NOR gates in resistor–transistor logic, one
transistor each, adding switches A, B and C into a sum and a carry, each lighting an LED; a drawing
this large keeps only the switches', LEDs' and nodes' labels), `oscillator` (a one-transistor
phase-shift oscillator that starts itself from the jolt of switching on and plays about 530 Hz
through a speaker; `r` to hear it start again), `sine` (a Wien-bridge oscillator, three transistors
and two diodes holding its gain at exactly 3, playing a sine of about 720 Hz whose harmonics are
about 1% of it, against the phase-shift oscillator's 9%), `opamp` (a TL072 amplifying the signal
generator's sine eleven times into a speaker through a push-pull pair, its feedback taken after the
pair so the op-amp jumps the pair's crossover gap and the speaker gets a clean sine), `kick` (a
TR-808-style kick drum: a push button strikes an op-amp bridged-T resonator, which booms at 55 Hz and
dies away over half a second; tap out a rhythm), `moog` (a synthesizer voice: the generator's
square wave through Moog's 1969 transistor ladder filter; press S1 and an envelope opens the ladder,
each note starting bright and loud and fading darker and quieter, the Moog pluck; P1 sets where it
rests, for a drone; the heaviest circuit here, about twice as fast as it plays), `zener` (a raw supply's 2 V of ripple
cut to about 27 mV by a 5.1 V zener), `regulator` (a zener-referenced emitter follower: 4.87 V out
of a rippling 15 V, the ripple cut two-hundredfold), `pins` (three of a microcontroller's pins: one
lighting an LED, one reading a button, one an ADC on a divider; click them) and `wallwart` (a 5 V supply that plugs into the
wall: 120 V at 60 Hz through a 120:9 transformer, a diode bridge and a 1000 µF reservoir, then a
series regulator with an error amplifier, holding 5.13 V while the reservoir ripples by 0.4 V; flip
S1 to unplug it).

![The wall supply: mains, transformer, bridge, reservoir and a two-transistor regulator, with the reservoir's ripple and the steady 5 V output on the scope](wallwart.png)

## Schematics

A schematic is one element per line, placed on a grid; elements whose ends meet are connected, and an
end landing anywhere along a wire joins it:

```
# A low-pass filter.
speed 2m                                   # 2 ms of circuit time a second
start settled                              # begin at the DC operating point, not empty

source    V1  0 0  0 6  square 0 5 1k      # + end first
resistor  R1  0 0  6 0  1k
capacitor C1  6 0  6 6  2.2u
wire          6 6  0 6
ground        0 6
meter     OUT 6 0  6 6                     # red lead first
```

Parts: `resistor`, `capacitor`, `inductor`, `battery`, `source` (a wave), `current` (amps or a wave),
`gen` (a signal generator, below), `supply` (a bench power supply, below), `switch` (`open` or
`closed`), `button` (a push button, open but while pressed), `pot` (a potentiometer, below), `ldr` (a photoresistor, below), `ammeter` (below), `spdt` (below), `lamp` (below), `timer` (a 555, below), `relay` (below), `diode`, `led` (`red`, `yellow`, `green`, `blue`), `zener` (its breakdown voltage), and the
transistors `npn` (`2N3904`, the default) and `pnp` (`2N3906`, the default), and the MOSFETs `nmos`
(`2N7000`, the default) and `pmos` (`BS250`, the default), and `opamp` (`741`, the default, or
`TL072`), and `pin` (a microcontroller's pin, from the pin to the chip's ground: an RP2040's, below).
Also `wire`, `ground`, `label` (names a node), `meter` and `speaker` (its voice coil's resistance,
8 Ω unless it says; the viewer plays the voltage across it). Waves: `dc 5`, `sine 5 1k [offset]`,
`square 0 5 1k [duty]`, `triangle -1 1 1k` and `sawtooth -1 1 1k` (low, high, frequency), `pulse low high delay rise fall
width period` (SPICE's), and `pwl t v t v …`. Values take SPICE's suffixes: `4.7k`, `10u`, `1meg`
(and `1m` is a milliohm).

A signal generator is a bench instrument: a waveform (`sine`, `square`, `triangle`, `sawtooth` or `dc`), a
frequency, an amplitude (the peak, from the offset), and perhaps an offset and an output resistance,
50 Ω unless the line says otherwise. It is placed by its output and its return, and a meter across
them reads what reaches the circuit: the wave less what the output resistance drops. A `dc` generator
puts out its offset, keeping its frequency and amplitude for when it is switched back to a wave.

```
gen       G1  2 5  2 10  sine 1k 10m             # output, return; 10 mV at 1 kHz from 50 Ω
gen       G2  0 0  0 4   square 50 2.5 2.5 600   # 0 to 5 V at 50 Hz from 600 Ω
```

A bench power supply is `supply <name> <+> <−> <volts> <amps> [raw <ripple> [50|60 [<ohms>]]]`.
Regulated, it holds its voltage until the load would draw more than its current limit, then holds the
limit and lets the voltage fall (CV and CC). `raw` makes it what a transformer, rectifier and
capacitor give: the voltage on average, a sawtooth ripple peak to peak at twice the mains frequency
(50 Hz unless it says 60), behind an internal resistance (1 Ω unless it says) it sags across.

```
supply    P1  0 0  0 8   12 1                    # 12 V, limited to 1 A
supply    P2  0 0  0 8   15 500m raw 2 60 1.5    # 15 V raw, 2 V of 120 Hz ripple, 1.5 Ω
zener     DZ  6 8  6 0   5.1                     # anode, cathode; breaks down at 5.1 V
```

A transformer is placed by four points, its primary's two ends and then its secondary's, the first
of each its dotted end, and given its turns ratio (and perhaps its primary's inductance, 10 H unless
it says). Its windings are coupled at 0.999, and it carries what a real one has without being drawn:
a gigohm of insulation between its windings and 10 kΩ of core loss across its primary. A source
straight across a winding has no DC answer, since at DC a winding is a wire; put the winding's
resistance in series, as `wallwart` does.

```
transformer T1  10 2  10 10  12 2  12 10  120:9   # primary, secondary, turns ratio
```

An op-amp is placed by its middle; its inverting input is two squares left and one up, its
non-inverting input two left and one down, its output two right, and its positive and negative
supplies two up and two down. It is simulated as it behaves rather than as its transistors: a gain of
200,000 falling with frequency at its gain-bandwidth (1 MHz for the 741, 3 MHz for the TL072), a slew
rate (0.5 and 13 V/µs), an output a volt and a half short of each supply, 75 Ω out, and no more than
25 mA — so it cannot drive a speaker by itself, and clips trying.

```
opamp     U1  12 8  TL072                  # − at 10 7, + at 10 9, out at 14 8, V+ at 12 6, V− at 12 10
```

After its model it may say `turned 90`, `180` or `270`, a quarter turn clockwise for each 90, and
`flipped`, which mirrors it top to bottom so its inverting input is below; flipped first, then
turned. The viewer still draws every op-amp facing right, so these are for the library until it
learns to draw the others:

```
opamp     U1  12 8  TL072 turned 90        # out at 12 10, pointing down
```

A transistor is placed by three points — collector, base, emitter — with its base a square or more
off the line between the other two, which is where its symbol is drawn:

```
npn       Q1  4 10  8 12  4 14  2N3904     # collector, base, emitter
```

A MOSFET is placed the same way, by drain, gate and source, with its gate a square or more off the
line between the other two; its width and length are the library's defaults (100 µm each):

```
nmos      M1  4 10  2 12  4 14  2N7000     # drain, gate, source
```

A potentiometer is placed the same way too, by one end, its wiper and its other end, with its wiper a
square or more off the line between its ends. Its value is its resistance end to end, then perhaps
how far its knob is turned from the first end toward the other, 50% unless it says. Clicked in the
viewer, it opens a panel whose knob turns it while the circuit runs, and its wiper's arrow slides
along its track as it turns:

```
pot       RV1 6 8  8 4  6 0  10k 30%       # end, wiper, end: 3 kΩ from the first end to the wiper
```

A photoresistor (a light-dependent resistor, a cadmium-sulphide cell) is placed by its two ends, and
its value is the light on it, 300 lux (a lit room) unless it says. It is a GL5528's: 15 kΩ at 10 lux,
falling as the light to the power 0.7, so a tenth of that at about 270 lux, and a megohm in the
dark. It follows the light at once, where a real cell takes tens of milliseconds. Clicked in the
viewer, it opens a panel whose knob sets the light, from darkness to full sun, while the circuit
runs, and its symbol's arrows brighten with it:

```
ldr       LDR1 4 6  4 10  300lux           # 0lux is darkness
```

An ammeter is placed by its two ends and has no value. To the circuit it is a source of no volts, so
it drops nothing, and it is put in series with what it measures. Its label gives its name and its
reading, the current flowing in at its first end and out at its second, so it reads negative when
wired the other way round. It has no panel, and, since the scope and the Bode plot draw voltages, it
is not drawn on either:

```
ammeter   A1 4 6  4 10
```

An SPDT switch (single-pole double-throw) is placed by three points: its common, its first throw and
its second throw. Its value, `first` (the default) or `second`, says which throw the common is joined
to; the other throw is connected to nothing. Click it to flip it to the other throw, as a switch is
clicked. The current dots run from the common to the throw it is on:

```
spdt      S1 4 2  8 0  8 4  second
```

An incandescent lamp is placed by its two ends, and its value is its rating, volts then watts; both
are needed. Its filament is tungsten: hot, at its rated voltage, it is V²/P and draws its rated
power; cold it is a tenth of that, so switched on it draws ten times its steady current at first,
falling away over some tens of milliseconds as the filament heats. The filament's temperature is the
lamp's state, heated by the power in it, losing heat by radiation as the fourth power of its
temperature, and holding heat for a time constant of 20 ms; its resistance rises in proportion. So
at half its voltage it draws about two thirds of its current, not half. Settled, it starts hot. Its
symbol is a circle with a cross, glowing warm white as strongly as the power its filament radiates:

```
lamp      L1 4 6  4 10  12V 5W
```

A 555 timer is placed by its middle, as an op-amp is, and its model, `NE555`, may be left out. Its
body is a square four squares across, and its eight pins stand a square out from it, three squares
from the middle, laid out for the usual astable drawing: discharge, threshold and trigger on the left
(a square above the middle, level with it, a square below), output on the right, reset and supply on
top (a square left and right of the middle), ground and control below (likewise). `turned` and
`flipped` move them as they move an op-amp's, and the viewer draws it however it is turned:

```
timer     U1 12 8  NE555                   # GND 11 11, TRIG 9 9, OUT 15 8, RESET 11 5,
                                           # CTRL 13 11, THR 9 8, DIS 9 7, VCC 13 5
```

It is a bipolar NE555 as its datasheet describes it (TI's, SLFS022): three 5 kΩ resistors from its
supply to its ground hold its control pin at two thirds of the supply, and the trigger's level at
half the control pin's. Its threshold above the control pin resets its latch, its trigger below its
level sets it — and wins while held there — and its reset below 0.7 V resets it ahead of both. Set,
its output is 1.7 V below the supply, and reset, 0.1 V above ground, each behind 7.5 Ω, so it drives
an LED through a resistor; reset, its discharge pin is 19 Ω to ground (0.15 V at 8 mA), and set, open.
It draws 10 mA at 15 V. The latch moves between steps, never within one, and a step that would carry
a comparator past its level is taken again to end where it crosses, so an astable keeps the
datasheet's time: high for 0.693 (R1 + R2) C, low for 0.693 R2 C. Clicked, its status line says
whether its output is high and its discharge off, and what its threshold, trigger and control read.

A relay is placed by its middle too, and its value is its coil's rated voltage, then perhaps the
coil's resistance; left out, the resistance is the one taking 0.36 W at the rated voltage (400 Ω at
12 V, 70 Ω at 5 V), as the Songle SRD-xxVDC-SL-C's table has it. Its coil stands two squares left of
the middle, its ends three squares up and down; its contact is on the right, the common two squares
right and three down, the normally-closed throw a square right and three up, the normally-open one
three right and three up. `turned` and `flipped` move them as they move an op-amp's:

```
relay     K1 12 8  12V 400                 # coil 10 5 and 10 11, common 14 11, NC 13 5, NO 15 5
```

Its coil is its resistance in series with an inductance, with a time constant of 1 ms (0.4 H at
400 Ω; the datasheet gives none). Released, its armature pulls in once the coil's current reaches
three quarters of its rated current, the datasheet's must-operate voltage; pulled in, it holds until
the current falls below a tenth, the must-release voltage, so between the two it stays as it was. The
armature moves between steps, each step landing on the crossing, as a 555's latch does. Its contact is
an SPDT switch's, the common joined to the normally-closed throw while released and to the
normally-open one while operated. It is drawn as a box for the coil and an SPDT's lever, a dashed line
for the armature between them; its coil decides, so clicking it only selects it, and its status line
gives the coil's current against the pull-in and drop-out currents. Driven through a transistor, its
coil switched off with no diode across it drives the collector hundreds of volts high — kilovolts
here, since amber's transistors do not break down as a real one does at some tens of volts — and with
one, a diode's drop above the supply.

## SPICE netlists

```
sysl build cli
cli/amber-cli oracle/rc_pulse.cir
```

reads a SPICE netlist — the format published circuits and every other simulator use — runs its
analyses and prints their tables. The subset: `R`, `C` and `L` (with `IC=`), `K` coupling two
inductors into a transformer (`K1 LP LS 0.999`), `V` and `I` sources
(DC, `PULSE`, `SIN`, `PWL`, with SPICE's defaults; `AC magnitude [phase]` drives it for `.ac`; a triangle is a
`PULSE` with no top, `PULSE(low high 0 T/2 T/2 0 T)`, and a sawtooth one that is all rise,
`PULSE(low high 0 0.999T T/1000 0 T)`), `D` with `.model … D`
(`IS`, `N`, `RS`, `BV` and `IBV` for a zener's breakdown, and an area), `Q` bipolar transistors (collector, base, emitter, an optional
substrate, a model and an area) with `.model … NPN` or `PNP` (`IS`, `BF`, `BR`, `NF`, `NR`, `VAF`,
`VAR`), `M` MOSFETs (drain, gate, source, bulk, a model, and `L=`, `W=` and `M=`, SPICE's 100 µm when
left off) with `.model … NMOS` or `PMOS` at level 1 (`VTO`, `KP`, `LAMBDA`), `.op`, `.tran` (with
`UIC`), `.dc`, `.ac dec|oct|lin` (each node's `vdb`, `vp`, `vr` and `vi`, SPICE's names for a
phasor's decibels, phase in radians, and real and imaginary parts), `.end`; a `.control` block is
skipped. What a netlist asks for that amber reads but does
not model — a diode's junction capacitance, a transistor's base resistance or high-injection knee, a
MOSFET's body effect (`GAMMA`, `PHI`, a bulk not on its source) or gate oxide, `.options` — is printed
as a note rather than dropped, and what would change the circuit and cannot be read (a junction
field-effect transistor, a MOSFET above level 1, a subcircuit, `.param`) is refused with its line.

**ngspice is the oracle.** The netlists in `oracle/` are run through ngspice 47 at a tolerance a
hundred times tighter than amber's by `oracle/generate.zsh`, which writes its answers into
`tests_oracle.sysl`; amber agrees with them to a few parts in ten million at an operating point and
along a sweep, and to within 0.2% of each waveform's swing through time (0.03% but for a resonant
circuit rung for twelve cycles and an astable multivibrator's steep edges); the whole wall supply,
transformer to regulated output, switched on from empty, agrees through its first 100 ms, and every
gate of the transistor full adder agrees along a sweep of one input through the gates' thresholds. Across
frequency, an RLC band-pass, a transformer and three amplifiers, a bipolar stage, a MOSFET stage and
the two-stage amplifier, agree to a few parts in ten million.

## A microcontroller's pins

A `pin` is a microcontroller's pin as the circuit sees it: driving high, its 3.3 V rail behind about
50 Ω; driving low, ground behind the same; or listening, its 50 kΩ pull-up or pull-down if one is on
and nothing else. What the chip reads is the pin's voltage as a Schmitt trigger reads it, a 1 above
2 V and a 0 below 0.8 V, and its ADC's 12-bit code. Those are an RP2040's figures. In the viewer,
clicking a pin sets it going round its modes and its status line says what the chip would read:

```
pin       GP26  20 4  20 10                 # the pin, then the chip's ground
```

**`Cosim` connects a circuit to a program running on the chip** — an emulator of it, or a test playing
its part. The program's time is the master: it drives, releases, reads and converts pins at its own
instants, and the circuit is run up to each and no further, so every change lands exactly when the
program made it and nothing depends on how often the two meet.

```
var board = cosim(parse_schematic(text)?.circuit)
val led = board.pin("GP2").unwrap()
val adc = board.pin("GP26").unwrap()

board.start(true)
board.drive(led, true, 1.25e-3)               // at 1.25 ms of the program's time
val code = board.convert(adc, 1.30e-3)        // its 12-bit reading at 1.30 ms
board.listen(led, Pull.Up, 2e-3)
val pressed = !board.read(led, 2.1e-3)
```

A stretch the solver cannot follow does not stop the program: the circuit is held as it last stood
across it and solved afresh after, and `held` and `trouble` say how often and why. A 10 kHz PWM filtered
into an ADC runs about nine times faster than real time.

## The library

`sh.sysl.amber` builds a circuit — from a schematic, or part by part — and solves it by modified
nodal analysis, with Newton–Raphson and SPICE's junction limiting for diodes and bipolar transistors
(`Transistor(NPN_2N3904)`, `connect3` for its collector, base and emitter) and its `fetlim` and
`limvds` for level-1 MOSFETs (`Mosfet(NMOS_2N7000, DEFAULT_W, DEFAULT_L)` or `PMOS_BS250`, `connect3`
for its drain, gate and source), and steps it through time
by the trapezoidal rule with its step chosen from the error it makes:

```
dependencies {
  amber { git = "github.com/sysl-lang/amber", version = "0.2.1" }
}
```

```sysl
import sh.sysl.amber.{circuit, sim, Dc, VoltageSource, Resistor, Capacitor, Switch}

var c = circuit()

c.connect("B1", VoltageSource(Dc(5.0)), "plus", "0")
c.connect("S1", Switch(false), "plus", "a")
c.connect("R1", Resistor(1000.0), "a", "top")
c.connect("C1", Capacitor(1e-6), "top", "0")

var s = sim(c)

s.power_on().unwrap()
s.set_switch(1, true)
s.advance_to(1e-3).unwrap()
println(s.voltage_at("top"))      // 5 (1 − e⁻¹) ≈ 3.16
```

`operating_point()` finds the circuit settled; `power_on()` starts it from empty; `advance_to(t)`
runs it to a time, landing on it exactly; `set_switch` and `set_wave` change it between steps. That
incremental shape is what lets a program — an emulated microcontroller, say — drive it as it runs.
`Generator(wave, ohms)` is a bench signal generator, its wave behind an output resistance, and an
`Oscillator` (`oscillator(Waveform.Sine, 1000.0, 10e-3)`) makes its wave and, `retuned` at the moment
of a change, carries its phase across it. `Supply(regulated(12.0, 1.0))` or
`Supply(raw_supply(15.0, 1.0, 2.0))` is a bench power supply, changed with `set_supply` and read with
`current_limited`; `zener_model(5.1)` is a zener. `response(hertz, drives)` answers a small sine:
each source in `drives` (`drive(part, amplitude, degrees)`) driven at that frequency, every voltage
and current comes back as a `Complex[real]` phasor, the circuit linearised at its operating point. It
needs nothing but an allocator. What is planned is in [DESIGN.md](DESIGN.md).

**A schematic's file can be edited a line at a time** through a `Document`, which is how an editor
changes one without losing what a person wrote. `document(text)` holds the file's lines; `move`,
`move_point`, `turn`, `mirror`, `rename`, `revalue`, `add` and `delete` each rewrite the words of one
element's line (`Element.line` says which), keeping its comment and its columns; and `schematic()`
reads the text again with the one parser, whose messages are the editor's. A file read and written
back unchanged is the same bytes:

```sysl
var doc = document("resistor R1  0 0  6 0  470   # the load\nground 0 0\n")

doc.move(1, 2, 1).unwrap()
doc.revalue(1, "1k").unwrap()
println(doc.text())               // resistor R1  2 1  8 1  1k    # the load
```

```
sysl test .
```

runs the library's tests, the viewer's and the command line's.
