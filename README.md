# Every light was waiting for you

A sunset valley in Python (ModernGL) that ends with a portrait on a mirror lake.

Based on "every-light-valley" by [@arpita_techai](https://instagram.com/arpita_techai)
(https://github.com/Argupta99/creative-code-reels). This version adds the portrait finale
(`finale.py`, `make_portrait.py`) and a web player (`index.html`).

## Run it (Mac)
    python3 -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt
    python main.py

Keys: Space pause, R restart, F fullscreen, Esc close.

## Change the photo
    pip install rembg onnxruntime
    python make_portrait.py my_photo.jpg

## Web page
Put `gift.mp4` next to `index.html`.
