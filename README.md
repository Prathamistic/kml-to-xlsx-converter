# KML to XLSX Converter

A lightweight browser-based tool for converting Google Earth KML/KMZ geographic data files into structured Excel (.xlsx) spreadsheets.

## Features

- **KML File Parsing** — Extracts placemarks, coordinates, names, and descriptions from KML files
- **Excel Export** — Generates clean .xlsx spreadsheets with auto-sized columns
- **Data Preview** — View parsed geographic data in a table before exporting
- **Clean Minimal UI** — Simple, focused interface with teal accent colors
- **Fully Client-Side** — No server required; all processing happens in the browser

## Tech Stack

- Vanilla HTML/CSS/JavaScript (single-file application)
- Built-in XML/KML parser via DOMParser
- [SheetJS (xlsx)](https://sheetjs.com/) for Excel file generation
- System UI font stack for native look

## Usage

Open `index.html` in any modern browser. No build step or server required.

1. Upload a `.kml` file using the file input
2. Preview the extracted data in the table
3. Click the export button to download the `.xlsx` file

## License

MIT
