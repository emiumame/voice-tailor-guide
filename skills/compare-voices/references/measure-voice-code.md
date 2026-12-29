# measure_voice.py source

This is the full source of `measure_voice.py`, as readable Python. It measures audio and never makes or changes a voice.

Before the first use in a chat, save the code block below, unchanged, as `measure_voice.py` in your own working folder, tell the user in one line that you are saving and running it, and run only that saved copy.

## What the program does, step by step

1. **Reads the sound.** It opens each wav file the user attached and reads the samples itself, with Python's own tools for reading bytes. Recordings with two channels are mixed down to one. Every recording is then brought to the same rate, 16,000 samples a second, so that a phone recording and an AI take can be measured the same way. Only wav files are read; a recording in another format is saved as wav first.
2. **Finds where the speech is.** It cuts the sound into steps of 10 milliseconds and measures how loud each step is, in decibels. Steps much quieter than the loudest speech count as silence. Silence at the very start and end is trimmed, and silent stretches inside the sentence of 0.15 seconds or more are listed as pauses, with their start time and length.
3. **Finds the pitch.** For each step it looks for the shortest delay at which the sound repeats itself (the YIN method). That delay gives the pitch in Hz. Steps with no clear repeat, such as breath or a whispered sound, have no pitch. Single steps that jump far from their neighbours are smoothed out.
4. **Compares pitch fairly.** A higher and a lower voice cannot be compared in Hz, so each voice's pitch is turned into semitones above or below that voice's own middle (its median). A rise of 2 semitones then means the same thing in both voices.
5. **Lines the two voices up.** The user and the AI voice say the same words at different speeds, so clock times do not match. The program summarises the sound colour of each step (mel-frequency cepstral coefficients) and finds the cheapest path through both sounds from start to end (dynamic time warping). Each moment of the user's reading is then paired with the matching moment of the AI take.
6. **Measures the nine items.** On the lined-up sounds it measures: how closely the rise and fall of pitch follows the user (a correlation from -1 to 1), the pitch and loudness at the start of the sentence, the pitch movement just before each pause, the level and slope of the sentence ending, the length of every pause, the speed in words or characters per second, and spikes, where one sound is much higher or louder than the sounds around it. The reading itself (missing, added or misread words) is left to the user's ear.
7. **Separates habit from wobble.** When the user recorded a sentence more than once, every user take is lined up with the first one. A stretch where all the user's takes agree within 2 semitones is marked as habit: a real part of how this user speaks, and worth matching first. A movement found in only one take is treated as wobble.
8. **Ranks the AI takes.** Each AI take gets a score: the pitch correlation minus the cost of lining it up. Higher is closer to the user. The score only puts takes in order; it is not a verdict.
9. **Writes the report.** `report.json` holds every number per sentence and per take. `sentences.csv` has one row per AI take, best first. `windows.csv` lists 0.2-second stretches where the AI pitch is 2.5 semitones or more away from the user's. The `split` mode instead writes one wav file per sentence, cut at the longest pauses, and the `voices` mode prints a short table to help the user choose a base voice.

## What it does not do

- It does not make, change or play any voice.
- It uses only Python's standard library and one numeric library for arrays, both already part of Claude's code execution environment.
- It reads only the files it is given, writes only into the output folder it is given, and sends nothing anywhere.
- Its numbers are measurements. The user decides by ear.

