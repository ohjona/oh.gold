# oh.gold

Personal portfolio site for Johnny Oh.

## Development

```bash
# Install Hugo (macOS)
brew install hugo

# Run local server
hugo server -D

# Build for production
hugo --minify
```

## Deployment

Automatic via GitHub Actions on push to `main`.

## Structure

- `content/` - Markdown content
- `layouts/` - HTML templates
- `static/` - CSS, images, files
- `hugo.toml` - Configuration

## Adding Content

### New Project
```bash
hugo new projects/my-project.md
```

### New Blog Post
```bash
hugo new writing/my-post.md
```

Edit the file, set `draft: false`, commit and push.
