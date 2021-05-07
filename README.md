# Gauges Read

This project reads analog gauge values from a video stream (e.g., RTSP camera), detects dials, and interprets their readings using OpenCV and Python.

## Features
- Detects multiple circular dials in a video frame
- Identifies needle positions and computes gauge values
- Configurable for different camera streams and dial counts
- Optionally saves input/output images for debugging

## Project Structure

- `run.py` — Main script for reading and processing gauge values
- `config-sample.ini` — Example configuration file
- `Pipfile` — Python dependencies
- `opencv-on-pizero.md` — Notes for installing OpenCV on Raspberry Pi Zero
- `data/` — Directory for saved images (if enabled)

## Installation

1. Clone the repository and navigate to the project folder.
2. Install dependencies:
	```shell
	pip install pipenv
	pipenv install
	```
3. Copy `config-sample.ini` to `config.ini` and edit as needed:
	```ini
	[CONFIG]
	URL=rtsp://127.0.0.1:8554/h265/ch1/sub/av_stream
	DIALS_COUNT=5
	SAVE_IMAGE=false
	```

## Usage

Run the main script:
```shell
pipenv run python run.py
```

## Configuration

Edit `config.ini` to set:
- `URL`: RTSP or video stream URL
- `DIALS_COUNT`: Number of dials to detect
- `SAVE_IMAGE`: Save input/output images (true/false)

## Code Overview

The main logic is in `run.py`:
- Loads configuration from `config.ini`
- Captures video frames from the specified URL
- Detects circles (dials) using Hough Transform
- Filters and sorts dials horizontally
- For each dial, finds the needle position by searching for the longest dark line from the center
- Computes the value based on needle angle and dial convention (CW/CCW)
- Displays and optionally saves the result

## Dependencies

See `Pipfile` for all dependencies. Main packages:
- opencv-python
- numpy
- matplotlib

## Notes

For installing OpenCV on Raspberry Pi Zero, see `opencv-on-pizero.md`.
