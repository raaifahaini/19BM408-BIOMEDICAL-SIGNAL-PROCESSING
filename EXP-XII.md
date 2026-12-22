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
<img width="540" height="347" alt="image" src="https://github.com/user-attachments/assets/f2035fa2-56ac-4b3a-bd95-fc184c5b4b36" />
<img width="557" height="831" alt="image" src="https://github.com/user-attachments/assets/5aa7765e-2d32-431a-9485-f6fbf3789657" />
<img width="482" height="337" alt="image" src="https://github.com/user-attachments/assets/1f14872c-6462-44e6-ac82-cf0485a7d789" />

# OUTPUT GRAPH :
<img width="415" height="456" alt="image" src="https://github.com/user-attachments/assets/253aebe2-6a8a-4f82-82ca-c10be074eab3" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.
<img width="551" height="285" alt="image" src="https://github.com/user-attachments/assets/0af8e562-c6aa-4a3d-8133-458e39751fb8" />

