# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Specifications (`docs/*-rfc.md`) and a Python tool (`spatialmedia/`) for examining and injecting 360° video and spatial audio metadata in MP4/MOV files. The RFCs are the source of truth for box layouts. `spatial-audio/` holds only audio filter/HRIR assets, no code.

`spatialmedia/README.md` says Python 2.7 is required; that is outdated. The tests and GUI use f-strings, so use Python 3. The CLI and core library use only the standard library; `requirements.txt` is for the GUI and PyInstaller builds.

## Commands

Run everything from the repository root (tests use relative `data/` paths).

```bash
# All tests
python spatialmedia_test.py

# Single test
python spatialmedia_test.py TestAdd.test_inject_v2_equirect_mono

# Examine a file's metadata
python spatialmedia <files...>

# Inject (v1 XML metadata by default; --v2 for sv3d/st3d boxes)
python spatialmedia -i [--v2] [--stereo none|top-bottom|left-right] [--projection none|equirectangular] [--crop w:h:f_w:f_h:x:y] [--bounds top:bottom:left:right] [--spatial-audio] <input> <output>

# GUI (Tkinter)
python spatialmedia/gui.py

# Standalone GUI executable, output in dist/ (needs pyinstaller)
python build_executables.py

# Web version (build context must be the repo root); serves on port 5000
docker build -t spatial-media-web -f docker/Dockerfile .
docker run -p 5000:5000 -v $(pwd)/data:/app/uploads spatial-media-web
```

Running the test file directly creates the `test_output/` directory the tests write to. Under `python -m unittest` or pytest, create it first or the `TestAdd` tests fail with `FileNotFoundError`. It is not in `.gitignore`.

There is no linter configuration.

## Architecture

Three front ends share one core: the CLI (`spatialmedia/__main__.py`), the GUI (`spatialmedia/gui.py`) and the Flask app (`docker/app.py`). Each builds a `metadata_utils.Metadata` object and calls `metadata_utils.inject_metadata` / `parse_metadata`. Only the CLI exposes v2, crop and bounds; the GUI and web app inject v1 only, and treat stereo as top-bottom.

**`spatialmedia/metadata_utils.py`** walks the box tree to find where metadata goes. `Metadata` fields select what is injected:

- `video`: v1 XML string, written as a `uuid` box in every video `trak`.
- `projection` / `stereo_mode` / `bounds`: v2 `sv3d` / `st3d` boxes, written inside the video sample description (`moov/trak/mdia/minf/stbl/stsd/<codec>`) of the first video track only.
- `audio`: an `SA3D` box inside the audio sample description. The file must have exactly one audio track, with 4 channels (first-order ambisonics) or 6 (plus head-locked stereo); see `MAX_SUPPORTED_AMBIX_ORDER`.

**`spatialmedia/mpeg/`** is the MP4 box parser/writer:

- `container.load` recurses into any box named in `constants.CONTAINERS_LIST`; everything else becomes a leaf. Leaves are lazy: `contents` is `None`, and `save` copies the bytes from the input file. The input handle must therefore stay open through `save`, and input and output must be different files.
- Containers with fixed fields before their children (`stsd`, sample descriptions) carry a `padding` byte count, copied verbatim on save.
- After changing the tree, sizes must be recomputed with `resize()`. `Mpeg4Container.save` does this, then computes how far `mdat` moved and passes that `delta` down so `stco`/`co64` chunk offsets are rewritten.
- `sv3d.py` and `sa3d.py` hold the custom boxes. Each implements `load`/`load_content`, `save` and `print_box`, and must keep `content_size` in step with what `save` writes.

To support a new codec, add its tag to `VIDEO_SAMPLE_DESCRIPTIONS` or `SOUND_SAMPLE_DESCRIPTIONS` in `constants.py`; otherwise its sample description is loaded as a leaf and v2/audio injection silently does nothing. To support a new box, add its tag, a class, and the dispatch in `container.load` (`sv3d.is_supported_box_name` for spherical boxes).

## Error handling

Failures are mostly reported through the `console` callback or `print`, not exceptions or return values. `inject_metadata` returns normally, and can still write an output file, when an injection step fails. The GUI detects load failures by looking for `"Error"` in the console log, so keep that word in error messages. Tests verify injection by re-parsing the output file and checking the console text, so changes to `print_box` output can break them.
