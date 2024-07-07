# Frontend Code Generator

Welcome to the Frontend Code Generator wiki! This project allows users to generate custom frontend code based on text descriptions.

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Usage](#usage)
4. [File Structure](#file-structure)
5. [Features](#features)
6. [API Integration](#api-integration)
7. [Styling](#styling)
8. [Contributing](#contributing)

## Overview

The Frontend Code Generator is a web application that enables users to generate HTML, CSS, and JavaScript code by providing a text description of their desired webpage. It uses an AI model to interpret the description and generate the corresponding code.

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/CloudCorpRecords/OpenGenApps.git
   ```
2. Navigate to the project directory:
   ```
   cd OpenGenApps
   ```
3. Open `index.html` in a web browser to run the application locally.

## Usage

1. Enter a description of the webpage you want to create in the text area.
2. Click the "Generate Code" button.
3. Wait for the code to be generated and displayed in the preview iframe.
4. Use the "Download Code" button to save the generated HTML, CSS, or JavaScript files.
5. Click "Generate Embed Code" to get an iframe code for embedding the generated webpage.
6. Use the "Preview in New Tab" button to open the generated webpage in a new browser tab.

## File Structure

- `index.html`: The main HTML file containing the structure of the web application.
- `style.css`: The CSS file for styling the application.
- `script.js`: The JavaScript file handling user interactions and API calls.

## Features

- Text-based webpage description input
- AI-powered code generation
- Live preview of generated webpage
- Download options for HTML, CSS, and JavaScript files
- Embed code generation for easy sharing
- Preview in new tab functionality

## API Integration

The application uses a custom API endpoint (`https://your-gemini-server.replit.app/generate`) to generate the code. The API is called with the following parameters:

- Method: POST
- Headers: `Content-Type: application/json`
- Body: JSON object containing `prompt` (user's description) and `model` (set to 'gemini-1.5-flash')

The API returns a JSON object containing the generated HTML, CSS, and JavaScript code.

## Styling

The application uses a responsive design with a dark theme:

- Gradient background (dark blue)
- Roboto font family
- Responsive layout for different screen sizes
- Hover effects on buttons
- Custom styling for the code preview iframe

## Contributing

Contributions to the Frontend Code Generator project are welcome! Please follow these steps to contribute:

1. Fork the repository
2. Create a new branch for your feature or bug fix
3. Make your changes and commit them with descriptive commit messages
4. Push your changes to your fork
5. Submit a pull request to the main repository

Please ensure your code follows the existing style and includes appropriate documentation.