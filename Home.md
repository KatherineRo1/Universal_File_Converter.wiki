Universal File Converter Documentation
1. Introduction
Project Name: Universal File Converter
Project Type: Desktop Java application with graphical interface
Objective: Provide fast and convenient conversion of popular file formats (images, text, audio, video) with support for drag-and-drop, history, multithreading, and error handling.
2. Project Architecture
The project is implemented using the MVC (Model-View-Controller) pattern:

- Model: Conversion logic, file and database operations
- View: JavaFX UI components (FXML)
- Controller: Event handling, logic delegation, UI updates

Technologies used:
- JavaFX – UI framework
- JDBC + SQLite – database for conversion history
- FFmpeg – audio and video conversion
- ExecutorService – multithreading
- Apache PDFBox / ImageIO – image and PDF processing
3. Core Functionality
Supported Formats:

Images:
- PNG ⇄ JPG
- HEIC → PNG/JPG
- PNG/JPG → WEBP
- TIFF → PNG/JPG

Text:
- CSV → XLSX
- TXT → XLSX (with custom delimiter selection)
- PDF → PNG

Audio:
- WAV, FLAC, AAC, OGG → MP3

Video:
- MP4 ⇄ AVI/MKV/MOV/WEBM

Features:
- Drag-and-drop file selection
- Batch processing
- Quality selection (where applicable)
- File format icons display
- Image rotation before PDF export
- Conversion history saved to SQLite
- Error logging to file
- User-friendly error messages
4. Main Classes
- Main.java – Application entry point
- MainController.java – Manages tabs and routing
- ImageConverterController, AudioConverterController, VideoConverterController, TextConverterController – Controllers for each category tab
- ImageConverter, AudioConverter, VideoConverter, TextConverter – Conversion logic classes
- DatabaseManager – Handles SQLite operations
- Logger – Logs errors and information
- FileUtils – Utility class for file handling
5. Database Structure
The SQLite database contains a table conversion_history:

| Field         | Type     | Description                      |
|---------------|----------|----------------------------------|
| id            | INTEGER  | Primary key                      |
| file_name     | TEXT     | Original file name               |
| input_format  | TEXT     | Source format                    |
| output_format | TEXT     | Target format                    |
| status        | TEXT     | Conversion result (success/fail) |
| timestamp     | DATETIME | Date and time of conversion      |

6. Error Handling
- All exceptions are logged to logs/log.txt
- Clear user-facing messages are shown for common issues (e.g., unsupported format)
7. Multithreading
- Uses ExecutorService to process conversions in background threads
- Keeps UI responsive during file processing
8. Extension Potential
- DOCX → TXT/PDF conversion
- Audio editing (trimming, bitrate adjustment)
- Video editing (trimming, compression, frame rate control)
- Watermarking on images
- History export/import (JSON/CSV)