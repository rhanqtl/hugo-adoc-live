# AsciiDoc Live

**English** | [简体中文](README.zh-Hans.md) | [繁體中文](README.zh-Hant.md)

AsciiDoc Live is a minimal Hugo theme for long-form technical articles. Its restrained visual style takes cues from PaperMod. The reading layout features a top navigation bar, an article column, and an on-page table of contents. The theme uses the [Asciidoctor default stylesheet documentation](https://docs.asciidoctor.org/asciidoctor/latest/html-backend/default-stylesheet/) and [stylesheet source](https://github.com/asciidoctor/asciidoctor/blob/v2.0.x/src/stylesheets/asciidoctor.css) as references for HTML5 element coverage.

The theme runs without a frontend framework. Articles, site navigation, and Asciidoctor's native footnote links work with JavaScript disabled. JavaScript adds reading preferences, code copying, table of contents highlighting, backlinks for repeated references, and margin notes on extra-wide screens.

See the theme in use at [blog.rhanqtl.com](https://blog.rhanqtl.com).

## Highlights

- **Long-form reading.** The layout centers on the article, with an on-page table of contents, metadata, tags, links to adjacent articles, and print styles.
- **AsciiDoc throughout.** The configuration, archetype, example site, styles, and scripts are designed around the `.adoc` workflow. The theme styles Asciidoctor's HTML5 output directly, including its built-in blocks, lists, tables, footnotes, and bibliographies.
- **Reading controls.** The theme includes light and dark modes, a reading progress indicator, adjustable text size, code copying, reduced-motion support, and a collapsible table of contents on smaller screens.
- **English and Chinese typography.** The body font stack uses Inter and Noto Sans SC, and code blocks use Maple Mono. The installation example includes Hugo settings for CJK content.
- **Technical writing tools.** The theme integrates native Asciidoctor math, Hugo Chroma highlighting, and interactive embeds for Compiler Explorer and C++ Insights.
- **References with return links.** Repeated references to a named footnote or bibliography entry get a backlink for each occurrence. The `xref` shortcode resolves Hugo page permalinks at build time and fails the build if the target is missing.
- **Responsive margin notes.** A sidebar with the `sidenote` role moves into the right margin when there is enough room and stays in the article flow on smaller screens.
- **Hugo 0.146+ layout conventions.** Theme resources and the example site live in separate directories. The configuration below covers Asciidoctor TOC extraction, working directories, executable permissions, and extension loading.

## Features

- Top navigation, an article column about 47rem wide, and a left-hand table of contents on extra-wide screens. Tablets and phones use a collapsible table of contents before the article.
- Social icons in the header and footer, with built-in icons for GitHub, Twitter, Reddit, Stack Overflow, and RSS.
- Inter and Noto Sans SC for body text, loaded through Google Fonts in the example. Code blocks use Maple Mono.
- Fluid typography, reader-controlled text size, light and dark modes that follow system preferences, reading progress, print styles, and reduced-motion support.
- Styles for Asciidoctor HTML5 elements including section anchors, admonitions, sidebar/example/open blocks, source and literal blocks, callouts, quotations, verse, image/audio/video blocks, STEM blocks, list types and markers, definition and horizontal lists, checklists, UI macros, built-in roles, table frames/grids/stripes/alignment, footnotes, and bibliographies.
- Inline and display equations via Asciidoctor's native `latexmath` and `stem` syntax. The theme loads MathJax as needed and lets long equations scroll horizontally.
- Footnote links and backlinks, including a return link for every reference to a repeated named footnote.
- Bibliography links with `↩1`, `↩2`, and other numbered backlinks for repeated citations.
- Native AsciiDoc syntax for in-document cross-references and a permalink-aware `xref` shortcode for links across Hugo pages.
- Standard sidebars and responsive `sidenote` blocks.
- Responsive iframe shortcodes for Compiler Explorer and C++ Insights, with lazy loading, sandboxing, and links to open the tools in a new window.

## Requirements

- Hugo 0.146 or later, either Standard or Extended.
- Ruby and Asciidoctor 2.0. Hugo invokes the external `asciidoctor` executable to render `.adoc` files. Make sure it is on your `PATH`.

Check your versions with these commands.

```sh
hugo version
asciidoctor --version
```

## Theme directory structure

The theme follows the template layout introduced in Hugo 0.146. Page templates live directly under `layouts`, with partials and shortcodes under `_partials` and `_shortcodes`. The `exampleSite` directory contains the demo site's configuration, content, and static files.

```text
adoc-live/
├── archetypes/
│   └── default.adoc
├── assets/
│   ├── css/main.css
│   └── js/main.js
├── layouts/
│   ├── _partials/
│   ├── _shortcodes/
│   ├── baseof.html
│   ├── home.html
│   ├── page.html
│   ├── section.html
│   ├── taxonomy.html
│   ├── term.html
│   └── 404.html
├── exampleSite/
│   ├── content/
│   ├── static/
│   └── hugo.toml
├── hugo.toml
└── theme.toml
```

The root `hugo.toml` declares the compatible Hugo version, and `theme.toml` contains the theme metadata. Generated site files stay out of the theme repository.

## Installation

Add the theme under your site's `themes/adoc-live` directory.

```sh
git submodule add YOUR_THEME_REPOSITORY themes/adoc-live
```

Enable the theme and Asciidoctor in your site's `hugo.toml`. This example uses a Chinese-language locale and enables CJK word counting. Set `toc = "auto"` so Hugo can extract the Asciidoctor table of contents and pass it to the theme through `.TableOfContents`. Both the left-hand and collapsible tables of contents depend on this setting.

```toml
theme = "adoc-live"
locale = "zh-CN"
hasCJKLanguage = true

[params]
description = "A short description of your site"
dateFormat = "2006-01-02"
repositoryURL = "https://github.com/you/repo" # Optional
enableRSS = true
fontCSS = "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+SC:wght@400;500;600;700;800&display=swap"
mapleFontCSS = "https://fontsapi.zeoseven.com/442/main/result.css"

# Uncomment this section in your site configuration to enable Disqus.
# [services.disqus]
# shortname = "your-forum-shortname"

[[params.socialIcons]]
name = "github"
url = "https://github.com/you"

[[params.socialIcons]]
name = "twitter"
url = "https://twitter.com/you"

[[params.socialIcons]]
name = "reddit"
url = "https://www.reddit.com/user/you"

[[params.socialIcons]]
name = "stackoverflow"
url = "https://stackoverflow.com/users/123456/you"

[markup.asciidocExt]
backend = "html5"
failureLevel = "warn"
noHeaderOrFooter = true
safeMode = "safe"
workingFolderCurrent = true

[markup.asciidocExt.attributes]
icons = "font"
sectanchors = ""
experimental = ""
stem = "latexmath"
toc = "auto"
idprefix = ""
idseparator = "-"
imagesdir = "/images"

[markup.tableOfContents]
startLevel = 2
endLevel = 4

[markup.highlight]
noClasses = false
style = "onedark"

[security.exec]
allow = ["^asciidoctor$"]
```

`failureLevel = "warn"` makes warnings such as broken references and deprecated syntax fail the build, which is useful in a documentation site's CI. For a gradual migration, you can start with Asciidoctor's default `fatal` level.

The example loads Inter and Noto Sans SC from Google Fonts and Maple Mono from ZeoSeven Fonts. To self-host these fonts, put the font files in your site's `static/fonts` and the `@font-face` stylesheets in `static/css`. Set `fontCSS` and `mapleFontCSS` to the paths of those stylesheets. The full font files are distributed separately from the theme.

## Site search

Create `content/search.md` with the following front matter to publish the search page at `/search/`. The navigation bar's search form sends queries to this page. Result excerpts display up to five lines and highlight matching terms.

```toml
+++
title = "Search"
layout = "search"

[build]
list = "never"
+++
```

Enable JSON output for the homepage in your site's Hugo configuration.

```toml
[outputs]
home = ["HTML", "RSS", "JSON"]
```

Hugo builds `/index.json` from published regular pages. The index contains each article's title, summary, plain text, tags, categories, date, and relative link. Search runs entirely in the browser.

## Disqus comments

Register a forum with Disqus and set its shortname under `[services.disqus]`. Before publishing, add your production domain under **Settings → General → Trusted Domains** in Disqus. Add any preview domains you use as well. Choose **Auto** under **Appearance** so the comment box follows the reader's current light or dark mode when it first loads.

When Disqus is configured, the theme shows a **Load comments** (加载评论) button after the article. The browser contacts Disqus only after the reader clicks it. To hide the button on a page, set `comments = false` in its front matter. The default thread identifier combines the language prefix and the content file's unique ID. You can pin the appropriate fields to keep an existing discussion when moving a page or changing its permalink.

```toml
comments = false # Optional. Hides comments on this page.
disqus_identifier = "zh:legacy-lowering-lifecycle"
disqus_url = "https://example.com/old/lowering-lifecycle/"
disqus_title = "The lifecycle of a lowering pass"
```

`disqus_identifier`, `disqus_url`, and `disqus_title` override the default thread identifier, canonical URL, and page title respectively. A URL or content file migration typically requires only the first two fields. Disqus hosts the iframe and controls its internal styles. The theme matches the surrounding container, initial color scheme, and link color to the site.

## Writing an article

Keep the AsciiDoc document title after the Hugo front matter. Hugo's page template renders the `h1`, and Asciidoctor omits the document title from the embedded output.

```asciidoc
+++
title = "The lifecycle of a lowering pass"
date = 2026-09-05
description = "From semantic binding to IR generation."
showReadingTime = true
tags = ["compiler", "IR"]
+++

= The lifecycle of a lowering pass

[.lead]
This is the introduction.

[#binding]
== Semantic binding

Article text footnote:scope[The footnote appears at the end of the article.]
```

You can also create an article with the theme's archetype.

```sh
hugo new content guide/my-pass.adoc
```

## Links and backlinks

### Sections on the same page

Explicit IDs keep links stable when headings change and are especially helpful for headings in Chinese.

```asciidoc
See the <<lowering-contract,lowering contract>>.

[#lowering-contract]
== Lowering contract
```

### Links across Hugo pages

With `xref:other.adoc[]`, Asciidoctor may generate a `.html` path that differs from Hugo's pretty URL. The theme's shortcode resolves the target page and its permalink at build time.

```go-html-template
{{< xref page="/guide/asciidoctor-tour.adoc" id="pipeline" text="Compiler pipeline" >}}
```

A missing target fails the build.

### Footnotes

```asciidoc
Define it once footnote:latency[End-to-end response time.] and refer to it again footnote:latency[].
```

Asciidoctor links the first reference and the footnote definition in both directions. When a named footnote is referenced repeatedly, the theme adds a link back to each reference at the end of the definition.

### Bibliographies

```asciidoc
The textbook describes a quantitative approach <<hennessy2019>>. Cite it again later <<hennessy2019>>.

== References

[bibliography]
* [[[hennessy2019,Hennessy & Patterson 2019]]] John L. Hennessy and David A. Patterson. _Computer Architecture: A Quantitative Approach_. 2019.
```

The theme adds a backlink after the bibliography entry for each citation.

## LaTeX math

Use Asciidoctor's native STEM syntax for inline equations.

```asciidoc
The area of a circle is latexmath:[A = \pi r^2]. Euler's identity can also be written as stem:[e^{i\pi}+1=0].
```

Use a passthrough block for display equations to keep AsciiDoc from interpreting LaTeX characters.

```asciidoc
[latexmath]
++++
\begin{aligned}
T_p &= T_s + \frac{T_\parallel}{p} \\
S_p &= \frac{T_1}{T_p}
\end{aligned}
++++
```

For numbered equations and references, enable AMS numbering in the document header and use LaTeX's `\label` and `\eqref`.

```asciidoc
:eqnums: AMS

[latexmath]
++++
\begin{equation}
S(N) = \frac{1}{(1-P) + \frac{P}{N}}
\label{amdahl-speedup}
\end{equation}
++++

Equation latexmath:[\eqref{amdahl-speedup}] shows that parallel execution has a speedup limit.
```

The theme loads MathJax on pages whose source contains `latexmath:`, `[latexmath]`, `stem:`, or `[stem]`. Set `params.math = true` to load it site-wide, or set `math = false` in a page's front matter to disable it there. The default is MathJax 4 on jsDelivr. For offline deployments, point `params.mathJaxURL` to a self-hosted copy of `tex-chtml.js`.

See the [full LaTeX example](exampleSite/content/guide/latex.adoc).

## Sidebars and margin notes

A standard sidebar stays within the article column.

```asciidoc
.Background
****
This background information supplements the main text.
****
```

Add the `sidenote` role to move the sidebar into the right margin on viewports at least 87.5rem wide (typically 1400px). It stays in the article flow on narrower screens.

```asciidoc
.Implementation details
[.sidenote]
****
This note follows the normal reading order on phones.
****
```

On extra-wide screens, the table of contents stays visible on the left as you scroll, and margin notes stay close to the related text on the right.

## Embedding interactive tools

Use Compiler Explorer's `/e` endpoint, a saved link, or the URL of your own instance.

```go-html-template
{{< compiler-explorer
  src="https://godbolt.org/e"
  title="Compare Clang and GCC"
  height="640"
>}}
```

C++ Insights uses the same parameters.

```go-html-template
{{< cppinsights
  src="https://cppinsights.io/"
  title="Inspect a range-based for loop"
  height="620"
>}}
```

The embedded site's CSP and `X-Frame-Options` headers determine whether the browser can display it. The shortcode always includes a link to open the tool in a new window. The iframe allows scripts, same-origin access, forms, popups, downloads, and clipboard access by default. To embed untrusted content, copy the shortcode to your site's `layouts/_shortcodes` and tighten its `sandbox` settings.

## Syntax highlighting and Asciidoctor extensions

The theme uses Hugo's built-in Chroma syntax highlighter. Markdown code fences and Hugo's `highlight` shortcode use the `[markup.highlight]` settings. The theme templates also process AsciiDoc `[source,lang]` blocks into Chroma HTML without requiring Rouge.

```toml
[markup.highlight]
noClasses = false
style = "onedark"
```

The theme CSS provides a dark code palette similar to VS Code's One Dark+. Chroma highlights supported languages. Unsupported languages fall back to plain text while keeping the language label and Asciidoctor callouts. To use Ruby extensions such as `asciidoctor-diagram` or `asciidoctor-bibtex`, install the gems in the same environment as Asciidoctor and list the extensions in your Hugo configuration.

```toml
[markup.asciidocExt]
extensions = ["asciidoctor-diagram"]
workingFolderCurrent = true
```

Hugo's `[security]` configuration and Asciidoctor's `safeMode` control executable permissions and file access.

## Running the example site

The example site demonstrates footnotes, repeated references, bibliographies, section links, margin notes, admonitions, tables, lists, callouts, inline and display math, numbered equations, and both iframe shortcodes.

```sh
hugo server --source exampleSite
```

To run a static build with the example site's strict Asciidoctor settings, use the following command.

```sh
hugo --source exampleSite \
  --destination /tmp/adoc-live-public \
  --cleanDestinationDir \
  --logLevel info
```

The theme was tested with Hugo `v0.164.0+extended` and Asciidoctor `2.0.26`.

## Customization

### Hide an About page from article lists

Add Hugo's [build options](https://gohugo.io/content-management/build-options/) to the page's front matter. This works with any filename, including `about.adoc`, `about-me.adoc`, and `info.adoc`.

```toml
+++
title = "About me"

[build]
list = "never"
render = "always"
+++
```

The page is published at its normal URL and can be linked from the main menu using `pageRef`. Hugo keeps it out of page collections, so it also stays out of the generated RSS feed and the theme's search index.

### Settings

- `params.description` sets the site description and its meta description.
- `params.eyebrow` sets the small text above the homepage title.
- `params.dateFormat` sets the date format. The default is `2006-01-02`.
- `params.repositoryURL` adds a source link to the footer when set.
- `params.socialIcons` takes a list of icon names and URLs, such as `name = "github"` and `url = "https://..."`. Built-in names include `github`, `twitter`, `reddit`, `stackoverflow`, and `rss`. Unknown names use a generic link icon.
- `params.enableRSS` controls the automatic RSS link and defaults to enabled. If the current page has no RSS output, the link uses the homepage feed.
- `params.fontCSS` points to the body font stylesheet. The default uses local Inter or Noto Sans SC with a system sans-serif fallback.
- `params.mapleFontCSS` points to the code font stylesheet. The default uses local Maple Mono with a system monospace fallback.
- `params.math` loads MathJax site-wide when set to `true`. Leave it unset to detect AsciiDoc math on each page.
- `math = true` or `math = false` in page front matter enables or disables MathJax for that page.
- `params.mathJaxURL` sets the URL of MathJax's `tex-chtml.js`. The default tracks MathJax 4 on jsDelivr. You can point it to a self-hosted copy.
- `params.customCSS` takes a list of additional stylesheet paths under the site's `static` directory.
- `navHidden = true` in page front matter hides the page from the homepage list.
- `showReadingTime = true` in page front matter displays Hugo's estimated reading time. It is hidden by default.
- `source` in page front matter adds an **Edit this page** (编辑本页) link at the end of the article.

Hugo looks in the site before the theme for matching templates, partials, shortcodes, and assets. Add a file at the same path in your site to override it.

## License

The theme code uses the MIT License. Inter, Noto Sans SC, and Maple Mono use the SIL Open Font License 1.1. Fonts are served separately from the configured CDN or your own hosting.
