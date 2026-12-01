# Stream Channeler News

The posts shown on https://streamchanneler.com/news. The site pulls this repository
when an admin presses Update on the news page.

## Adding a post

Each post is a folder in `posts/` named `YYYY-MM-DD-HHMM-short-title`, where the
date and time are in UTC. The date is shown on the post, and posts are listed
newest first by folder name.

The folder holds `post.md`. Its first line is the title as a heading, and the rest
is the post body in Markdown:

```markdown
# Post Title

The body of the post.
```

Images go in the same folder and are linked by their file name, such as
`![A description](picture.png)`. The site serves them as image files.
