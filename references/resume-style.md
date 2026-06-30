# Generic HTML Resume Style

## Template

If no existing HTML resume is provided, copy:

`assets/a4-resume-template.html`

Then replace placeholders and duplicate/remove entry blocks as needed.

## Design Goals

- One-page A4 by default.
- Clear hierarchy.
- Readable body text.
- No over-compression.
- Professional, dense, but not cramped.
- Photo centered at top if photo is available.
- If no photo is available, remove the image block and keep centered name/contact layout.

## A4 Requirements

Keep:

- `@page { size: A4; margin: 0; }`
- A container width of `210mm` in print.
- Print padding around `7mm`.
- Avoid page-breaking inside sections and entries.

## Typography

Default body size should be around `11.5px` to `12px` for dense one-page resumes. Do not reduce below `11px` unless the user explicitly prefers compactness.

Bullets should be justified for Chinese resumes:

```css
text-align: justify;
text-justify: inter-ideograph;
```

## Content Density

If content does not fit:

1. Delete weakly matched sections.
2. Compress awards or campus experience.
3. Merge low-priority bullets.
4. Reduce spacing slightly.
5. Only then consider small font changes.

## Photo Handling

- Copy the photo into the output folder when provided.
- Use a relative path in HTML.
- If no photo is provided, keep layout polished without a broken image.

## Output Naming

Use a role-specific folder. Default file:

`resume.html`

If the user gives a preferred name, use it.
