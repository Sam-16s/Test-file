# Mathematical Document Viewer

This project contains a mathematical XHTML document with equations and proofs that has been fixed to work properly in web browsers.

## Issues Fixed

### 1. Missing CSS File
- **Problem**: The XHTML document referenced `template.css` which didn't exist
- **Solution**: Created `template.css` with proper styling for mathematical content

### 2. Incorrect Image Paths
- **Problem**: Some images used `Images/` (capital I) while the actual directory is `img/` (lowercase)
- **Solution**: Updated all image paths to use the correct `img/` directory

### 3. Missing Web Interface
- **Problem**: No easy way to access the XHTML document
- **Solution**: Created `index.html` with a user-friendly interface

## File Structure

```
p41-100/
├── index.html          # Main entry point
├── p41-100.xhtml       # Mathematical document (fixed)
├── template.css        # Styling for the document
├── img/                # Directory containing equation images
│   ├── equation_1372.png
│   ├── equation_1373.png
│   └── ... (2000+ images)
└── README.md           # This file
```

## How to Run

### Option 1: Using Python HTTP Server
```bash
python -m http.server 8000
```
Then open http://localhost:8000 in your browser.

### Option 2: Using Node.js
```bash
npx http-server
```
Then open the URL shown in the terminal.

### Option 3: Direct File Access
Simply open `index.html` in your web browser.

## Features

- **Responsive Design**: Works on desktop and mobile devices
- **Mathematical Content**: Displays complex equations and mathematical proofs
- **Professional Styling**: Clean, readable layout optimized for mathematical content
- **Print-Friendly**: CSS includes print styles for document printing

## Browser Compatibility

- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge

## Content

The document contains:
- Mathematical theorems and proofs
- Complex equations rendered as images
- Academic paper formatting
- References and citations

## Troubleshooting

If images don't load:
1. Make sure all files are in the same directory
2. Check that the `img/` folder contains the equation images
3. Try using a local web server instead of opening the file directly

If the page looks unstyled:
1. Ensure `template.css` is in the same directory as `p41-100.xhtml`
2. Check that the CSS file path in the XHTML is correct

## Technical Details

- **Document Type**: XHTML 1.0
- **Encoding**: UTF-8
- **MathML Support**: Includes MathML namespace for mathematical markup
- **EPUB Support**: Includes EPUB namespace for e-book compatibility 