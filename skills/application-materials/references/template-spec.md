# Resume template spec

Stored in `~/template` as `spec`. Derived once, at onboarding, from the user's
own resume; approved by the user; used for every tailored resume. Measured from
the source, not guessed: for a .docx, read the document's XML (page setup,
styles, run properties, numbering, text boxes); for a PDF or image, render the
page and measure.

```json
{
  "page": { "size": "letter|a4", "width_dxa": 12240, "height_dxa": 15840,
            "margins_dxa": { "top": 720, "right": 1008, "bottom": 720, "left": 1008 } },
  "pages": 2,
  "columns": { "layout": "single|main+sidebar", "sidebar_side": "right",
               "sidebar_width_dxa": 2500, "gap_dxa": 240 },
  "fonts": { "body": "Arial", "heading": "Arial" },
  "colors": { "body": "000000", "accent": "ED7D31", "rule": "FFC000",
              "fill": "FFF2CC", "muted": "434343" },
  "styles": {
    "name":        { "size_pt": 20, "bold": true, "color": "body" },
    "contact":     { "size_pt": 8.5, "color": "muted" },
    "section":     { "size_pt": 11, "bold": true, "color": "body", "fill": "fill",
                     "rule": { "side": "bottom", "color": "rule", "width_eighths": 24 } },
    "org_line":    { "size_pt": 9, "bold": true, "color": "accent",
                     "date": { "align": "right", "italic": true } },
    "role_title":  { "size_pt": 9, "bold": true, "color": "accent" },
    "description": { "size_pt": 8.5, "italic": true },
    "body":        { "size_pt": 9 },
    "bullet":      { "char": "•", "indent_left_dxa": 360, "hanging_dxa": 260,
                     "label_bold": true }
  },
  "sections": ["Profile", "Experience", "Education", "Certifications", "Languages"],
  "entry": { "parts": ["org_line", "role_title", "description", "bullets"],
             "bullets": { "count": 3, "labels": ["Responsibilities", "Achievements", "Technologies"] } },
  "sidebar_boxes": [ { "title": "Key skills", "page": 1, "fill": "fill", "border": "rule" } ],
  "colour_rules": ["body text is always the body colour", "rule colour never used for text"],
  "notes": "Anything the spec cannot express, in a sentence."
}
```

Every key is optional except `page`, `fonts`, `colors`, `styles.body`,
`sections` and `entry`. Record what the user's resume actually does: if entries
have free bullets, `entry.bullets` is `{ "count": "free" }`; if there is no
sidebar, `columns.layout` is `single`.

## Rules

- **Faithful, not improved.** Reproduce the user's choices, including ones you
  would not make.
- **Floating boxes** (text boxes positioned on the page) are rebuilt as a
  borderless two-column table with the box as a shaded, bordered cell; say so in
  `notes` and show the user at approval.
- **Colour roles, not colour values,** are what styles reference, so a colour
  changed once changes everywhere.
- A user who asks to change the template after approval gets a new approval
  round; the old spec is replaced, not versioned.
