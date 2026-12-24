# Anthony Lin's personal website

A small black-and-white site: HTML layouts, one CSS file, and Markdown posts. No JavaScript framework, database, or custom build scripts. GitHub Pages builds it with Jekyll. The only browser JavaScript is MathJax, loaded on posts to display equations.

## Publish changes on GitHub Pages

Repository: [alin847/alin847.github.io](https://github.com/alin847/alin847.github.io). Website: [alin847.github.io](https://alin847.github.io/).

GitHub Pages publishes from **main**, **/ (root)**, using its built-in Jekyll build. The entry file is `index.html`. There is no custom deployment workflow to maintain.

Edit files directly on GitHub and commit to `main`, or edit this folder locally and run:

```sh
git add .
git commit -m "Update website"
git push origin main
```

Each push rebuilds and publishes the site automatically. Check deployment progress in the repository's [Actions tab](https://github.com/alin847/alin847.github.io/actions). If you edit from multiple computers or on GitHub, run `git pull --ff-only` before starting local changes.

To restore the publishing settings if needed, open **Settings → Pages**, select **Deploy from a branch**, then **main** and **/ (root)**, and save.

For a repository named something else, such as `personal-website`, set `baseurl: "/personal-website"` in `_config.yml`. The address will be `https://alin847.github.io/personal-website/`. For `alin847.github.io` itself, leave `baseurl: ""`.

Do not add a `.nojekyll` file: this site needs Jekyll to render the posts and layouts. GitHub builds the source into static HTML; opening the source `index.html` directly in a browser will not render its templates.

GitHub's documentation: [Jekyll and GitHub Pages](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll), [configure a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## What to edit

| Change | File |
| --- | --- |
| Bio, name, social links, email, photo path | `_config.yml` |
| Home page wording and layout | `index.html` |
| Blog introduction | `blog/index.html` |
| Fonts, spacing, colors, mobile layout | `assets/style.css` |
| Shared header | `_layouts/default.html` |
| Individual post | `_posts/YYYY-MM-DD-title.md` |

After changing `_config.yml`, restart the local preview server. GitHub does this automatically on deployment.

## Replace the profile picture

1. Add your photo as `assets/images/profile.jpg`.
2. Set `profile_image: /assets/images/profile.jpg` in `_config.yml`.
3. In `index.html`, change the image's `alt` to `Anthony Lin`.

The image is cropped to a circle automatically. A square image works best.

## Add a blog post

1. Copy `templates/post.md` into `_posts/`.
2. Name it `YYYY-MM-DD-your-title.md`, for example `2026-12-24-database-notes.md`.
3. Edit the `title` and `description` between the `---` lines. Keep quotes around them so colons and other punctuation work.
4. Write Markdown below the second `---`.
5. Commit the file. It appears on the blog page and, if among the three newest posts, on the home page.

The date comes from the filename. Future-dated posts stay hidden until that date and a subsequent build. For a private work in progress, use `_drafts/your-title.md` and preview with `bundle exec jekyll serve --drafts`. Drafts are not published.

To show an update date, add `updated: 2026-12-25` to the front matter. Posts stay ordered by their original publication date; the home and blog lists show the update date when present. Add `math: false` to a post's front matter if it does not need MathJax.

The **Writing a post: a quick reference** sample is saved in `templates/markdown-reference.md` for your reference and is not published. Both lists have an empty state when there are no posts.

## Markdown cheat sheet

````markdown
## Section heading

**Bold**, *italic*, `inline code`, and [a link](https://example.com).

- A bullet
- Another bullet

1. First step
2. Second step

> A quotation.

Inline math: $\alpha + \beta = \gamma$.

Display math (leave blank lines around it):

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

![Describe the figure]({{ '/assets/images/my-figure.png' | relative_url }})

*Figure 1. Your caption.*
{: .figure-caption}

| Name | Value |
| --- | --- |
| Example | 42 |

```python
print("Hello, world!")
```

A statement with a footnote.[^source]

[^source]: Author, [Title](https://example.com), year.
````

Math uses LaTeX notation through MathJax; you don't need a `.tex` file. MathJax is fetched from jsDelivr, so equations need an internet connection to typeset. Other content remains readable without JavaScript. Dollar amounts can be escaped as `\$20`.

For a numbered bibliography, use the sample post's references section. For complex figures or tables, you can put ordinary HTML in Markdown (leave blank lines around HTML blocks). Markdown handles most posts without that.

## Preview locally (optional)

You can edit and publish entirely in GitHub's web editor. A local preview is useful but not required.

With Ruby 3.1 or newer and Bundler installed:

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Open **http://localhost:4000**. Save changes to rebuild. For a repository site with a configured `baseurl`, include it in the local URL (for example `http://localhost:4000/personal-website/`).

To check a production build:

```sh
bundle exec jekyll build
```

The generated website goes in `_site/`. Edit the source files, not `_site/`.
