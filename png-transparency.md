# PNG Transparency Stripping

**Category:** UI Patterns

## Problem
A PNG asset claims RGBA format but has a fully opaque white background. CSS filters like `brightness(0) invert(1)` turn it completely white (expected behavior on a white background), making the icon invisible against white backgrounds and showing a white square on dark ones.

## Solution
Strip the white background using Python PIL: iterate pixels, replace any pixel where R, G, B are all above a threshold (e.g., 200) with full transparency (alpha = 0).

## Implementation Pattern

**One-time cleanup script**
```python
from PIL import Image

def strip_white_background(path_in: str, path_out: str, threshold: int = 200):
    img = Image.open(path_in).convert("RGBA")
    pixels = img.load()
    width, height = img.size

    for y in range(height):
        for x in range(width):
            r, g, b, a = pixels[x, y]
            # Replace near-white pixels with transparent
            if r > threshold and g > threshold and b > threshold:
                pixels[x, y] = (r, g, b, 0)

    img.save(path_out)
    print(f"Saved to {path_out}")

strip_white_background("icon_original.png", "icon_clean.png")
```

**Run it**
```bash
python3 strip_bg.py
```

## Diagnosing the Problem
If an icon displays as a white square in a dark UI:
1. Open the PNG in a browser (`file:///path/to/icon.png`) — if you see a white background, it's opaque.
2. `python3 -c "from PIL import Image; img=Image.open('icon.png').convert('RGBA'); print(img.getpixel((0,0)))"` — check a corner pixel; `(255,255,255,255)` confirms opaque white.

## File Permission Note
Files copied from macOS Downloads or via `cp` in a Docker build may have `600` permissions (owner read-only). A web server running as a different user (e.g., `nextjs` uid 1001) gets a 500 error trying to serve them.

```bash
chmod 644 public/*.png   # fix after copy
```

## Key Rules
- Threshold of 200 catches near-white pixels (anti-aliasing edges); lower it to 180 if edges look jaggy.
- Always save to a new file first; verify visually before overwriting the original.
- Run once during asset preparation, not at runtime — store the cleaned PNG in `public/`.
- In a Docker build, check permissions with `ls -la public/*.png` before deploying.

## Applicable When
- Any icon/logo asset sourced from a designer or stock library that may have opaque white backgrounds.
- Particularly important for dark-theme UIs where white artifacts are highly visible.

## Relay Translator Reference
- `public/icon-feedback.png` — stripped with this method; previously showed as white square in FAB
