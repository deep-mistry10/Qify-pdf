# QIFY PDF

Simple browser-based tools for everyday PDF work.

## Included tools

- Merge PDF
- Split PDF
- Crop PDF
- Protect PDF
- Unlock PDF
- Watermark PDF
- PDF to JPG
- JPG to PDF

## Run the website on your computer

1. Download and extract the project ZIP.
2. Open the extracted Qify-pdf folder in Visual Studio Code.
3. Open the folder with Live Server, or start another local static web server from the project root.
4. Visit the local address shown by the server.

Run the site through a local web server. The shared header and footer are loaded by JavaScript and may not appear when opening index.html directly.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- PDF.js
- PDF-lib

## Project layout

- common/ — shared navigation, footer, layout and theme styles
- tools/ — searchable PDF tools directory
- Each PDF tool has its own folder containing its page, styles and processing script.
- Sub_Page/ — About, Contact, Features, Privacy, Terms and other information pages.

## Notes

This redesign updates the homepage, navigation, footer, tool directory and shared styling. The existing PDF tool pages and their processing JavaScript have been retained.

The tool pages load PDF libraries from third-party CDNs. Refer to the website's privacy policy for the project's data-handling information.

Live website: https://pdf.qify.site
Source: https://github.com/deep-mistry10/Qify-pdf
