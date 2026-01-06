# Quick Start Guide - Build Your Wealth Static Website

## 🎯 What You Have

A complete, production-ready static website converted from Next.js to plain HTML, CSS, and JavaScript.

## 📋 Checklist for Getting Started

- [x] All 5 pages created (Home, About, Services, Contact, Resources)
- [x] Responsive design (mobile, tablet, desktop)
- [x] CSS styling with light/dark mode support
- [x] JavaScript interactivity (mobile menu, form handling)
- [x] No external dependencies required
- [x] SEO-friendly structure

## 🚀 Quick Start

### 1. View the Website

**Option A: Direct in Browser (Simplest)**
- Open `index.html` directly in your browser
- Click through all pages - everything works!

**Option B: Using Python (Recommended)**
```bash
cd static-site
python -m http.server 8000
# Then visit http://localhost:8000
```

**Option C: Using Node.js**
```bash
cd static-site
npx http-server
```

## 📝 What to Customize

### 1. Contact Information (Required)
Update in all HTML files:
- Phone: `+254700000000` → Your phone number
- Email: `info@buildyourwealth.com` → Your email
- WhatsApp: `https://wa.me/254700000000` → Your WhatsApp number
- Address: `Upper Hill, Nairobi, Kenya` → Your address
- Calendly: `https://calendly.com/buildyourwealth` → Your Calendly link

### 2. Business Name & Logo (Optional)
- Update "Build Your Wealth" to your business name
- Add your logo in `assets/images/` and update paths
- Update colors in `assets/css/styles.css` (see Color Customization below)

### 3. Add Your Images
1. Place images in `assets/images/` folder
2. Update image references:
   - About page: Profile photo
   - Service pages: Service images (optional)

### 4. Update Content
- Edit text directly in HTML files
- Update testimonials, services, pricing, etc.

## 🎨 Color Customization

All colors are defined as CSS variables at the top of `assets/css/styles.css`:

```css
:root {
  --primary: #1f5340;              /* Main brand color - change this! */
  --primary-foreground: #faf9f7;
  --background: #faf9f7;
  --foreground: #1a1a1a;
  --accent: #e8f0d4;
  /* ... more colors ... */
}
```

To change brand color:
1. Open `assets/css/styles.css`
2. Find `--primary: #1f5340;`
3. Change to your color (e.g., `--primary: #0066cc;`)
4. Save and refresh browser

## 📁 File Structure Reference

```
static-site/
├── index.html              # Home page
├── about.html              # About page
├── services.html           # Services page
├── contact.html            # Contact page
├── resources.html          # Resources page
├── README.md               # Full documentation
├── QUICKSTART.md          # This file
└── assets/
    ├── css/
    │   └── styles.css     # All styling (edit colors here)
    ├── js/
    │   └── main.js        # Interactivity (mobile menu, etc)
    └── images/            # Your images go here
```

## 🔗 Navigation Structure

```
Home (index.html)
├── About (about.html)
├── Services (services.html)
├── Resources (resources.html)
├── Contact (contact.html)
└── All pages have footer with links
```

## 📱 Mobile Menu

Automatically appears on screens < 768px:
- Burger menu icon appears
- Click to show/hide menu
- No configuration needed

## 🎁 What's Included

✅ **5 Complete Pages**
- Fully styled and responsive
- All original content included
- Ready to customize

✅ **Responsive Design**
- Mobile first approach
- Works on all screen sizes
- Touch-friendly menus and buttons

✅ **Modern CSS**
- CSS variables for easy theming
- Flexbox and Grid layouts
- Smooth transitions and animations

✅ **Pure JavaScript**
- Mobile menu toggle
- Smooth scrolling
- No framework dependencies
- No npm/build tools needed

✅ **Production Ready**
- Optimized file sizes
- SEO-friendly markup
- Fast loading times
- Accessible HTML structure

## 🌐 Deploy to Internet

### Option 1: Netlify (Easiest)
1. Drag and drop the `static-site` folder to [netlify.com](https://netlify.com)
2. Your site is live in seconds!
3. Custom domain support available

### Option 2: GitHub Pages
1. Create a GitHub repository
2. Upload folder contents
3. Enable Pages in Settings
4. Site goes live automatically

### Option 3: Traditional Hosting
1. Upload `static-site` folder to your web host
2. Make sure HTML files are in the root directory
3. Done!

## ✨ Tips & Tricks

### Add Google Analytics
Add this in the `<head>` of each HTML file:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_ID');
</script>
```

### Add Form Submission
The contact form currently shows an alert. To actually process forms:
- Use Netlify Forms (works automatically)
- Use Formspree.io
- Use emailjs library

### Add Dark Mode Toggle
Dark mode CSS is already included! To add a toggle button:
```html
<button class="dark-mode-toggle">🌙</button>
```

### Improve SEO
Update meta tags in `<head>`:
```html
<meta name="description" content="Your description">
<meta name="keywords" content="your, keywords">
<meta property="og:title" content="Your Title">
<meta property="og:description" content="Your description">
```

## 🐛 Troubleshooting

**Images not showing?**
- Check image file paths
- Make sure images are in `assets/images/` folder
- Verify image file exists with correct filename

**Styles not loading?**
- Clear browser cache (Ctrl+F5 or Cmd+Shift+R)
- Check that CSS file path is correct: `/assets/css/styles.css`

**Mobile menu not working?**
- Ensure JavaScript file is loaded: `/assets/js/main.js`
- Check browser console for errors (F12)

**Links broken?**
- Make sure filenames match exactly (case-sensitive on some servers)
- All pages should be in the root `static-site` folder

## 📚 Resources

- [HTML Documentation](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS Guide](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [JavaScript Basics](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [Web Hosting Options](https://www.netlify.com/)

## ❓ FAQ

**Q: Do I need to install anything?**
A: No! Everything runs in the browser. No npm, no build tools needed.

**Q: Can I use this on my phone?**
A: The website works on all devices. Upload to a server and access via phone.

**Q: How do I add more pages?**
A: Copy an existing HTML file, change the content, add a link in the navigation.

**Q: Can I add a blog?**
A: You can add static blog posts as separate HTML files, or use a CMS service.

**Q: Is this mobile friendly?**
A: Yes! Fully responsive design works perfectly on all screen sizes.

## 🎉 Next Steps

1. ✅ Test the website locally
2. ✅ Customize content and images
3. ✅ Update contact information
4. ✅ Change colors to match your brand
5. ✅ Deploy to the internet
6. ✅ Set up domain name
7. ✅ Share with your audience!

---

**Need Help?** The complete README.md file has more detailed information about customization and deployment options.

Good luck with your website! 🚀
