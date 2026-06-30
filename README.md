# Translation Tool App

A lightweight web application built with Python and Flask that provides real-time text translation, text-to-speech functionality, and clipboard integration.

## Project Structure
* `translation_tool_app.py`: The main Python backend file that initializes the Flask application and handles the translation API routing.
* `templates/index.html`: The frontend user interface containing the form controls, styling, and JavaScript logic[cite: 1, 2].

## Features
* **Multi-Language Support**: Connects to the `deep_translator` library to retrieve and support a wide dictionary of languages.
* **Auto Detection**: Provides an "Auto Detect" option in the source language dropdown menu[cite: 2].
* **Clipboard Integration**: Includes a "Copy" button that uses the modern `navigator.clipboard` API to copy translated text to the user's clipboard[cite: 2].
* **Text-to-Speech**: Includes a "Listen" button that reads the translated text aloud using the browser's native `SpeechSynthesisUtterance` API[cite: 2].

## Prerequisites
The backend relies on the following Python packages[cite: 1]:
* Flask
* deep-translator

## Setup and Installation
1. Install the required dependencies via pip:
   ```bash
   pip install Flask deep-translator
