
# Data Extractor Pro

## 1. Project Overview

Data Extractor Pro is a powerful and versatile browser-based utility designed to streamline data extraction tasks. It offers two primary modes of operation:

1.  **JSON Key Extractor:** A tool to effortlessly extract all values for a specific key from any JSON data, including complex nested structures.
2.  **URL Extractor:** A utility to find and filter all URLs from any given block of text.

The application is built as a single-page application with a clean, intuitive, and responsive interface, prioritizing ease of use and performance.

---

## 2. Features

### JSON Key Extractor
- **Flexible Input:** Paste raw JSON text or upload a `.json` file directly.
- **Real-time Validation:** The text area provides instant feedback on JSON validity.
- **Automatic Key Discovery:** Parses the entire JSON object/array and compiles a unique, sorted list of all available keys.
- **Dynamic Key Search:** Quickly filter the list of keys to find the one you need.
- **Deep Value Extraction:** Retrieves all values associated with the selected key, no matter how deeply they are nested.
- **Multiple Export Options:**
    - Copy results to the clipboard.
    - Download as a `.txt` file.
    - Download as a `.csv` file.
    - Download as a `.pdf` document.
- **Direct Printing:** Send the extracted data directly to a printer.

### URL Extractor
- **Versatile Input:** Paste any block of text or upload a text-based file.
- **Robust URL Parsing:** Uses a comprehensive regular expression to identify a wide range of URL formats.
- **Advanced Filtering:**
    - **Uniqueness:** Toggle to show all found URLs or only unique ones.
    - **File Type:** Filter URLs by specific file extensions, grouped into intuitive categories (Images, Documents, Audio, etc.).
    - **Custom Regex:** Apply your own regular expressions for highly specific filtering needs.
- **Regex Cheatsheet:** An integrated, easy-to-understand cheatsheet helps users write custom regex filters.
- **Advanced Sorting:** Organize the extracted URLs:
    - Alphabetically (Ascending/Descending)
    - By Domain
    - By Protocol (http, https, etc.)
    - By File Type
- **Multiple Export Options:**
    - Copy the list to the clipboard.
    - Download as a `.txt` file.
    - Download as a `.csv` file.
    - Download as a `.pdf` document with a formatted table.
- **Direct Printing:** Print a clean, formatted list of the URLs.

---

## 3. Components & Tech Stack

This application is built with modern, efficient web technologies.

- **Core Framework:** **React** (v19) for building the user interface.
- **Language:** **TypeScript** for type safety and improved developer experience.
- **Styling:** **Tailwind CSS** for a utility-first, responsive design system.
- **PDF Generation:** **jsPDF** and **jsPDF-AutoTable** for client-side PDF creation.
- **Icons:** A custom set of SVG icons, implemented as React components for optimal performance and scalability.
- **Architecture:** A component-based architecture centered around the main `App.tsx` component, which manages state and logic for both extractor modes.

---

## 4. Version History

- **v2.3.0 (Current):**
  - Refined UI with improved layout, icons, and transitions.
  - Added clear/reset buttons for inputs.
  - Improved error handling and user feedback messages.

- **v2.2.0:**
  - Added file type filter with a categorized dropdown menu.
  - Added custom Regex filter functionality for URLs.
  - Added an integrated Regex cheatsheet for user guidance.

- **v2.1.0:**
  - Added advanced sorting options for URLs (Domain, Protocol, File Type).
  - Added "Show unique URLs only" toggle.

- **v2.0.0 (Major Update):**
  - Introduced the **URL Extractor** mode with a tabbed interface.
  - Implemented text input and file upload for the URL extractor.
  - Added full export suite (Copy, TXT, CSV, PDF, Print) for URLs.

- **v1.1.0:**
  - Added JSON file upload functionality.
  - Added CSV and PDF export options for JSON values.
  - Added Print functionality for JSON values.

- **v1.0.0 (Initial Release):**
  - Basic JSON Key Extractor with text area input.
  - Key selection and value display.
  - Export to TXT and Copy to clipboard.

---

## 5. Project Roadmap (Future Ideas)

### Feature Enhancements
- **JSON Path Support:** Allow users to input a JSONPath expression (`$.store.book[*].author`) for more precise and powerful data extraction.
- **JSON Data Formatter/Validator:** Add a separate tab to format, prettify, and validate raw JSON, with syntax highlighting and error-lining.
- **XML/YAML Support:** Extend the extractor to support other common data formats like XML (using XPath) and YAML.
- **Batch Processing:** Allow uploading and processing multiple files at once.
- **Data Visualization:** Implement basic charts for summarized data (e.g., a pie chart of the most common file types found in extracted URLs).

### UI/UX Improvements
- **Drag and Drop File Upload:** Implement a drag-and-drop zone for a more intuitive file input experience.
- **Syntax Highlighting:** Add syntax highlighting to the JSON input and output areas using a lightweight library like Prism.js.
- **Pagination for Results:** For very large datasets, paginate the extracted values/URLs to improve performance and readability.
- **Improved Accessibility (a11y):** Conduct a full accessibility audit, ensuring proper ARIA roles, keyboard navigation, and screen reader compatibility.
- **User Themes:** Add a Dark/Light mode toggle.

### Technical Improvements
- **Web Workers:** Offload heavy processing (parsing huge JSON files, filtering thousands of URLs) to a web worker to keep the main UI thread responsive.
- **PWA Conversion:** Make the app a Progressive Web App (PWA) to enable offline functionality and allow users to "install" it on their devices.
- **State Management:** For more complex features, introduce a lightweight state management library like Zustand to better organize application state.
- **Testing:** Implement a robust testing suite with Jest/React Testing Library for unit tests and Playwright/Cypress for end-to-end tests.
