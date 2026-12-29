# How to run measure_voice.py

## Install
`pip install numpy scipy soundfile librosa` (all from PyPI). ffmpeg must be on the system for m4a or mp3 files.
For the optional reading check: `pip install torch transformers`, and pass `--asr-model` with a CTC speech-recognition model for the user's language from Hugging Face (for example a wav2vec2 model fine-tuned for that language). Check the model's license first, and tell the user which model you will download.

## Files
- `script.txt`: one sentence per line. The n-th non-empty line is sentence n.
- `ref/`: the user's recording, one file per sentence (`01.wav`, `02.wav`, ...). Several takes: `01_a.wav`, `01_b.wav`.
- `cand/`: AI takes, named the same way (`01.wav`, or `01_1.wav`, `01_2.wav`).
- If the user recorded the whole script in one file, cut it first with `split`. It cuts at the longest pauses, so the user should leave about 2 seconds between sentences. Listen to a few files to check them.

## Commands
- `split --audio FILE --script script.txt --out ref --take a`
- `compare --script script.txt --ref ref --cand cand --out report --unit char|word [--asr-model ID] [--only 3,5]`
- `voices FILE ... [--text "the sentence"] [--unit char|word]`

Use `--unit char` for languages written without spaces between words (Japanese, Chinese, Thai), and `--unit word` otherwise. Lower `--fmin` or raise `--fmax` (default 60 to 700 Hz) only if the voice is unusually low or high.

## What the report means
- `report.json`: per sentence, the user's numbers and every AI take, best take first.
- `sentences.csv`: one row per AI take. `score` ranks takes (higher is closer); `speed_vs_user` above 1 means the AI take is faster; `end_slope` below 0 means the sentence ends falling.
- `windows.csv`: 0.2-second stretches where the AI pitch differs from the user's by 2.5 semitones or more. `habit` is true when all the user's takes agree there, so the difference is worth fixing first.
- Pitch is always in semitones from each speaker's own middle, so a higher or lower voice can still be compared.
- The reading check lists changed, missing and added characters or words. Recognition can write a correct reading another way, so listen before changing anything.
- The numbers are measurements, not a verdict. The user decides by ear.
