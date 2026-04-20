# Kanna Tanish | Portfolio Website

A modern, minimal portfolio website showcasing projects, skills, and experience with a beautiful dark orange color scheme and smooth animations.

![Portfolio Preview](https://img.shields.io/badge/Status-Production-success)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Dark Mode**: Automatic system detection with manual toggle option
- **Smooth Animations**: Float-up animations, scroll progress bar, and smooth transitions
- **Interactive Elements**: Back-to-top button, hover effects, and micro-interactions
- **Project Showcase**: 11 JavaScript projects with detailed cards and GitHub links
- **Live Deployment**: Featured deployment section with live site preview
- **Modern UI/UX**: Clean, minimal design with dark orange accent color
- **Accessibility**: Keyboard navigation support and ARIA labels

## 🎨 Design System

### Color Palette
- **Primary**: `#1a1a1a` (Dark Gray)
- **Accent**: `#FF6600` (Dark Orange)
- **Light**: `#fff5e6` (Warm Cream)
- **White**: `#ffffff` (Pure White)
- **Gray**: `#666666` (Medium Gray)

### Typography
- **Headings**: Space Grotesk (300-700 weights)
- **Body**: Inter (300-600 weights)
- **Code**: JetBrains Mono

### Project Categories
- **String**: Dark Orange (`#FF6600`)
- **Exception**: Deep Orange-Brown (`#CC5500`)
- **BOM**: Warm Amber (`#FF8C00`)
- **Math**: Deep Orange (`#E65100`)
- **Mini Project**: Burnt Orange (`#D84315`)

## 📁 Project Structure

```
kanna-portfolio/
│
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # JavaScript functionality
├── README.md           # Project documentation
└── LICENSE             # MIT License
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code, Sublime Text, etc.)
- Basic knowledge of HTML, CSS, and JavaScript

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/kanna-portfolio.git
   cd kanna-portfolio
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js
     npx serve
     ```

3. **Customize**
   - Edit `index.html` to change content
   - Modify `styles.css` to adjust styling
   - Update `script.js` to add functionality

## 📄 File Overview

### `index.html`
The main HTML structure containing:
- **Navigation**: Fixed header with logo, links, and dark mode toggle
- **Hero Section**: Introduction with name and title
- **About Section**: Personal description and skills grid
- **Statistics Section**: Animated counters for achievements
- **Experience Section**: Timeline of work/education history
- **Projects Section**: 11 project cards with GitHub links
- **Featured Site**: Live deployment showcase
- **Contact Section**: Form and social links
- **Footer**: Copyright information

**Key Features:**
- Semantic HTML5 elements
- Proper meta tags for SEO
- External resource links (Font Awesome, Google Fonts)
- Accessibility attributes (ARIA labels, tabindex)
- Responsive viewport settings

### `styles.css`
Complete styling system with:
- **CSS Variables**: Theme colors and design tokens
- **Dark Mode Support**: Automatic and manual theme switching
- **Responsive Design**: Mobile-first approach with breakpoints
- **Animations**: Float-up, hover effects, and transitions
- **Grid Layouts**: Project cards and statistics
- **Glassmorphism**: Backdrop blur effects on navigation

**Key Sections:**
- Global styles and reset
- Navigation and header
- Hero and content sections
- Project cards with category colors
- Timeline and statistics
- Featured deployment card
- Media queries for responsiveness

### `script.js`
JavaScript functionality including:
- **Dark Mode Toggle**: System detection with localStorage persistence
- **Smooth Scrolling**: Navigation link behavior
- **Scroll Progress**: Reading progress indicator
- **Back to Top**: Scroll-based visibility
- **Float Animations**: Intersection Observer for scroll effects
- **Statistics Counter**: Animated number counting
- **Form Handling**: Contact form validation
- **Project Links**: External link handling
- **Keyboard Support**: Accessibility for project cards

**Key Functions:**
- `updateDarkModeIcon()`: Updates theme toggle icon
- `animateStats()`: Counter animation for statistics
- `openProject()`: Opens project links in new tab
- Event listeners for all interactive elements

## 🎯 Sections Explained

### 1. Hero Section
- Large, centered introduction
- Name highlighted with accent color
- Call-to-action button
- Gradient background

### 2. About Section
- Personal description
- Skills grid with icons
- Hover animations on skill cards

### 3. Statistics Section
- Four animated counters
- Projects, Technologies, Years, Commits
- Hover effects with orange shadows

### 4. Experience Section
- Vertical timeline design
- Three experience entries
- Alternating left/right layout
- Glowing timeline dots

### 5. Projects Section
- 11 project cards in responsive grid
- Category-based color coding
- GitHub links on click
- Hover animations with glow effects

### 6. Featured Site Section
- Large deployment showcase card
- Browser preview mockup
- Tech stack badges
- Live site link button

### 7. Contact Section
- Contact form with validation
- Social media links
- Pill-shaped buttons

## 🔧 Customization Guide

### Changing Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary: #1a1a1a;      /* Main text color */
    --accent: #FF6600;       /* Accent color */
    --light: #fff5e6;        /* Light backgrounds */
    --white: #ffffff;        /* White backgrounds */
    --gray: #666666;         /* Secondary text */
}
```

### Updating Content
1. **Personal Info**: Edit text in `index.html`
2. **Skills**: Modify skill cards in About section
3. **Projects**: Update project cards with your own
4. **Experience**: Change timeline entries
5. **Contact**: Update social links and form

### Adding New Projects
Copy a project card structure in `index.html`:
```html
<article class="project-card float-up" data-category="string" 
         onclick="openProject('YOUR_GITHUB_URL')" tabindex="0">
    <div class="card-glow"></div>
    <div class="card-top">
        <div class="card-num">12</div>
        <div class="card-tags">
            <span class="tag tag--string">String</span>
        </div>
    </div>
    <!-- Add your project content -->
