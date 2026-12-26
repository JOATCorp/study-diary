# Masterclass 2: Sensors and Activation - Objective

- **Assignment ID:** `84373`
- **Lecture:** Masterclass 2: Sensors and Activation
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An autonomous-vehicle engineer is listing the sensors on a test car. Radar sends out radio waves and measures distance and speed, even in rain, fog or at night. The engineer must tag each sensor as active or passive in the design sheet.

Which tag and reason are correct for the radar?
Passive, because it only receives the radio energy that bounces back
Active, because it emits energy and then measures the returning echo
Passive, because it reports distance and speed rather than full images
Active, because it turns the voltage into numbers with an ADC

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A facilities data analyst compares a new humidity sensor against a trusted reference over four hours, starting right after power-on.































Hour	Reference value (%)	Sensor reported (%)
0	40.0	40.1
1	40.0	40.3
2	40.0	40.5
3	40.0	40.7

Which sensor data problem does this pattern show?
Noise: small random wiggles around the true value
Outlier: a sudden wrong reading from a loose wire
Drift: a slow shift of the baseline over time
Aliasing: a fast signal showing up as a slow one

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A biomedical engineer is testing an ECG (electrocardiogram) wearable. On the trace, the distance between two tall R peaks, the R-R interval, is 0.6 seconds.

What heart rate should the engineer report?
100 beats per minute
60 beats per minute
36 beats per minute
167 beats per minute

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An ML engineer traces one hidden neuron of a machine-health model. Its inputs are temperature x1 = 2, humidity x2 = 1 and vibration x3 = 4. The weights are w1 = 0.5, w2 = −3 and w3 = 0.25, and the bias is b = −1. The neuron computes z = w1·x1 + w2·x2 + w3·x3 + b and then applies ReLU, one of the most common activation functions.

Which line gives the correct z and neuron output?
z = −2, so the output is −2
z = 4, so the output is 4
z = −1, so the output is 0
z = −2, so the output is 0

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A predictive-maintenance engineer is cleaning a motor temperature stream. The signal has gentle noise plus a few big spikes caused by a loose wire. The engineer wants a smoothing filter that is not pulled up by the spikes and keeps sharp edges in the real signal.

Which filter should the engineer choose?
A moving average over 15 samples, since it averages out every spike evenly
An exponential moving average, since recent samples count more than old ones
A rolling median filter, since it ignores spikes and keeps the sharp edges
Forward fill, since it repeats the last good value whenever a spike appears

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data scientist reports excellent test accuracy on a sensor fault model. A reviewing ML lead finds this scaling code:

from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_all_scaled = scaler.fit_transform(X_all)   # all 1000 rows
X_train, X_test = X_all_scaled[:800], X_all_scaled[800:]

Which fix should the ML lead ask for?
Fit the scaler on the training rows only, then reuse it to transform the test rows
Switch to min-max scaling, since z-score scaling cannot be used on sensor data
Fit one scaler on the training rows and a separate new scaler on the test rows
Remove scaling entirely, because neural networks train equally well on raw values

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
An ML engineer is preparing a short internal guide on activation functions for a team building sensor models. A reviewer must approve only the accurate lines.

Which two lines in the draft are accurate?
Tanh is zero-centred, and its outputs lie between −1 and +1.
Stacking ten Sigmoid layers keeps gradients strong, as each slope is near 1.
ReLU saturates for large positive inputs, which slows training.
Sigmoid fits the output layer of a binary fault-or-no-fault model.

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A product team is building four separate sensor models. For each one, an ML lead proposes one of the output-layer activation functions. Hidden layers will use ReLU in all four.

Which pairings should the team keep?
Next-hour temperature forecast (a real value): Softmax output layer
Steering command bounded from −1 to +1: Tanh output layer
Several diseases flagged at once: one Sigmoid per output
Walking, sitting or running (one class only): single Sigmoid output

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
An embedded systems engineer is designing the data path for a wearable that recognises gestures. The setup is:


































Setting	Value
Sampling rate	40 Hz
Highest useful frequency in the motion signal	15 Hz
Window length	3 seconds
Window overlap	50 %
Channels	3-axis accelerometer (x, y, z)
ADC	12-bit, measuring 0 to 4.096 V

Which conclusions hold for this setup?
Each window holds 120 samples, so the input shape is (number of windows, 120, 3).
With 50 % overlap, window W2 covers 1.5 s to 4.5 s of the recording.
The 40 Hz rate breaks the Nyquist rule here, since 15 Hz needs at least 45 Hz.
The 12-bit ADC over 0 to 4.096 V has a quantization step of about 1 mV.

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A data quality analyst checks indoor temperature readings for outliers. Error codes have already been removed. The summary statistics are:


























Statistic	Value (°C)
Mean (μ)	22.0
Standard deviation (σ)	0.5
First quartile (Q1)	21.6
Third quartile (Q3)	22.4

The analyst uses two rules: flag |z| > 3, where z = (x − μ) / σ, and flag values outside Q1 − 1.5 × IQR and Q3 + 1.5 × IQR.

Which readings does the analyst's check support?
A reading of 23.0 has z = 2.0, so the |z| > 3 rule flags it as an outlier.
A reading of 20.6 falls below the IQR lower fence, so the IQR rule flags it.
A reading of 23.8 sits above the IQR upper fence of 23.6, so it is flagged.
A reading of 23.8 has z = 3.6, so the |z| > 3 rule flags it as an outlier.

---
