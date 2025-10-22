# Pathfinders Club Website

A professional, accessible, and responsive website for a Seventh-day Adventist Pathfinders Club. Built with pure HTML, CSS, and vanilla JavaScript—no frameworks required.

![Pathfinders Club](https://img.shields.io/badge/Pathfinders-Club-006837?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [File Structure](#file-structure)
- [Customization Guide](#customization-guide)
- [Browser Support](#browser-support)
- [Accessibility](#accessibility)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## ✨ Features

### 🎨 Design
- **Official Pathfinders Colors**: Green (#006837), Gold (#D4AF37), White (#FFFFFF)
- **Modern Typography**: Clean sans-serif font stack optimized for readability
- **Responsive Layout**: Mobile-first design that works on all devices
- **Smooth Animations**: Subtle transitions and hover effects throughout

### 📱 Sections
1. **Header Navigation** - Fixed header with responsive hamburger menu
2. **Hero Section** - Eye-catching welcome message with call-to-action
3. **About** - Mission, values (spiritual, physical, mental, social), meeting times
4. **Programs & Honors** - Expandable program cards with detailed descriptions
5. **Events** - Upcoming events with calendar download functionality
6. **Gallery** - Interactive image gallery with full-screen lightbox
7. **Join Form** - Accessible contact form with validation
8. **Footer** - Quick links, contact information, and sitemap

### 🚀 Interactive Features
- ✅ Mobile navigation with hamburger menu
- ✅ Program cards with "Learn more" toggle
- ✅ Event filtering (Upcoming/Past)
- ✅ Calendar download (.ics files) for each event
- ✅ Gallery lightbox with keyboard navigation
- ✅ Real-time form validation
- ✅ Success modal on form submission
- ✅ Smooth scroll navigation
- ✅ All keyboard accessible

### ♿ Accessibility
- **WCAG AA Compliant**: High contrast ratios for text readability
- **Semantic HTML**: Proper use of HTML5 elements
- **ARIA Labels**: Screen reader friendly
- **Keyboard Navigation**: All interactive elements accessible via keyboard
- **Focus Indicators**: Clear visual focus states
- **Alt Text**: Descriptive alternative text for all images

## 🚀 Quick Start

### Installation

1. **Download the files**
   ```bash
   # Create a new directory
   mkdir pathfinders-website
   cd pathfinders-website
   ```

2. **Add the three files**
   - `index.html`
   - `styles.css`
   - `script.js`

3. **Open in browser**
   ```bash
   # Simply open index.html in your browser
   # Or use a local server (recommended)
   python -m http.server 8000
   # Then visit: http://localhost:8000
   ```

### No Build Process Required!
This website uses pure HTML, CSS, and JavaScript. No npm, webpack, or build tools needed. Just open `index.html` in any modern browser.

## 📁 File Structure

```
pathfinders-website/
│
├── index.html          # Main HTML structure
├── styles.css          # All CSS styles
├── script.js           # Interactive functionality
└── README.md           # This file
```

### Optional Structure (for images)
```
pathfinders-website/
│
├── index.html
├── styles.css
├── script.js
├── README.md
│
└── img/                # Create this folder for local images
    ├── gallery-1.jpg
    ├── gallery-2.jpg
    └── ...
```

## 🎨 Customization Guide

### Changing Colors

**Option 1: CSS Variables (Recommended)**

Edit the CSS variables in `styles.css` (lines 8-12):

```css
:root {
    --color-white: #FFFFFF;
    --color-green: #006837;    /* Change primary color */
    --color-gold: #D4AF37;     /* Change accent color */
    --color-gray-50: #F9FAFB;
    /* ... */
}
```

### Updating Content

#### Club Information
Edit `index.html`:

- **Club Name**: Line 48
- **Hero Text**: Lines 69-71
- **Mission Statement**: Lines 88-90
- **Meeting Times**: Lines 143-148
- **Contact Info**: Lines 425-443

#### Events
Edit `index.html` (lines 235-310) and `script.js` (lines 48-78):

**HTML:**
```html
<article class="event-card" data-status="upcoming" data-date="2025-11-15">
    <h3>Your Event Name</h3>
    <!-- Update event details -->
</article>
```

**JavaScript (for calendar):**
```javascript
{
    title: 'Your Event Name',
    date: '2025-11-15',
    time: '18:00',
    endTime: '20:00',
    endDate: '2025-11-15',
    description: 'Event description here',
    location: 'Event location'
}
```

### Replacing Images

#### Gallery Images
Replace the Unsplash URLs in `index.html` (lines 318-371):

```html
<!-- Before -->
<img src="https://images.unsplash.com/photo-..." alt="...">

<!-- After -->
<img src="img/your-photo.jpg" alt="Descriptive alt text">
```

**Best Practices:**
- Use optimized images (compressed JPG or WebP)
- Recommended size: 800x600px
- Keep file sizes under 200KB
- Always include descriptive alt text

#### Adding More Gallery Images
1. Add new gallery item in HTML:
```html
<button class="gallery-item" data-index="6" aria-label="Open image 7 in lightbox">
    <img src="img/new-photo.jpg" alt="Description" loading="lazy">
</button>
```

2. Update the lightbox in `script.js` (it automatically reads from HTML)

### Customizing Programs

Edit the program cards in `index.html` (lines 156-205):

```html
<div class="program-card">
    <div class="program-icon">🎯</div>  <!-- Change emoji -->
    <h3>Your Program Name</h3>
    <p class="program-description short">Short description...</p>
    <p class="program-description full">Full description...</p>
    <button class="learn-more-btn" data-index="0">Learn more</button>
</div>
```

### Modifying Form Fields

Add or remove form fields in `index.html` (lines 382-449):

```html
<div class="form-group">
    <label for="new-field">Field Label <span class="required">*</span></label>
    <input type="text" id="new-field" name="new-field" required>
    <span class="error-message" id="new-field-error" role="alert"></span>
</div>
```

Then update validation in `script.js` (lines 223-290).

## 🌐 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome  | 90+     | ✅ Fully Supported |
| Firefox | 88+     | ✅ Fully Supported |
| Safari  | 14+     | ✅ Fully Supported |
| Edge    | 90+     | ✅ Fully Supported |
| Opera   | 76+     | ✅ Fully Supported |

### Mobile Browsers
- ✅ iOS Safari 14+
- ✅ Chrome Android 90+
- ✅ Samsung Internet 14+

## ♿ Accessibility Features

### Keyboard Navigation
- **Tab**: Navigate through interactive elements
- **Enter/Space**: Activate buttons and links
- **Escape**: Close lightbox and modals
- **Arrow Keys**: Navigate lightbox images (when open)

### Screen Reader Support
- Semantic HTML structure
- ARIA labels on all interactive elements
- Form error messages announced
- Image alt text provided
- Modal dialogs properly labeled

### Visual Accessibility
- High contrast text (WCAG AA compliant)
- Focus indicators on all interactive elements
- Readable font sizes (minimum 16px)
- Sufficient white space
- No text over complex backgrounds

## ⚡ Performance

### Optimization Features
- **No External Dependencies**: Zero JavaScript libraries
- **Lazy Loading**: Images load as needed
- **Minimal CSS**: ~600 lines of efficient CSS
- **Small JavaScript**: ~350 lines of vanilla JS
- **Fast Load Time**: < 2 seconds on 3G

### Performance Tips
1. **Compress Images**: Use tools like TinyPNG
2. **Enable Caching**: Configure server-side caching
3. **Use WebP Format**: For better compression
4. **Minify Code**: Use CSS/JS minifiers for production
5. **CDN Hosting**: Consider CDN for static assets

## 🔧 Troubleshooting

### Common Issues

#### Mobile Menu Not Working
- **Check**: JavaScript file is properly linked
- **Verify**: No JavaScript errors in browser console
- **Solution**: Ensure `script.js` is in the same directory

#### Gallery Lightbox Not Opening
- **Check**: Image URLs are valid
- **Verify**: Lightbox div exists in HTML
- **Solution**: Check browser console for errors

#### Form Not Validating
- **Check**: Form has `id="contact-form"`
- **Verify**: Error spans have correct IDs
- **Solution**: Review `script.js` validation function

#### Calendar Download Not Working
- **Check**: Event data is properly formatted
- **Verify**: Browser allows downloads
- **Solution**: Check `eventsData` array in `script.js`

#### Styling Issues
- **Check**: `styles.css` is properly linked
- **Verify**: CSS file path is correct
- **Solution**: Clear browser cache and reload

### Browser Console Debugging

Open browser console (F12) to check for:
```javascript
// You should see:
"Pathfinders Club Website Initialized"
"All interactive features loaded successfully"
```

## 📦 Deployment

### GitHub Pages
1. Create a repository on GitHub
2. Upload all files
3. Go to Settings > Pages
4. Select main branch
5. Your site will be live at `username.github.io/repo-name`

### Netlify
1. Drag and drop folder to Netlify
2. Site will be live instantly
3. Free custom domain available

### Traditional Hosting
1. Upload files via FTP
2. Ensure `index.html` is in root directory
3. Set proper file permissions (644 for files)

## 🔐 Security Notes

### Form Submission
This is a **client-side only** form. To actually receive submissions:

1. **Add a backend**: Use services like:
   - Formspree
   - Netlify Forms
   - EmailJS
   - Custom PHP/Node.js backend

2. **Update form action**:
```html
<form action="https://formspree.io/f/your-id" method="POST">
```

3. **Or integrate with email service** in `script.js`

## 📝 Maintenance

### Regular Updates
- [ ] Update event dates monthly
- [ ] Refresh gallery images quarterly
- [ ] Review and update content annually
- [ ] Check for browser compatibility updates
- [ ] Test accessibility with latest tools

### Testing Checklist
- [ ] Test on multiple devices (phone, tablet, desktop)
- [ ] Verify all links work
- [ ] Check form validation
- [ ] Test keyboard navigation
- [ ] Validate HTML/CSS
- [ ] Check console for errors
- [ ] Test in different browsers

## 🤝 Contributing

Found a bug or want to contribute? Here's how:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is free to use and modify for your Pathfinders Club. No attribution required, though appreciated!

### Attribution (Optional)
If you'd like to give credit:
```html
<!-- Website built with Pathfinders Club Template -->
```

## 💬 Support

### Getting Help
- Check the troubleshooting section above
- Review browser console for errors
- Ensure all files are properly linked
- Verify image URLs are accessible

### Resources
- [MDN Web Docs](https://developer.mozilla.org/) - Web development reference
- [W3C Accessibility](https://www.w3.org/WAI/) - Accessibility guidelines
- [Can I Use](https://caniuse.com/) - Browser compatibility checker

## 🎯 Roadmap

Future enhancements could include:
- [ ] Newsletter signup integration
- [ ] Member login portal
- [ ] Photo upload functionality
- [ ] Event RSVP system
- [ ] Blog/news section
- [ ] Multi-language support
- [ ] Dark mode toggle

## 📞 Contact

For questions about Pathfinders Clubs, visit the official Seventh-day Adventist Church website.

---

**Built with ❤️ for Pathfinders Clubs worldwide**

*Last Updated: October 2025*
