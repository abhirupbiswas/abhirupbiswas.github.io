# Abhirup Biswas — Personal Academic Website

Personal academic website for Abhirup Biswas (4th-year BS-MS student at IISER Kolkata), built with [Hugo](https://gohugo.io/) and deployed on GitHub Pages.

## Local Preview

Install [Hugo](https://gohugo.io/installation/) (v0.147.2 or later; GitHub Actions builds with v0.170.1), then run:

```bash
hugo server
```

Open `http://localhost:1313` in your browser to preview changes live.

## Deploying to GitHub Pages

1. Push the contents of this folder to your `abhirupbiswas.github.io` repository on GitHub (on the `main` branch).
2. In your repository on GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The included workflow (`.github/workflows/hugo.yml`) will automatically build and publish your site whenever you push to `main`.

## Acknowledgments

This website is built using the [Minimalist Hugo Template for Academic Websites (`hugo-website`)](https://github.com/pmichaillat/hugo-website) created by [Pascal Michaillat](https://pascalmichaillat.org/), which is adapted from the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme for [Hugo](https://gohugo.io/).

## License

The underlying template is licensed under the [MIT License](LICENSE.md) (Copyright © 2023–present Pascal Michaillat).
