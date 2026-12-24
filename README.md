# Anthony Lin's personal website

A small black-and-white site: HTML layouts, one CSS file, and Markdown posts. No JavaScript framework, database, or custom build scripts. GitHub Pages builds it with Jekyll. The only browser JavaScript is MathJax, loaded on posts to display equations.

## What to edit

| Change | File |
| --- | --- |
| Bio, name, social links, email, photo path | `_config.yml` |
| Home page wording and layout | `index.html` |
| Blog introduction | `blog/index.html` |
| Fonts, spacing, colors, mobile layout | `assets/style.css` |
| Shared header | `_layouts/default.html` |
| Individual post | `_posts/YYYY-MM-DD-title.md` |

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

## Preview locally

With Ruby 3.1 or newer and Bundler installed:

```sh
bundle exec jekyll serve
```

Open **http://localhost:4000**. Save changes to rebuild. For a repository site with a configured `baseurl`, include it in the local URL (for example `http://localhost:4000/personal-website/`).
