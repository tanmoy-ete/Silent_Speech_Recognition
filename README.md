The creation of Silent Speech Interfaces (SSIs) has
the potential to significantly improve functional communication
for people who have lost their ability to speak as a result
of neurogenic speech disorders, vocal cord paralysis, total laryngectomy,
or neurotrauma. Even though there is no sound
output, the muscles involved in correct articulation still exhibit
traces of normal motility. This paper details the design and
implementation of an affordable, portable, sEMG-based Silent
Speech Recognition Prototype using surface electromyography
signals received from throat muscle activities that occur when
one articulates silently. The system outlines a straightforward and
low-cost hardware design: an ESP32-S3 microcontroller enables
real-time data acquisition and serial transmission capabilities;
a 16-bit ADS1115 analog-to-digital converter provides the highresolution
data required for processing; and the EMG Muscle
Sensor v3 acts as the analog front-end amplifier. Three electrodes
were used for the sEMG recordings. Two electrodes were placed
on top of the laryngeal muscle groups, and a third electrode was
placed on the clavicle as a common ground. A comprehensive
signal processing pipeline, comprising an adaptive burst segmentation
algorithm, handcrafted feature extraction that enables
the modeling of time series data using statistical, temporal,
spectral, and nonlinear methods, and the supervised Support
Vector Machine classification model, was used to preprocess
sEMG signals. The creation of a machine learning algorithm
that can identify commands that are spoken silently was made
possible by the application of the radial basis function SVM
classifier. Real-time auditory feedback was made possible by
converting the anticipated outputs into audible speech. The ability
to classify speech intentions based on throat muscle activity
demonstrates that it is indeed possible to decode intentions for
speech from a person by using induced vibrations caused by those
muscles in silence. The prototype highlights the potential of lowcost,
offline, sEMG-based silent-speech interfaces as accessible
communication technologies and provides a scalable foundation
for future wearable and real-time deployments.
