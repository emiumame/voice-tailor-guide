# How to run measure_voice.py

## What it needs
- Open-source Python libraries with permissive licenses that read audio files (wav, flac, ogg, and also m4a or mp3) and measure pitch, loudness and pauses. The program's own code shows which ones it loads. Before the first run, Claude checks that they are in its code environment and sets up any that are missing.
- For the optional reading check only: the libraries that run a speech-recognition model, and a CTC speech-recognition model made for the user's language from Hugging Face, named with `--asr-model`. Claude looks for a model that fits the language, checks its license, and tells the user which model it will use before fetching it.

## Files
- `script.txt`: one sentence per line. The n-th non-empty line is sentence n.
- `ref/`: the user's recording, one file per sentence (`01.wav`, `02.wav`, ...). Several takes: `01_a.wav`, `01_b.wav`.
- `cand/`: AI takes, named the same way (`01.wav`, or `01_1.wav`, `01_2.wav`).
- If the user recorded the whole script in one file, cut it first with `split`. It cuts at the longest pauses, so the user should leave about 2 seconds between sentences. Listen to a few files to check them.

## Values to pass
The program has three modes. Name the mode first, then its values.
1. `split`: cuts one long recording into one file per sentence. Values: `--audio` (the recording), `--script`, `--out` (the folder, such as `ref`) and `--take` (a letter for this take, such as `a`).
2. `compare`: compares the AI takes with the user's reading. Values: `--script`, `--ref`, `--cand`, `--out` (such as `report`) and `--unit` (`char` or `word`). Optional: `--asr-model` (a model id), `--only` (sentence numbers, such as `3,5`), `--fmin` and `--fmax`.
3. `voices`: describes a few candidate voices reading the same sentence (speed, pitch range, pauses). Values: the audio files, and optionally `--text` (the sentence) and `--unit`.

Use `--unit char` for languages written without spaces between words (Japanese, Chinese, Thai), and `--unit word` otherwise. Lower `--fmin` or raise `--fmax` (default 60 to 700 Hz) only if the voice is unusually low or high.

## What the report means
- `report.json`: per sentence, the user's numbers and every AI take, best take first.
- `sentences.csv`: one row per AI take. `score` ranks takes (higher is closer); `speed_vs_user` above 1 means the AI take is faster; `end_slope` below 0 means the sentence ends falling.
- `windows.csv`: 0.2-second stretches where the AI pitch differs from the user's by 2.5 semitones or more. `habit` is true when all the user's takes agree there, so the difference is worth fixing first.
- Pitch is always in semitones from each speaker's own middle, so a higher or lower voice can still be compared.
- The reading check lists changed, missing and added characters or words. Recognition can write a correct reading another way, so listen before changing anything.
- The numbers are measurements, not a verdict. The user decides by ear.
