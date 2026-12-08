# bluesky-conflict-analysis

# One Conflict, Different Realities
## Communities, Narratives and Central Voices on Bluesky

### Project Overview

This project investigates how communities discussing the
Israel–Palestine conflict on Bluesky differ in their
discussion topics and emotional expressions, and how
these differences relate to their network structure
and central users.

### Research Questions

1. How is the discussion network structurally organized?

2. What characterizes the detected communities and what
   may explain their formation?

3. Do communities emphasize different discussion topics
   or exhibit different emotional patterns?

4. Are highly connected users representative of their
   wider communities?

5. How do relationships between communities correspond
   to similarities or differences in discussion content?

### Dataset

- Platform: Bluesky
- Collection period: June–November 2026
- Posts: 65,085
- Unique authors: 23,976

### Environment Setup

Python version: 3.12.10

Create a virtual environment:

    python -m venv .venv

Activate the environment on Windows:

    .venv\Scripts\activate

Activate the environment on macOS/Linux:

    source .venv/bin/activate

Install the required dependencies:

    python -m pip install -r requirements.txt

### Project Structure

- data/raw/ — Original collected data
- data/processed/ — Prepared dataset
- notebooks/00_data_preparation.ipynb
- notebooks/01_SNA.ipynb
- notebooks/02_social_content_analysis.ipynb
- notebooks/03_integrated_analysis.ipynb
- requirements.txt — Python dependencies
- README.md — Project documentation

### Work Distribution

Victoria:
- Data collection and preparation
- Social Network Analysis
- Integrated Analysis

Davina:
- Social Content Analysis
- Report and presentation preparation

### Reproducibility

Use the shared processed dataset to ensure consistency
across all analyses.

Update requirements.txt whenever new project
dependencies are introduced.

API credentials and identifiable user data must not
be published in the repository.

### Project Status

Work in progress.
