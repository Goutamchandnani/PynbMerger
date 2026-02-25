# PynbMerger 📓✨

[![Licence](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**PynbMerger** is the ultimate, minimalist web application designed to seamlessly combine multiple `.ipynb` files into a single master notebook. It runs 100% in your browser, ensuring complete privacy, blazing-fast performance, and zero server uploads.

🌐 **Try it now (Live):** [https://pynbmerger.netlify.app/](https://pynbmerger.netlify.app/)
(Or just open `index.html` locally in any modern web browser!)

---

## 📖 For Everyone (Non-Technical Overview)

### What does this do?
If you use Jupyter Notebooks for data science, machine learning, or Python scripting, you've likely ended up with multiple files (e.g., `Part1_DataPrep.ipynb`, `Part2_ModelTraining.ipynb`). This tool lets you drag and drop all those separate files onto a webpage and instantly download them combined as one single notebook.

### Why use this tool?
1. **It's Secure:** Your code is never uploaded to the internet. The merging happens entirely on your own computer inside your browser.
2. **It's Easy:** No need to install Python packages, use terminal scripts, or run complex commands. Just drag, drop, and click "Merge."
3. **It's Smart:** It automatically handles the tricky parts, like resetting cell run counters so your new notebook looks clean and ready to use.

### Features
* 🌓 **Dark/Light Mode** support.
* 🖱️ **Drag-and-Drop** interface to reorder notebooks before merging.
* ✨ **Clean Output** prevents execution count conflicts.

---

## 💻 For Developers (Technical Overview)

Under the hood, `.ipynb` files are essentially structured JSON documents. This application leverages native browser APIs (HTML5, CSS3, and Vanilla JavaScript) to parse, manipulate, and reconstruct these JSON payloads without requiring a backend runtime like Node.js or Python.

### Core Architecture

```mermaid
graph TD
    A[User Drags .ipynb Files] -->|File API| B(FileReader parses text)
    B -->|JSON.parse| C{Valid Notebook?}
    C -- Yes --> D[Add to State Array]
    C -- No --> E[Show Error Toast]
    
    D --> F[User Reorders visual DOM]
    F -->|Drag & Drop API| G[Update State Array Order]
    
    G -->|Click Merge| H[Merge Process Engine]
    
    subgraph Merging Logic
    H --> I[Deep Copy Base Notebook]
    I --> J[Iterate & Append Cells]
    J --> K[Run `cleanCell` function]
    K --> L[Evaluate Kernel Metadata]
    end
    
    L -->|Blob API| M[Trigger Download `merged_notebook.ipynb`]
```

### Technical Implementation Details

1. **Zero Dependencies:** The project is a single `index.html` file. No React, Vue, Webpack, or external libraries. Just standard DOM manipulation.
2. **File Handling:** Uses the `FileReader` API to read dropped files synchronously to memory, immediately attempting to parse the string buffer as JSON.
3. **State Management:** A mutable JavaScript array (`uploadedFiles`) tracks unique file IDs and the parsed JSON payload. The Drag and Drop event listeners update the array index based on DOM sibling position using `insertBefore` logic.
4. **Merge Logic Execution:**
    * **Cells:** The `cells` array from subsequent notebooks are concatenated to the base notebook.
    * **Sanitization:** The `cleanCell()` function iterates over every combined cell and strips the `execution_count` from both the cell root and any attached `outputs` arrays.
    * **Metadata Resolution:** The `mergeMetadata()` function heuristically evaluates the `language_info.version` (e.g., Python 3.8 vs 3.10) and automatically prefers the metadata block belonging to the highest evaluated runtime environment, preventing Jupyter kernel downgrade warnings on the generated file.
5. **Output Generation:** The mutated master JSON object is stringified and converted into an `application/x-ipynb+json` Blob payload. An ephemeral `<a>` tag is attached to the DOM, artificially clicked, and subsequently garbage-collected using `URL.revokeObjectURL()`.

---

## 🚀 Getting Started

Since it is entirely client-side, there is no build step or installation required.

1. Clone or download this repository.
2. Double-click `index.html` to open it in Chrome, Firefox, Safari, or Edge.
3. Start merging!

---

<p align="center">
  Made with love by <a href="https://www.linkedin.com/in/goutamchandnani/">Goutam Chandnani</a>
</p>
