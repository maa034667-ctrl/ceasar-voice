# Where the ceasar Voice build lives

Build 1 of the big version (PyTorch + XTTS-v2, design C window, publisher ceasar).
Produced by GitHub Actions run 6 on 2026-12-12, workflow `build6.yml`.

## Location

GitHub release, permanent (release assets do not expire, unlike Actions artifacts):

https://github.com/maa034667-ctrl/ceasar-voice/releases/tag/build-1-big

| Asset | Bytes |
|---|---|
| `ceasarVoice-Setup-part0` | 1,992,294,400 |
| `ceasarVoice-Setup-part1` | 1,408,982,292 |
| `arabic_check.mp3` | 128,313 |
| `arabic_check.wav` | 383,052 |

GitHub caps a single release asset at 2 GiB, which is why the setup is in two parts.

## Rejoining the two parts

The parts are the raw bytes of one file, split in order. On Windows:

    copy /b ceasarVoice-Setup-part0+ceasarVoice-Setup-part1 ceasarVoice-Setup-1.0.exe

On Linux or macOS:

    cat ceasarVoice-Setup-part0 ceasarVoice-Setup-part1 > ceasarVoice-Setup-1.0.exe

The joined file must be 3,401,276,692 bytes and start with the bytes `MZ`.

## Checksums (SHA-256)

    3c3ddfa97d8ec2a429b5d336f7005bf01957dbe07523ee8b33f6d93a6210c95a  ceasarVoice-Setup-part0
    5934fc91ba4c21db55fae36d4dd531762ca4d4769311fd952bca79195fb83541  ceasarVoice-Setup-part1
    341c81c637ed4bf86d02b8e23ed15eb75d73ce88bda5595b56965d3fbc6b537b  ceasarVoice-Setup-1.0.exe (joined)

## Arabic check from that build

The runner rendered: النهاردة صحيت بدري، وشربت قهوتي على السطوح. الجو كان حلو خالص.

7.98 s, 24 kHz, RMS 0.1375. Transcribed back by a small recogniser as
"أنهار دتصحيات بدري وشربت كهوتي على الصطوح. الجوك نحل وخالص", i.e. the same sentence
with ordinary small-recogniser errors.

## Rebuilding

Any of the `build*.yml` workflows runs on `workflow_dispatch`. The one that works is
`build6.yml`: torch 2.6.0 + cu126, coqui-tts 0.27.5, transformers 4.57.6, six, PySide6,
lameenc. Earlier numbered workflows record the failures (missing zip name, missing six,
torchcodec, transformers mismatch) and are kept only as history.
