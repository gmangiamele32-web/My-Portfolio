# My Portfolio 🎯

A professional portfolio website built with plain HTML, CSS, and JavaScript to showcase your experience, media, and professional background.

## 📋 Features

- **Responsive Design** - Works perfectly on all devices (desktop, tablet, mobile)
- **Multiple Pages** - Home, About, Experience, Portfolio, and Contact sections
- **Portfolio Gallery** - Filterable project gallery with modal details
- **Professional Timeline** - Display work experience and education chronologically
- **Contact Form** - Functional contact form with validation
- **Smooth Animations** - Engaging scroll animations and transitions
- **SEO Friendly** - Proper semantic HTML structure
- **Fast Loading** - No heavy frameworks, just pure HTML, CSS, and JavaScript

## 📁 Project Structure

```
my-portfolio/
├── index.html          # Homepage with hero section
├── about.html          # About page with background and skills
├── experience.html     # Work experience and education timeline
├── portfolio.html      # Portfolio gallery with filterable projects
├── contact.html        # Contact form and information
├── styles.css          # All styling
├── script.js           # Interactive functionality
└── README.md          # This file
```

## 🚀 Quick Start

### Option 1: Deploy with GitHub Pages

1. Go to your repository settings
2. Scroll to "GitHub Pages" section
3. Set source to "main" branch
4. Your site will be live at: `https://yourusername.github.io/my-portfolio`

### Option 2: Run Locally

1. Clone the repository: `git clone https://github.com/yourusername/my-portfolio.git`
2. Open `index.html` in your web browser
3. Or use a local server: `python -m http.server 8000` (then visit `http://localhost:8000`)

## 🎨 Customization Guide

### 1. **Update Personal Information**

#### Homepage (index.html)
- Replace "Welcome to My Portfolio" with your headline
- Update featured project descriptions
- Update "Get In Touch" call-to-action

#### About Page (about.html)
- Replace "[Your Name]" with your actual name
- Update your professional photo URL (replace placeholder image)
- Update your background description
- Update skills in the Skills & Expertise section
- Update education and certifications

#### Experience Page (experience.html)
- Add your actual job titles and companies
- Update employment dates and locations
- Add your real achievements and responsibilities
- Update education details

#### Portfolio Page (portfolio.html)
- Replace placeholder images with your actual project images
- Update project titles and descriptions
- Add links to actual projects
- Customize project categories

#### Contact Page (contact.html)
- Update email address (replace `your.email@example.com`)
- Update phone number
- Update location
- Add actual social media links
- Update availability status

### 2. **Customize Colors**

Edit the CSS variables at the top of `styles.css`:

```css
:root {
    --primary-color: #2c3e50;      /* Main dark color */
    --secondary-color: #3498db;    /* Accent/highlight color */
    --accent-color: #e74c3c;       /* Secondary accent */
    --light-bg: #ecf0f1;           /* Light background */
    --text-dark: #2c3e50;          /* Dark text */
    --text-light: #7f8c8d;         /* Light text */
}
```

Popular color combinations:
- **Professional**: Primary `#2c3e50`, Secondary `#3498db`
- **Modern**: Primary `#1a1a1a`, Secondary `#00d4ff`
- **Warm**: Primary `#5d4e37`, Secondary `#d4a574`

### 3. **Add Your Images**

Replace placeholder images in each HTML file:

```html
<!-- Replace this: -->
<img src="https://via.placeholder.com/400x250?text=Project+1" alt="Project 1">

<!-- With your actual image: -->
<img src="path/to/your/image.jpg" alt="Project 1">
```

### 4. **Make Contact Form Functional**

Currently, the contact form validates but doesn't send emails. To add email functionality:

**Option A: Use Formspree (Recommended for beginners)**
1. Visit [formspree.io](https://formspree.io)
2. Create an account and set up a form
3. Update the form action in `contact.html`:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**Option B: Use EmailJS**
1. Visit [emailjs.com](https://www.emailjs.com)
2. Set up your email service
3. Add the provided code to `script.js`

### 5. **Update Navigation Links**

If you want to update social media links in the footer:

```html
<a href="https://linkedin.com/in/yourprofile" title="LinkedIn">LinkedIn</a>
<a href="https://github.com/yourusername" title="GitHub">GitHub</a>
<a href="https://twitter.com/yourhandle" title="Twitter">Twitter</a>
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ⚙️ Configuration

### Font Family
To change the font, update the `body` font-family in `styles.css`:

```css
body {
    font-family: 'Your Font Name', sans-serif;
}
```

### Responsive Breakpoints
The portfolio is responsive at:
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: Below 768px

Modify these in `styles.css` media queries if needed.

## 🔧 Additional Features

### Add a Blog Section
Create `blog.html` and add navigation link to navbar in all HTML files.

### Add a Download Resume Button
```html
<a href="path/to/resume.pdf" class="btn btn-primary" download>Download Resume</a>
```

### Add Google Analytics
Add this before `</head>` in all HTML files:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

## 🐛 Troubleshooting

**Issue: Images not loading**
- Ensure image paths are correct
- Use absolute paths starting with `/` for GitHub Pages
- Check that image files actually exist

**Issue: Contact form not working**
- Check browser console for errors (F12)
- Verify form action URL
- Ensure email validation is passing

**Issue: Styling looks broken**
- Clear browser cache (Ctrl+Shift+Delete)
- Verify `styles.css` is in the same directory
- Check for typos in class names

## 📄 License

This portfolio template is free to use and modify for your personal or professional use.

## 🤝 Contributing

Feel free to modify and improve this template for your needs!

## 💡 Tips for a Great Portfolio

1. **Keep it Updated** - Regularly add new projects and update information
2. **High-Quality Images** - Use professional photos of your work
3. **Clear Descriptions** - Write concise, compelling project descriptions
4. **Call-to-Action** - Make it easy for people to contact you
5. **Mobile Optimized** - Test on phones and tablets
6. **Fast Loading** - Optimize image sizes
7. **SEO Friendly** - Use descriptive titles and meta descriptions

## 🎓 Next Steps

1. Customize all content with your information
2. Add high-quality images and media
3. Test all links and forms
4. Deploy to GitHub Pages
5. Share your portfolio!

---

**Questions or Issues?** Check the HTML comments in the code or review the CSS variables section for easy customization options.

Good luck with your portfolio! 🚀
