# Event Registration Web Application

## Aim
To design, develop and deploy a web application for event registration using the Figma UI tool.

## Project contents
- `index.html` — responsive event landing and registration page (HTML, CSS and JavaScript in one file)
- `screenshots/eventpro-design-reference.png` — visual inspiration/reference for the Figma design
- `docs/FIGMA_WORKFLOW.md` — steps to create the required Figma frames, grids, styles, Auto Layout and prototype links
- `LAB_REPORT.pdf` — ready-to-edit exercise report

## Run the website
1. Extract this ZIP file.
2. Open the `Event-Registration-Exercise` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension and click **Go Live**.

No build tools or packages are required. An internet connection is only needed if you want the externally hosted Google Fonts to load; the page still works without them.

## Included functionality
- Responsive event landing page
- Standard, Student and VIP ticket selection
- Registration form with required-field and email validation
- Pass quantity selection
- Live order summary and total calculation
- Demo confirmation message after successful form submission

## Important limitation
This is a front-end demonstration. It does not save registrations to a database, send email, or process payments. A real deployment with persistent registrations requires a backend and secure payment integration.

## Figma and Anima
The ZIP contains the website source and instructions, not an editable `.fig` Figma project. Create the four Figma frames in your own Figma account using `docs/FIGMA_WORKFLOW.md`, then use the Anima plugin if your assignment requires code export from a selected Figma frame. The included `index.html` is already a runnable implementation and can be used as a reference.

## Suggested GitHub Pages deployment
1. Create a GitHub repository.
2. Upload `index.html` (and optionally the docs and screenshots).
3. In repository **Settings → Pages**, select deployment from the `main` branch and `/ (root)`.
4. Save and use the published URL shown by GitHub Pages.
