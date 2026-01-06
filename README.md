# Build Your Wealth - Static HTML Website

This is a plain HTML, CSS, and JavaScript conversion of the Next.js "Build Your Wealth" financial coaching website.

## 📁 Project Structure

```
static-site/
├── index.html              # Home page
├── about.html              # About Linda Jerop
├── services.html           # Financial coaching services
├── contact.html            # Contact and booking information
├── resources.html          # Financial education resources
└── assets/
    ├── css/
    │   └── styles.css      # Main stylesheet
    ├── js/
    │   └── main.js         # JavaScript for interactivity
    └── images/             # Place your images here
```

## 🎨 Features

- **Fully Responsive**: Mobile-first design that works on all devices
- **Light & Dark Mode Ready**: CSS variables configured for both themes
- **No Dependencies**: Pure HTML, CSS, and vanilla JavaScript
- **Fast Loading**: No frameworks or heavy libraries
- **SEO Friendly**: Proper semantic HTML structure
- **Accessible**: ARIA labels and semantic HTML for better accessibility

## 🚀 Getting Started

### Option 1: Local File (Simplest)
1. Download all files to your computer
2. Open `index.html` in your web browser

### Option 2: Local Web Server
For better functionality (forms, etc.), run a local server:

#### Using Python:
```bash
cd static-site
python -m http.server 8000
```
Then visit: `http://localhost:8000`

#### Using Node.js:
```bash
cd static-site
npx http-server
```

#### Using VS Code Live Server:
1. Install "Live Server" extension in VS Code
2. Right-click on `index.html` and select "Open with Live Server"

## 📄 Pages

### Home (`index.html`)
- Hero section with call-to-action
- Value proposition cards
- Services overview
- Trust indicators
- Social proof

### About (`about.html`)
- Meet Linda Jerop
- Mission and vision
- Core values

### Services (`services.html`)
- Three service packages (Financial Foundation, Wealth Builder, Wealth Mastery)
- Individual services
- How it works process
- Pricing information

### Contact (`contact.html`)
- Contact information
- Booking section
- Office hours
- FAQ section
- Map placeholder
- WhatsApp and Calendly integration links

### Resources (`resources.html`)
- Featured resources showcase
- Complete resource library
- Purchase information
- Bundle offers

## 💻 Customization

### Colors
Edit the CSS variables at the top of `assets/css/styles.css`:

```css
:root {
  --primary: #1f5340;          /* Main brand color */
  --primary-foreground: #faf9f7;
  --background: #faf9f7;
  --foreground: #1a1a1a;
  /* ... other colors ... */
}
```

### Content
Simply edit the HTML files directly:
- Update text in the HTML elements
- Replace placeholder images with your actual images
- Update phone numbers, email, and social links

### Fonts
The site uses system fonts by default. To add custom fonts:
1. Add Google Fonts link in the `<head>` section
2. Update the `--font-sans` variable in CSS

## 📱 Mobile Menu

The mobile menu automatically appears on screens smaller than 768px. It's handled by JavaScript in `assets/js/main.js`.

## 🔗 Links to Update

Replace these placeholder links with actual ones:
- Phone: `+254700000000`
- Email: `info@buildyourwealth.com`
- WhatsApp: `https://wa.me/254700000000`
- Calendly: `https://calendly.com/buildyourwealth`
- Location: `Upper Hill, Nairobi, Kenya`

## 🖼️ Adding Images

1. Place your images in `assets/images/`
2. Update image paths in HTML files:
   ```html
   <img src="/assets/images/your-image.jpg" alt="Description">
   ```

## 📦 Deploying

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload the `static-site` folder contents
3. Go to Settings → Pages → Source: Branch `main`
4. Your site will be live at `https://yourusername.github.io/`

### Netlify (Free)
1. Drag and drop the `static-site` folder to Netlify
2. Your site will be deployed instantly

### Any Web Host
1. Upload all files to your web hosting provider
2. Make sure the root folder contains the HTML files

## 📝 JavaScript Features

- **Mobile Menu Toggle**: Automatically shows/hides menu on mobile
- **Smooth Scrolling**: Smooth scroll for anchor links
- **Year Update**: Automatically updates copyright year
- **Form Handling**: Basic form submission with alert feedback

## ⚙️ Performance Tips

1. Optimize images (compress before uploading)
2. Use a CDN for faster loading
3. Enable gzip compression on your server
4. Cache static assets

## 🎯 SEO Optimization

All pages include:
- Proper meta descriptions
- Semantic HTML structure
- Open Graph meta tags (add in `<head>` if needed)
- Fast loading times

## 📄 License

This is a custom project. Modify and use as needed.

## 🤝 Support

For questions about the conversion:
- The site is built with vanilla HTML/CSS/JS
- No build tools required
- Works in all modern browsers

---

**Converted from Next.js to Static HTML/CSS/JS**
Original: React-based Next.js application
Current: Lightweight static website with zero dependencies
