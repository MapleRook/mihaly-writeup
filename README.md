# Villain Monologue — Mihaly

Voice conversion pipeline to impersonate Mihaly from Ace Combat 7 (voiced by Will Decamp). Input is me reading the script. Output is the same script, rendered in Mihaly's voice.

## Hybrid, not pure TTS

I perform the monologue. Applio's RVC fork transforms my voice into Mihaly's. XTTS only generates a reference track so I know what the target delivery sounds like before I record.

Pure TTS couldn't carry the performance. I couldn't cross the register gap alone. The hybrid splits the problem.

## Pipeline

Five stages. Each stage is a separate script.

**1. Extract voice lines from the game.** `extract_mihaly_en.py` pulls English clips from AC7's AKPK audio banks. Ran into a header parser bug reading offsets at `pos-8` (previous entry) instead of `pos+12` (current entry). Fixing that recovered all the Mihaly clips. Uses `struct` and `subprocess` (vgmstream-cli for WEM→WAV conversion).

**2. Analyze the target voice.** `analyze_mihaly_en.py` runs parselmouth (Praat bindings) for F0, jitter, and HNR over every clip.

**3. Generate a reference track.** `generate_mihaly_tts.py` uses Coqui XTTS v2 to synthesize the script in a Mihaly-like voice. This never ships. It's a listening guide so I know what I'm aiming for before I record my own take.

**4. Voice conversion.** `convert_to_mihaly.py` runs Applio's RVC fork on torch. Training data: 137 clean Will Decamp English clips, 300 epochs, crepe for f0 extraction, contentvec for content embedding. The model takes my performance and reshapes it.

**5. Final production.** `final_production.py` uses numpy, soundfile, and scipy.signal. `scipy.signal.butter`/`sosfilt` for filters, raw numpy for synthesized static, engine hum, and radar tones. The atmosphere is built around the converted vocals, not applied as a generic chain on top.

## The cockpit filter confound

Every Mihaly clip in the game has a baked-in cockpit radio filter (bandpass 300-3400 Hz). That filter suppresses the vocal fundamental, which means raw parselmouth analysis of the clips reads a median F0 of 87 Hz. The true speaking pitch is higher, but we never nailed down by how much. There's no clean-mic source to recover from.

I handled this methodologically, not in code. The workaround: don't trust absolute Hz from the analyzed clips. Coach performance against relative pitch contours between clips (cold register, mid register, engaged register bands) instead of chasing a target number.

Worth naming because it was the kind of thing that would have wasted a week of tuning in the wrong direction.

## What this isn't

Not real-time. Not a generalist voice-cloning system. This is a study piece for a specific character and a specific voice actor. The pipeline works for Mihaly because I trained the model on Mihaly. Retargeting to another character would require new training data and a full retuning pass.
