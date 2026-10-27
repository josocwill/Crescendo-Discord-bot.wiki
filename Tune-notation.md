# Index
- Intro
- Basic notation
  - Notes
  - Rests
  - Note lengths
  - Polyphony
- Modifiers
  - Adding a modifier
  - Modifier list
    - Gain
    - Wave types
    - Tempo

# Intro
To create a tune you first need to know how to tell Crescendo what tune you want it to make. Here is the full guide (for now) on everything you can do with it!

# Basic notation
The most basic stuff you need to know to start working with Crescendo

## Notes
You probably want to start off by adding notes! Well look no further! To add notes add their names, separed by spaces, to the `tune` argument!

> 📖 **Example**\
> `/tune A B C D E F G`\
> [Output](https://github.com/user-attachments/files/34029038/text.wav) (This plays an **A minor** scale)

You can get higher or lower octaves by appending «'» for higher octaves or «,» for lower octaves. You can stack them, and even combine them, even though it is useless.

> 📖 **Example**\
> `/tune C, D, E, F, G, A B C D E F G A' B' C'`\
> TODO Add file (This plays two **C major** scales)

Flats and sharps can be added with `b` for flats and `#` or `s` for sharps. This is stackable too.

> 📖 **Example**\
> `/tune C D Ds F G Ab Cb C'`\
> TODO Add file (This plays a **C harmonic** scale)\
> `/tune C Css Csss Csssss Csssssss Cssssssss Csssssssssss Cssssssssssss`\
> This plays exactly the same

If you are picky, you can even choose the exact frequency in Hz of the notes, by typing a lowercase `f` followed by the frequency (you can still add flats, sharps and octaves to frequencies, too).

> 📖 **Example**\
> `/tune tune:f739.9 f554.4 f739.9 f554.4 f739.9 f554.4 f739.9 f554.4 f739.9 f554.4 f739.9 f554.4 bpm:220`\
> TODO Add file (This plays the first three beats of *Fallen Down* by **Toby Fox**)

## Rests
You can add one beat rests by writing an uppercase `R` anywhere.

## Note lengths
The length of a note or rest can be specified by writing the amount of beats it should last before the note or rest. It can also be a fraction and/or decimal number

> 📖 **Example**\
> `/tune tune:C' C' 1/2C' 0.5D' C' 1/2C' 1/2D' 1/2C' 1/2D' A'' F' C' C' 1/2C' 1/2D' C' 1/2C' 1/2D' 1/2C' 1/2D' A'' F' C' C' 1/2C' 1/2D' C' 1/2C' 1/2D' 1/2C' 1/2D' A'' F' C' C' 1/2C' 1/2D' C' As' D' F As' bpm:240` \
> TODO Add file (This plays four bars of *Sunset of Seven Suns* by **Toby Fox**)

## Polyphony
To play multiple notes at the same time, you can use `|` to play whatever is before it and whatever is after it at the same time.

> 📖 **Examples**\
> `/tune C | E | G | C'` will play a C Major 8 chord, while `/tune C E | G C'` will play C, then E and G simultaneously and then C'.

If one of the parts of the polyphony finishes before the other one, the tune won't continue until both are finished.

To have more than one note in a polyphony, use parentheses (`(` and `)`) to group notes.

> 📖 **Example**\
> `/tune (F F E E D D C) | (A' A' G G F F E) | (C' B' B' A' A' G G) | (E' G' D' C' C' B' C' D' E') F` will play *[F A' C' E'] [F A' B' G'] [E G B' D'] [E G A' C'] [D F A' C'] [D F G B'] [C E G C'] [D'] [E'] [F']*

# Modifiers
Modifiers alter the sound of the tune and can be added to a note, group of notes or to all notes following a certain point.

## Adding a modifier
### To a note
To add a modifier to a note, you must type the note followed by the modifier name and parameter if necessary.

> 📖 **Example**\
> `/tune Cg0.5 C`\
> `g` stands for **gain**, so this will play a *C* note at half the volume, followed by another *C* note at full volume.

### To a group
Pretty much the same as adding it to a note, but after a group to affect all of it.

> 📖 **Example** \
> `/tune C D E F (G A' B' C')g0.5` will play a C Major scale, the first half at full volume, and the second half at half the volume.

### To all notes following a certain point
By writing the modifier by itself, all notes following it will have it applied.

> 📖 **Example**\
> `/tune C D E F g0.5 G A' B' C'` will play a C Major scale, the first half at full volume, and the second half at half the volume.

## Volume (`g`)
Modifies the gain of the notes. Must not be negative. Default is `g1`

## Wave type (`w`)
If you are tired of the sine wave, you can change the wave type by using the wave type modifier. Can be `ws` for sine, `wh` for sawtooth, `wq` for square and `wt` for triangle.\
If after this modifier you add a number, instead of muting all wave types but the selected one, it will set the volume of the selected wave to the desired amount (i. e. `ws1 wq0.4` will set the volume of the sine wave to 1 and the volume of the square wave to 0.4). Defaults to `ws1 wh0 wq0 wt0`.

## Tempo (`t`)
Changes the tempo of the following notes or group. Defaults to the value given to the `bpm` argument. If unspecified, defaults to `120 BPM`