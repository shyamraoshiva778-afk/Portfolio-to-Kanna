# Technical Documentation

## 📋 Table of Contents
1. [HTML Structure](#html-structure)
2. [CSS Architecture](#css-architecture)
3. [JavaScript Functionality](#javascript-functionality)
4. [File Organization](#file-organization)
5. [Performance Optimization](#performance-optimization)
6. [Accessibility Features](#accessibility-features)
7. [Browser Compatibility](#browser-compatibility)

---

## HTML Structure

### Document Overview
The `index.html` file follows HTML5 semantic standards and is structured into logical sections for better SEO and accessibility.

### DOCTYPE and Meta Tags
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kanna Tanish | Portfolio</title>
```

**Purpose:**
- `<!DOCTYPE html>`: Declares HTML5 document type
- `lang="en"`: Specifies language for screen readers
- `charset="UTF-8"`: Ensures proper character encoding
- `viewport`: Enables responsive design on mobile devices

### External Resources
```html
<link rel="stylesheet" href="styles.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
```

**Resources:**
1. **styles.css**: Main stylesheet
2. **Font Awesome 6.4.0**: Icon library (CDN)
3. **Google Fonts**: Space Grotesk (headings) and Inter (body)

### Section Breakdown

#### 1. Navigation (`<nav>`)
```html
<nav>
    <div class="logo">Kanna Tanish</div>
    <ul class="nav-links">
        <li><a href="#hero">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
    <button class="dark-mode-toggle" aria-label="Toggle dark mode">
        <i class="fas fa-moon"></i>
    </button>
</nav>
```

**Features:**
- Fixed positioning for persistent navigation
- Smooth scroll to sections
- Dark mode toggle with ARIA label
- Responsive layout

#### 2. Hero Section (`<section id="hero">`)
```html
<section id="hero" class="hero">
    <div class="hero-content">
        <h1>Hello, I'm <span class="accent">Kanna Tanish</span></h1>
        <p>AIML B.Tech Student & Web Developer</p>
        <a href="#contact" class="cta-button">Get in Touch</a>
    </div>
</section>
```

**Purpose:**
- First impression area
- Name highlighted with accent color
- Call-to-action button
- Full viewport height

#### 3. About Section (`<section id="about">`)
```html
<section id="about" class="about">
    <div class="container">
        <h2>About Me</h2>
        <p class="about-text">...</p>
        <div class="skills">
            <div class="skill float-up"><i class="fab fa-java"></i> Java</div>
            <!-- More skills -->
        </div>
    </div>
</section>
```

**Components:**
- Personal description
- Skills grid with icons
- Float-up animation class

#### 4. Statistics Section (`<section id="stats">`)
```html
<section id="stats" class="stats">
    <div class="container">
        <div class="stats-grid">
            <div class="stat-item float-up">
                <div class="stat-number" data-target="10">0</div>
                <div class="stat-label">Projects Completed</div>
            </div>
            <!-- More stats -->
        </div>
    </div>
</section>
```

**Features:**
- Animated counters
- `data-target` attribute for JavaScript
- Hover effects

#### 5. Experience Section (`<section id="experience">`)
```html
<section id="experience" class="experience">
    <div class="container">
        <h2>Experience</h2>
        <div class="timeline">
            <div class="timeline-item float-up">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <div class="timeline-date">2024 - Present</div>
                    <h3>AIML B.Tech Student</h3>
                    <p>...</p>
                </div>
            </div>
            <!-- More timeline items -->
        </div>
    </div>
</section>
```

**Structure:**
- Vertical timeline layout
- Alternating left/right positioning
- Glowing dots for visual interest

#### 6. Projects Section (`<section id="projects">`)
```html
<section id="projects" class="projects">
    <div class="container">
        <h2>Projects</h2>
        <div class="cards-grid" id="cardsGrid">
            <article class="project-card float-up" 
                     data-category="string" 
                     onclick="openProject('URL')" 
                     tabindex="0">
                <div class="card-glow"></div>
                <div class="card-top">
                    <div class="card-num">01</div>
                    <div class="card-tags">
                        <span class="tag tag--string">String</span>
                    </div>
                </div>
                <!-- Card content -->
            </article>
            <!-- More project cards -->
        </div>
    </div>
</section>
```

**Card Structure:**
- Category-based color coding
- GitHub link on click
- Keyboard accessible (tabindex)
- Hover animations

#### 7. Featured Site Section (`<section class="featured-site">`)
```html
<section class="featured-site">
    <div class="container">
        <div class="featured-card float-up">
            <div class="featured-content">
                <!-- Left side content -->
            </div>
            <div class="featured-action">
                <!-- Right side preview -->
            </div>
        </div>
    </div>
</section>
```

**Purpose:**
- Showcase live deployment
- Browser preview mockup
- Tech stack display
- Live site link

#### 8. Contact Section (`<section id="contact">`)
```html
<section id="contact" class="contact">
    <div class="container">
        <h2>Get in Touch</h2>
        <form class="contact-form">
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Your Email" required>
            <textarea placeholder="Your Message" rows="5" required></textarea>
            <button type="submit">Send Message</button>
        </form>
        <div class="social-links">
            <a href="#" class="social-link"><i class="fab fa-github"></i> GitHub</a>
            <!-- More social links -->
        </div>
    </div>
</section>
```

**Components:**
- Contact form with validation
- Social media links
- Pill-shaped buttons

#### 9. Footer (`<footer>`)
```html
<footer>
    <p>&copy; 2026 Kanna Tanish. All rights reserved.</p>
</footer>
```

**Purpose:**
- Copyright information
- Simple, clean design

#### 10. Back to Top Button
```html
<button class="back-to-top" aria-label="Back to top">
    <i class="fas fa-arrow-up"></i>
</button>
```

**Features:**
- Fixed positioning
- Scroll-based visibility
- Smooth scroll to top

---

## CSS Architecture

### CSS Variables (Custom Properties)
```css
:root {
    --primary: #1a1a1a;      /* Main text color */
    --accent: #FF6600;       /* Accent color (dark orange) */
    --light: #fff5e6;        /* Light backgrounds */
    --white: #ffffff;        /* White backgrounds */
    --gray: #666666;         /* Secondary text */
}

[data-theme="dark"] {
    --primary: #ffffff;      /* Inverted for dark mode */
    --accent: #FF6600;       /* Accent remains same */
    --light: #1a1a1a;        /* Dark backgrounds */
    --white: #0d0d0d;        /* Very dark backgrounds */
    --gray: #999999;         /* Lighter gray for dark mode */
}
```

**Benefits:**
- Easy theme switching
- Consistent color usage
- Simple maintenance
- Dark mode support

### Global Styles
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Space Grotesk', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    line-height: 1.6;
    color: var(--primary);
    background-color: var(--white);
}
```

**Purpose:**
- CSS reset
- Font stack with fallbacks
- Consistent spacing
- Base typography

### Navigation Styles
```css
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 2rem 5%;
    position: fixed;
    width: 100%;
    top: 0;
    background: rgba(255, 255, 255, 0.9);
    backdrop-filter: blur(10px);
    z-index: 1000;
    border-bottom: 1px solid rgba(0, 0, 0, 0.05);
    transition: background 0.3s ease;
}
```

**Features:**
- Flexbox layout
- Fixed positioning
- Glassmorphism effect (backdrop-filter)
- Smooth transitions

### Hero Section
```css
.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 8rem 5% 4rem;
    background: linear-gradient(180deg, rgba(255,255,255,0.95) 0%, rgba(248,248,248,0.9) 100%);
    transition: background 0.3s ease;
}

.hero h1 {
    font-size: 5rem;
    font-weight: 700;
    margin-bottom: 1rem;
    line-height: 1.1;
    letter-spacing: -2px;
}
```

**Design:**
- Full viewport height
- Centered content
- Large typography
- Gradient background

### Skills Grid
```css
.skills {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 1.5rem;
}

.skill {
    padding: 2rem 1rem;
    background: var(--light);
    border-radius: 12px;
    text-align: center;
    font-weight: 600;
    color: var(--primary);
    transition: all 0.3s ease;
    border: 1px solid rgba(0, 0, 0, 0.05);
}

.skill:hover {
    transform: translateY(-8px);
    background: var(--primary);
    color: var(--white);
    border-color: var(--primary);
}
```

**Features:**
- CSS Grid layout
- Responsive columns
- Hover animations
- Color transitions

### Timeline
```css
.timeline {
    position: relative;
    max-width: 800px;
    margin: 0 auto;
}

.timeline::before {
    content: '';
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    width: 2px;
    height: 100%;
    background: var(--accent);
    opacity: 0.3;
}

.timeline-item:nth-child(odd) {
    text-align: right;
}

.timeline-item:nth-child(even) {
    text-align: left;
}
```

**Structure:**
- Vertical line using pseudo-element
- Alternating text alignment
- Centered layout
- Accent color for line

### Project Cards
```css
.cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 1.5rem;
    max-width: 1400px;
    margin: 0 auto;
}

.project-card {
    position: relative;
    background: var(--light);
    border-radius: 16px;
    padding: 1.5rem;
    cursor: pointer;
    transition: all 0.3s ease;
    border: 1px solid rgba(0, 0, 0, 0.05);
    overflow: hidden;
}

.project-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}
```

**Features:**
- Responsive grid
- Card-based design
- Hover lift effect
- Shadow on hover

### Category Colors
```css
.card-glow--blue {
    background: #CC5500;
}

.card-glow--purple {
    background: #FF8C00;
}

.card-glow--orange {
    background: #E65100;
}

.card-glow--red {
    background: #D84315;
}
```

**Purpose:**
- Visual categorization
- Orange color palette
- Consistent theming

### Featured Card
```css
.featured-card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    background: var(--white);
    border-radius: 24px;
    padding: 3rem;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.08);
    border: 1px solid rgba(0, 0, 0, 0.05);
    transition: all 0.3s ease;
}
```

**Design:**
- Two-column layout
- Large card design
- Subtle shadow
- Rounded corners

### Animations
```css
.float-up {
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.6s ease;
}

.float-up.visible {
    opacity: 1;
    transform: translateY(0);
}

.float-up:nth-child(1) { transition-delay: 0.1s; }
.float-up:nth-child(2) { transition-delay: 0.2s;
/* ... more delays */
```

**Features:**
- Staggered animations
- Smooth transitions
- Scroll-triggered
- Performance optimized

### Responsive Design
```css
@media (max-width: 768px) {
    .hero h1 {
        font-size: 3rem;
        letter-spacing: -1px;
    }
    
    .cards-grid {
        grid-template-columns: 1fr;
    }
    
    .featured-card {
        grid-template-columns: 1fr;
        gap: 2rem;
        padding: 2rem;
    }
}
```

**Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1023px
- Desktop: > 1024px

---

## JavaScript Functionality

### Document Ready Handler
```javascript
document.addEventListener('DOMContentLoaded', function() {
    // All code runs after DOM is fully loaded
});
```

**Purpose:**
- Ensures DOM is ready
- Prevents null reference errors
- Best practice for initialization

### Dark Mode Implementation
```javascript
const darkModeToggle = document.querySelector('.dark-mode-toggle');
const html = document.documentElement;

// Check for saved preference or system preference
const savedTheme = localStorage.getItem('theme');
const systemPrefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;

if (savedTheme) {
    html.setAttribute('data-theme', savedTheme);
    updateDarkModeIcon(savedTheme);
} else if (systemPrefersDark) {
    html.setAttribute('data-theme', 'dark');
    updateDarkModeIcon('dark');
}

darkModeToggle.addEventListener('click', function() {
    const currentTheme = html.getAttribute('data-theme');
    const newTheme = currentTheme === 'dark' ? 'light' : 'dark';
    
    html.setAttribute('data-theme', newTheme);
    localStorage.setItem('theme', newTheme);
    updateDarkModeIcon(newTheme);
});
```

**Features:**
- System preference detection
- LocalStorage persistence
- Manual toggle
- Icon updates

### Smooth Scrolling
```javascript
const navLinks = document.querySelectorAll('.nav-links a');

navLinks.forEach(link => {
    link.addEventListener('click', function(e) {
        e.preventDefault();
        const targetId = this.getAttribute('href');
        const targetSection = document.querySelector(targetId);
        
        if (targetSection) {
            targetSection.scrollIntoView({
                behavior: 'smooth',
                block: 'start'
            });
        }
    });
});
```

**Purpose:**
- Smooth scroll to sections
- Prevents default jump behavior
- Cross-browser compatible

### Scroll Progress Bar
```javascript
const scrollProgress = document.querySelector('.scroll-progress');

window.addEventListener('scroll', function() {
    const scrollTop = window.scrollY;
    const docHeight = document.documentElement.scrollHeight - window.innerHeight;
    const scrollPercent = (scrollTop / docHeight) * 100;
    
    scrollProgress.style.width = scrollPercent + '%';
});
```

**Features:**
- Real-time progress tracking
- Visual feedback
- Performance optimized

### Back to Top Button
```javascript
const backToTop = document.querySelector('.back-to-top');

window.addEventListener('scroll', function() {
    if (window.scrollY > 500) {
        backToTop.classList.add('visible');
    } else {
        backToTop.classList.remove('visible');
    }
});

backToTop.addEventListener('click', function() {
    window.scrollTo({
        top: 0,
        behavior: 'smooth'
    });
});
```

**Behavior:**
- Appears after 500px scroll
- Smooth scroll to top
- CSS class toggling

### Float-Up Animations
```javascript
const floatElements = document.querySelectorAll('.skill, .timeline-item, .stat-item, .project-card, .featured-card');

const floatObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('float-up', 'visible');
        }
    });
}, {
    threshold: 0.1,
    rootMargin: '0px 0px -50px 0px'
});

floatElements.forEach(element => {
    floatObserver.observe(element);
});
```

**Features:**
- Intersection Observer API
- Performance efficient
- Configurable threshold
- Root margin for early trigger

### Statistics Counter Animation
```javascript
const statNumbers = document.querySelectorAll('.stat-number');
let statsAnimated = false;

const statsObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting && !statsAnimated) {
            statsAnimated = true;
            animateStats();
        }
    });
}, {
    threshold: 0.5
});

function animateStats() {
    statNumbers.forEach(stat => {
        const target = parseInt(stat.getAttribute('data-target'));
        const duration = 2000;
        const step = target / (duration / 16);
        let current = 0;
        
        const counter = setInterval(() => {
            current += step;
            if (current >= target) {
                stat.textContent = target + '+';
                clearInterval(counter);
            } else {
                stat.textContent = Math.floor(current);
            }
        }, 16);
    });
}
```

**Logic:**
- Reads target from data attribute
- Animates over 2 seconds
- Uses 60fps (16ms intervals)
- Only animates once

### Contact Form Handling
```javascript
const contactForm = document.querySelector('.contact-form');

if (contactForm) {
    contactForm.addEventListener('submit', function(e) {
        e.preventDefault();
        
        const name = this.querySelector('input[type="text"]').value;
        const email = this.querySelector('input[type="email"]').value;
        const message = this.querySelector('textarea').value;
        
        if (name && email && message) {
            alert('Thank you for your message! We will get back to you soon.');
            this.reset();
        }
    });
}
```

**Features:**
- Form validation
- Prevents default submission
- User feedback
- Form reset

### Page Transition
```javascript
document.body.style.opacity = '0';
document.body.style.transition = 'opacity 0.5s ease';

setTimeout(() => {
    document.body.style.opacity = '1';
}, 100);
```

**Purpose:**
- Smooth page load
- Fade-in effect
- Professional appearance

### Project Card Click Handler
```javascript
window.openProject = function(url) {
    window.open(url, '_blank');
};

const projectCards = document.querySelectorAll('.project-card');
projectCards.forEach(card => {
    card.addEventListener('keydown', function(e) {
        if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            const url = this.getAttribute('onclick').match(/'([^']+)'/)[1];
            window.open(url, '_blank');
        }
    });
});
```

**Features:**
- Opens in new tab
- Keyboard accessible
- Enter/Space support
- URL extraction from onclick

---

## File Organization

### Directory Structure
```
kanna-portfolio/
│
├── index.html          # Main HTML file (634 lines)
├── styles.css          # All CSS styles (1,170 lines)
├── script.js           # JavaScript functionality (206 lines)
├── README.md           # Project documentation
├── LICENSE             # MIT License
└── TECHNICAL.md        # This file
```

### File Responsibilities

#### index.html
- **Structure**: Semantic HTML5 markup
- **Content**: All text and media
- **Links**: External resources
- **Classes**: CSS hooks
- **IDs**: JavaScript selectors

#### styles.css
- **Variables**: Theme colors and tokens
- **Layout**: Grid and flexbox systems
- **Components**: Reusable styles
- **Animations**: Transitions and keyframes
- **Responsive**: Media queries

#### script.js
- **Initialization**: DOM ready handler
- **Interactivity**: Event listeners
- **Animations**: Intersection observers
- **State**: Theme management
- **Validation**: Form handling

---

## Performance Optimization

### CSS Optimization
1. **CSS Variables**: Reduces repetition
2. **Hardware Acceleration**: Uses transform/opacity
3. **Efficient Selectors**: Avoids deep nesting
4. **Minification Ready**: Clean structure

### JavaScript Optimization
1. **Event Delegation**: Where applicable
2. **Intersection Observer**: Efficient scroll detection
3. **Debouncing**: Not needed for this implementation
4. **Lazy Loading**: Could be added for images

### Best Practices
1. **External Resources**: CDN for fonts/icons
2. **No Frameworks**: Lightweight vanilla JS
3. **Minimal Dependencies**: Only essential libraries
4. **Optimized Animations**: 60fps target

---

## Accessibility Features

### ARIA Labels
```html
<button class="dark-mode-toggle" aria-label="Toggle dark mode">
```

### Keyboard Navigation
```html
<article class="project-card" tabindex="0">
```

### Semantic HTML
- Proper heading hierarchy
- Semantic section tags
- Form labels
- Alt text for images

### Focus Management
- Visible focus states
- Logical tab order
- Skip links (could be added)

---

## Browser Compatibility

### Modern Browsers
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Features Used
- CSS Grid: Full support
- CSS Variables: Full support
- Intersection Observer: Full support
- Backdrop Filter: Full support
- CSS Custom Properties: Full support

### Fallbacks
- Flexbox for older browsers
- Standard colors for no-variable support
- JavaScript polyfills if needed

---

## Maintenance Guide

### Adding New Sections
1. Add HTML in `index.html`
2. Add styles in `styles.css`
3. Add animations in `script.js`
4. Test responsiveness

### Updating Content
1. Edit text in HTML
2. Update links as needed
3. Test all functionality
4. Commit changes

### Debugging
1. Use browser DevTools
2. Check console for errors
3. Validate HTML/CSS
4. Test on multiple devices

---

## Security Considerations

### Current Implementation
- No user input processing
- No server-side code
- No authentication
- No data storage

### Recommendations
- Add CSP headers if deploying
- Validate form inputs
- Use HTTPS for production
- Keep dependencies updated

---

## Deployment Guide

### GitHub Pages
1. Push to GitHub repository
2. Enable GitHub Pages
3. Select main branch
4. Access at username.github.io

### Vercel/Netlify
1. Connect repository
2. Configure build settings
3. Deploy automatically
4. Custom domain support

### Custom Server
1. Upload files to server
2. Configure web server
3. Enable HTTPS
4. Set up caching

---

## Conclusion

This portfolio website demonstrates modern web development practices with clean code, responsive design, and smooth user experience. The architecture is maintainable, scalable, and follows industry best practices.

For questions or contributions, please refer to the main README.md file.

---

**Last Updated: April 2026**
**Version: 1.0.0**