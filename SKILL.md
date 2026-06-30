---
name: resume-signal-crafter
description: Reusable JD-to-resume crafting workflow. Use when a user provides a job description and wants a targeted, truthful, one-page A4 HTML resume with JD decomposition, candidate-background matching, clarification questions, content restructuring, built-in HTML template generation, layout checks, and an application email or message. Also use when the user wants to add new experience cards to a reusable resume profile.
---

# Resume Signal Crafter

## Purpose

Build a targeted HTML resume from a JD and the user's background. This skill does not require an existing resume HTML. If no template is supplied, use the built-in A4 HTML template in `assets/a4-resume-template.html`.

## Required References

For resume generation, read:

- `references/workflow.md`
- `references/profile-schema.md`
- `references/resume-style.md`
- `references/output-checklist.md`

For adding or maintaining reusable experience inventory, read:

- `references/experience-update.md`

## Core Principle

The resume should make the candidate look vertically aligned with the role by selecting and reframing real evidence. Do not fabricate facts. Ask consolidated clarification questions before writing uncertain hard claims.

## Default Output

Create a role-named folder containing:

- An A4 HTML resume.
- The user's photo if provided, or a clean no-photo layout if not.
- Any local assets needed by the HTML.

Final response must include:

- The HTML file link.
- A concise fit summary.
- Any caveats or unverified assumptions.
- PDF export instructions.
- A ready-to-send application message.

## Template Use

If the user provides an existing HTML resume and asks to preserve its layout, modify that. Otherwise copy and adapt:

`assets/a4-resume-template.html`

The template is intentionally generic and should be rewritten with the user's actual sections, metrics, and role-specific positioning.
