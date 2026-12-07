# Music-driven 3D Point Cloud

## Objective

Visualise music through the movement of a three-dimensional cube
consisting of 4096 randomly distributed points.

The cube has seven degrees of freedom:

- Scale.
- Rotation around three axes.
- Translation along three axes.

The objective is not to display the frequency spectrum literally,
but to make the cube behave like a physical object responding to
the music.

Keep the implementation small. Avoid sophisticated signal processing,
physics engines and unnecessary mathematical abstractions.

## Architecture

Three independent processes:

    Analyser
        |
        | Frequency energies
        v
    Choreographer
        |
        | Scale, rotation, origin
        v
    Renderer

The analyser knows nothing about geometry.
The choreographer knows nothing about audio formats or rendering.
The renderer knows nothing about music.

Each component can be developed and tested independently.

## 1. Analyser

Read an uncompressed PCM WAV file and perform frequency analysis
using a standard radix-2 Fast Fourier Transform (FFT).

Use the following initial parameters:

- Sample rate: obtained from the WAV header.
- FFT window: 4096 samples.
- Hop size: 512 samples.
- Window function: Hann.
- Stereo channels: combine their spectral energies.

At 44.1 kHz, this provides approximately 10.77 Hz frequency
resolution and 86 analysis frames per second.

Reduce the FFT output to six frequency bands:

| Frequency       | Musical characteristic |
|-----------------|------------------------|
| 20–60 Hz        | Sub-bass               |
| 60–150 Hz       | Kick drum              |
| 150–500 Hz      | Bass                   |
| 500–2000 Hz     | Midrange, synthesizers |
| 2000–6000 Hz    | Upper percussion       |
| 6000–16000 Hz   | Hi-hats, treble        |

Calculate the mean spectral power within each band. Apply
logarithmic compression and normalise each band independently
to a range of 0.0 to 1.0.

These frequency ranges are approximate musical characteristics,
not isolated instruments.

The output of the analyser is a sequence of six-element tuples,
each associated with a playback timestamp.

### Preprocessing

Since the music is prerecorded, the entire frequency analysis
can be performed before playback begins.

There is no requirement to perform the FFT in real time.

For a five-minute track, six 32-bit floating-point values at
86 analysis frames per second require approximately 620 kB
of storage, excluding timestamps and container overhead.

During playback, select or interpolate the frequency energies
according to the actual audio playback position. This avoids
accumulated synchronisation errors.

## 2. Choreographer

The choreographer interprets frequency energies as physical
movement.

Distinguish between two musical characteristics:

- Sustained energy, which drives continuous movement.
- Sudden increases in energy, which produce physical impulses.

### Frequency mapping

| Frequency band | Physical response                 |
|----------------|-----------------------------------|
| Sub-bass       | Overall size                      |
| Kick drum      | Sudden expansion and recoil       |
| Bass           | Rotation around X                 |
| Midrange       | Rotation around Y                 |
| Percussion     | Rotation around Z                 |
| Treble         | Small, rapid origin displacements |

These mappings are artistic choices and should be adjusted
experimentally against the actual music.

### Onset detection

Maintain a moving average of the energy in each frequency band.

    impulse = max(0, energy - average)

Update the moving average after calculating the impulse.

    average += alpha * (energy - average)

The difference between current energy and its recent average
provides a simple onset detector.

This is sufficient to distinguish a sudden kick drum impact
from sustained bass energy.

No dedicated beat detection or tempo estimation is necessary.

### Scale and translation

Model scale and each origin coordinate as a damped spring.

Implement a single reusable function:

    spring(position, velocity, target, stiffness, damping, dt):
        acceleration = stiffness * (target - position)
                       - damping * velocity

        velocity = velocity + acceleration * dt
        position = position + velocity * dt

        return (position, velocity)

Use four independent instances of this function:

- Scale.
- Origin X.
- Origin Y.
- Origin Z.

Sustained energy determines the target position.
Sudden increases in energy apply impulses to the velocity.

The spring supplies inertia, recoil and a gradual return
to equilibrium.

Keep the scale positive and constrain displacement to the
visible rendering volume.

### Rotation

Rotation requires an even simpler model.

Maintain an angle and angular velocity for each axis.

    velocity = velocity + torque * dt
    velocity = velocity * exp(-friction * dt)
    angle = angle + velocity * dt

Frequency energy supplies torque.
Friction gradually reduces angular velocity.

Use three independent instances of this mechanism.

There is no need for quaternions or a general-purpose
physics engine.

### Choreography

The following pseudocode illustrates an initial mapping
from normalised frequency energies to physical behaviour:

    scale_target = 1.0 + sub_bass * 0.8

    scale_velocity += kick_impulse * 2.0

    torque_x = bass * 0.4
    torque_y = midrange * 0.3
    torque_z = percussion * 0.2

    origin_x_target = treble * sin(time * 3.0)
    origin_y_target = treble * cos(time * 2.0)
    origin_z_target = kick * 0.3

The constants are illustrative starting values.

The direction of rotational torque may change in response
to musical onsets. Otherwise, sustained positive energy
will always drive rotation in the same direction.

All motion should be integrated using elapsed time rather
than assuming a particular rendering frame rate.

Keep the integration step small and bounded.

### Silence

When frequency energies approach zero:

- Scale returns to its original value.
- The origin returns to its original position.
- Rotation gradually comes to rest.

Silence should be visible as an absence of movement.

## 3. Renderer

Generate 4096 random three-dimensional coordinates once.

Never regenerate the coordinates during playback. The cube
should retain its identity throughout the music.

Each point is transformed using the existing renderer:

    point = origin + scale * rotation(original_point)

The renderer receives seven floating-point values:

    (scale, rotation_x, rotation_y, rotation_z,
     origin_x, origin_y, origin_z)

No additional rendering functionality is required.

## Music

Use a freely licensed hardcore techno track in PCM WAV format.

Download the track through the Makefile rather than including
it in the source repository.

Add the downloaded file to `.gitignore`.

A suitable track should contain pronounced kick drums,
sustained bass, distinct percussion and contrasting passages.

## Implementation Size

Approximate additional source code:

| Component                         | Lines   |
|-----------------------------------|---------|
| PCM WAV reader                    | 40–60   |
| Radix-2 FFT                       | 40–70   |
| Hann window and frequency bands   | 20–30   |
| Normalisation and onset detection | 15–25   |
| Motion primitives                 | 15–20   |
| Choreography                      | 15–25   |
| Total                             | 145–230 |

These estimates exclude existing rendering functionality,
audio playback, process communication and testing.

## Implementation Order

1. Implement the WAV reader.
2. Implement and verify the FFT using synthetic sine waves.
3. Reduce the spectrum to six normalised frequency energies.
4. Implement the damped spring and rotational motion functions.
5. Connect the choreographer to the existing renderer.
6. Synchronise the choreography with audio playback.
7. Adjust the choreography constants experimentally.

## Design Principle

The mathematical machinery should be generic, small and stable.
The choreography should be replaceable and easy to experiment with.

The kick drum should hit the cube like a hammer.
Sustained bass should make it swell.
Synthesizers should drive its rotation.
Percussion should knock it sideways.
Silence should make it come to rest.

No flashing colours, spectrum bars or additional visual effects.

Just music, movement and 4096 points.
