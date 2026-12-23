# Jota

A pocket voice-note device: press a button, speak, and the transcript lands on
your phone. It has no WiFi and no server; the phone does the transcription, so
no credentials or API keys live on the device.

| Path | What |
|---|---|
| [`firmware/`](firmware/README.md) | device: ESP32-S3, e-paper UI, BLE link (PlatformIO) |
| [`app/`](app/README.md) | phone: Flutter companion, pulls notes over BLE and transcribes them |
| `docs/` | product, brand, decisions, market research |
| `tools/` | host-side BLE probe and speech-to-text test |
| `renders/` | device UI screens and the Jota mark |
| [`SHOPPING_LIST.md`](SHOPPING_LIST.md) | parts to buy |
| [`enclosure-archive/`](enclosure-archive/README.md) | shelved: our own parametric snap-fit case |

## Enclosure

For now the device goes in Pala Note's case V1.0, printed unmodified. Those
files carry a personal-use licence and are kept outside this repo.

Our own case design (build123d CAD, exports, renders, print notes) is kept in
`enclosure-archive/` and still runs from there:

```bash
python3 -m venv .venv && .venv/bin/pip install -r enclosure-archive/requirements.txt
.venv/bin/python enclosure-archive/src/validate.py
```

`CLAUDE.md` holds the full working context.
