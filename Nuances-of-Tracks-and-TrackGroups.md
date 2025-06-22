# Why This Matters

It's to give you (the dev) control over how loud different types of audio are relative to each other, thus able to fulfill use cases like [those outlined here.](https://github.com/CG-Tespy/Myceliaudio/wiki/Use-Case-Examples)

# Separation of Audio Types
By default, the system separates these:

    • Background Music
    • Sound Effects
    • Voice

With one TrackGroup for each. As the name implies, they work with their own bunches of Tracks. This means that...

    • Track 0 in Background Music is different than Track 0 in Sound Effects
    • Track 1 in Voice is different than Track 1 in Background Music
    • So on, so forth

Think of it like having separate playlists: one for chill background tunes, another for your explosive sound effects, and a dedicated one for voiceovers. This way, Track 0 in BG Music isn’t trying to steal the show from Track 0 in Sound FX. Each gets its own spotlight.

Now you may be asking "Why Multiple Different Groups? Why not just have one with all the tracks?" As I said before: to give you control over the different audio types' volumes. It’d be hard to do that without splitting things into different categories. As for changing the volume of one group while leaving the others alone, you can just call VolumeManager’s SetTrackGroupVolume function. As opposed to the SetTrackVolume function from before.

# How Does SetTrackGroupVolume Affect The Individual Tracks?

It affects the actual volumes that they go by. The formula is this:
trackGroupVol * (indivTrackVol / 100) = **indivTrackRealVol**

Yeah, formulas can be a bit dry. Just think of it as the secret recipe to the audio mixing you need (no chef's hat required!). Here are some examples:

| Track Group    | Group Volume | Track Volume | Track's Final/Real Vol           |
| -------------- | ------------ | ------------ | -------------------------------- |
| BG Music       | 80           | 0            | 80 * (0 / 100) = 0 (Total silence. Sometimes just what you need.)            |
| Sound FX       | 70           | 100          | 70 * (100 / 100) = 70            |
| Voice          | 0            | 100          | 0 * (100 / 100) = 0 (Is the voice acting that bad?)             |
| BG Music       | 100          | 50           | 100 * (50 / 100) = 50 (Classic middle ground.)          |
| Voice          | 64           | 80           | 50 * (50 / 100) = 25             |

Friendly reminder: We're going on a scale of 0 for silent to 100 for max.

# Master Volume

Think of this as a master knob that lets you affect all the volume types at once. You can calculate things like so:

masterVol * (groupVol / 100) = **groupRealVol**

| Track Group    | Master Volume | Group Volume | Group's Final/Real Vol          |
| -------------- | ------------ | ------------ | -------------------------------- |
| BG Music       | 100          | 100          | 100 * (100 / 100) = 100 (Maxed out! Soundtrack's a banger!)            |
| Sound FX       | 64           | 50           | 64 * (50 / 100) = 32             |
| Voice          | 80           | 100          | 100 * (80 / 100) = 80 

And there you go! Now you've got the gist of how shifting different audio type volumes works. Now go forth and use thy newfound powers to add that punch thy audio always needed!