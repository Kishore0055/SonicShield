# SonicShield AI
## Intelligent Environmental Sound Recognition and Context-Aware Alert System

**Tagline:** Hear the environment. Understand the sound. Respond intelligently.

SonicShield AI is an academic deep-learning application for environmental audio classification. It uses a fine-tuned Audio Spectrogram Transformer (AST) to rank audio against the 50 categories in the ESC-50 taxonomy. A transparent, rule-based context layer adds a human-review suggestion based on the predicted category and model score.

> **Important limitation:** Context labels are informational prompts, not validated emergency detection, medical advice, or safety-critical alerts. AST softmax scores are not calibrated probabilities. The model only recognizes the 50 ESC-50 classes and may force unfamiliar audio into a known class.

## Main capabilities
- Audio upload (WAV, MP3, FLAC, OGG) and 16 kHz mono preprocessing.
- AST-based environmental sound classification across 50 ESC-50 classes.
- Top-5 and full-class prediction rankings.
- Five-second segment analysis for longer recordings.
- Waveform and log-Mel spectrogram visualizations.
- Prediction history and CSV export.
- **New:** context-aware sound interpretation panel with transparent rules and confidence-aware review guidance.
- CPU inference support.

## Model and dataset
- Architecture: Audio Spectrogram Transformer (AST)
- Dataset taxonomy: ESC-50 (2,000 five-second recordings, 50 classes)
- Model repository default: `Shahzeenfatima-2006/esc50-wildlife-ast`
- Sample rate expected by application: 16,000 Hz mono

The upstream repository reports 92.0% accuracy (368/400) on its stated test split. This figure is an upstream-reported result and must be independently reproduced before being presented as a result of this modified project.

## Setup on Windows (CPU)
Use Python 3.10 or 3.11 in a virtual environment. Install a CPU-compatible PyTorch build if one is not already installed, then install the remaining requirements.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
streamlit run app.py
```

On first launch, the AST model is downloaded from Hugging Face, so an internet connection is required. The first load can take several minutes on a CPU-only laptop.

To use another compatible model repository, set `HF_MODEL_ID` in the environment:

```powershell
$env:HF_MODEL_ID = "Shahzeenfatima-2006/esc50-wildlife-ast"
streamlit run app.py
```

## Project structure
- `app.py` — Streamlit interface, preprocessing, AST inference, visualizations and context layer.
- `AST_Training.ipynb` — upstream model training notebook.
- `ML_Dataset (1).ipynb` — upstream dataset notebook.
- `Model_Evaluation.ipynb` — upstream evaluation notebook.
- `docs/` — project documentation and original supporting material.
- `assets/` — interface assets.

## Context-aware interpretation logic
The additional context layer is deliberately explainable. It groups selected ESC-50 classes into high-attention, attention-suggested, routine, or low-confidence presentation states. The logic does not claim that a sound is truly dangerous or safe. Thresholds are configurable in `assess_sound_context()` and should be selected using a held-out validation set for any formal research claim.

## Evaluation recommended for the mini-project
Report the following only after running the corresponding experiments:
- Accuracy, macro precision, macro recall and macro F1.
- Confusion matrix and per-class results.
- Inference time per five-second segment on the target CPU.
- Performance under clean and noisy conditions.
- Threshold analysis for the low-confidence review state.

Do not invent results or treat the upstream README accuracy as a newly measured result.

## Acknowledgement
This project is an enhanced academic derivative of the publicly shared EchoSense AI repository by Shahzeenfatima-2006. The AST model and upstream implementation should be acknowledged in the submitted report. The new branding and added context interpretation do not imply ownership of the original model weights or dataset.

## Run
```powershell
streamlit run app.py
```
