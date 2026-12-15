# Publishing a blog post

Create a Markdown file named `_posts/YYYY-MM-DD-short-title.md`. Create the `_posts` folder if it does not exist.
Use a date that is not in the future; GitHub Pages excludes future-dated posts by default.

Start the file with this front matter, then write your post in Markdown below it:

```yaml
---
layout: post
title: "Your title"
---
```

Commit and push the post to main. After GitHub Pages deploys, it will appear on the blog page.