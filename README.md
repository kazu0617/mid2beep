# mid2beep
Play midi files on the motherboard speaker/buzzer

## Licence

Do whatever you want with this, just keep my pseudo associated with it.

## Prerequisite

* Have a speaker in your PC. I'm not talking about the one to listen to music, but the one that beeps when you do something wrong.
* Have `beep`, `midi2abc`, and `bc` installed (they should be in the repo of your Linux distro, the second under the name `abcmidi`)

## Install

Copy the script `mid2beep` in a folder in your `$PATH` (or any folder you want to run this script from), and make it executable (`chmod +x mid2beep`)

And that's all !

## Usage

`mid2beep` ships with good default values (I hope). So all you have to do is to run it with `mid2beep -m=/home/midifile.mid` and everything should be fine.

## Tips/Tricks/Traps

The program works the best with monophonic midi files. But you may be able to have something nice with polyphonic files too -- see the `--poly-mode` option below.

By default, the channel 1 is used. You can use the option `-c=n` or `--channel=n` to choose the channel you want, or `-c=all` (`--channel=all`) to mix every channel together.
To see the available channels, you might want to use the `-i` or `--info` option, that prints some infos about the file you are trying to use, including a list of all channels.
If you want to script it, all that output of infos might not suit you. You can disable the progress info with `-p` or `--noprogress`, and you can disable the output of the `beep` command using `-b` or `--hidebeep`. Or maybe, you are working on a piece, and so, you don't want to listen to each iteration, so you can disable the sound by using `-q` or `--quiet`.
Finally, maybe the tune doesn't have the right speed to your ears. It should automagically detect the right speed, but you might want to adjust the speed manually. In that case, use `-s=n` or `--speed=n`. Note that `n` isn't necessarily an integer (eg. 0.5 is half speed)

## Polyphony (`--poly-mode`)

The PC speaker is a single-tone device, so true chords are physically impossible. `--poly-mode=MODE` selects how simultaneous notes get collapsed down to a monophonic stream:

| Mode      | Behavior                                                                                       |
|-----------|------------------------------------------------------------------------------------------------|
| `single`  | Original behavior: keep the first note that starts at each tick, drop the rest.                |
| `highest` | Always keep the highest active note. Good for melody-on-top tunes.                             |
| `nearest` | Among active notes, keep the one closest to the previously emitted note. Smoothest contour.    |
| `arp`     | Cycle through every active note as a fast arpeggio (slice length = `--arp-slice-ms`, default 30 ms). Sounds like a "buzzy chord". |
| `smart`   | (default) `nearest` for short slices (< 60 ms), weighted arpeggio for longer ones. Top note is favored so the melody stays audible. |

Useful related flags:
- `--arp-slice-ms=N` -- arpeggio slice in ms for `arp`/`smart`. Try `15` for a more chord-like buzz, `40` for a clearer arpeggio.
- `--exclude-drums` -- drop General-MIDI channel 10 (drums). Often essential when using `-c=all`.

Example:
```
mid2beep -m=song.mid -c=all --exclude-drums --poly-mode=smart --arp-slice-ms=20
```

### Note on default behavior change
Older versions implicitly used what is now called `single`. The new default is `smart`, which generally sounds better on polyphonic input. If you depend on the old behavior, pass `--poly-mode=single`.

The new pipeline also computes timing/frequency in `awk` instead of spawning `bc` per note, so conversion is much faster and slightly more numerically accurate (sub-millisecond differences in note lengths -- inaudible, but the output will not be byte-identical to old runs).
