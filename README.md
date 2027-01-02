# eeg-seizure-detection-chbmit-project
Automated epileptic seizure detection on scalp EEG (CHB-MIT) using MNE-Python and scikit-learn.

## Project Goals and Motivation
 * Epilepsy is a common neurological disorder affecting millions of people worldwide, making reliable seizure detection         clinically important. As a first-year B.Sc. Physical Science with Computer Science student, I learned that EEG is widely      used in computational neuroscience to study brain dynamics. To build hands-on experience in neural signal processing, I      created this project to clean raw scalp EEG recordings, extract basic wave features, and test how accurately machine         learning models can detect epileptic seizures
## Dataset and Signal Preprocessing
* Dataset Details - The data come from PhysioNet CHB-MIT. I analyzed chb01 subject . There are 23 channels. The sampling       rate is 256Hz means that 256 shots per second of a continuous analog signal converted into digital data. There are total 8   files 1 hour files are analyzed .
* Notch Filter(60Hz) - Since the data is taken from US datasets ,  AC mains electricity introduces a continuous `60 Hz`        sinusoidal interference into the electrodes. I applied a `60 Hz` notch filter to remove this power-line hum.. 
*  Band Pass Filter(`0.5–45 Hz`)- We cutoff frequencies below 0.5Hz  to remove slow baseline drifts  and sweat potentials .     and  we cut  off above 45 Hz because they are high frequency muscles and power line noises. Between 0.5 - 45 Hz there         lies alpha ,beta ,low  gamma , theta , delta waves
## Windowing and Feature Engineering 
* We cannot pass an entire 1 hour recording(921,600 samples per channel) into a model at once because it needs high            computational power . That’s why slicing it into 4 second windows gives 1,024 datapoints per channel (4sec*256Hz) . The       window is labeled as 0  as normal and 1 as seizure by comparing window's start  and end times against the official           seizure timestamps by checking whether the window's midpoint timestamp falls inside the neurologist-annotated seizure        intervals (`chb01-summary.txt`).
* "While mean checks if the baseline voltage drifted away from zero, standard deviation measures how wide the voltage swings    are, and RMS  measures the total electrical energy of the wave—which surges when neurons fire synchronously during a          seizure. Total features = `23 channels × 3 = 69`
## Training and Validation Strategy
* We held out two completely unseen recordings  because by keeping two complete recordings completely hidden until the final   test , the model is forced to detect brand new seizures occurring hours later - just like a real hospital monitor would. a   lazy model will give 100% normal is there is 98% normal and 2 % is a seizure . that's why class_weight="balanced' fixes      this by telling the training algorithm to penalizes  mistake on rare seizures windows roughly 50 times more heavily than     mistakes on common normal window .
## Experimental Results and Physical Interpretation

| Classifier | Precision | Recall | F1 Score |
| :--- | :---: | :---: | :---: |
| Logistic Regression (Baseline) | 0.387 | 0.939 | **0.548** |
| Random Forest (100 Trees) | 1.000 | 0.918 | **0.957** |
* What the Metrics Mean:
  * Recall:Out of all the real seizure windows in the test files, what fraction did the model actually catch.
  * Precision: When the model raises a seizure alarm, how often is it actually a real seizure and not a false alarm.
  * F1 Score :The single combined balance between Precision and Recall. Because seizures are so rare (`<2%`), plain accuracy      would reward a model for guessing "Normal" almost every time—whereas F1 Score only goes high when the model both             catches real seizures and avoids false alarms.
* Why Random Forest Beat Logistic Regression: Logistic Regression tries to separate seizures from normal brainwaves using a    single straight linear boundary, causing frequent false alarms (`0.387` Precision) whenever brief artifacts occur. Random     Forest combines 100 decision trees that check multiple conditions across all 23 electrodes together, capturing               synchronized multi-channel seizure bursts (`0.957` F1 Score).
## Limitations
*  All 8 recordings analyzed here come from a single subject (`chb01`). Because brain anatomy, skull conductivity, and seizure signatures vary across individuals, testing this pipeline across multiple unseen subjects (`chb02`, `chb03`) via Leave-One-Patient-Out validation is a key next step.