```python
# measure_voice.py - compare a user's own reading with AI voice takes, sentence by sentence.
#
# Part of Voice Tailor. Licensed under the Apache License, Version 2.0.
#
# What it does
#   It never makes or changes audio. It only measures. It reads the user's
#   recording(s) and the AI takes of the same script, and reports, per
#   sentence, how the AI take differs from the user's way of speaking:
#     2 rise and fall of pitch    3 start of the sentence
#     4 breaks inside the sentence    5 end of the sentence
#     6 pauses    7 speed    8 consistency (habit vs wobble)
#     9 spikes (one sound much higher or louder than its neighbours)
#   Item 1, the reading itself, is checked by listening.
#   Pitch is always compared as the distance in semitones from each
#   speaker's own middle (median), never as absolute Hz.
#
# What it uses
#   Python's standard library and one numeric library for arrays, both
#   already part of Claude's code execution environment. It reads only the
#   wav files it is given, writes only into the output folder it is given,
#   and sends nothing anywhere.
#
# Files
#   script.txt   one sentence per line (empty lines are skipped; the n-th
#                non-empty line is sentence n, counted from 1)
#   ref/         the user's recording, one wav file per sentence: 01.wav, 02.wav ...
#                Several takes of a sentence: 01_a.wav, 01_b.wav ...
#   cand/        AI takes, named the same way: 01.wav, or 01_1.wav, 01_2.wav ...
#   Only wav files are read. A recording in another format is saved as wav first.
#
# Modes
#   split    cuts one long recording into one file per sentence, at its
#            longest pauses. Values: audio (the recording), script, out
#            (folder) and take (a letter for this take).
#   compare  compares the AI takes with the user's reading. Values: script,
#            ref, cand and out; optional unit, only (sentence numbers such
#            as 3,5), fmin and fmax (default 60 and 700 Hz).
#   voices   describes a few candidate voices reading the same sentence
#            (speed, pitch range, pauses). Values: the audio files, and
#            optional text (the sentence) and unit.
#   The parser at the end of this file lists every value with its help text.
#   unit char counts characters (for languages written without spaces, such
#   as Japanese, Chinese or Thai); unit word counts words.
#
# Output (compare)
#   report/report.json   everything, per sentence and per take
#   report/sentences.csv one row per AI take, best take first for each sentence
#   report/windows.csv   short stretches where the pitch of the AI take differs
#                        from the user's, marked "habit" when all the user's takes agree
#
# Reading the numbers honestly
#   These are measurements, not a verdict. The user decides by ear. A small
#   number does not mean a take "sounds natural".

import argparse
import csv
import json
import os
import re
import struct
import sys
import unicodedata
import wave

try:
    import numpy as np
except ImportError:
    print("ERROR: the Python library numpy is not available, so this program cannot run.", file=sys.stderr)
    sys.exit(1)

SR = 16000          # analysis sample rate
HOP = 160           # 10 ms frames
FRAME_S = HOP / SR


def fail(message):
    print("ERROR: " + message, file=sys.stderr)
    sys.exit(1)


# ---------- reading and writing wav files ----------

def read_wav(path):
    """Read a wav file (whole-number samples of 8, 16, 24 or 32 bits, or 32 or 64 bit
    floating point) and return the samples, mixed down to one channel, and the rate."""
    try:
        with open(path, "rb") as f:
            data = f.read()
    except OSError as err:
        fail("cannot open %s (%s)." % (path, err))
    if len(data) < 12 or data[0:4] != b"RIFF" or data[8:12] != b"WAVE":
        fail("%s is not a wav file. Save it as wav and try again." % path)
    pos, fmt, body = 12, None, None
    while pos + 8 <= len(data):
        cid = data[pos:pos + 4]
        size = struct.unpack("<I", data[pos + 4:pos + 8])[0]
        chunk = data[pos + 8:pos + 8 + size]
        if cid == b"fmt ":
            fmt = chunk
        elif cid == b"data":
            body = chunk
        pos += 8 + size + (size % 2)
    if fmt is None or body is None:
        fail("%s has no sound in it that this program can read. Save it as wav again." % path)
    kind, channels, rate = struct.unpack("<HHI", fmt[0:8])
    bits = struct.unpack("<H", fmt[14:16])[0]
    if kind == 0xFFFE and len(fmt) >= 26:
        kind = struct.unpack("<H", fmt[24:26])[0]
    width = bits // 8
    usable = len(body) - len(body) % (width * channels)
    body = body[:usable]
    if kind == 1 and width == 1:
        y = (np.frombuffer(body, dtype=np.uint8).astype(np.float64) - 128.0) / 128.0
    elif kind == 1 and width == 2:
        y = np.frombuffer(body, dtype="<i2").astype(np.float64) / 32768.0
    elif kind == 1 and width == 3:
        b = np.frombuffer(body, dtype=np.uint8).reshape(-1, 3).astype(np.int32)
        v = b[:, 0] | (b[:, 1] << 8) | (b[:, 2] << 16)
        v = np.where(v >= 1 << 23, v - (1 << 24), v)
        y = v.astype(np.float64) / float(1 << 23)
    elif kind == 1 and width == 4:
        y = np.frombuffer(body, dtype="<i4").astype(np.float64) / float(1 << 31)
    elif kind == 3 and width == 4:
        y = np.frombuffer(body, dtype="<f4").astype(np.float64)
    elif kind == 3 and width == 8:
        y = np.frombuffer(body, dtype="<f8").astype(np.float64)
    else:
        fail("%s uses a kind of wav this program cannot read. Save it as 16-bit wav and try again." % path)
    if channels > 1:
        y = y.reshape(-1, channels).mean(axis=1)
    if len(y) == 0:
        fail("%s has no sound in it." % path)
    return y, rate


def write_wav(path, y, rate):
    """Write one channel of 16-bit wav."""
    v = np.clip(np.round(np.asarray(y) * 32767.0), -32768, 32767).astype("<i2")
    with wave.open(path, "wb") as w:
        w.setnchannels(1)
        w.setsampwidth(2)
        w.setframerate(rate)
        w.writeframes(v.tobytes())


def resample(y, rate_in, rate_out):
    """Change the sample rate by cutting or padding the spectrum, in overlapping blocks."""
    if rate_in == rate_out:
        return y
    block = rate_in * 20
    edge = rate_in // 2
    out = []
    for a in range(0, len(y), block):
        lo, hi = max(0, a - edge), min(len(y), a + block + edge)
        seg = y[lo:hi]
        n_out = int(round(len(seg) * rate_out / rate_in))
        spec = np.fft.rfft(seg)
        keep = n_out // 2 + 1
        if keep <= len(spec):
            spec = spec[:keep]
        else:
            spec = np.concatenate([spec, np.zeros(keep - len(spec), dtype=complex)])
        res = np.fft.irfft(spec, n=n_out) * (n_out / max(1, len(seg)))
        s0 = int(round((a - lo) * rate_out / rate_in))
        s1 = s0 + int(round((min(len(y), a + block) - a) * rate_out / rate_in))
        out.append(res[s0:s1])
    return np.concatenate(out)


def load(path):
    """Read a wav file as one channel at 16 kHz."""
    y, rate = read_wav(path)
    return resample(y, rate, SR).astype(np.float64)


# ---------- loudness, silence and pauses ----------

def frames(y, size):
    """Cut the sound into overlapping frames of the given size, one every 10 ms, centred."""
    pad = size // 2
    z = np.concatenate([np.zeros(pad), y, np.zeros(pad)])
    n = 1 + len(y) // HOP
    need = (n - 1) * HOP + size
    if len(z) < need:
        z = np.concatenate([z, np.zeros(need - len(z))])
    idx = np.arange(size)[None, :] + HOP * np.arange(n)[:, None]
    return z[idx]


def frame_db(y):
    """Loudness of each 10 ms step, in decibels."""
    rms = np.sqrt(np.mean(frames(y, 400) ** 2, axis=1))
    return 20 * np.log10(rms + 1e-7)


def running_median(x, size):
    """Median over a window of the given size around each point, mirrored at the ends."""
    half = size // 2
    z = np.pad(np.asarray(x, dtype=np.float64), half, mode="symmetric")
    idx = np.arange(size)[None, :] + np.arange(len(x))[:, None]
    return np.median(z[idx], axis=1)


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


# ---------- pitch ----------

def pitch_hz(y, fmin, fmax, threshold=0.15):
    """Pitch of each 10 ms step in Hz (nan where the voice is not voiced), found with the
    YIN method: for each frame, find the shortest delay at which the sound repeats itself."""
    win = 512
    tmin = max(2, int(SR / fmax))
    tmax = min(win - 1, int(np.ceil(SR / fmin)))
    F = frames(y, win + tmax + 1)
    nfft = 1
    while nfft < 2 * F.shape[1]:
        nfft *= 2
    A = np.fft.rfft(F[:, :win], n=nfft)
    B = np.fft.rfft(F, n=nfft)
    corr = np.fft.irfft(np.conj(A) * B, n=nfft)[:, :tmax + 1]
    sq = np.concatenate([np.zeros((F.shape[0], 1)), np.cumsum(F ** 2, axis=1)], axis=1)
    lags = np.arange(tmax + 1)
    e0 = sq[:, win][:, None]
    et = sq[:, lags + win] - sq[:, lags]
    d = np.maximum(e0 + et - 2 * corr, 0.0)
    d[:, 0] = 0.0
    run = np.cumsum(d[:, 1:], axis=1)
    cmnd = np.ones_like(d)
    cmnd[:, 1:] = d[:, 1:] * lags[1:][None, :] / np.maximum(run, 1e-12)
    db = frame_db(y)
    loud = db > (np.percentile(db, 95) - 30.0)
    f0 = np.full(F.shape[0], np.nan)
    for i in range(F.shape[0]):
        if not loud[i]:
            continue
        c = cmnd[i]
        below = np.where(c[tmin:tmax + 1] < threshold)[0]
        if len(below) == 0:
            continue
        t = tmin + below[0]
        while t + 1 <= tmax and c[t + 1] < c[t]:
            t += 1
        if 1 <= t < tmax:
            a, b, g = c[t - 1], c[t], c[t + 1]
            den = a - 2 * b + g
            shift = 0.5 * (a - g) / den if den > 0 else 0.0
        else:
            shift = 0.0
        f0[i] = SR / (t + shift)
    # smooth single-frame jumps: a 5-step median over voiced neighbours
    st = 12 * np.log2(f0)
    out = f0.copy()
    for i in range(len(st)):
        if np.isnan(st[i]):
            continue
        w = st[max(0, i - 2):i + 3]
        w = w[~np.isnan(w)]
        if len(w) >= 3:
            out[i] = 2 ** (np.median(w) / 12)
    return out


def pitch(y, fmin, fmax):
    f0 = pitch_hz(y, fmin, fmax)
    v = f0[~np.isnan(f0)]
    if len(v) < 5:
        return np.full_like(f0, np.nan), float("nan")
    med = float(np.median(v))
    return 12 * np.log2(f0 / med), med        # semitones from the speaker's own middle


# ---------- sound colour (for lining two voices up) ----------

def mel_filters(n_fft, n_mels=40, fmin=0.0, fmax=None):
    """Triangular filters spaced evenly on the mel scale (how the ear spaces pitch)."""
    fmax = fmax or SR / 2

    def to_mel(f):
        return 2595.0 * np.log10(1.0 + f / 700.0)

    def to_hz(m):
        return 700.0 * (10 ** (m / 2595.0) - 1.0)

    edges = to_hz(np.linspace(to_mel(fmin), to_mel(fmax), n_mels + 2))
    bins = np.fft.rfftfreq(n_fft, 1.0 / SR)
    fb = np.zeros((n_mels, len(bins)))
    for k in range(n_mels):
        lo, mid, hi = edges[k], edges[k + 1], edges[k + 2]
        up = (bins - lo) / max(mid - lo, 1e-9)
        down = (hi - bins) / max(hi - mid, 1e-9)
        fb[k] = np.maximum(0.0, np.minimum(up, down)) * (2.0 / max(hi - lo, 1e-9))
    return fb


def mfcc(y, n_coef=20, n_fft=512):
    """Mel-frequency cepstral coefficients: a short summary of the sound colour of each
    10 ms step, so two voices saying the same words can be lined up."""
    win = 0.5 - 0.5 * np.cos(2 * np.pi * np.arange(n_fft) / n_fft)
    spec = np.abs(np.fft.rfft(frames(y, n_fft) * win, axis=1)) ** 2
    mel = spec @ mel_filters(n_fft).T
    logm = 10 * np.log10(np.maximum(mel, 1e-10))
    logm = np.maximum(logm, logm.max() - 80.0)
    n = logm.shape[1]
    k = np.arange(n)
    basis = np.cos(np.pi / n * (k[None, :] + 0.5) * np.arange(n_coef)[:, None])
    basis[0] *= 1 / np.sqrt(2)
    m = (basis @ logm.T) * np.sqrt(2.0 / n)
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

def dtw(X, Y):
    """Dynamic time warping: the cheapest way to walk through both sounds from start to end,
    so that each moment of one is paired with the matching moment of the other."""
    Xn = X / (np.linalg.norm(X, axis=0, keepdims=True) + 1e-9)
    Yn = Y / (np.linalg.norm(Y, axis=0, keepdims=True) + 1e-9)
    C = 1.0 - Xn.T @ Yn
    n, m = C.shape
    D = np.full((n, m), np.inf)
    D[0, 0] = C[0, 0]
    for j in range(1, m):
        D[0, j] = D[0, j - 1] + C[0, j]
    for i in range(1, n):
        D[i, 0] = D[i - 1, 0] + C[i, 0]
        row, prev, cost = D[i], D[i - 1], C[i]
        for j in range(1, m):
            best = prev[j - 1]
            if prev[j] < best:
                best = prev[j]
            if row[j - 1] < best:
                best = row[j - 1]
            row[j] = cost[j] + best
    i, j = n - 1, m - 1
    path = [(i, j)]
    while i > 0 or j > 0:
        if i == 0:
            j -= 1
        elif j == 0:
            i -= 1
        else:
            k = int(np.argmin([D[i - 1, j - 1], D[i - 1, j], D[i, j - 1]]))
            if k == 0:
                i, j = i - 1, j - 1
            elif k == 1:
                i -= 1
            else:
                j -= 1
        path.append((i, j))
    return D, path[::-1]


def dtw_map(a, b):
    """Map each frame of a (reference) to a frame of b (candidate) by their sound colour."""
    D, wp = dtw(mfcc(a["y"]), mfcc(b["y"]))
    na = min(len(a["st"]), D.shape[0])
    m = np.zeros(na, dtype=int)
    for i, j in wp:
        if i < na:
            m[i] = j
    cost = float(D[-1, -1] / len(wp))
    return np.minimum(m, len(b["st"]) - 1), cost


def norm_text(s, unit):
    s = unicodedata.normalize("NFKC", s).lower()
    s = "".join(c for c in s if not unicodedata.category(c).startswith(("P", "S")))
    return s.split() if unit == "word" else [c for c in s if not c.isspace()]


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
    loc = running_median(filled, 41)
    dloc = running_median(a["db"], 41)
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
    pat = re.compile(r"0*" + str(n) + r"(?:_([^.]+))?\.[Ww][Aa][Vv]")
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
        print("ERROR: found %d pauses of %s s or more, but the script has %d sentences. "
              "Leave about 2 seconds between sentences, or lower the minimum pause." % (len(ps), a.min_pause, len(lines)),
              file=sys.stderr)
        sys.exit(1)
    cuts = sorted(sorted(ps, key=lambda p: p[1] - p[0], reverse=True)[:need_cuts])
    os.makedirs(a.out, exist_ok=True)
    bounds = [0.0] + [(s + e) / 2 for s, e in cuts] + [len(y) / SR]
    suffix = ("_" + a.take) if a.take else ""
    for k in range(len(lines)):
        seg = y[int(bounds[k] * SR):int(bounds[k + 1] * SR)]
        seg, _, _ = trim(seg)
        path = os.path.join(a.out, "%02d%s.wav" % (k + 1, suffix))
        write_wav(path, seg, SR)
        print("%02d  %5.2f s  %s" % (k + 1, len(seg) / SR, lines[k][:40]))
    print("Wrote %d files to %s. Listen to a few to check each file holds the right sentence." % (len(lines), a.out))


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
    os.makedirs(a.out, exist_ok=True)
    report, srows, wrows = [], [], []
    for n, text in enumerate(lines, 1):
        if only and n not in only:
            continue
        refs = files_for(a.ref, n)
        cands = files_for(a.cand, n)
        if not refs or not cands:
            print("%02d  skipped: no user recording or no AI take" % n)
            continue
        R = [analyse(p, a.fmin, a.fmax) for _, p in refs]
        u = units(text, a.unit)
        ref_sum = dict(
            takes=[os.path.basename(x["path"]) for x in R], middle_hz=r1(R[0]["med_hz"]),
            speed_units_per_s=r2(np.mean([u / speech_s(x) for x in R])),
            start=start_of(R[0]), end=end_of(R[0]), breaks=breaks_of(R[0]))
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
            item["score"] = round((0 if np.isnan(cor) else cor) - costs[0], 3)
            for w in wins:
                if w["flag"]:
                    wrows.append(dict(sentence=n, ai_file=item["file"], **w))
            takes.append(item)
        takes.sort(key=lambda t: -t["score"])
        report.append(dict(sentence=n, text=text, user=ref_sum, ai_takes=takes, best_take=takes[0]["file"]))
        for t in takes:
            srows.append(dict(
                sentence=n, ai_file=t["file"], score=t["score"],
                pitch_correlation=t["rise_and_fall"]["correlation"], flagged_stretches=len(t["rise_and_fall"]["flagged"]),
                start_pitch_st=t["start"]["pitch_st"], user_start_pitch_st=ref_sum["start"]["pitch_st"],
                end_slope=t["end"]["slope_st_per_s"], user_end_slope=ref_sum["end"]["slope_st_per_s"],
                speed_vs_user=t["speed"]["vs_user"], ai_pauses=" ".join(map(str, t["pauses"]["inside_s"])),
                user_pauses=" ".join(map(str, t["pauses"]["user_inside_s"])), spikes=len(t["spikes"])))
        b = takes[0]
        print("%02d  best %s  corr %s  flagged %d  speed x%s  spikes %d" % (
            n, b["file"], b["rise_and_fall"]["correlation"], len(b["rise_and_fall"]["flagged"]),
            b["speed"]["vs_user"], len(b["spikes"])))
    meta = dict(tool="measure_voice", unit=a.unit,
                pitch="semitones from each speaker's own median",
                habit="a stretch is 'habit' when all the user's takes agree within 2 semitones",
                consistency="item 8: user takes are compared with each other (habit vs wobble); "
                            "the same word across sentences is checked by listening")
    with open(os.path.join(a.out, "report.json"), "w", encoding="utf-8") as f:
        json.dump(dict(meta=meta, sentences=report), f, ensure_ascii=False, indent=1)
    write_csv(os.path.join(a.out, "sentences.csv"), srows)
    write_csv(os.path.join(a.out, "windows.csv"), wrows)
    print("Wrote report.json, sentences.csv and windows.csv to %s" % a.out)


def write_csv(path, rows):
    with open(path, "w", newline="", encoding="utf-8") as f:
        if not rows:
            f.write("")
            return
        w = csv.DictWriter(f, fieldnames=list(rows[0].keys()))
        w.writeheader()
        w.writerows(rows)


def main():
    np.seterr(all="ignore")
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
