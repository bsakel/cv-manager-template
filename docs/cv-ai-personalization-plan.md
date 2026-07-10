# CV AI Personalization Plan for `bsakel/cv-manager-template`

## Goal

Turn this repository into the **public starter/template** for a CV pipeline that:

1. Uses markdown as the editable source of CV content.
2. Supports an **AI personalization stage before HTML render**.
3. Preserves the familiar **HTML -> PDF** workflow contract.
4. Gives adopters a safe way to customize placeholders without leaking personal data.

This repo should stay focused on **tooling, example content, and docs**. Real personal data belongs in a private fork or private companion repo.

## Locked product decisions

The following decisions are part of the intended product contract for this repo:

1. **Page policy:** the CV must render to **exactly 2 pages by default**. Support for more than 2 pages is future work and must require an explicit opt-in setting.
2. **Publishing policy:** personalized outputs are **artifacts only** and are **not published as releases**.
3. **AI provider policy:** the default provider is the **GitHub Copilot agent**. The user must be able to choose the model in Copilot. Other providers are future work.
4. **Personalization workflow policy:** personalization is **branch-based**. AI-modified markdown files are committed in the personalization branch, and HTML/PDF outputs are generated from those committed files.
5. **Retention policy:** by default there is **no dedicated long-term storage** of prompt/response payloads beyond normal git history and standard CI logs/artifacts. This can be revisited later if product needs change.

## Repository positioning

`bsakel/cv-manager-template` is not the personal CV source-of-truth repo. It should be positioned as:

- a public template with fictional/sample content
- a starter for adopters who want a markdown-driven CV pipeline
- a stable place for reusable scripts, schemas, templates, and GitHub Actions

That means future work here should optimize for:

- safe placeholders
- deterministic builds
- privacy-preserving defaults
- easy migration from example content to private user-owned content

## Target pipeline

```text
markdown content
  -> normalized CV model
  -> optional AI personalization via GitHub Copilot
  -> committed personalized markdown in branch-based flow
  -> validated personalized/base model
  -> HTML render
  -> PDF build + validation + release/artifacts
```

## Markdown-first CV content model

### Proposed structure

```text
content/
  example/
    profile.md
    contact.md
    highlights.md
    skills.md
    education.md
    experience/
      role-01.md
      role-02.md
  my-profile/              # gitignored personal layer for adopters
profiles/
  default.yml
schemas/
  cv.schema.json
```

### Model rules

- Each section file uses **frontmatter + markdown body**.
- `profiles/default.yml` holds centralized placeholder identity fields such as name, email, phone, location, and PDF metadata strings.
- `content/example/` ships with complete but fictional sample content.
- `content/my-profile/` is the recommended private customization path and should be gitignored by default.
- A schema validates the assembled model before render or personalization.

### Data shape expectations

The normalized model should support at least:

- profile summary
- contact metadata
- experience entries with role, company, dates, location, stack, and bullets
- highlights/achievements
- skills grouped by category
- education
- optional keywords for metadata and personalization

## AI personalization stage (before HTML render)

The AI step should operate on the **normalized markdown-derived model**, not on raw HTML.

### Input contract

Inputs should include:

- `base_cv_model`
- `target_role`
- `target_company` (optional)
- `job_description` (optional)
- `focus_areas` (optional)
- `tone` (optional, constrained)
- `length_budget` per section

### Allowed edits

The model may only rewrite or reorder content in safe fields such as:

- profile summary
- highlight phrasing
- experience bullets
- keyword emphasis

### Disallowed edits

The model must not invent or alter:

- employers
- titles
- dates
- education facts
- certifications
- metrics or technologies not present in the base content
- personal identity and contact details

### Runtime behavior

- Require structured JSON output.
- Validate AI output against a schema.
- Fail closed: if validation fails, use the base model instead.
- Emit a diff artifact so changes are reviewable.

### Provider and model policy

- Initial implementation uses the **GitHub Copilot agent** as the only supported personalization provider.
- Users must be able to select the model from Copilot when running personalization.
- Alternative hosted providers are out of scope for the first implementation and should be treated as future work.

### Branch-based personalization workflow

Personalization should be modeled as a source-controlled content flow:

1. Create a personalization branch from the current default markdown content.
2. Run personalization against markdown-derived content, not against generated HTML.
3. Review and commit the AI-modified markdown files in that branch.
4. Generate HTML/PDF from the committed branch state.
5. Publish generated HTML/PDF as branch artifacts only; do not create releases from personalization runs.

## HTML render and PDF workflow compatibility

The HTML renderer should remain deterministic and should continue to produce a canonical `cv.html`-style output.

### Render layer

Proposed structure:

```text
templates/
  cv.njk
  partials/
    header.njk
    sidebar.njk
    experience-item.njk
    highlights.njk
scripts/
  build-cv.mjs
  validate-cv-data.mjs
```

### Compatibility requirements

Future implementation should preserve the existing workflow behavior expected from the private pipeline:

- HTML remains the direct input to PDF generation.
- Print CSS and `@page` behavior stay stable.
- PDF validation still checks text layer and A4 sizing.
- The default/canonical CV must render to exactly 2 pages.
- Any future mode that allows more than 2 pages must require an explicit opt-in setting and remain non-default.
- Metadata embedding remains part of the PDF build path.

### Workflow split

Recommended GitHub Actions shape:

