# Anthony Byrd's blog

A Jekyll blog using the Minima theme with Solarized Dark colors, ready for GitHub Pages.

## Run locally

Install Ruby 4.0 and Bundler. On Windows, use RubyInstaller with Devkit and
complete the MSYS2 setup so native dependencies can be installed. Then run:

```sh
bundle install
bundle exec jekyll serve
```

Visit <http://localhost:4000>. Restart Jekyll after changing `_config.yml`.

## Personalize

- Edit `about.md` to update the information page.
- Upload a photo to `assets/images/` and set `profile_image` in `_config.yml`
  to its site-relative path, for example `/assets/images/profile.jpg`.
- Set `linkedin_username` in `_config.yml` to the part of your LinkedIn
  profile URL after `https://www.linkedin.com/in/`. A LinkedIn link will appear
  on the About page and in the footer.
- Replace `assets/LI-In-Bug.png` to change the LinkedIn footer icon.
- Add pages as `.md` files. They use the `page` layout automatically, so the
  front matter only needs a title:

  ```markdown
  ---
  title: Projects
  ---

  Page content in Markdown.
  ```

- Add posts to `_posts/` using the `YYYY-MM-DD-title.md` filename format. They
  use the `post` layout automatically.

## Deploy

In the repository's **Settings > Pages**, set the build and deployment source
to **GitHub Actions**. The Jekyll workflow builds and deploys pushes to `main`;
it can also be started manually from the Actions tab. See
[GitHub's Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
