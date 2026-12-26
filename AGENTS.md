# Instructions for coding agents drafting blog posts

This repository holds the posts of https://econwip.eu/blog/. It is **public** and is only the
content: the website that displays it lives elsewhere and does not need to change or be
redeployed. Read `README.md` first for the basics.

## Ask the owner before

- **Pushing to `main`.** A push publishes within minutes. Show the draft first.
- Removing or renaming a published post: its address changes and shared links break.
- Changing `_layouts/`, `index.json` or `_config.yml`: the website depends on their output.

`published: false` keeps a post off the site, but the file is still readable on GitHub. Never
commit anything that must stay private: unpublished data, personal details, tokens or keys.

## How a post reaches the site

`_posts/*.md` → GitHub Pages (Jekyll 3) → `index.json` and `posts/<slug>/` (both JSON) →
econwip.eu draws the page. Allow about 15 minutes.

## Rules that fail silently

- File name: `YYYY-MM-DD-slug.md`. The slug may contain **only lowercase letters, digits and
  single hyphens**, or the website ignores the post.
- Required front matter: `title`, `description`. Optional: `image` (cover), `updated`
  (`YYYY-MM-DD`), `author` (defaults to Antoine Baena), `published`.
- A future date hides the post until a new push on or after that day.
- Images go in `assets/<slug>/` and are linked relative to it: `![alt](charts/x.png)`.
- No `#` heading (the title is added for you). Only `##` and `###` appear in the section menu.
- Liquid runs on posts: wrap any literal `{{` or `{%` in `{% raw %}…{% endraw %}`.
- Tables are GitHub-flavoured markdown; `---:` right-aligns a column.
- Post HTML is not sanitised: no `<script>`, iframes, tracking pixels or event attributes.

## Writing with data

- Take every number from the EconWIP database or a script that reads it. Never estimate or
  invent one. Say where the data comes from, over which years, and how things were counted.
- Work on a local copy of the database. Do not query or crawl the live site to build an
  analysis: its database has a small daily read quota, and exhausting it breaks search.
- Check each paper title, author and institution you cite, and use the site's own
  `/author/`, `/institution/` and `/jel/` addresses.
- Separate counted facts from your own judgements (for example a paper's tone), and say how
  a judgement was made, such as from abstract excerpts only.
- State limits and small samples plainly. A programme may still change before the meeting.
- After changing a figure, search the post, its charts and the social drafts for the old one.

## Writing for readers

Readers are economists. Lead with the finding, keep sentences short, give one chart per point
with its source printed on it, one to three example papers per claim, and alt text that says
what the chart shows.

## Social drafts

Keep Bluesky and LinkedIn drafts and their charts in `archive/<slug>/`. Jekyll excludes that
folder. LinkedIn images are square (1200 × 1200) with large text. Do not post them yourself.

## Check before asking to publish

```bash
bundle install
bundle exec jekyll serve --port 4000
```

Open `http://127.0.0.1:4000/index.json` (your post is listed) and
`http://127.0.0.1:4000/posts/<slug>/`. To see the real page, run the website locally with
`BLOG_SOURCE_URL=http://127.0.0.1:4000` and check desktop and phone widths.
