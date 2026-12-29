# measure_voice.py source

This is the full source of `measure_voice.py`, as readable Python. It measures audio and never makes or changes the voice.

Before the first use in a chat, save the code block below, unchanged, as `measure_voice.py` in your own working folder, tell the user in one line that you are saving and running it, and run only that saved copy.

```python
# measure_voice.py - compare a user's own reading with AI voice takes, sentence by sentence.
#
# Part of Voice Tailor. Licensed under the Apache License, Version 2.0.
#
# What it does
#   It never makes or changes audio. It only measures. It reads the user's
#   recording(s) and the AI takes of the same script, and reports, per
#   sentence, how the AI take differs from the user's way of speaking:
#     1 reading (only with --asr-model)   2 rise and fall of pitch
#     3 start of the sentence             4 breaks inside the sentence
#     5 end of the sentence               6 pauses
#     7 speed                             8 consistency (habit vs wobble)
#     9 spikes (one sound much higher or louder than its neighbours)
#   Pitch is always compared as the distance in semitones from each
#   speaker's own middle (median), never as absolute Hz.
#
# Where it runs
#   Claude's code execution environment (Linux, Python 3.10+, CPU only).
#   It uses a few open-source Python libraries with permissive licenses that
#   read audio and measure pitch; the import lines below show which. Claude
#   sets up any that are missing in its code environment. The optional
#   reading check (--asr-model) also loads a CTC speech-recognition model
#   from Hugging Face, which also gives a finer alignment.
#   Nothing is sent anywhere. Only the files it is given are read.
#
# Files
#   script.txt   one sentence per line (empty lines are skipped; the n-th
#                non-empty line is sentence n, counted from 1)
#   ref/         the user's recording, one file per sentence: 01.wav, 02.wav ...
#                Several takes of a sentence: 01_a.wav, 01_b.wav ...
#   cand/        AI takes, named the same way: 01.wav, or 01_1.wav, 01_2.wav ...
#   wav, flac and ogg are read directly; m4a, mp3 and others through a
#   Python audio decoding library.
#
# Modes
#   split    cuts one long recording into one file per sentence, at its
#            longest pauses. Values: --audio (the recording), --script,
#            --out (folder) and --take (a letter for this take).
#   compare  compares the AI takes with the user's reading. Values: --script,
#            --ref, --cand and --out; optional --unit, --asr-model (a model
#            id), --only (sentence numbers such as 3,5), --fmin and --fmax
#            (default 60 and 700 Hz).
#   voices   describes a few candidate voices reading the same sentence
#            (speed, pitch range, pauses). Values: the audio files, and
#            optional --text (the sentence) and --unit.
#
#   --unit char  counts characters (for languages written without spaces,
#                such as Japanese, Chinese or Thai); --unit word counts words.
#
# Output (compare)
#   report/report.json   everything, per sentence and per take
#   report/sentences.csv one row per AI take, best take first for each sentence
#   report/windows.csv   short stretches where the pitch of the AI take differs
#                        from the user's, marked "habit" when all the user's takes agree
#
# Reading the numbers honestly
#   These are measurements, not a verdict. The user decides by ear. A small
#   number does not mean a take "sounds natural", and speech recognition can
#   write a correct reading in another way.

import argparse
import csv
import difflib
import json
import os
import re
import sys
import unicodedata

import numpy as np

SR = 16000          # analysis sample rate
HOP = 160           # 10 ms frames
FRAME_S = HOP / SR


def need(mod, lib_name=None):
    try:
        return __import__(mod)
    except ImportError:
        sys.exit(f"The Python library '{lib_name or mod}' is missing. Add it to the code environment and run this again.")


sf = need("soundfile")
librosa = need("librosa")
from scipy.ndimage import median_filter  # noqa: E402


# ---------- audio ----------

def decode_other(path):
    """Read m4a, mp3 and other formats with a Python audio decoding library."""
    av = need("av")
    chunks = []
    try:
        with av.open(path) as box:
            stream = box.streams.audio[0]
            to_mono = av.AudioResampler(format="flt", layout="mono", rate=SR)
            for frame in box.decode(stream):
                for part in to_mono.resample(frame):
                    chunks.append(part.to_ndarray().reshape(-1))
            for part in to_mono.resample(None):
                chunks.append(part.to_ndarray().reshape(-1))
    except Exception as err:
        sys.exit(f"Cannot read {path} ({err}). Save it as wav, flac or ogg and try again.")
    if not chunks:
        sys.exit(f"Cannot read {path}: no sound was found in it.")
    return np.concatenate(chunks)


def load(path):
    """Read any audio file as mono float32 at 16 kHz."""
    try:
        y, sr = sf.read(path, always_2d=True)
        y = y.mean(axis=1)
    except Exception:
        y, sr = decode_other(path), SR
    y = y.astype(np.float32)
    if sr != SR:
        y = librosa.resample(y, orig_sr=sr, target_sr=SR)
    return y


def frame_db(y):
    rms = librosa.feature.rms(y=y, frame_length=400, hop_length=HOP, center=True)[0]
    return 20 * np.log10(rms + 1e-7)


def speech_mask(db, floor=35.0):
    return db > (np.percentile(db, 95) - floor)


def trim(y):
    """Cut leading and trailing silence, keeping a short margin."""
    db = frame_db(y)
    on = np.where(speech_mask(db))[0]
    if len(on) == 0:
        return y, 0.0, 0.0
    a = max(0, on[0] * HOP - 1600)
    b = min(len(y), (on[-1] + 1) * HOP + 3200)
    return y[a:b], a / SR, (len(y) - b) / SR


def pauses(db, min_s=0.15):
    """Silent stretches inside the speech, as (start_s, end_s)."""
    sp = speech_mask(db)
    idx = np.where(sp)[0]
    if len(idx) == 0:
        return []
    out, i, n = [], idx[0], idx[-1]
    while i <= n:
        if not sp[i]:
            j = i
            while j <= n and not sp[j]:
                j += 1
            if (j - i) * FRAME_S >= min_s:
                out.append((i * FRAME_S, j * FRAME_S))
            i = j
        else:
            i += 1
    return out


def pitch(y, fmin, fmax):
    f0, voiced, _ = librosa.pyin(y, fmin=fmin, fmax=fmax, sr=SR, frame_length=1024, hop_length=HOP)
    f0 = np.where(voiced, f0, np.nan)
    v = f0[~np.isnan(f0)]
    if len(v) < 5:
        return np.full_like(f0, np.nan), float("nan")
    med = float(np.median(v))
    return 12 * np.log2(f0 / med), med        # semitones from the speaker's own middle


def mfcc(y):
    m = librosa.feature.mfcc(y=y, sr=SR, n_mfcc=20, hop_length=HOP, n_fft=512)
    m = (m - m.mean(axis=1, keepdims=True)) / (m.std(axis=1, keepdims=True) + 1e-6)
    return m


def analyse(path, fmin, fmax):
    y, lead, tail = trim(load(path))
    st, med = pitch(y, fmin, fmax)
    db = frame_db(y)
    n = min(len(st), len(db))
    return dict(path=path, y=y, st=st[:n], db=db[:n], med_hz=med, lead_s=lead, tail_s=tail,
                pauses=pauses(db[:n]), dur=len(y) / SR)


# ---------- alignment ----------

def dtw_map(a, b):
    """Map each frame of a (reference) to a frame of b (candidate) with MFCC + DTW."""
    D, wp = librosa.sequence.dtw(X=mfcc(a["y"]), Y=mfcc(b["y"]), metric="cosine")
    wp = wp[::-1]
    na = min(len(a["st"]), D.shape[0])
    m = np.zeros(na, dtype=int)
    for i, j in wp:
        if i < na:
            m[i] = j
    cost = float(D[-1, -1] / len(wp))
    return np.minimum(m, len(b["st"]) - 1), cost


# ---------- optional speech recognition (CTC) ----------

class ASR:
    def __init__(self, model_id):
        torch = need("torch")
        tr = need("transformers")
        self.torch = torch
        self.proc = tr.AutoProcessor.from_pretrained(model_id)
        self.model = tr.AutoModelForCTC.from_pretrained(model_id).train(False)

    def text(self, y):
        with self.torch.no_grad():
            x = self.proc(y, sampling_rate=SR, return_tensors="pt").input_values
            ids = self.model(x).logits.argmax(-1)
        return self.proc.batch_decode(ids)[0]


def norm_text(s, unit):
    s = unicodedata.normalize("NFKC", s).lower()
    s = "".join(c for c in s if not unicodedata.category(c).startswith(("P", "S")))
    return s.split() if unit == "word" else [c for c in s if not c.isspace()]


def reading_diff(expected, heard, unit):
    e, h = norm_text(expected, unit), norm_text(heard, unit)
    out = []
    for op, i1, i2, j1, j2 in difflib.SequenceMatcher(a=e, b=h, autojunk=False).get_opcodes():
        if op != "equal":
            sep = " " if unit == "word" else ""
            out.append(dict(kind={"replace": "changed", "delete": "missing", "insert": "added"}[op],
                            expected=sep.join(e[i1:i2]), heard=sep.join(h[j1:j2])))
    err = sum(max(d["expected"].count(" ") + 1 if unit == "word" and d["expected"] else len(d["expected"]),
                  d["heard"].count(" ") + 1 if unit == "word" and d["heard"] else len(d["heard"])) for d in out)
    return out, round(err / max(1, len(e)), 3)


# ---------- the nine items ----------

def units(text, unit):
    return len(norm_text(text, unit))


def speech_s(a):
    return max(0.05, a["dur"] - sum(e - s for s, e in a["pauses"]) - 0.3)


def voiced_slice(st, s, e):
    a, b = int(s / FRAME_S), int(e / FRAME_S)
    v = st[max(0, a):max(0, b)]
    return v[~np.isnan(v)]


def first_voiced_s(st):
    idx = np.where(~np.isnan(st))[0]
    return idx[0] * FRAME_S if len(idx) else 0.0


def last_voiced_s(st):
    idx = np.where(~np.isnan(st))[0]
    return (idx[-1] + 1) * FRAME_S if len(idx) else 0.0


def start_of(a):
    t = first_voiced_s(a["st"])
    v = voiced_slice(a["st"], t, t + 0.2)
    sp = np.where(speech_mask(a["db"]))[0]
    e0 = a["db"][sp[:20]].mean() - np.median(a["db"][sp]) if len(sp) else np.nan
    return dict(pitch_st=r1(np.median(v)) if len(v) else None, loudness_db=r1(e0))


def end_of(a):
    t = last_voiced_s(a["st"])
    v = voiced_slice(a["st"], t - 0.3, t)
    if len(v) < 5:
        return dict(level_st=None, slope_st_per_s=None)
    x = np.arange(len(v)) * FRAME_S
    return dict(level_st=r1(np.median(v[-8:])), slope_st_per_s=r1(np.polyfit(x, v, 1)[0]))


def breaks_of(a):
    out = []
    for s, e in a["pauses"]:
        last = voiced_slice(a["st"], s - 0.15, s)
        before = voiced_slice(a["st"], s - 0.45, s - 0.15)
        rise = float(np.median(last) - np.median(before)) if len(last) >= 3 and len(before) >= 3 else None
        out.append(dict(at_s=r2(s), pause_s=r2(e - s), rise_st=r1(rise)))
    return out


def spikes_of(a):
    out = []
    st = a["st"]
    filled = np.where(np.isnan(st), np.nanmedian(st) if np.any(~np.isnan(st)) else 0, st)
    loc = median_filter(filled, size=41)
    dloc = median_filter(a["db"], size=41)
    for i in range(len(st)):
        hi_p = not np.isnan(st[i]) and st[i] - loc[i] > 3.0
        hi_e = a["db"][i] - dloc[i] > 9.0 and a["db"][i] > np.percentile(a["db"], 97) - 1.0
        if hi_p or hi_e:
            t = i * FRAME_S
            if out and t - out[-1]["at_s"] < 0.15:
                continue
            out.append(dict(at_s=r2(t), pitch=bool(hi_p), loudness=bool(hi_e)))
    return out[:20]


def contour_compare(ref, cand, m):
    """Pitch of the AI take mapped onto the user's timeline."""
    n = len(m)
    c = cand["st"][m]
    r = ref["st"][:n]
    ok = ~np.isnan(c) & ~np.isnan(r)
    cor = float(np.corrcoef(r[ok], c[ok])[0, 1]) if ok.sum() > 10 else float("nan")
    return r, c, ok, cor


def windows(ref_takes, cand, maps, size_s=0.2):
    """Compare in short stretches of the first user take; mark stretches where all user takes agree."""
    base = ref_takes[0]
    r0, c0, ok0, _ = contour_compare(base, cand, maps[0])
    step = int(size_s / FRAME_S)
    out = []
    # map other user takes onto the first take
    others = []
    for t in ref_takes[1:]:
        m, _ = dtw_map(base, t)
        others.append(t["st"][m])
    for a in range(0, len(r0), step):
        b = min(len(r0), a + step)
        rv, cv = r0[a:b], c0[a:b]
        okk = ~np.isnan(rv) & ~np.isnan(cv)
        if okk.sum() < 5:
            continue
        diff = float(np.median(cv[okk]) - np.median(rv[okk]))
        takes = [float(np.nanmedian(o[a:b])) for o in others if np.sum(~np.isnan(o[a:b])) >= 5]
        allv = [float(np.median(rv[okk]))] + takes
        agree = len(allv) > 1 and (max(allv) - min(allv)) < 2.0
        out.append(dict(user_s=r2(a * FRAME_S), ai_s=r2(maps[0][a] * FRAME_S), diff_st=r1(diff),
                        user_takes=len(allv), habit=bool(agree), flag=abs(diff) >= 2.5))
    return out


def r1(x):
    return None if x is None or (isinstance(x, float) and np.isnan(x)) else round(float(x), 1)


def r2(x):
    return None if x is None or (isinstance(x, float) and np.isnan(x)) else round(float(x), 2)


# ---------- commands ----------

def read_script(path):
    with open(path, encoding="utf-8") as f:
        return [ln.strip() for ln in f if ln.strip()]


def files_for(folder, n):
    pat = re.compile(r"0*" + str(n) + r"(?:_([^.]+))?\.[A-Za-z0-9]+")
    out = []
    for name in sorted(os.listdir(folder)):
        mm = pat.fullmatch(name)
        if mm:
            out.append((mm.group(1) or "", os.path.join(folder, name)))
    return out


def cmd_split(a):
    lines = read_script(a.script)
    y = load(a.audio)
    db = frame_db(y)
    ps = pauses(db, min_s=a.min_pause)
    need_cuts = len(lines) - 1
    if len(ps) < need_cuts:
        sys.exit(f"Found {len(ps)} pauses of {a.min_pause} s or more, but the script has {len(lines)} sentences. "
                 "Leave about 2 seconds between sentences, or lower --min-pause.")
    cuts = sorted(sorted(ps, key=lambda p: p[1] - p[0], reverse=True)[:need_cuts])
    os.makedirs(a.out, exist_ok=True)
    bounds = [0.0] + [(s + e) / 2 for s, e in cuts] + [len(y) / SR]
    suffix = f"_{a.take}" if a.take else ""
    for k in range(len(lines)):
        seg = y[int(bounds[k] * SR):int(bounds[k + 1] * SR)]
        seg, _, _ = trim(seg)
        path = os.path.join(a.out, f"{k + 1:02d}{suffix}.wav")
        sf.write(path, seg, SR)
        print(f"{k + 1:02d}  {len(seg) / SR:5.2f} s  {lines[k][:40]}")
    print(f"Wrote {len(lines)} files to {a.out}. Listen to a few to check each file holds the right sentence.")


def cmd_voices(a):
    rows = []
    for p in a.files:
        x = analyse(p, a.fmin, a.fmax)
        st = x["st"][~np.isnan(x["st"])]
        row = dict(file=os.path.basename(p), middle_hz=r1(x["med_hz"]),
                   pitch_range_st=r1(np.percentile(st, 90) - np.percentile(st, 10)) if len(st) else None,
                   seconds=r2(x["dur"]), pauses=len(x["pauses"]))
        if a.text:
            row["speed_units_per_s"] = r2(units(a.text, a.unit) / speech_s(x))
        rows.append(row)
    keys = list(rows[0].keys())
    print("\t".join(keys))
    for r in rows:
        print("\t".join("" if r[k] is None else str(r[k]) for k in keys))
    print("These numbers describe each voice. The user listens and chooses.")


def cmd_compare(a):
    lines = read_script(a.script)
    only = {int(x) for x in a.only.split(",")} if a.only else None
    asr = ASR(a.asr_model) if a.asr_model else None
    os.makedirs(a.out, exist_ok=True)
    report, srows, wrows = [], [], []
    for n, text in enumerate(lines, 1):
        if only and n not in only:
            continue
        refs = files_for(a.ref, n)
        cands = files_for(a.cand, n)
        if not refs or not cands:
            print(f"{n:02d}  skipped: no user recording or no AI take")
            continue
        R = [analyse(p, a.fmin, a.fmax) for _, p in refs]
        u = units(text, a.unit)
        ref_sum = dict(
            takes=[os.path.basename(x["path"]) for x in R], middle_hz=r1(R[0]["med_hz"]),
            speed_units_per_s=r2(np.mean([u / speech_s(x) for x in R])),
            start=start_of(R[0]), end=end_of(R[0]), breaks=breaks_of(R[0]))
        if asr:
            heard = asr.text(R[0]["y"])
            ref_sum["reading"] = dict(heard=heard, differences=reading_diff(text, heard, a.unit)[0])
        takes = []
        for tag, p in cands:
            C = analyse(p, a.fmin, a.fmax)
            maps, costs = [], []
            for x in R:
                m, cost = dtw_map(x, C)
                maps.append(m)
                costs.append(cost)
            _, _, _, cor = contour_compare(R[0], C, maps[0])
            wins = windows(R, C, maps)
            sp_c = u / speech_s(C)
            item = dict(
                file=os.path.basename(p), take=tag, middle_hz=r1(C["med_hz"]),
                rise_and_fall=dict(correlation=r2(cor), align_cost=r2(costs[0]),
                                   flagged=[w for w in wins if w["flag"]]),
                start=start_of(C), end=end_of(C), breaks=breaks_of(C),
                pauses=dict(inside_s=[r2(e - s) for s, e in C["pauses"]],
                            user_inside_s=[r2(e - s) for s, e in R[0]["pauses"]],
                            lead_s=r2(C["lead_s"]), tail_s=r2(C["tail_s"])),
                speed=dict(units_per_s=r2(sp_c), vs_user=r2(sp_c / max(1e-6, ref_sum["speed_units_per_s"]))),
                spikes=spikes_of(C))
            if asr:
                heard = asr.text(C["y"])
                diffs, err = reading_diff(text, heard, a.unit)
                item["reading"] = dict(heard=heard, differences=diffs, error_rate=err,
                                       note="Recognition can write a correct reading another way. Listen before changing.")
            item["score"] = round((0 if np.isnan(cor) else cor) - costs[0]
                                  - (item["reading"]["error_rate"] if asr else 0), 3)
            for w in wins:
                if w["flag"]:
                    wrows.append(dict(sentence=n, ai_file=item["file"], **w))
            takes.append(item)
        takes.sort(key=lambda t: -t["score"])
        report.append(dict(sentence=n, text=text, user=ref_sum, ai_takes=takes, best_take=takes[0]["file"]))
        for t in takes:
            srows.append(dict(
                sentence=n, ai_file=t["file"], score=t["score"],
                reading_error=t.get("reading", {}).get("error_rate", ""),
                pitch_correlation=t["rise_and_fall"]["correlation"], flagged_stretches=len(t["rise_and_fall"]["flagged"]),
                start_pitch_st=t["start"]["pitch_st"], user_start_pitch_st=ref_sum["start"]["pitch_st"],
                end_slope=t["end"]["slope_st_per_s"], user_end_slope=ref_sum["end"]["slope_st_per_s"],
                speed_vs_user=t["speed"]["vs_user"], ai_pauses=" ".join(map(str, t["pauses"]["inside_s"])),
                user_pauses=" ".join(map(str, t["pauses"]["user_inside_s"])), spikes=len(t["spikes"])))
        b = takes[0]
        print(f"{n:02d}  best {b['file']}  corr {b['rise_and_fall']['correlation']}  "
              f"flagged {len(b['rise_and_fall']['flagged'])}  speed x{b['speed']['vs_user']}  spikes {len(b['spikes'])}")
    meta = dict(tool="measure_voice", unit=a.unit, asr_model=a.asr_model,
                pitch="semitones from each speaker's own median",
                habit="a stretch is 'habit' when all the user's takes agree within 2 semitones",
                consistency="item 8: user takes are compared with each other (habit vs wobble); "
                            "the same word across sentences is checked by listening, or by the reading check with --asr-model")
    with open(os.path.join(a.out, "report.json"), "w", encoding="utf-8") as f:
        json.dump(dict(meta=meta, sentences=report), f, ensure_ascii=False, indent=1)
    write_csv(os.path.join(a.out, "sentences.csv"), srows)
    write_csv(os.path.join(a.out, "windows.csv"), wrows)
    print(f"Wrote report.json, sentences.csv and windows.csv to {a.out}")


def write_csv(path, rows):
    with open(path, "w", newline="", encoding="utf-8") as f:
        if not rows:
            f.write("")
            return
        w = csv.DictWriter(f, fieldnames=list(rows[0].keys()))
        w.writeheader()
        w.writerows(rows)


def main():
    p = argparse.ArgumentParser(description="Measure how AI voice takes differ from the user's own reading.")
    sub = p.add_subparsers(dest="cmd", required=True)
    sp = sub.add_parser("split", help="cut one long recording into one file per sentence")
    sp.add_argument("--audio", required=True)
    sp.add_argument("--script", required=True)
    sp.add_argument("--out", required=True)
    sp.add_argument("--take", default="", help="take name added to each file, such as a or b")
    sp.add_argument("--min-pause", type=float, default=0.6)
    cp = sub.add_parser("compare", help="compare AI takes with the user's recording")
    cp.add_argument("--script", required=True)
    cp.add_argument("--ref", required=True)
    cp.add_argument("--cand", required=True)
    cp.add_argument("--out", required=True)
    cp.add_argument("--unit", choices=["char", "word"], default="word")
    cp.add_argument("--asr-model", default=None, help="Hugging Face id of a CTC model for the language (optional)")
    cp.add_argument("--only", default="", help="sentence numbers, such as 3,5")
    vp = sub.add_parser("voices", help="describe candidate voices reading the same sentence")
    vp.add_argument("files", nargs="+")
    vp.add_argument("--text", default="")
    vp.add_argument("--unit", choices=["char", "word"], default="word")
    for q in (cp, vp):
        q.add_argument("--fmin", type=float, default=60.0)
        q.add_argument("--fmax", type=float, default=700.0)
    a = p.parse_args()
    {"split": cmd_split, "compare": cmd_compare, "voices": cmd_voices}[a.cmd](a)


if __name__ == "__main__":
    main()
```
