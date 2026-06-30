# Candidate Profile Schema

Use this schema to structure a candidate's reusable background. If a user gives unstructured history, convert it into these cards before matching to JDs.

## Personal Info

```markdown
- Name:
- School:
- Major:
- Degree / graduation year:
- Phone:
- Email:
- Website/portfolio:
- Location / target cities:
- Availability:
- Languages / certificates:
```

## Experience Card

```markdown
### <Organization / Project>

- Time:
- Role:
- Context:
- Responsibilities:
- Tools:
- Stakeholders:
- Outputs:
- Metrics:
- Results:
- Strong-fit directions:
- Medium-fit directions:
- Forbidden or uncertain claims:
```

## Skill Inventory

Group skills by use:

- Data:
- Product:
- Content:
- Design:
- AI tools:
- Language:
- Collaboration:

## Evidence Selection Rules

- Prefer experience cards with concrete outputs and metrics.
- Do not infer tools from job title alone.
- Do not infer impact from activity alone.
- Convert generic duties into specific evidence only when the user's facts support it.
- Preserve forbidden claims; check them before every resume.

## Minimal Profile Mode

If the user has no structured profile, ask for:

1. Education and graduation year.
2. 2-5 experiences with time, role, tasks, tools, results.
3. Metrics they are comfortable using.
4. Hard constraints and availability.
5. Photo preference.

Then proceed.
