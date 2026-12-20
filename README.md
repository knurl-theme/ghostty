# Knurl for Ghostty

Mid-century modernism for the working desk. A theme for [Ghostty](https://ghostty.org), in light and dark.

<a href="https://knurl-theme.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/poster-dark.webp">
    <img src="docs/screenshots/poster-light.webp" alt="Ghostty in Knurl Poster">
  </picture>
</a>

## Install

Download the themes into Ghostty's theme folder:

```sh
mkdir -p ~/.config/ghostty/themes && curl -fsSL https://github.com/knurl-theme/ghostty/releases/latest/download/knurl.tar.gz | tar -xz -C ~/.config/ghostty/themes
```

Then choose one for light and one for dark in `~/.config/ghostty/config`, and reload the configuration. Ghostty follows your system between them.

```ini
theme = light:Knurl Poster Light,dark:Knurl Poster Dark
```

## Rex

[Rex](https://www.superlogical.com/rex) reads the same files. Download and unpack [knurl.tar.gz](https://github.com/knurl-theme/ghostty/releases/latest/download/knurl.tar.gz), import the themes you want in **Settings > Themes > Import Theme**, then choose one under **Light Mode** and one under **Dark Mode**.

## Themes

Poster, Brass, Enamel and Patina. Each theme's main color is used for the selection and magenta. The other terminal colors are the same in all four, so programs look the same whichever you choose.

## Develop

Edit the files in `src` and run `python3 build.py`. The colors come from the [Knurl palette](https://github.com/knurl-theme/palette), so change them there. GitHub rebuilds the theme from the palette and publishes the release.

## License

[MIT](LICENSE)
