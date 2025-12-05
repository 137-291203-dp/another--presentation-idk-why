# Product Documentation Presentation

A comprehensive Marp-based presentation for product documentation, designed for technical writers and software companies.

## 🎯 Features

- **Custom Theme**: Professional software company styling
- **Page Numbers**: Automatic pagination throughout presentation
- **Background Images**: Stunning visual slides with overlay effects
- **Mathematical Equations**: LaTeX support for algorithmic complexity
- **Custom Styling**: Marp directives for enhanced visual appeal
- **Version Control Ready**: Pure Markdown for easy collaboration
- **Multi-format Export**: HTML, PDF, and PowerPoint support

## 📧 Contact

**Technical Writer**: 24ds2000137@ds.study.iitm.ac.in

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- npm or yarn
- Marp CLI

### Installation
```bash
# Install Marp CLI globally
npm install -g @marp-team/marp-cli

# Install project dependencies
npm install
```

### Usage

#### Preview Presentation
```bash
# Start development server
npm run serve

# Watch for changes
npm run watch

# Preview in browser
npm run preview
```

#### Build Outputs
```bash
# Build HTML
npm run build

# Build PDF
npm run build-pdf

# Build PowerPoint
npm run build-pptx

# Build all formats
npm run build-all
```

## 📁 Project Structure

```
marp-product-documentation/
├── slides.md              # Main presentation file
├── package.json           # Project configuration
├── .marprc.yml           # Marp CLI configuration
├── README.md             # This file
├── assets/               # Static assets
├── themes/               # Custom themes
├── images/               # Image resources
└── dist/                 # Built outputs
```

## 🎨 Custom Theme Features

### Built-in Styling
- **Professional Color Scheme**: Blue gradient backgrounds
- **Typography**: Inter font family for modern look
- **Code Blocks**: Dark theme with syntax highlighting
- **Info Boxes**: Color-coded information panels
- **Email Highlighting**: Prominent contact information display

### Marp Directives Used
- `marp: true` - Enable Marp processing
- `theme: custom-tech` - Custom theme specification
- `paginate: true` - Page numbers
- `header:` - Persistent header with contact info
- `footer:` - Page numbering footer
- `_class:` - Custom slide classes
- `_backgroundImage:` - Background image slides

## 📊 Mathematical Equations

The presentation includes LaTeX mathematical equations for:
- **Search Algorithm Complexity**: O(log n)
- **Batch Processing**: O(n·log n) 
- **Cache Hit Ratio**: Mathematical optimization formulas
- **Response Time Calculations**: Performance metrics

## 🖼️ Background Images

- **API Overview Slide**: Uses Unsplash technology background
- **Overlay Effects**: Semi-transparent overlays for text readability
- **Responsive Design**: Images scale properly across devices

## 🔧 Customization

### Modifying the Theme
Edit the `style:` section in `slides.md` to customize:
- Colors and gradients
- Typography and fonts
- Layout and spacing
- Component styling

### Adding New Slides
Use standard Markdown with Marp directives:
```markdown
---
# New Slide Title

Content goes here...

<!-- Marp directives -->
<!-- _class: custom-class -->
<!-- _backgroundImage: url('image.jpg') -->
```

## 📤 Export Formats

### HTML Export
- Interactive presentation
- Web-friendly format
- Includes all styling and animations

### PDF Export
- Print-ready format
- A4 landscape orientation
- High-quality images

### PowerPoint Export
- Editable PPTX format
- Compatible with Microsoft Office
- Maintains styling and layout

## 🌐 GitHub Integration

### Raw URL Access
The presentation is accessible via GitHub raw URL:
```
https://raw.githubusercontent.com/[USERNAME]/marp-product-documentation/main/slides.md
```

### Version Control Benefits
- **Track Changes**: Full git history of presentation updates
- **Collaboration**: Multiple writers can contribute
- **Branching**: Feature branches for major updates
- **Reviews**: Pull request workflow for quality control

## 🛠️ Development Workflow

1. **Edit** `slides.md` with your content
2. **Preview** using `npm run serve`
3. **Test** different formats with build commands
4. **Commit** changes to version control
5. **Deploy** via GitHub Pages or hosting platform

## 📋 Best Practices

### Content Organization
- One concept per slide
- Use bullet points for clarity
- Include code examples
- Add visual elements

### Technical Writing
- Clear, concise language
- Consistent terminology
- Proper code formatting
- Comprehensive examples

### Version Control
- Meaningful commit messages
- Regular commits for incremental changes
- Tag releases for major versions
- Document breaking changes

## 🔗 Resources

- **Marp Documentation**: https://marp.app/
- **Marp CLI**: https://github.com/marp-team/marp-cli
- **Markdown Guide**: https://www.markdownguide.org/
- **LaTeX Math**: https://katex.org/docs/supported.html

## 📞 Support

For questions, issues, or contributions:

- **Email**: 24ds2000137@ds.study.iitm.ac.in
- **Issues**: Create GitHub issues for bugs
- **Discussions**: Use GitHub discussions for questions
- **Pull Requests**: Welcome for improvements

## 📄 License

MIT License - Feel free to use and modify for your projects.

---

**Created by**: Technical Writer (24ds2000137@ds.study.iitm.ac.in)  
**Last Updated**: December 2024  
**Version**: 1.0.0
