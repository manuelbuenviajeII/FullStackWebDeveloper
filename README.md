# Manuel Buenviaje II - Full Stack Developer Portfolio

**Updated with Resume Button & Featured Projects!**

## 🆕 Latest Updates

### ✨ New Features Added:
1. **Resume Download Button** - Top right corner of navigation
2. **Two Featured Projects** - Your live projects showcased
   - Modern Airline Booking System (Christmas Theme)
   - Praetorian Guard Clan Website

---

## 🎯 Featured Projects

### 1. Modern Airline Booking System
- **Live Demo**: https://music2992.github.io/Modern-Airline-Booking-System-Christmas-Theme/
- **GitHub**: https://github.com/music2992/Modern-Airline-Booking-System-Christmas-Theme
- **Features**:
  - Christmas-themed airline booking interface
  - Flight search functionality
  - Special deals and packages
  - User authentication system
  - Responsive design
- **Technologies**: HTML5, CSS3, JavaScript

### 2. Praetorian Guard Clan Website
- **Live Demo**: https://music2992.github.io/Praetorian-Guard-NEW/
- **GitHub**: https://github.com/music2992/Praetorian-Guard-NEW
- **Features**:
  - Gaming clan narrative website
  - Clan history and lore
  - Member profiles
  - Story-driven content
  - Immersive design
- **Technologies**: HTML5, CSS3, JavaScript

---

## 📂 Project Structure

```
portfolio-updated-final/
├── index.html          ✅ Updated with Resume button & Projects
├── style.css           ✅ Added resume button & project theme styles
├── script.js           Interactive features & API integration
├── README.md           This file
└── backend/            Complete backend API
    ├── server.js       Express REST API
    ├── models/         MongoDB schemas
    ├── package.json    Dependencies
    ├── .env.example    Configuration
    └── seedData.js     Sample data
```

---

## 🎨 Design Features

### Navigation Bar
- **Logo**: "MB." on the left
- **Menu Links**: Home, About, Skills, Portfolio, Contact
- **Resume Button**: Top right corner with download icon
  - Cyan gradient background
  - Hover animation
  - Download functionality

### Portfolio Section
- **Your Featured Projects** (2 projects)
  - Airline Booking System with Christmas theme gradient
  - Praetorian Guard with dark guard theme gradient
  - Live demo and GitHub links
  - Technology tags
- **Dynamic Projects** from database (if backend is running)

---

## 🚀 Quick Start

### 1. Setup Backend (Optional)
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB connection
npm start
```

### 2. Open Portfolio
- Simply open `index.html` in your browser
- Or use a local server:
  ```bash
  python -m http.server 8000
  # Visit http://localhost:8000
  ```

---

## 📝 Customization Guide

### Update Resume Link

**In `index.html` (line 17):**
```html
<a href="YOUR_RESUME_URL" class="resume-btn" download>
    <i class="fas fa-download"></i> Resume
</a>
```

Replace `YOUR_RESUME_URL` with:
- Link to your PDF resume on Google Drive
- Path to local resume file: `./assets/resume.pdf`
- Link to online resume: `https://example.com/your-resume.pdf`

### Add More Projects

**In `index.html` Portfolio Section:**
```html
<div class="portfolio-card">
    <div class="portfolio-image YOUR-THEME">
        <i class="fas fa-YOUR-ICON"></i>
    </div>
    <div class="portfolio-content">
        <h3 class="portfolio-title">Your Project Name</h3>
        <p class="portfolio-description">
            Project description here...
        </p>
        <div class="portfolio-tags">
            <span class="portfolio-tag">Tech1</span>
            <span class="portfolio-tag">Tech2</span>
        </div>
        <div class="portfolio-links">
            <a href="GITHUB_URL" class="portfolio-link" target="_blank">
                <i class="fab fa-github"></i> Code
            </a>
            <a href="DEMO_URL" class="portfolio-link" target="_blank">
                <i class="fas fa-external-link-alt"></i> Live Demo
            </a>
        </div>
    </div>
</div>
```

### Custom Project Theme Colors

**In `style.css`:**
```css
.your-theme {
    background: linear-gradient(135deg, #color1, #color2);
}
```

