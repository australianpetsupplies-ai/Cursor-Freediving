# Ocean Depths - Free Diving Website

A modern, clean, and responsive website for free diving with beautiful oceanic vibes. This website is designed to be easily editable for non-developers.

## 🌊 Features

- **Modern Design**: Clean, oceanic-themed design with beautiful gradients and animations
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive Elements**: Smooth scrolling, hover effects, and form validation
- **Easy to Edit**: Simple HTML structure that's easy to customize
- **Fast Loading**: Optimized for performance with minimal dependencies

## 📁 File Structure

```
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🎨 How to Edit Your Website

### 1. Basic Information
Edit the following in `index.html`:

**Company Name & Logo:**
- Find `<span>Ocean Depths</span>` and change to your business name
- The water icon can be changed by replacing `<i class="fas fa-water"></i>`

**Contact Information:**
- Update phone, email, and address in the contact section
- Look for the contact details around line 200-220

### 2. Content Sections

**Hero Section (Main Banner):**
- Change the main title: `<h1 class="hero-title">Dive Into Freedom</h1>`
- Update subtitle: `<p class="hero-subtitle">Experience the serenity of free diving...</p>`

**About Section:**
- Modify the three feature cards with your own content
- Each card has an icon, title, and description

**Courses Section:**
- Update course names, descriptions, and prices
- Add or remove course cards as needed
- Each course has features listed with checkmarks

**Gallery Section:**
- Replace placeholder images with your actual photos
- Currently shows 6 placeholder items - add more or remove as needed

### 3. Colors and Styling

The website uses a beautiful oceanic color scheme defined in `styles.css`. To change colors, look for these variables at the top of the CSS file:

```css
:root {
    --primary-blue: #0066cc;      /* Main blue color */
    --deep-blue: #003d7a;         /* Darker blue */
    --light-blue: #4da6ff;        /* Light blue */
    --ocean-teal: #008b8b;        /* Teal color */
    --coral: #ff6b6b;             /* Coral accent */
    --seafoam: #20b2aa;           /* Seafoam green */
}
```

### 4. Adding Images

**To add real images:**
1. Create an `images` folder in your website directory
2. Add your images to this folder
3. Replace the placeholder divs with `<img>` tags:

```html
<!-- Replace this: -->
<div class="gallery-placeholder">
    <i class="fas fa-image"></i>
    <p>Underwater Photography</p>
</div>

<!-- With this: -->
<img src="images/your-photo.jpg" alt="Description" class="gallery-image">
```

### 5. Form Functionality

The contact form is currently set up for demonstration. To make it functional:

1. **For simple email forms:** Use services like Formspree, Netlify Forms, or EmailJS
2. **For advanced forms:** You'll need a backend service or hosting platform with form handling

**Example with Formspree:**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- your form fields -->
</form>
```

## 🚀 How to Publish Your Website

### Option 1: Free Hosting (Recommended for beginners)

1. **Netlify** (Free):
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop your website folder
   - Get a free custom domain

2. **GitHub Pages** (Free):
   - Upload files to a GitHub repository
   - Enable GitHub Pages in repository settings

3. **Vercel** (Free):
   - Connect your GitHub account
   - Deploy directly from your repository

### Option 2: Traditional Web Hosting

1. Purchase web hosting (GoDaddy, Bluehost, etc.)
2. Upload files via FTP or file manager
3. Point your domain to the hosting

## 🎯 Customization Tips

### Adding New Sections
1. Copy an existing section in `index.html`
2. Modify the content and IDs
3. Add corresponding styles in `styles.css`

### Changing Fonts
1. Go to [Google Fonts](https://fonts.google.com)
2. Choose a font and get the import link
3. Replace the font import in the `<head>` section
4. Update the `--font-family` variable in CSS

### Adding Animations
The website includes smooth animations. To add more:
1. Look at the existing animations in `styles.css`
2. Use CSS transitions and transforms
3. Add JavaScript for interactive animations

## 📱 Mobile Optimization

The website is fully responsive and includes:
- Mobile navigation menu
- Touch-friendly buttons
- Optimized layouts for small screens
- Fast loading on mobile networks

## 🛠️ Technical Details

- **HTML5**: Semantic, accessible markup
- **CSS3**: Modern styling with flexbox and grid
- **JavaScript**: Vanilla JS for interactions
- **Font Awesome**: Icons throughout the site
- **Google Fonts**: Inter font family

## 📞 Support

If you need help customizing your website:

1. **For content changes:** Edit the HTML file directly
2. **For styling changes:** Modify the CSS file
3. **For functionality:** Update the JavaScript file

## 🔄 Updates and Maintenance

To keep your website fresh:
- Update images regularly
- Add new courses or services
- Keep contact information current
- Test on different devices periodically

## 📄 License

This website template is free to use and modify for your business needs.

---

**Enjoy your new free diving website! 🌊**

Remember: Start with small changes and test them in your browser before making major modifications. Always keep a backup of your original files.
