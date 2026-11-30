# ðŸš€ Astrona

ðŸŒ **[ðŸš€ Try Astrona Online â†’](https://astrona.ir)**
ðŸŽ§ Analyze your audio. Explore your sound.

### Music Analysis & Audio Signal Processing Platform

**Astrona** is a music analysis project built with **Python, audio signal processing, data analysis, and web technologies**.

The project was created to explore how musical and audio information can be transformed into meaningful data, analytical features, and visual insights.

At its core, Astrona brings together two major interests:

> **Music Ã— Programming**

---

## ðŸŽ¯ Project Goal

Astrona is designed to analyze an audio file, extract meaningful musical and acoustic features, process the resulting data, and present the results in an understandable way.

The project provides hands-on experience with:

* ðŸŽµ Music Information Retrieval (MIR)
* ðŸŽ§ Audio Signal Processing
* ðŸ“Š Data Analysis
* ðŸ“ˆ Data Visualization
* ðŸ’» Python Backend Development
* ðŸŒ REST APIs & Web Applications
* ðŸ¤– Machine Learning & AI â€” future development

Astrona is not intended to be just another audio analyzer.

It is an evolving project built as a bridge between **music, programming, mathematics, data, and artificial intelligence**.

---

## ðŸ” What Does Astrona Analyze?

Astrona can extract and analyze a range of musical and audio features, including:

* ðŸ¥ **BPM / Tempo**
* ðŸŽ¹ **Musical Key**
* âš¡ **Energy**
* ðŸ”Š **Loudness**
* âœ¨ **Spectral Brightness**
* ðŸ’ƒ **Danceability**
* ðŸŽ¼ **Chroma / Pitch Class**
* ðŸ“Š **Statistical Audio Features**
* ðŸ“ˆ **Analytical Visualizations**

The goal is to transform complex audio information into structured data that can be explored and understood.

---

## ðŸŽ¹ Key Detection

Astrona uses **Major and Minor key profiles** to estimate the musical key of an audio recording.

The system evaluates:

**12 Major Keys + 12 Minor Keys = 24 Key Profiles**

The key-detection approach is based on concepts commonly associated with the **Krumhanslâ€“Schmuckler key-finding method**.

This allows Astrona to compare the extracted pitch-class information against different tonal profiles and estimate the most likely musical key.

---

## ðŸ¥ BPM & Tempo Analysis

Astrona extracts the approximate tempo of an audio file using audio-analysis tools such as:

* **Aubio**
* **Librosa**
* **Madmom** *(optional)*

The resulting BPM can then be used as one of the main analytical features of the track.

---

## ðŸ“Š Data Analysis & Visualization

A major part of Astrona is turning audio signals into structured and visual information.

The project uses:

* **NumPy** â€” Numerical Computing
* **Pandas** â€” Data Analysis
* **Matplotlib** â€” Data Visualization & Analytical Plots

Matplotlib is used to visualize extracted features and make the analytical results easier to understand.

---

## ðŸ› ï¸ Tech Stack

### Backend

* ðŸ **Python**
* âš¡ **FastAPI**
* ðŸš€ **Uvicorn**
* ðŸŽ§ **Librosa**
* ðŸ”¢ **NumPy**
* ðŸ¼ **Pandas**
* ðŸ“Š **Matplotlib**
* ðŸŽµ **SoundFile**
* ðŸ¥ **Aubio**

### Frontend

* ðŸŒ **HTML**
* ðŸŽ¨ **CSS**
* âš™ï¸ **JavaScript**

### Core Concepts

* Audio Signal Processing
* Music Information Retrieval
* Feature Extraction
* Data Analysis
* Data Visualization
* Statistical Analysis
* REST API
* Web Development
* Machine Learning
* Artificial Intelligence

---

## ðŸ—ï¸ Architecture

```text
Audio File
    â”‚
    â–¼
Frontend
    â”‚
    â–¼
FastAPI Backend
    â”‚
    â–¼
Audio Analysis Engine
    â”‚
    â”œâ”€â”€ Tempo / BPM
    â”œâ”€â”€ Key Detection
    â”œâ”€â”€ Energy
    â”œâ”€â”€ Loudness
    â”œâ”€â”€ Spectral Features
    â”œâ”€â”€ Chroma
    â””â”€â”€ Statistical Features
    â”‚
    â–¼
Data Processing
    â”‚
    â”œâ”€â”€ NumPy
    â”œâ”€â”€ Pandas
    â””â”€â”€ Matplotlib
    â”‚
    â–¼
Analysis Results
```

---

## ðŸ“ Project Structure

```text
Astrona/
â”‚
â”œâ”€â”€ README.md
â”œâ”€â”€ requirements.txt
â”œâ”€â”€ requirements-optional-madmom.txt
â”‚
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ __init__.py
â”‚   â”œâ”€â”€ main.py
â”‚   â””â”€â”€ audio_analysis.py
â”‚
â””â”€â”€ frontend/
    â”œâ”€â”€ index.html
    â”œâ”€â”€ app.js
    â””â”€â”€ style.css
```

---

## âš™ï¸ Installation

Clone the repository:

```bash
git clone https://github.com/ArshamTajik/Astrona.git
cd Astrona
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the FastAPI backend:

```bash
python -m uvicorn backend.api:app --reload
```

The application will then be available locally through the FastAPI server.

---

## ðŸŽ§ Supported Audio Formats

Astrona supports the following audio formats:

```text
WAV
MP3
FLAC
OGG
M4A
AIFF
AIF
```

---

## ðŸ¤– AI & Future Development

One of the main future directions of Astrona is the integration of **Machine Learning, Deep Learning, and Artificial Intelligence**.

Potential future capabilities include:

* ðŸŽ¼ **Genre Classification**
* ðŸŽ­ **Mood Detection**
* ðŸŽ» **Instrument Recognition**
* ðŸŽ¹ **Advanced Key Detection**
* ðŸ¥ **Beat & Rhythm Analysis**
* ðŸŽ§ **Music Similarity**
* ðŸ§¬ **Audio Embeddings**
* ðŸ§  **Deep Learning Audio Models**
* ðŸ”Ž **Automatic Music Classification**

The long-term goal is to evolve Astrona from a feature-extraction and analysis system into a more intelligent **Music Analysis Platform**.

---

## ðŸš€ Roadmap

* [x] Audio Upload
* [x] Audio Feature Extraction
* [x] BPM Analysis
* [x] Key Analysis
* [x] Statistical Analysis
* [x] Data Visualization
* [x] FastAPI Backend
* [x] Web Frontend
* [ ] Machine Learning Models
* [ ] Genre Prediction
* [ ] Advanced Music Classification
* [ ] Advanced Visualizations
* [ ] Audio Embedding Models
* [ ] Deep Learning
* [ ] Performance Optimization
* [ ] Automated Testing
* [ ] Expanded API

---

## ðŸŒŒ Why "Astrona"?

The name **Astrona** was inspired by the idea of exploration.

In astronomy, enormous amounts of data are collected from stars, planets, galaxies, and other objects and then analyzed to reveal hidden information.

Astrona follows a similar idea â€” but instead of exploring the universe through astronomical data, it explores **sound through data**.

> **Exploring sound through data.**

---

## ðŸ‘¤ About the Creator

<div align="center">

### Arsham Tajik

**Musician â€¢ Traditional Singer â€¢ Composer â€¢ Music Producer â€¢ Data Analyst â€¢ Python Developer**

</div>

I am **Arsham Tajik**, a musician and traditional Iranian singer, composer, and music producer with a strong interest in programming and data analysis.

Alongside music, I am developing my skills in:

**Python â€¢ Data Analysis â€¢ Machine Learning â€¢ Deep Learning â€¢ Artificial Intelligence**

Astrona is one of the projects where these interests come together:

> **Music + Programming + Data**

---

## ðŸ§  AI Vision

The long-term vision of Astrona goes beyond analyzing a few audio features.

The goal is to gradually build systems capable of **recognizing, comparing, classifying, and learning patterns within music**.

The combination of:

**Audio Processing Ã— Data Analysis Ã— Machine Learning Ã— Deep Learning Ã— AI**

creates the foundation for a much more advanced music-analysis platform.

---

## ðŸ“Œ Project Status

**Astrona â€” Active Development ðŸš€**

Astrona is an evolving project, and new analytical features, visualizations, and intelligent capabilities are planned for future versions.

---

<div align="center">

### ðŸŽµ Music is data. Data tells a story.

### ðŸš€ Astrona â€” Exploring Music Through Data

</div>

