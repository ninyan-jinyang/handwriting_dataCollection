# iPad Handwriting Collector

A single-file web app (`index.html`, plain HTML/CSS/JS) that records Apple Pencil stroke trajectories (x, y, time, pressure, tilt, altitude/azimuth, twist) in iPad Safari and exports them as JSON. No backend, account, Mac or app install.

## 1. Host it over HTTPS (GitHub Pages, done entirely on the iPad)

HTTPS matters: file sharing (`navigator.share` with files) and reliable storage need a secure origin.

1. In Safari, sign in at github.com and create a new **public** repository (e.g. `handwriting`).
2. In the repo, tap **Add file → Upload files**, choose `index.html` from the Files app, and commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After about a minute the app is live at `https://<your-username>.github.io/handwriting/`.
5. Optional: tap Share → **Add to Home Screen** for a full-screen, app-like launcher.

To update, upload a new `index.html` to the same repo. Other free HTTPS hosts (Netlify, Cloudflare Pages) also work.

## 2. Using the app

1. Enter the writer (Nina/Chandan suggested, any name allowed), pick the language, and type the character.
2. Write it on the white square with the Apple Pencil. The red dot shows when a stroke is being recorded. Finger touches are ignored unless **Allow finger/mouse** is ticked (useful for testing on a computer).
3. **Undo stroke** removes the last stroke, **Clear** wipes the current sample.
4. **Save sample** stores it and clears the canvas for the next one. The counter shows totals and how many samples exist for the current writer/character.
5. **Remove last saved** drops a mistaken sample. **Delete all** wipes the session after confirmation.

Saved samples live in `sessionStorage`: they survive a reload but not closing the tab. Export regularly.

## 3. Exporting

- **Export JSON** opens the iPad share sheet: choose **Save to Files**, AirDrop, Mail, etc. If file sharing is unsupported it falls back to a download.
- **Download** saves straight to Safari's Downloads folder (Files app).
- File names: `Nina_English_a_samples.json` when all samples share writer, language and character; otherwise `Nina_mixed_samples_YYYYMMDDHHMM.json` or `all_writers_mixed_samples_...json`. Characters unsafe in file names are replaced by their code point.

## 4. Data format

See `example_samples.json`. Each sample has `writer_id`, `language`, `character`, `unicode`, `sample_number` (per writer+language+character), `recorded_at`, `duration_ms`, `canvas` size, and an ordered `strokes` list. Each stroke is one pen-down → pen-up and holds ordered `points`:

| field | meaning |
|---|---|
| `x`, `y` | position / canvas size. The canvas is square, so x and y share one scale. Origin top-left. |
| `t_ms` | ms since the sample's first pen-down (gaps between strokes are preserved) |
| `pressure` | 0–1 |
| `tilt_x`, `tilt_y` | degrees, −90…90 |
| `altitude`, `azimuth` | radians (Safari extension, often more useful than tilt for Pencil) |
| `twist` | degrees; `null` when the device doesn't report it |

Recorded points are never smoothed; smoothing is display-only. Missing sensor values are `null`. Points are kept even if the pen briefly leaves the canvas mid-stroke, so values can be slightly outside [0, 1].

## 5. Loading in Python

```python
import json, numpy as np

def load(path):
    with open(path, encoding="utf-8") as f:
        return json.load(f)["samples"]

def to_offsets(sample):
    """Return an (N, 4) array [dx, dy, dt_ms, pen_up] (pen_up=1 on a stroke's last point)."""
    rows = []
    for stroke in sample["strokes"]:
        pts = stroke["points"]
        for i, p in enumerate(pts):
            rows.append([p["x"], -p["y"], p["t_ms"], 1.0 if i == len(pts) - 1 else 0.0])
    a = np.array(rows, dtype=np.float32)
    out = a.copy()
    out[1:, :3] = a[1:, :3] - a[:-1, :3]
    out[0, :3] = 0
    return out

samples = load("Nina_English_a_samples.json")
for s in samples:
    seq = to_offsets(s)
    print(s["writer_id"], s["character"], len(s["strokes"]), "strokes", seq.shape)
```

To merge many exports, load each file and concatenate the `samples` lists; deduplicate on `(writer_id, recorded_at)` if you might export twice.

## 6. Testing on the iPad

1. Open the HTTPS URL in Safari. The canvas should be a white square with dashed center guides.
2. Touch with a finger: nothing draws. Write with the Pencil: ink appears and the dot turns red while the tip is down.
3. Write two strokes, tap **Undo stroke**: only the last disappears. Tap **Clear**: canvas empties.
4. Type `a`, write it, **Save sample**: the counter increases and the canvas clears. Repeat twice.
5. Rotate the iPad: the canvas resizes, nothing is lost.
6. Reload the page: saved count is unchanged.
7. **Export JSON → Save to Files**, open the file in Files and check stroke/point counts and that `t_ms` increases within each sample.
8. On a computer you can test with the mouse by ticking **Allow finger/mouse**.

## 7. Limitations of Safari Pencil data

- **Sampling rate:** the Pencil reports at ~240 Hz. With `getCoalescedEvents()` (recent Safari) you get most of those samples; on older versions without it you get one point per display frame (60/120 Hz). The app uses it when available and falls back automatically.
- **Timestamps:** Safari may coarsen timer precision (fingerprinting protection), so `t_ms` can be quantized to around a millisecond. Order is always preserved.
- **No predicted or hover data:** Pencil hover and predicted points are not recorded; only pen-down points are.
- **Twist** is usually `null`; browser support for barrel roll is limited.
- **System gestures:** edge swipes, Control Center or palm rejection can fire `pointercancel`, ending a stroke early. Write away from screen edges. If iPadOS **Scribble** interferes, turn it off in Settings → Apple Pencil.
- **Pressure curve:** Safari exposes a processed 0–1 force value, not raw sensor force, and it differs from PencilKit.
- **Device size:** coordinates are normalized, but physical canvas size differs between iPad models and orientations. `canvas.width_css_px` is stored so you can rescale if needed.
- **Storage:** data is per tab and session. Closing the tab or private browsing loses unexported samples, and very large sessions may exceed storage limits (the app warns; export then).
