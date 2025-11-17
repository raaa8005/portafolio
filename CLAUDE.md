# CLAUDE.md - AI Assistant Guide

> **Document Version**: 1.0
> **Last Updated**: 2025-11-17
> **Repository**: portafolio (Ricardo Antonio Arroyo Aldana Portfolio)

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Common Tasks](#common-tasks)
8. [Contact Information](#contact-information)

---

## Project Overview

### Purpose
This is a **personal portfolio website** for Ricardo Antonio Arroyo Aldana, a Software Engineer with 13+ years of experience. The portfolio showcases:

- Professional experience and achievements
- Technical skills and certifications
- Product portfolio (ChatBot RITA, 502ERP, TPOS, etc.)
- Leadership experience (15+ developers managed)
- Contact information and professional credentials

### Project Type
- **Category**: Static Personal Portfolio Website
- **Language**: Spanish (primary content language)
- **Target Audience**: Potential employers, clients, collaborators
- **Deployment**: Web hosting (static HTML)

### Key Features
- Responsive single-page portfolio
- Professional resume/CV in README.md
- Contact form functionality
- Project showcase grid
- Professional styling and branding

---

## Repository Structure

```
portafolio/
├── .git/                    # Git version control directory
├── LICENSE                  # GNU General Public License v3.0
├── README.md               # Comprehensive professional CV/resume (Spanish)
├── index.html              # Main portfolio webpage
└── CLAUDE.md              # This file - AI assistant guide
```

### File Descriptions

#### `index.html` (6,049 bytes)
- **Purpose**: Main portfolio landing page
- **Structure**: Single-file HTML with embedded CSS and JavaScript
- **Sections**:
  - Header with navigation
  - Hero/Showcase section
  - About section
  - Projects grid section
  - Contact form section
  - Footer
- **Current Status**: Template placeholders (needs personalization)

#### `README.md` (17,012 bytes)
- **Purpose**: Comprehensive professional CV and GitHub profile README
- **Content**: Detailed resume with badges, tables, and formatting
- **Sections**:
  - Executive summary
  - Certifications and credentials
  - Product portfolio (9+ enterprise solutions)
  - Professional experience timeline
  - Technology stack with badges
  - Education
  - Leadership metrics
  - Featured projects
  - Contact information
- **Current Status**: Complete and production-ready

#### `LICENSE`
- **Type**: GNU General Public License v3.0
- **Purpose**: Open-source licensing for the portfolio code

---

## Technology Stack

### Core Technologies

#### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Embedded styles (no external stylesheets)
  - Flexbox for layouts
  - Grid for project gallery
  - Responsive design with media queries
- **JavaScript (Vanilla)**: Minimal embedded scripts
  - Form submission handling
  - No external libraries or frameworks

#### Assets & Resources
- **Placeholder Images**: `https://via.placeholder.com/` (needs replacement)
- **Badge Generation**: `https://img.shields.io/badge/` for technology badges
- **Hosted Resources**: Google Drive links for certifications

### Dependencies
- **Zero npm dependencies**: Pure static website
- **No build process**: Direct HTML deployment
- **No package.json**: No Node.js tooling required

### Browser Compatibility
- Target: Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile-responsive design included

---

## Development Workflows

### Local Development

1. **View the Website Locally**:
   ```bash
   # Open index.html in any browser
   # On Linux:
   xdg-open index.html

   # Or use a simple HTTP server:
   python3 -m http.server 8000
   # Then visit: http://localhost:8000
   ```

2. **Edit Content**:
   - Edit `index.html` directly for portfolio content
   - Edit `README.md` for GitHub profile updates
   - Test changes by refreshing browser

3. **No Build Step Required**:
   - Changes are immediately visible
   - No compilation or transpilation needed

### Git Workflow

#### Branch Strategy
- **Main Branch**: Production-ready code
- **Feature Branches**: Use `claude/` prefix for AI-generated changes
  - Example: `claude/claude-md-mi36e7fbls2l08ep-014g7naqURoRi4i1AmP7CsXw`

#### Commit Guidelines
- Use descriptive Spanish or English commit messages
- Follow conventional commits format when possible:
  ```
  feat: Add new project to portfolio
  fix: Correct typo in experience section
  docs: Update README with new certification
  style: Improve responsive layout for mobile
  ```

#### Push Protocol
```bash
# Always push to the designated branch
git push -u origin <branch-name>

# Retry logic for network failures (up to 4 times)
# Wait: 2s, 4s, 8s, 16s between retries
```

### Deployment
- **Method**: Static file hosting
- **Platforms**: GitHub Pages, Netlify, Vercel, or traditional web hosting
- **Process**: Direct upload or git-based deployment

---

## Code Conventions

### HTML

#### Structure
- Use semantic HTML5 elements (`<header>`, `<section>`, `<nav>`, `<footer>`)
- Maintain proper indentation (4 spaces)
- Include descriptive comments for major sections

#### Accessibility
- Use proper heading hierarchy (h1 → h2 → h3)
- Include `alt` attributes for all images
- Ensure form inputs have labels
- Maintain sufficient color contrast

#### Best Practices
```html
<!-- Good: Semantic and accessible -->
<section id="projects" class="container">
    <h2 class="section-title">Mis Proyectos</h2>
    <div class="project-grid">
        <div class="project">
            <img src="project.jpg" alt="Descripción del proyecto">
            <h3>Título del Proyecto</h3>
        </div>
    </div>
</section>
```

### CSS

#### Organization
1. General styles (body, container)
2. Header styles
3. Section-specific styles
4. Component styles
5. Footer styles
6. Responsive media queries (if added)

#### Naming Conventions
- Use descriptive, lowercase class names
- Use hyphens for multi-word classes: `.section-title`, `.project-grid`
- Avoid ID selectors except for page anchors

#### Color Scheme
Current palette (can be customized):
- Primary: `#77aaff` (Light blue)
- Dark: `#333` (Charcoal)
- Light background: `#f4f4f4` (Light gray)
- White: `#fff`

### JavaScript

#### Style Guidelines
- Use modern ES6+ syntax
- Prefer `const` and `let` over `var`
- Use descriptive variable names
- Add comments for complex logic

#### Event Handling
```javascript
// Good: Clear event handling
const contactForm = document.getElementById('contact-form');
contactForm.addEventListener('submit', function(e) {
    e.preventDefault();
    // Handle form submission
});
```

### Content Language

#### Primary Language: Spanish
- All user-facing content should be in Spanish
- Use professional tone and formal language
- Technical terms can use English when standard (e.g., "ChatBot", "eWallet")

#### README.md Conventions
- Use emojis for section headers (e.g., 🚀, 💼, 🎓)
- Include shield badges from shields.io
- Maintain table formatting for structured data
- Keep professional and executive tone

---

## AI Assistant Guidelines

### When Working on This Repository

#### 1. Understanding Context
- **Project Owner**: Ricardo Antonio Arroyo Aldana
- **Professional Focus**: Software Engineering, Leadership, Enterprise Solutions
- **Key Technologies**: Java, PHP, Python, Spring, Magento, Flutter, Google Cloud
- **Notable Achievement**: USDA-funded ChatBot RITA project

#### 2. Content Updates

**For index.html:**
- Personalize placeholder content with actual information from README.md
- Replace `[Tu Nombre]` with "Ricardo Antonio Arroyo Aldana"
- Update project descriptions to match real products (502ERP, TPOS, ChatBot RITA)
- Replace placeholder images with actual project screenshots when available
- Update contact information to match README.md data

**For README.md:**
- Maintain consistent formatting and emoji usage
- Preserve all shield badges and links
- Keep professional tone
- Verify Google Drive links remain accessible
- Update metrics when new achievements are added

#### 3. Code Modifications

**Always:**
- Test HTML validity before committing
- Preserve responsive design
- Maintain accessibility standards
- Keep Spanish as primary language
- Check cross-browser compatibility

**Never:**
- Remove existing functionality without approval
- Change color scheme without discussion
- Add heavy JavaScript frameworks (keep it lightweight)
- Modify LICENSE file
- Remove attribution or contact information

#### 4. Adding New Features

**Acceptable additions:**
- Smooth scrolling navigation
- Form validation improvements
- Additional portfolio projects
- Enhanced responsive behavior
- Performance optimizations
- SEO meta tags

**Requires discussion:**
- JavaScript frameworks (React, Vue, etc.)
- CSS frameworks (Bootstrap, Tailwind)
- External dependencies
- Backend functionality
- Database integration
- Major design overhauls

#### 5. Image and Asset Management

**Current Status:**
- Using placeholder images from `via.placeholder.com`
- Badge images from `shields.io`
- Certification documents on Google Drive

**Recommendations:**
- Create `/assets` or `/images` folder for local images
- Optimize images (compress, proper format)
- Use descriptive filenames: `chatbot-rita-screenshot.png`
- Maintain aspect ratios for consistency

#### 6. Testing Checklist

Before committing changes:
- [ ] HTML validates (W3C validator)
- [ ] CSS styles work correctly
- [ ] JavaScript has no console errors
- [ ] Responsive on mobile (320px+)
- [ ] Responsive on tablet (768px+)
- [ ] Responsive on desktop (1024px+)
- [ ] All links work
- [ ] Forms submit correctly
- [ ] Images load properly
- [ ] Spanish content is grammatically correct

#### 7. Commit and Push Guidelines

**Commit messages:**
```bash
# Good examples:
git commit -m "Actualizar sección de proyectos con ChatBot RITA"
git commit -m "Corregir diseño responsive en dispositivos móviles"
git commit -m "Agregar nuevas certificaciones a README"

# Bad examples:
git commit -m "changes"
git commit -m "update stuff"
git commit -m "fix"
```

**Push procedure:**
```bash
# Use designated branch
git push -u origin claude/claude-md-mi36e7fbls2l08ep-014g7naqURoRi4i1AmP7CsXw

# If network error, retry with exponential backoff:
# Attempt 1: immediate
# Attempt 2: wait 2s
# Attempt 3: wait 4s
# Attempt 4: wait 8s
# Attempt 5: wait 16s
```

---

## Common Tasks

### Task 1: Update Portfolio with New Project

1. **Open index.html**
2. **Locate project grid section** (around line 173)
3. **Add new project div:**
   ```html
   <div class="project">
       <img src="assets/project-name.jpg" alt="Nombre del Proyecto">
       <h3>Nombre del Proyecto</h3>
       <p>Descripción breve del proyecto y tecnologías utilizadas.</p>
   </div>
   ```
4. **Add corresponding entry to README.md** if it's a major product
5. **Commit changes**
6. **Push to branch**

### Task 2: Update Contact Information

1. **Update in index.html** (footer and contact sections)
2. **Update in README.md** (contact section around line 383)
3. **Ensure consistency** across both files
4. **Verify email links** use `mailto:` protocol
5. **Verify phone links** use `tel:` protocol

### Task 3: Add New Certification

1. **Update README.md** certification table (line 65)
2. **Update Google Drive links** if applicable
3. **Update certification count** in metrics section (line 329)
4. **Add badge** if technology-specific
5. **Commit with descriptive message**

### Task 4: Improve Responsive Design

1. **Test current breakpoints**
2. **Add media queries** in `<style>` section
3. **Common breakpoints:**
   ```css
   /* Mobile */
   @media (max-width: 768px) {
       .project-grid {
           grid-template-columns: 1fr;
       }
   }

   /* Tablet */
   @media (min-width: 769px) and (max-width: 1024px) {
       .project-grid {
           grid-template-columns: repeat(2, 1fr);
       }
   }
   ```
4. **Test on multiple devices**
5. **Commit changes**

### Task 5: SEO Optimization

1. **Add meta tags** to `<head>`:
   ```html
   <meta name="description" content="Portfolio de Ricardo Antonio Arroyo Aldana - Ingeniero en Ciencias y Sistemas con 13+ años de experiencia">
   <meta name="keywords" content="desarrollo software, Guatemala, Java, Spring, Magento, Flutter">
   <meta name="author" content="Ricardo Antonio Arroyo Aldana">
   <meta property="og:title" content="Ricardo Arroyo - Portfolio Profesional">
   <meta property="og:description" content="Ingeniero en Ciencias y Sistemas | Líder de Innovación">
   <meta property="og:image" content="assets/profile-photo.jpg">
   ```
2. **Update page title**
3. **Add structured data** (JSON-LD) for rich snippets
4. **Test with Google Search Console**

---

## Contact Information

### Project Owner
**Ricardo Antonio Arroyo Aldana**

- **Email**: gerencia@rasoftec.com
- **Website**: www.rasoftec.com
- **Phone**: +502 43385729
- **Location**: 46 av 3-28 Zona 2 de Mixco, Molinos de las Flores 2, Guatemala
- **DPI**: 2601036240101

### Professional Links
- **Company**: Rasoftec (Founder & CEO)
- **Current Role**: Jefe de Desarrollo de Software e Innovación at Popoyan-Agriconecta
- **International**: IESC Consultant - USDA ATraCSI Project

### Technical Specialties
- Team Leadership (15+ developers)
- Enterprise Software Development
- ChatBot Development (Google Dialogflow CX, Gemini AI)
- Ecommerce (Magento 2.4)
- Mobile Development (Flutter, Android)
- Cloud Architecture (Google Cloud, Azure, DigitalOcean)
- Agile Methodologies (SCRUM, Jira)

---

## Version History

### Version 1.0 (2025-11-17)
- Initial CLAUDE.md creation
- Documented complete repository structure
- Established development workflows
- Defined code conventions
- Created AI assistant guidelines
- Added common tasks reference

---

## Notes for AI Assistants

### Key Principles
1. **Respect the owner**: This is a personal portfolio representing 13+ years of professional work
2. **Maintain quality**: Professional standards reflect on Ricardo's career
3. **Preserve language**: Keep Spanish as primary language
4. **Stay lightweight**: No unnecessary dependencies or frameworks
5. **Be accurate**: Verify all technical information against README.md
6. **Ask when uncertain**: If major changes are needed, discuss first

### Success Metrics
- Clean, valid HTML/CSS
- Fast load times (< 2 seconds)
- Mobile-responsive (100% responsive)
- Accessible (WCAG 2.1 AA compliance)
- Professional appearance
- Accurate information
- Working contact forms
- SEO-optimized

---

**End of CLAUDE.md**

For questions or clarifications about this codebase, refer to README.md for detailed professional background or contact Ricardo at gerencia@rasoftec.com.
