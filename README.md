# Project Tracker

A simple project tracking system for managing builds, journals, BOMs, and checklists.
Built with HTML, CSS, and JavaScript using a JSON-based backend structure.

---

## Overview

This project is a personal dashboard for tracking engineering and coding projects.
It has three main parts:

* Project display dashboard
* Checklist system per project
* Editor for adding and updating projects

Everything is driven by a single `projects.json` file.

---

## Screenshots

### Dashboard

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7c36d55c-5571-4e07-bc0c-91eb94f742be" />

### Projects

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/33d588d3-5fde-451a-937d-fa296d0e15ac" />

<img width="752" height="1060" alt="image" src="https://github.com/user-attachments/assets/0f12a1c7-63f8-456d-ab35-9adc22d1e872" />

### Checklist Page

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0d81f84e-8cdc-45ee-ad43-fe490bcdabca" />


### Editor Page

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d872e34f-0271-4e19-aff4-b48a6676cf9e" />


---

## Features

### Project Dashboard

* Loads projects dynamically from JSON
* Supports multiple “programs” (categories)
* Displays:

  * Name
  * Time spent
  * Cost
  * Description
  * Status (In Progress / Completed)
* Markdown journal support via `zero-md`
* BOM tables loaded from CSV using PapaParse

---

### Checklist

* Select program → project → tasks
* Add / delete tasks
* Mark tasks as complete
* Filter:

  * All
  * Completed
  * Incomplete
* Progress tracker per project
* Export full JSON file

---

### Editor

* Add new programs and projects
* Edit all project fields:

  * Name
  * Description
  * Time
  * Cost
  * Links
  * Status
* Upload images locally
* Live preview for:

  * Journal (Markdown)
  * BOM table
* Save back to JSON

---

## Languages

* HTML
* CSS
* JavaScript
* [Zero-md](https://github.com/zerodevx/zero-md)
* [PapaParse](https://www.papaparse.com/)

---

## Project Structure

```
/index.html
/hackclub.html
/checklist.html
/edit.html
/projects.json
/styles.css
/boms/
/journals/
/images/
```

---

## How It Works

* All data is stored in `projects.json`
* JavaScript fetches and renders everything dynamically
* Checklist edits modify the same JSON structure
* Editor updates the live object in memory
* JSON can be downloaded to save changes

---

## Data Structure

```
{
  "programs": [
    {
      "name": "Blueprint",
      "id": "blueprint",
      "projects": [
        {
          "id": "macropad",
          "name": "MacroPad",
          "time": 8,
          "cost": 20,
          "status": "finished",
          "description": "Macro keyboard project",
          "journal": "journals/MacroPad.md",
          "bom": "macropad-bom",
          "github": "",
          "projectLink": "",
          "checklist": []
        }
      ]
    }
  ]
}
```

---

## What I Learned

* How to structure dynamic frontend apps without frameworks
* Working with JSON as a lightweight database
* DOM rendering from scratch
* File parsing (CSV + Markdown)
* Building an editor UI that modifies live data
