Use the [technical-design skill](https://github.com/emiljdev/skills/blob/main/skills/technical-design/SKILL.md) for design and review.

## Layout

- Use the skill's contained page sections pattern. `src/layouts/SiteLayout.astro` centers the header, content, command palette and footer in a shared 96rem container. Keep the theme and command controls together at the right of the header.
- On the homepage (`src/pages/index.astro`), put the full-width introduction above equal Projects and Notes columns. Center the introduction as a group within its section. Keep the heading, paragraphs and dark GitHub button (`src/components/GitHubButton.astro`) left-aligned within 60ch.
- Let the homepage fill the space between header and footer and grow with its content. Keep the two lists aligned, reduce their padding on short screens and stack Projects above Notes at widths up to 660px.
- Reuse `src/components/ProjectsSection.astro` and `src/components/NotesSection.astro` on the homepage and their respective list pages. On the homepage, omit visible list headings and put the panoramic seasonal horizon behind the introduction. On the Projects page, keep the compact horizon below the list. Both use `src/components/PixelField.astro`. Preview a season with `?season=spring`.
- Keep the shared layout in `src/styles/columns.css`. List pages pair a title section with one list. Note and project pages (`src/layouts/ArticleLayout.astro`) put the title, details, summary and optional Source button beside the Markdown. Use `src/components/Breadcrumb.astro` in the title section on both page types.

## Markdown content

- Notes: `src/content/notes/<slug>.md` with `title`, `date`, and `summary`.
- Projects: `src/content/projects/<name>.md` with `description`, `detail`, `icon`, `order`, and an optional `github` link.
- Lists show real content only. Remove any test items before committing.
- Keep the writing plain and concrete. Do not mention the employer.
