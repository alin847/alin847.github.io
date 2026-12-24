---
title: "Writing a post: a quick reference"
description: "A sample post with math, figures, tables, code, and references."
---

This is a sample post you can edit or delete. Each post is a Markdown file in `_posts/`. Markdown keeps the writing readable in a text editor, while supporting the tools you need for technical notes.

## Text and links

Write **bold text**, *italic text*, and `inline code`. Add a [hyperlink to MIT](https://www.mit.edu/), or link to a [section in this post](#equations).

> Blockquotes are useful for quotations or a short aside.

- Use a list to collect related ideas.
- Use numbered lists for steps.

## Equations

Use LaTeX syntax inside dollar signs for inline math, such as $O(n \log n)$ or $\alpha + \beta$. Put `$$` on their own lines for a centered equation:

$$
\mathcal{L}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \left(f_\theta(x_i) - y_i\right)^2
$$

You can also use matrices, sums, integrals, and aligned equations:

$$
\begin{aligned}
A &= \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \\
\det(A) &= 1 \cdot 4 - 2 \cdot 3 = -2.
\end{aligned}
$$

## Figures

Put images in `assets/images/`, then reference them with Markdown. The `relative_url` filter makes the path work on both a personal GitHub Pages site and a repository site.

![A client sends a request to a server, which queries a database.]({{ '/assets/images/example-figure.svg' | relative_url }})

*Figure 1. A simple request flow.*
{: .figure-caption}

Use a descriptive image label so the figure is accessible to people using screen readers. PNG, JPG, SVG, and GIF files all work.

## Tables

| Operation | Array | Hash table (average) |
| :--- | :--- | :--- |
| Access by index | $O(1)$ | — |
| Find by value or key | $O(n)$ | $O(1)$ |
| Append / insert | $O(1)$ amortized | $O(1)$ amortized |

## Code snippets

Use three backticks and a language name for syntax highlighting. Here is a small Python example:

```python
def prefix_sums(values):
    """Return the cumulative sum at each position."""
    result = []
    total = 0
    for value in values:
        total += value
        result.append(total)
    return result

print(prefix_sums([2, 3, 5]))  # [2, 5, 10]
```

## References and footnotes

You can use numbered references such as [\[1\]](#reference-1), or add footnotes directly to a sentence.[^markdown]

1. <span id="reference-1"></span> John Gruber. [Markdown syntax](https://daringfireball.net/projects/markdown/syntax/).

[^markdown]: Footnotes keep extra context out of the main text. Write the footnote definition anywhere below its first use.