1. `build-cv-html.yml`
   - runs on markdown/template/script changes
   - regenerates canonical HTML
   - fails if generated output is stale or invalid
2. `build-cv-pdf.yml`
   - preserves the established HTML -> PDF path for the default CV
   - enforces the exact 2-page default policy
   - performs validation and publishing/artifact steps for the canonical default CV
3. `build-cv-personalized.yml`
   - manual `workflow_dispatch`
   - runs AI personalization before HTML render
   - expects personalization changes to exist as committed markdown in a personalization branch
   - produces personalized artifacts only, with no release publishing
   - does not change the canonical default output

## Quality and privacy guardrails

### Quality guardrails

- Schema validation before render.
- Required-section checks before PDF generation.
- Deterministic HTML generation from the same input model.
- Exact 2-page validation for the default CV.
- Any future overflow mode must be explicit and separately validated.
- Snapshot or structured regression checks for critical headings and facts.
- Explicit fallback behavior for invalid AI output.

### Privacy guardrails

- Keep all committed sample content fictional.
- Centralize placeholders so adopters can replace them in one place.
- Never commit real API keys, prompt payload secrets, or user-specific personal data.
- Send only the minimum required content to GitHub Copilot for personalization.
- Prefer sanitized logs and metadata-only logging in CI.
- Do not add dedicated long-term prompt/response storage beyond normal git history and standard CI logs/artifacts.
- Revisit retention only if later product requirements justify it.

## Template-repo positioning and safe adopter customization

This section is specific to `bsakel/cv-manager-template` as a **public starter repo**.

### Safe customization model

Adopters should customize in a way that keeps the public template reusable:

1. Copy `content/example/` into `content/my-profile/`.
2. Replace identity placeholders in `profiles/default.yml`.
3. Update section markdown files with real content in the private layer only.
4. Run personalization in a private personalization branch, not on the public sample content.
5. Keep public sample content intact for future template users.

### Placeholder policy

The repo should ship obvious placeholders for:

- full name
- headline/role
- email
- phone
- location
- LinkedIn/GitHub URLs
- PDF metadata fields

Those placeholders should live in **one central config path first**, not be scattered across templates or workflows.

### Public/private split

Recommended adopter guidance:

- Use this repo as the template/public starting point.
- Maintain real data in a private fork or separate private repo.
- Sync tooling improvements from the template into the private repo, not the other way around for personal content.
- Treat `content/my-profile/` and similar personal layers as non-public by default.
- Commit AI-personalized markdown only in private personalization branches owned by the adopter.
- Treat generated personalized HTML/PDF as review artifacts, not release assets.

### Docs that should exist in the template

- `README.md` with a short start path
- `docs/quickstart.md` for first-time setup
- `docs/customization.md` for placeholder replacement and private-content flow
- `docs/ai-personalization.md` for Copilot model selection, branch workflow, artifact-only output, and review rules

## Phased rollout

### Phase 0 — Plan and repo contract

**Scope**

- Add planning docs.
- Lock in repository positioning as a public starter/template.
- Define the content, render, and workflow contracts.

**Definition of done**

- Planning doc committed.
- README links to the plan.
- Future contributors can tell what belongs in this repo vs a private adopter repo.

### Phase 1 — Markdown model and schema

**Scope**

- Introduce `content/example/`, `profiles/default.yml`, and `schemas/cv.schema.json`.
- Define the normalized CV model.

**Definition of done**

- Example content covers every required section.
- Schema validates the assembled model.
- Placeholder identity fields are centralized.

### Phase 2 — Deterministic HTML generator

**Scope**

- Add templates and build scripts.
- Generate canonical HTML from markdown content.

**Definition of done**

- Same input always produces the same HTML.
- Required classes/sections and print rules are present.
- The generated HTML is suitable for the existing HTML -> PDF workflow.

### Phase 3 — Preserve and wire the PDF workflow

**Scope**

- Add CI that validates generated HTML and preserves PDF generation behavior.
- Keep the default CV path stable while introducing the new source model.

**Definition of done**

- Canonical HTML is built automatically.
- PDF generation still runs from HTML.
- Exact 2-page, text-layer, and metadata checks are enforced on the default output.

### Phase 4 — AI personalization

**Scope**

- Add manual personalization workflow.
- Use the GitHub Copilot agent as the default personalization provider.
- Commit AI-edited markdown files in personalization branches.
- Enforce strict contracts and fallback behavior.

**Definition of done**

- Personalized runs operate on the normalized model before render.
- Users can choose the model in Copilot when running personalization.
- Personalized HTML/PDF are generated from committed markdown changes in the personalization branch.
- Personalized outputs are artifacts only and are never published as releases.
- Invalid AI output cannot silently ship.
- Base/default output remains unaffected.

### Phase 5 — Template hardening for adopters

**Scope**

- Add quickstart/customization docs.
- Finalize gitignore, placeholder, and privacy defaults.

**Definition of done**

- A new adopter can create a private personalized version without editing sample content in place.
- Public sample data remains fictional after customization guidance is followed.
- The repo clearly communicates how to keep personal data out of the public template.

## Recommended first implementation slice

To keep the rollout concrete, the first code-focused follow-up should implement:

1. `content/example/`
2. `profiles/default.yml`
3. `schemas/cv.schema.json`
4. `templates/cv.njk`
5. `scripts/build-cv.mjs`
6. `build-cv-html.yml`

That gets the repo to a useful deterministic baseline before introducing AI behavior.
