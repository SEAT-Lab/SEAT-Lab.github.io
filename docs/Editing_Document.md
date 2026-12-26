# SEAT-Lab Website Card Documentation

This document provides guidelines for adding and managing content cards across the SEAT-Lab website. Cards are the primary HTML patterns used to display structured information.

For repository setup, local preview, and publishing, see [Site_Development.md](Site_Development.md). For a quick overview, see the [README](../README.md).

## Table of Contents

1. [Card Types Overview](#card-types-overview)
2. [Publications Page](#publications-page-publicationshtml)
3. [Projects Page](#projects-page-projectshtml)
4. [Homepage](#homepage-indexhtml)
5. [Team page](#team-page-teamhtml)
6. [CSS Classes Reference](#css-classes-reference)
7. [Adding New Content](#adding-new-content)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)

## Card Types Overview

| Card type | CSS class | Location | Notes |
|-----------|-----------|----------|-------|
| Publication (full) | `publication-detailed-card` | `publications.html` | Authors, venue, keywords, links; abstract optional |
| Publication (homepage) | `publication-highlight-card` | `index.html` | Compact preview with year badge and `pub-tag` labels |
| Project (full) | `project-card` | `projects.html` | Collapsible details, `tech-tag` labels |
| Project (homepage) | `project-preview-card` | `index.html` | Short summary; links to `projects.html` |
| Faculty / group | `person-card` | `index.html`, `team.html` | Team section; may contain a `researcher-list` |
| Team member row | `researcher-item` | `index.html`, `team.html` | Simple name/focus, or expandable bio |
| Collaborator | `collaborator-item` | `index.html` | Always visible; no expand/collapse |
| Research focus | `skill-category` | `index.html` | Tag groups under Research |
| About blurb | `overview-card` | `index.html` | Lab description text |
| Contact blocks | `contact-*-card` | `index.html` | Primary contact, collaboration |
| Former member (team page) | `former-members-table` row | `team.html` | Unlisted page (not linked, hidden from search); keep in step with `index.html` |

There is no shared generic `.card` wrapper. Copy an existing card of the same type and edit its content.

## Publications Page (`publications.html`)

Year sections are controlled by `publications.js` (click handlers, expand/collapse, and counts). Do **not** add `onclick` attributes to year headers.

### Adding a publication to an existing year

1. Find the correct `.year-content` block (e.g. `#year-2026`).
2. Copy an existing `.publication-detailed-card` inside that block.
3. Update title, authors, venue, keywords, and action links.

**Year section structure:**

```html
<div id="year-2026" class="year-section">
    <div class="year-header">
        <h3><i class="fas fa-calendar-alt"></i> 2026 <span class="publication-count">(1 publication)</span></h3>
        <i class="fas fa-chevron-down toggle-icon"></i>
    </div>
    <div class="year-content">
        <!-- publication-detailed-card entries here -->
    </div>
</div>
```

**Publication card template:**

```html
<div class="publication-detailed-card">
    <div class="publication-content">
        <h4>Publication Title</h4>
        <div class="publication-authors">
            <span class="author">Author One</span>,
            <span class="author">Author Two</span> et al.
        </div>
        <div class="publication-venue">
            <i class="fas fa-journal-whills"></i>
            Journal or Conference Name, year, pages
        </div>
        <!-- Optional: include for poster abstracts or when a summary helps -->
        <div class="publication-abstract">
            <h5><i class="fas fa-file-text"></i> Abstract</h5>
            <p>Short abstract text...</p>
        </div>
        <div class="publication-keywords">
            <span class="keyword">Machine Learning</span>
            <span class="keyword">Acoustics</span>
            <span class="keyword">Sensors</span>
        </div>
        <div class="publication-actions">
            <a href="https://doi.org/..." target="_blank" class="publication-action-btn primary">
                <i class="fas fa-external-link-alt"></i> View Paper
            </a>
        </div>
    </div>
</div>
```

Use `<i class="fas fa-university"></i>` in `.publication-venue` for symposium or institutional entries instead of the journal icon.

### Adding a new year

1. Add a new `.year-section` with `id="year-YYYY"` at the top of `.publications-by-year` (newest year first).
2. Add a matching entry to the floating TOC in the same file:

```html
<li class="toc-item"><a href="#year-2027" class="toc-link"><span>2027</span> <span class="count">(0)</span></a></li>
```

3. Place one or more `.publication-detailed-card` entries inside `.year-content`.

**Counts:** `publications.js` recalculates `.publication-count` in each year header and `.count` in the TOC on page load. Placeholder counts in HTML are fine; they update automatically. You still need to add a TOC row manually for a brand-new year.

**Default expand behavior:** Only the current calendar year opens on load. If that year section does not exist, the first year section opens instead.

### Keywords

Each keyword is a plain tag: `<span class="keyword">Deep Neural Networks</span>`. All keywords look the same, so no category class is needed.

## Projects Page (`projects.html`)

Project cards collapse via `script.js`. Copy an existing `.project-card` and edit content.

```html
<div class="project-card">
    <div class="project-collapsible-header">
        <div class="project-header">
            <h3>Project Title</h3>
        </div>
        <button class="project-collapse-btn" aria-label="Toggle project details" aria-expanded="true">
            <i class="fas fa-chevron-down"></i>
        </button>
    </div>
    <p>Short summary visible when collapsed...</p>

    <div class="project-details">
        <div>
            <h4><i class="fas fa-microscope"></i> Research Objectives</h4>
            <ul>
                <li>Objective 1</li>
            </ul>
        </div>
        <div>
            <h4><i class="fas fa-tools"></i> Methodology</h4>
            <ul>
                <li>Method 1</li>
            </ul>
        </div>
        <!-- Other groups are fine (e.g. System Features, Publications) -->
    </div>

    <div class="project-tech">
        <span class="tech-tag primary">Main Technology</span>
        <span class="tech-tag">Supporting Tag</span>
    </div>
</div>
```

- Each group in `.project-details` goes in its own `<div>` with an `<h4>`; the groups sit side by side when there is room.
- `.project-details` may also include `.project-links` with `.project-link-btn` where needed.

## Homepage (`index.html`)

### Faculty (`person-card`)

Faculty entries use a full `.person-card` with name, title, description, and links:

```html
<div class="person-card">
    <div class="person-info">
        <h3>Faculty Professor</h3>
        <p class="person-name">Dr. Name</p>
        <p class="person-title">Title, School</p>
        <p class="person-description">Bio paragraph...</p>
        <div class="person-links">
            <a href="mailto:email@purdue.edu" class="person-link">
                <i class="fas fa-envelope"></i> Contact
            </a>
        </div>
    </div>
</div>
```

### Students and alumni (`researcher-item`)

Grouped inside a `.person-card` → `.researcher-list`. Add `wide-card` to a group's card (`person-card wide-card`) to give it the full row; Graduate Students uses it because it is the longest list. People in a wide card, and collaborators, are placed three across when their number divides by three and two across otherwise, so no layout edits are needed when someone joins or leaves.

Use one of two patterns:

**Simple entry** (name and role only):

```html
<div class="researcher-item">
    <p class="person-name">Student Name</p>
    <p class="person-focus">MS Student in Engineering Technology</p>
</div>
```

**Expandable entry** (bio and links):

```html
<div class="researcher-item">
    <div class="researcher-header">
        <div class="researcher-basic-info">
            <p class="person-name">Student Name</p>
            <p class="person-focus">MS Student in Engineering Technology</p>
        </div>
        <button class="researcher-toggle" aria-label="Toggle details" aria-expanded="false">
            <i class="fas fa-chevron-down"></i>
        </button>
    </div>
    <div class="researcher-details">
        <p class="person-description">Bio paragraph...</p>
        <div class="person-links">
            <a href="mailto:email@purdue.edu" class="person-link">
                <i class="fas fa-envelope"></i> Contact
            </a>
        </div>
    </div>
</div>
```

Toggle behavior is handled by `script.js`. Only add a `.researcher-toggle` when there is extra detail worth hiding.

**Former member** (inside `.researcher-list.names-list`): the Former Lab Members card starts closed (`collapsible-card collapsed`) and opens to a list of names. A click on a name opens that person's details, one person at a time. Every former member needs the toggle, and the role line goes inside `.researcher-details`:

```html
<div class="researcher-item">
    <div class="researcher-header">
        <div class="researcher-basic-info">
            <p class="person-name">Former Member</p>
        </div>
        <button class="researcher-toggle" aria-label="Details for Former Member" aria-expanded="false">
            <i class="fas fa-chevron-down"></i>
        </button>
    </div>
    <div class="researcher-details">
        <p class="person-focus">B.S. Degree, May 2025 - Current job</p>
        <p class="person-description">Bio paragraph (optional)...</p>
    </div>
</div>
```

### Collaborators (`collaborator-item`)

Collaborators are **always visible**. Do not add a toggle button.

Place entries under the correct `.collaborator-category` (Purdue vs External):

```html
<div class="collaborator-item">
    <div class="collaborator-header">
        <div class="collaborator-basic-info">
            <h4>Dr. Collaborator Name</h4>
            <p class="collaborator-department">Title and Institution</p>
        </div>
    </div>
    <div class="collaborator-details">
        <p class="collaborator-focus">Project: Short project description</p>
        <div class="collaborator-links">
            <a href="https://example.com" target="_blank" class="collaborator-link">
                <i class="fas fa-globe"></i> Website
            </a>
        </div>
    </div>
</div>
```

### Research focuses (`skill-category`)

```html
<div class="skill-category">
    <h3><i class="fas fa-ear-listen"></i> Area Title</h3>
    <div class="skill-tags">
        <span class="skill-tag primary">Primary Topic</span>
        <span class="skill-tag">Related Topic</span>
    </div>
</div>
```

### Homepage project preview (`project-preview-card`)

```html
<div class="project-preview-card">
    <div class="project-preview-header">
        <h3>Project Title</h3>
    </div>
    <p class="project-preview-description">One or two sentences...</p>
    <div class="project-preview-tech">
        <span class="tech-tag">Tag One</span>
        <span class="tech-tag">Tag Two</span>
    </div>
</div>
```

Add full project write-ups on `projects.html`; keep previews brief here.

### Homepage publication highlight (`publication-highlight-card`)

Uses `pub-tag` (not `keyword`) for labels:

```html
<div class="publication-highlight-card">
    <div class="publication-year-badge">2025</div>
    <div class="publication-content">
        <h4>Publication Title</h4>
        <p class="publication-authors">Author One, Author Two</p>
        <p class="publication-venue">Venue or journal</p>
        <div class="publication-tags">
            <span class="pub-tag">Topic One</span>
            <span class="pub-tag">Topic Two</span>
        </div>
        <div class="publication-links">
            <a href="https://doi.org/..." target="_blank" class="publication-link">
                <i class="fas fa-external-link-alt"></i> View Paper
            </a>
        </div>
    </div>
</div>
```

When adding a major publication, update both `publications.html` and, if it should be featured, this homepage section.

### Contact section

Contact uses dedicated card classes (`contact-main-card`, `contact-collaboration-card`). Edit text and links in place rather than copying from other card types.

### Funding section (optional)

Not on the page yet. To add it, paste this above the Contact section in `index.html`:

```html
<section id="funding" class="content-section">
    <h2><i class="fas fa-award"></i> Funding &amp; Acknowledgments</h2>
    <div class="section-content">
        <div class="funding-grid">
            <div class="funding-item">
                <div class="funding-icon"><i class="fas fa-award"></i></div>
                <div class="funding-info">
                    <h3>Funding Source</h3>
                    <p class="funding-award">Award #: ...</p>
                    <p>Description of the grant and research supported.</p>
                </div>
            </div>
        </div>
    </div>
</section>
```

## Team page (`team.html`)

This page repeats the team list from `index.html`. It is not linked from the site and is marked `noindex`, but anyone with the address can open it. When a member joins, leaves, or changes details, update both files.

- **Current members** use the same `person-card` and `researcher-item` markup as the homepage, except that bios always show (no toggle button). In the Graduate Students card, a person with a `person-description` gets a full row.
- **Former members** are rows in `.former-members-table`. If the current position is unknown, use `<td class="no-position">—</td>`, which is hidden on phones.

Only list `purdue.edu` email addresses, for current and former members. Do not publish personal addresses such as Gmail; use LinkedIn or a work website instead.

## CSS Classes Reference

### Publication page

- `.year-section`, `.year-header`, `.year-content`, `.toggle-icon`, `.publication-count`
- `.publication-detailed-card`, `.publication-content`, `.publication-authors`, `.author`
- `.publication-venue`, `.publication-abstract`, `.publication-keywords`, `.keyword`
- `.publication-actions`, `.publication-action-btn`

### Projects

- `.project-card`, `.project-collapsible-header`, `.project-collapse-btn`, `.project-details`, `.project-tech`, `.tech-tag`

### Homepage

- `.person-card`, `.person-info`, `.researcher-list`, `.researcher-item`, `.researcher-toggle`, `.researcher-details`
- `.collaborator-category`, `.collaborator-item`, `.collaborator-details`
- `.skill-category`, `.skill-tag`, `.overview-card`
- `.project-preview-card`, `.publication-highlight-card`, `.pub-tag`
- `.contact-main-card`, `.contact-collaboration-card`, and related contact classes

### State classes (applied by JavaScript)

- `.researcher-item.expanded` — open bio on homepage
- `.project-card.expanded` / `.project-card.collapsed` — project detail visibility on `projects.html`
- `.year-section.expanded` — open year on `publications.html`

## Adding New Content

1. Identify the page and section (see table above).
2. Copy an existing card of the **same type** from that section.
3. Replace text, links, and tags.
4. For a new publication year, add the year section **and** a TOC link.
5. Preview locally (`python local-support/local_server.py`), then commit to `main`.
6. Publish to the live site when ready (`git push origin main:publish` — see [Site_Development.md](Site_Development.md)).

### Content guidelines

- Keep titles concise; use standard academic formatting for publications.
- Use `target="_blank"` on external links.
- Include `aria-label` on toggle buttons.
- Bump the `?v=` query on `styles.css` in HTML files after CSS changes so browsers load the new styles.

## Best Practices

- Copy from live cards instead of using generic templates.
- Match tag conventions: `keyword` on the publications page, `pub-tag` on homepage highlights, `tech-tag` on projects.
- After editing publications, reload `publications.html` and confirm year counts and expand/collapse behavior.

## Troubleshooting

| Issue | What to check |
|-------|----------------|
| Card layout looks wrong | HTML structure matches a working card of the same type; classes spelled correctly |
| Styles not updating | Hard refresh; bump `styles.css?v=...` in HTML |
| Live site unchanged | Changes may be on `main` only — push to `publish` |
| Year section won't open | `publications.js` loaded on `publications.html`; `.year-header` has no inline `onclick` |
| Researcher bio won't expand | `.researcher-toggle` inside `.researcher-item`; `script.js` loaded |
| Project won't collapse | `.project-collapse-btn` present; test on `projects.html` |

If something still fails, compare against a similar working card in the same file and check the browser console for JavaScript errors.

---

**Last Updated**: December 2026  
**Maintained by**: Max Chen
