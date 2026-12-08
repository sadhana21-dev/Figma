# Figma workflow — Event Registration Web Application

Follow the exercise requirements from the assignment brief.

## 1. Create frames
In a new Figma Design file, press `F` and create four desktop frames (suggested size: 1440 × 1024):
- `01 - Home Page`
- `02 - Registration Page`
- `03 - Ticket Page`
- `04 - Success Page`

## 2. Add column grids
Select each frame → right sidebar **Layout grid** → `+` → choose **Columns**.
Suggested desktop grid: 12 columns, 80 px margins, 24 px gutters. Adjust if your frame dimensions differ.

## 3. Insert design elements
Use rectangles, text, images and icons. Keep a consistent visual system:
- Dark green: `#245B45`
- Lime accent: `#D9F078`
- Pale background: `#F6F7F2`
- White: `#FFFFFF`
- Body font: DM Sans; headings: Manrope (or Poppins if preferred)

Suggested content:
- Home: logo/navigation, event hero, date/venue, highlights, ticket preview, footer.
- Registration: ticket choices and attendee details form.
- Ticket: selected pass, quantity and order summary.
- Success: confirmation message and event details.

## 4. Use Auto Layout
Select related elements and press `Shift + A`.
- Navigation: horizontal Auto Layout.
- Form fields: vertical Auto Layout.
- Ticket cards: vertical Auto Layout; arrange cards horizontally in a parent frame.
- Buttons: horizontal Auto Layout with centered alignment and padding.

## 5. Define reusable styles
Create color and text styles (or variables) for the palette and typography. Reuse them across all four frames.

## 6. Name and group layers
Use meaningful names such as `Navigation`, `Hero Section`, `Ticket Card / Standard`, `Registration Form`, and `Footer`. Group related content in frames.

## 7. Link frames in Prototype
Select a button → Prototype tab → drag the blue node to the destination frame:
- Home `Register` → Registration
- Registration `Continue` → Ticket
- Ticket `Confirm` → Success
- Success `Back to Home` → Home
Set trigger to `On click` and action to `Navigate to`. Test with **Present**.

## 8. Anima code export
Select the specific frame required by your instructor. Open Resources/Plugins, search for Anima, run the plugin and follow its export flow. Export options and availability may depend on Anima's current account plan. Review and test generated code; plugin output may need adjustments.

## 9. Deliver and deploy
Keep the Figma design link, GitHub repository URL and deployed website URL. The assignment brief asks you to mention the GitHub repository URL and website URL in the submission text and attach the lab report PDF.

Note: A Figma file must be created and saved in your own Figma account. This guide does not create or claim to include an editable `.fig` file.
