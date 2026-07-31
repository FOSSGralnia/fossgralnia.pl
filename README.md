# fossgralnia.pl

## Development

### Requirements

- Hugo 0.164+
- mise 2026.7.16+
- prek 0.4+

### Setup tooling

You can install all needed tooling using mise:

```shell
mise install
```

### Setup pre-commit hooks

You can install hooks to automatically run the validation checks:

```shell
prek install
```

### Install dependencies

This will install project's dependencies:

```shell
hugo mod get
```

### Basic workflow

```shell
# Run pre-commit checks for changed files
prek

# Run all pre-commit checks
prek --all-files
```

### Working on website

To start a dev server with live preview, run:

```shell
hugo server --buildDrafts --disableFastRender
```

### Updating the theme

You can update the theme with:

```shell
hugo mod get -u
hugo mod tidy
```

> There is always a chance, that a theme update will break something on the website. Proceed carefully.

## Building

You can build the website for production with:

```shell
hugo --gc --minify
```

The output will be in the `public/` directory.

> Remember that Hugo does not clean the `public` directory before building. You need to clean it yourself.

## Recommendations

### Assets

You shall put images in the `static/uploads/images/` directory.

> If you write an article and you know that you will not use an asset anywhere else (like a tournament rules PDF file) then you can put that asset into the actual page directory.
> For example: `content/blog/2024/09/zapisy-do-turnieju-hypersomnia-juz-otwarte/` has a special cover, instructions picture, and a PDF file.

There are some special directories that should be kept clean and neat:

- `static/` - brand images used for favicons and extras, do not touch
- `static/uploads/brand/` - brand images - the same - do not put anything there without a reason
- `static/uploads/games/` - directory used for shared games pictures, used by wiki and blog (if someone wants to use them) - keep it clean with one picture for a game and related to the wiki website

### Images

You should use WEBP images as they have better quality at smaller size than a JPEG or PNG.
SVGs are okay too. Just please don't put MBs of pictures/video/archives for no reason.
For big data, use cloud if possible (we do not have a shared cloud at this moment).

To convert PNG (or any format) to WEBP, use this [open source website](https://openimages.app/png-to-webp).
On the same website, you can find a [WEBP compressor](https://openimages.app/compress-webp/).

I found out that using quality at 60% to 70% produce a small and really readable pictures. You can use even 50% for some of them.

---

<p align="center">Made with 🩵 by <a href="https://omikor.in" target="_blank">Michał Korczak</a></p>

---
