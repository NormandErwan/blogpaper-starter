# Blogpaper starter

Start a [Hugo](https://gohugo.io/) blog with the [Blogpaper](https://github.com/NormandErwan/Blogpaper) theme, published
on GitHub Pages, in a few clicks.

## Create your site

1. Click **Use this template**, then **Create a new repository**.
2. In your new repository, open **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Open **Actions > GitHub Pages** and click **Run workflow**. Your site is then at
   `https://<your-user>.github.io/<your-repository>/`.
4. Edit `hugo.yaml`: set `title`, `params.description` and `params.author.name`.
5. Replace `content/posts/hello-world.md` with your own posts. Each push to `main` publishes the site.

## Write locally

Install [Hugo](https://gohugo.io/installation/) 0.162.0 or later, [Dart Sass](https://sass-lang.com/install/) and
[Go](https://go.dev/doc/install), then from the repository folder:

```bash
hugo server -D
```

## Keep the theme up to date

[Renovate](https://docs.renovatebot.com/) opens a pull request when a new Blogpaper, Hugo or Dart Sass version is
out: install the [Renovate app](https://github.com/apps/renovate) on your repository. To update the theme by hand:

```bash
hugo mod get -u github.com/NormandErwan/Blogpaper/v2
hugo mod tidy
```

## Customize

The [Blogpaper documentation](https://normanderwan.github.io/Blogpaper/docs/) describes each feature: banners,
subtitles, table of contents, archive page and more.
