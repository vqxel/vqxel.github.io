# Reza Bagheri portfolio

A minimal GitHub Pages portfolio built with Jekyll, Markdown, and CSS. Project previews on the homepage and individual project pages are generated from the same files.

## Add or update a project

1. Copy a file in `_projects/` and give it a descriptive filename, such as `my-project.md`.
2. Edit the front matter at the top:
   - `title`, `category`, `period`, `role`, and `summary` describe the project.
   - `order` controls its position on the homepage.
   - `highlight` is an optional measured result shown on the card and detail page.
   - `tools` lists relevant tools and methods.
   - `image` and `image_alt` are optional. Put images in `images/` and use a path like `/images/example.jpg`.
   - `mark` is the large text shown on cards without an image.
3. Write the detailed project story below the second `---` using Markdown headings, paragraphs, lists, and images.

The project will appear on the homepage and at `/projects/your-filename/` when GitHub Pages builds the site.

## Site files

- `index.html`: homepage content and project list
- `_projects/`: project content
- `_layouts/`: shared page structure
- `style.css`: visual design
- `_config.yml`: Jekyll settings

## Preview locally on Fedora

Install Ruby and the native build tools once:

```bash
sudo dnf install ruby ruby-devel rubygem-bundler openssl-devel redhat-rpm-config gcc-c++ @development-tools
```

From this repository:

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
```

Open `http://localhost:4000`. Stop the server with Ctrl+C. GitHub Pages builds the same Jekyll source when changes are pushed to the publishing branch; opening `index.html` directly will show unprocessed Liquid tags.
