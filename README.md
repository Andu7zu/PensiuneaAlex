# Pensiunea Alex Website

A professional, responsive business website for Pensiunea Alex guesthouse in Timișoara, Romania.

## 🌟 Features

- **Fully Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, professional design with smooth animations
- **Single-Page Layout** - Easy navigation with smooth scrolling between sections
- **SEO Optimized** - Proper meta tags and semantic HTML structure
- **Fast Loading** - Optimized code for quick page loads
- **Call-to-Action Focused** - Multiple booking prompts throughout the site

## 📋 Sections Included

1. **Home/Hero** - Eye-catching introduction with key features and rating
2. **About** - Guesthouse description and hospitality focus
3. **Rooms & Amenities** - Showcase of facilities and services
4. **Gallery** - Filterable photo gallery (placeholder images included)
5. **Location** - Address, neighborhood info, and embedded Google Map
6. **Reviews** - Highlight of 4.9/5 rating and guest satisfaction
7. **Contact** - Phone number, address, and inquiry form
8. **Footer** - Quick links and additional information

## 🚀 Getting Started

### Quick Start
1. Open `index.html` in any modern web browser
2. The website is ready to use immediately!

### Deployment
Upload the following files to your web hosting:
- `index.html`
- `styles.css`
- `script.js`

## 🎨 Customization Guide

### Adding Real Photos to Gallery

1. Create an `images` folder in the same directory as `index.html`
2. Add your photos to the `images` folder
3. Replace gallery placeholder code in `index.html`:

Replace this:
```html
<div class="gallery-item" data-category="rooms">
    <div class="gallery-placeholder">
        <i class="fas fa-bed"></i>
        <p>Room Photo</p>
    </div>
</div>
```

With this:
```html
<div class="gallery-item" data-category="rooms">
    <img src="images/room1.jpg" alt="Room at Pensiunea Alex">
</div>
```

### Changing Colors

Edit the color variables in `styles.css` (lines 5-12):

```css
:root {
    --primary-color: #2c5aa0;      /* Main blue color */
    --primary-dark: #1e3f73;       /* Darker blue */
    --secondary-color: #e8b44d;    /* Gold/yellow accent */
    --text-dark: #2d3436;          /* Dark text */
    --text-light: #636e72;         /* Light text */
    --bg-light: #f8f9fa;           /* Light background */
}
```

### Adding a Logo

1. Add your logo image to an `images` folder
2. In `index.html`, find the logo section (around line 27):

Replace:
```html
<div class="logo">
    <h2>Pensiunea Alex</h2>
```

With:
```html
<div class="logo">
    <img src="images/logo.png" alt="Pensiunea Alex" style="height: 40px;">
```

### Setting Up Contact Form

The contact form currently shows an alert. To make it functional:

**Option 1: Email Service (Recommended)**
- Use services like [Formspree](https://formspree.io/) or [EmailJS](https://www.emailjs.com/)
- Add their integration code to the form in `script.js`

**Option 2: PHP Backend**
- Create a `contact.php` file to handle form submissions
- Modify the form action in `script.js` to submit to your PHP script

**Option 3: Direct to Email**
```html
<form action="mailto:your-email@example.com" method="post" enctype="text/plain">
```

### Adding Hero Background Image

1. Add a hero image to `images/hero-bg.jpg`
2. In `styles.css`, find the `.hero` section (around line 245) and add:

```css
.hero {
    background-image: url('images/hero-bg.jpg');
    background-size: cover;
    background-position: center;
}
```

## 📱 Mobile Features

- Hamburger menu for easy mobile navigation
- Floating call button (always visible on mobile)
- Optimized touch targets for better usability
- Responsive images and layouts

## 🔧 Technical Details

### Technologies Used
- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript (no frameworks required)
- Google Fonts (Poppins)
- Font Awesome Icons

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance Tips
1. Compress images before uploading (use TinyPNG or similar)
2. Consider using WebP format for images
3. Enable GZIP compression on your server
4. Use a CDN for faster loading

## 🌐 SEO Recommendations

The website includes basic SEO optimization, but consider:

1. **Add Google Analytics**
   - Track visitor behavior
   - Monitor booking conversions

2. **Set Up Google Search Console**
   - Monitor search performance
   - Submit sitemap

3. **Create Google My Business Profile**
   - Already have the Google Maps integration
   - Ensure listing is claimed and optimized

4. **Add Structured Data (Schema.org)**
   - Hotel/LocalBusiness markup
   - Reviews markup

5. **Add More Content**
   - Blog posts about Timișoara
   - Local attractions guide
   - Guest testimonials (full text)

## 📞 Contact Information Display

The website prominently features:
- Phone: +40 786 542 002
- Address: Strada Locotenent Ovidiu Balea Nr. 3A, 300620, Timișoara
- Google Maps embed (already included)
- 4.9/5 rating with 9 reviews

## 🎯 Next Steps

### Immediate Actions
1. ✅ Review the website in your browser
2. ✅ Test on mobile devices
3. ✅ Add real photos to replace placeholders
4. ✅ Test all phone number links
5. ✅ Add your logo (if you have one)

### Soon
- Set up proper contact form backend
- Add more guest reviews with actual quotes
- Create social media accounts and add links
- Consider adding Romanian language option
- Add favicon

### Optional Enhancements
- Online booking system integration
- Live chat widget
- Virtual tour of rooms
- Seasonal promotions section
- Customer testimonial videos

## 📝 Content Guidelines

### Current Tone
- Warm and welcoming
- Professional and trustworthy
- Focused on comfort and hospitality

### Key Messages
- Excellent 4.9/5 rating
- Clean, comfortable rooms
- Free parking and Wi-Fi
- Quiet location near the city

## 🔒 Privacy & Legal

Consider adding:
- Cookie consent banner (if using analytics)
- Privacy policy page
- Terms and conditions
- GDPR compliance (for EU visitors)

## 📧 Support

For questions about customizing this website:
- Refer to the inline code comments
- HTML/CSS tutorials available online
- Consider hiring a web developer for major changes

## 📄 License

This website was custom-built for Pensiunea Alex. All rights reserved.

---

**Version:** 1.0  
**Last Updated:** February 2026  
**Built with:** HTML5, CSS3, JavaScript

**Website Goal:** Convert visitors into guests through clear information, trust signals (reviews), and easy contact methods.
