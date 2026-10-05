# Repository notes

This is Reza Bagheri's GitHub Pages portfolio. It uses Jekyll's built-in Markdown collections with no custom plugins or client-side JavaScript.

- `index.html` renders the homepage and loops over `site.projects`.
- `_projects/*.md` contains one project per file. Front matter supplies both the homepage preview and the project page metadata.
- `_layouts/default.html` contains the site header and footer. `_layouts/project.html` contains the project page structure.
- `style.css` contains the visual design.
- `_config.yml` enables output for the projects collection and sets project URLs.

To add a project, copy an existing `_projects/*.md` file and update its front matter and Markdown body. An image is optional. Keep summaries short and reserve technical detail for the body. Do not introduce placeholder links.

The site is intended for engineering recruiters and engineers: lead with ownership and measured results, then explain design and validation decisions on the project page. Preserve factual claims from Reza's source material and ask before inventing metrics or implementation details.
