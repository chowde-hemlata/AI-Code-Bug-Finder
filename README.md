# AI-Assisted Code Bug Finder & Fixer

## Overview
An interactive single-page web application that analyzes HTML, CSS, and JavaScript code for common syntax, structural, styling, and functional bugs, categorizes them by severity (**Critical, High, Medium, Low**), and provides one-click **Auto-Fix** with a live preview.

## Key Features
* **Severity-Based Bug Report:** Detects unclosed CSS `url()` functions, JavaScript `querySelector` class mismatches, semantic `<header>` issues, conflicting background rules, layout alignment problems, and missing meta/`alt` tags.
* **One-Click Auto-Fix:** Automatically patches detected issues and generates clean, working HTML output.
* **Live Preview:** Renders the fixed HTML directly inside the browser using an embedded `srcdoc` preview pane.
* **Built-In Demo:** Includes the original buggy *Roast Toast Coast Cafe* HTML file for instant testing.
* **Copy & Download:** Copy the corrected code to clipboard or download it as `fixed-code.html` in one click.

## How to Use
1. Open `index.html` in any modern web browser.
2. Click **Load Sample Buggy Code** (or paste your own HTML/CSS/JS code).
3. Click **Analyze Code** to view the color-coded Bug Report grouped by severity.
4. Click **Auto-Fix Code** to repair the detected issues and view the result in the **Live Preview** tab.
5. Switch to the **Fixed Code** tab to **Copy** or **Download** the corrected HTML file.

## How AI Was Used
**Gemini** was used as an AI coding assistant throughout development to:
* Design the application layout, UI, and user workflow.
* Write the static analysis rules using regular expressions and DOM/string checks.
* Build the auto-fix engine and live preview interface.
* Debug syntax errors and generate project documentation.

## Technologies Used
* HTML5
* CSS3 (Tailwind CSS)
* Vanilla JavaScript
* Visual Studio Code
* GitHub
* Gemini (AI Coding Assistant)

## Repository Structure
```text
├── index.html
└── README.md
