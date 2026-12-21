# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1600" height="1244" alt="WhatsApp Image 2026-12-21 at 8 56 44 PM (2)" src="https://github.com/user-attachments/assets/0ef37968-6686-40b2-8fb8-d14342632f8e" />
<img width="918" height="1371" alt="WhatsApp Image 2026-12-21 at 8 56 44 PM (1)" src="https://github.com/user-attachments/assets/71aaa0b4-2cd8-4e71-b098-f5ba91c11649" />

# OUTPUT GRAPH :
<img width="1600" height="1591" alt="WhatsApp Image 2026-12-21 at 8 56 43 PM" src="https://github.com/user-attachments/assets/d69d317a-136e-4ee5-9c6c-b2e7a22f6a47" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.
<img width="1392" height="918" alt="WhatsApp Image 2026-12-21 at 8 56 44 PM" src="https://github.com/user-attachments/assets/fa06f7c4-7373-4e58-8d3c-98a2bd603cee" />

