# MedGemma Triage Assistant

A Streamlit demo application that uses a local `medgemma2` model via Ollama to triage **Chest X-ray** and **12-Lead ECG** images into `EMERGENCY`, `URGENT`, or `ROUTINE` with a brief reason.

> **Disclaimer:** For triage support only, not a final medical diagnosis.

## Project Structure

- `app.py` — Streamlit UI for uploading images, displaying triage results, and logging/downloading `results.csv`.
- `medgemma.py` — Calls the local `medgemma2` model through Ollama.
- `sample_images/` — Sample Chest X-ray and ECG images for quick testing.
- `requirements.txt` — Python dependencies.

## Prerequisites:

- Python 3.10+
- [Ollama](https://ollama.com/) installed and running locally with the `medgemma2` model available:
  ```bash
  ollama list
  ```

## Setup & Run

```bash
git clone https://github.com/Shantanu-0101/MedGemma_Demo.git
cd MedGemma_Demo

python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

## Usage

1. Select the image type (**Chest X-ray** or **12-Lead ECG**).
2. Upload an image from `sample_images/` (or your own `.jpg`, `.jpeg`, or `.png`).
3. Click **Run Triage** to view the classification (`EMERGENCY`, `URGENT`, or `ROUTINE`) and download the logged `results.csv`.

