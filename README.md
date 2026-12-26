# EconWIP blog

Posts shown on https://econwip.eu/blog/. Pushing here publishes them; the website is not redeployed.

## Add a post

1. Create `_posts/YYYY-MM-DD-my-post.md`. The part after the date is the address: `/blog/my-post/`.
2. Start it with:

   ```yaml
   ---
   title: "Title of the post"
   description: "One or two sentences, shown on the Blog page and in link previews."
   image: charts/cover.png   # optional
   ---
   ```

3. Put its images in `assets/my-post/` and link them relative to that folder:
   `![What the chart shows](charts/cover.png)`.
4. Commit and push. The post appears after GitHub Pages has built and caches have expired
   (usually within 15 minutes).

`##` and `###` headings make the section menu on the left of the post. Do not write a `#` title:
it comes from `title`. `published: false` hides a post. A date in the future also hides it, and
needs a new push on that day to appear.

## Set up once

Create the GitHub repository `econwip-blog` (public), push this folder, then in
Settings → Pages choose "Deploy from a branch", `main`, `/ (root)`. The website reads
`BLOG_SOURCE_URL` (`web/cloudflare.config.ts` in econ-conf); it must equal the Pages address.

Post HTML is inserted into econwip.eu as is, so give write access only to people trusted to
publish on the site.

## Preview locally

```bash
bundle install
bundle exec jekyll serve --port 4000
# in econ-conf/web:
BLOG_SOURCE_URL=http://127.0.0.1:4000 npm run dev:vinext
```

## Archive

`archive/<post>/` keeps the Bluesky and LinkedIn drafts and their charts, for memory. Jekyll
excludes it, so it is not served on the blog. It is still visible to anyone browsing this
public repository.

Coding agents: read [AGENTS.md](AGENTS.md) before drafting a post.
