# Custom effects

Effects can be added to a running controller as small text files, without building or flashing firmware.
Open **Effects** below the color picker, or `http://<controller>/customfx.htm`. Pick one of the 64 slots, write or open
an effect, and press **Save & run**. A program with an error is refused with its line number and never replaces a working effect.

Slot 1 to 16 are the files `/effect0.txt` to `/effect15.txt` and the permanent effect IDs `238` to `253`. Slot 17 to 64
are `/effect16.txt` to `/effect63.txt` and the IDs `171` to `218`, which belonged to removed 2D and particle effects. The IDs
never change, so presets and Home Assistant keep working after an effect was edited. The integration has to be reloaded to show a new name.
Synchronized controllers receive the effect ID only: save the same file in the same slot of each of them.

The feature is available in builds with `-D WLED_ENABLE_CUSTOM_FX`, which `esp32dev` sets.

## Example

```text
name: Breathing Pair
controls: Speed,Depth
defaults: sx=128,ix=160

# The lights take turns
p = cycle(mix(10, 2, speed)) + i * 0.5
color(0, 1 - intensity * wave(p))
```

The program runs once for each light in each frame, and the last color that was set is shown. It has no loops and no
memory between frames, so it cannot hang the controller, and synchronized controllers show the same frame.
The web page contains more examples and the list of all functions.

- Prefer `cycle(seconds)` to `t` for motion. It is exact for weeks, while `t` restarts every hour.
- Colors and levels range from 0 to 1, and values outside of this range are limited.
- An effect is loaded when it starts and unloaded 5 seconds after it stopped, so unused effects need little memory.
- Limits: 4096 bytes, 320 instructions, 64 different numbers and 16 variables.

## House effects

[tools/house-custom-effects](../tools/house-custom-effects) contains effects for the first 32 slots, made for two lights per
controller. Use Channels: Color only.

| Slot | ID | Effect | Second slider |
|---|---|---|---|
| 1 | 238 | House Fireworks: gold launches and colored bursts in turns | Sparkle |
| 2 | 239 | House Candy Cane: red and white trade places | Softness |
| 3 | 240 | House Comet: a streak with a tail crosses a night sky | Tail |
| 4 | 241 | House Thunderstorm: dark clouds, occasional lightning | Lightning: how often |
| 5 | 242 | House Sunset: gold to rose to violet and back | Spread |
| 6 | 243 | House Lava: slow red and orange blobs | Heat |
| 7 | 244 | House Fireflies: random glows over a dark garden | Fireflies: how many |
| 8 | 245 | House Haunted: purple with drifting green ghosts | Ghosts: how often |
| 9 | 246 | House Party: new colors and one of four moves every 8 beats | Contrast |
| 10 | 247 | House Color Relay: one light hands its color to the next | Glow |
| 11 | 248 | House Plasma: flowing colors that hardly ever repeat | Color range |
| 12 | 249 | House Disco: bounces in turns at 60 to 120 beats per minute | Bounce |
| 13 | 250 | House Duel: red and blue fight over the house | Drama |
| 14 | 251 | House Lighthouse: a warm beam sweeps over a dark sea | Beam width |
| 15 | 252 | House Blizzard: calm ice blue with random white gusts | Gusts: how often |
| 16 | 253 | House Mood: a new color pair every 20 to 90 seconds | Color distance |
| 17 | 171 | House Pacifica: slow blue-green ocean swell with foam | Foam |
| 18 | 172 | House Christmas Lights: red, green, gold and blue twinkle softly | Twinkle |
| 19 | 173 | House Multi Comet: comets of three colors overlap | Tail |
| 20 | 174 | House Calm Lake: slow ripples of blue and teal | Ripples |
| 21 | 175 | House Cloudbreak: gold sunlight breaks through gray-blue clouds | Sun: how often |
| 22 | 176 | House Jukebox: warm neon colors roll with a bouncing glow | Bounce |
| 23 | 177 | House Volcano: smoldering red that erupts at random | Eruptions: how often |
| 24 | 178 | House Rainbow Tide: a rainbow flows and reverses at random | Spread |
| 25 | 179 | House Patriot: red, white and blue march like a flag | Wave |
| 26 | 180 | House Birthday: candy colors with pops of confetti | Confetti |
| 27 | 181 | House Pumpkin: candle flicker, sometimes nearly blown out | Flicker |
| 28 | 182 | House Hanukkah: deep blue and candle white trade places | Glow |
| 29 | 183 | House Easter: pink, yellow, mint and lilac | Pastel |
| 30 | 184 | House Mardi Gras: purple, green and gold with glints | Beads |
| 31 | 185 | House Heat Lightning: violet dusk with faint far lightning | Lightning: how often |
| 32 | 186 | House Kaleidoscope: mirrored colors that fold over at random | Complexity |

Upload all of them to a controller. This replaces the effects in its slots.
Slots 9 and up need revision 16:

```sh
for s in $(seq 0 31); do
  curl -H 'Content-Type: application/octet-stream' --data-binary @tools/house-custom-effects/effect$s.txt "http://CONTROLLER_IP/customfx?slot=$s"
done
```

## Random nightly effect

The **Nightly** button below the color picker shows tonight's random effect at once and a different one every night. It
uses all effect files except those with the line `nightly: no`, and eight of the built-in house effects. Holiday effects
are left out. Every effect is shown once before the list is shuffled again.

- The effect changes at noon, and after a restart as soon as the clock is known. The clock has to be set.
- Lights are not switched on or off. An effect or preset selected by hand stays until the next noon.
- Synchronized controllers always show the same effect: the one where the button was pressed chooses it and repeats its
  complete state about once a minute, the others follow. The button can be switched off on any of them.
- This needs Sync sending for direct changes and the same send and receive group on every controller, and the same effect files.

```sh
curl -H 'Content-Type: application/json' -d '{"house":{"nightly":true}}' http://CONTROLLER_IP/json/state
```

## Automation

```sh
curl -H 'Content-Type: application/octet-stream' --data-binary @my-effect.txt 'http://CONTROLLER_IP/customfx?slot=0'
curl 'http://CONTROLLER_IP/customfx'                        # slots, names and errors
curl -X DELETE 'http://CONTROLLER_IP/customfx?slot=0'
```

If a settings PIN is configured, unlock the settings first.
