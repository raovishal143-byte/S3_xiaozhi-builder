# Hey Max volume upgrade

This branch builds the isolated `feature/hey-max-volume-upgrade` firmware source branch.

The Hey Max board uses a board-guarded 1.5x rational soft-knee PCM gain in `NoAudioCodec::Write()`, before 32-bit I2S packing. The original 0-100 output volume setting is preserved. Non-Hey-Max boards retain the original linear path.

No GPIO, I2S pin, microphone, wake-word, session timing, LED, or sample-rate changes are intended. Build #181 remains untouched.
