# welcome-to-cdocs
This is the docs repository strictly for Casey Brown. You can leave a comment if you'd like, but no contributors are allowed :)

## About

This repository holds the source for Casey Brown's technical writing portfolio, published at **https://caseybrown.world**.

The site is built with [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/). It uses the [portfolYOU](https://github.com/yousinix/portfolYOU) remote theme, with a custom navigation bar and styles layered on top.

## Repository structure

```
.
├── _config.yml               # Site settings: title, URL, baseurl, theme, plugins
├── _data/
│   └── navigation.yml        # Top navigation drop-down menus and their links
├── _includes/
│   ├── footer.html           # Replaces the theme's footer; leaves out the theme credit
│   └── navbar.html           # Replaces the theme's navbar; builds menus from navigation.yml
├── assets/
│   └── css/style.scss        # Custom styles applied on top of the theme
├── images/                   # Images used on the site (headshot, diagrams)
├── js/                       # Custom JavaScript
├── index.md                  # Home page
├── pages/
│   └── about.md              # About me page (/about/)
├── blog-posts/               # Blog posts (using AI to reimagine your IA)
├── projects/                 # Portfolio projects (documentation plan)
├── writing-samples/          # Writing samples (docs-as-code articles)
├── docs/                     # Placeholder for future docs projects
├── styles/                   # Vale style packages: Google, proselint, alex, Readability
├── .vale.ini                 # Vale configuration (which styles apply to which files)
├── .github/workflows/
│   └── vale.yml              # Runs Vale on every push and pull request
├── CODEOWNERS                # Requires review from @caseyabrown on all changes
├── Gemfile / Gemfile.lock    # Ruby dependencies (pinned to the GitHub Pages versions)
├── .ruby-version             # Ruby version the site needs locally (3.3)
└── README.md
```

The following folders are generated locally and ignored by Git, so don't edit or commit them:

| Folder | What it is |
| --- | --- |
| `_site/` | The built website that Jekyll outputs. It's rebuilt on every build. |
| `.jekyll-cache/` | Jekyll's build cache. |
| `vendor/`, `.bundle/` | Locally installed Ruby gems and Bundler settings. |

## Run the site locally

The site needs Ruby 3.3, the version in `.ruby-version`. The Ruby that comes with macOS (`/usr/bin/ruby`, version 2.6) is too old, and Ruby 4 doesn't work with the GitHub Pages gems.

### One-time setup

1. Install Ruby 3.3 with [Homebrew](https://brew.sh/):

   ```sh
   brew install ruby@3.3
   ```

2. Put Ruby 3.3 ahead of the system Ruby on your `PATH` by adding this line to the end of `~/.zshrc`:

   ```sh
   export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"
   ```

3. Open a new terminal and confirm the version:

   ```sh
   ruby -v
   ```

   The output starts with `ruby 3.3`.

4. Install the dependencies:

   ```sh
   bundle install
   ```

### Preview your changes

1. Start the local server:

   ```sh
   bundle exec jekyll serve --livereload
   ```

2. Open http://localhost:4000/ in your browser.

When you save a file, Jekyll rebuilds the site and the browser reloads on its own. Keep these exceptions in mind:

- Changes to `_config.yml` need a restart. Press `Ctrl+C` and run the serve command again.
- If a page still looks out of date, stop the server, run `bundle exec jekyll clean`, and start it again.

### Troubleshooting

| Error | Fix |
| --- | --- |
| `Could not find 'bundler' (4.0.23)` | The terminal is still using the macOS system Ruby. Open a new terminal, or check that the `PATH` line is in `~/.zshrc`. |
| `Address already in use` | Another server is already running on port 4000. Stop it, or run `bundle exec jekyll serve --livereload --port 4001`. |

## Add a page

1. Create a Markdown file in the right folder (for example, `writing-samples/my-new-sample.md`) and start it with front matter:

   ```yaml
   ---
   layout: page
   title: My new sample
   permalink: /writing-samples/my-new-sample/
   ---
   ```

2. To show the page in the navigation bar, add it under the right menu in `_data/navigation.yml`:

   ```yaml
   - title: Writing samples
     children:
       - title: My new sample
         url: /writing-samples/my-new-sample/
   ```

3. Link to images and other pages with the `relative_url` filter so links keep working if a base path is ever configured:

   ```md
   ![Description of the image]({{ '/images/my-image.png' | relative_url }})
   [Another page]({{ '/writing-samples/another-page/' | relative_url }})
   ```

   A plain relative path such as `images/my-image.png` resolves against the page's own URL and breaks.

## Move a page and redirect its old URL

A page's URL comes from its `permalink`, not from the folder it's in. If you move a file without updating the `permalink`, the page stays at its old URL and links to the new one return a 404.

1. Move the Markdown file to its new folder.

2. In the page's front matter, change `permalink` to the new URL and list the old URL under `redirect_from`:

   ```yaml
   ---
   layout: page
   title: Using AI to reimagine your IA
   permalink: /blog-posts/using-ai-to-reimagine-your-ia/
   redirect_from:
     - /projects/using-ai-to-reimagine-your-ia/
   ---
   ```

   If the page moves again, add each old URL to the list.

3. Update links to the page, including its `url` in `_data/navigation.yml`.

4. Preview the site locally and check that the new URL loads. Then check the built redirect page, such as `_site/projects/using-ai-to-reimagine-your-ia/index.html`, to confirm that it points to the new URL.

The `jekyll-redirect-from` plugin, turned on in `_config.yml`, creates a small page at each old URL that sends visitors to the new one.

## Style checks

[Vale](https://vale.sh/) checks every Markdown file against the Google developer documentation style guide, `proselint`, `alex` (inclusive language), and readability rules. The GitHub Actions workflow runs it on every push and pull request.

To run it locally, [install Vale](https://vale.sh/docs/install) and run:

```sh
vale .
```

## Analytics

[Google Analytics](https://analytics.google.com/) counts visits to the published site. The theme adds the tracking script, and the `analytics` settings in `_config.yml` turn it on and hold the measurement ID. Local previews and my internal IP address isn't counted.

## Publishing

GitHub Pages builds and publishes the site from the `main` branch. Changes go live a few minutes after they're merged.

© 2026 Casey Brown. All rights reserved.
