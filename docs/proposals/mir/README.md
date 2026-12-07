# MIR: the 3D demo moved by music

A hypothetical extension of the 3D demo, [`demo/plot.ern`](../../../demo/plot.ern). MIR stands for Music Information Retrieval: reading what a piece of music does, here the energy of six frequency bands over time, from its recording.

Where the demo turns and pulses its cube of 4096 points by the frame's count, the extension would move the same cube by a track's music, through three processes: an analyzer that reduces a WAV file to six band energies by an FFT, a choreographer that turns them into scale, rotation and origin with springs and friction, and the demo's renderer. [`proposal.md`](proposal.md) describes it.

Read against the demo and `CLAUDE.md`, the proposal is sound, and leaves these open:

- The demo's points have w 0, so the origin is added as the demo adds its camera, a product with a row of ones made by `Matrix.constant`, and not by a translation in the 4 by 4 transform; the demo's `motion` becomes a function of the seven values, a small change to the renderer the proposal calls existing.
- Ernest plays no sound: playback is an external player, and the position the proposal synchronizes to is the clock since that player started.
- A WAV reader and a radix-2 FFT are a published format and a general-purpose engine, a library's work by `CLAUDE.md`: whether each becomes a library, a dependency or an ask of Ernest is decided when the extension is taken up.
- The reader's size holds for 16-bit PCM; another sample format is refused. The FFTs of a whole track, one per hop, are worth timing in Ernest before the analysis is planned to run at each start rather than once.

Nothing here is decided or planned, and nothing in this directory is authoritative ([`docs/README.md`](../../README.md)).
