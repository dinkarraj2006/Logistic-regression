# 📊 Logistic Regression Data Manager

A complete, interactive web application for managing binary classification datasets, visualizing logistic regression decision boundaries, and editing data in real-time — all running locally in your browser.

## ✨ Features

- **Interactive Data Table** – Add, edit, or delete observations with features X₁, X₂ and target Y (0/1)
- **Live Statistics** – View class balance, total samples, and ratio in real time
- **Beautiful Scatter Plot** – Points colored by class (blue=0, red=1)
- **Logistic Decision Boundary** – Automatically trained model shows the P=0.5 separator as a dashed line
- **Model Coefficients** – Displays intercept (β₀) and feature coefficients (β₁, β₂) from gradient descent training
- **CSV Import/Export** – Upload existing datasets or export your curated data
- **Sample Dataset** – One-click load of a pre-configured two-cluster dataset

## 🚀 Getting Started in VS Code

### Prerequisites
- **Visual Studio Code** installed
- Any live server extension or simply open the HTML file

### Method 1: Using Live Server Extension (Recommended)

1. **Install Live Server** (if not already installed)
   - Open VS Code
   - Go to Extensions (`Ctrl+Shift+X` or `Cmd+Shift+X`)
   - Search for "Live Server" by Ritwick Dey
   - Click Install

2. **Open the project**
   - Create a new folder on your computer (e.g., `logistic-manager`)
   - Save the HTML file as `index.html` inside that folder
   - Open the folder in VS Code (`File > Open Folder`)

3. **Run the application**
   - Right-click on `index.html` in the Explorer sidebar
   - Select **"Open with Live Server"**
   - Your default browser will open automatically at `http://127.0.0.1:5500`

### Method 2: Direct Browser Open

1. Save the HTML code as `index.html` on your computer
2. In VS Code, right-click the file tab and select **"Reveal in File Explorer"** (Windows) or **"Reveal in Finder"** (Mac)
3. Double-click the file to open in your default web browser

### Method 3: VS Code Built-in Preview

1. Open `index.html` in VS Code
2. Press `Ctrl+Shift+V` (or `Cmd+Shift+V` on Mac) to open a preview panel
3. *Note: Some interactive features (like file upload) work better in a real browser*

## 📁 File Structure
