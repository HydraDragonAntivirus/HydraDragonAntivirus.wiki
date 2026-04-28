# AI-ML Models & Training

HydraDragon utilizes machine learning to provide predictive detection that goes beyond static signatures.

## XGBoost Engine
- **Ransomware Detection**: A high-performance model trained on I/O patterns to identify malicious encryption activity in real-time.
- **Binary Classification**: Analyzes PE features to provide a probability score for how "malicious" an unknown binary looks.

## Novelty Detection (Autoencoders)
- **Concept**: Learns the mathematical representation of "normal" behavior.
- **Detection**: Any activity that results in a high "reconstruction error" is flagged as a novelty (potential intrusion).

## Database
- **Malware**: 53k+ PE samples, 39k+ JS samples.
- **Benign**: 202k+ PE samples, 53k+ JS samples.
- **Pickle Files**: Trained models are stored as `.pkl` files for fast loading and less size.
