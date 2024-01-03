The Enigma "Sound Manager" can be found using: `local sound = enigma.managers.sound`

# Functions

| Function                    | Parameters                                    | Output | Notes                                                                                        |
|-----------------------------|-----------------------------------------------|--------|----------------------------------------------------------------------------------------------|
| `sound:trigger`             | `event_name` (string)                         |        | Returns output from WwiseWorld.trigger_event (see Stingray docs)<br><br>Same as `trigger_2D` |
| `sound:trigger_2D`          | `event_name` (string)                         |        | Returns output from WwiseWorld.trigger_event (see Stingray docs)<br><br>Same as `trigger`    |
| `sound:trigger_at_position` | `event_name` (string)<br>`position` (Vector3) |        | Returns output from WwiseWorld.trigger_event (see Stingray docs)                             |
| `sound:trigger_at_unit`     | `event_name` (string)<br>`unit` (Unit)        |        | Returns output from WwiseWorld.trigger_event (see Stingray docs)                             |