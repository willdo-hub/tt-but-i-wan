## How it works

Tempo Chip is a metronome and rhythm trainer. A 32,768 Hz input clock gives
120 beats per minute, with one beat every 0.5 seconds. Beats are grouped
in fours, and the buzzer plays a higher note on beat 1.

Send a rising edge to `ui[0]` to register a tap. The chip compares the tap
with the beat and holds the result on the early, on-time, or late output
until the next tap. `ui[3]` selects a narrower on-time window.

`ui[1]` enables the buzzer. `ui[2]` enables gap practice, which mutes the
click every other bar so you can practise keeping time through the silence.

`uo[6]` is the beat sync output. `uo[7]` is the bar-start output and is
designed to pulse on beat 1. Both are intended to run during silent bars
so an external controller can stay in sync.

## How to test

1. Supply a 32,768 Hz clock. In Wokwi, select the clock generator with the
   slide switch and start the simulation.
2. Set `ui[1]` high and `ui[2]` low. Listen for two clicks per second, with
   a higher click every fourth beat.
3. Toggle `ui[0]` low, then high, to register a tap. Try tapping just before,
   on, and just after the click. Check `uo[3]` for early, `uo[4]` for on time,
   and `uo[5]` for late. Set `ui[3]` high to try the tighter timing window.
4. Set `ui[2]` high. Listen for four audible beats followed by four silent
   beats. Check `uo[6]` for one pulse per beat and `uo[7]` for one pulse
   per bar, including during the silent bar.

## External hardware

- A 32,768 Hz clock source or a compatible demo board that supplies the clock.
- A pushbutton or digital trigger for `ui[0]`, plus optional switches for
  click enable, gap practice, and the tight timing window.
- A passive buzzer on `uo[0]`, with a suitable driver on the physical board.
- Optional LEDs with individual series resistors for beat (`uo[1]`),
  accent (`uo[2]`), early (`uo[3]`), on time (`uo[4]`), and late (`uo[5]`).
- Optional external controller, such as an ESP32, for beat sync (`uo[6]`)
  and bar start (`uo[7]`).