</article>
```

## 🌐 Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Opera: ✅ Full support
- IE11: ⚠️ Limited support (no CSS Grid)

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1023px
- **Desktop**: > 1024px

## 🎓 Technologies Used

### Frontend
- **HTML5**: Semantic markup, accessibility
- **CSS3**: Flexbox, Grid, Custom Properties, Animations
- **JavaScript (ES6+)**: DOM manipulation, Event handling, Intersection Observer

### External Resources
- **Font Awesome 6.4.0**: Icons
- **Google Fonts**: Space Grotesk, Inter
- **No Frameworks**: Pure vanilla JavaScript

## 🚀 Performance

- **Lightweight**: No external dependencies
- **Fast Loading**: Optimized CSS and minimal JavaScript
- **Smooth Animations**: Hardware-accelerated transitions
- **SEO Friendly**: Semantic HTML and proper meta tags

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Kanna Tanish**
- AIML B.Tech Student
- Web Developer
- GitHub: [Your GitHub Profile]

## 🙏 Acknowledgments

- Font Awesome for the icon library
- Google Fonts for typography
- Inspiration from modern portfolio designs

## 📞 Contact

- Email: [Your Email]
- GitHub: [Your GitHub]
- LinkedIn: [Your LinkedIn]
- Twitter: [Your Twitter]

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📊 Project Statistics

- **Total Lines of Code**: ~2,000
- **HTML**: 634 lines
- **CSS**: 1,170 lines
- **JavaScript**: 206 lines
- **Project Cards**: 11
- **Sections**: 7
- **Animations**: 15+

## 🔮 Future Enhancements

- [ ] Add blog section
- [ ] Implement search functionality
- [ ] Add project filtering
- [ ] Include testimonials
- [ ] Add dark mode persistence
- [ ] Implement lazy loading
- [ ] Add PWA support
- [ ] Include analytics

## 📸 Screenshots

### Desktop View
- Clean, spacious layout
- Full navigation bar
- Multi-column project grid

### Mobile View
- Stacked layout
- Hamburger menu (future)
- Single column projects

### Dark Mode
- Inverted color scheme
- Orange accents maintained
- Smooth transitions

## 🎯 Use Cases

- **Personal Portfolio**: Showcase your work and skills
- **Resume Website**: Professional online presence
- **Project Gallery**: Display your coding projects
- **Developer Profile**: Modern tech portfolio
- **Freelancer Site**: Attract clients with your work

## 💡 Tips

1. **Customize colors** to match your brand
2. **Add your own projects** with GitHub links
3. **Update experience** with your timeline
4. **Add real contact** information
5. **Deploy to GitHub Pages** for free hosting
6. **Add analytics** to track visitors
7. **Optimize images** for faster loading

## 📚 Resources

- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Tricks](https://css-tricks.com/)
- [JavaScript.info](https://javascript.info/)
- [Can I Use](https://caniuse.com/)

---

**Made with ❤️ by Kanna Tanish**

*Last Updated: April 2026*
