# Your Portfolio Website

A modern, dark-themed portfolio website inspired by Saddam Khan's design, built with HTML5, CSS3, and JavaScript.

## Features

✨ **Dark Theme** - Modern black background with cyan accents
📱 **Fully Responsive** - Works perfectly on all devices (desktop, tablet, mobile)
⚡ **Fast & Lightweight** - No heavy dependencies, optimized performance
🎨 **Professional Design** - Clean, minimalist aesthetic with smooth animations
🔍 **SEO Friendly** - Semantic HTML structure
♿ **Accessible** - WCAG compliant markup

## Sections

1. **Hero Section** - Eye-catching introduction
2. **About** - Your story and experience stats
3. **Skills** - Technical abilities organized by category
4. **Projects** - Showcase your best work with images, descriptions, and links
5. **Blog** - Share your knowledge with articles
6. **Contact** - Multiple ways for visitors to reach you
7. **Social Links** - Connect with your audience

## How to Customize

### 1. Basic Information
Open `index.html` and replace the following placeholders:

- **Your Name**: Change "Your Name" in the navigation and hero section
- **Title/Subtitle**: Update the hero subtitle and description
- **About Text**: Replace with your own story
- **Contact Info**: Update email, phone, and location
- **Social Links**: Replace # with your actual social media URLs

### 2. Skills
In the Skills section, update the three skill categories:
- Change category titles (Frontend, Backend, Tools & Others)
- Add/remove skills in each category

### 3. Projects
For each project card:
- Replace project images (currently using placeholder images)
- Update title, description, and technologies used
- Add links to live demo and GitHub repository

### 4. Blog Articles
Update each blog post card with:
- Publication date
- Article category
- Title and summary
- Link to full article

### 5. Styling
All colors are defined in `style.css` using CSS variables:

```css
:root {
    --primary-color: #1a1a1a;        /* Dark color for text/headers */
    --secondary-color: #ffffff;      /* White background */
    --accent-color: #0066cc;         /* Blue for highlights/links */
    --text-color: #333333;           /* Regular text color */
    --light-bg: #f8f9fa;             /* Light gray background */
    --border-color: #e0e0e0;         /* Border color */
}
```

Modify these values to change your portfolio's color scheme:
- `--accent-color`: Change the primary brand color
- `--primary-color`: Change text/heading color
- `--light-bg`: Change section background colors

### 6. Adding a Project Image
Replace the placeholder image URL with your own:

```html
<img src="https://via.placeholder.com/300x200?text=Project+1" alt="Project 1">
```

Replace with:
```html
<img src="path/to/your/image.jpg" alt="Project 1">
```

## File Structure

```
Portfolio/
├── index.html       # Main HTML file
├── style.css        # All styles and responsive design
├── script.js        # JavaScript for interactivity
├── README.md        # This file
└── images/          # Your project images (create this folder)
```

## Features Included

### JavaScript Functionality
- ✅ Smooth scroll navigation
- ✅ Mobile hamburger menu
- ✅ Active link highlighting while scrolling
- ✅ Scroll-to-top button
- ✅ Fade-in animations for elements
- ✅ Responsive navigation bar

### CSS Features
- ✅ CSS Grid for layouts
- ✅ Flexbox for alignment
- ✅ CSS variables for easy customization
- ✅ Smooth transitions and animations
- ✅ Mobile-first responsive design
- ✅ Hover effects on interactive elements

## View Your Portfolio

### Option 1: Local Development
1. Save all files in the same folder
2. Open `index.html` in your web browser
3. OR use a local server (VS Code Live Server extension recommended)

### Option 2: Deploy to the Web
You can deploy this portfolio to:
- **GitHub Pages** (Free, easy setup)
- **Netlify** (Free tier available)
- **Vercel** (Great for modern frontends)
- **AWS S3** (Budget-friendly)
- **Traditional Hosting** (Any hosting provider)

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Tips for Success

1. **Add Real Project Images**: Replace placeholders with actual screenshots
2. **Keep Copy Concise**: Clear, brief descriptions work better
3. **Update Regularly**: Keep your blog and projects current
4. **Add Real Social Links**: Connect your GitHub, LinkedIn, Twitter profiles
5. **Test on Mobile**: Always check how it looks on phones/tablets
6. **Use Your Own Domain**: Makes it more professional

## Customization Ideas

- Add a dark mode toggle
- Include project filtering/categories
- Add a newsletter signup
- Include testimonials section
- Add a timeline for experience
- Integrate a real blog platform
- Add multilingual support
- Add a resume/CV download

## Performance Tips

- Optimize images before uploading (use tools like TinyPNG)
- Use image formats like WebP for faster loading
- Consider lazy loading for below-fold content
- Cache assets in your browser settings

## Getting Help

- Check the inline HTML comments for additional guidance
- Refer to MDN Web Docs for CSS/HTML/JavaScript help
- Visit CSS-Tricks for design inspiration

## License

Feel free to use this template for your portfolio. No attribution required!

---

**Ready to share your work with the world? Happy coding! 🚀**
