# 📊 Avinash V - Data Analyst Portfolio

A modern, professional portfolio website showcasing data analysis skills, projects, and experience. Built with HTML, Tailwind CSS, and JavaScript featuring a stunning dark theme with glassmorphism design.

![Portfolio Preview](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

## ✨ Features

### 🎨 Design
- **Dark Theme** - Professional dark color scheme optimized for readability
- **Glassmorphism UI** - Modern glass-effect cards and components
- **Smooth Animations** - Fade-in effects, hover animations, and animated progress bars
- **Fully Responsive** - Mobile-first design that works on all devices
- **Gradient Accents** - Beautiful gradient backgrounds and text effects

### 📱 Sections
1. **Hero Section** - Professional introduction with profile photo and contact details
2. **Navigation Menu** - Easy access to all sections (Skills, Experience, Projects, Resume, Contact)
3. **Technical Expertise** - Animated skill bars showcasing proficiency levels
4. **Experience & Internship** - Detailed work history with achievements
5. **Featured Projects** - Portfolio of data analysis projects
6. **Resume Download** - Direct download link for PDF resume
7. **Contact Form** - EmailJS-integrated contact form
8. **Footer** - Social media links and copyright

### 🚀 Technologies Used
- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (CDN)
- **JavaScript** - Interactive functionality
- **EmailJS** - Contact form integration
- **Google Fonts** - Inter font family

## 📂 Project Structure

```
Avinash portfolio/
├── index.html              # Main HTML file (single-page application)
├── Avinash.jpeg           # Profile photo
├── Avinash_Data Analyst.pdf  # Resume PDF
└── README.md              # This file
```

## 🛠️ Setup Instructions

### Quick Start
1. **Clone or Download** this repository
2. **Open `index.html`** in any modern web browser
3. That's it! No build process required.

### For Development
1. Open the project folder in your code editor
2. Use Live Server or similar tool for hot-reload during development
3. Edit `index.html` to customize content

## 🔧 Customization Guide

### 1. Personal Information
Update the following in `index.html`:

```html
<!-- Line ~123: Navbar -->
<div class="text-2xl font-bold...">Your Name</div>

<!-- Line ~145: Hero Section -->
<h1>Your Title</h1>
<p>Your tagline</p>

<!-- Line ~157: Contact Details -->
<p><strong>📧 Email:</strong> your.email@example.com</p>
<p><strong>📱 Phone:</strong> +91 XXXXXXXXXX</p>
<p><strong>💼 LinkedIn:</strong> <a href="YOUR_LINKEDIN_URL">View Profile</a></p>
```

### 2. Profile Photo
- Replace `Avinash.jpeg` with your photo
- Keep the same filename OR update line ~136 in `index.html`:
```html
<img src="your-photo.jpg" alt="Your Name">
```

### 3. Resume PDF
- Replace `Avinash_Data Analyst.pdf` with your resume
- Keep the same filename OR update line ~419:
```html
<a href="your-resume.pdf" download>
```

### 4. Skills
Update skill percentages and descriptions (lines ~195-262):
```html
<span>95%</span> <!-- Change percentage -->
<div data-width="95%"></div> <!-- Change width -->
<p>Your skill description</p>
```

### 5. Experience
Edit experience details (lines ~274-360):
- Company names
- Job titles
- Duration
- Achievements
- Skill tags

### 6. Projects
Modify project cards (lines ~370-440):
- Project names
- Descriptions
- Technology tags

### 7. EmailJS Integration
To enable the contact form:

1. Sign up at [EmailJS](https://www.emailjs.com/)
2. Create an email service
3. Create an email template
4. Get your credentials
5. Update line ~580:
```javascript
emailjs.init('YOUR_PUBLIC_KEY');
```
6. Update line ~633:
```javascript
emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', this)
```

### 8. WhatsApp Contact
Update WhatsApp number (line ~152):
```html
<a href="https://wa.me/91XXXXXXXXXX">
```

### 9. Social Media Links
Update footer social links (lines ~490-510):
```html
<a href="YOUR_LINKEDIN_URL">LinkedIn</a>
<a href="mailto:YOUR_EMAIL">Email</a>
<a href="YOUR_WHATSAPP_URL">WhatsApp</a>
```

## 🎨 Color Scheme

The portfolio uses a professional dark theme with gradient accents:

- **Primary Background**: `#111827` (gray-900)
- **Secondary Background**: `#1F2937` (gray-800)
- **Gradient**: Blue (#667eea) to Purple (#764ba2)
- **Text**: White and gray shades
- **Accents**: Blue, Purple, Green, Orange, Cyan, Pink

## 📱 Browser Compatibility

Tested and working on:
- ✅ Chrome (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Edge (Latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🚀 Deployment

### GitHub Pages
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify
1. Drag and drop the folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site is live instantly!

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project folder
3. Follow the prompts

### Traditional Hosting
Upload all files to your web hosting via FTP/cPanel file manager.

## 📄 License

This portfolio is free to use for personal purposes. Feel free to customize it for your own portfolio!

## 👨‍💻 About

**Avinash V** - Data Analyst  
📧 avinashkpm03@gmail.com  
📱 +91 8610170281  
💼 [LinkedIn](https://www.linkedin.com/in/avinash-v-8321832a4)

---

### 🌟 Features Highlights

- ⚡ **Zero Dependencies** - No npm install required
- 🎯 **Single File** - Everything in one HTML file
- 📦 **Lightweight** - Fast loading times
- 🔒 **No Backend Required** - Pure frontend solution
- 🎨 **Modern Design** - Glassmorphism and smooth animations
- 📱 **Mobile First** - Optimized for all screen sizes

---

**Made with ❤️ for Data Analysts**

*Last Updated: February 2026*
