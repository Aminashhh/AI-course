# Recognizing Speech That Mixes Kazakh and Russian

## About the Project

This project explores Automatic Speech Recognition (ASR) for bilingual speech that combines Kazakh and Russian languages.

The main goal is to investigate how switching between languages affects speech recognition accuracy and identify common errors made by different ASR models.

## Dataset

**Kazakh Speech Corpus 2 (KSC2)**

The dataset contains audio recordings and transcripts, including speech samples where speakers switch between Kazakh and Russian.

The research includes:
- Kazakh-only speech recordings.
- Mixed Kazakh-Russian speech recordings.
- Examples of language-switching points.

## Models

Two speech recognition models are compared:

- Whisper-small
- Kazakh-adapted ASR model (`nur-dev/ait-asr`)

## Project Workflow

- Selecting and preparing audio samples.
- Preparing reference transcripts.
- Transcribing audio using both ASR models.
- Comparing transcription results.
- Calculating Word Error Rate (WER).
- Analyzing recognition errors.

## Error Analysis

The project focuses on identifying:
- **Omissions** — missing words.
- **Substitutions** — incorrectly recognized words.
- **Wrong-language guesses** — words recognized in the wrong language.
- Recognition errors around language-switching points.

## Research Objectives

- Evaluate ASR performance on Kazakh and mixed Kazakh-Russian speech.
- Compare the accuracy of two speech recognition models.
- Investigate the impact of code-switching on transcription quality.
- Identify common challenges in bilingual speech recognition.

## Tools & Technologies

- Python
- Automatic Speech Recognition (ASR)
- Whisper
- WER (Word Error Rate)
- Kazakh Speech Corpus 2 (KSC2)

## Conclusion

This project aims to better understand the challenges of recognizing bilingual speech and evaluate how different ASR models handle conversations that mix Kazakh and Russian.
