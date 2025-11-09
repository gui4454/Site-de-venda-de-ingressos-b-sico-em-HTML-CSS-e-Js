# Copilot Instructions for AI Agents

## Project Overview
This is a simple static web project located in `c:/xampp/htdocs/projeto`. It consists of:
- `index.html`: Main HTML file (currently empty)
- `css/style.css`: Stylesheet (currently empty)
- `js/`: Directory for JavaScript files (currently empty)

## Architecture & Structure
- All files are served statically. There is no backend or build process.
- The project is intended to be run locally using XAMPP (Apache server).
- All assets should be referenced with relative paths from the project root.

## Developer Workflows
- **To view changes:** Save files and refresh the browser at `http://localhost/projeto/`.
- **No build or test commands** are present or required.
- **Debugging:** Use browser developer tools (F12) for inspecting HTML, CSS, and JS.

## Project-Specific Conventions
- Place all CSS in `css/style.css`.
- Place all JavaScript in the `js/` directory. Create new JS files as needed.
- Reference CSS and JS in `index.html` using relative paths (e.g., `<link rel="stylesheet" href="css/style.css">`).
- Keep HTML, CSS, and JS separated for clarity.

## Integration Points
- No external dependencies or frameworks are present.
- If adding libraries, download them to a subfolder (e.g., `js/lib/`) and reference locally.

## Examples
- To add a script: `<script src="js/main.js"></script>` in `index.html`.
- To add a style: `<link rel="stylesheet" href="css/style.css">` in `index.html`.

## Key Files
- `index.html`: Main entry point.
- `css/style.css`: Stylesheet.
- `js/`: JavaScript files.

## Guidance for AI Agents
- When implementing features, create new JS files in `js/` and link them in `index.html`.
- Keep code modular and organized by feature.
- Document any new conventions or workflows in this file for future agents.
