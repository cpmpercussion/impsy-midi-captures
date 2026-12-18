# impsy-midi-captures

Raw MIDI captured from real controllers, kept as reference data for
[IMPSY](https://github.com/cpmpercussion/impsy) and its frontends
(impsy-auv3, impsy-web).

IMPSY's own logs only keep the messages a mapping accepts, so note-offs,
aftertouch and anything unmapped never reach them. These captures record
everything a device sends, so decisions about the IMPSY specification
(note length, aftertouch, polyphony, bursts of messages) can be checked
against what instruments actually do.

## Captures

| Capture | Device | Length | Messages | Layout |
|---|---|---|---|---|
| `captures/qunexus/2026-12-18T16-13-28` | Keith McMillen QuNexus, preset A | 37 s | 2049 | One note per channel (2-14), aftertouch and pitch bend per note |
| `captures/qunexus/2026-12-18T16-32-02` | Keith McMillen QuNexus, preset B | 46 s | 2900 | Single channel, with channel aftertouch, CC 1 and pitch bend |
| `captures/qunexus/2026-12-18T16-32-52` | Keith McMillen QuNexus, preset C | 39 s | 2158 | One note per channel (2-14), aftertouch and CC 74 per note |
| `captures/qunexus/2026-12-18T16-33-26` | Keith McMillen QuNexus, preset D | 24 s | 1463 | Single channel (9), fixed velocity, a pair of CCs per key |
| `captures/keystep-37/2026-12-18T16-15-50` | Arturia KeyStep 37 | 48 s | 922 | Single channel; hand-played, then arpeggiator from 21.3 s |

The QuNexus presets are the ones on the device when it was recorded, which may
not be the factory presets.

## Format

Each capture is a `.csv` of messages and a `.toml` describing it.

CSV columns:

| Column | Meaning |
|---|---|
| `time` | Seconds since the capture started, taken when the message arrived |
| `port` | MIDI input port name |
| `type` | [mido](https://mido.readthedocs.io) message type: `note_on`, `note_off`, `control_change`, `aftertouch` (channel pressure), `polytouch` (poly pressure), `pitchwheel`, ... |
| `channel` | 1-16, as in IMPSY configs |
| `note`, `velocity`, `control`, `value`, `pitch` | Filled in where the message type has them; `pitch` is -8192 to 8191 |
| `hex` | The raw bytes |

MIDI clock and active sensing are left out.

The `.toml` records what the CSV can't: the device, its preset, whether an
arpeggiator or sequencer was running, and what was played. The `[observed]`
table is a summary written after looking at the data.

## Adding a capture

Captures are made with `examples/capture_midi.py` in the IMPSY repository:

```bash
poetry run python examples/capture_midi.py QuNexus
```

Play, press Ctrl-C, then copy the CSV from `midi_captures/` to
`captures/<device>/<timestamp>.csv` and write a `.toml` next to it. Note the
preset and arpeggiator state at the time: they change the data a lot and
can't be recovered reliably afterwards.

## Licence

The captures and documentation are © Charles Martin and released under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). See `LICENSE`.
