# Hugo Site Template

A minimal Hugo website template based on the [`hugo-xmin`](https://github.com/yihui/hugo-xmin) theme.

This template provides a clean, simple foundation for creating personal websites, blogs, or documentation sites.

## Template Features

- **Minimal Design**: Clean, responsive layout
- **Content Types**: Includes examples for posts, notes, and static pages
- **Math Support**: Pre-configured with KaTeX for mathematical expressions
- **SEO Ready**: Basic meta tags and structured content
- **Customizable**: Easy to modify and extend

## Quick Start

1. **Clone or download** this template
2. **Install Hugo** (if not already installed):

   ```bash
   # macOS
   brew install hugo

   # Or download from https://gohugo.io/installation/
   ```

3. **Preview the site**:

   ```bash
   hugo server
   ```

4. **Open** <http://localhost:1313> in your browser

## Customization Guide

### 1. Site Configuration (`hugo.yaml`)

Update the main configuration file to match your site:

```yaml
baseurl: "https://your-domain.com/"  # Your actual URL
title: "Your Site Title"              # Your site name
languageCode: "en-us"                 # Your language code
```

**Key settings to customize:**

- `baseurl`: Your website's domain
- `title`: Your site's name
- `languageCode`: Language code (e.g., "en-us", "es-es")
- `params.description`: Site description for SEO
- `params.footer`: Copyright text
- `googleAnalytics`: Add your Google Analytics ID
- `disqusShortname`: Add your Disqus shortname for comments

### 2. Navigation Menu

Modify the navigation in `hugo.yaml`:

```yaml
menu:
  main:
    - name: Home
      url: ""
      weight: 1
    - name: About
      url: "about/"
      weight: 2
    - name: Blog
      url: "post/"
      weight: 3
    - name: Notes
      url: "note/"
      weight: 4
```

### 3. Content Customization

#### Home Page (`content/_index.md`)

- Replace the Lorem ipsum content with your own introduction
- Update the title and add your personal information
- Include links to your important content

#### About Page (`content/about.md`)

- Write your personal or professional bio
- Update the `author` field in the front matter
- Add information about your background, interests, or expertise

#### Posts (`content/post/`)

- Replace the example post with your own content
- Use the naming convention: `YYYY-MM-DD-post-title.md`
- Add appropriate categories and tags
- Update the `author` field

#### Notes (`content/note/`)

- Replace the example note with your own content
- Use the naming convention: `YYYY-MM-DD-note-title.md`
- Add appropriate categories and tags

### 4. Styling and Theme Customization

#### Custom CSS

Add your own styles by creating or modifying:

- `static/css/style.css` - Main stylesheet
- `static/css/foot_custom.html` - Additional head content

#### Theme Customization

The template uses `hugo-xmin` theme. You can:

- Override theme templates in `layouts/` directory
- Add custom partials in `layouts/_partials/`
- Modify the existing `foot_custom.html` for additional scripts/styles

### 5. Content Management

#### Creating New Posts

```bash
hugo new post/2025-01-15-my-new-post.md
```

#### Creating New Notes

```bash
hugo new note/2025-01-15-my-new-note.md
```

#### Creating New Pages

```bash
hugo new contact.md
```

### 6. Deployment

#### Build the Site

```bash
hugo
```

This creates a `public/` directory with your static site.

#### Deploy Options

- **GitHub Pages**: Push to a GitHub repository and enable Pages
- **Netlify**: Connect your repository for automatic deployments
- **Vercel**: Deploy directly from your Git repository
- **Traditional Web Hosting**: Upload the `public/` directory contents

### 7. Advanced Customization

#### Custom Layouts

- Override theme templates in `layouts/`
- Add custom partials in `layouts/_partials/`
- Create custom page types

#### Data Files

- Add structured data in `data/` directory
- Use with Hugo's data templates

#### Internationalization

- Add translations in `i18n/` directory
- Configure multiple languages in `hugo.yaml`

## File Structure

```
hugo-site-template/
├── archetypes/          # Content templates
├── content/            # Site content
│   ├── _index.md       # Home page
│   ├── about.md        # About page
│   ├── post/           # Blog posts
│   └── note/           # Notes
├── layouts/            # Custom layouts (overrides theme)
├── static/             # Static assets
├── themes/             # Hugo themes
├── hugo.yaml          # Site configuration
└── README.md          # This file
```

## Tips for Success

1. **Start Simple**: Begin with basic content and gradually add features
2. **Use Categories and Tags**: Organize your content effectively
3. **Test Locally**: Always preview changes with `hugo server`
4. **Version Control**: Use Git to track your changes
5. **Backup**: Keep regular backups of your content

## Resources

- [Hugo Documentation](https://gohugo.io/documentation/)
- [Hugo XMin Theme](https://github.com/yihui/hugo-xmin)
- [Markdown Guide](https://www.markdownguide.org/)
- [Hugo Community](https://discourse.gohugo.io/)

## License

This template is provided as-is for educational and personal use. The `hugo-xmin` theme is licensed under the MIT License.
