# Revit View Renamer 🔄

An architectural automation tool built with Python to standardize and batch-rename Revit views, ensuring compliance with ISO 19650 naming conventions. 

![Revit API](https://img.shields.io/badge/Revit%20API-2022%20%7C%202023%20%7C%202024-blue)
![Python](https://img.shields.io/badge/Python-3.8.5-yellow)
![pyRevit](https://img.shields.io/badge/pyRevit-4.8.12-lightgrey)

## 🏗️ The Problem
In large-scale high-rise and commercial projects, maintaining a consistent view naming convention is critical for Navisworks coordination and BIM Execution Plan (BEP) compliance. Manually renaming hundreds of section, elevation, and plan views is highly error-prone and consumes hours of billable architectural time.

## 💡 The Solution
This pyRevit script automates the view renaming process. It extracts the current view names, applies a predefined prefix/suffix logic based on the project's parameters, and bulk-updates the Revit database in seconds.

### ✨ Features
* **Batch Processing:** Renames multiple selected views simultaneously.
* **ISO 19650 Compliant:** Enforces standard naming prefixes (e.g., `[ProjectCode]-[Originator]-[Volume]-[Level]-[Type]-[Role]`).
* **Error Handling:** Prevents duplicate name errors within the Revit API.

## 🚀 Demonstration
*(Replace this text with a GIF or Screenshot of your script running inside Revit)*
`[Insert Image/GIF Link Here]`

## 🛠️ Installation & Usage
1. Ensure you have [pyRevit](https://github.com/eirannejad/pyRevit) installed.
2. Clone or download this repository.
3. Add the `.extension` folder to your pyRevit custom extension directories.
4. Reload pyRevit. The new tool will appear on your custom ribbon tab.
5. Highlight the views you want to rename in the Project Browser and click the tool.

## 🗺️ Roadmap
- [x] Basic prefix/suffix addition.
- [ ] UI window for custom user inputs (using WPF/XAML).
- [ ] Auto-capitalization and character limit checks.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
**Author:** Swapnil Deshpande
**Role:** Principal Architect | BIM Specialist  
