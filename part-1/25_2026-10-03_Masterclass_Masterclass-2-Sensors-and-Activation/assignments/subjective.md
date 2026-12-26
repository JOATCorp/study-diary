# Masterclass 2: Sensors and Activation - Subjective

- **Assignment ID:** `84374`
- **Lecture:** Masterclass 2: Sensors and Activation
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that fills gaps in a sensor stream and returns the mean and range of each overlapping window.

You are an embedded ML engineer building a smart activity tracker. The wearable streams accelerometer magnitude at 2 Hz, and wireless packet loss leaves gaps. Your model needs fixed-length windows with simple time-domain features.

2. Approach:


Load the readings into a Pandas Series and fill each gap with interpolation, a straight line between neighbours.

Cut the filled series into windows of 4 samples (2 seconds) that start every 2 samples, giving 50 % overlap.

For each window, compute the mean and the range (maximum minus minimum).

Work out each window's start and end time in seconds by dividing sample positions by the sampling rate.

Return one result per window in time order, so the harness prints the format shown below.

Use only Pandas and plain Python.


3. Expected Output:

Sample input (one reading every 0.5 seconds, None marks a lost packet):

sampling rate: 2 Hz
readings: [1.0, 1.2, None, 1.6, 2.0, None, 1.0, 0.8]

Expected output for that input:

W1 0.0-2.0s mean=1.300 range=0.600
W2 1.0-3.0s mean=1.625 range=0.600
W3 2.0-4.0s mean=1.325 range=1.200

4. Starter Code:

import pandas as pd

FS = 2        # samples per second
WINDOW = 4    # samples per window (2 seconds)
STEP = 2      # start a new window every 2 samples (50 % overlap)

readings = [1.0, 1.2, None, 1.6, 2.0, None, 1.0, 0.8]


def window_features(values, fs, window, step):
    """Return a list of dicts with keys start_s, end_s, mean, range."""
    rows = []
    # TODO: fill the gaps in values with interpolation
    # TODO: loop over window start positions, compute mean and range,
    #       and append one dict per window to rows
    return rows


if __name__ == "__main__":
    for i, row in enumerate(window_features(readings, FS, WINDOW, STEP), start=1):
        print(f"W{i} {row['start_s']:.1f}-{row['end_s']:.1f}s "
              f"mean={row['mean']:.3f} range={row['range']:.3f}")

Bonus (Optional):

Add the RMS (overall energy) and the dominant frequency of each window using the FFT. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