---

## 🎨 Resume Button Styling

The resume button features:
- **Position**: Top right corner of navbar
- **Colors**: Cyan gradient (matches theme)
- **Icon**: Download icon from Font Awesome
- **Animation**: Lift on hover with enhanced shadow
- **Responsive**: Repositions on mobile devices

---

## 📱 Responsive Design

### Desktop (>768px):
- Resume button in navbar top right
- Full navigation menu
- Two-column hero layout

### Tablet/Mobile (≤768px):
- Resume button below hamburger menu
- Collapsed navigation
- Stacked layouts

---

## 🌟 Project Highlights

### Airline Booking System
- **Theme**: Christmas special
- **Color**: Red & Green gradient
- **Features**: Flight booking, deals, authentication

### Praetorian Guard
- **Theme**: Gaming clan narrative
- **Color**: Dark blue gradient
- **Features**: Storytelling, clan history, member profiles

---

## 🔗 Live Links

Your portfolio showcases:
- ✅ 2 Featured live projects
- ✅ GitHub repository links
- ✅ Live demo links
- ✅ Technology tags
- ✅ Professional descriptions

---

## 💡 Tips for Your Resume

### What to Include:
1. **Contact Information**
2. **Professional Summary**
3. **Technical Skills**
   - Frontend: HTML, CSS, JavaScript, React, Vue.js
   - Backend: Node.js, Express, MongoDB
   - Tools: Git, Postman, ChatGPT
4. **Work Experience**
   - Current: Impact Medical LLC
   - Previous: Security & Customer Service roles
5. **Education**
   - Zuitt Coding Bootcamp (highlight!)
   - Criminology studies
6. **Projects** (link to portfolio)
7. **Certifications**

### Format Recommendations:
- **PDF format** (universal compatibility)
- **One page** if possible (max 2 pages)
- **Clean design** matching portfolio theme
- **ATS-friendly** (Applicant Tracking System)

---

## 🚀 Deployment

### Frontend:
- **Netlify**: Free, easy deployment
- **Vercel**: Great for static sites
- **GitHub Pages**: Free hosting

### Backend:
- **Railway**: Free tier available
- **Render**: Easy deployment
- **Heroku**: Reliable platform

### Database:
- **MongoDB Atlas**: Free 512MB cluster

---

## 📊 Portfolio Stats

- **Total Sections**: 5 (Home, About, Skills, Portfolio, Contact)
- **Featured Projects**: 2 (with live demos)
- **Dynamic Projects**: Unlimited (via database)
- **Technologies Showcased**: 15+
- **Years Experience**: 7+

---

## ✅ Checklist Before Sharing

- [ ] Update resume link with actual PDF
- [ ] Add real contact information
- [ ] Update social media links
- [ ] Test all project demo links
- [ ] Verify GitHub repository links
- [ ] Check mobile responsiveness
- [ ] Test contact form (if backend running)
- [ ] Proofread all text content

---

## 🎯 Next Steps

1. **Create/Update Your Resume**
   - Use Canva, Google Docs, or Word
   - Export as PDF
   - Upload to Google Drive or host online

2. **Add Resume Link**
   - Update the href in navigation
   - Test download functionality

3. **Add More Projects**
   - As you build more projects
   - Update portfolio section
   - Keep descriptions concise

4. **Deploy Online**
   - Choose hosting platform
   - Deploy portfolio
   - Share link on LinkedIn/GitHub

---

## 🌟 Your Portfolio Now Shows

✅ **Modern Design** - Two-column hero with cyan theme
✅ **Resume Access** - Easy download button
✅ **Real Projects** - 2 live working demos
✅ **Professional Info** - Complete about section
✅ **Technical Skills** - Visual progress bars
✅ **Contact Form** - Working submission
✅ **Full Stack Code** - Frontend + Backend

---

## 📞 Support

Need help with:
- Adding more projects
- Customizing design
- Deploying online
- Creating resume

Just ask! 🚀

---

**Good luck with your job search! Your portfolio now showcases your real work! 💪**

---

*Portfolio Version: Final with Resume Button & Projects*
*Last Updated: December 8, 2024*
