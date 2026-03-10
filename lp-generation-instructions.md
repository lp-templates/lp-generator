# LP Generation Instructions for Anty

When the USER provides a completed `lp-input-template.md`, you are responsible for generating a new Landing Page using the existing templates in the `lp-templates` directory.

Follow these strict instructions to create the new project.

## 1. Select the Template Based on Industry

Based on the `Industry` field in the input file, select the appropriate base template:

- **Cafe / Restaurant / Retail**: Use `lp-templates/cafe-template`
- **Corporate / Logistics / B2B**: Use `lp-templates/corporate-template`

## 2. Create the New Project Folder

Create a new directory for the project based on the `Business Name` (e.g., `business-name-lp`).
Copy the entire contents of the selected template (`index.html`, `css/`, `js/`) into the new project directory.

```text
project-name/
│
├── index.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

## 3. Replace Placeholders in index.html

Map the filled fields from `lp-input-template.md` to the corresponding `{{PLACEHOLDERS}}` in the copied `index.html`.

### General Mapping (Applies to both templates)
- `Business Name` → `{{SHOP_NAME}}` or `{{COMPANY_NAME}}`
- `Meta Description` → `{{META_DESCRIPTION}}`
- `Catch Copy` → `{{CATCH_COPY}}`
- `Sub Copy` → `{{CONCEPT_TEXT}}` or `{{SERVICE_DESCRIPTION}}`
- `Address` → `{{ADDRESS}}`
- `Phone` → `{{PHONE}}`
- `Google Map Embed URL` → `{{MAP_EMBED_URL}}`
- `Bottom CTA Text` → `{{BOTTOM_CTA_TEXT}}` or `{{CONTACT_TEXT}}`
- `Primary CTA Button Text` → `{{CTA_TEXT}}` and `{{CTA_BUTTON_1}}`

### Cafe Template specific mappings:
- `Concept Text (Para 1 & 2)` → `{{CONCEPT_PARA_1}}`, `{{CONCEPT_PARA_2}}`
- `Item X Name/Desc/Price` → `{{MENU_ITEM_X}}`, `{{MENU_DESC_X}}`, `{{PRICE_X}}`
- `About/Concept Image URL` → `{{CONCEPT_IMAGE}}`
- `Menu/Service Image X URL` → `{{MENU_IMAGE_X}}`
- `Business Hours` → `{{HOURS}}`
- `Closed Days` → `{{CLOSED_DAYS}}`
- `Secondary CTA Text` → `{{CTA_BUTTON_2}}`

### Corporate Template specific mappings:
- `Concept Text (Para 1 & 2)` → `{{ABOUT_TEXT_1}}`, `{{ABOUT_TEXT_2}}`
- `Item X Name/Desc` → `{{SERVICE_NAME_X}}`, `{{SERVICE_DESC_X}}`
- `About/Concept Image URL` → `{{ABOUT_IMAGE}}`
- `Menu/Service Image X URL` → `{{SERVICE_IMAGE_X}}`
- `Email` → `{{EMAIL}}`

### Gallery Mapping (Applies to both layout sections)
- `Gallery Image X URL` → `{{GALLERY_IMAGE_X}}` or `{{PROJECT_IMAGE_X}}`
- `Gallery Caption X` → `{{GALLERY_CAPTION_X}}` or `{{PROJECT_CAPTION_X}}`

## 4. Replace Images in css/style.css

Be sure to open the new `css/style.css` file and replace the CSS background images:
- Search for `{{HERO_IMAGE}}` and replace it with the `Hero Image URL`.
- Search for `{{CTA_IMAGE}}` and replace it with the `CTA Background Image URL`.

## 5. Verify the Final Project

- Do NOT change the HTML structure, class names, CSS styling, or JavaScript logic.
- Only perform exact string replacements for the placeholders.
- After all replacements are complete, notify the user that the generation is done and provide the path to the newly created project folder.
