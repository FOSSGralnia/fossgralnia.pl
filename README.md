# fossgralnia.pl

Nice and tidy website of FOSSGralnia. It uses Hugo with the [Hextra](https://imfing.github.io/hextra/docs/) theme to build a static site, so we do not need any extra server runtime.

## Features

This website can be easily edited using [Sveltia CMS](https://sveltiacms.app/) embedded on the [admin page](https://fossgralnia.pl/admin).
There, it is possible to modify and work with:

- authors and tags lists
- blog posts and its assets
- wiki articles and its assets
- special pages like homepage, rules, main wiki, and about
- global assets along with brand logos, documents, and images

> Creating other collections than guides are not supported until Sveltia CMS implements nested collections.
> It is still viable by contributing to this repository.
> The only thing needed are `content` files and a change in the CMS `config.yml`.

## Working with CMS

There are two ways to authenticate:

- via Codeberg using OAuth 2.0 (the easiest method)
- via a fine-grained Personal Access Token (more secure)

> Fine-grained PAT is more secure if you don't trust people / accounts that have access to the OAuth 2.0 app
> or you just like to define explicitly allowed repositories.

You can even work locally after running `hugo server --buildDrafts` on your PC.

For additional Markdown reference, take a look at the [Hextra shortcodes](https://imfing.github.io/hextra/docs/guide/shortcodes/).
You can find an actual usage of `callout` shortcode in the wiki pages.

Sveltia CMS is almost self-explanatory.
It's a Git-based CMS that uses commits instead of conventional backend-based workflow (like Wordpress, for example).

Anyone saving changes to the website will push a commit to the `sveltia` branch as Sveltia does not support roles and users at this moment.
When we get enough changes and review them, we will merge this branch into the `main` branch.

## Development

### Requirements

- Hugo 0.171.0+
- Git LFS 3.0+
- mise 2026.8.14+
- prek 0.6.0+

Optional:

- Go 1.27.4+

> Go and Git are essential for managing the go.mod file and updating the theme, though this doesn't happen very often.
> The theme has been [vendored](https://gohugo.io/hugo-modules/use-modules/#vendor), so Go is not needed to install it.

### Setup Git LFS

This repository uses Git LFS for binary assets (images, PDFs, etc.) because S3 is too expensive for random people playing free games.
After cloning the repository, make sure to initialize LFS module and download the media:

```shell
git lfs install
git lfs pull
```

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

### Basic workflow

```shell
# Run pre-commit checks for changed files
prek

# Run all pre-commit checks
prek --all-files

# Run Forgejo Actions checks
prek run forgejo --all-files
```

> The `forgejo-runner-validate` hook (aliased as `forgejo`) compiles a huge project during installation, so it is disabled by default.

### Working on website

To start a dev server with live preview, run:

```shell
hugo server --buildDrafts --disableFastRender
```

### Updating the theme

If you installed the optional Go toolchain, you can update the theme with:

```shell
hugo mod get -u
hugo mod vendor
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

> Git LFS Note
> Binary media types (WEBP, PNG, JPG, PDF, etc.) are tracked by Git LFS via .gitattributes. You can stage and commit files using standard git add commands—Git LFS will intercept them automatically.

Make sure to remember to organize files correctly. Sveltia CMS makes it even easier if you use it.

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
