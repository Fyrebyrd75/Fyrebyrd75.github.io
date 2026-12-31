# Anthony Byrd's blog

A Jekyll blog using the Minima theme, ready for GitHub Pages.

## Run locally

Install Ruby and Bundler, then run:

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
- Replace `assets/favicon.svg` with your own favicon if desired.
- Add posts to `_posts/` using the `YYYY-MM-DD-title.md` filename format and
  front matter shown in the welcome post.

For GitHub Pages, configure the repository to deploy from the branch containing
these files. See [GitHub's Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
