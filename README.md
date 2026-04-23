# Batch Matrix Parser

A Python Tkinter desktop app that extracts matrix data from an uploaded image and exports the results to an Excel workbook (`.xlsx`).

## Features

- Upload an image containing matrix content
- Review the image before extraction
- Export detected matrices to Excel
- Save each detected matrix to its own worksheet
- Read matrix values row by row, from left to right

## Getting Started

### Option 1: Run from an IDE

Open `app.py` in your preferred Python IDE and run the script.

### Option 2: Run from the Terminal

1. Install Python locally.
2. Make sure Python is available from your terminal by running:

   ```bash
   python --version
   ```

   On some systems, you may need to use:

   ```bash
   python3 --version
   ```

3. Download the [Python script](app.py).
4. Open a terminal in the download location and run:

   ```bash
   python app.py
   ```

   Or, if your system uses `python3`:

   ```bash
   python3 app.py
   ```

## Output Format

- **File type:** `.xlsx`
- **Worksheet organization:** one matrix per sheet
- **Reading order:** row by row, left to right