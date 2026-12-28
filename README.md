# Bulk Rename

[![CI](https://github.com/koriandyr/bulk-rename/actions/workflows/ci.yml/badge.svg)](https://github.com/koriandyr/bulk-rename/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/koriandyr/11652bed39b7fe5a00b8313460f88a89/raw/bulk-rename-coverage.json)](https://github.com/koriandyr/bulk-rename/actions/workflows/ci.yml)
[![SAST](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/koriandyr/11652bed39b7fe5a00b8313460f88a89/raw/bulk-rename-sast.json)](https://github.com/koriandyr/bulk-rename/actions/workflows/ci.yml)
[![SCA](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/koriandyr/11652bed39b7fe5a00b8313460f88a89/raw/bulk-rename-sca.json)](https://github.com/koriandyr/bulk-rename/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python Version](https://img.shields.io/badge/python-3.12%2B-blue)](https://www.python.org/downloads/)
[![PyPI Package](https://img.shields.io/badge/PyPI-coming%20soon-lightgrey)](https://pypi.org/)

> A Python package for intelligently batch renaming media files based on creation dates with automatic format conversion

**Bulk Rename** streamlines your photo and video organization by automatically renaming files using their actual creation timestamps and converting between common media formats. Perfect for photographers, content creators, and anyone managing large media libraries.

## Features

- **File Conversion**:
  - Converts `.heic` files to `.jpg` using ImageMagick
  - Converts `.mov` files to `.mp4` using FFmpeg
  - Deletes original files after successful conversion (sent to Recycle Bin for recovery)

- **File Renaming**:
  - Renames files using their creation date and time in `YYYYMMDD-HHMMSSZ` format (UTC)
  - Appends a numeric suffix on collisions (e.g., `20231015-143022Z-2`)
  - Preserves extra text from original filenames (e.g., `IMG_1234-edited.jpg` → `20231015-143022Z-edited.jpg`)
  - Only renames files matching specific patterns (e.g., `IMG_`, `VID_`, `DSC_`, camera prefixes, numeric prefixes)
  - Smart skipping: already-renamed files (matching `YYYYMMDD-HHMMSSZ` pattern) are skipped unless their metadata gives a different time, or `--force` is used to reprocess them unconditionally

- **Metadata Extraction**:
  - Parallel processing using ThreadPoolExecutor for efficient I/O-bound metadata extraction
  - Extracts creation timestamps from EXIF data (for images) or video metadata
  - Falls back to file modification time if metadata is unavailable
  - Timestamps converted to UTC (see [Time Zones](#time-zones))
  - Uses Windows Property System (propsys) or FFprobe for video timestamps
  - Tracks metadata reliability with `metadata_reliable` flag

- **Safety Features**:
  - Dry-run mode by default (`--commit` flag required to apply changes)
  - Logs all actions to console and rotating log file (10-day retention)
  - Uses Recycle Bin for file deletions (fully recoverable)
  - Skips already-renamed files whose name matches the metadata time to the second, or that have no metadata time (override with `--force`)
  - Comprehensive error handling with detailed logging

- **Supported Formats**:
  - Images: `.jpg`, `.jpeg`, `.png`, `.heic`
  - Videos: `.mp4`, `.m4v`, `.mov`, `.avi`

- **Performance**:
  - Multi-threaded metadata extraction (configurable worker threads)
  - Efficient constant-time lookups using frozensets
  - Structured data handling with dataclasses (`FileMetadata`, `ProcessingStats`)

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Troubleshooting](#troubleshooting)

## Requirements

> **Install these before installing bulk-rename.** `pip` installs the Python
> packages automatically, but it cannot install the external tools below.

| Requirement | Version | Used for | Installed by |
|---|---|---|---|
| Python | 3.12 or newer (3.15 recommended) | Running the tool | You (see below) |
| ImageMagick (`magick`) | 7.x | Converting `.heic` → `.jpg`, and reading `.heic` capture times | You (see below) |
| FFmpeg (`ffmpeg`, `ffprobe`) | Any recent release | Converting `.mov` → `.mp4`, and reading video timestamps | You (see below) |
| Pillow, send2trash, pywin32 (Windows only) | See `requirements.txt` | EXIF reading, Recycle Bin, Windows metadata | `pip`, automatically |

**ImageMagick and FFmpeg must be on your `PATH`.** The tool runs `magick`,
`ffmpeg` and `ffprobe` as commands, and checks for them at startup:

- **`magick` / `ffmpeg` missing:** if the folder has `.heic` or `.mov` files to
  convert, a `--commit` run stops **before making any changes** and names the
  missing tool. A dry run shows a warning instead. To rename without
  converting, use `--no-convert`. Without `magick`, `.heic` files then get their
  file system timestamp instead of their capture time.
- **`ffprobe` missing:** the run continues with a warning. Videos whose
  creation date can't be read another way (from Windows metadata, on Windows)
  get their file system timestamp instead, which may be less accurate.

### 1. Install Python

- **Windows**: Use the installer from [python.org](https://www.python.org/downloads/windows/).
  We don't recommend the
  Microsoft Store version: it puts installed commands in a folder that isn't
  on `PATH`, so `bulk-rename` isn't found after install.
- **macOS**: `brew install python`
- **Linux**: Use your distribution's `python3` package (3.12+), plus `python3-venv` on Debian/Ubuntu.

### 2. Install ImageMagick and FFmpeg

| Platform | Commands |
|---|---|
| **Windows** | `winget install ImageMagick.ImageMagick`<br>`winget install Gyan.FFmpeg` |
| **macOS** | `brew install imagemagick ffmpeg` |
| **Debian/Ubuntu** | `sudo apt-get install imagemagick ffmpeg` |
| **Fedora/RHEL** | `sudo dnf install ImageMagick ffmpeg` |

`ffprobe` ships with FFmpeg. You don't install it separately.

You can also download installers from [imagemagick.org](https://imagemagick.org/script/download.php)
and [ffmpeg.org](https://ffmpeg.org/download.html). If you do, make sure their
`bin` folders are added to `PATH`.

**Open a new terminal afterwards**, because a terminal that's already open
won't see `PATH` changes. Then check all three commands:

```bash
magick -version
ffmpeg -version
ffprobe -version
```

## Installation

### Option 1: Install as a Command with pipx (Recommended)

[pipx](https://pipx.pypa.io/) installs Python command-line tools in their own
isolated environment and puts the command on your `PATH`. After installing,
`bulk-rename` works in any terminal, from any folder, and after a reboot.
You don't need to activate anything.

**1. Install pipx (one time):**

| Platform | Commands |
|---|---|
| **Windows** | `py -m pip install --user pipx`<br>`py -m pipx ensurepath` |
| **macOS** | `brew install pipx`<br>`pipx ensurepath` |
| **Debian/Ubuntu** | `sudo apt-get install pipx`<br>`pipx ensurepath` |

`ensurepath` adds pipx's command folder to your `PATH`. **Open a new terminal**
afterwards. On Windows, use `py -m pipx` in place of `pipx` if the `pipx`
command itself isn't found.

**2. Install bulk-rename:**

```bash
pipx install git+https://github.com/koriandyr/bulk-rename.git
```

Or, from a cloned copy of the repository, run `pipx install .` in its folder.

**Updating and removing:**

```bash
pipx reinstall bulk-rename   # pick up the latest version
pipx uninstall bulk-rename
```

### Option 2: Install from Source into a Virtual Environment

Use this option if you'd rather manage the environment yourself. The
`bulk-rename` command is only available while the environment is active.

**Windows (PowerShell or Command Prompt):**

```powershell
git clone https://github.com/koriandyr/bulk-rename.git
cd bulk-rename

py -m venv .venv
.venv\Scripts\activate

pip install .
```

**macOS / Linux:**

```bash
git clone https://github.com/koriandyr/bulk-rename.git
cd bulk-rename

python3 -m venv .venv
source .venv/bin/activate

pip install .
```

Activate the environment again (`.venv\Scripts\activate` or
`source .venv/bin/activate`) in each new terminal before running `bulk-rename`.
If you're working on the code, use `pip install -e .` instead (see [Development](#development)).

### Option 3: Install from PyPI (Coming Soon)

```bash
pipx install bulk-rename
```

### Option 4: Run Without Installing the Command

Inside an activated virtual environment:

```bash
pip install -r requirements.txt
python -m bulk_rename --folder /path/to/media/folder
```

### Verify Installation

```bash
bulk-rename --help
```

If you see `'bulk-rename' is not recognized` or `command not found`, see
[Troubleshooting](#troubleshooting).

## Quick Start

```bash
# Preview what would happen (dry-run mode - safe!)
bulk-rename --folder /path/to/your/photos

# Review the output, then apply changes
bulk-rename --folder /path/to/your/photos --commit
```

## Usage

### Basic Usage

Run the tool in dry-run mode (no changes applied):

```bash
bulk-rename --folder /path/to/media/folder
```

Apply changes to files:

```bash
bulk-rename --folder /path/to/media/folder --commit
```

### Command Line Options

- `--folder PATH`: Path to the folder containing media files (default: current directory)
- `--commit` or `-c`: Apply changes to disk (default: dry-run mode)
- `--no-convert`: Skip Apple file conversion (HEIC to JPG and MOV to MP4)
- `--force`: Re-rename files already in the `YYYYMMDD-HHMMSSZ` format, applying corrected timestamps
- `--verbose` or `-v`: Enable verbose (DEBUG) logging

### Examples

Process files in the current directory (dry-run):

```bash
python -m bulk_rename
# Or if installed:
bulk-rename
```

Process files in a specific folder and apply changes:

```bash
python -m bulk_rename --folder "C:\Users\Username\Pictures\Vacation" --commit
# Or if installed:
bulk-rename --folder "C:\Users\Username\Pictures\Vacation" --commit
```

## How It Works

1. **Metadata Collection**: Scans all supported files and extracts creation timestamps
2. **File Conversion**: Converts HEIC images to JPEG and MOV videos to MP4 (unless `--no-convert`)
3. **File Renaming**: Renames files matching predefined patterns using the format `YYYYMMDD-HHMMSSZ[-N][EXTRA_TEXT]`, where the timestamp is the file's creation time normalized to UTC and `-N` is an incrementing sequence number appended only when multiple files collide on the same second

### Time Zones

Names are always in UTC, marked with `Z`. A photo taken at 21:30 on July 4 in
New York (UTC-4) is named `20260705-013000Z.jpg`.

- **Photos:** EXIF stores the camera's local time (`DateTimeOriginal`). If the
  photo also records its UTC offset, as phones usually do, that offset is used.
  Otherwise the time is read in **this computer's time zone**, with the daylight
  saving rule of the capture date. If the camera was set to another zone, the
  name will be off by the difference.
- **Videos:** The stored time is UTC by the MP4 standard, but some cameras write
  local time there. A video's time is read as local time only if that falls
  within 90 minutes of the file's modified time and reading it as UTC does not.
  Copying or editing a video in a way that changes its modified time prevents
  this check, so rename videos before doing that. The check also can't tell the
  two apart where local time is within about 90 minutes of UTC.
- **No metadata time:** The file's modified time is used.

### Renaming Patterns

Files are renamed only if they match these patterns:
- `IM_`, `IMG_`, `IMG_E`, `VD_`, `VID_` followed by digits
- `DSC_` followed by digits
- Three letters followed by digits (e.g., `DSC00002`, `MAH00003` — common camera filename prefixes)
- `genMid.` (Facebook/Messenger media filenames)
- Pure numeric filenames
- Four letters followed by four digits (e.g., `ABCD1234`)
- `BulkPics` followed by digits
- `P` followed by letter/digit and six digits
- Existing `YYYYMMDD-HHMMSSZ` format (for reprocessing)

### Example Output

**Original files:**
- `IMG_1234.jpg` (taken 2023-10-15 14:30:22 UTC)
- `IMG_5678.jpg` (taken 2023-10-15 09:12:05 UTC)
- `IMG_1234-edited.jpg` (taken 2023-10-15 14:30:22 UTC, with extra text)
- `VID_0001.mov` (taken 2023-10-16 08:00:00 UTC)
- `IMG_0042.heic` (taken 2023-10-17 11:45:30 UTC)
- `20231018-120000Z.jpg` (already renamed, taken 2023-10-18)

**After processing:**
- `20231015-143022Z.jpg` (from IMG_1234.jpg)
- `20231015-091205Z.jpg` (from IMG_5678.jpg)
- `20231015-143022Z-edited.jpg` (from IMG_1234-edited.jpg, extra text preserved; `-2` collision suffix inserted before the extra text if the timestamp also collides)
- `20231016-080000Z.mp4` (converted from VID_0001.mov)
- `20231017-114530Z.jpg` (converted from IMG_0042.heic)
- `20231018-120000Z.jpg` (skipped, already in correct format; use `--force` to re-rename anyway)

## Logging

The script creates a rotating log file (`bulk-rename.log`) that keeps 10 days of logs with automatic daily rotation. All actions are logged with timestamps, including:

- File conversions (HEIC→JPG, MOV→MP4)
- Rename operations (both dry-run and committed)
- Metadata extraction details (timestamp source, reliability)
- Skipped files and skip reasons
- Errors and warnings with detailed context
- Processing summary with statistics and elapsed time

Logs are written to both console and file for convenient monitoring.

## Safety Notes

- **Dry-run first**: Always run without `--commit` first to preview changes
- **Backup important files**: While the script uses the Recycle Bin, important files should be backed up
- **Check logs**: Review the log file for any errors or skipped files
- **Metadata reliability**: The script prefers EXIF/video metadata over file timestamps, but falls back gracefully

## Development

### Setup

For development, create and activate a virtual environment (see
[Installation](#installation)), then install the package in editable mode with
the dev dependencies:

```bash
pip install -e .
pip install -r requirements-dev.txt
```

This includes:
- **pylint**: Code linting (target: 10.00/10 score)
- **pytest**: Test framework
- **pytest-cov**: Coverage reporting
- **pytest-mock**: Mocking utilities
- **pywin32-stubs**: Type stubs for pywin32

### Running Tests

The project includes a comprehensive unit test suite with 90%+ code coverage.

Run all tests:

```bash
pytest tests/test_bulk_rename.py -v
```

Run tests with coverage report:

```bash
pytest tests/test_bulk_rename.py -v --cov=bulk_rename --cov-report=term-missing
```

Or using the virtual environment:

```bash
.venv/Scripts/python.exe -m pytest tests/test_bulk_rename.py -v --cov=bulk_rename --cov-report=term-missing
```

### Test Suite Overview

The test suite includes comprehensive coverage for:
- **Constants**: Validation of file format sets and patterns
- **Dataclasses**: `FileMetadata` and `ProcessingStats` initialization
- **Logging**: Logger setup and configuration
- **File Operations**: Rename operations, dry-run vs commit modes
- **Metadata Extraction**: EXIF, video metadata, fallback timestamps
- **File Conversion**: HEIC→JPG and MOV→MP4 conversion with error handling
- **Renaming Logic**: Pattern matching, date parsing, skip conditions
- **Parallel Processing**: Multi-threaded metadata collection
- **Integration**: End-to-end folder processing workflows
- **Edge Cases**: Error conditions, missing dependencies, malformed data

All tests follow the same coding standards as production code (PEP 8, Google-style docstrings, type hints where applicable).

### Linting

Run linting with pylint (target: 10.00/10):

```bash
pylint bulk_rename/
pylint tests/
```

Or using the virtual environment:

```bash
.venv/Scripts/python.exe -m pylint bulk_rename/
.venv/Scripts/python.exe -m pylint tests/
```

### Code Quality Standards

- **PEP 8**: Follow PEP 8 style guidelines
- **Pylint Score**: All code must achieve 10.00/10
- **Docstrings**: Use Google-style docstrings for all public functions
- **Type Hints**: Include type hints for function parameters and return values
- **Code Coverage**: Maintain 90% test coverage

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on:

- How to submit bug reports and feature requests
- The process for submitting pull requests
- Code style guidelines and quality standards
- Development setup and testing requirements

## Contributors

See [CONTRIBUTORS.md](CONTRIBUTORS.md) for a list of people who have contributed to this project.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with [Pillow](https://python-pillow.org/) for image processing
- Uses [ImageMagick](https://imagemagick.org/) for HEIC conversion
- Uses [FFmpeg](https://ffmpeg.org/) for video processing
- Testing powered by [pytest](https://pytest.org/)

## Support

If you encounter any issues or have questions:

1. Check the [Troubleshooting](#troubleshooting) section
2. Search [existing issues](https://github.com/koriandyr/bulk-rename/issues)
3. Create a [new issue](https://github.com/koriandyr/bulk-rename/issues/new) with details

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes in each version (coming soon).

## Architecture

The script is organized around three main phases:

1. **Metadata Collection Phase**
   - Scans folder for supported file types using frozenset lookups
   - Parallel metadata extraction using ThreadPoolExecutor (8 workers by default)
   - Creates `FileMetadata` objects with timestamp, source, and reliability info
   - Falls back gracefully from EXIF → video metadata → file modification time

2. **Conversion Phase**
   - Converts HEIC images to JPG using ImageMagick
   - Converts MOV videos to MP4 using FFmpeg
   - Original files sent to Recycle Bin for recovery
   - Updates metadata objects with conversion status

3. **Renaming Phase**
   - Filters files by pattern matching (only known patterns renamed)
   - Skips already-renamed files unless metadata date differs
   - Assigns sequence numbers per date
   - Preserves extra text from original filenames
   - Commits changes only if `--commit` flag provided

**Key Data Structures:**
- `FileMetadata`: Tracks file path, timestamp, source, reliability, conversion status
- `ProcessingStats`: Accumulates conversion/rename counts and timing

## Troubleshooting

### Common Issues

1. **`'bulk-rename' is not recognized` / `command not found` after `pip install`**:
   - If you installed with pipx: run `pipx ensurepath` (or `py -m pipx ensurepath`), then open a new terminal.
   - If you installed into a virtual environment: activate it (`.venv\Scripts\activate` or `source .venv/bin/activate`).
   - If you installed without a virtual environment, look for this pip warning: *"The script bulk-rename.exe is installed in '...\Scripts' which is not on PATH"*. Add that folder to `PATH`, or reinstall inside a virtual environment. This happens most often with the Microsoft Store version of Python.
   - As a workaround, `python -m bulk_rename` always works.
2. **"Required tool not found on PATH" or "ffprobe was not found on PATH"**: Install the missing tool (see [Requirements](#requirements)), then open a new terminal and confirm `magick -version` / `ffprobe -version` work.
3. **Permission errors**: Ensure write access to the target folder
4. **No files processed**: Check that files match supported formats and naming patterns
5. **Tests fail on Windows**: Ensure pywin32 is properly installed (`pip install pywin32`)
6. **Coverage not 100%**: Verify all code paths are tested; use `--cov-report=term-missing` to identify gaps

### Log Analysis

Check the log file (`bulk-rename.log`) for detailed error messages and processing information. The log includes:
- Timestamp sources for each file
- Skip reasons for files not processed
- Detailed error messages with stack traces
- Processing statistics summary
