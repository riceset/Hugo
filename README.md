<h1 align="center">riceset.com — Hugo era</h1>

<p align="center"><b><i>Historical version of my personal website, built with Hugo.</i></b></p>

> [!NOTE]
> The current website is maintained in [riceset.com](https://github.com/riceset/riceset.com) and is available at [riceset.com](https://riceset.com). This repository preserves the previous Hugo implementation.

## Run the historical site

Install [Hugo](https://gohugo.io/) and clone the repository with its theme submodule.

```sh
git clone https://github.com/riceset/Hugo.git
cd Hugo
git submodule update --init --recursive
hugo server -t hello-friend
```

The content is in `content/`, the configuration in `config.toml`, and previously generated HTML in `public/`. The generated homepage identifies Hugo 0.81.0 as its generator, so a compatible historical Hugo release may be required.

## Site layout

| Path | Purpose |
| --- | --- |
| [content/](content/) | Original articles and writing |
| [static/](static/) | Site images and static resources |
| [themes/hello-friend/](themes/hello-friend/) | Historical theme |
| [public/](public/) | Checked-in generated website |

## Original configuration

Excerpt from [config.toml](config.toml), showing the actual theme and content settings of the historical site:

```toml
baseURL = "https://riceset.com/"
languageCode = "en-us"
theme = "hello-friend"

[params]
  contentTypeName = "articles"
  defaultTheme = "light"
  showMenuItems = 2
  showReadingTime = false
```

The checked-in [generated homepage](public/index.html) and [articles](content/articles/) preserve the earlier site. The old screenshot attachment is no longer available, so it has not been replaced with an image of the current website.

## Credits

Static site generator: [Hugo](https://gohugo.io/). Theme: [hello-friend](https://github.com/panr/hugo-theme-hello-friend).
