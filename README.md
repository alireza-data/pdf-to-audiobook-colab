# pdf-to-audiobook-colab
Google Colab pipeline to clean PDFs and convert them into loudness-normalised MP3 audiobooks using PyMuPDF, Kokoro-82M TTS, and FFmpeg.

# PDF to MP3 Audiobook Pipeline (Google Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/pdf_to_audiobook.ipynb)

A two-stage Google Colab notebook that extracts clean body text from PDF files and converts them into loudness-normalised MP3 audiobooks using the Kokoro-82M text-to-speech model. Designed to run on Google Drive with automatic section-level checkpointing so long books survive Colab runtime disconnects.

## Features

* **Automated PDF cleaning (PyMuPDF):** Estimates the dominant body font size across sample pages, clips top and bottom margins (8% by default) to remove headers and footers, drops smaller text blocks (footnotes and captions), strips URLs and numeric citations (`[12]`), and rejoins hyphenated line-break words.
* **Neural text-to-speech (Kokoro-82M):** Generates natural narration at 24 kHz using British or American English voices.
* **Section breaks and piano interludes:** Splits text into ~1,000-word sections without breaking sentences. Appends a 30-second C# minor piano interlude (synthesised via `pretty_midi` and `fluidsynth`, or loaded from a custom MP3) and a spoken section announcement after each section.
* **Fault-tolerant checkpointing:** Saves each rendered section as a `.wav` file inside Google Drive (`_checkpoints/`). If the Colab session disconnects, re-running the cell skips completed sections and resumes where it left off.
* **Broadcast loudness normalisation:** Stitches all sections with FFmpeg and applies EBU R128 loudness normalisation (`I=-16`, `TP=-1.5`, `LRA=11`) before exporting a mono 128 kbps MP3.

## Prerequisites

* A Google account with Google Drive storage.
* A GPU runtime in Google Colab (recommended for Stage 2; go to **Runtime > Change runtime type > T4 GPU**).

## Quick start

1. Click the **Open in Colab** badge at the top of this page.
2. Run **Cells 1 to 3** to mount Google Drive, create the input/output folders, and clean your PDFs:
   * Upload your `.pdf` files to `MyDrive/PDFs to Convert`.
   * Cleaned `.txt` files are saved to `MyDrive/Ready to MP3 TXT Ready to Convert to MP3`.
3. Run **Cells 4 and 5** to install TTS dependencies (`kokoro`, `espeak-ng`, `fluidsynth`, `ffmpeg`) and generate the audiobooks:
   * Completed `.mp3` files are saved to `MyDrive/Completed MP3 Audiobooks`.
   * (Optional) Place a custom `.mp3` track at `MyDrive/beethoven_interlude.mp3` to override the synthesised piano interlude.

## Configuration

Edit the configuration block at the top of Cell 5 to customise the output:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `LANG_CODE` | `'b'` | `'b'` for British English, `'a'` for American English. |
| `VOICE` | `'bm_george'` | Kokoro voice ID (e.g. `'bm_george'`, `'bf_emma'`, `'af_heart'`). |
| `SPEECH_SPEED` | `1.0` | Playback speed multiplier for narration. |
| `WORDS_PER_SECTION` | `1000` | Approximate word count before inserting a piano interlude and section outro. |
| `SAMPLE_RATE` | `24000` | Output audio sample rate in Hz. |

In Cell 2, you can also adjust `top_margin`, `bottom_margin` (default `0.08`), and `min_font_ratio` (default `0.85`) inside `clean_pdf_to_text()` if a PDF has unusually large headers or small body text.

## Contributing

Forks and pull requests are welcome. If you want to extend the pipeline:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Clear all notebook cell outputs before committing so diffs stay clean.
4. Open a pull request describing your changes.

## Licence

This project is released under the MIT License. See the `LICENSE` file for details.
```[cite: 1]
