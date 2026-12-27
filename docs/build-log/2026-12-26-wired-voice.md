# Build Log — 2026-12-26: A Voice of Its Own

**Subsystem:** Voice / audio output
**Status:** Bench test passed — Piper TTS speaks through the robot's own wired speaker. Static found, then considerably reduced.

## Summary

The Ventuno Q ("matthew") now speaks through the robot's dedicated wired voice
chain instead of a borrowed JBL Flip 5 over Bluetooth. The setup came back up
on its own after a reboot.

This follows the [2026-12-20 tone test](2026-12-20-first-sound.md), which
proved the amplifier and speaker using the UNO Q.

## Signal chain

```
Ventuno Q (Piper TTS) -> USB -> Sabrent AU-MMSA -> 3.5 mm cable -> PAM8403 -> 4 ohm speaker
```

## Hardware

| Part | Notes |
|---|---|
| Arduino Ventuno Q ("matthew") | Runs Command Brain and Piper TTS |
| Sabrent AU-MMSA USB audio adapter | Shows up in Linux as "Audio Adapter (Unitek Y-247A)" |
| 3.5 mm open-end audio cable | Plug end in the Sabrent, bare wires to the amp |
| DEVMO PAM8403 amp board (with volume pot) | 5 V class-D, left channel only used |
| Gikfun 4 Ω 3 W 40 mm speaker | Same speaker as the Dec 20 test |

## Wiring

| PAM8403 pin | Lead color | Connected to |
|---|---|---|
| Power + | Red | Ventuno Q 5V |
| Power − | Black | Ventuno Q GND |
| Input L | Yellow | Audio cable, white wire |
| Input G | White | Audio cable, black wire |
| Lout + | Orange | Speaker + |
| Lout − | Blue | Speaker − |

The audio cable's red wire (right channel) is taped off. Right input and right
output are left unconnected.

## Steps

1. Joined the audio cable to the amp's input leads and taped the joints.
2. Confirmed matthew sees the adapter with `aplay -l` and `wpctl status`.
3. Ran a test sound: silent.
4. Unplugged the audio cable and tried headphones in the adapter: test voice heard.
5. Plugged the audio cable back in, all the way: test voice played through the speaker.
6. Ran `~/robot-brain/talk.sh`: Piper's Norman voice came through the speaker.
7. Rebooted matthew: the wired voice came back up.
8. **Result:** Pass, with audible static in the speaker.

### Evening: reducing the static

1. Turned the amp's volume knob down: the noise dropped with it, which points to the audio input rather than the amp itself.
2. Soldered the two audio joints and covered them with heat-shrink.
3. Lengthened the power and ground leads so the amp and speaker can sit farther from the Ventuno Q.
4. Checked continuity between power and ground: no short.
5. Updated Arduino App Lab on matthew to 0.13.0.
6. Ran `talk.sh` again: the voice still works after the update.
7. **Result:** static considerably less, not fully gone.

## Commands

Sink numbers can change between boots, so check `wpctl status` first.

```bash
aplay -l
wpctl status
wpctl set-default <sink number>
speaker-test -D pipewire -c 2 -t wav
```

## Lesson learned

The first silence was most likely the 3.5 mm plug not being fully seated. If
the sound drops out, reseat the plug before checking anything else.

## Open issue

Some static remains. The solder joints and the added distance were changed
together, so it isn't known which helped most. Next suspect: electrical noise
on the 5 V supply the amp shares with the board.

## Next steps

- [x] Solder and heat-shrink the two audio joints
- [ ] Run the amp from a separate 5 V supply and compare the static
- [ ] Add strain relief to the audio cable at the adapter
- [ ] Mount the speaker in the sealed chamber in the head
